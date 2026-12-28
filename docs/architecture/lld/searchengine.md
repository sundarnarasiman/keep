# Low-level design: searchengine

> Reverse engineered from commit `691e4448` on 2026-12-28.

## Summary

This is the guide for changing the code that searches alerts outside the alert pages: `SearchEngine` in `keep/searchengine`, and `ElasticClient` in `keep/api/core/elastic.py`, which keeps a copy of the alerts in Elasticsearch. `SearchEngine` searches either Keep's database or Elasticsearch, depending on the settings. Elasticsearch is optional and off by default. The most important things to know are that the two searches read different queries, that the alert pages don't use this class, and that alerts can be lost while Elasticsearch is on but can't be reached. The tests compare both searches, but not failures or time limits.

Read these first:

- [Monitor and find alerts](../sequence/monitor-alerts.md) for the order in which things happen, and [where Elasticsearch is used](../sequence/monitor-alerts.md#where-elasticsearch-is-used).
- [Classes](../class/rulesengine.md#diagram-1-rulesengine-and-its-callers) for how `SearchEngine` and `RulesEngine` are connected.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `SearchEngine.search_alerts` | Chooses the database or Elasticsearch, and searches there | Serve the alert pages. They use `query_last_alerts` directly |
| `SearchEngine.search_alerts_by_cel` | Always searches the database | Report an unreachable database (see [Error handling](#error-handling)) |
| `SearchEngine.search_preset_alerts` | Counts alerts for saved views | **Nothing calls it.** The same is true for `_get_last_alerts` and `rule_engine`, which only it uses |
| `ElasticClient` | Writes, changes and searches alerts in Elasticsearch | Delete old alerts, or try again after an error |
| `scripts/migrate_to_elastic.py` | Copies the alerts of the past year to Elasticsearch | Run by itself. Someone has to start it |

## Who calls it

| Caller | Method | Limit | Time limit |
|---|---|---|---|
| `POST /alerts/search` | `search_alerts` | `query.limit`, by default 1,000 | `query.timeframe`, by default none |
| `GET /preset/{name}/alerts` | `search_alerts` | 1,000 | None |
| Workflow steps of the `keep` provider, version 2 | `search_alerts_by_cel` | 100, unless `limit` is set | `time_delta`, by default 1 day |
| Alerts created by workflows, to find the existing ones | `search_alerts_by_cel` | 1,000 | None |

## Diagram 1: Where a search runs

```mermaid
flowchart TB
    start(["search_alerts"])
    on{"ELASTIC_ENABLED<br/>is true?"}
    single{"Only one tenant?"}
    mode{"search_mode of<br/>the tenant?"}
    cel["search_alerts_by_cel<br/>uses cel_query"]
    sql["_search_alerts_by_sql<br/>uses sql_query"]
    db["query_last_alerts"]
    es["ElasticClient.search_alerts<br/>translate, then search"]
    dto(["List of AlertDto"])
    err(["Error"])

    start --> on
    on -->|"no"| cel
    on -->|"yes"| single
    single -->|"yes"| sql
    single -->|"no"| mode
    mode -->|"internal, or not set"| cel
    mode -->|"elastic"| sql
    mode -->|"anything else"| err
    cel --> db --> dto
    sql --> es --> dto
```

The choice is made when the object is created. "Only one tenant" means the fixed tenant `keep`.

## Diagram 2: How the copy in Elasticsearch is kept up to date

```mermaid
flowchart LR
    event["New event<br/>process_event"]
    repeat["Exact repeat<br/>process_event"]
    user["User changes an alert<br/>routes/alerts.py"]
    wf["Workflow adds details<br/>BaseProvider"]
    link["Alerts added to an incident<br/>or removed, IncidentBl"]
    expiry["Dismissal ends<br/>DismissalExpiryBl"]
    enrich["EnrichmentsBl<br/>enrich_entity"]
    index["index_alert,<br/>index_alerts"]
    change["enrich_alert<br/>read, change, write"]
    es[("Elasticsearch")]

    event --> index
    repeat --> enrich
    user --> enrich
    user --> index
    wf --> enrich
    link --> index
    expiry --> index
    enrich --> change
    change --> index --> es
```

## Data structures

| Data | Where | Notes |
|---|---|---|
| `PresetSearchQuery` | `keep/api/models/db/preset.py` | `cel_query` (text), `sql_query` (`sql` and `params`), `limit`, `timeframe`. Can't be changed after it is created |
| Index | `keep-alerts-<suffix>` with one tenant, otherwise `keep-alerts-<tenant id>` | Created by Elasticsearch when the first alert is written |
| Document | One for each fingerprint | The whole `AlertDto`. A new event replaces it, so there is no history |
| `severity` in a document | A number from 1 (`low`) to 5 (`critical`) | So that it can be sorted. Changed back to a word when read |

**The two searches read different queries.** The database uses only `cel_query`, and Elasticsearch only `sql_query`. Nothing checks that they mean the same. The web app makes both from the same filter.

## Algorithms

### Searching the database

1. If there is a time limit, add `timestamp >= '<time>'` to the CEL, with brackets around the rest.
2. Call `query_last_alerts`, which [translates the CEL to SQL](cel_to_sql.md). The newest events come first.
3. Turn the rows into `AlertDto`. **An alert that can't be read is left out, but still counts towards the limit.** In the test, a search with `limit` 1 returned nothing, because the newest alert was unreadable.

### Searching Elasticsearch

1. Fill the values from `params` into the SQL (see [question 7](#open-questions)).
2. Add the time limit, the order (`lastReceived`, newest first) and the limit.
3. `preprocess_cel_expression` turns severities into numbers.
4. Elasticsearch translates the SQL into its own query language, and Keep then runs the result. This takes two requests. The comment in the code says that SQL alone can't handle lists.
5. Add the deleted mark and the person in charge from the database.

What the tests showed for the SQL that Keep sends:

| Request | Result |
|---|---|
| `severity >= 'high'` | `severity >= 4`, as intended |
| `severity in ('high', 'low')` | **Not turned into numbers.** The documents hold numbers, so this should find nothing |
| A time limit, but no filter | **Invalid SQL:** there is an `and`, but no `where` |
| A time limit of 86,400 | `now() - 86400s`. This isn't the way Elasticsearch writes time spans, so it probably fails |

### Time limits

`timeframe` means different things:

| Where | Unit |
|---|---|
| Database search | Days |
| Elasticsearch search | Seconds |
| Web app, `POST /alerts/search` | Seconds, but **the server ignores it**: the app sends it next to `query`, and only `query.timeframe` is used |

**In workflows, a `timerange` is cut to whole days.** In the test, 36 hours became 1 day, and 12 hours became 0, which means **no time limit at all**. `time_delta` can be a fraction: 0.5 worked as half a day.

## Configuration

| Setting | Default | Effect |
|---|---|---|
| `ELASTIC_ENABLED` | `false` | Turns Elasticsearch on |
| `ELASTIC_HOSTS` | Not set | Addresses, separated by commas. Without it, creating the client fails |
| `ELASTIC_USER`, `ELASTIC_PASSWORD` | Not set | Login. Used even if an API key is set too |
| `ELASTIC_API_KEY` | Not set | Used only without a user and password |
| `ELASTIC_INDEX_SUFFIX` | Not set | Required with one tenant |
| `ELASTIC_VERIFY_CERTS` | `true` | Checks the server's certificate |
| `ELASTIC_REFRESH_STRATEGY` | `true` | When a written alert can be found. With `true`, at once |
| `search_mode` in the tenant's `configuration` | Not set | With several tenants: `elastic` or `internal`. With `internal`, alerts are still written to Elasticsearch, but searched in the database |
| `TENANT_CONFIGURATION_RELOAD_TIME` | 5 minutes | How long a changed `search_mode` can take to work |

`ELASTIC_VERIFY_CERTS` and `ELASTIC_REFRESH_STRATEGY` aren't in Keep's documentation. The check for missing login details never triggers: without any, Keep starts and connects without a login.

**After turning Elasticsearch on,** it contains only alerts that arrive or change from then on. Run `scripts/migrate_to_elastic.py` for the older ones. Its comments also ask to prepare the index first.

## Error handling

| What happens | Database search | Elasticsearch search |
|---|---|---|
| The server can't be reached | **An empty list**, as if there were no alerts | Error 500 |
| A mistake in the filter | **Error 500** in `POST /alerts/search`. The route catches another type of error than the one raised. `POST /alerts/query` answers 400 | Error 500 |
| No alert was ever written | Empty list | Empty list |
| `sql_query` without `sql` and `params` | Not used | Error 500. A saved view made through the API with only CEL has this problem |
| `timeframe` of 1,000,000 days | Error 500 | Not checked |

### When Elasticsearch can't be reached while alerts are written

| Action | Effect |
|---|---|
| New event | Logged. The alert is saved, and processing continues |
| **Exact repeat of an alert** | **The whole delivery fails.** In the test, a new alert in the same delivery wasn't saved. Both alerts were recorded as failed |
| User or workflow changes an alert | The change is saved in the database, then an error is raised |
| Alerts added to or removed from an incident | The change is saved, then [an error reaches the user](incident.md#error-handling) |

Nothing repairs the copy afterwards. An alert is corrected when its next event arrives, or when the script is run again.

If only the document is missing, `enrich_entity` logs it and continues.

## Concurrency and speed

- Every `SearchEngine` and every `EnrichmentsBl` creates its own `Elasticsearch` client, so connections aren't reused between requests.
- **`POST /alerts/search` blocks the whole API process while it searches,** because the route is `async` but the search isn't. `GET /preset/{name}/alerts` runs in a thread and doesn't have this problem.
- `enrich_alert` reads a document, changes it and writes it back without a lock. If two changes happen at once, one can be lost in Elasticsearch, but not in the database.
- A new event replaces the whole document. In the test, `incident` was empty afterwards, until the alert's incidents change again.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| A place to search | `SearchMode`, `SearchEngine.__init__` and `search_alerts` | Decide which of the two queries it reads |
| A new change to alerts | Also call `ElasticClient.index_alert` | Catch its errors, so that an outage doesn't undo or block the change |
| A field to search | `AlertDto` | Elasticsearch chooses a type from the first value. A later value of another type is refused |

## Tests

| Area | Tests |
|---|---|
| The same filter in both places | `tests/test_search_alerts.py` |
| Time limit in days | `tests/test_search_alerts.py` (`test_search_alerts_by_cel`) |
| Time ranges of the `keep` provider | `tests/test_keep_provider_time_delta.py` |
| Added details in Elasticsearch | `tests/test_search_alerts.py` (`test_alerts_enrichment_in_search`), `tests/test_enrichments.py` |
| Dismissed alerts in searches | `tests/test_dismissal_expiry_bug.py` |

**No tests were found for:** an Elasticsearch outage, a time limit in Elasticsearch, `search_mode` for single tenants, a mistake in the filter of `POST /alerts/search`, `search_preset_alerts`, or a saved view without SQL.

```bash
poetry run pytest tests/test_search_alerts.py tests/test_keep_provider_time_delta.py --non-integration
```

The tests that compare both searches need Docker, which starts Elasticsearch.

## Before you change something

1. **Decide whether Elasticsearch is still needed.** The alert pages don't use it, so turning it on costs reliability and brings little.
2. **`search_alerts_by_cel`:** workflows that create alerts use it to find the existing ones. If it returns too few, alerts may not be resolved.
3. **The shape of `sql_query`:** it is stored in saved views, and nothing converts old ones.

## Traceability

**Previous:** [Classes: rulesengine](../class/rulesengine.md), which includes `SearchEngine` · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-07](../00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [`SearchEngine`](../class/rulesengine.md#diagram-1-rulesengine-and-its-callers) | [Where a search runs](#diagram-1-where-a-search-runs), [algorithms](#algorithms), [error handling](#error-handling) | `keep/searchengine`, `keep/api/core/elastic.py` |

**Also used by:** workflow steps that read alerts ([UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents)). See [Run workflows](../sequence/run-workflows.md).

**Not covered:** saved views and live updates (UC-07) are described only in [Monitor and find alerts](../sequence/monitor-alerts.md).

## Sources

| Element | Source |
|---|---|
| Choosing where to search | `keep/searchengine/searchengine.py:34`, `keep/api/core/elastic.py:29` |
| Database search | `keep/searchengine/searchengine.py:84`, `:101`, `keep/api/core/alerts.py:372` |
| Elasticsearch search | `keep/searchengine/searchengine.py:126`, `:144`, `keep/api/core/elastic.py:165` |
| Unused search for saved views | `keep/searchengine/searchengine.py:184` |
| Settings of the client | `keep/api/core/elastic.py:53`, `:64`, `:70`, `:77` |
| Writing and changing documents | `keep/api/core/elastic.py:203`, `:227`, `:262` |
| Settings for each tenant | `keep/api/core/tenant_configuration.py:45` |
| Callers | `keep/api/routes/alerts.py:1309`, `keep/api/routes/preset.py:474`, `keep/providers/keep_provider/keep_provider.py:123`, `:199`, `:377` |
| Writers | `keep/api/tasks/process_event_task.py:171`, `:509`, `keep/api/bl/enrichments_bl.py:819`, `keep/api/routes/alerts.py:980`, `:1136`, `:1258`, `keep/api/bl/incidents_bl.py:172`, `keep/api/bl/dismissal_expiry_bl.py:269` |
| Time limit sent by the web app | `keep-ui/utils/hooks/useSearchAlerts.ts:41`, `keep/api/models/search_alert.py:8` |
| Unreadable alerts | `keep/api/utils/enrichment_helpers.py:239` |

## Inferred

- **What Elasticsearch does with the SQL** follows from its documented syntax and from the numbers in the documents. No Elasticsearch server was run.
- **A field's type is chosen from its first value.** This is how Elasticsearch works by default, not something in Keep's code.
- **Lost changes and blocked requests** (under "Concurrency and speed") follow from reading the code.
- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on reading the test names and searching for the terms.

## Open questions

Questions 1 to 5 were tested by running Keep's own code on a temporary SQLite database, with a stand-in for Elasticsearch.

1. **Should an Elasticsearch outage be able to lose alerts?** (UC-02, UC-07) Exact repeats update the time of the alert, and with it the document. An error there isn't caught (`keep/api/tasks/process_event_task.py:171`, `keep/api/bl/enrichments_bl.py:825`), so the whole delivery fails. Tools such as Alertmanager repeat alerts regularly, so this would happen often during an outage. It affects only installations with `ELASTIC_ENABLED=true`.
2. **Should a short time range in a workflow mean "no limit"?** (UC-13) A `timerange` under 24 hours is cut to 0 days (`keep/providers/keep_provider/keep_provider.py:98`), so a step that asks for the last 12 hours gets alerts of any age.
3. **Should the time limit of `POST /alerts/search` work?** (UC-07) The one from the web app is ignored. If it were used, the database would read its seconds as days (`keep/searchengine/searchengine.py:102`).
4. **Should a mistake in a filter give a clear answer?** (UC-07) `POST /alerts/search` expects `CELParseError` (`keep/api/routes/alerts.py:1316`), but the search raises `CelToSqlException`. The user gets "Failed to search alerts" instead of the position of the mistake.
5. **Should a saved view without SQL work with Elasticsearch?** (UC-07) Nothing requires the SQL when a view is saved through the API, and the search then fails (`keep/searchengine/searchengine.py:138`).
6. **Can the unused code be deleted?** (UC-07) `search_preset_alerts`, `_get_last_alerts`, `rule_engine` and `ElasticClient.run_query` have no other use.
7. **How should values be put into the SQL for Elasticsearch?** (UC-07) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
