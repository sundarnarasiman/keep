# Classes: dashboard

> Reverse engineered from commit `9705e0d1` on 2026-12-27. Checked again against commit `f3d5eb65` on 2026-12-28.

## Summary

This describes the code behind dashboards and figures, apart from the incident report. It has few classes: most of the work is done by functions in `keep/api/routes/dashboard.py`, `keep/api/routes/metrics.py` and `keep/api/core/db.py`. The API stores a dashboard as one block of data without looking inside. Only the web app knows what a widget is, so the widget types are described here as well, although they are types in TypeScript and not Python classes.

This document shows how the code is organised. For the order in which things happen, see [Report on operational performance](../sequence/report-performance.md). The incident report is described in [Classes: incident](incident.md#diagram-4-the-incident-report).

## Diagram 1: The API

```mermaid
classDiagram
    class dashboard_routes {
        <<module dashboard.py>>
        +read_dashboards()
        +create_dashboard(dashboard_dto)
        +update_dashboard(dashboard_id, dashboard_dto)
        +delete_dashboard(dashboard_id)
        +get_metric_widgets(time_stamp, mttr, apd, ipd, wpd)
        +provision_dashboards(tenant_id)
    }
    class DashboardCreateDTO {
        +string dashboard_name
        +dict dashboard_config
    }
    class DashboardUpdateDTO {
        +string dashboard_name
        +dict dashboard_config
    }
    class DashboardResponseDTO {
        +string id
        +string dashboard_name
        +dict dashboard_config
        +datetime created_at
        +datetime updated_at
    }
    class Dashboard {
        <<table>>
        +string id
        +string tenant_id
        +string dashboard_name
        +dict dashboard_config
        +string created_by
        +string updated_by
        +bool is_active
        +bool is_private
    }
    class TimeStampFilter {
        +datetime lower_timestamp
        +datetime upper_timestamp
    }
    class db_functions {
        <<module db.py>>
        +get_provider_distribution()
        +get_incidents_created_distribution()
        +get_combined_workflow_execution_distribution()
        +calc_incidents_mttr()
    }

    dashboard_routes ..> DashboardCreateDTO : receives
    dashboard_routes ..> DashboardUpdateDTO : receives
    dashboard_routes ..> DashboardResponseDTO : answers with
    dashboard_routes ..> TimeStampFilter : period
    dashboard_routes ..> db_functions : counts with
    db_functions ..> Dashboard : reads and saves
```

`dashboard_routes` and `db_functions` are modules with functions, not classes. The names are chosen for this diagram. Saving and reading dashboards also goes through functions in `db.py`, which aren't listed.

## Diagram 2: Widgets in the web app

```mermaid
classDiagram
    class LayoutItem {
        <<TypeScript>>
        +string i
        +number x
        +number y
        +number w
        +number h
    }
    class WidgetData {
        <<TypeScript>>
        +string name
        +WidgetType widgetType
        +PresetPanelType presetPanelType
        +Preset preset
        +bool showFiringOnly
        +string customLink
    }
    class Threshold {
        <<TypeScript>>
        +number value
        +string color
    }
    class MetricsWidget {
        <<TypeScript>>
        +string id
        +string name
        +list data
    }
    class GenericsMetrics {
        <<TypeScript>>
        +string key
        +string label
        +object meta
    }
    class WidgetType {
        <<enumeration>>
        PRESET
        METRIC
        GENERICS_METRICS
    }
    class PresetPanelType {
        <<enumeration>>
        ALERT_TABLE
        ALERT_COUNT_PANEL
    }

    LayoutItem <|-- WidgetData
    WidgetData --> WidgetType
    WidgetData --> PresetPanelType
    WidgetData "1" *-- "0..*" Threshold : colours
    WidgetData "1" *-- "0..1" MetricsWidget : metric
    WidgetData "1" *-- "0..1" GenericsMetrics : genericMetrics
```

A dashboard's `dashboard_config` holds two lists: `layout` with the positions, and `widget_data` with the widgets.

## Diagram 3: Figures for Prometheus

```mermaid
classDiagram
    class metrics_routes {
        <<module routes/metrics.py>>
        +get_processing_metrics()
        +get_metrics(labels)
    }
    class core_metrics {
        <<module core/metrics.py>>
        +Counter events_in_counter
        +Counter events_out_counter
        +Counter events_error_counter
        +Summary processing_time_summary
        +Gauge running_tasks_gauge
        +Counter workflow_executions_total
        +Histogram workflow_execution_duration
        +Gauge workflow_queue_size
    }
    class MultiProcessCollector {
        <<prometheus_client>>
    }
    class process_event {
        <<function>>
    }
    class alert_routes {
        <<module routes/alerts.py>>
    }
    class WorkflowScheduler
    class WorkflowManager
    class db_functions {
        <<module db.py>>
        +get_last_incidents()
        +get_last_alerts_for_incidents()
        +get_workflow_executions_count()
    }

    process_event ..> core_metrics : counts events
    alert_routes ..> core_metrics : counts running tasks
    WorkflowScheduler ..> core_metrics : counts runs
    WorkflowManager ..> core_metrics : measures duration
    metrics_routes ..> MultiProcessCollector : adds up all processes
    MultiProcessCollector ..> core_metrics : reads through files
    metrics_routes ..> db_functions : for one tenant
```

This shows 8 of the 13 figures. Four others count errors, states and running work in the same way, and one is unused.

## Walkthrough

### Dashboards in the API

- **`dashboard_config` isn't checked.** Any data is accepted, so a mistake shows only when the page is opened.
- `DashboardCreateDTO` is also used for `KEEP_DASHBOARDS`. **An entry without `dashboard_config` stops Keep from starting.** Only invalid JSON, and errors while saving, are handled.
- `is_private` and `created_by` exist in the table, but `DashboardResponseDTO` leaves them out, and `read_dashboards` doesn't pass on who is asking. In the test, a private dashboard wasn't shown even to its owner. Nothing creates one today.
- `is_active` is never read.

### The four counting functions

- They all work in the same way: count by hour in the database, then fill the missing hours with 0.
- `get_provider_distribution` has two forms. With `aggregate_all=True`, it makes the "Alerts/Day" chart. Without it, it makes the small charts for each tool on the providers page. In read-only mode, that page shows **random numbers** instead.
- Their descriptions say that without a period, the last 24 hours are used. In fact, they fail with an `AttributeError`, apart from the second form of `get_provider_distribution`. `get_metric_widgets` always passes a period, so this doesn't happen today.
- The function that reads the period from the address exists twice, with the same content: in `time_stamp.py` and in `time_stamp_helpers.py`.

### Widgets

| Type | Field | Extra data |
|---|---|---|
| `PRESET` | `preset` | `presetPanelType`, `thresholds`, `showFiringOnly`, `customLink`, columns |
| `METRIC` | `metric` | `id` is `mttr`, `apd`, `ipd` or `wpd` |
| `GENERICS_METRICS` | `genericMetrics` | Only `alert_quality` exists |

- **What is drawn depends on which field is filled in, not on `widgetType`.** If a user changes the type of a widget, the old field stays, so both are drawn, and a metric then no longer gets new figures.
- **Data is saved together with the layout.** A saved metric widget contains the figures from the moment of saving, and a saved view its whole definition. The page replaces the figures when it opens. It finds the saved view by its ID and uses the view's current filter, not the saved copy. If the view was deleted, [the widget counts all alerts](#open-questions).
- `countOfLastAlerts` and `presetColumns` are used, but missing from the types.

### Alert quality

`get_alerts_metrics_by_provider` counts the last event of each alert, for each tool. It joins the links to incidents, which has two effects:

- An alert in two incidents counts as two alerts.
- Links that were removed still count. In the test, an alert was removed from both of its incidents, and the result stayed the same.

### Figures for Prometheus

- The counters are created once for each process. The processes write them to files in `PROMETHEUS_MULTIPROC_DIR`, and `MultiProcessCollector` adds them up.
- `workflow_execution_step_duration` is never filled in.
- **With Redis, the two figures for running tasks stay at 0.** They are changed only when the API processes an alert itself (`create_process_event_task`), not by ARQ workers.
- `get_metrics` doesn't use these counters. It writes its answer as text, line by line, which is why [special characters in names](../sequence/report-performance.md#open-questions) can break it.

## Traceability

**Previous:** [Report on operational performance](../sequence/report-performance.md) · **Next:** [Low-level design](../lld/dashboard.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [Building and viewing a dashboard](../sequence/report-performance.md#diagram-1-building-and-viewing-a-dashboard) | [`Dashboard`, `TimeStampFilter`](#diagram-1-the-api), [`WidgetData`](#diagram-2-widgets-in-the-web-app) | [`dashboard`](../lld/dashboard.md) |
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [Figures for Prometheus](../sequence/report-performance.md#diagram-3-figures-for-prometheus) | [`core/metrics.py`, `routes/metrics.py`](#diagram-3-figures-for-prometheus) | [`dashboard`](../lld/dashboard.md) |

**Described elsewhere:** `IncidentReportsBl` in [Classes: incident](incident.md#diagram-4-the-incident-report), `WorkflowScheduler` and `WorkflowManager` in [Classes: workflowmanager](workflowmanager.md), and `process_event` in [Classes: tasks](tasks.md).

## Sources

| Element | Source |
|---|---|
| Requests and their classes | `keep/api/routes/dashboard.py:25`, `:30`, `:35`, `:88`, `:149` |
| `provision_dashboards` | `keep/api/routes/dashboard.py:47`, `:60`, `keep/api/config.py:44` |
| `Dashboard` | `keep/api/models/db/dashboard.py:9` |
| Reading dashboards | `keep/api/core/db.py:3528` |
| `TimeStampFilter`, and both functions | `keep/api/models/time_stamp.py:9`, `:18`, `keep/api/utils/time_stamp_helpers.py:9` |
| Counting functions | `keep/api/core/db.py:3087`, `:3154`, `:3222`, `:3300`, `:3376` |
| Charts on the providers page | `keep/api/routes/providers.py:90` |
| Alert quality | `keep/api/core/db.py:5575`, `:5608` |
| Counters | `keep/api/core/metrics.py:11`, `:64`, `:71` |
| Where they are filled | `keep/api/routes/alerts.py:518`, `:574`, `keep/api/tasks/process_event_task.py:696`, `keep/workflowmanager/workflowscheduler.py:206`, `keep/workflowmanager/workflowmanager.py:685` |
| Prometheus requests | `keep/api/routes/metrics.py:43`, `:56` |
| Widget types | `keep-ui/app/(keep)/dashboard/types.tsx` |
| Drawing a widget | `keep-ui/app/(keep)/dashboard/GridItem.tsx:43` |
| New figures for a metric | `keep-ui/app/(keep)/dashboard/GridLayout.tsx:66` |
| Editing a widget | `keep-ui/app/(keep)/dashboard/WidgetModal.tsx:63`, `keep-ui/app/(keep)/dashboard/widget-types/preset/preset-widget-form.tsx:51` |
| Filter of a saved view widget | `keep-ui/app/(keep)/dashboard/widget-types/preset/preset-grid-item.tsx:34`, `keep-ui/app/(keep)/dashboard/widget-types/preset/widget-alert-count-panel.tsx:38` |
| Existing tests | `tests/test_provisioning.py`, `tests/test_metrics.py`. None found for widgets or the counting functions |

## Inferred

- **What happens in the web app** comes from reading its code, except for the saved view widget and the form for editing a widget. Those were run in a simulated browser, with stand-ins for the API and for the visual parts.
- **"Stay at 0"** for the running tasks with Redis comes from reading the code.
- **"Never read" and "never filled in"** are based on searching for the names.

## Open questions

Questions 1 and 2 were tested by running the project's functions on a temporary SQLite database, and questions 3 and 5 by running the web app's own components. The rest come from reading the code. More questions, including the most important ones, are in the [sequence document](../sequence/report-performance.md#open-questions).

1. **Should a mistake in `KEEP_DASHBOARDS` stop Keep from starting?** (UC-15) An entry without `dashboard_config` raises an error that nothing catches (`keep/api/routes/dashboard.py:60`), while invalid JSON is only logged.
2. **Should alert quality count each alert once?** (UC-15) Alerts in several incidents, and links that were removed, change the figures (`keep/api/core/db.py:5608`). The percentage of alerts in incidents is therefore too high.
3. **Should changing a widget's type remove its old content?** (UC-15) The old field stays (`keep-ui/app/(keep)/dashboard/WidgetModal.tsx:63`). Changing a metric widget to a saved view doesn't work at all: in the test, the form crashed as soon as the type was chosen, because it expects a saved view to be there already (`keep-ui/app/(keep)/dashboard/widget-types/preset/preset-widget-form.tsx:51`).
4. **Are private dashboards planned?** (UC-15) The table is prepared for them, but the rest isn't.
5. **What should a widget show when its saved view was deleted?** (UC-15, UC-07) It then has no filter except the chosen period, so it counts every alert (`keep-ui/app/(keep)/dashboard/widget-types/preset/preset-grid-item.tsx:38`). In the test, both kinds of saved view widget did this, without a warning. The name of the view is missing, but the widget's own name stays, so the wrong number can easily be believed.
