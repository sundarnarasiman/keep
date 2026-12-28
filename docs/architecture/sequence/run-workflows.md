# Sequence: run workflows automatically

> Reverse engineered from commit `f418dd79` on 2026-12-26. Checked again against commit `a09e1a89` on 2026-12-27.

## Summary

This describes how Keep reacts to alerts, incidents and timers by running workflows ([UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents)). It continues from [receiving an alert](receive-alerts.md#diagram-3-after-the-alert-is-saved) and [correlating alerts](correlate-alerts.md#diagram-1-checking-an-alert-against-the-rules), which both end by handing work to `WorkflowManager`. `WorkflowManager` decides which workflows match and puts them in a queue in memory. `WorkflowScheduler` empties that queue about once a second and runs each workflow in a thread. A workflow first runs its steps, which gather data, and then its actions, which change something in another tool.

**Preconditions**

- The workflow is saved, turned on and not deleted.
- The tools it uses are connected ([UC-01](../00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools)).
- The process that receives the event also runs the scheduler. API processes do when `SCHEDULER=true` (the default), and ARQ workers always do.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the functions in `keep/api/core/db.py`.

## Diagram 1: Choosing workflows for an event

```mermaid
sequenceDiagram
    autonumber
    participant Src as Alert or incident flow
    participant WM as WorkflowManager
    participant Store as WorkflowStore
    participant DB as Database
    participant Queue as workflows_to_run

    alt Alerts
        Src->>WM: insert_events(alerts)
    else Incident created, updated or deleted
        Src->>WM: insert_incident(incident, trigger)
    end
    WM->>Store: get_all_workflows
    loop Each enabled workflow
        WM->>Store: get_workflow, YAML to Workflow
        alt It can't be loaded, for example a tool isn't connected
            Note over WM: Log a warning and skip it. No run is recorded
        else Loaded
            WM->>WM: compare its triggers with the event
            opt An alert trigger has only_on_change
                WM->>DB: get_previous_alert_by_fingerprint
                Note over WM: Skip if a listed field is unchanged
            end
            opt The trigger matches
                WM-)Queue: add workflow and event
            end
        end
    end
```

## Diagram 2: Starting the runs

```mermaid
sequenceDiagram
    autonumber
    participant Sch as WorkflowScheduler
    participant Queue as workflows_to_run
    participant DB as Database
    participant Pool as Thread pool

    loop About every second
        Sch->>DB: get_workflows_that_should_run
        DB-->>Sch: interval workflows that are due, already claimed
        Sch-)Pool: run each one
        Sch->>Queue: take everything
        loop Each queued workflow
            Sch->>DB: create_workflow_execution
            alt Accepted
                Sch-)Pool: run it
            else Already running for this alert or incident
                alt nonparallel_with_retry, the default
                    Sch->>Queue: put it back for the next round
                else nonparallel
                    Sch->>DB: finish_workflow_execution
                    Note over Sch,DB: This call fails. See open question 1
                end
            end
        end
        opt Every 100 rounds
            Sch->>DB: mark runs older than 2 hours as error
        end
    end
```

With the `parallel` strategy, every run gets a random number, so it is always accepted.

## Diagram 3: Running one workflow

```mermaid
sequenceDiagram
    autonumber
    participant Sch as WorkflowScheduler
    participant WM as WorkflowManager
    participant WF as Workflow
    participant Step
    participant Ctx as ContextManager
    participant DB as Database

    Sch->>Ctx: set the alert or incident
    Sch->>WM: _run_workflow
    WM->>WF: run(workflow_execution_id)
    WF->>Ctx: set_secret_context
    loop Each step
        WF->>Step: run (Diagram 4)
        Step->>Ctx: save the result for later steps
    end
    alt A step fails, and continue_on_error is off
        WF-->>WM: error, no actions run
        WM->>Step: on_failure action, if there is one
        WM-->>Sch: error, results aren't saved
        Sch->>DB: finish_workflow_execution(error)
    else Steps finished
        loop Each action
            WF->>Step: run (Diagram 4)
            Note over WF,Step: A failed action doesn't stop the next one
        end
        opt An action failed
            WM->>Step: on_failure action, if there is one
        end
        WM->>DB: save_workflow_results
        Sch->>DB: finish_workflow_execution(success or error)
    end
    opt The run failed, the previous one didn't, and email is on
        Sch-)Sch: email the workflow's author
    end
```

## Diagram 4: Running one step or action

```mermaid
sequenceDiagram
    autonumber
    participant WF as Workflow
    participant Step
    participant IO as IOHandler
    participant Prov as Provider
    participant Tool as Connected tool
    participant Enr as EnrichmentsBl

    WF->>Step: run
    loop Once, or for each item in foreach
        Step->>IO: render and check conditions or if
        alt Not met
            Note over Step: Skipped
        else Throttled
            Note over Step: Skipped
        else Go ahead
            Step->>IO: render_context, fill in templates
            loop Until it works, up to retry count
                alt Step
                    Step->>Prov: query
                else Action
                    Step->>Prov: notify
                end
                Prov->>Tool: request
                Tool-->>Prov: result
                opt enrich_alert is set, or enrich_incident for an action
                    Prov->>Enr: enrich_entity
                end
                Prov-->>Step: result
            end
        end
    end
    Step-->>WF: ran, skipped or failed
```

## Walkthrough

### Triggers

- **Alerts:** each alert trigger has a CEL filter. A trigger with no filter at all matches every alert, but one with an empty filter matches none. A workflow with two matching triggers is queued twice.
- **Incidents:** the trigger lists the events it wants: `created`, `updated` or `deleted`. It can't filter by the incident's content; use conditions in the steps for that.
- **Time:** the interval is counted from the start of the last completed run.
- `only_on_change` and `severity_changed` compare the event with the previous one for the same alert. The first event always runs. If several fields are listed, **all of them** must have changed.
- Workflows are loaded again for each batch of events, so a change takes effect at once.

### Preventing double runs

- `create_workflow_execution` acts as the lock. A unique rule in the database covers the workflow, a number calculated from the alert or incident, whether it is running, and the current 2-minute period.
- **The lock lasts at most 2 minutes.** In the next period, the same workflow can start again for the same alert, even if the first run is still going. I checked this with the real table: a second run was rejected in the same period and accepted in the next.
- **Timed workflows that run for longer than that are started again and again.** Whether a workflow is due depends on its last *completed* run, so it stays due until the current run ends. In a test, an hourly workflow was still running after 6 minutes. It had been started four times by then, once in each 2-minute period. The length of the interval makes no difference.
- A run that was put back in the queue reads the enrichments again before it starts. A second event can therefore see, for example, the ticket created by the first.

### Stopping early

A step or action with `continue: false` ends its own part once it has run. After such a step, the remaining steps are skipped, but **the actions still run**. After such an action, the remaining actions are skipped.

### Failures

| What happens | Result |
|---|---|
| A step fails | The workflow stops, and no actions run |
| An action fails | The other actions still run. The run is marked `error` |
| The `on_failure` action fails too, after an action failed | It is run a second time |
| Saving to the alert (`enrich_alert`) fails after the tool did its work | The whole call counts as failed. If retries are set, the tool is called again |
| The CEL filter of a workflow can't be read | The workflows after it aren't checked for those alerts |
| `continue_on_error` is on | The failure is only logged |
| One item in a `foreach` fails | Only logged. The run can still be `success`, even if every item failed |
| A tool isn't connected, for an event | No run is recorded |
| A tool isn't connected, for a timer or a repeated attempt | The run is marked `providers_not_configured` |
| The process stops | Queued workflows are lost. Runs in progress stay `in_progress` until the 2-hour check |

### Capacity

- Each process runs up to 20 threads (`KEEP_MAX_WORKFLOW_WORKERS`). The scheduler loop uses one of them.
- A step that waits, such as a retry interval, keeps its thread.

### What is recorded

- `workflowexecution` holds the status, the error (first 511 characters) and the results.
- `workflowtoalertexecution` or `workflowtoincidentexecution` records what triggered the run, if `KEEP_AUDIT_EVENTS_ENABLED` is on.
- Log lines are collected and saved to `workflowexecutionlog` about every 2 seconds.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `SCHEDULER` | `true` | Runs the scheduler in API processes |
| `WORKFLOWS_INTERVAL_ENABLED` | `true` | Runs interval workflows |
| `KEEP_MAX_WORKFLOW_WORKERS` | 20 | Threads per process |
| `KEEP_STORE_WORKFLOW_LOGS` | `true` | Saves log lines to the database |
| `KEEP_AUDIT_EVENTS_ENABLED` | `true` | Records what triggered each run |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [workflowmanager](../class/workflowmanager.md), [providers](../class/providers.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`Workflow`, `Step`, `WorkflowExecution`](../04-object-model.md#diagram-5-workflows), [workflow run states](../04-object-model.md#workflow-run) | All diagrams | [`workflowmanager`](../class/workflowmanager.md); [`providers`](../class/providers.md), in part |
| [UC-14](../00-business-use-cases.md#uc-14-run-a-workflow-on-demand) | [`Workflow`, `WorkflowExecution`](../04-object-model.md#diagram-5-workflows) | [Running one workflow](#diagram-3-running-one-workflow), as one step | [`workflowmanager`](../class/workflowmanager.md) |

"As one step" means this document shows where the use case fits in, not how it works as a whole. An on-demand run is queued by the API and then follows Diagrams 3 and 4. Related flows: [receive an alert](receive-alerts.md) and [correlate alerts](correlate-alerts.md).

**Not covered:** creating, testing and versioning workflows, which are the first two steps of UC-13.

## Sources

| Element | Source |
|---|---|
| Alert triggers | `keep/workflowmanager/workflowmanager.py:287`, `:486` |
| Incident triggers | `keep/workflowmanager/workflowmanager.py:124`, `keep/api/bl/incidents_bl.py:295` |
| Workflows that can't be loaded | `keep/workflowmanager/workflowmanager.py:99` |
| YAML to `Workflow` | `keep/workflowmanager/workflowstore.py:152` |
| Scheduler loop | `keep/workflowmanager/workflowscheduler.py:649` |
| Interval workflows | `keep/workflowmanager/workflowscheduler.py:115`, `keep/api/core/db.py:322` |
| Queued workflows and strategies | `keep/workflowmanager/workflowscheduler.py:408` |
| Lock | `keep/api/core/db.py:202`, `keep/api/models/db/workflow.py:79`, `:135` |
| Running and finishing | `keep/workflowmanager/workflowscheduler.py:184`, `:710`, `keep/api/core/db.py:967` |
| Failure action and results | `keep/workflowmanager/workflowmanager.py:637`, `:686`, `:738` |
| Steps and actions | `keep/workflowmanager/workflow.py:70`, `:109`, `:172` |
| Conditions, throttling, retries, `foreach` | `keep/step/step.py:73`, `:95`, `:132`, `:162`, `:353` |
| Last completed run | `keep/api/core/db.py:285` |
| `continue: false` | `keep/workflowmanager/workflow.py:89`, `keep/step/step.py:48` |
| A filter that can't be read | `keep/workflowmanager/workflowmanager.py:426` |
| Provider calls and enrichment | `keep/providers/base/base_provider.py:183`, `:204`, `:392` |
| Run context and secrets | `keep/contextmanager/contextmanager.py:20`, `:131` |
| Workflow logs | `keep/api/logging.py:109` |
| Scheduler in ARQ workers | `keep/api/arq_worker_gunicorn.py:87` |
| Existing tests | `tests/test_workflow_execution.py`, `tests/test_workflowmanager.py`, `tests/test_workflows.py`, `tests/test_steps.py` |

## Inferred

- **"Lost if the process stops"** follows from the queue being in memory, and wasn't tested.

## Open questions

Question 1 was tested by running the scheduler's function with stand-ins for the database. Questions 2 to 4, 6 and 7 were tested by running the real functions and classes, with a temporary SQLite database and stand-ins for the tools.

1. **Can one busy workflow stop others from running?** With the `nonparallel` strategy, a workflow that is already running for the same alert makes the scheduler try to finish a run that was never created. That raises an error and ends the round. In the test, two other workflows waiting in the same round were lost (`keep/workflowmanager/workflowscheduler.py:560`).
2. **Should a run longer than 2 minutes be protected from a second run?** As described above, the lock ends with the 2-minute period. This matters most for timed workflows: a slow one is started again every 2 minutes until its first run ends, so its actions, such as messages or tickets, would be repeated (`keep/api/core/db.py:365`).
3. **Does the "one until resolved" throttle ever let a firing alert through?** It seems not. It looks at the newest run of the workflow, which is the current run itself. In the test, the very first firing alert was already skipped, and only a resolved alert got through, which is the opposite of what the name says (`keep/throttles/one_until_resolved_throttle.py:19`).
4. **Should throttling work for incidents and timers?** The check reads the alert's ID, and these runs have no alert. In the test with an incident, the action failed with an error (`keep/step/step.py:107`).
5. **Should users be told when an event's workflow can't run?** If a tool isn't connected, only a log warning is written. The run is recorded only for timers and repeated attempts.
6. **Should a `foreach` with failed items count as a success?** Errors for single items are logged but not reported (`keep/step/step.py:143`). In the test, every item failed and the run had no errors.
7. **Should the failure action run twice?** If an action fails and the `on_failure` action then fails too, the error handler runs it again, as the test confirmed (`keep/workflowmanager/workflowmanager.py:697`, `:705`).
