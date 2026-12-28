# Sequence: receive an alert

> Reverse engineered from commit `9c1df8af` on 2026-12-26. Checked again against commit `8da047a7` on 2026-12-27.

## Summary

This describes how an alert travels from a monitoring tool to the user's screen ([UC-02](../00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools)). The API checks the sender, hands the alert to a background worker and replies `202` straight away, so a success reply means "accepted", not "saved". The background work always runs through one function, `process_event`. It converts the alert to a standard form, applies maintenance windows, removes duplicates and saves the alert. It then queues matching workflows, groups alerts into incidents and tells browsers to refresh.

**Preconditions**

- The sender has an API key or login with the `write:alert` scope. Two settings allow alerts without a key: one for service meshes, and one for Amazon CloudWatch.
- The database can be reached. Redis is needed only when `REDIS=true`.
- soketi is needed only for live updates.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer.

## Diagram 1: Accepting the alert

```mermaid
sequenceDiagram
    autonumber
    participant Tool as Monitoring tool
    participant API as api/routes/alerts.py
    participant Auth as AuthVerifierBase
    participant Factory as ProvidersFactory
    participant Pool as process_event_executor
    participant Redis
    participant Worker as arq_worker.py

    Tool->>API: POST /alerts/event/{provider_type}
    API->>Auth: check key and write:alert scope
    alt Not allowed
        Auth-->>Tool: 401 or 403
    end
    API->>Factory: get_provider_class(provider_type)
    alt Unknown provider
        API-->>Tool: 400 Provider not found
    end
    API->>API: parse_event_raw_body(event)
    alt The provider can't parse the body
        API-->>Tool: 400 Malformed event
    end
    opt The request has a provider_name, but no such provider is connected
        API-->>Tool: 404 Provider not found
    end
    alt Default
        API-)Pool: submit process_event
    else REDIS=true
        API->>Redis: enqueue process_event_in_worker
        Redis-)Worker: next job
        Worker-)Worker: process_event in its thread pool
    end
    API-->>Tool: 202 with task_name
```

`POST /alerts/event`, without a tool name, works the same way but skips the provider steps.

## Diagram 2: From raw message to saved alert

```mermaid
sequenceDiagram
    autonumber
    participant PE as process_event
    participant Enr as EnrichmentsBl
    participant Prov as Provider class
    participant MW as MaintenanceWindowsBl
    participant Dedup as AlertDeduplicator
    participant DB as Database

    PE->>Enr: run_extraction_rules(pre=True)
    PE->>Prov: format_alert(event)
    Prov-->>PE: list of AlertDto, with fingerprints
    opt The provider returns nothing
        Note over PE: Stop. Nothing is saved
    end
    PE->>MW: check_if_alert_in_maintenance_windows
    MW->>DB: save AlertAudit, if a window matches
    opt Window without suppress
        Note over PE,MW: The alert is dropped here
    end
    PE->>Dedup: apply_deduplication
    Dedup->>DB: read last hashes, save AlertDeduplicationEvent
    opt Full duplicate
        PE->>DB: save AlertAudit, update lastReceived
        Note over PE: This alert goes no further
    end
    loop Each remaining alert
        PE->>Enr: dispose_enrichments
        PE->>Enr: run_extraction_rules
        PE->>DB: save Alert and AlertAudit, commit
        PE->>DB: set_last_alert, commit
        PE->>Enr: run_mapping_rules
        Enr->>DB: save AlertEnrichment
    end
    opt An alert is resolved
        PE->>DB: resolve active incidents if their rule allows
    end
    PE->>DB: bulk_upsert_alert_fields
```

## Diagram 3: After the alert is saved

```mermaid
sequenceDiagram
    autonumber
    participant PE as process_event
    participant ES as ElasticClient
    participant WM as WorkflowManager
    participant WS as WorkflowScheduler
    participant RE as RulesEngine
    participant DB as Database
    participant Push as soketi
    participant Browser

    opt Elasticsearch is enabled
        PE->>ES: index_alert
    end
    PE->>WM: insert_events(alerts)
    WM->>DB: read enabled workflows
    opt A trigger matches
        WM-)WS: add to the in-memory queue
        Note over WS: Runs later, in its own threads
    end
    opt KEEP_CORRELATION_ENABLED
        PE->>RE: run_rules(alerts)
        RE->>DB: create or update incidents
        RE->>WM: insert_incident, for visible incidents
        RE-->>PE: list of IncidentDto
    end
    opt Pusher is configured, and the alert wasn't pulled
        PE-)Push: poll-alerts
        PE-)Push: incident-change, if incidents changed
        PE-)Push: poll-presets
        Push-)Browser: forward the message
        Browser->>DB: reload through the API
    end
```

Most of these steps catch their own errors: the error is logged, and the next step still runs. The exception is connecting to Elasticsearch. If its settings are incomplete, such as a missing `ELASTIC_INDEX_SUFFIX`, the steps after it don't run, and the alert counts as failed although it is saved. The same goes for `bulk_upsert_alert_fields` in diagram 2.

## Diagram 4: When processing fails

```mermaid
sequenceDiagram
    autonumber
    participant PE as process_event
    participant DB as Database
    participant Worker as ARQ worker
    actor User

    PE->>PE: error while formatting or saving
    PE->>DB: save AlertRaw with error=True
    alt Default
        Note over PE: Stop. There is no retry
    else REDIS=true
        PE-->>Worker: Retry after 5, 10, 15, then 20 seconds
        Worker->>PE: run again, up to 5 attempts in total
        Note over PE,DB: Each failed attempt saves another AlertRaw
    end
    User->>DB: GET /alerts/event/error
    User->>DB: POST /alerts/event/error/dismiss
```

The user's two requests go through the API, which is left out to keep the diagram short.

## Diagram 5: Two other ways in

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as API
    participant Pull as pull_data_from_providers
    participant Prov as Provider class
    participant PE as process_event
    participant Queue as Kafka or Amazon SQS
    participant Cons as Consumer thread

    Note over User,PE: Pulling
    User->>API: load alerts or a saved view
    API-->>User: alerts already in the database
    API-)Pull: background task
    loop Each provider that is due
        Pull->>Pull: update_provider_last_pull_time
        Pull->>Prov: get_alerts_by_fingerprint
        Prov-->>Pull: alerts by fingerprint
        Pull->>PE: process_event(notify_client=False)
    end

    Note over API,Cons: Message queues
    Cons->>Queue: read messages
    Queue-->>Cons: message
    Cons->>API: _push_alert, POST /alerts/event
    API-->>Cons: 202, then as in Diagram 1
```

## Walkthrough

### Accepting

- **The reply comes before the work.** Bad data that the provider class doesn't reject is discovered only later, in the background.
- **By default, waiting alerts are in memory.** Each API process has 5 threads (`KEEP_EVENT_WORKERS`) and a queue without a size limit. Alerts still waiting are lost if the process stops. With Redis they are kept in the queue, but for no more than one day. That is the default of the `arq` library, and Keep doesn't change it.
- **Who formats the alert.** The class for the tool in the address does. Generic alerts, and unknown types that reach this point, use the `keep` provider.

### Fingerprint and duplicates

- The fingerprint is set by the provider class, then replaced if there is a custom deduplication rule, then replaced again if the request contains a `fingerprint` parameter.
- A **full duplicate** has the same content as the last saved event, ignoring `lastReceived` by default. It only updates the time on the existing alert, and doesn't start workflows or correlation. With `KEEP_AUDIT_EVENTS_ENABLED=false`, the time isn't updated either.
- **A rule that ignores a field inside another can lose a delivery,** if an alert doesn't have that field. See the [low-level design](../lld/tasks.md#open-questions), question 6.
- A **partial duplicate** has the same fingerprint but different content. It is saved as a new event.
- **Repeats inside one message aren't recognised.** Alerts are compared only with what was saved before the message. In a test, the same alert twice in one message was saved twice, and both copies went on to workflows.

### Saving

- **Saving isn't one transaction.** Each alert is committed on its own, and `lastalert` is updated in a second commit. A failure part of the way through leaves the earlier steps in place. Some database conflicts in the second commit aren't reported, and the previous alert stays the current one. See the [low-level design](../lld/tasks.md#open-questions), question 7.
- **The order of saving is protected, not the order in the tool.** `set_last_alert` locks the row and ignores an event that Keep created earlier than the current one. It doesn't look at `lastReceived`, the tool's own time. In a test, an event from 1 January that arrived after one from 5 January became the current state of the alert.
- **Rules that fail don't stop the alert.** Errors in extraction, mapping and resolving incidents are logged only.

### Workflows, incidents and live updates

- Workflows are queued before correlation runs, so a workflow triggered by an alert can't rely on its incident existing yet.
- Alerts with the `maintenance` status skip workflows and correlation when `MAINTENANCE_WINDOW_STRATEGY=recover_previous_status`. Alerts with the default `suppressed` status go through both.
- Each type of browser message is sent at most once every 15 seconds per tenant and process (`PUSHER_POLLING_INTERVAL`). Messages in between are dropped, not delayed.
- For more than 100 alerts at once, the message leaves out the fingerprints.

### Pulling

- Pulling happens only when someone loads alerts, and at most once every 7 days for each provider (`KEEP_PULL_INTERVAL`).
- The time is recorded before the pull starts. If the pull fails, the next attempt also waits for the full interval.
- Pulled alerts aren't announced to browsers. They appear the next time the list is loaded.
- Incidents and service maps are pulled in the same task (UC-03 and UC-12). They aren't shown here.
- Pulled alerts are always processed in the API process, even with `REDIS=true`, so they are never retried.

### Message queues

- Every API process runs its own consumer thread for each connected queue.
- A consumer that stops because of an error isn't started again until Keep restarts. See [question 4 of the providers design](../lld/providers.md#open-questions).

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `REDIS` | `false` | Uses ARQ workers and retries |
| `KEEP_EVENT_WORKERS` | 5 | Threads per process |
| `KEEP_MAINTENANCE_WINDOWS_ENABLED` | `true` | Checks maintenance windows |
| `MAINTENANCE_WINDOW_STRATEGY` | `default` | What happens to silenced alerts |
| `KEEP_CORRELATION_ENABLED` | `true` | Runs correlation rules |
| `KEEP_AUDIT_EVENTS_ENABLED` | `true` | Writes activity history, and updates the time of an alert when an exact repeat arrives |
| `KEEP_CALCULATE_START_FIRING_TIME_ENABLED` | `true` | Works out since when, and how often, an alert has been firing |
| `KEEP_ALERT_FIELDS_ENABLED` | `true` | Records field names for filters |
| `KEEP_STORE_RAW_ALERTS` | `false` | Also stores every original message |
| `KEEP_PULL_DATA_ENABLED` | `true` | Allows pulling |
| `KEEP_PULL_INTERVAL` | 10080 minutes | Time between pulls |
| `CONSUMER` | `true` | Runs message consumers |
| `PUSHER_DISABLED` | `false` | Turns off live updates |
| `PUSHER_POLLING_INTERVAL` | 15 seconds | Shortest time between browser messages of one type |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [tasks](../class/tasks.md), [workflowmanager](../class/workflowmanager.md), [rulesengine](../class/rulesengine.md), [providers](../class/providers.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-02](../00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [`Alert`, `LastAlert`, `AlertDto`](../04-object-model.md#diagram-2-alerts), [forms of an alert](../04-object-model.md#how-an-alert-changes-form) | All diagrams | [`tasks`](../class/tasks.md); [`providers`](../class/providers.md), in part |
| [UC-04](../00-business-use-cases.md#uc-04-remove-duplicate-alerts) | [`AlertDeduplicationRule`](../04-object-model.md#diagram-3-rules-applied-to-alerts) | [`AlertDeduplicator`](#diagram-2-from-raw-message-to-saved-alert), as one step | [`tasks`](../class/tasks.md) |
| [UC-05](../00-business-use-cases.md#uc-05-add-business-context-to-alerts) | [`MappingRule`, `ExtractionRule`](../04-object-model.md#diagram-3-rules-applied-to-alerts) | [`EnrichmentsBl`](#diagram-2-from-raw-message-to-saved-alert), as one step | [`tasks`](../class/tasks.md) |
| [UC-06](../00-business-use-cases.md#uc-06-silence-alerts-during-planned-maintenance) | [`MaintenanceWindowRule`](../04-object-model.md#diagram-3-rules-applied-to-alerts), [alert states](../04-object-model.md#alert) | [`MaintenanceWindowsBl`](#diagram-2-from-raw-message-to-saved-alert), as one step | [`tasks`](../class/tasks.md) |
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`Rule`, `Incident`](../04-object-model.md#diagram-4-incidents) | [`RulesEngine`](#diagram-3-after-the-alert-is-saved), as one step | [`rulesengine`](../class/rulesengine.md) |
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`Workflow`](../04-object-model.md#diagram-5-workflows) | [`WorkflowManager`, `WorkflowScheduler`](#diagram-3-after-the-alert-is-saved), as one step | [`workflowmanager`](../class/workflowmanager.md) |

"As one step" means this document shows where the use case fits in, not how it works inside.

## Sources

| Element | Source |
|---|---|
| Endpoints | `keep/api/routes/alerts.py:598`, `:685` |
| Reading the request body | `keep/api/core/dependencies.py:26` |
| Sending without an API key | `keep/identitymanager/authverifierbase.py:262` |
| Scope check | `keep/identitymanager/authverifierbase.py:220` |
| Thread pool | `keep/api/routes/alerts.py:89`, `:562` |
| ARQ job | `keep/api/arq_worker.py:69` |
| `process_event` | `keep/api/tasks/process_event_task.py:662` |
| Formatting and custom fingerprint | `keep/providers/base/base_provider.py:429`, `:493` |
| `fingerprint` parameter | `keep/api/tasks/process_event_task.py:107` |
| Order of steps | `keep/api/tasks/process_event_task.py:361` |
| Maintenance windows | `keep/api/bl/maintenance_windows_bl.py:48` |
| Duplicates | `keep/api/alert_deduplicator/alert_deduplicator.py:45`, `:118`, `:260` |
| Saving | `keep/api/tasks/process_event_task.py:130` |
| Repeats, and the setting that also stops the time update | `keep/api/tasks/process_event_task.py:158`, `:435` |
| Steps that don't catch errors | `keep/api/tasks/process_event_task.py:480`, `:498` |
| `provider_name` | `keep/api/routes/alerts.py:738` |
| Newest event | `keep/api/core/db.py:5841` |
| Workflow matching | `keep/workflowmanager/workflowmanager.py:287` |
| Correlation | `keep/rulesengine/rulesengine.py:58` |
| Live updates and their limit | `keep/api/tasks/process_event_task.py:582`, `keep/api/tasks/notification_cache.py:23` |
| Limit of 100 fingerprints | `keep/api/consts.py:58` |
| Browser side | `keep-ui/utils/hooks/useAlertPolling.ts:55` |
| Failures and retries | `keep/api/tasks/process_event_task.py:831`, `:863` |
| Failed alerts list | `keep/api/routes/alerts.py:1418`, `:1456` |
| Pulling | `keep/api/routes/preset.py:50`, `keep/api/routes/alerts.py:210` |
| Consumers | `keep/event_subscriber/event_subscriber.py:52`, `keep/providers/base/base_provider.py:814` |

The limit of 5 attempts is the default of the `arq` library (version 0.26.3, `max_tries`). Keep doesn't set it. The limit of one day comes from `expires_extra_ms` in the same library.

## Inferred

- **"Lost if the process stops"** follows from the queue being in memory, and wasn't tested.
- **The browser reloading through the API** is simplified. Each page decides what to reload.

## Open questions

Questions 1, 2 and 3 were tested by running `process_event` on a temporary SQLite database. The rest come from reading the code.

1. **Should unreadable messages be rejected?** If the body isn't JSON or a form, and the provider class has no parser of its own (only a few do), the raw bytes are accepted with `202` (`keep/api/core/dependencies.py:49`). In the test, processing then failed, and the failed list got an entry **without the message**, because the table class drops a value it can't store (`keep/api/tasks/process_event_task.py:863`). The user sees that something failed, but not what was sent.
2. **Are generic alerts without an `id` ever recognised as repeats?** Keep gives them a random `id`, which is part of the content that is compared. Building the same alert twice without an `id` gave two different hashes, and with an `id` gave the same one. In the test, the same alert sent twice without an `id` was saved twice. A rule that ignores `id` avoids this (UC-04).
3. **Should a retry skip workflows and correlation?** With Redis, if a step fails after the alert is saved, such as recording field names, the retry sees the saved alert as a full duplicate. In the test, the retry counted as successful, but the alert never reached workflows or correlation. No incident would be raised for it. This matters here, because [Redis was chosen](../README.md#decisions) on 2026-12-28.
4. **Can messages from a queue be lost?** `_push_alert` logs a rejected request but doesn't report it. The Amazon SQS consumer then deletes the message anyway (`keep/providers/amazonsqs_provider/amazonsqs_provider.py:352`).
5. **Is it acceptable that an alert disappears if its provider returns nothing?** It is only logged, and isn't added to the failed list (`keep/api/tasks/process_event_task.py:765`).
6. **Should the last browser message in a burst be sent?** Messages within 15 seconds are dropped, so the newest alerts may not appear until the next event or reload (UC-07).
