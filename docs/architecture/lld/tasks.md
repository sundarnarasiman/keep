# Low-level design: tasks

> Reverse engineered from commit `3609f5ae` on 2026-12-26. Checked again against commit `757f56bf` on 2026-12-28.

## Summary

This is the guide for changing the code that processes incoming alerts: `keep/api/tasks`, and the classes it hands work to, `AlertDeduplicator`, `EnrichmentsBl` and `MaintenanceWindowsBl`. It covers which failures lose an alert and which don't, how repeats, extraction and mapping work in detail, settings, threads and tests. The most important things to know are that everything before "save" can lose the alert, that saving happens in several separate steps, that a database conflict can leave an old alert as the current one, and that every alert in Keep passes through `process_event`. The tests cover the individual classes well, but not failures, retries or the watcher's loop.

Read these first:

- [Receive an alert](../sequence/receive-alerts.md) for the order in which things happen.
- [Classes](../class/tasks.md) for how the code is organised.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `process_event` | Formats a message, runs the steps in order, records failures | Decide what each step does |
| `process_incident` | Creates or updates imported incidents, and links their alerts | Tell browsers directly |
| `process_topology` | Replaces a provider's services and dependencies, and creates or updates its applications | Keep anything from the earlier import |
| `async_process_watcher` | Runs the maintenance and dismissal checks regularly | Anything else on a schedule |
| `AlertDeduplicator` | Compares an alert with the last one saved | Calculate the fingerprint |
| `EnrichmentsBl` | Runs extraction and mapping rules, saves added details | Save the alert |

## Diagram 1: What a failure does

```mermaid
flowchart TB
    receive(["process_event starts"])
    pre["Extraction before formatting"]
    format["format_alert"]
    mw["Maintenance windows"]
    dedup["Deduplication"]
    save["Save each alert"]
    last["set_last_alert"]
    map["Mapping rules"]
    resolve["Resolve incidents"]
    fields["bulk_upsert_alert_fields"]
    rest["Elasticsearch, workflows,<br/>correlation, browsers"]
    done(["Finished"])
    skip["Logged, and the next step runs"]
    failed["The whole delivery fails<br/>saved as AlertRaw with error"]

    receive --> pre --> format --> mw --> dedup --> save --> last --> map --> resolve --> fields --> rest --> done
    pre -.->|"error"| skip
    map -.->|"error"| skip
    resolve -.->|"error"| skip
    rest -.->|"error"| skip
    format -.->|"error"| failed
    mw -.->|"error"| failed
    dedup -.->|"error"| failed
    save -.->|"error"| failed
    last -.->|"deadlock or lock timeout"| skip
    last -.->|"other error"| failed
    fields -.->|"error"| failed
```

Solid arrows show the normal order, and dashed arrows show errors. If one alert in a delivery fails, the alerts after it aren't processed. Alerts before it may already be saved.

**`set_last_alert` can fail without anyone noticing.** It tries again after a deadlock, but after 3 attempts it carries on as if it had worked. It doesn't try again after other operational errors, such as a lock timeout, and carries on in the same way. In the tests, the new alert was saved in `alert`, but Keep still showed the previous one as current. The next event for that alert corrects this. See [question 7](#open-questions).

## Diagram 2: How a mapping rule finds its row

This is `check_if_match_and_enrich` for rules with a table of rows (type `csv`).

```mermaid
flowchart TB
    start(["Alert and rule"])
    has{"Does the alert have the<br/>fields of any matcher?"}
    row["Take the next row"]
    left{"Any rows left?"}
    test{"All fields of any matcher fit?<br/>regex search, or equal"}
    add["Copy the other columns<br/>to the alert, and save them"]
    yes(["Enriched"])
    no(["Not enriched"])

    start --> has
    has -->|"no"| no
    has -->|"yes"| left
    left -->|"no"| no
    left -->|"yes"| row --> test
    test -->|"no"| left
    test -->|"yes"| add --> yes
```

## Data passed between steps

| Data | Set by | Used by |
|---|---|---|
| `AlertDto.fingerprint` | The provider class, a custom rule, or the request | Every later step |
| `AlertDto.alert_hash` | `AlertDeduplicator` | Saved in `alert` and `lastalert`, and compared next time |
| `isFullDuplicate`, `isPartialDuplicate` | `AlertDeduplicator` | `process_event`, to leave out full duplicates |
| `event_id` | After saving, the ID in `alert` | Workflows, enrichment events |
| `previous_status` | `MaintenanceWindowsBl`, with recovery on | The watcher and `RulesEngine` |
| `firingCounter`, `unresolvedCounter` | Before saving, from the previous alert | The web app and rule thresholds |

`alert_hash` and `previous_status` aren't declared in `AlertDto`. They work because it accepts extra fields.

## Algorithms

### Finding repeats

1. Remove the ignored fields. By default, only `lastReceived` is ignored. **If a rule ignores a field inside another, such as `labels.ts`, and an alert doesn't have it, the whole delivery fails.** See [question 6](#open-questions). A missing main field is only logged.
2. Calculate a hash of everything that is left, with the keys in order.
3. Compare it with the hash in `lastalert` for the same fingerprint:
   - Same hash: full duplicate.
   - Different hash: partial duplicate.
   - No earlier alert: new.

- The hashes are read once for the whole delivery. Two identical alerts in one delivery are therefore both saved.
- Only the last event counts. The pattern A, B, A is saved three times.
- The hash includes `id`. See [question 2](../sequence/receive-alerts.md#open-questions) about alerts without one.

### Extraction rules

1. Take the rules in order of priority, highest first. Rules marked `pre` run before formatting, and the rest after.
2. Read the attribute, check the condition, and search with the regular expression.
3. Each named group becomes a field on the alert. `source` is never replaced.

Rules that run before formatting change the message itself. At that point there is usually no fingerprint, so the added fields aren't also saved as an enrichment.

Things to know when writing rules, from the tests:

- **A condition that uses a field the alert doesn't have raises an error.** The remaining rules are skipped. Fields found by earlier rules aren't saved in the alert itself, only as an enrichment.
- **An optional group that finds nothing empties the field.** With `(?P<team>...)?`, an alert that already had a `team` lost it.
- **Any field except `source` can be replaced,** including `severity` and `fingerprint`. A new fingerprint makes it a different alert, after the check for repeats has already run.

### Mapping rules

I ran `check_if_match_and_enrich` on an alert with the service `webhook`, unless noted:

| Rows, in order | Result |
|---|---|
| `web` → team A, then `webhook` → team B | **Team A.** `web` is found inside `webhook` |
| `^web$` → team A, then `webhook` → team B | Team B |
| `.*` → default team | Default team |
| `*` → default team | **Error: nothing to repeat** |
| `web` → team A, then `*` → default team, for the service `other` | **Error: nothing to repeat** |

- **Values in rows are regular expressions,** and may match any part of the alert's value. The first row that fits wins. A value that isn't a valid expression, such as `db(`, raises an error.
- **Numbers never match,** even if the row and the alert hold the same number. Only text is compared.
- **The `*` wildcard fails** when the alert has a value. The code supports `*`, but only checks for it after trying it as a regular expression.
- **An error stops all remaining mapping rules** for that alert. The alert itself is already saved.
- The added fields are saved as a permanent enrichment, so they stay on the alert when new events arrive.
- **Rules of type `topology`** look for a service on the map instead of a row, and add its details.
- **Multi-level rules** look up each value of a list in the alert. They need an exact match, not an expression.
- `condition` and `override` are stored with each rule, but no code was found that uses them.

### Maintenance windows

1. Skip windows whose `ignore_statuses` include the alert's status. By default these are `resolved` and `acknowledged`.
2. The first window whose CEL matches decides the result:
   - `suppress` off: the alert is dropped, and only an activity entry is kept.
   - `suppress` on: the alert continues, with a different status.

**Filters on `severity` never match,** and a mistake in a window's CEL makes every delivery fail. See the [class document](../class/tasks.md#open-questions), questions 5 and 6.

### Replacing a service map

`process_topology` deletes the provider's dependencies and services, saves, and then creates the new ones. Between the two saves, the services are missing for other users. An empty import changes nothing. See also [question 1](../03-database-model.md#open-questions) in the database model.

## Configuration

Settings for the main flow are in [Receive an alert](../sequence/receive-alerts.md#settings-that-change-this-flow). These are the others:

| Setting | Default | Effect |
|---|---|---|
| `KEEP_CUSTOM_DEDUPLICATION_ENABLED` | `true` | Uses custom deduplication rules |
| `KEEP_DEDUPLICATION_DISTRIBUTION_ENABLED` | `true` | Records statistics for each check |
| `KEEP_ENRICHMENT_DISABLED` | `false` | Turns off extraction and mapping. See [question 2](../class/tasks.md#open-questions) in the class document |
| `KEEP_CALCULATE_START_FIRING_TIME_ENABLED` | `true` | Calculates start times and counters |
| `ELASTIC_ENABLED` | `false` | Also saves alerts to Elasticsearch. [Alerts can be lost while it can't be reached](searchengine.md#when-elasticsearch-cant-be-reached-while-alerts-are-written) |
| `WATCHER`, `MAINTENANCE_WINDOWS` | `false` | Runs the watcher when Redis is off. `MAINTENANCE_WINDOWS` works only together with `MAINTENANCE_WINDOW_STRATEGY=recover_previous_status` |
| `KEEP_WATCHER_LAPSED_TIME` | 60 seconds | Time between checks without Redis. With Redis they run once a minute, and [values above 60 cause a problem](../class/tasks.md#open-questions) |
| `PUSHER_POLLING_INTERVAL` | 15 seconds | Shortest time between browser messages of one type |

Most switches in `process_event_task.py` are compared with the exact text `true`, so `True` or `1` turns them off.

## Error handling

- **Failed deliveries** are saved in `alertraw`, and shown to users as failed alerts. The full error is kept only if it came from formatting. Otherwise, users see a general message, and the details are in the log. If the database can't be reached, this entry can't be saved either, and only the log shows the failure.
- **Retries** happen only in ARQ workers: up to 5 attempts, waiting 5 seconds longer each time. Each failed attempt adds its own entry to `alertraw`, so one message can appear there several times.
- **`process_event` never raises an error outside ARQ.** It returns nothing instead, so callers such as `process_incident` can't tell a failure from a duplicate.
- **`process_incident`** handles all incidents in one `try`. If one can't be saved, the ones after it are skipped.
- **The watcher** without Redis catches only a lock timeout. Any other error ends the loop until the API restarts.

## Concurrency

- Deliveries run in up to 5 threads per process, and nothing keeps alerts for one fingerprint in order. `set_last_alert` protects `lastalert`, by locking the row and ignoring events that Keep created earlier. It doesn't compare the tool's own time, `lastReceived`.
- Two deliveries of the same new alert can both be saved, because each reads the hash before the other has written it.
- **If two processes save the first event of an alert at the same moment,** both save it in `alert`, but only one can create the `lastalert` row. The other delivery fails, and its remaining alerts aren't processed. See [question 8](#open-questions).
- `EnrichmentsBl` must not be shared between threads. It keeps a database session and a list of log lines.
- `NotificationCache` is shared without a lock. At worst, a message is sent twice.
- **The watcher's lock file blocks the whole API process.** See [question 1](../class/tasks.md#open-questions) in the class document.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| A step for every alert | `__handle_formatted_events` | Catch errors, or a failure loses the delivery. Decide whether it runs before or after saving |
| A step only for new alerts | After deduplication | Full duplicates have already been removed |
| A type of mapping | `check_if_match_and_enrich`, and `MappRuleDtoBase` | An unknown type does nothing, without an error |
| A regular check | `async_process_watcher` | It must be added in both branches, with and without Redis |
| A field on every alert | `AlertDto` | It becomes part of the hash, so all alerts look changed once |

## Tests

| Area | Tests |
|---|---|
| Extraction, mapping, enrichments | `tests/test_enrichments.py` |
| Deduplication and its rules | `tests/deduplication/` |
| Maintenance windows and recovery | `tests/test_maintenance_windows_bl.py` |
| Dismissals ending | `tests/test_dismissal_expiry_bug.py` |
| Counters | `tests/test_counting_integration.py` |
| Database sessions of the watcher checks | `tests/test_session_cleanup.py` |
| Alerts created by workflows | `tests/test_keep_provider_notify_alert_none.py` |

**No tests were found for:** failed deliveries saved in `alertraw`, retries, the watcher's loop and lock, `process_incident`, `process_topology`, extraction before formatting for lists, the `*` wildcard in mapping, ignored fields inside another field, database conflicts in `set_last_alert`, or `KEEP_ENRICHMENT_DISABLED`. Add tests before changing any of these.

```bash
poetry run pytest tests/test_enrichments.py tests/deduplication tests/test_maintenance_windows_bl.py --non-integration
```

## Before you change something

1. **The order of steps:** workflows and correlation rely on enrichments being saved first. Rules can use fields added by mapping.
2. **What is included in the hash:** after such a change, the next event of every alert looks new, which can start many workflows at once.
3. **`process_event`'s parameters:** five places call it, listed in [Classes](../class/tasks.md#process_event). Jobs already waiting in Redis still have the old parameters.
4. **`EnrichmentsBl.enrich_entity`:** user actions, workflows and incidents also use it.

## Traceability

**Previous:** [Classes: tasks](../class/tasks.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-02](../00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [`process_event`](../class/tasks.md#diagram-1-the-tasks-and-what-they-use) | [What a failure does](#diagram-1-what-a-failure-does), [error handling](#error-handling), [concurrency](#concurrency) | `keep/api/tasks/process_event_task.py` |
| [UC-04](../00-business-use-cases.md#uc-04-remove-duplicate-alerts) | [`AlertDeduplicator`](../class/tasks.md#diagram-2-finding-repeats) | [Finding repeats](#finding-repeats) | `keep/api/alert_deduplicator` |
| [UC-05](../00-business-use-cases.md#uc-05-add-business-context-to-alerts) | [`EnrichmentsBl`](../class/tasks.md#diagram-3-adding-details) | [Extraction rules](#extraction-rules), [mapping rules](#mapping-rules) | `keep/api/bl/enrichments_bl.py` |
| [UC-06](../00-business-use-cases.md#uc-06-silence-alerts-during-planned-maintenance) | [`MaintenanceWindowsBl`](../class/tasks.md#diagram-4-the-watcher) | [Maintenance windows](#maintenance-windows) | `keep/api/bl/maintenance_windows_bl.py` |
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [`process_incident`](../class/tasks.md#process_incident-and-process_topology) | [Error handling](#error-handling), in part | `keep/api/tasks/process_incident_task.py` |
| [UC-08](../00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [`DismissalExpiryBl`](../class/tasks.md#diagram-4-the-watcher) | [Concurrency](#concurrency), in part | `keep/api/bl/dismissal_expiry_bl.py` |
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [`process_topology`](../class/tasks.md#process_incident-and-process_topology) | [Replacing a service map](#replacing-a-service-map), in part | `keep/api/tasks/process_topology_task.py` |

"In part" means only the background part of the use case is covered.

## Sources

| Element | Source |
|---|---|
| Steps and their error handling | `keep/api/tasks/process_event_task.py:361`, `:705`, `:831` |
| Saving | `keep/api/tasks/process_event_task.py:130`, `:289`, `:309` |
| Field names | `keep/api/tasks/process_event_task.py:480` |
| Text shown for a failure | `keep/api/tasks/process_event_task.py:842` |
| Retries | `keep/api/tasks/process_event_task.py:857` |
| Hash and comparison | `keep/api/alert_deduplicator/alert_deduplicator.py:45`, `:81` |
| Removing ignored fields | `keep/api/alert_deduplicator/alert_deduplicator.py:180` |
| Hashes read once | `keep/api/tasks/process_event_task.py:430` |
| Extraction | `keep/api/bl/enrichments_bl.py:132`, `:249` |
| Mapping | `keep/api/bl/enrichments_bl.py:299`, `:363`, `:429`, `:478`, `:556`, `:577`, `:602` |
| Saving enrichments | `keep/api/core/db.py:1279` |
| Maintenance windows | `keep/api/bl/maintenance_windows_bl.py:48`, `:107` |
| Newest alert | `keep/api/core/db.py:5841` |
| Imported incidents | `keep/api/tasks/process_incident_task.py:47`, `:97` |
| Service maps | `keep/api/tasks/process_topology_task.py:22` |
| Watcher | `keep/api/tasks/process_watcher_task.py:13`, `:65` |
| Threads | `keep/api/routes/alerts.py:86` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on reading the test names and searching for the terms.
- **The effects of parallel deliveries** follow from the order of reads and writes. They weren't tested with real parallel processes. For question 8, the situation was forced.

## Open questions

Questions 1 to 3 were tested by running the methods. Questions 6 to 9 were tested by running `process_event` on a temporary SQLite database, with forced database errors in questions 7 and 8. The rest come from reading the code. More questions are in [Receive an alert](../sequence/receive-alerts.md#open-questions) and [Classes](../class/tasks.md#open-questions).

1. **Should the `*` wildcard work in mapping rules?** (UC-05) It raises an error when the alert has a value, which also stops the remaining mapping rules (`keep/api/bl/enrichments_bl.py:559`, `:602`). Until this is fixed, `.*` does what users probably expect.
2. **Should mapping values match only part of a name?** (UC-05) A row for `web` also matches `webhook`, so an alert can get the wrong team. Users may not know that values are regular expressions.
3. **Should extraction before formatting work for lists?** (UC-05) If a tool sends several alerts as a list, these rules raise an `AttributeError` and are skipped (`keep/api/bl/enrichments_bl.py:150`).
4. **Are `condition` and `override` on mapping rules still needed?** (UC-05) They are stored, but nothing seems to read them.
5. **Should one bad alert stop the others in a delivery?** (UC-02) The alerts after it aren't processed, and the whole delivery is saved as failed, including alerts that were already stored.
6. **Should a missing ignored field lose the delivery?** (UC-02, UC-04) With a rule that ignores `labels.ts`, a delivery had one alert with that label and one without. Neither was saved (`keep/api/alert_deduplicator/alert_deduplicator.py:193`). Labels often differ between alerts, so this can easily happen.
7. **Should a failed `set_last_alert` be reported?** (UC-02, UC-07) The code that should raise the error after the last attempt is never reached, because the attempts are counted from 0 (`keep/api/core/db.py:5901`, `:5910`). With real databases, the effect may differ: PostgreSQL may refuse the next step instead.
8. **Should two processes be able to block each other's new alert?** (UC-02) The second one gets a "unique" error, which isn't handled (`keep/api/core/db.py:5881`). In the test, the next alert in that delivery wasn't saved, and no workflows ran for the delivery. With Redis, the retry usually repairs this. Without Redis, there is no retry.
9. **Should one failing extraction rule stop the others?** (UC-05) See [Extraction rules](#extraction-rules). Correlation rules and maintenance windows treat a missing field differently, so users may not expect it (`keep/api/bl/enrichments_bl.py:233`).
