# Sequence: correlate alerts into incidents

> Reverse engineered from commit `76e193c6` on 2026-12-26. Checked again against commit `eb040f69` on 2026-12-27.

## Summary

This describes how Keep groups related alerts into one incident ([UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents)). It continues from [receiving an alert](receive-alerts.md#diagram-3-after-the-alert-is-saved): once an alert is saved, `RulesEngine` compares it with every correlation rule. For each match it finds the open incident for that rule and group, or starts a new one, and links the alert to it. A new incident stays hidden until the rule's conditions are met. Separately, an optional background thread, `TopologyProcessor`, raises one incident for each application whose services have alerts.

**Preconditions**

- At least one correlation rule exists. Rules come from the API (`write:rules` scope) or from files at startup.
- `KEEP_CORRELATION_ENABLED` is `true`, which is the default.
- For application incidents: `KEEP_TOPOLOGY_PROCESSOR=true` (off by default), and applications with services are defined.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the functions in `keep/api/core/db.py`.

## Diagram 1: Checking an alert against the rules

```mermaid
sequenceDiagram
    autonumber
    participant PE as process_event
    participant RE as RulesEngine
    participant DB as Database
    participant IBL as IncidentBl
    participant WM as WorkflowManager
    participant Push as soketi

    PE->>RE: run_rules(alerts)
    RE->>DB: get_rules
    loop Each rule, then each alert
        RE->>RE: _check_if_rule_apply (CEL)
        opt At least one condition matches
            RE->>RE: _calc_rule_fingerprint
            loop Each group the alert belongs to
                RE->>DB: find or start an incident (Diagram 2)
                opt An incident was found or started
                    RE->>DB: assign_alert_to_incident, commit
                    RE->>RE: decide if it becomes visible (Diagram 3)
                    RE->>DB: save the incident, commit
                    RE->>IBL: resolve_incident_if_require
                    IBL->>DB: status resolved, if the rule allows
                    opt The incident is visible
                        RE->>IBL: send_workflow_event, created or updated
                        IBL->>WM: insert_incident
                        IBL-)Push: incident-change
                    end
                end
            end
        end
    end
    RE-->>PE: list of IncidentDto
```

The same function runs when a maintenance window ends and `MAINTENANCE_WINDOW_STRATEGY=recover_previous_status` is set. The restored alert is then checked as if it were new.

## Diagram 2: Finding or starting an incident

```mermaid
sequenceDiagram
    autonumber
    participant RE as RulesEngine
    participant DB as Database

    RE->>DB: get_incident_for_grouping_rule(rule, group)
    DB-->>RE: newest incident for this rule and group, and whether it expired
    alt Incident found and not expired
        opt The rule has a name template
            RE->>RE: add the new alert's values to the name
        end
        Note over RE: Use this incident
    else No incident, or expired
        alt Alert is firing
            RE->>DB: create_incident_for_grouping_rule
            DB->>DB: insert hidden Incident, commit
            DB-->>RE: new incident, linked to the expired one
        else Any other status
            Note over RE: Nothing happens
        end
    end
```

An incident counts as expired when it is resolved, merged or deleted, or when its newest alert event is older than the rule's `timeframe`.

**An alert that is already in the incident always keeps it open.** The new event is saved before the rules run, so it is itself the newest one. In a test with a `timeframe` of 10 minutes, the same alert returned after 3 days and stayed in the old incident. A different alert after 3 days started a new one.

A firing alert doesn't start an incident if it was restored after a maintenance window and has been resolved in the meantime.

## Diagram 3: Deciding when the incident becomes visible

```mermaid
sequenceDiagram
    autonumber
    participant RE as RulesEngine
    participant DB as Database

    alt Already visible
        Note over RE: Send updated
    else Fewer alerts than the threshold
        Note over RE: Stay hidden
    else The rule has require_approve
        Note over RE: Stay hidden, waiting for approval
    else create_on is any, or this alert meets every condition
        RE->>RE: is_visible = True
        Note over RE: Send created
    else create_on is all, and only some conditions are met
        RE->>DB: enrich_incidents_with_alerts
        DB-->>RE: all alerts in the incident
        RE->>RE: check which conditions they meet together
        opt All conditions met, and all alerts still firing
            RE->>DB: is_visible = True, commit
            Note over RE: Send created
        end
    end
```

## Diagram 4: Incidents by application

```mermaid
sequenceDiagram
    autonumber
    participant TP as TopologyProcessor
    participant TS as TopologiesService
    participant DB as Database
    participant RE as RulesEngine
    participant IBL as IncidentBl
    participant WM as WorkflowManager

    loop Every 10 seconds, for each tenant
        TP->>TS: get services and applications
        TP->>DB: get_last_alerts, up to 1,000
        TP->>TP: group alerts by service name
        loop Each application with alerts on its services
            TP->>DB: find its incident, unless deleted
            alt No incident
                TP->>DB: insert visible Incident, link alerts
                TP->>RE: send_workflow_event, created
            else Incident exists
                TP->>DB: add_alerts_to_incident
                opt resolve_on is all_resolved
                    TP->>DB: resolve, or set back to firing
                end
                TP->>RE: send_workflow_event, updated
            end
            RE->>IBL: send_workflow_event
            IBL->>WM: insert_incident
        end
    end
```

`send_workflow_event` also tells browsers to refresh, as in Diagram 1.

## Walkthrough

### Matching

- A rule is one CEL expression. `_extract_subrules` splits it at `) || (`, so each part joined by "or" counts as one condition. An expression joined only by "and" is a single condition.
- A condition that uses a name missing inside a field, such as `labels.x`, counts as "no match". If a main field such as `service` is empty or missing, the check usually fails with an error instead, and the whole rule skips that alert, even if another condition matches. See the [low-level design](../lld/rulesengine.md#reading-a-rule-_check_if_rule_apply).
- Only the first entry of an alert's `source` list is compared.
- **A rule with `create_on` set to `all` and the word `null` can't be met by several alerts together.** The word is replaced before the check, so the condition is no longer recognised afterwards. In the test, the incident stayed hidden. Without `null`, it was shown.

### Grouping

- The group comes from the fields in `grouping_criteria`, such as `service` or `labels.queue`. Their values are joined with commas and stored in `rule_fingerprint`.
- With no grouping fields, or when a value is missing, the group is `none`. All such alerts for the rule go into the same incident.
- **Multi-level rules** can put one alert into several incidents, for example one for each customer listed in the alert. Only the first grouping field is used.

### Linking alerts

- `assign_alert_to_incident` stores the link, then updates the incident's alert count, sources, services, start time and last seen time. Severity becomes the highest of the alerts, unless a user has set it.
- **An alert that is already linked changes none of these.** The function returns early (see [Open questions](#open-questions)).
- A matching alert that isn't firing can still join an open incident. It just can't start one.
- **An alert that a user removed comes back with its next event,** as long as the incident is open. Only application incidents respect the removal.

### Threshold

- Keep compares `threshold` with the larger of two numbers: how many different alerts are in the incident, and how many events they have had since they were last resolved. One alert that fires five times can therefore meet a threshold of five. Exact duplicates don't count, because they are removed before this step.
- **For the event that starts the incident, only the number of alerts counts.** In a test with a threshold of 3, an alert that had already fired three times before the rule existed started a hidden incident. The incident became visible with the next event.
- With `KEEP_CALCULATE_START_FIRING_TIME_ENABLED=false`, repeats don't count at all.
- While an incident is hidden, no workflow events are sent (except after a [save conflict](#saving-and-failures)), and it isn't in the incident list.

### Saving and failures

- **There is no single transaction.** Creating the incident, linking the alert, making it visible and resolving it are saved separately. A failure in between can leave a hidden incident, which the next matching alert picks up.
- **An error in a condition skips that alert for that rule only.** An error in a later step, such as working out the group, stops the whole run. `process_event` logs it, and the remaining rules aren't checked for that delivery. The alert itself is already saved.
- **Some database errors are retried** up to three times, including conflicts when two processes update the same incident. After such a conflict, the incident can stay hidden although workflows are told it was created. See the [low-level design](../lld/rulesengine.md#open-questions), question 7.

### Application incidents

- The incident is visible at once and has no threshold or approval step.
- Its type is `topology`, and `incident_application` holds the application's ID.
- Only services that have a dependency on the map are checked. See [Map services](map-services.md).
- When all its alerts are resolved or suppressed, it is resolved. If one returns, the same incident reopens.
- Alerts that a user removed from the incident aren't added again.
- Every API process runs its own copy of the thread.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `KEEP_CORRELATION_ENABLED` | `true` | Runs correlation rules |
| `KEEP_CORRELATIONS_DIRECTORY` | Not set | Loads rules from files at startup |
| `KEEP_CALCULATE_START_FIRING_TIME_ENABLED` | `true` | Counts repeats, which `threshold` needs |
| `KEEP_TOPOLOGY_PROCESSOR` | `false` | Runs the application check |
| `KEEP_TOPOLOGY_PROCESSOR_INTERVAL` | 10 seconds | Time between checks |
| `KEEP_TOPOLOGY_PROCESSOR_LOOK_BACK_WINDOW` | 15 minutes | None. It is read but never used |

### Rule options

| Option | Default | Effect |
|---|---|---|
| `timeframe` | Required | How long an incident keeps accepting **other** alerts after its newest one |
| `grouping_criteria` | None | Fields that separate alerts into groups |
| `threshold` | 1 | Alerts or repeats needed before the incident is shown |
| `create_on` | `any` | Whether one condition is enough, or all are needed |
| `resolve_on` | `never` | When the incident resolves by itself |
| `require_approve` | `false` | Keeps the incident hidden as a suggestion |
| `incident_name_template`, `incident_prefix` | None | How the incident is named |
| `assignee` | None | Who the incident is assigned to |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [workflowmanager](../class/workflowmanager.md), [rulesengine](../class/rulesengine.md), [topologies](../class/topologies.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`Rule`, `Incident`, `LastAlertToIncident`](../04-object-model.md#diagram-4-incidents), [incident states](../04-object-model.md#incident) | All diagrams | [`rulesengine`](../class/rulesengine.md); [`topologies`](../class/topologies.md) |
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [`TopologyService`, `TopologyApplication`](../04-object-model.md#diagram-6-providers-and-service-topology) | [`TopologyProcessor`](#diagram-4-incidents-by-application), as one step | [`topologies`](../class/topologies.md); [`rulesengine`](../class/rulesengine.md), in part |
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`Workflow`](../04-object-model.md#diagram-5-workflows) | [`WorkflowManager`](#diagram-1-checking-an-alert-against-the-rules), as one step | [`workflowmanager`](../class/workflowmanager.md) |

"As one step" means this document shows where the use case fits in, not how it works inside. Related flow: [receive an alert](receive-alerts.md).

## Sources

| Element | Source |
|---|---|
| Rule endpoints and checks | `keep/api/routes/rules.py:72`, `:53` |
| Rules from files | `keep/api/config.py:54`, `keep/api/bl/correlation_rules_provisioning.py:28` |
| Called from alert processing | `keep/api/tasks/process_event_task.py:561` |
| Called when maintenance ends | `keep/api/bl/maintenance_windows_bl.py:268` |
| Main loop | `keep/rulesengine/rulesengine.py:73` |
| Splitting and checking conditions | `keep/rulesengine/rulesengine.py:399`, `:460` |
| Grouping | `keep/rulesengine/rulesengine.py:566` |
| Finding or starting an incident | `keep/rulesengine/rulesengine.py:249`, `keep/api/core/db.py:2496`, `:2532` |
| Linking alerts | `keep/api/core/db.py:3723`, `:4489` |
| Visibility and threshold | `keep/rulesengine/rulesengine.py:140`, `:361` |
| Counting repeats | `keep/api/utils/enrichment_helpers.py:152` |
| Replacing `null` | `keep/rulesengine/rulesengine.py:483` |
| Restored alerts that were resolved | `keep/rulesengine/rulesengine.py:121` |
| Automatic resolution | `keep/api/bl/incidents_bl.py:432` |
| Workflow and browser events | `keep/rulesengine/rulesengine.py:757`, `keep/api/bl/incidents_bl.py:214`, `keep/workflowmanager/workflowmanager.py:124` |
| Database retries | `keep/api/core/db.py:170`, `keep/rulesengine/rulesengine.py:180` |
| Application check | `keep/topologies/topology_processor.py:84`, `:133`, `:263`, `:342` |
| Limit of 1,000 alerts | `keep/api/core/db.py:1761` |
| Existing tests | `tests/test_rules_engine.py`, `tests/test_topology.py`, `tests/test_incidents.py` |

## Inferred

- **"Hidden" and "suggestion"** describe the `is_visible` and `is_candidate` fields. See the [object model](../04-object-model.md#incident).

## Open questions

Question 1 was tested by running the grouping function on its own. Questions 2 to 7 were tested by running the real classes on a temporary SQLite database. In questions 5 and 6, the situation was forced.

1. **Should one alert be able to stop all correlation rules?** (UC-09) If a grouping field holds a number, or its parent field is missing (such as `labels.a.b` without `labels.a`), working out the group raises an error. It isn't caught inside the loop, so the remaining rules are skipped for that delivery (`keep/rulesengine/rulesengine.py:116`).
2. **Should an incident change when an alert already in it gets worse?** (UC-09) `add_alerts_to_incident` returns early for linked alerts, so the last seen time stays the same (`keep/api/core/db.py:4555`). In the test, an alert rose from `warning` to `critical`, and its incident stayed at `warning`.
3. **Should workflows run every 10 seconds for an application incident?** (UC-13) As the test confirmed, `TopologyProcessor` sends an "updated" event on every check while the application's services have any alerts, even if nothing changed (`keep/topologies/topology_processor.py:339`). A workflow that runs on incident updates would start each time.
4. **Should resolved alerts raise an application incident?** (UC-09) The check doesn't look at the alert's status or age. In the test, an application whose only alert was resolved and 30 days old still got a new incident, which the next check resolved (`keep/topologies/topology_processor.py:172`). The look-back setting that might prevent this isn't used.
5. **Should two processes be able to create the same incident twice?** (UC-09) Nothing in the database prevents two open incidents for the same rule and group. In the test, two sessions both looked before either had saved, and two incidents were created. The same happens for [applications](../lld/topologies.md#concurrency-and-speed). Alerts are processed in parallel, so several alerts arriving together could cause this.
6. **Should an error let the wrong alert match a rule?** (UC-09) After a `ValueError` whose text isn't "Invalid name", the loop continues with the result from the previous alert or rule (`keep/rulesengine/rulesengine.py:94`). In the test, with such an error forced, the second alert was added to the incident of the first. One real cause is a whole number of 2^63 or more in an alert. If that alert is the first one checked, the whole run stops instead. See the [class document](../class/rulesengine.md#open-questions), question 5.
7. **Should tenants that turned the topology processor off still be checked?** They are. The setting for each tenant is read, but the loop goes through all of them (`keep/topologies/topology_processor.py:124`). This matters only with several tenants.

Two related questions are recorded elsewhere: whether incidents that need approval [can ever be approved](../04-object-model.md#open-questions), and whether an application incident can pick up [other applications' alerts](../00-business-use-cases.md#open-questions).
