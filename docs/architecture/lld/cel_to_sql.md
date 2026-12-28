# Low-level design: cel_to_sql

> Reverse engineered from commit `52bcd1b2` on 2026-12-27. Checked again against commit `657b8345` on 2026-12-28.

## Summary

This is the guide for changing the code that turns filters into database searches: `keep/api/core/cel_to_sql`, and `keep/api/core/facets_query_builder`, which counts filter values. It covers how a comparison is translated, where text from users ends up in the SQL, how sorting and counting work, and what the tests check. The most important things to know are that the result is plain SQL text, that the three databases don't always give the same result, and that the type of the value in the filter decides how things are compared. The tests compare the SQL text for all three databases, but only some run it, and mostly on SQLite.

Read these first:

- [Monitor and find alerts](../sequence/monitor-alerts.md) for the order in which things happen.
- [Classes](../class/cel_to_sql.md) for how the code is organised, and for a table of filters that give wrong results.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `CelToAstConverter` | Reads CEL text into a tree | Know which fields exist |
| `PropertiesMetadata` | Knows which column or JSON value a field is in | Check that a JSON field exists |
| `PropertiesMapper` | Replaces field names, and turns `>` and `<` on ordered words into lists | Write SQL |
| `BaseCelToSqlProvider` and its three classes | Write the condition as SQL text | Run it, or limit it to a tenant |
| `BaseFacetsQueryBuilder` and its three classes | Build one query that counts all filter values | Run it |
| `alerts.py`, `incidents.py`, `workflows.py` | Add the tenant, the limit and the page, and run the query | Check the condition |

## Diagram 1: Translating a filter

```mermaid
flowchart TB
    start(["CEL text"])
    empty{"Is it empty?"}
    parse["CelToAstConverter<br/>read into a tree"]
    map["PropertiesMapper<br/>replace field names"]
    always{"Is it always true?"}
    build["_build_sql_filter<br/>write SQL text"]
    sql(["SQL text and the fields used"])
    none(["No condition"])
    e400(["CelToSqlException<br/>usually 400"])
    e500(["Other error<br/>500"])

    start --> empty
    empty -->|"yes"| none
    empty -->|"no"| parse --> map --> always
    always -->|"yes"| none
    always -->|"no"| build --> sql
    parse -.->|"not valid CEL"| e400
    parse -.->|"valid, but not supported"| e500
    map -.->|"unknown field"| e400
    map -.->|"not supported"| e500
    build -.->|"not supported"| e400
    build -.->|"unexpected value"| e500
```

"Unknown field" can't happen for alerts, because any name is accepted. For incidents, the caller turns this error into an empty list.

## Diagram 2: Translating one comparison

This is `_visit_comparison_node`, for a comparison such as `num > 9`.

```mermaid
flowchart TB
    start(["Comparison"])
    op{"Operator?"}
    isin["_visit_in<br/>convert to the field's type"]
    arr["The database's own<br/>way of searching a list"]
    like["LIKE or ILIKE<br/>no conversion"]
    json{"Is the field<br/>inside JSON?"}
    typed["Convert the field to the type<br/>of the value in the filter"]
    plain["Compare as it is"]
    unknown{"Is the field's<br/>type known?"}
    sql(["SQL text"])

    start --> op
    op -->|"in"| isin --> sql
    op -->|"== or in, on a list column"| arr --> sql
    op -->|"contains, startsWith, endsWith"| like --> sql
    op -->|"others"| json
    json -->|"yes"| typed --> sql
    json -->|"no"| unknown
    unknown -->|"yes"| plain --> sql
    unknown -->|"no"| typed
```

The conversion is written differently for each database. The MySQL class converts only to yes or no, and leaves the rest to MySQL.

**`==` and `in` use different types.** `==` follows the value in the filter, and `in` follows the field. See the [table below](#comparing-values).

## Algorithms

### Reading CEL

- The `celpy` library checks the grammar. `CelToAstConverter` then visits each part from the inside out, and keeps unfinished parts on a stack.
- Text in quotes that looks like a date becomes a date, whatever the field is. Text that looks like a number stays text.
- Brackets are kept in the tree, but removed by `PropertiesMapper`. Every `&&` and `||` gets its own brackets in the SQL, so the meaning is the same.

### Finding a field

1. Split the name at dots and square brackets. `labels['team.name']` is `labels`, then `team.name`.
2. Look for the exact name, then for the first pattern that fits.
3. If there are several places, the first one with a value is used (`COALESCE`).

### Ordered words

For a field with `enum_values`, a comparison becomes a list. Only the `severity` and `status` of alerts have them:

| Filter | Becomes |
|---|---|
| `severity >= 'high'` | One of `high`, `critical` |
| `severity < 'high'` | Not one of `high`, `critical` |
| `severity <= 'critical'` | No condition. See [question 4](../class/cel_to_sql.md#open-questions) in the class document |
| `severity > 'bogus'` | One of all known severities. `'HIGH'` in capital letters counts as unknown too |

**The severity of an incident is stored as a number,** so words don't work there. In the test, `severity >= 'high'` found no incidents, and `severity > 3` did. See also [Finding the column](../class/cel_to_sql.md#finding-the-column).

### Comparing values

I ran these on alerts whose `num` was 10, 9, 100, 1 and 2, and whose `flag` was `true`, the text `"true"`, `false`, 0 or missing:

| Filter | Finds | Why |
|---|---|---|
| `num > 9` | 10, 100 | Compared as numbers |
| `num > '9'` | **Nothing** | Compared as text, where `100` comes before `9` |
| `num == 10`, `num == '10'` | 10 | |
| `num in [10]` | 10, on SQLite | On PostgreSQL, text is compared with a number, which should fail |
| `flag == true` | `true` and `"true"` | Converted to true or false first |
| `flag in [true]` | **Only `true`** | Compared as text, the type of an unlisted field |
| `flag == false` | `false`, 0 **and missing** | Missing counts as false |
| `tags.contains('x')` | Alerts with the list `['x', 'y']` | The list is searched as text |
| `tags == 'x'` | Nothing | Only `sources` and `affectedServices` of incidents are treated as lists |

### Sorting

- `get_order_by_expression` sorts by the stored value. **It doesn't use `enum_values`, so severity sorts alphabetically:** critical, high, info, low, warning.
- MySQL and PostgreSQL have their own version, so that numbers and dates aren't sorted as text. On PostgreSQL this works only for fields listed with a number or date type. Any other field of an alert, such as `num`, is sorted as text there, so 10 comes before 9.

### Counting filter values

1. For each filter, join the main condition and the conditions of the other filters with `&&`. The web app works out the "other filters" part.
2. Leave out repeated requests, using a key made from the field and the conditions.
3. Join all counts into one query, with 50 values for each filter.
4. For ordered words, add the missing ones with a count of 0.

- The conditions are joined without brackets. The web app adds its own, but API users must do so too: `a || b` together with `c` is read as `a || (b && c)`.
- **For yes-or-no fields stored in a column, both choices get the value `false` on SQLite.** The database returns 1 or 0, but `map_facet_option_value` recognises only the texts `true` and `1`. In the test, this affected "Enabling status" of workflows and "Linked incident" of incidents. See [question 6](#open-questions). `dismissed` of alerts is inside JSON and works.
- **The 50 values aren't chosen by count.** In the test with 61 values, the most common one wasn't shown.

## Where user text enters the SQL

The callers pass the finished text to SQLAlchemy's `text()`. Nothing after this module checks it.

Any new code that puts text from a request into the SQL must protect it itself, both values and names, for all three databases. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.

## Error handling

- `convert_to_sql_str_v2` turns three kinds of errors into `CelToSqlException`: invalid CEL, an unknown field, and an unsupported tree. The routes answer with 400.
- `CelToAstConverter` raises `NotImplementedError` for unsupported functions. Nothing catches it, so the user sees a server error. An empty list, as in `severity in []`, and a missing argument, as in `name.contains()`, also cause one.
- Errors from the database are handled by the callers. `alerts.py` and `facets.py` catch only `OperationalError`, and return an empty result. Other kinds, which PostgreSQL uses for most mistakes in SQL, should reach the user as a server error.
- `get_facet_options` fails if the request has no `facet_queries`, although the field is optional.

## Configuration

This module has no settings of its own. The database in `DATABASE_CONNECTION_STRING` decides which classes are used. The limit of 50,000 alerts is set by `KEEP_LAST_ALERTS_LIMIT`, in `alerts.py`. The 50 values for each filter are fixed in the code: `OPTIONS_PER_FACET` in `facets.py`, and the number 50 in the MySQL and PostgreSQL classes.

## Concurrency and speed

- New objects are created for every translation, so nothing is shared between threads. The `PropertiesMetadata` objects are shared, but aren't changed after start.
- A translation took about 1 to 2 milliseconds on this computer.
- Fields inside JSON have no index, so filters on them read every alert of the tenant, up to the limit of 50,000.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| A field that can be filtered | The field configuration in `alerts.py`, `incidents.py` or `workflows.py` | Put it before any `*` pattern that also fits, unless its name is exact |
| An order for words | `enum_values`, from lowest to highest | It affects `>` and `<` and the filter panel, but not sorting |
| A CEL function | `member_dot_arg` or `ident_arg`, then all three database classes | Raise `CelToSqlException` for wrong arguments |
| A database | A `BaseCelToSqlProvider` class, a `BaseFacetsQueryBuilder` class, and both functions that choose them | Dates, lists and JSON differ most |
| A list that can be filtered | A `PropertiesMetadata`, and a query that adds the tenant | The condition alone never limits the tenant |

## Tests

| Area | Tests |
|---|---|
| SQL text for all three databases | `tests/cel_to_sql/test_cel_to_sql.py`, with 39 cases in `cel-to-sql-test-cases.json` |
| Sorting text | `tests/cel_to_sql/test_order_by_exp.py` |
| Reading CEL | `tests/cel_to_sql/test_cel_to_ast.py` |
| Real searches | `tests/test_search_alerts.py`, `tests/test_incidents.py` |
| Filters in the web app | `tests/e2e_tests/incidents_alerts_tests/` |

I ran the 39 cases for all three databases, and all 117 results were as expected. A new case needs only an entry in the JSON file.

**No tests were found for:** colons in values, empty lists, the values of yes-or-no filters, time ranges within one day, `<=` on the highest word together with `||`, `%` and `_` in `contains`, unsupported functions, or `facets_query_builder` on its own. Add tests before changing any of these.

```bash
poetry run pytest tests/cel_to_sql tests/test_search_alerts.py --non-integration
```

## Before you change something

1. **Test the SQL on a real database, not only its text.** Several faults here come from SQL that looks right.
2. **Keep the three databases in step.** The same method exists in each class, and users expect the same results.
3. **Compare with `celpy`.** Rules and workflow triggers check the same expressions in memory, and [already differ](../class/rulesengine.md#two-ways-of-reading-cel) in places.
4. **Field names are saved** in saved views, in user-made filters and in links. Renaming one breaks them. For alerts, this gives an empty list instead of an error.
5. **Bulk changes use this too.** `batch_enrich_alerts` changes up to 1,000 alerts that match a filter, so a filter that matches too much changes too much.

## Traceability

**Previous:** [Classes: cel_to_sql](../class/cel_to_sql.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-07](../00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [`BaseCelToSqlProvider`](../class/cel_to_sql.md#diagram-1-from-cel-to-sql), [`PropertiesMetadata`](../class/cel_to_sql.md#diagram-3-which-field-is-in-which-column), [`BaseFacetsQueryBuilder`](../class/cel_to_sql.md#diagram-4-counting-filter-values) | [Translating a filter](#diagram-1-translating-a-filter), [comparing values](#comparing-values), [counting](#counting-filter-values), [user text in the SQL](#where-user-text-enters-the-sql) | `keep/api/core/cel_to_sql`, `keep/api/core/facets_query_builder` |

**Not covered:** `SearchEngine` (UC-07) has [its own low-level design](searchengine.md). Saved views and live updates are also part of UC-07. They are described in [Monitor and find alerts](../sequence/monitor-alerts.md), but have no low-level design.

## Sources

| Element | Source |
|---|---|
| Translating a filter | `keep/api/core/cel_to_sql/sql_providers/base.py:108`, `:189` |
| One comparison | `keep/api/core/cel_to_sql/sql_providers/base.py:267`, `:413` |
| Reading dates and numbers | `keep/api/core/cel_to_sql/cel_ast_converter.py:29`, `:352` |
| Unsupported functions | `keep/api/core/cel_to_sql/cel_ast_converter.py:273`, `:310` |
| Ordered words | `keep/api/core/cel_to_sql/properties_mapper.py:240` |
| Finding a field | `keep/api/core/cel_to_sql/properties_metadata.py:121`, `:222` |
| JSON fields | `keep/api/core/cel_to_sql/sql_providers/sqlite.py:16`, `keep/api/core/cel_to_sql/sql_providers/mysql.py:22`, `keep/api/core/cel_to_sql/sql_providers/postgresql.py:22` |
| Sorting | `keep/api/core/cel_to_sql/sql_providers/base.py:143`, `:157` |
| Counting | `keep/api/core/facets_query_builder/base_facets_query_builder.py:26`, `keep/api/core/facets.py:57` |
| Values of yes-or-no filters | `keep/api/core/facets.py:32`, `:51` |
| Limit of 50 | `keep/api/core/facets.py:23`, `keep/api/core/facets_query_builder/mysql.py:43`, `keep/api/core/facets_query_builder/postgresql.py:57` |
| Where the text is used | `keep/api/core/alerts.py:305`, `keep/api/core/incidents.py:302`, `keep/api/core/workflows.py:208`, `keep/api/core/facets_query_builder/base_facets_query_builder.py:130` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on reading the test names and the 39 cases.
- **What PostgreSQL and MySQL would do** follows from the SQL text made for them. Neither was run.
- **What the web app does with two choices of the same value** (question 6) comes from reading its code.

## Open questions

Questions 1 to 3 and 6 were tested by running the project's code on a temporary SQLite database. The rest come from reading the code. More questions are in [Classes](../class/cel_to_sql.md#open-questions).

1. **Should severity sort by importance?** (UC-07) It sorts alphabetically, so sorting the alert list by severity doesn't put the worst alerts together.
2. **Should the filter panel show the most common values?** (UC-07) With more than 50 values, some are left out without a notice, and they can be the most common ones.
3. **Should `==` and `in` compare in the same way?** (UC-07) The filter panel uses `in`, and typed filters often use `==`, so the same choice can give different results for yes-or-no fields and numbers.
4. **Does `in` with numbers work on PostgreSQL?** (UC-07) The SQL compares text with a number, which PostgreSQL normally rejects. This matters for user-made filters on number fields.
5. **Should a missing yes-or-no field count as false?** (UC-07) `flag == false` finds alerts without the field, while `note != 'y'` leaves out alerts without a `note`. Users may expect both to work alike.
6. **Should yes-or-no filters work for workflows and incidents?** (UC-07, UC-11, UC-13) Both choices of "Enabling status" and "Linked incident" have the value `false` (`keep/api/core/facets.py:52`). The web app builds its filter from that value, so choosing "disabled" would ask for enabled workflows, and hiding one choice would hide both. MySQL also returns numbers, so it is probably affected. PostgreSQL turns the value into text first, and shouldn't be.
7. **Should one odd value break a number filter on PostgreSQL?** (UC-07) `num > 9` converts the field of every alert to a number. PostgreSQL stops with an error if one alert has text there that isn't a number, such as `n/a`.
