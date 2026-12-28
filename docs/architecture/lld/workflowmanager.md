# Low-level design: workflowmanager

> Reverse engineered from commit `f68c6c58` on 2026-12-26. Checked again against commit `b2ff6a65` on 2026-12-28.

## Summary

This is the guide for changing the code that runs workflows: `keep/workflowmanager`, and the parts of `keep/step`, `keep/parser`, `keep/contextmanager` and `keep/iohandler` it depends on. It covers the data held in memory, the main algorithms, settings, error handling and threads, and what the tests do and don't cover. The most important things to know are that waiting runs exist only in memory, that a unique rule in the database acts as the lock against double runs, and that several threads share some state. The tests cover matching, steps and templates well, but not the lock strategies, timers, time limits or throttles.

Read these first:

- [Run workflows](../sequence/run-workflows.md) for the order in which things happen.
- [Classes](../class/workflowmanager.md) for how the code is organised.

## Responsibilities

| Class | Does | Doesn't do |
|---|---|---|
| `WorkflowManager` | Matches alerts and incidents to workflows, runs one workflow, saves its results | Decide when a run starts |
| `WorkflowScheduler` | Holds the queue, starts runs, records their status, marks overdue runs | Stop a run once it has started |
| `WorkflowStore` | Loads, saves, parses and provisions workflows | Check that a workflow would work when saving it |
| `Workflow`, `Step` | Run the steps and actions of one workflow | Save anything to the database themselves |

## Diagram 1: Threads and shared state

```mermaid
flowchart LR
    subgraph callers["Any thread"]
        events["process_event thread<br/>insert_events, insert_incident"]
        request["API request<br/>handle_manual_event_workflow"]
    end

    subgraph process["One process"]
        queue["workflows_to_run<br/>protected by lock"]
        loop["Scheduler loop<br/>_start, 1 thread"]
        pool["Thread pool<br/>runs, up to 19 at once"]
        stderr["sys.stderr<br/>shared, not protected"]
        logs["WorkflowDBHandler<br/>1 thread, every 2 seconds"]
    end

    db[("Database<br/>workflowexecution")]

    events --> queue
    request --> queue
    queue --> loop
    loop -->|"claim a run"| db
    loop --> pool
    pool -->|"results, status"| db
    pool -->|"template errors"| stderr
    pool -->|"log records"| logs
    logs --> db
```

## Diagram 2: How a step decides whether to run

This is `Step._run_single`, which runs once, or once for each `foreach` item.

```mermaid
flowchart TB
    start(["_run_single"])
    vars["set_step_vars"]
    cond["Apply every condition<br/>save each result under its alias"]
    hasif{"Is there an if?"}
    useif["Use the if text"]
    useall["Join all conditions with and"]
    evalif["Render, then evaluate<br/>with asteval"]
    met{"True?"}
    alias["Fill in the aliases"]
    throttle{"Throttled?"}
    render["render_context<br/>fill in the parameters"]
    callTool["provider.query or provider.notify"]
    failed{"Failed?"}
    retry{"Retries left?"}
    wait["Wait for the interval"]
    save["set_step_context"]
    skip(["Skipped, returns None"])
    ok(["Ran, returns True"])
    err(["StepError"])

    start --> vars --> cond --> hasif
    hasif -->|"yes"| useif --> evalif
    hasif -->|"no"| useall --> evalif
    evalif --> met
    met -->|"no"| skip
    met -->|"yes, or nothing to check"| alias --> throttle
    throttle -->|"yes"| skip
    throttle -->|"no"| render --> callTool --> failed
    failed -->|"no"| save --> ok
    failed -->|"yes"| retry
    retry -->|"yes"| wait --> callTool
    retry -->|"no"| err
```

## Data structures

### An item in `workflows_to_run`

A plain dictionary. There is no class or check for it, so all code that adds items must agree on these keys:

| Key | Meaning | Set by |
|---|---|---|
| `workflow_id`, `tenant_id` | Which workflow | All |
| `workflow` | The parsed `Workflow`. If missing, the scheduler loads it | Events and test runs |
| `event` | `AlertDto` or `IncidentDto` | All |
| `triggered_by` | `alert`, `incident:<event>` or `manual` | All |
| `workflow_execution_id` | Already created for manual runs. Otherwise the scheduler creates it | Manual runs |
| `triggered_by_user`, `inputs`, `test_run` | Who ran it and with what | Manual runs |
| `retry` | Read the enrichments again before running | Manual runs, and items that were put back |

### Fields of `workflowexecution` used as a lock

| Field | While running | When finished |
|---|---|---|
| `execution_number` | A number calculated from the fingerprint and workflow. Random for parallel and manual runs. For timers, the previous number plus one | Unchanged |
| `is_running` | 1 | A random number, which frees the lock |
| `timeslot` | The 2-minute period in which it started | Unchanged |

Together with `workflow_id`, these three must be unique.

### What templates can use

`ContextManager.get_full_context` supplies these names:

| Name | Contents |
|---|---|
| `alert`, `event` | The alert that triggered the run |
| `incident` | The incident that triggered the run |
| `steps`, `actions` | Results of earlier steps and actions. Both names refer to the same data |
| `foreach` | The current item in a loop |
| `consts`, `vars`, `aliases`, `inputs`, `secrets` | Values from the workflow, the step, the user or the secret store |
| `last_workflow_results`, `last_workflow_run_time` | The last successful run within the past day. Loaded only if the workflow mentions them |
| The alias of a condition | Whether that condition was met |
| `fn` | Helpers such as `{{#fn.na}}{{ alert.team }}{{/fn.na}}`, which gives `N/A` if the value is missing. The others are `default`, `upper`, `lower` and `strip` |

`set_step_vars` also copies step variables into `secrets`, so a variable replaces a secret with the same name.

## Algorithms

### Matching an alert (`insert_events`)

1. Load and parse every enabled workflow once.
2. For each alert, workflow and trigger of type `alert`:
   - With neither `filters` nor `cel`, it matches.
   - `filters`, the old format, is converted to CEL and replaces any `cel`.
   - `source == "x"` is rewritten as `source.contains("x")`, because `source` is a list.
   - Severity is compared as a number, so `severity > "info"` works.
   - A CEL error means no match.
3. Copy the alert's enrichments onto the event.
4. If `only_on_change` or `severity_changed` is set, skip it when any listed field equals the previous event's value.
5. Parse the workflow again and add it to the queue.

**One alert object is shared** by all workflows it starts. In the test, `severity_change`, set for one workflow, was also visible in another.

**Cost:** each batch of events parses all enabled workflows, and each parse loads the installed tools. Time grows with the number of workflows, even when none match.

### Starting a timed workflow (`get_workflows_that_should_run`)

1. Find the last completed run, and check whether `started` plus the interval has passed.
2. Try to create a run with the next number. If the database rejects it, another process has it.
3. If that other run has been `in_progress` for over 60 minutes, mark it `timeout` and create the next one.

The database rejects it only within the same 2-minute period. **A slow timed workflow is therefore started again in every new period,** and step 3 only applies once a run has lasted over an hour. See [Preventing double runs](../sequence/run-workflows.md#preventing-double-runs).

### Intervals (`Parser.parse_interval`)

Accepts a number of seconds, or text ending in `m`, `h` or `d`. Anything else, including `30s`, raises `ValueError`.

### Filling in templates (`IOHandler`)

1. Replace `{{ }}` with values, repeating up to 10 times if the result contains more `{{ }}`.
2. If a name is missing and safe mode is on, raise `RenderException`. Step parameters use safe mode; conditions don't. An `fn` helper or an inverted section (`{{^`) turns safe mode off for the whole text, so other missing names in it are no longer noticed.
3. Find `keep.*` function calls and run them.

A step parameter can also be written with `key`, `safe` and `default`. For a missing name, the test gave:

| `safe` | `default` | Result |
|---|---|---|
| `false` | `x` | `x` |
| `true` | `x` | `RenderException`. The default isn't used |
| Either | None | **An unclear `AttributeError`** (`'NoneType' object has no attribute 'startswith'`) |

### Saving a workflow (`add_or_update_workflow`)

- Finds an existing workflow by ID, or by name for provisioned files or when `lookup_by_name` is set.
- Creates a new `workflowversion` for each change. An upload with identical content is skipped, unless `force_update` is on.
- **It doesn't check that the workflow can run.** `is_valid` is always saved as true. Apart from the interval, mistakes appear only when the workflow is loaded.

## Configuration

| Setting | Default | Effect | Read in |
|---|---|---|---|
| `SCHEDULER` | `true` | Starts the scheduler in API processes. ARQ workers always start it | `keep/api/api.py` |
| `KEEP_MAX_WORKFLOW_WORKERS` | 20 | Size of the thread pool, including the loop | `workflowscheduler.py` |
| `WORKFLOWS_INTERVAL_ENABLED` | `true` | Runs timed workflows. Must be exactly `true` | `workflowscheduler.py` |
| `KEEP_READ_ONLY` | `false` | Adds a 3-second wait to each run, for demos | `workflowscheduler.py` |
| `WORKFLOW_MANAGER_DEBUG` | `false` | More detailed logs | `workflowmanager.py` |
| `AUTH_TYPE` | No login | Blocks `PREMIUM_PROVIDERS` on hosted login types | `workflowmanager.py` |
| `KEEP_USE_PROVIDER_CACHE` | Off | Reuses loaded tools. [Any text turns it on](../class/workflowmanager.md#open-questions) | `parser.py` |
| `KEEP_PROVIDERS_FILE`, `KEEP_ACTIONS_FILE` | `providers.yaml`, `actions.yaml` | Extra tools and reusable actions, if the files exist | `parser.py` |
| `KEEP_SECURE_EVAL` | `false` | Allows only plain values when evaluating template data. Always on with `AUTH_TYPE=auth0` | `iohandler.py` |
| `KEEP_WORKFLOWS_DIRECTORY`, `KEEP_WORKFLOW` | Not set | Workflows created at startup. Setting both is an error. Removing both deletes the workflows created this way | `workflowstore.py` |
| `KEEP_STORE_WORKFLOW_LOGS` | `true` | Saves logs to the database | `keep/api/logging.py` |
| `KEEP_EMAILS_ENABLED`, `KEEP_PLATFORM_URL` | `false`, Keep's own website | Emails the workflow's author when it starts to fail. The address is used for the link in the email | `workflowscheduler.py` |

These limits are fixed in the code: 2 hours for any run and 60 minutes for a timed run (`keep/api/core/db.py:110`), and one check for overdue runs every 100 rounds.

## Error handling

| Where | What is caught | Effect |
|---|---|---|
| `_get_workflow_from_store` | Any loading error | Logs a warning and skips the workflow |
| `insert_events` | Errors when evaluating CEL | Skips the trigger |
| `insert_events` | CEL that doesn't compile, a field in `only_on_change` that the alert doesn't have, or a whole number of 2^63 or more in the alert | **Not caught.** The rest of the batch isn't checked. The caller logs it |
| `_handle_event_workflows` | Loading errors, duplicate runs, enrichment errors | Records the status, or puts the item back |
| `_handle_event_workflows` | A duplicate run with the `nonparallel` strategy, or a loading error for an item that was put back | **Not handled.** There is no run to record the status for, so this raises an error and ends the round. See [question 1](../sequence/run-workflows.md#open-questions) of the sequence document |
| `_run_workflow` in the scheduler | Any error | Marks the run `error` |
| `_run_workflow` in the manager | Any error | Runs `on_failure`, then raises it again |
| `Step._run_foreach` | An error for one item | Logs it and continues |
| `_start` | Any error in a round | Logs one line without details, and carries on with the next round |

**`_start` hides problems.** It logs "Error getting workflows that should run" without the error itself, so look for the cause elsewhere in the logs.

## Concurrency

- **Always hold `scheduler.lock`** when touching `workflows_to_run`. The scheduler takes the whole list at once and replaces it with an empty one.
- **An error partway through a round loses the rest of that round,** because the list has already been emptied. Catch errors for each item inside `_handle_event_workflows`.
- **Don't reuse a `Workflow` object.** Running it changes its `ContextManager` and its providers' `results`.
- **Between processes, only the database lock counts.** It ends with the 2-minute period, as shown in [Run workflows](../sequence/run-workflows.md#preventing-double-runs).
- **`IOHandler._render` isn't safe with several threads.** It redirects `sys.stderr` for the whole process while looking for missing names. See open question 1.
- **Logs find their run through the thread.** `_run_workflow` stores the run's IDs on the current thread, so logs from any new thread started by a provider won't be saved with the run.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| A condition | `keep/conditions/<type>_condition.py` | The class name must follow the [naming rule](../class/workflowmanager.md#adding-new-kinds) |
| A throttle | `keep/throttles/<type>_throttle.py` | `_check_throttling` needs an alert, so it fails for incidents and timers |
| A trigger type | `insert_events` or `insert_incident`, and the scheduler | Triggers are plain dictionaries. The web app has its own definition in `keep-ui/entities/workflows` |
| A name for templates | `ContextManager.get_full_context` | Also available to conditions |
| A template function | `keep/functions` | Called as `keep.<name>` |
| A run strategy | `WorkflowStrategy` and `_handle_event_workflows` | Unknown values reach the last `else`, which drops the run |
| A run status | `WorkflowStatus` | `get_last_completed_execution` lists the finished statuses as text |

## Metrics

All start with `keep_workflows_`: `executions_total`, `execution_errors_total`, `execution_status_total`, `execution_duration_seconds`, `running` and `queue_size`. Keep these in mind:

- `execution_status_total` is increased only when a run raises an error, always with the status `error`. It never counts successes.
- `execution_step_duration_seconds` is defined but never filled in.
- `executions_total` counts timed runs as `incident`.
- `queue_size` has a label for the tenant, but its value is the whole queue of the process.

## Tests

| Area | Tests |
|---|---|
| Manual runs, `continue_on_error` | `tests/test_workflowmanager.py` |
| Whole runs, `on_failure`, incident triggers, permissions | `tests/test_workflow_execution.py` |
| Trigger filters | `tests/test_workflow_filters.py`, `tests/test_workflow_cel_filter.py`, `tests/test_workflow_severity_comparisons.py` |
| Steps, conditions, templates, context | `tests/test_steps.py`, `tests/test_conditions.py`, `tests/test_iohandler.py`, `tests/test_contextmanager.py`, `tests/test_workflows.py` |
| YAML and provisioning | `tests/test_parser.py`, `tests/test_workflowstore.py` |
| Loading secrets only when needed, and their names | `tests/test_workflow_secrets_lazy_load.py`, `tests/test_workflow_secret_names.py` |
| Requests, updates | `tests/test_workflow_api.py`, `tests/test_workflows_update.py` |

**No tests were found for:** the three run strategies and the database lock, timed workflows, overdue runs, throttles, emails about failed runs, and rendering in several threads. Add tests before changing any of these.

`tests/fixtures/workflow_manager.py` provides a running manager, and helpers that wait for a run to finish.

```bash
poetry run pytest tests/test_workflowmanager.py tests/test_workflow_execution.py tests/test_steps.py --non-integration
```

## Before you change something

1. **The queue item:** update every place that adds one: `insert_events`, `insert_incident`, `handle_manual_event_workflow`, and the part that puts items back.
2. **`create_workflow_execution` or its unique rule:** this is the lock. A change also needs a migration that works on SQLite, MySQL and PostgreSQL.
3. **`Parser`:** it is also used by the API, to show a workflow's tools and triggers without running it.
4. **`Workflow` or `Step`:** check both test runs and normal runs, which are loaded in different ways.

## Traceability

**Previous:** [Classes: workflowmanager](../class/workflowmanager.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`WorkflowManager`, `WorkflowScheduler`, `WorkflowStore`](../class/workflowmanager.md#diagram-1-the-module) | [Algorithms](#algorithms), [concurrency](#concurrency), [error handling](#error-handling) | `keep/workflowmanager` |
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`Workflow`, `Step`, `ContextManager`, `IOHandler`](../class/workflowmanager.md#diagram-3-running-a-workflow) | [How a step decides](#diagram-2-how-a-step-decides-whether-to-run), [data structures](#data-structures) | `keep/step`, `keep/contextmanager`, `keep/iohandler` |
| [UC-14](../00-business-use-cases.md#uc-14-run-a-workflow-on-demand) | [`WorkflowScheduler`](../class/workflowmanager.md#workflowscheduler) | [Queue items](#an-item-in-workflows_to_run) | `keep/workflowmanager/workflowscheduler.py` |

## Sources

| Element | Source |
|---|---|
| Matching | `keep/workflowmanager/workflowmanager.py:287` |
| Errors that aren't caught | `keep/workflowmanager/workflowmanager.py:426`, `:441`, `:497` |
| Emails about failed runs | `keep/workflowmanager/workflowscheduler.py:727` |
| Adding items to the queue | `keep/workflowmanager/workflowmanager.py:166`, `:586`, `keep/workflowmanager/workflowscheduler.py:337`, `:537` |
| Emptying the queue | `keep/workflowmanager/workflowscheduler.py:412` |
| Main loop | `keep/workflowmanager/workflowscheduler.py:649` |
| Lock fields | `keep/api/models/db/workflow.py:79`, `:134`, `keep/api/core/db.py:983` |
| Timed workflows | `keep/api/core/db.py:285`, `:322` |
| Saving and versions | `keep/api/core/db.py:486`, `:563` |
| Intervals, parameters | `keep/parser/parser.py:414`, `:464` |
| Deciding whether a step runs | `keep/step/step.py:162` |
| Template names, step variables | `keep/contextmanager/contextmanager.py:151`, `:277` |
| Filling in templates | `keep/iohandler/iohandler.py:189`, `:456`, `:650` |
| Evaluating values | `keep/iohandler/iohandler.py:44` |
| Logs linked to a run | `keep/api/logging.py:57`, `keep/workflowmanager/workflowmanager.py:688` |
| Metrics | `keep/api/core/metrics.py:45`, `keep/workflowmanager/workflowscheduler.py:204`, `:239` |
| Provisioning | `keep/workflowmanager/workflowstore.py:342` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on searching `tests/` for the names of the functions and settings.
- **The cost of matching** comes from reading the loops, and wasn't measured.

## Open questions

Question 1 was tested by running the rendering functions in two threads. Question 3, and the behaviour of `safe` and `default` in steps, were tested by running `insert_events` and `IOHandler`. The rest come from reading the code. More questions about this module are in [Run workflows](../sequence/run-workflows.md#open-questions) and [Classes](../class/workflowmanager.md#open-questions).

1. **Can one workflow's mistake make another one fail?** Missing template names are found by redirecting `sys.stderr`, which all threads share (`keep/iohandler/iohandler.py:476`). In the test, two templates were rendered at the same time, and only one had a missing name:
   - The correct template failed with the other one's error.
   - The one with the missing name passed.
   - `sys.stderr` stayed redirected afterwards, so later error output from the process could be lost.

   The timing was arranged to make this happen. In normal use it would depend on two workflows rendering at the same moment.
2. **Should `safe` and `default` work for actions?** Steps receive parameters after `parse_provider_parameters`, but actions receive the original ones (`keep/parser/parser.py:671`). A parameter written with `key`, `safe` and `default` would therefore work in a step but not in an action. In a step, `safe: true` turns the default off, which is easy to get wrong. See [the table above](#filling-in-templates-iohandler).
3. **Should one invalid trigger or alert affect other workflows?** (UC-13) Three errors aren't caught in `insert_events`. In the tests, each of them ended the check, so later workflows didn't start, even for other alerts in the same batch:
   - CEL that doesn't compile (`keep/workflowmanager/workflowmanager.py:426`)
   - an alert with a whole number of 2^63 or more (`keep/workflowmanager/workflowmanager.py:441`)
   - a field in `only_on_change` that the alert doesn't have (`keep/workflowmanager/workflowmanager.py:497`)
4. **Should saving a workflow check that it works?** The code has a note to do so (`keep/api/core/db.py:525`).
5. **Should runs that were put back keep their label?** An incident run that is put back in the queue would be recorded as `type:alert` (`keep/workflowmanager/workflowscheduler.py:486`).
