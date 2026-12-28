# Low-level design: dashboard

> Reverse engineered from commit `56a8058b` on 2026-12-27. Checked again against commit `92f065ab` on 2026-12-28.

## Summary

This is the guide for changing dashboards, their figures, and the figures for Prometheus: `keep/api/routes/dashboard.py`, `keep/api/routes/metrics.py`, `keep/api/core/metrics.py`, the counting functions in `keep/api/core/db.py`, and the dashboard page in the web app. It covers how figures are counted by hour, how dashboards are saved, and which settings and tests exist. The most important things to know are that all times must be in UTC, that the last person to save a dashboard wins, and that `/metrics/processing` fails unless `PROMETHEUS_MULTIPROC_DIR` is set.

Read these first:

- [Report on operational performance](../sequence/report-performance.md) for the order in which things happen, and for how the dashboard and the report differ.
- [Classes](../class/dashboard.md) for how the code is organised, and which widgets exist.

The incident report has its own [low-level design](incident.md).

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `routes/dashboard.py` | Saves dashboards, and collects the four lists of figures | Check what is inside a dashboard |
| Counting functions in `db.py` | Count by hour, and fill the gaps with 0 | Limit the period, or remember results |
| `core/metrics.py` | Defines the counters | Fill them. The code that does the work does that |
| `routes/metrics.py` | Turns counters or database figures into text for Prometheus | Check that the text is valid |
| Dashboard page in the web app | Decides what a widget is, loads its data and draws it | Update metric widgets on a timer |

## Diagram: Counting by hour

All four counting functions behind `/dashboard/metric-widgets` work like this.

```mermaid
flowchart TB
    start(["time_stamp from the address"])
    both{"Start and end<br/>both given?"}
    day["Use the last 24 hours, UTC"]
    query["Count by hour in the database,<br/>with the date as text"]
    first["Begin at the full hour<br/>of the start"]
    more{"Later than<br/>the end?"}
    look["Look up this hour by its text,<br/>0 if it isn't there"]
    next["Add one hour"]
    done(["List with one value<br/>for each hour"])
    e500(["500"])

    start --> both
    start -.->|"not a date"| e500
    both -->|"no"| day --> query
    both -->|"yes"| query
    query --> first --> more
    more -->|"no"| look --> next --> more
    more -->|"yes"| done
    more -.->|"only one of them<br/>has a time zone"| e500
```

## Algorithms

### Periods and time zones

The database holds UTC times without a time zone. The functions compare hours as text (`2026-12-27 05`), and never convert a time zone. In the test, for one incident half an hour ago:

| Period in the request | Result |
|---|---|
| With `Z` (UTC), as the web app sends it | Correct |
| Without a time zone | Correct, if it is UTC |
| The same period with `+05:00` | **The incident is missing** |
| Start and end written differently | Server error |
| Start after end | An empty list |
| Only a start, or only an end | **Ignored.** The answer covers the last 24 hours |

The first and last value usually cover only part of an hour, so the last 24 hours give 25 values.

The hours in the answer are UTC as well, without saying so. The web app shows them as they are, so **users in other time zones see shifted times**.

### Time to resolve

`calc_incidents_mttr` adds up the hours from `start_time` to `end_time` for each hour of creation, and divides by the number of incidents. Incidents without either time are left out. Hours without any get 0, so the answer can't tell "nothing resolved" from "resolved at once".

### Alert quality

`get_alerts_metrics_by_provider` uses the last event of each alert. For each chosen detail, it counts the alerts where this detail exists and isn't `false`. In the test, an empty text and an empty list counted as filled in, but the number 0 didn't. The web app turns this into percentages. The joins cause [wrong counts](../class/dashboard.md#open-questions) for alerts with several or removed links to incidents.

The details are read with `json_extract`, which PostgreSQL doesn't have, so the widget [should fail there](../sequence/report-performance.md#inferred).

### Text for Prometheus

`get_metrics` puts the text together by hand:

| Text from users | Protected? |
|---|---|
| Incident names | **No.** A line break, or a `\` at the end, makes the whole answer unreadable. With a quote, the reader in the test cut the name off there. Prometheus itself may be stricter |
| Values of extra `labels` | Partly. `chevron` turns quotes into `&quot;`, so the value looks wrong, but stays readable |
| Names of extra `labels` | Only dots are replaced |

The library that is already used for the other counters, `prometheus_client`, can write this text correctly.

## Data written

| Table | When | Note |
|---|---|---|
| `dashboard` | On create, save and delete, and at startup from `KEEP_DASHBOARDS` | Names are unique for each tenant. Deleting is final |

A save replaces the whole `dashboard_config`. It contains the figures and saved views of that moment too, although the page loads them again.

An empty `dashboard_config` (`{}`) or an empty name in a save request is ignored, and the old value stays.

## Configuration

| Setting | Default | Note |
|---|---|---|
| `KEEP_DASHBOARDS` | Not set | A JSON **list**. Each entry needs `dashboard_name` and `dashboard_config`, or Keep doesn't start. A single entry without the list stops it too. `dashboard_config` needs `layout` and `widget_data`, which isn't checked (see [question 5](#open-questions)) |
| `PROVISION_RESOURCES` | `true` | With `false`, `KEEP_DASHBOARDS` is ignored |
| `PROMETHEUS_MULTIPROC_DIR` | None that works | **Must be set.** `core/metrics.py` has the default `/tmp/prometheus`, but only creates the folder. The library reads the setting itself, and doesn't find it |
| `KEEP_NO_AUTH_METRICS` | `false` | Read when Keep starts |
| `KEEP_METRICS` | `true` | Counts web requests |

In the test, `/metrics/processing` answered with a server error when `PROMETHEUS_MULTIPROC_DIR` wasn't set. Of the compose files, only `docker-compose.yml` sets it. This answers [question 6 of the architecture document](../01-architecture.md#open-questions).

## Error handling

| Situation | Answer |
|---|---|
| Name already used, on create or rename | Server error |
| Unknown dashboard, on save | Server error |
| Unknown dashboard, on delete | 404 |
| Period isn't valid JSON | 400 |
| Period is JSON, but not an object, such as `5` | 400 |
| Period is JSON, but not dates | Server error |
| `KEEP_DASHBOARDS` isn't valid JSON | Logged, ignored |
| An entry in it is incomplete | Keep doesn't start |
| An entry in it already exists | Logged as an error at every start, and not changed |

## Concurrency and speed

- **The last save wins.** If two people edit the same dashboard, the second save removes the changes of the first, without a notice. `updated_at` isn't compared.
- Opening a dashboard runs one database query for each of the four lists. The API can leave lists out (`mttr=false` and so on), but the web app never does.
- The time grows with the length of the period, not only with the amount of data. With almost no data, 30 days took 0.15 seconds, one year 1.3, and 37 years 48. There is no upper limit.
- `alert` has an index for tenant and time, and `workflowexecution.started` has one too. `incident.creation_time` has none.
- Each process writes its own counter files. No code was found that cleans up after a process that has ended.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| A metric widget | A counting function in `db.py`, `get_metric_widgets`, and the list in `useDashboardMetricWidgets.ts` | Each entry needs `timestamp`, and `number` as the value. `mttr` is a special case in `metric-grid-item.tsx` |
| A table widget | `GENERIC_METRICS` in `generic-metrics-widget-form.tsx`, and a `case` in `generic-metrics-grid-item.tsx` | |
| A new widget type | `WidgetType`, `WidgetModal` and `GridItem` | `GridItem` looks at the filled field, not at the type |
| A counter for Prometheus | `core/metrics.py`, and the place where the work happens | Every different label value adds a new series. Don't use names or IDs of alerts |
| A figure in `/metrics` | `get_metrics` | It is calculated from the database at every request |

## Tests

| Area | Tests |
|---|---|
| `KEEP_DASHBOARDS`, valid and invalid JSON | `tests/test_provisioning.py` |
| `/metrics`, with one incident | `test_add_remove_alert_to_incidents` in `tests/test_metrics.py` |

**No tests were found for:** saving, renaming or deleting a dashboard, `/dashboard/metric-widgets`, any counting function, alert quality, `/metrics/processing`, or the dashboard page.

```bash
poetry run pytest tests/test_provisioning.py tests/test_metrics.py --non-integration
```

## Before you change something

1. **Convert periods to UTC in one place.** The function that reads the period exists [twice](../class/dashboard.md#the-four-counting-functions), so change both or merge them.
2. **Test all three databases.** Each counting function writes the hour differently for SQLite, MySQL and PostgreSQL. The texts must match exactly, or the values become 0 without an error.
3. **Keep the shape of `dashboard_config`.** Existing dashboards are stored in it, and nothing converts them. The page needs `layout` and `widget_data`. In the test, it crashed without `layout`.
4. **Changing `get_provider_distribution` also changes the providers page.** It uses the same function in another form.
5. **Changing what counts as an incident changes old charts too,** because everything is calculated anew each time.

## Traceability

**Previous:** [Classes: dashboard](../class/dashboard.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [`Dashboard`, `TimeStampFilter`](../class/dashboard.md#diagram-1-the-api), [`WidgetData`](../class/dashboard.md#diagram-2-widgets-in-the-web-app) | [Counting by hour](#diagram-counting-by-hour), [data](#data-written), [errors](#error-handling), [adding widgets](#extension-points) | `keep/api/routes/dashboard.py`, `keep/api/core/db.py`, `keep-ui/app/(keep)/dashboard` |
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [Figures for Prometheus](../class/dashboard.md#diagram-3-figures-for-prometheus) | [Text for Prometheus](#text-for-prometheus), [settings](#configuration) | `keep/api/routes/metrics.py`, `keep/api/core/metrics.py` |

## Sources

| Element | Source |
|---|---|
| Last 24 hours, and the four lists | `keep/api/routes/dashboard.py:161`, `:166` |
| Reading the period | `keep/api/models/time_stamp.py:18` |
| Counting by hour | `keep/api/core/db.py:3128`, `:3154`, `:3284`, `:3360` |
| Time to resolve | `keep/api/core/db.py:3437` |
| Alert quality | `keep/api/core/db.py:5582` |
| Saving | `keep/api/core/db.py:3550`, `:3567`, `:3593` |
| Saving in the web app | `keep-ui/app/(keep)/dashboard/[id]/dashboard.tsx:56`, `:111`, `:121`, `keep-ui/app/(keep)/dashboard/GridLayout.tsx:32`, `:39` |
| Startup | `keep/api/routes/dashboard.py:49`, `:60`, `:78`, `keep/api/config.py:29` |
| Text for Prometheus | `keep/api/routes/metrics.py:128`, `:132` |
| Folder for counters | `keep/api/core/metrics.py:5`, `keep/api/routes/metrics.py:50`, `docker-compose.yml:22` |
| Indexes | `keep/api/models/db/alert.py:157`, `keep/api/models/db/workflow.py:131`, `keep/api/models/db/incident.py:98` |
| Period in the web app | `keep-ui/components/filters/GenericFilters.tsx:232` |
| Metric widgets in the web app | `keep-ui/utils/hooks/useDashboardMetricWidgets.ts:31` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** and **"no code was found"** are based on searching for the names.
- **What users see** comes from reading the web app's code, except in questions 5 and 6. There, the dashboard page ran in a simulated browser, with a stand-in for the grid.
- **MySQL and PostgreSQL** weren't run.

## Open questions

Questions 1 to 3 were tested by running the project's code on a temporary SQLite database, and questions 5 and 6 by running the dashboard page in a simulated browser. More questions are in the [sequence document](../sequence/report-performance.md#open-questions) and in [Classes](../class/dashboard.md#open-questions).

1. **Should charts use the user's time zone?** (UC-15) They show UTC without saying so. API users who send another time zone get wrong figures without an error (`keep/api/core/db.py:3154`).
2. **Should `/metrics/processing` work without `PROMETHEUS_MULTIPROC_DIR`?** (UC-15) The default in the code looks as if it should (`keep/api/core/metrics.py:5`).
3. **Should Keep warn when two people edit the same dashboard?** (UC-15) Today, the first person's changes are lost.
4. **Should `KEEP_DASHBOARDS` update existing dashboards?** (UC-15) Today, a dashboard is created once and then belongs to the users, and each restart logs an error for it.
5. **Should Keep check `dashboard_config`?** (UC-15) The API and `KEEP_DASHBOARDS` accept any content. In the test, a dashboard with `{}` was saved, and its page then crashed when it was opened (`keep-ui/app/(keep)/dashboard/[id]/dashboard.tsx:202`).
6. **Should saving on a small screen change the dashboard for everyone?** (UC-15) The grid has only one saved layout, for wide screens, and works out narrower ones itself. The page takes over whatever layout the grid reports (`keep-ui/app/(keep)/dashboard/[id]/dashboard.tsx:111`), and saves it as the wide one. In the test, a narrow layout reported by the stand-in replaced the saved one. That the real grid reports it when the window is narrow is inferred, because the library wasn't run.
