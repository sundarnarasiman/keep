# Classes: incident

> Reverse engineered from commit `4aeb3296` on 2026-12-27. Checked again against commit `2e9d69ea` on 2026-12-28.

## Summary

There is no single incident module. The classes that manage incidents are `IncidentBl` in `keep/api/bl`, the `Incident` table, and the `IncidentDto` family that carries incidents between the API, tools and workflows. `IncidentBl` is created for each request. It saves changes through functions in `keep/api/core/db.py`, tells browsers and starts workflows. Some actions, such as merging, assigning and commenting, skip it completely. A separate class, `IncidentReportsBl`, calculates the incident report.

This document shows how the code is organised. For the order in which things happen, see [Manage an incident](../sequence/manage-incident.md).

## Diagram 1: IncidentBl and what it uses

```mermaid
classDiagram
    class IncidentBl {
        +string tenant_id
        +string user
        +Session session
        +Pusher pusher_client
        +create_incident(incident_dto, generated_from_ai) IncidentDto
        +update_incident(incident_id, updated_incident_dto, generated_by_ai) IncidentDto
        +change_status(incident_id, new_status, change_by) IncidentDto
        +update_severity(incident_id, severity, comment) IncidentDto
        +add_alerts_to_incident(incident_id, alert_fingerprints)
        +delete_alerts_from_incident(incident_id, alert_fingerprints)
        +delete_incident(incident_id)
        +bulk_delete_incidents(incident_ids)
        +resolve_incident_if_require(incident) Incident
        +query_incidents(tenant_id, cel)$ IncidentsPaginatedResultsDto
        +send_workflow_event(incident_dto, action)
        +update_client_on_incident_change(incident_id)
    }
    class WorkflowManager {
        +insert_incident(tenant_id, incident, trigger)
    }
    class EnrichmentsBl {
        +batch_enrich()
    }
    class ElasticClient {
        +index_alerts(alerts)
    }
    class AuthenticatedEntity {
        +string tenant_id
        +string email
    }
    class IncidentReportsBl
    class AISuggestionBl
    class RulesEngine
    class IncidentDto
    class Incident

    IncidentBl ..> WorkflowManager : announces changes
    IncidentBl ..> EnrichmentsBl : changes alerts with the incident
    IncidentBl ..> ElasticClient : updates search
    IncidentBl ..> AuthenticatedEntity : who changes the status
    IncidentBl ..> IncidentDto : receives and returns
    IncidentBl ..> Incident : changes
    IncidentReportsBl "1" *-- "1" IncidentBl : reads through
    AISuggestionBl ..> IncidentBl : saves approved suggestions
    RulesEngine ..> IncidentBl : resolves and announces
```

In all diagrams, `$` marks a member that belongs to the class itself instead of one object, and parameter lists are shortened.

The callers that aren't classes are the routes in `api/routes/incidents.py`, and the tasks `process_event` and `process_incident`.

## Diagram 2: One incident, several forms

```mermaid
classDiagram
    class IncidentDtoIn {
        +string user_generated_name
        +string assignee
        +string user_summary
        +UUID same_incident_in_the_past_id
        +IncidentSeverity severity
    }
    class IncidentDto {
        +UUID id
        +IncidentStatus status
        +int alerts_count
        +list alert_sources
        +list services
        +dict enrichments
        +string rule_name
        +string name
        +list alerts
        +from_db_incident(db_incident, rule)$ IncidentDto
        +to_db_incident() Incident
    }
    class Incident {
        +UUID id
        +string tenant_id
        +int running_number
        +string status
        +int severity
        +bool forced_severity
        +string resolve_on
        +set_enrichments(enrichments)
    }
    class IncidentStatus {
        <<enumeration>>
        FIRING
        ACKNOWLEDGED
        RESOLVED
        MERGED
        DELETED
        +get_active()$ list
        +get_closed()$ list
    }
    class IncidentSeverity {
        <<enumeration>>
        CRITICAL
        HIGH
        WARNING
        INFO
        LOW
        +from_number(n)$ IncidentSeverity
    }
    class LastAlertToIncident {
        +string fingerprint
        +bool is_created_by_ai
        +datetime deleted_at
    }

    IncidentDtoIn <|-- IncidentDto
    IncidentDto ..> Incident : converts both ways
    IncidentDto --> IncidentStatus
    IncidentDtoIn --> IncidentSeverity
    Incident "0..1" --> "0..*" Incident : repeats, or was merged into
    Incident "1" *-- "0..*" LastAlertToIncident : has alerts through
```

`name` and `alerts` on `IncidentDto` are properties, worked out when they are read.

## Diagram 3: Requests and answers

```mermaid
classDiagram
    class IncidentStatusChangeDto {
        +IncidentStatus status
        +string comment
        +list tagged_users
    }
    class IncidentSeverityChangeDto {
        +IncidentSeverity severity
        +string comment
    }
    class MergeIncidentsRequestDto {
        +list source_incident_ids
        +UUID destination_incident_id
    }
    class MergeIncidentsResponseDto {
        +list merged_incident_ids
        +list failed_incident_ids
    }
    class SplitIncidentRequestDto {
        +list alert_fingerprints
        +UUID destination_incident_id
    }
    class SplitIncidentResponseDto {
        +list moved_alert_fingerprints
    }
    class AlertAudit {
        +string fingerprint
        +string user_id
        +string action
        +string description
    }
    class CommentMention {
        +string mentioned_user_id
    }

    IncidentStatusChangeDto ..> AlertAudit : a comment is saved as
    AlertAudit "1" *-- "0..*" CommentMention
    MergeIncidentsRequestDto ..> MergeIncidentsResponseDto : answered with
    SplitIncidentRequestDto ..> SplitIncidentResponseDto : answered with
    IncidentSeverityChangeDto ..> AlertAudit : comment, if sent
```

- `IncidentStatusChangeDto` is also the request for adding a comment, so a comment must include a status, which is ignored.
- `AlertAudit` holds the history of alerts and incidents. For an incident, `fingerprint` contains the incident's ID.

## Diagram 4: The incident report

```mermaid
classDiagram
    class IncidentReportsBl {
        +IncidentBl incidents_bl
        +OpenAI open_ai_client
        +get_incident_reports(incidents_query_cel, allowed_incident_ids) IncidentReport
    }
    class IncidentReport {
        +dict services_affected_metrics
        +dict severity_metrics
        +int mean_time_to_detect_seconds
        +int mean_time_to_resolve_seconds
        +dict most_frequent_reasons
    }
    class IncidentDurations {
        +int shortest_duration_seconds
        +int longest_duration_seconds
    }
    class IncidentReportDto {
        +string incident_name
        +string incident_id
    }
    class ReoccuringIncidentReportDto {
        +int occurrence_count
    }
    class OpenAIReportPart {
        +dict most_frequent_reasons
    }

    IncidentReportsBl ..> IncidentReport : creates
    IncidentReportsBl ..> OpenAIReportPart : reads from OpenAI
    IncidentReport "1" *-- "0..1" IncidentDurations
    IncidentReport "1" *-- "0..*" ReoccuringIncidentReportDto : recurring_incidents
    IncidentReport "1" *-- "0..*" IncidentReportDto : by severity
    IncidentReportDto <|-- ReoccuringIncidentReportDto
```

## Walkthrough

### IncidentBl

- **It is created for each use,** with the tenant, a database session, and optionally the live update connection and the user. Without the connection, browsers aren't told about a change, and nothing reports it.
- **Every method that changes an incident ends the same way:** convert to `IncidentDto`, tell browsers, start workflows. `resolve_incident_if_require` is the exception. It starts workflows, but doesn't tell browsers or record the change.
- **Not every method uses its session.** `update_incident`, `update_severity`, `delete_incident` and `delete_alerts_from_incident` let the database functions open their own.
- `query_incidents` is a static method. The routes still create an `IncidentBl` to call it.
- `add_alerts_to_incident` is asynchronous. `sync_add_alerts_to_incident` wraps it for `process_incident`.

### What bypasses IncidentBl

| Action | Code | So it doesn't |
|---|---|---|
| Merge | `merge_incidents_to_id` | Start workflows, tell browsers |
| Assign to me | `assign_incident` route | Start workflows, tell browsers |
| Comment | `add_comment` route | Start workflows |
| Confirm a candidate | `confirm_predicted_incident_by_id` | Start workflows, tell browsers |
| Add or remove extra fields | `EnrichmentsBl.enrich_entity` | Start workflows |
| Add alerts by rule or application | `add_alerts_to_incident` in `db.py` | Do anything else. `RulesEngine` and `TopologyProcessor` announce the changes |

### Two classes, two severities

`Incident.severity` is a number from 1 to 5, and `IncidentDto.severity` is a word. `from_db_incident` converts it for display. Filters use the table, so they need the number:

| Filter on the incident list | Result in the test |
|---|---|
| `severity == 4` | Finds incidents with high severity |
| `severity == 'high'` | **Finds nothing, without an error** |

### IncidentDto

- **Extra fields are accepted** by `IncidentDtoIn` and `IncidentDto`. This is how tools add their own details, but it also applies to requests from users. See open question 1.
- **Extra details replace real ones.** `from_db_incident` copies the saved enrichments over the finished object without checking them. In the test, an enrichment named `status` or `id` replaced the incident's own.
- **The rule's name is filled in only when one incident is opened.** Lists and workflows receive an empty `rule_name`.
- An unknown status becomes `firing`, with a warning in the log.
- What is lost when converting back is listed in the [object model](../04-object-model.md#how-an-incident-changes-form).

### Incident

- `running_number` is set just before the incident is saved, as the highest number for the tenant plus one.
- `alerts` and `enrichments` aren't columns. They are filled in by the functions that load the incident, and are empty otherwise.

### IncidentReportsBl

- It covers at most 100 incidents. Everything except `most_frequent_reasons` is calculated in Keep.
- `recurring_incidents` follows `same_incident_in_the_past_id` from one incident to the next. A chain counts only if its first incident is in the report too. See also [open question 9](#open-questions).
- `most_frequent_reasons` comes from OpenAI, if `OPENAI_API_KEY` is set. **OpenAI sees only the 40 newest** of these incidents. If OpenAI fails, the whole report fails.
- `mean_time_to_resolve_seconds` and the durations need an `end_time`. See open question 3. If no resolved incident has one, the IDs of the shortest and longest incident are the text `"None"`.

### Classes for other steps

- `IncidentCandidate`, `IncidentClustering`, `IncidentsClusteringSuggestion` and `IncidentCommit` belong to AI suggestions (UC-10).
- `IncidentSorting` lists the sort orders, and `IncidentListFilterParamsDto` the filter values, for the incident list.

### Unused code

No calls were found to these:

- `IncidentStatus.get_closed`.
- `IncidentMetrics` in `incident_reports.py`.
- `change_incident_status_by_id`, `update_incident_name`, `update_incident_summary` and `is_alert_assigned_to_incident` in `db.py`.

## Traceability

**Previous:** [Manage an incident](../sequence/manage-incident.md) · **Next:** [Low-level design](../lld/incident.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-11](../00-business-use-cases.md#uc-11-manage-an-incident-to-resolution) | [Changing the status](../sequence/manage-incident.md#diagram-2-changing-the-status), [commenting](../sequence/manage-incident.md#diagram-3-commenting), [merging and splitting](../sequence/manage-incident.md#diagram-4-merging-and-splitting) | [`IncidentBl`](#diagram-1-incidentbl-and-what-it-uses), [`Incident`, `IncidentDto`](#diagram-2-one-incident-several-forms), [requests](#diagram-3-requests-and-answers) | [`incident`](../lld/incident.md) |
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [Saving an incident](../sequence/import-incidents.md#diagram-3-saving-an-incident) | [`IncidentBl`](#diagram-1-incidentbl-and-what-it-uses), [`IncidentDto`](#diagram-2-one-incident-several-forms), in part | [`incident`](../lld/incident.md), in part |
| [UC-10](../00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [Reviewing and creating](../sequence/suggest-incidents.md#diagram-2-reviewing-and-creating) | [`IncidentBl`](#diagram-1-incidentbl-and-what-it-uses), in part | [`incident`](../lld/incident.md), in part |
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [The incident report](../sequence/report-performance.md#diagram-2-the-incident-report) | [`IncidentReportsBl`](#diagram-4-the-incident-report), in part | [`incident`](../lld/incident.md), in part |

"In part" means that UC-03 is covered without the import task, UC-10 without `AISuggestionBl`, and UC-15 without dashboards and metrics.

**Participants not shown as classes:** the routes are functions, and "Database" is a set of functions in `keep/api/core/db.py`. The AI assistant runs in the web app and has no class in the backend.

**Described elsewhere:** [`RulesEngine`](rulesengine.md), [`WorkflowManager`](workflowmanager.md), and [`EnrichmentsBl` and `process_incident`](tasks.md).

## Sources

| Element | Source |
|---|---|
| `IncidentBl` | `keep/api/bl/incidents_bl.py:58` |
| What follows a change | `keep/api/bl/incidents_bl.py:319`, `:377` |
| Resolving automatically | `keep/api/bl/incidents_bl.py:432` |
| `IncidentDtoIn`, `IncidentDto` | `keep/api/models/incident.py:42`, `:63` |
| Converting | `keep/api/models/incident.py:174`, `:228` |
| Other requests and answers | `keep/api/models/incident.py:22`, `:37`, `:262`, `:272` |
| `Incident` | `keep/api/models/db/incident.py:78` |
| `IncidentStatus`, `IncidentSeverity` | `keep/api/models/db/incident.py:51`, `:37` |
| Running number | `keep/api/models/db/incident.py:234` |
| `LastAlertToIncident`, `AlertAudit`, `CommentMention` | `keep/api/models/db/alert.py:67`, `:312`, `:337` |
| Creating and editing in the database | `keep/api/core/db.py:4172`, `:4241` |
| Filters on the incident list | `keep/api/core/incidents.py:60`, `:466` |
| `IncidentReportsBl` | `keep/api/bl/incident_reports.py:80`, `:133`, `:278` |
| `AISuggestionBl` | `keep/api/bl/ai_suggestion_bl.py:27`, `:298` |
| `ElasticClient`, `AuthenticatedEntity` | `keep/api/core/elastic.py`, `keep/identitymanager/authenticatedentity.py` |
| Existing tests | `tests/test_incidents.py`, `tests/test_auto_resolve_workflow.py`, `tests/test_servicenow_provider.py`, `tests/test_workflow_execution.py`. None was found for `IncidentReportsBl` |

## Inferred

- **"Unused code"** is based on searching for the names in `keep`, `ee`, `scripts` and `tests`.
- **The effect of the missing encoding** in open question 5 follows from how web addresses work. The web app wasn't run.

## Open questions

The behaviour in questions 1 to 6 and 9 was tested by running the real classes, methods and database functions, with a temporary SQLite database where one is needed, except where noted. More questions about this flow are in [Manage an incident](../sequence/manage-incident.md#open-questions).

1. **Which fields should an edit be able to change?** (UC-11) `update_incident_from_dto_by_id` copies every field in the request that has the same name as a column (`keep/api/core/db.py:4268`).
   - In the test, an edit set the status to `deleted`, the alert count to 99 and the name of the person who merged it. None of this is recorded in the activity.
   - For installations with several tenants, this is also a security topic. The [security details](../README.md#security-details) are kept out of this public document.
2. **Should workflows get the values from after alerts are removed?** (UC-11) `delete_alerts_from_incident` reads the incident first, and sends that copy to workflows (`keep/api/bl/incidents_bl.py:254`). In the test, the event reported 2 alerts and critical severity, while the saved incident had 1 alert and low severity. Splitting an incident uses the same method.
3. **Should incidents that resolve by themselves count in the time to resolve?** (UC-15) `resolve_incident_if_require` doesn't set `end_time`, so the report leaves these incidents out of the average. In the test, one incident resolved by a user and one resolved automatically gave the average of the first alone. If all resolved by themselves, the report shows 0.
4. **Should deleted incidents appear in the report?** (UC-15) The user's filter is added after `status != 'deleted' &&` without brackets (`keep/api/bl/incident_reports.py:322`). In the test, a filter with `||` brought back a deleted incident. With no filter at all, the report was empty.
5. **Does the report use all the chosen filters?** (UC-15) The web app adds the filter to the address without encoding it (`keep-ui/features/incidents/incident-list/ui/incidents-report/use-report-data.ts:12`). An `&` ends a value there, so everything after the first `&&` would be ignored. This comes from reading the code.
6. **Should one missing incident stop a bulk delete?** (UC-11) `bulk_delete_incidents` stops at the first incident it can't find (`keep/api/bl/incidents_bl.py:297`). In the test, the incidents after it weren't deleted. Those before it already were.
7. **Should filtering by a severity word work or give an error?** (UC-11) See [the table above](#two-classes-two-severities). The filter panel's values come from the table, so this mainly affects filters typed by hand.
8. **Should removing extra fields be recorded as such?** (UC-11) `INCIDENT_ENRICH` and `INCIDENT_UNENRICH` have the same text, "Incident enriched" (`keep/api/models/action_type.py:45`), so the activity can't tell them apart.
9. **What if two incidents name each other as "the same incident in the past"?** (UC-11, UC-15) `update_incident_from_dto_by_id` saves this without checking, and the web app's form allows it too: it leaves out only the incident itself (`keep-ui/features/incidents/same-incidents-in-the-past/ui/change-same-incident-in-the-past-form.tsx:113`). `__calculate_recurring_incidents` then goes round in circles (`keep/api/bl/incident_reports.py:285`). In the test, it was still running after 100,000 steps, and its list grows with each one. So the report would never finish, and would use more and more memory. An incident that names itself has the same effect. See also [question 3](../sequence/report-performance.md#open-questions) in the sequence document.
