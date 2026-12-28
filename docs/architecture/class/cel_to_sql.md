# Classes: cel_to_sql

> Reverse engineered from commit `5c13a497` on 2026-12-27. Checked again against commit `ccb53b8a` on 2026-12-28.

## Summary

The `keep/api/core/cel_to_sql` module turns a filter written in CEL, such as `severity == 'high'`, into a condition for the database. It works in three steps: read the text into a tree, replace the field names with database columns, and write the tree as SQL. Each supported database has its own class for the last step, because SQLite, MySQL and PostgreSQL handle JSON, dates and lists differently. A neighbouring module, `facets_query_builder`, uses it to count how many alerts match each filter value. The lists of alerts, incidents and workflows all depend on these classes.

This document shows how the code is organised. For the order in which things happen, see [Monitor and find alerts](../sequence/monitor-alerts.md).

## Diagram 1: From CEL to SQL

```mermaid
classDiagram
    class BaseCelToSqlProvider {
        <<abstract>>
        +PropertiesMetadata properties_metadata
        +PropertiesMapper properties_mapper
        +convert_to_sql_str(cel) string
        +convert_to_sql_str_v2(cel) CelToSqlResult
        +get_order_by_expression(sort_options) string
        +get_field_expression(cel_field) string
        +literal_proc(value) string
        +json_extract_as_text(column, path)* string
        +cast(expression_to_cast, to_type)* string
    }
    class CelToSqliteProvider
    class CelToMySqlProvider
    class CelToPostgreSqlProvider
    class CelToAstConverter {
        +convert_to_ast(cel)$ Node
    }
    class PropertiesMapper {
        +map_props_in_ast(abstract_node) tuple
    }
    class PropertiesMetadata {
        +get_property_metadata(prop_path) PropertyMetadataInfo
        +get_property_metadata_for_str(prop_path_str) PropertyMetadataInfo
    }
    class CelToSqlResult {
        +string sql
        +list involved_fields
    }
    class CelToSqlException

    BaseCelToSqlProvider <|-- CelToSqliteProvider
    BaseCelToSqlProvider <|-- CelToMySqlProvider
    BaseCelToSqlProvider <|-- CelToPostgreSqlProvider
    BaseCelToSqlProvider ..> CelToAstConverter : 1. reads the text
    BaseCelToSqlProvider *-- PropertiesMapper : 2. replaces field names
    PropertiesMapper --> PropertiesMetadata : looks up columns
    BaseCelToSqlProvider ..> CelToSqlResult : 3. returns SQL
    BaseCelToSqlProvider ..> CelToSqlException : raises
```

In all diagrams, `$` marks a member that belongs to the class itself instead of one object, and `*` marks a method that each database class must supply. The function `get_cel_to_sql_provider` picks the class for the database in use.

## Diagram 2: The tree

```mermaid
classDiagram
    class Node {
        +string node_type
    }
    class LogicalNode {
        +Node left
        +LogicalNodeOperator operator
        +Node right
    }
    class ComparisonNode {
        +Node first_operand
        +ComparisonNodeOperator operator
        +Node second_operand
    }
    class UnaryNode {
        +UnaryNodeOperator operator
        +Node operand
    }
    class ParenthesisNode {
        +Node expression
    }
    class ConstantNode {
        +any value
    }
    class MemberAccessNode
    class PropertyAccessNode {
        +list path
        +DataType data_type
    }
    class JsonPropertyAccessNode {
        +string json_property_name
        +list property_to_extract
    }
    class MultipleFieldsNode {
        +list fields
        +DataType data_type
    }

    Node <|-- LogicalNode
    Node <|-- ComparisonNode
    Node <|-- UnaryNode
    Node <|-- ParenthesisNode
    Node <|-- ConstantNode
    Node <|-- MemberAccessNode
    Node <|-- MultipleFieldsNode
    MemberAccessNode <|-- PropertyAccessNode
    PropertyAccessNode <|-- JsonPropertyAccessNode
    MultipleFieldsNode "1" o-- "2..*" PropertyAccessNode : first with a value wins
```

`CelToAstConverter` creates all of these except `JsonPropertyAccessNode` and `MultipleFieldsNode`. `PropertiesMapper` adds those two when it replaces field names.

## Diagram 3: Which field is in which column

```mermaid
classDiagram
    class FieldMappingConfiguration {
        +string map_from_pattern
        +list map_to
        +DataType data_type
        +list enum_values
    }
    class PropertiesMetadata {
        +dict known_configurations
        +dict wildcard_configurations
    }
    class PropertyMetadataInfo {
        +string field_name
        +list field_mappings
        +list enum_values
        +DataType data_type
    }
    class SimpleFieldMapping {
        +string map_to
    }
    class JsonFieldMapping {
        +string json_prop
        +list prop_in_json
    }
    class DataType {
        <<enumeration>>
        STRING
        UUID
        INTEGER
        FLOAT
        DATETIME
        BOOLEAN
        OBJECT
        ARRAY
        NULL
    }

    PropertiesMetadata "1" *-- "1..*" FieldMappingConfiguration : built from
    PropertiesMetadata ..> PropertyMetadataInfo : answers with
    PropertyMetadataInfo "1" *-- "0..*" SimpleFieldMapping : a column
    PropertyMetadataInfo "1" *-- "0..*" JsonFieldMapping : a value inside a JSON column
    FieldMappingConfiguration --> DataType
```

## Diagram 4: Counting filter values

```mermaid
classDiagram
    class BaseFacetsQueryBuilder {
        <<abstract>>
        +PropertiesMetadata properties_metadata
        +BaseCelToSqlProvider cel_to_sql
        +build_facets_data_query(facets, facet_options_query)
        +build_facet_subquery(facet_property_path, facet_cel)
    }
    class SqliteFacetsHandler
    class MySqlFacetsQueryBuilder
    class PostgreSqlFacetsQueryBuilder
    class FacetDto {
        +string property_path
        +string name
        +bool is_static
    }
    class FacetOptionsQueryDto {
        +string cel
        +dict facet_queries
    }
    class FacetOptionDto {
        +string display_name
        +any value
        +int matches_count
    }
    class BaseCelToSqlProvider

    BaseFacetsQueryBuilder <|-- SqliteFacetsHandler
    BaseFacetsQueryBuilder <|-- MySqlFacetsQueryBuilder
    BaseFacetsQueryBuilder <|-- PostgreSqlFacetsQueryBuilder
    BaseFacetsQueryBuilder "1" o-- "1" BaseCelToSqlProvider : translates filters
    BaseFacetsQueryBuilder ..> FacetDto : one count query each
    BaseFacetsQueryBuilder ..> FacetOptionsQueryDto : reads
    FacetOptionsQueryDto ..> FacetOptionDto : answered with
```

All counts are joined into one database query. The function `get_facet_options` in `facets.py` runs it and creates the `FacetOptionDto` objects.

## Walkthrough

### Who uses it

| Caller | For | Use case |
|---|---|---|
| `keep/api/core/alerts.py` | Alert list and filter counts | UC-07 |
| `batch_enrich_alerts` route | Changing all alerts that match a filter | UC-08 |
| `keep/api/core/incidents.py` | Incident list and filter counts | UC-11 |
| `keep/api/core/workflows.py` | Workflow list and filter counts | UC-14 |
| `routes/rules.py`, `correlation_rules_provisioning.py` | Only `CelToAstConverter`, to show and check rules | UC-09 |
| `routes/cel.py` | Only `CelToAstConverter`, to check an expression while typing | UC-07 |

Each of the three lists has its own `PropertiesMetadata`. Rules and workflow triggers aren't translated to SQL. They are checked in memory with `celpy`.

### Finding the column

- Exact names are tried first, then patterns with `*`, in the order in which they are listed.
- For alerts, `*` matches any name and looks inside the JSON of the alert. Every name is therefore accepted, even a misspelled one. Incidents and workflows accept only known names.
- A field can have several places. For most alert fields, the added details (`alertenrichment`) come before the original event.
- With `enum_values`, `>` and `<` use the order of the list. This is how `severity > 'low'` works for alerts. Incidents don't have such a list, which is why [severity words find nothing there](incident.md#two-classes-two-severities).

### What the databases do differently

| | SQLite | MySQL | PostgreSQL |
|---|---|---|---|
| Date from an alert's JSON | Compared **as text** | Left to MySQL | Converted to a timestamp |
| `==` on text inside JSON, such as an alert's `name` | Exact | Exact | Exact |
| `==` on text in a column, such as an alert's `source` | Exact | Depends on the collation, usually ignores upper and lower case | Exact |
| `contains` and similar | Ignore case, for English letters | Ignore case | Ignore case |
| Lists | `json_each` | `JSON_CONTAINS` | `@>` on `jsonb` |
| Values for each filter | Limited to 50 in Python | Limited to 50 in SQL | Limited to 50 in SQL |

### What works, and what doesn't

I ran these filters on an alert list in SQLite. The alerts were received on 1 January at 01:00.

| Filter | Result |
|---|---|
| `lastReceived >= '2026-01-01T23:00:00Z'` | **Finds the alerts from 01:00** |
| `lastReceived <= '2026-01-01T02:00:00Z'` | **Finds nothing** |
| `name.contains(':8080')` | **Server error** |
| `name.contains('100%')`, `name.contains('web_1')` | Also find `100 full` and `webA1`. `%` and `_` stand for any text or character |
| `note != 'y'` | Leaves out alerts that have no `note` |
| `severity <= 'critical' \|\| name == 'x'` | **Finds nothing**, although every alert fits |
| `version == '2025-01-20'` | Finds nothing. Text that looks like a date is treated as one |
| `'high' == severity`, value first | **Finds nothing**, although `severity == 'high'` finds two |
| `name == source`, two fields | **Server error** |
| `version == '2025-13-45'`, not a real date | **Server error** |
| `note`, on its own | Finds nothing, although one alert has a `note`. `has(note)` works |

### Which errors users see

- **400:** the text isn't valid CEL, or it compares a calculation, such as `1 + 1 == 2`. Workflows also answer 400 for an unknown field.
- **500:** valid CEL that isn't supported, such as `1 + 1` on its own, `name.matches('x')`, `size(name) > 3`, `'p' in source`, `name in []` or `a ? b : c`. Only the first kind is turned into a `CelToSqlException`.
- **An empty list:** the database rejects the SQL, for alerts. See [question 1](../sequence/monitor-alerts.md#open-questions) in the sequence document. Incidents also give an empty list for an unknown field.

### Leftover code

- `MemberAccessNode` and `MethodAccessNode` are marked in the code as no longer needed. `PropertyAccessNode.is_function_call` and `get_method_access_node` use a `value` field that no longer exists.
- `remap_fields_configurations` has no callers.
- `build_facet_selects` in `facets.py` and `_visit_property_path` in `CelToSqliteProvider` do nothing, and have no callers.

## Traceability

**Previous:** [Monitor and find alerts](../sequence/monitor-alerts.md) · **Next:** [Low-level design](../lld/cel_to_sql.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-07](../00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [Opening the feed and filtering](../sequence/monitor-alerts.md#diagram-1-opening-the-feed-and-filtering) | [`BaseCelToSqlProvider`](#diagram-1-from-cel-to-sql), [the tree](#diagram-2-the-tree), [`PropertiesMetadata`](#diagram-3-which-field-is-in-which-column), [`BaseFacetsQueryBuilder`](#diagram-4-counting-filter-values) | [`cel_to_sql`](../lld/cel_to_sql.md) |

The incident and workflow lists (UC-11 and UC-14) use the same classes in the same way. They are described in their own documents: [`incident`](incident.md) and [`workflowmanager`](workflowmanager.md).

**Participants not shown as classes:** `api/routes/alerts.py` and the "Database" functions in `alerts.py` and `facets.py` aren't classes. `SearchEngine` and `pull_data_from_providers` are described in [`rulesengine`](rulesengine.md) and [Receive an alert](../sequence/receive-alerts.md#pulling).

## Sources

| Element | Source |
|---|---|
| `BaseCelToSqlProvider` | `keep/api/core/cel_to_sql/sql_providers/base.py:43` |
| Database classes | `keep/api/core/cel_to_sql/sql_providers/sqlite.py:14`, `keep/api/core/cel_to_sql/sql_providers/mysql.py:20`, `keep/api/core/cel_to_sql/sql_providers/postgresql.py:20` |
| Choosing the class | `keep/api/core/cel_to_sql/sql_providers/get_cel_to_sql_provider_for_dialect.py:9` |
| `CelToAstConverter` | `keep/api/core/cel_to_sql/cel_ast_converter.py:48` |
| Tree | `keep/api/core/cel_to_sql/ast_nodes.py:10`, `keep/api/core/cel_to_sql/properties_mapper.py:25`, `:55` |
| `PropertiesMapper` | `keep/api/core/cel_to_sql/properties_mapper.py:78` |
| Field mapping | `keep/api/core/cel_to_sql/properties_metadata.py:7`, `:12`, `:19`, `:34`, `:81` |
| `DataType` | `keep/api/core/cel_to_sql/ast_nodes.py:215` |
| Dates | `keep/api/core/cel_to_sql/sql_providers/sqlite.py:65`, `:93`, `keep/api/core/cel_to_sql/cel_ast_converter.py:358` |
| Only the left side is replaced | `keep/api/core/cel_to_sql/properties_mapper.py:182` |
| Errors turned into 400 | `keep/api/routes/alerts.py:226`, `keep/api/routes/incidents.py:204`, `keep/api/routes/workflows.py:230` |
| `BaseFacetsQueryBuilder` | `keep/api/core/facets_query_builder/base_facets_query_builder.py:15` |
| Running the counts | `keep/api/core/facets.py:57` |
| Fields of alerts, incidents, workflows | `keep/api/core/alerts.py:42`, `keep/api/core/incidents.py:40`, `keep/api/core/workflows.py:28` |
| Existing tests | `tests/cel_to_sql/test_cel_to_sql.py`, `tests/cel_to_sql/test_cel_to_ast.py`, `tests/cel_to_sql/test_order_by_exp.py`, `tests/test_assignee_facet_filter.py`, `tests/e2e_tests/incidents_alerts_tests/` |

## Inferred

- **"Leftover code"** is based on comments in the code and on searching for the names in `keep`.
- **How MySQL compares text** comes from its documentation: text taken from JSON is case-sensitive. For ordinary columns, it depends on how the database is set up. MySQL and PostgreSQL weren't run. Only the SQL text made for them was checked.

## Open questions

Questions 1 to 5, 7 and 8 were tested by running the project's alert query on a temporary SQLite database, except where noted.

1. **How should text from users be protected on its way into the SQL?** (UC-07) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
2. **Should time ranges work within one day on SQLite?** (UC-07) SQLite is the default database. Dates in alerts look like `2026-01-01T01:00:00`, but are compared as text with `2026-01-01 23:00:00`, and `T` sorts after a space. The web app uses the same field for its time range, so "last 4 hours" shows all alerts from the start day, and an end time leaves out alerts from the last day.
3. **Should a colon be allowed in a search?** (UC-07) A value such as `:8080` is taken as a placeholder by SQLAlchemy, and the request fails with a server error. This affects ports, and other text where a colon follows a space or a quote.
4. **Should `severity <= 'critical'` keep the rest of an "or"?** (UC-07) A condition that is always true is dropped (`keep/api/core/cel_to_sql/properties_mapper.py:125`). That is right for "and", but wrong for "or", where only the other condition is left.
5. **Should missing fields count as "not equal"?** (UC-07, UC-08) `note != 'y'` leaves out alerts without a `note`. Users who change alerts in bulk by filter may miss some.
6. **Should time zones be respected?** (UC-07) `12:00:00+02:00` becomes `12:00:00`, so the offset is lost. The web app always sends UTC, so this affects filters typed by hand and API users.
7. **Should unsupported expressions give a clear message?** They cause a server error today, and `/cel/validate` doesn't point to the problem either.
8. **Should a filter also work with the value first, or with two fields?** (UC-07) `PropertiesMapper` replaces a field name only on the left side (`keep/api/core/cel_to_sql/properties_mapper.py:182`).
   - `'high' == severity` is valid CEL, but the name `severity` reaches the database unchanged. The database rejects it, and the user sees an empty list.
   - `name == source` causes a server error.
