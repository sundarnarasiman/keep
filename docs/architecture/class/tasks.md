# Classes: tasks

> Reverse engineered from commit `ef8083fd` on 2026-12-26. Checked again against commit `90304a91` on 2026-12-28.

## Summary

The `keep/api/tasks` module holds the background work: processing alerts, imported incidents and service maps, and a regular check called the watcher. It is made of functions, not classes. The only class in it is `NotificationCache`. The functions decide the order of the steps, and hand each step to a class in another module, such as `AlertDeduplicator`, `EnrichmentsBl` and `MaintenanceWindowsBl`. This document therefore shows the functions together with those classes.

For the order in which things happen, see [Receive an alert](../sequence/receive-alerts.md).

## Diagram 1: The tasks and what they use

Boxes marked `module` are files with functions, not classes.

```mermaid
classDiagram
    class process_event_task {
        <<module>>
        +process_event(ctx, tenant_id, provider_type, provider_id, event) list
        -__handle_formatted_events()
        -__save_to_db()
        -__save_error_alerts()
    }
    class process_incident_task {
        <<module>>
        +process_incident(ctx, tenant_id, provider_id, provider_type, incidents)
    }
    class process_topology_task {
        <<module>>
        +process_topology(tenant_id, topology_data, provider_id, provider_type)
    }
    class NotificationCache {
        +dict cache
        +should_notify(tenant_id, event_type) bool
    }
    class ProvidersFactory
    class MaintenanceWindowsBl
    class AlertDeduplicator
    class EnrichmentsBl
    class ElasticClient
    class WorkflowManager
    class RulesEngine
    class IncidentBl
    class TopologiesService

    process_event_task ..> ProvidersFactory : 1 formats with
    process_event_task ..> MaintenanceWindowsBl : 2 silences with
    process_event_task ..> AlertDeduplicator : 3 finds repeats with
    process_event_task ..> EnrichmentsBl : 4 adds details with
    process_event_task ..> IncidentBl : 5 resolves with
    process_event_task ..> ElasticClient : 6 indexes with
    process_event_task ..> WorkflowManager : 7 queues with
    process_event_task ..> RulesEngine : 8 groups with
    process_event_task ..> NotificationCache : 9 limits messages with
    process_incident_task ..> process_event_task : processes its alerts with
    process_incident_task ..> IncidentBl : saves with
    process_topology_task ..> TopologiesService : saves applications with
```

The numbers show the main order. `EnrichmentsBl` is also used before step 1, for extraction rules that run on the original message.

In all diagrams, `$` marks a member that belongs to the class itself instead of one object, `-` marks an internal function, and long parameter lists are left out or shortened.

## Diagram 2: Finding repeats

```mermaid
classDiagram
    class AlertDeduplicator {
        +string tenant_id
        +apply_deduplication(alert, rules, last_alert_fingerprint_to_hash) AlertDto
        +get_deduplication_rules(tenant_id, provider_id, provider_type) list
        +get_deduplications() list
        +create_deduplication_rule(rule, created_by)
        +update_deduplication_rule(rule_id, rule, updated_by)
        +delete_deduplication_rule(rule_id)
        -_apply_deduplication_rule()
        -_get_default_full_deduplication_rule()
    }
    class DeduplicationRuleDto {
        +string id
        +bool default
        +list fingerprint_fields
        +list ignore_fields
        +bool full_deduplication
    }
    class AlertDeduplicationRule
    class AlertDeduplicationEvent
    class AlertDto {
        +string fingerprint
        +bool isFullDuplicate
        +bool isPartialDuplicate
    }

    AlertDeduplicator ..> DeduplicationRuleDto : applies
    AlertDeduplicator ..> AlertDto : marks
    AlertDeduplicator ..> AlertDeduplicationRule : manages
    AlertDeduplicator ..> AlertDeduplicationEvent : records
```

## Diagram 3: Adding details

```mermaid
classDiagram
    class EnrichmentsBl {
        +bool ENRICHMENT_DISABLED$
        +string tenant_id
        +ElasticClient elastic_client
        +run_extraction_rules(event, pre)
        +run_mapping_rules(alert)
        +enrich_entity(fingerprint, enrichments, action_type)
        +disposable_enrich_entity(fingerprint, enrichments)
        +batch_enrich(fingerprints, enrichments)
        +dispose_enrichments(fingerprint)
        +check_incident_resolution(alert)
        +get_enrichment_metadata(enrichments, authenticated_entity)$ tuple
    }
    class ElasticClient {
        +bool enabled
        +index_alert(alert)
        +enrich_alert(alert_fingerprint, alert_enrichments)
        +search_alerts(query, limit) list
    }
    class ExtractionRule
    class MappingRule
    class AlertEnrichment
    class EnrichmentEvent
    class EnrichmentLog

    EnrichmentsBl "1" *-- "0..1" ElasticClient
    EnrichmentsBl ..> ExtractionRule : runs
    EnrichmentsBl ..> MappingRule : runs
    EnrichmentsBl ..> AlertEnrichment : saves
    EnrichmentsBl ..> EnrichmentEvent : records each rule
    EnrichmentEvent "1" *-- "0..*" EnrichmentLog
```

## Diagram 4: The watcher

```mermaid
classDiagram
    class process_watcher_task {
        <<module>>
        +async_process_watcher()
    }
    class MaintenanceWindowsBl {
        +list maintenance_rules
        +check_if_alert_in_maintenance_windows(alert) bool
        +evaluate_cel()$ bool
        +recover_strategy(logger, session)$
    }
    class DismissalExpiryBl {
        +get_alerts_with_expired_dismissals(session)$ list
        +check_dismissal_expiry(logger, session)$
    }
    class MaintenanceWindowRule
    class RulesEngine
    class WorkflowManager

    process_watcher_task ..> MaintenanceWindowsBl : 1 restores alerts
    process_watcher_task ..> DismissalExpiryBl : 2 ends dismissals
    MaintenanceWindowsBl ..> MaintenanceWindowRule : reads
    MaintenanceWindowsBl ..> RulesEngine : run_rules and filter_alerts
    MaintenanceWindowsBl ..> WorkflowManager : queues restored alerts
```

## Walkthrough

### process_event

- **The one path for all alerts.** It is called by the webhook endpoints (through a thread pool or an ARQ worker), by pulling, by `process_incident`, and by workflows that create alerts through the `keep` provider.
- It creates new `EnrichmentsBl`, `MaintenanceWindowsBl`, `AlertDeduplicator` and `RulesEngine` objects for each delivery. Only `WorkflowManager` and `NotificationCache` are shared, by everything in the same process.
- `ctx` is empty except in an ARQ worker. An empty `ctx` means no retries.
- It returns the alerts that were saved, without full duplicates, but **only if it can send live updates**. Without Pusher, or with `notify_client=False`, it returns nothing, even though the alerts were saved. `process_incident` depends on this result, see [question 3](#open-questions).

### process_incident and process_topology

- `process_incident` looks for the incident by ID, then by fingerprint, and updates or creates it. Its alerts then go through `process_event`.
- `process_topology` replaces everything a provider supplied before. It works directly with the tables, and uses `TopologiesService` only for applications.
- **Watch the parameter order.** `process_event` takes `provider_type` before `provider_id`, and `process_incident` takes them the other way round. Both are text, so a mix-up gives no error.

### AlertDeduplicator

- It has two jobs: marking repeated alerts, and managing the rules for the API.
- If there is no custom rule, it builds a default one that ignores only `lastReceived`. The default isn't stored.
- It compares each alert with the last one saved before the delivery. In a test, the same alert twice in one delivery was saved twice.
- `fingerprint_fields` are applied earlier, by the provider class in `format_alert`, not here.

### EnrichmentsBl

- It is used far beyond this module: user actions on alerts and incidents, workflows, and the rule test pages all use it.
- It keeps a list of log lines in memory until the enrichment event is saved.
- `check_incident_resolution` is about incidents, not details. `IncidentBl` has its own version for new events.

### MaintenanceWindowsBl

`check_if_alert_in_maintenance_windows` compares an alert with every active window. I ran `process_event` with different windows, all set to `suppress`:

| Window filter | Alert | Result |
|---|---|---|
| `name.contains("s")` | Name matches | Silenced |
| `source == "x"` | Source matches | Silenced |
| `severity == "critical"` | `critical` | **Not silenced** |
| `severity >= "high"` | `critical` | **Not silenced** |
| `name.contains("s") && severity == "critical"` | Both match | **Not silenced** |

`evaluate_cel` turns the severity in the filter into a number, but leaves the severity in the alert as text. Comparing them fails, which is logged and counts as "no match". See [question 5](#open-questions).

### The watcher

- **With Redis,** ARQ workers run it once a minute. No setting is needed.
  - `KEEP_WATCHER_LAPSED_TIME` doesn't change how often it runs here, only at which second. See [question 7](#open-questions) for values above 60.
  - The settings below also add one job to a queue called `maintenance`, but no worker reads that queue.
- **Without Redis,** it runs only if turned on: `WATCHER=true`, or `MAINTENANCE_WINDOWS=true` together with `MAINTENANCE_WINDOW_STRATEGY=recover_previous_status`. It is then a loop inside each API process, and a lock file lets one of them work at a time. See open question 1.

### NotificationCache

- One object per process. It remembers when each type of message was last sent to each tenant, and allows one every 15 seconds (`PUSHER_POLLING_INTERVAL`).

## Traceability

**Previous:** [Receive an alert](../sequence/receive-alerts.md) · **Next:** [Low-level design](../lld/tasks.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-02](../00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [From raw message to saved alert](../sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), [after the alert is saved](../sequence/receive-alerts.md#diagram-3-after-the-alert-is-saved) | [`process_event`](#diagram-1-the-tasks-and-what-they-use) | [`tasks`](../lld/tasks.md) |
| [UC-04](../00-business-use-cases.md#uc-04-remove-duplicate-alerts) | [`AlertDeduplicator`](../sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert) | [`AlertDeduplicator`](#diagram-2-finding-repeats) | [`tasks`](../lld/tasks.md) |
| [UC-05](../00-business-use-cases.md#uc-05-add-business-context-to-alerts) | [`EnrichmentsBl`](../sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert) | [`EnrichmentsBl`](#diagram-3-adding-details) | [`tasks`](../lld/tasks.md) |
| [UC-06](../00-business-use-cases.md#uc-06-silence-alerts-during-planned-maintenance) | [`MaintenanceWindowsBl`](../sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert) | [`MaintenanceWindowsBl`](#diagram-4-the-watcher) | [`tasks`](../lld/tasks.md) |
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [Saving an incident](../sequence/import-incidents.md#diagram-3-saving-an-incident) | [`process_incident`](#diagram-1-the-tasks-and-what-they-use), in part | [`tasks`](../lld/tasks.md), in part |
| [UC-08](../00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [Changes](../sequence/act-on-alerts.md#diagram-2-note-status-dismissal-and-ticket), [how they end](../sequence/act-on-alerts.md#diagram-3-how-changes-end) | [`EnrichmentsBl`](#diagram-3-adding-details), [`DismissalExpiryBl`](#diagram-4-the-watcher), in part | [`tasks`](../lld/tasks.md), in part |
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [Pulling a map from the tools](../sequence/map-services.md#diagram-1-pulling-a-map-from-the-tools) | [`process_topology`](#diagram-1-the-tasks-and-what-they-use), in part | [`tasks`](../lld/tasks.md), in part |

"In part" means only the classes used by the background tasks are covered.

**Described elsewhere:** [`WorkflowManager`](workflowmanager.md) and [`RulesEngine`, `IncidentBl`](rulesengine.md).

## Sources

| Element | Source |
|---|---|
| `process_event` and its steps | `keep/api/tasks/process_event_task.py:662`, `:361`, `:130`, `:863` |
| Called by workflows | `keep/providers/keep_provider/keep_provider.py:609` |
| Result depends on Pusher | `keep/api/tasks/process_event_task.py:584` |
| `process_incident` | `keep/api/tasks/process_incident_task.py:15`, `:54`, `:107` |
| `process_topology` | `keep/api/tasks/process_topology_task.py:22` |
| `async_process_watcher` | `keep/api/tasks/process_watcher_task.py:13`, `:47` |
| When the watcher starts | `keep/api/api.py:164`, `keep/api/arq_worker.py:160` |
| The queue that workers read | `keep/api/arq_worker_gunicorn.py:33` |
| `NotificationCache` | `keep/api/tasks/notification_cache.py:9` |
| `AlertDeduplicator` | `keep/api/alert_deduplicator/alert_deduplicator.py:32`, `:260` |
| `DeduplicationRuleDto` | `keep/api/models/alert.py:388` |
| `EnrichmentsBl` | `keep/api/bl/enrichments_bl.py:91`, `:1003` |
| `ElasticClient` | `keep/api/core/elastic.py:15` |
| `MaintenanceWindowsBl` | `keep/api/bl/maintenance_windows_bl.py:33`, `:48`, `:121` |
| `DismissalExpiryBl` | `keep/api/bl/dismissal_expiry_bl.py:22` |
| Number of API processes | `keep/api/config.py:26` |

## Inferred

- **Showing files as boxes** is a choice made for this document, because the module has almost no classes.
- **The effect on real API requests** in question 1 follows from the test, which used stand-ins for the watcher's work and a shorter interval.
- **A blocked worker** in question 7 follows from ARQ's code. Only the function that finds the next run was tested, not a whole worker.

## Open questions

Question 1 was tested by running the watcher function in two processes. Questions 2, 3, 5 and 6 were tested by running `process_event` or `process_incident` on a temporary SQLite database, and question 7 with the function from ARQ 0.26.3. Question 4 comes from reading the code. More questions about this flow are in [Receive an alert](../sequence/receive-alerts.md#open-questions).

1. **Can the watcher freeze the API?** (UC-06, UC-08) Without Redis, each API process waits for the lock file in a way that blocks everything else in that process, and starts waiting again as soon as the wait times out (`keep/api/tasks/process_watcher_task.py:47`, `:65`).
   - In the test, one process kept working normally. The other was frozen for 11.1 of 12 seconds, from its first wait until the test ended.
   - Keep starts 4 API processes by default, so 3 of them could stop answering.
   - It happens only if the watcher is turned on (it is off by default) and Redis is off. With [the decision to use Redis](../README.md#decisions), it doesn't apply.
2. **Does turning off enrichment break repeated alerts?** (UC-04) With `KEEP_ENRICHMENT_DISABLED=true`, `EnrichmentsBl` has no `elastic_client`, but `enrich_entity` still uses it. `process_event` calls that for every full duplicate, unless `KEEP_AUDIT_EVENTS_ENABLED=false`. In the test, the whole delivery failed, including a new alert in it, which wasn't saved (`keep/api/bl/enrichments_bl.py:821`).
3. **Should alerts always be linked to an imported incident?** (UC-03) `process_incident` links only the alerts that `process_event` returns (`keep/api/tasks/process_incident_task.py:107`). There are two gaps:
   - **An alert Keep already has, unchanged,** isn't returned, so it isn't linked.
   - **Without Pusher,** nothing is returned. In the test, two new alerts were saved but not linked. With a stand-in for Pusher, both were linked.
4. **Should the two functions take their parameters in the same order?** This is a design choice, not a fault.
5. **Should maintenance windows work with severity?** (UC-06) A filter that needs `severity` never matches, as the [table above](#maintenancewindowsbl) shows, so alerts keep coming through during the maintenance (`keep/api/bl/maintenance_windows_bl.py:123`). The only signs are an error in the log and the alerts themselves.
6. **Should a maintenance window be able to block all alerts?** (UC-02, UC-06) Any error in the check that isn't a `CELEvalError` makes the whole delivery fail. The alerts go to the list of failed alerts instead. The tests showed two causes:
   - **A window with a mistake in its CEL.** While it was active, every delivery failed. The API doesn't check the CEL when a window is saved (`keep/api/routes/maintenance.py:40`).
   - **An alert with a whole number of 2^63 or more,** while any window was active. Two normal alerts in the same delivery were lost with it.
7. **Should `KEEP_WATCHER_LAPSED_TIME` allow more than 60 seconds with Redis?** (UC-06, UC-08) The value minus 1 is used as the second of the minute (`keep/api/arq_worker.py:160`). From 61 up, that second doesn't exist, and ARQ's search for the next run didn't end within 8 seconds in the test. This would block the worker, and with it all alert processing.
