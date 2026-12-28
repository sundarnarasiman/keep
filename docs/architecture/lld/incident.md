# Low-level design: incident

> Reverse engineered from commit `65fe5a1f` on 2026-12-27. Checked again against commit `657b8345` on 2026-12-28.

## Summary

This is the guide for changing the code that manages incidents: `IncidentBl`, `IncidentDto`, `IncidentReportsBl`, and the incident functions in `keep/api/core/db.py`. It covers how an incident's figures are calculated, when an incident resolves by itself, what merging does, and what is left behind when a step fails. The most important things to know are that the figures are calculated by two functions that don't agree, that most changes are saved in several steps, that a database conflict can leave old figures without an error, and that adding alerts to an imported incident always fails halfway. The tests cover the normal cases well, but not imports, the report or failures.

Read these first:

- [Manage an incident](../sequence/manage-incident.md) for the order in which things happen.
- [Classes](../class/incident.md) for how the code is organised.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `IncidentBl` | Runs each change, then tells browsers and workflows | Check permissions |
| Functions in `keep/api/core/db.py` | Save changes, link alerts, calculate figures, merge | Tell anyone |
| `get_last_incidents_by_cel` | Finds incidents for the list and the report | Check who may see them, unless given a list of IDs |
| `IncidentDto` | Carries an incident to the web app, tools and workflows | Check values that come from enrichments |
| `IncidentReportsBl` | Calculates the report from at most 100 incidents | Save anything |

## Diagram 1: Adding alerts to an incident

```mermaid
flowchart TB
    start(["IncidentBl.add_alerts_to_incident"])
    found{"Does the<br/>incident exist?"}
    link["Link the new alerts, commit"]
    figures["Calculate figures, commit"]
    search["Update Elasticsearch,<br/>if it is on"]
    push["Tell browsers"]
    wf["Start workflows: updated"]
    sum["Ask for a summary,<br/>if it is on"]
    done(["Finished"])
    e404(["404"])
    half["Error to the caller.<br/>Alerts stay linked,<br/>figures are old"]
    old["Figures are old,<br/>but no error"]
    late["Error to the caller.<br/>Everything is saved,<br/>but nobody is told"]
    skip["Logged, and the next step runs"]

    start --> found
    found -->|"no"| e404
    found -->|"yes"| link --> figures --> search --> push --> wf --> sum --> done
    figures -.->|"database conflict"| old --> search
    figures -.->|"other error"| half
    search -.->|"error"| late
    push -.->|"error"| skip
    wf -.->|"error"| skip
    sum -.->|"error"| skip
```

If all the alerts are already linked, the two database steps are skipped, but the steps after them still run.

**This is why a database conflict leaves old figures.** `add_alerts_to_incident` is tried again after a conflict such as a deadlock. By then the links are already saved, so the second try finds nothing new and ends without calculating the figures. In the test, an incident had two linked alerts, but a count of 0 and its old severity, and workflows were told so. See open question 7.

## Diagram 2: Resolving automatically

`resolve_incident_if_require` runs when a new event says that an alert is resolved, and after a rule matches.

```mermaid
flowchart TB
    start(["Incident"])
    rule{"resolve_on"}
    all{"Are all alerts<br/>resolved?"}
    first{"Is the alert that fired<br/>first resolved?"}
    last{"Is the alert that changed<br/>longest ago resolved?"}
    save["Set status to resolved, commit"]
    wf["Start workflows,<br/>unless told not to"]
    same(["Nothing changes"])
    done(["Resolved, without end_time"])

    start --> rule
    rule -->|"all_resolved"| all
    rule -->|"first_resolved"| first
    rule -->|"last_resolved"| last
    rule -->|"never"| same
    all -->|"no"| same
    first -->|"no"| same
    last -->|"no"| same
    all -->|"yes"| save
    first -->|"yes"| save
    last -->|"yes"| save
    save --> wf --> done
```

**The check for `last_resolved` isn't what its name says.** See open question 2.

## Algorithms

### Calculating the figures

Each figure is saved on the incident, and calculated again when alerts are added or removed:

| Figure | When alerts are added | When alerts are removed |
|---|---|---|
| `alerts_count` | Counted from the links | Counted from the links |
| `severity` | The highest of the old value and the new alerts. The first alerts replace the old value | The highest of the remaining alerts, or `low` if none are left |
| `affected_services`, `sources` | The new ones are added to the list | Those no longer used are taken out |
| `start_time` | Earliest event in the **whole history** of its alerts | Earliest of the **latest events** of its alerts |
| `last_seen_time` | Latest event | Latest event |

- **Removing any alert can move the start time.** In the test, an incident started at 00:01. After another alert was removed, it started at 01:00, the latest event of the remaining alert.
- **Removing several alerts at once can also remove services that are still in use.** `remove_alerts_to_incident_by_incident_id` goes through the list of services still in use only once, so a later check can miss one. It depends on a random order: with the same data, it happened in 3 of 6 test runs. Sources are handled the same way. See open question 8.
- **Details added in Keep don't count.** The figures use what the tool sent. In the test, a service and a severity in the alert's enrichments didn't reach the incident.
- With `forced_severity`, adding and removing alerts never changes the severity.
- The figures don't change when an alert already in the incident gets a new event.
- Services, sources and severity are read, calculated and written back, so two changes at the same time can lose one of them. The count is calculated inside the update itself.

### Checking whether alerts are resolved

- A status set by a person or a workflow counts before the status sent by the tool.
- An incident with an `alerts_count` of 0 never resolves by itself.
- `first_resolved` and `last_resolved` also look at alerts that were removed from the incident. In the test, an incident resolved because of an alert that was no longer in it.

### Merging

1. Find the destination. If it is missing, stop with an error.
2. For each source: mark it as merged, unlink its alerts, then link them to the destination.
3. If the database reports an operational error, undo the last step and add the source to the failed list. The earlier steps are already saved, so [the alerts can end up in no incident](../sequence/manage-incident.md#merging).

Only the steps above are checked. In the test:

| Request | Result |
|---|---|
| The source is also the destination | **It is marked as merged into itself, and disappears from normal work** |
| The destination was deleted | The alerts move to the deleted incident |
| A source doesn't exist | Ignored. It is in neither the merged nor the failed list |

The web app's merge window doesn't offer the first case.

### Finding incidents

1. Turn the CEL filter into SQL, using the field names in `incident_field_configurations`.
2. Leave out incidents that aren't visible, unless the filter mentions `is_visible`.
3. Leave out candidates, unless they were asked for.

- An unknown field gives an empty list, not an error.
- A `status` in the incident's enrichments counts before its real status, here and in `from_db_incident`.
- **An empty `allowed_incident_ids` means that everything is allowed.** An access rule that finds nothing must not return an empty list.

## Data written

| Table | By | Notes |
|---|---|---|
| `incident` | Every change | Deleting only sets the status, so its alert links stay |
| `lastalerttoincident` | Adding, removing, merging | Removing sets `deleted_at`. The row stays |
| `alertaudit` | Status, assignment, comments, enriching | Its `fingerprint` holds the incident's ID |
| `alertenrichment` | Enriching, and changing the status | For the incident itself by ID, and for its alerts by fingerprint |
| `commentmention` | Comments | One row for each person mentioned |

## Configuration

| Setting | Default | Effect |
|---|---|---|
| `EE_ENABLED`, `REDIS` | `false` | Both are needed to ask for a summary. See open question 4 |
| `MIN_INCIDENT_ALERTS_FOR_SUMMARY_GENERATION` | 5 | A summary needs more alerts than this |
| `OPENAI_API_KEY` | Not set | Adds the most frequent causes to the report, from its 40 newest incidents |
| `OPENAI_MODEL_NAME` | `gpt-4o-2024-08-06` | The model for the report and for AI suggestions |
| `ELASTIC_ENABLED` | `false` | Also updates alerts in Elasticsearch |

## Error handling

- **Browsers and workflows:** errors are logged, and the change counts as successful. Comments are the exception: see [Manage an incident](../sequence/manage-incident.md#comments).
- **Elasticsearch:** an error reaches the user, although the change was already saved.
- **Database:** functions marked `@retry_on_db_error` are tried up to 3 times after a lock, a conflict or a stale row. The comment in the code says that only deadlocks are retried, but every error of these types is. A function that saves in several steps isn't undone completely before the next try.
- **Import:** `process_incident` catches and logs errors while adding alerts, so an incident can be saved without its figures.
- **Status changes:** the alerts are saved before the incident. If the second save fails, only the alerts have changed.
- **OpenAI:** an error stops the whole report.

## Concurrency

- `IncidentBl` belongs to one request and must not be shared between threads.
- Several methods use two database sessions: the one they were given, and one opened by the function they call. The objects from the first session can then be out of date, as in [question 2](../class/incident.md#open-questions) of the class document.
- Inside a merge, all steps must use the same session. A second one would wait forever for the row that the first has locked. A comment in the code warns about this.
- `running_number` is protected by a unique index. If two incidents get the same number, creating the second is tried again.
- Nothing protects against two people changing the same incident. The last change wins.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| An action on an incident | A method in `IncidentBl`, ending with `__postprocess_incident_change` | Pass the live update connection from the route, and record the change with `add_audit` |
| A field | `Incident`, `IncidentDto`, `from_db_incident`, `to_db_incident` and a migration | Forgetting `to_db_incident` loses the field on import |
| A field in filters | `incident_field_configurations` | Severity is a number there |
| A status | `IncidentStatus`, including `get_active` | The web app has its own list |
| A way to resolve | `ResolveOn` and `resolve_incident_if_require` | `check_incident_resolution` and `TopologyProcessor` have their own versions |
| A figure in the report | `IncidentReport` and `get_incident_reports` | Allow for a missing `start_time` or `end_time` |

## Tests

| Area | Tests |
|---|---|
| Adding and removing alerts, figures | `tests/test_incidents.py` |
| Changing the status, merging, splitting | `tests/test_incidents.py` |
| `IncidentBl` methods | `tests/test_incidents.py`, the tests starting with `test_incident_bl_` |
| Separation of tenants when reading | `test_cross_tenant_exposure_issue_2768` in `tests/test_incidents.py` |
| Resolving automatically | `tests/test_auto_resolve_workflow.py`, `tests/test_rules_engine.py` |
| Filtering and sorting in the web app | `tests/e2e_tests/incidents_alerts_tests/test_filtering_sort_search_on_incidents.py` |
| Mentions in comments | `tests/e2e_tests/incidents_alerts_tests/test_mentions_in_incident_comments.py` |

**No tests were found for:** `process_incident`, `override_count`, the incident report, bulk delete, confirming a candidate, removing extra fields, merging that fails, removing alerts with several services at once, a second try in `add_alerts_to_incident`, or `check_incident_resolution` on a deleted incident. `test_incident_resolution_on_edge` covers `last_resolved`, but the order of its alerts gives the same result for the right and the wrong alert. Add tests before changing any of these.

```bash
poetry run pytest tests/test_incidents.py tests/test_auto_resolve_workflow.py --non-integration
```

## Before you change something

1. **`add_alerts_to_incident` in `db.py`:** rules, applications, imports, merging and people all use it.
2. **`IncidentDto`:** workflows read its fields by name, so renaming one breaks users' workflows.
3. **`get_alerts_data_for_incident`:** check every key its callers read. A removed key caused open question 1.
4. **Severity numbers:** they are saved in the database, and used for sorting.
5. **The order of alerts first, then incident, when changing the status:** workflows that start on the incident expect its alerts to be up to date.

## Traceability

**Previous:** [Classes: incident](../class/incident.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-11](../00-business-use-cases.md#uc-11-manage-an-incident-to-resolution) | [`IncidentBl`](../class/incident.md#diagram-1-incidentbl-and-what-it-uses), [`Incident`, `IncidentDto`](../class/incident.md#diagram-2-one-incident-several-forms) | [Adding alerts](#diagram-1-adding-alerts-to-an-incident), [calculating the figures](#calculating-the-figures), [merging](#merging), [error handling](#error-handling) | `keep/api/bl/incidents_bl.py`, `keep/api/core/db.py` |
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [`IncidentBl`](../class/incident.md#diagram-1-incidentbl-and-what-it-uses) | [Error handling](#error-handling), open question 1, in part | `keep/api/tasks/process_incident_task.py` |
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`RulesEngine`, `IncidentBl`](../class/rulesengine.md#diagram-1-rulesengine-and-its-callers) | [Resolving automatically](#diagram-2-resolving-automatically), in part | `keep/api/bl/incidents_bl.py` |
| [UC-10](../00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [`IncidentBl`](../class/incident.md#diagram-1-incidentbl-and-what-it-uses) | [Adding alerts](#diagram-1-adding-alerts-to-an-incident), in part | `keep/api/bl/incidents_bl.py` |
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [`IncidentReportsBl`](../class/incident.md#diagram-4-the-incident-report) | [Finding incidents](#finding-incidents), [error handling](#error-handling), in part | `keep/api/bl/incident_reports.py` |

"In part" means only the steps that use the incident classes are covered.

## Sources

| Element | Source |
|---|---|
| Adding alerts, and the steps after it | `keep/api/bl/incidents_bl.py:127`, `:319` |
| Updating Elasticsearch | `keep/api/bl/incidents_bl.py:172` |
| Asking for a summary | `keep/api/bl/incidents_bl.py:224` |
| Resolving automatically | `keep/api/bl/incidents_bl.py:432`, `keep/api/tasks/process_event_task.py:326` |
| Checking alerts | `keep/api/core/db.py:5449`, `:5533` |
| Linking alerts and figures | `keep/api/core/db.py:4489`, `:4728`, `:4425` |
| Ending early if nothing is new | `keep/api/core/db.py:4555` |
| Merging | `keep/api/core/db.py:4930` |
| Retrying | `keep/api/core/db.py:170` |
| Changing the alerts with the incident | `keep/api/bl/enrichments_bl.py:672` |
| Finding incidents | `keep/api/core/incidents.py:193`, `:379`, `:466` |
| Access list | `keep/api/routes/incidents.py:175`, `keep/api/core/incidents.py:437` |
| Import | `keep/api/tasks/process_incident_task.py:108` |
| Running number | `keep/api/models/db/incident.py:234` |
| Worker functions | `keep/api/arq_worker.py:41` |
| Report | `keep/api/bl/incident_reports.py:96` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on reading the test names and searching for the terms.
- **The effects of changes made at the same time** follow from the order of reads and writes. They weren't tested.

## Open questions

Questions 1 to 3, 5, 7 and 8 were tested by running the project's code on a temporary SQLite database. In question 7, the conflict was forced. The rest come from reading the code. More questions are in [Manage an incident](../sequence/manage-incident.md#open-questions), [Classes](../class/incident.md#open-questions) and the [object model](../04-object-model.md#open-questions).

1. **Should alerts be added to imported incidents?** (UC-03) Imports call `add_alerts_to_incident` with `override_count`, which reads a `count` that `get_alerts_data_for_incident` no longer returns (`keep/api/core/db.py:4615`). It was removed in commit `2ce1baa2` in May 2025.
   - In the test, importing an incident with two new alerts raised a `KeyError`, which is only logged. The alerts were linked, but the incident kept the count, services and times sent by the tool.
   - The steps after it didn't run, so browsers and workflows weren't told about the alerts.
   - If the tool sent a count of 0, the incident would never resolve by itself, because of the check on `alerts_count`.
2. **Which alert should `last_resolved` check?** (UC-09) Users choose it as "Last alert resolved". The query sorts the alerts with the oldest first and takes the first one, so it checks the alert that changed longest ago (`keep/api/core/db.py:5567`). In the test:
   - An older alert was resolved and the latest was still firing: the incident **would resolve**.
   - The latest alert was resolved and an older one was still firing: the incident **would stay open**.
   - Whether this check works on PostgreSQL at all is [question 4 of the object model](../04-object-model.md#open-questions).
3. **Should the start time change when an alert is removed?** (UC-11, UC-15) The two functions use different events, as the [table](#calculating-the-figures) shows. A later start time also makes the time to resolve in the report shorter.
4. **Does anything create the background summary?** (UC-11) `IncidentBl` queues a job named `process_summary_generation`, but no function with that name was found in this repository, and `keep/api/arq_worker.py` doesn't list one. The code also looks for `ee/experimental`, which doesn't exist here. It may be part of a separate edition.
5. **Should an incident be protected from being merged into itself or into a deleted one?** (UC-11) The web app prevents the first case, but the API doesn't.
6. **Where should access limits on incidents apply?** (UC-11) Don't rely on them to keep an incident secret. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
7. **Should a second try calculate the figures?** (UC-11, UC-09) After a database conflict, it returns early because the alerts are already linked (`keep/api/core/db.py:4555`). With a count of 0, the incident also never resolves by itself. Adding another alert later corrects the count and times, but the severity and services then come only from the new alert.
8. **Should services still in use stay on the incident?** (UC-11) `services_existed` and `sources_existed` are query results that can be read only once, but are searched once for each service or source (`keep/api/core/db.py:4838`, `:4843`). A service removed by mistake returns only when an alert with it is added.
