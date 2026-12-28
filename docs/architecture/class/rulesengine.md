# Classes: rulesengine

> Reverse engineered from commit `e1c34a83` on 2026-12-26. Checked again against commit `8df2584b` on 2026-12-28.

## Summary

The `keep/rulesengine` module has a single class, `RulesEngine`, with two separate jobs. It compares alerts with correlation rules and groups them into incidents, and it works out which saved views a new alert belongs to, so that the web app can refresh them. It keeps no data of its own, so callers create one whenever they need it. The classes around it do the rest: `IncidentBl` closes incidents and announces changes, and `TopologyProcessor` raises incidents for applications without using rules at all. There is no inheritance in this module.

This document shows how the code is organised. For the order in which things happen, see [Correlate alerts](../sequence/correlate-alerts.md).

## Diagram 1: RulesEngine and its callers

```mermaid
classDiagram
    class RulesEngine {
        +string tenant_id
        +Environment env
        +run_rules(events, session) list~IncidentDto~
        +filter_alerts(alerts, cel, alerts_activation) list~AlertDto~
        +get_alerts_activation(alerts)$ list
        +sanitize_cel_payload(payload)$ dict
        +send_workflow_event(tenant_id, session, incident_dto, action)$
        -_check_if_rule_apply(rule, event) list
        -_extract_subrules(expression)$ list
        -_calc_rule_fingerprint(event, rule) list
        -_get_or_create_incident()
        -_process_event_for_history_based_rule()
    }
    class IncidentBl {
        +resolve_incident_if_require(incident) Incident
        +send_workflow_event(incident_dto, action)
        +update_client_on_incident_change(incident_id)
    }
    class SearchEngine {
        +RulesEngine rule_engine
        +search_alerts(query) list~AlertDto~
        +search_preset_alerts(presets, time_stamp) dict
    }
    class MaintenanceWindowsBl {
        +recover_strategy(logger, session)$
    }
    class TopologyProcessor
    class Rule
    class Incident

    SearchEngine "1" *-- "1" RulesEngine : only in unused code
    MaintenanceWindowsBl ..> RulesEngine : run_rules and filter_alerts
    TopologyProcessor ..> RulesEngine : only send_workflow_event
    RulesEngine ..> IncidentBl : creates when needed
    RulesEngine ..> Rule : reads
    RulesEngine ..> Incident : creates and updates
```

In all diagrams, `$` marks a member that belongs to the class itself instead of one object, `-` marks an internal method, and long parameter lists are left out or shortened.

The main caller isn't a class: while handling `process_event`, the function `__handle_formatted_events` uses both `run_rules` and `filter_alerts`.

`SearchEngine` creates a `RulesEngine`, but uses it only in `search_preset_alerts`, which nothing calls. Its working methods, such as `search_alerts`, search the database or Elasticsearch instead.

## Diagram 2: Rules and incidents

```mermaid
classDiagram
    class Rule {
        +string definition_cel
        +int timeframe
        +list grouping_criteria
        +bool multi_level
        +int threshold
        +string create_on
        +string resolve_on
        +bool require_approve
    }
    class RuleCreateDto {
        +string celQuery
        +rule_fields() dict
    }
    class ProvisionedRule {
        +bool adoptExisting
    }
    class CreateIncidentOn {
        <<enumeration>>
        ANY
        ALL
    }
    class ResolveOn {
        <<enumeration>>
        FIRST
        LAST
        ALL
        NEVER
    }
    class Incident {
        +UUID rule_id
        +string rule_fingerprint
        +bool is_visible
        +bool is_candidate
    }

    RuleCreateDto <|-- ProvisionedRule
    RuleCreateDto ..> Rule : saved as
    Rule ..> CreateIncidentOn
    Rule ..> ResolveOn
    Rule "0..1" --> "0..*" Incident : creates
```

`RuleCreateDto` is what the API receives. `ProvisionedRule` is a stricter form for rules loaded from files.

## Diagram 3: Incidents by application

```mermaid
classDiagram
    class TopologyProcessor {
        +bool enabled
        +int process_interval
        +dict enabled_tenants
        +get_instance()$ TopologyProcessor
        +start()
        +stop()
        -_process_tenant(tenant_id)
        -_create_application_based_incident()
        -_update_application_based_incident()
    }
    class TopologiesService {
        +get_all_topology_data(tenant_id, session)$ list
        +get_applications_by_tenant_id(tenant_id, session)$ list
    }
    class TenantConfiguration {
        +get_configuration(tenant_id, config_name)
    }
    class TopologyApplicationDtoOut {
        +UUID id
        +string name
        +list services
    }
    class RulesEngine
    class Incident

    TopologyProcessor --> TenantConfiguration : reads settings
    TopologyProcessor ..> TopologiesService : loads services and applications
    TopologiesService ..> TopologyApplicationDtoOut : returns
    TopologyProcessor ..> Incident : creates and updates
    TopologyProcessor ..> RulesEngine : announces changes
```

`TopologiesService` has many more methods for editing the service map. Only the two used here are shown. `TenantConfiguration` is a wrapper: `get_configuration` belongs to the single `_TenantConfiguration` object it hands out.

## Walkthrough

### RulesEngine

- **It is created for each use** and holds only the tenant and a CEL environment. Rules are read from the database on every call to `run_rules`.
- **`run_rules`** compares rules with alerts. `_run_cel_rules` holds the main loop, and the other internal methods handle one decision each.
- **`filter_alerts`** answers a different question: which of these alerts match this expression? It doesn't touch rules, incidents or the database. Its result only decides which saved views the web app is told to refresh.
- **`send_workflow_event`** has nothing to do with rules. It wraps two calls to `IncidentBl`, and is the only part `TopologyProcessor` uses.
- Importing the module changes how `celpy` objects are printed, for the whole process, to save time.

### Two ways of reading CEL

`RulesEngine` reads CEL in two ways, and the alert list in the web app has a third, which turns it into a database query. Opening a saved view uses the alert list. The same expression can give different answers in each. I ran all three on the same alerts (the last one on SQLite):

| Expression | Alert | In a rule | In `filter_alerts` | In the alert list |
|---|---|---|---|---|
| `severity > "info"` | `critical` | **No match** | Match | Match |
| `severity >= "high"` | `critical` | **No match** | Match | Match |
| `severity < "high"` | `critical` | **Match** | No match | No match |
| `severity == "critical"` | `critical` | Match | Match | Match |
| `source == "grafana"` | Sources `grafana` and `prometheus` | Match | No match | Match |
| `source.contains("prometheus")` | Sources `grafana` and `prometheus` | No match | Match | No match |

- **Severity:** `filter_alerts` turns severities into numbers first, using `preprocess_cel_expression`. `_check_if_rule_apply` doesn't, so it compares the words alphabetically, and "critical" comes before "high".
- **Source:** rules use only the first source. `filter_alerts` joins all sources with commas. The alert list uses the type of the tool that sent the alert.
- **So a saved view can miss a refresh:** with `source == "grafana"`, an alert with two sources appears in the view, but the web app isn't told to reload it.

Workflow triggers treat severity like the alert list does. See the [workflowmanager design](../lld/workflowmanager.md#matching-an-alert-insert_events).

### Values that CEL can't read

I tested two kinds of alert that both ways of reading CEL can't handle:

| Alert contains | In `run_rules` | In `filter_alerts` |
|---|---|---|
| A whole number of 2^63 or more | **The run can stop, or reuse an old result.** See [question 5](#open-questions) | Error, so no saved view is told to refresh |
| A field with an empty name | This alert is skipped for the rule, and the error is logged | Error, so no saved view is told to refresh |

The alerts are still saved, because both errors are caught by the caller and logged. The exception is a large number while a maintenance window is active: then [the whole delivery fails](tasks.md#open-questions), as question 6 there shows. The same number sent as text causes no problem.

### IncidentBl

- It belongs to `keep/api/bl` and also handles [changes made by people](../sequence/manage-incident.md).
- The two modules depend on each other indirectly: `RulesEngine` uses `IncidentBl`, and `MaintenanceWindowsBl`, also in `keep/api/bl`, uses `RulesEngine`.

### TopologyProcessor

- **One per process,** running in its own thread. Unlike `WorkflowManager`, creating it isn't protected by a lock.
- It works from alerts already saved, not from new ones, and never reads a `Rule`.
- The application argument in its methods is labelled `TopologyServiceApplication`, but is really a `TopologyApplicationDtoOut`.

### Where the logic lives

Much of the correlation logic is in functions in `keep/api/core/db.py`, not in these classes:

| Function | Decides |
|---|---|
| `get_incident_for_grouping_rule` | Which incident to use, and whether it has expired |
| `create_incident_for_grouping_rule` | How a new incident is filled in |
| `add_alerts_to_incident` | Severity, counts and times of the incident |
| `is_all_alerts_resolved` and similar | Whether an incident can be resolved |

### Unused code

No calls were found to these:

- `TopologyProcessor._get_topology_based_incidents` and `_check_topology_for_incidents`. Its `_topology_cache`, `_cache_lock` and `look_back_window` are set but never used.
- `create_incident_for_topology` in `keep/api/core/db.py`.
- `SearchEngine.search_preset_alerts`, and with it `SearchEngine.rule_engine`.

## Traceability

**Previous:** [Correlate alerts](../sequence/correlate-alerts.md) · **Next:** [Low-level design](../lld/rulesengine.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [Checking an alert](../sequence/correlate-alerts.md#diagram-1-checking-an-alert-against-the-rules), [finding an incident](../sequence/correlate-alerts.md#diagram-2-finding-or-starting-an-incident), [after an alert is saved](../sequence/receive-alerts.md#diagram-3-after-the-alert-is-saved) | [`RulesEngine`, `IncidentBl`](#diagram-1-rulesengine-and-its-callers), [`Rule`, `Incident`](#diagram-2-rules-and-incidents) | [`rulesengine`](../lld/rulesengine.md); [`incident`](../lld/incident.md), in part |
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [Incidents by application](../sequence/correlate-alerts.md#diagram-4-incidents-by-application) | [`TopologyProcessor`, `TopologiesService`](#diagram-3-incidents-by-application), in part | [`topologies`](../lld/topologies.md) |
| [UC-07](../00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [Where Elasticsearch is used](../sequence/monitor-alerts.md#where-elasticsearch-is-used) | [`SearchEngine`, `filter_alerts`](#diagram-1-rulesengine-and-its-callers), in part | [`searchengine`](../lld/searchengine.md) |

"In part" means only the classes that work with `RulesEngine` are covered.

**Participants not shown as classes:** `process_event` is a function, and the "Database" is a set of functions in `keep/api/core/db.py`. `WorkflowManager` is in the [workflowmanager classes](workflowmanager.md).

## Sources

| Element | Source |
|---|---|
| `RulesEngine` | `keep/rulesengine/rulesengine.py:52` |
| Main loop | `keep/rulesengine/rulesengine.py:73` |
| Reading CEL in rules | `keep/rulesengine/rulesengine.py:460`, `:468` |
| Reading CEL in `filter_alerts` | `keep/rulesengine/rulesengine.py:663`, `:680`, `:701` |
| Source in the alert list | `keep/api/core/alerts.py:47` |
| Errors that aren't skipped | `keep/rulesengine/rulesengine.py:94`, `:710` |
| Severity as a number | `keep/api/utils/cel_utils.py:6` |
| Changed printing of CEL objects | `keep/rulesengine/rulesengine.py:36` |
| `IncidentBl` | `keep/api/bl/incidents_bl.py:58` |
| `SearchEngine` | `keep/searchengine/searchengine.py:26`, `:158`, `:184` |
| `MaintenanceWindowsBl` | `keep/api/bl/maintenance_windows_bl.py:33`, `:266`, `:294` |
| Called from alert processing | `keep/api/tasks/process_event_task.py:563`, `:626` |
| `Rule`, `ResolveOn`, `CreateIncidentOn` | `keep/api/models/db/rule.py:37`, `:12`, `:20` |
| `RuleCreateDto`, `ProvisionedRule` | `keep/api/models/rule.py:6`, `keep/api/bl/correlation_rules_provisioning.py:66` |
| `TopologyProcessor` | `keep/topologies/topology_processor.py:29` |
| `TopologiesService` | `keep/topologies/topologies_service.py:115` |
| `TenantConfiguration` | `keep/api/core/tenant_configuration.py:10` |
| Existing tests | `tests/test_rules_engine.py`, `tests/test_topology.py`, `tests/test_rules_api.py`, `tests/test_correlation_rules_provisioning.py`, `tests/test_alert_evaluation.py`, `tests/test_incidents.py`, `tests/test_auto_resolve_workflow.py`. `tests/test_search_alerts.py` also calls `filter_alerts`, but without creating a `RulesEngine`, which raises a `TypeError` |

## Inferred

- **"Unused code"** is based on searching for the names in `keep`, `ee`, `scripts` and `tests`.

## Open questions

Questions 1, 2 and 5 were tested by running Keep's own code with the project's version of `cel-python`. Questions 3 and 4 come from reading the code. More questions about this flow are in [Correlate alerts](../sequence/correlate-alerts.md#open-questions).

1. **Should rules compare severity by importance?** (UC-09) A rule such as `severity >= "high"` misses `critical` alerts without any error, as the table above shows. The alert list and workflow triggers handle the same expression correctly. The web app's rule form offers `>`, `<`, `>=` and `<=`, and lists severity as a field (`keep-ui/app/(keep)/rules/CorrelationSidebar/RuleFields.tsx:27`). What it produces depends on the order of the steps, as a test with the form's own library showed:
   - **Operator first, then the value:** the form turns the value into a number (`keep-ui/app/(keep)/rules/CorrelationSidebar/RuleFields.tsx:48`), and "high" becomes `severity >= NaN` ("not a number"). A rule with this text raises an error for every alert, so it never matches. The form then shows "Rule value is required", but I didn't test whether it can still be saved.
   - **Value first, then the operator:** the rule is `severity >= "high"`, which misses `critical` alerts. The form's preview uses the alert list, so it shows alerts that the rule then misses.
2. **Should extra brackets break a rule?** (UC-09) `((severity == "high") || (severity == "low"))` raised a `CELParseError` in a rule but worked in `filter_alerts` and the alert list, because `_extract_subrules` cuts the text at `) || (`. The error is only logged, so the rule would never match. The web app's form doesn't add such brackets, so this affects rules from the API or from files.
3. **Should `send_workflow_event` move to `IncidentBl`?** `TopologyProcessor` depends on `RulesEngine` only for this method. This is a design choice, not a fault.
4. **Should correlation logic live in one place?** It is split between `RulesEngine` and `keep/api/core/db.py`, so a change often touches both.
5. **Should one alert be able to stop the rules for the others?** (UC-09) A whole number of 2^63 or more in an alert raises `ValueError: overflow`, which `_run_cel_rules` catches but doesn't skip (`keep/rulesengine/rulesengine.py:94`). In the tests:
   - **When it was the first alert checked,** the whole run stopped with an `UnboundLocalError`. A normal alert in the same batch was saved, but never compared with the rule.
   - **When it came after a matching alert,** it was added to that alert's incident, although it didn't match the rule.
