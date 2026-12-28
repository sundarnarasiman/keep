# Classes: workflowmanager

> Reverse engineered from commit `f68c6c58` on 2026-12-26. Checked again against commit `5da246d7` on 2026-12-28.

## Summary

The `keep/workflowmanager` module decides which workflows should run, and runs them. It has four main classes: `WorkflowManager` matches events to workflows, `WorkflowScheduler` queues and starts runs, `WorkflowStore` loads and saves workflows, and `Workflow` is one workflow ready to run. A `Workflow` is made of `Step` objects from `keep/step`, and is built from YAML by `Parser`. There is almost no inheritance: the classes work together by holding or calling each other. Inheritance appears only where new kinds can be added, such as conditions and throttles.

This document shows how the code is organised. For the order in which things happen, see [Run workflows](../sequence/run-workflows.md).

## Diagram 1: The module

```mermaid
classDiagram
    class WorkflowManager {
        +list PREMIUM_PROVIDERS$
        +WorkflowScheduler scheduler
        +WorkflowStore workflow_store
        +bool started
        +get_instance()$ WorkflowManager
        +start()
        +stop()
        +insert_events(tenant_id, events)
        +insert_incident(tenant_id, incident, trigger)
        -_run_workflow(workflow, workflow_execution_id)
    }
    class WorkflowScheduler {
        +int MAX_WORKERS$
        +list workflows_to_run
        +Lock lock
        +ThreadPoolExecutor executor
        +WorkflowManager workflow_manager
        +WorkflowStore workflow_store
        +start()
        +stop()
        +handle_manual_event_workflow() string
    }
    class WorkflowStore {
        +Parser parser
        +get_workflow(tenant_id, workflow_id) Workflow
        +get_workflow_from_dict(tenant_id, workflow_dict) Workflow
        +get_all_workflows(tenant_id, exclude_disabled) list
        +create_workflow(tenant_id, created_by, workflow)
        +delete_workflow(tenant_id, workflow_id)
        +provision_workflows(tenant_id)$ list
    }
    class Workflow {
        +string workflow_id
        +list~Step~ workflow_steps
        +list~Step~ workflow_actions
        +Step on_failure
        +ContextManager context_manager
        +run(workflow_execution_id)
        +run_steps()
        +run_actions()
        +check_run_permissions()$ bool
    }
    class WorkflowStrategy {
        <<enumeration>>
        NONPARALLEL
        NONPARALLEL_WITH_RETRY
        PARALLEL
    }
    class WorkflowStatus {
        <<enumeration>>
        SUCCESS
        ERROR
        PROVIDERS_NOT_CONFIGURED
    }

    WorkflowManager "1" *-- "1" WorkflowScheduler : creates
    WorkflowScheduler "1" --> "1" WorkflowManager : calls back to run
    WorkflowManager "1" *-- "1" WorkflowStore : creates
    WorkflowScheduler "1" *-- "1" WorkflowStore : creates its own
    WorkflowStore ..> Workflow : loads
    WorkflowManager ..> Workflow : runs
    WorkflowScheduler ..> WorkflowStatus : records
    WorkflowScheduler ..> WorkflowStrategy : checks
```

In all diagrams, `$` marks a member that belongs to the class itself instead of one object, `-` marks an internal method, and long parameter lists are shortened.

## Diagram 2: Building a workflow

```mermaid
classDiagram
    class WorkflowStore {
        +get_workflow(tenant_id, workflow_id) Workflow
        +get_workflow_meta_data() tuple
        +pre_parse_workflow_yaml(yaml_content)$ PreparsedWorkflowDTO
    }
    class Parser {
        +parse(tenant_id, parsed_workflow_yaml) list~Workflow~
        +parse_interval(workflow) int
        +parse_disabled(workflow_dict)$ bool
        +parse_provider_parameters(provider_parameters)$ dict
        +get_providers_from_workflow_dict(workflow)
        +get_triggers_from_workflow_dict(workflow)
    }
    class ActionsCRUD {
        +get_all_actions(tenant_id)$ list~ActionDTO~
    }
    class ProvidersFactory {
        +get_provider()$ BaseProvider
        +get_installed_providers(tenant_id)$ list
    }
    class ContextManager
    class Workflow
    class Step
    class StepProviderParameter {
        +string key
        +bool safe
    }
    class PreparsedWorkflowDTO {
        +string id
        +string name
        +int interval
        +bool disabled
    }

    WorkflowStore "1" *-- "1" Parser
    WorkflowStore ..> PreparsedWorkflowDTO : creates
    Parser ..> ContextManager : creates one per workflow
    Parser ..> ProvidersFactory : gets providers from
    Parser ..> ActionsCRUD : gets reusable actions from
    Parser ..> Step : creates
    Parser ..> StepProviderParameter : creates
    Parser ..> Workflow : creates
```

## Diagram 3: Running a workflow

```mermaid
classDiagram
    class Workflow {
        +run(workflow_execution_id)
        +run_steps()
        +run_action(action)
        +run_actions()
    }
    class Step {
        +string step_id
        +StepType step_type
        +dict config
        +BaseProvider provider
        +dict provider_parameters
        +bool continue_to_next_step
        +bool continue_on_error
        +run() bool
    }
    class StepType {
        <<enumeration>>
        STEP
        ACTION
    }
    class ContextManager {
        +string tenant_id
        +AlertDto event_context
        +IncidentDto incident_context
        +dict steps_context
        +dict secret_context
        +set_event_context(event)
        +set_incident_context(incident)
        +set_step_context(step_id, results)
        +get_full_context() dict
    }
    class IOHandler {
        +render(template)
        +render_context(context_to_render) dict
        +parse(string)
    }
    class BaseProvider {
        <<abstract>>
        +list results
        +query()
        +notify()
        +expose()
    }
    class StepError
    class ActionError

    Workflow "1" *-- "0..*" Step : steps, actions, on_failure
    Workflow "1" --> "1" ContextManager
    Workflow "1" *-- "1" IOHandler
    Step "0..*" --> "1" ContextManager : shares
    Step "1" *-- "1" IOHandler
    Step "1" --> "1" BaseProvider : queries or notifies
    Step --> StepType
    BaseProvider --> ContextManager
    IOHandler --> ContextManager : reads values from
    Step ..> StepError : raises inside
    Step ..> ActionError : raises to the caller
```

## Diagram 4: Conditions and throttles

```mermaid
classDiagram
    class ConditionFactory {
        +get_condition()$ BaseCondition
    }
    class BaseCondition {
        <<abstract>>
        +apply()*
        +get_compare_to()
        +get_compare_value()
    }
    class ThresholdCondition
    class AssertCondition
    class StddevCondition
    class ThrottleFactory {
        +get_instance()$ BaseThrottle
    }
    class BaseThrottle {
        <<abstract>>
        +check_throttling()* bool
    }
    class OneUntilResolvedThrottle

    BaseCondition <|-- ThresholdCondition
    BaseCondition <|-- AssertCondition
    BaseCondition <|-- StddevCondition
    BaseThrottle <|-- OneUntilResolvedThrottle
    ConditionFactory ..> BaseCondition : creates
    ThrottleFactory ..> BaseThrottle : creates
    Step ..> ConditionFactory : uses
    Step ..> ThrottleFactory : uses
```

These are all the existing kinds: three conditions and one throttle.

## Walkthrough

### WorkflowManager

- **One per process.** `get_instance` creates it on first use, protected by a lock. Calling the class directly would create a second queue that nothing empties.
- **It both chooses and runs.** `insert_events` and `insert_incident` choose workflows. `_run_workflow` runs one, but it is called by `WorkflowScheduler`, so the two classes depend on each other.
- It adds directly to `scheduler.workflows_to_run`, using the scheduler's lock, instead of calling a method.
- `PREMIUM_PROVIDERS` lists the providers that are blocked on the hosted, multi-tenant login types: `bash`, `python`, `llamacpp` and `ollama`. The check looks at steps and actions, but not at the `on-failure` action. This does no harm today, because these four providers can only be used in steps. See also question 2 in the [high-level design](../02-high-level-design.md#open-questions).

### WorkflowScheduler

- It owns the queue, the lock and the thread pool. Its loop takes one thread from that pool.
- `handle_manual_event_workflow` is the way in for on-demand and test runs. The API reaches it through `WorkflowManager.scheduler`.
- It shares nothing with other processes except the database.

### WorkflowStore

- It is created freely: once by the manager, once by the scheduler, and again for most API requests about workflows. It holds no workflows itself; they come from the database each time.
- Despite its name, it also parses YAML, loads templates from a folder, and creates workflows from files at startup.
- In this file, `WorkflowModel` is the database table class and `Workflow` is the runtime class. See [names used more than once](../04-object-model.md#names-used-more-than-once).

### Workflow and Step

- A `Workflow` is used for one run. `insert_events` builds a new one for each queued run, because running changes its `ContextManager`.
- Steps and actions are both `Step` objects. `step_type` decides whether the provider's `query` or `notify` is called.
- `Workflow` creates an `IOHandler`, but never uses it (the attribute is misspelled `io_nandler`). Each `Step` renders its values with its own.
- All steps in a workflow share one `ContextManager`. This is how a step reads the results of earlier ones.

### Errors

- `Step.run` turns every failure into `ActionError`, even for steps. `StepError` is only raised inside it.
- `ProviderConfigurationException`, from `ProvidersFactory`, means a tool isn't set up. It is handled separately when a workflow is loaded.

### Adding new kinds

| To add | Create | Naming rule |
|---|---|---|
| A condition | `keep/conditions/<type>_condition.py` | `<Type>Condition`, extending `BaseCondition` |
| A throttle | `keep/throttles/<type>_throttle.py` | `<Type>Throttle`, extending `BaseThrottle` |
| A step or action for a tool | A new provider | See `ProvidersFactory` |

The factories load them by name, so a wrong name shows up only when a workflow uses it.

### Unused code

No calls were found to these in `keep`:

- `WorkflowManager._apply_filter`, `_get_event_value` and `_run_workflows_from_cli`. `_get_workflow_results` is used only by a test.
- The `Condition` class in `keep/conditions/__init__.py`, which `BaseCondition` replaces.
- `ContextManager.set_last_workflow_run`, `WorkflowStore.get_workflows_from_path` and `Parser._parse_id` are called only by tests.
- `Parser._load_actions_from_file` and `_parse_providers_from_workflow`. `_parse_actions_from_file` is the one in use.
- `Workflow.io_nandler` and `Step.conditions_results` are set, but never read.
- The setting `WORKFLOWS_MAX_WORKERS` is read (`keep/workflowmanager/workflowscheduler.py:38`), but has no effect. The number of threads comes from `KEEP_MAX_WORKFLOW_WORKERS`.

## Traceability

**Previous:** [Run workflows](../sequence/run-workflows.md) · **Next:** [Low-level design](../lld/workflowmanager.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [Choosing workflows](../sequence/run-workflows.md#diagram-1-choosing-workflows-for-an-event), [starting the runs](../sequence/run-workflows.md#diagram-2-starting-the-runs) | [`WorkflowManager`, `WorkflowScheduler`, `WorkflowStore`](#diagram-1-the-module) | [`workflowmanager`](../lld/workflowmanager.md) |
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [Running one workflow](../sequence/run-workflows.md#diagram-3-running-one-workflow), [running one step](../sequence/run-workflows.md#diagram-4-running-one-step-or-action) | [`Workflow`, `Step`, `ContextManager`, `IOHandler`](#diagram-3-running-a-workflow), [conditions and throttles](#diagram-4-conditions-and-throttles) | [`workflowmanager`](../lld/workflowmanager.md) |
| [UC-14](../00-business-use-cases.md#uc-14-run-a-workflow-on-demand) | [Running one workflow](../sequence/run-workflows.md#diagram-3-running-one-workflow) | [`WorkflowScheduler`](#workflowscheduler) | [`workflowmanager`](../lld/workflowmanager.md) |

Other flows that call `WorkflowManager`: [receive an alert](../sequence/receive-alerts.md#diagram-3-after-the-alert-is-saved), [correlate alerts](../sequence/correlate-alerts.md#diagram-1-checking-an-alert-against-the-rules) and [manage an incident](../sequence/manage-incident.md#diagram-2-changing-the-status).

**Participants not shown as classes:** the "Database" is a set of functions in `keep/api/core/db.py`. `EnrichmentsBl` belongs to `keep/api/bl`.

## Sources

| Element | Source |
|---|---|
| `WorkflowManager` | `keep/workflowmanager/workflowmanager.py:27` |
| Creating the single instance | `keep/workflowmanager/workflowmanager.py:34` |
| Adding to the queue | `keep/workflowmanager/workflowmanager.py:166`, `:586` |
| `WorkflowScheduler`, `WorkflowStatus` | `keep/workflowmanager/workflowscheduler.py:75`, `:41` |
| Calling back to the manager | `keep/workflowmanager/workflowscheduler.py:228` |
| `WorkflowStore` | `keep/workflowmanager/workflowstore.py:35` |
| `Workflow`, `WorkflowStrategy` | `keep/workflowmanager/workflow.py:22`, `:13` |
| `Step`, `StepType`, `StepError` | `keep/step/step.py:19`, `:14`, `:400` |
| `StepProviderParameter` | `keep/step/step_provider_parameter.py:4` |
| `ActionError` | `keep/exceptions/action_error.py:1` |
| `Parser` | `keep/parser/parser.py:20` |
| `ActionsCRUD` | `keep/actions/actions_factory.py:15` |
| `ContextManager` | `keep/contextmanager/contextmanager.py:20` |
| `IOHandler` | `keep/iohandler/iohandler.py:74` |
| Conditions | `keep/conditions/base_condition.py:11`, `keep/conditions/condition_factory.py:7` |
| Throttles | `keep/throttles/base_throttle.py:10`, `keep/throttles/throttle_factory.py:6` |
| `BaseProvider` | `keep/providers/base/base_provider.py:47` |
| Blocked providers | `keep/workflowmanager/workflowmanager.py:29`, `:617`, `keep/parser/parser.py:129`, `:188` |
| Shutdown | `keep/workflowmanager/workflowmanager.py:67`, `keep/api/api.py:204` |
| On-demand and test runs | `keep/api/routes/workflows.py:417`, `:558` |
| Existing tests | `tests/test_workflowmanager.py`, `tests/test_workflowstore.py`, `tests/test_workflow_execution.py`, `tests/test_steps.py`, `tests/test_parser.py`, `tests/test_contextmanager.py`, `tests/test_iohandler.py`, `tests/test_conditions.py`, `tests/test_workflow_filters.py`, `tests/test_workflow_cel_filter.py`, `tests/test_workflow_severity_comparisons.py`, `tests/test_workflow_secrets_lazy_load.py`, `tests/test_actions.py`. None found for the throttle or for blocked providers |

## Inferred

- **"Unused code"** is based on searching for the names in `keep`, `ee`, `scripts` and `tests`. Something outside this repository could still use them.

## Open questions

Question 1 was partly tested, as described. The rest come from reading the code.

1. **Is the provider cache meant to turn on when it is set to `false`?** `KEEP_USE_PROVIDER_CACHE` is read as text, and any text counts as "on" (`keep/parser/parser.py:24`). I confirmed that `false` is read as on. When the cache is on, it is refreshed only if a tool is added or removed, so changed credentials would keep their old values in `WorkflowManager` and `WorkflowScheduler`.
2. **Is the shutdown meant to rely on an error?** `WorkflowManager.stop` isn't asynchronous, but `keep/api/api.py:204` waits for it as if it were. The resulting `TypeError` is ignored there, with a comment about tests.
3. **Should step failures be handled in `Workflow.run`?** It catches `StepError`, but `Step.run` always raises `ActionError`, so that block, which only logs, appears never to run (`keep/workflowmanager/workflow.py:193`). The failure is still handled further up.
4. **Should `WorkflowStore` be split?** It loads, parses, provisions and searches templates. This is a design choice, not a fault.
