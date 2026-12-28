# Sequence: report on operational performance

> Reverse engineered from commit `e20414e8` on 2026-12-27. Checked again against commit `21fba2c5` on 2026-12-28.

## Summary

This describes the three ways to see how things are going ([UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance)): dashboards that users build in the web app, the incident report, and figures for Prometheus. All of them are calculated from the database, or from counters in memory, at the moment someone asks. Nothing is calculated in advance. They count different things in different ways, so the same measure can have different values in the dashboard and in the report. The incident report has serious faults: it covers the oldest incidents instead of the newest, and ignores the filters chosen in the web app.

**Preconditions**

- Alerts, incidents or workflow runs have been recorded.
- The user has `read:dashboards` (dashboards), `read:alert` (incident report) or `read:metrics` (Prometheus). `admin` and `noc` have all three, but with most login methods the web app shows `noc` users [only the alert pages](control-access.md#what-the-built-in-roles-allow).
- Changing a dashboard needs `write:dashboards`, which only `admin` has.

"Database" stands for the functions in `keep/api/core/db.py`.

## Diagram 1: Building and viewing a dashboard

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/dashboard.py
    participant DB as Database

    User->>UI: open a dashboard
    UI->>API: GET /dashboard
    API->>DB: get_dashboards
    API-->>UI: all dashboards, with their layout
    UI->>API: GET /dashboard/metric-widgets, with the period
    opt No period, or only a start or an end
        API->>API: use the last 24 hours
    end
    API->>DB: count alerts, incidents and workflow runs for each hour, in UTC
    API->>DB: calc_incidents_mttr, for each hour
    API-->>UI: four lists, one value for each hour
    UI-->>User: charts
    opt The user changes the dashboard
        User->>UI: add, move or remove widgets, then save
        UI->>API: POST for a new dashboard, PUT for a known one
        API->>DB: create_dashboard or update_dashboard, commit
        alt The name is already used
            API-->>UI: server error
        end
        API-->>UI: the saved dashboard
    end
```

All four lists are loaded, even if the dashboard shows only one of them. Widgets for saved views and for alert quality use other requests, described [below](#dashboards).

## Diagram 2: The incident report

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/incidents.py
    participant RBL as IncidentReportsBl
    participant DB as Database
    participant AI as OpenAI

    User->>UI: Generate report
    UI->>API: GET /incidents/report, with a filter
    Note over UI,API: Most of the filter gets lost. See open question 2
    API->>RBL: get_incident_reports
    RBL->>DB: query_incidents, at most 100, oldest first
    opt OPENAI_API_KEY is set
        RBL->>AI: name, summary, severity and services of up to 40 incidents
        alt The AI fails
            RBL-->>UI: server error, and the web app keeps showing the loading sign
        end
        AI-->>RBL: most frequent causes
    end
    RBL->>RBL: calculate times, severities, services and recurring incidents
    RBL-->>API: IncidentReport
    API-->>UI: report
    UI-->>User: report, can be printed
```

## Diagram 3: Figures for Prometheus

```mermaid
sequenceDiagram
    autonumber
    participant Work as Alert processing and workflows
    participant Mem as Counters (core/metrics.py)
    participant Prom as Prometheus
    participant API as api/routes/metrics.py
    participant DB as Database
    participant Graf as Grafana

    Work->>Mem: count events, errors, durations
    Note over Prom,API: About Keep itself, every 5 seconds in the example setup
    Prom->>API: GET /metrics/processing, with an API key
    API->>Mem: add up the counters of all processes
    API-->>Prom: figures for all tenants together
    Graf->>Prom: read figures for the example dashboard

    Note over Prom,API: About one tenant, if a user sets it up
    Prom->>API: GET /metrics, with an API key
    API->>DB: up to 1,000 incidents and their last alerts
    API->>DB: get_workflow_executions_count
    API-->>Prom: alerts for each incident, number of incidents and workflow runs
```

The example setup with Prometheus and Grafana is started with `--profile grafana`. It reads only `/metrics/processing`.

## Walkthrough

### Dashboards

| Widget | Shows | Request |
|---|---|---|
| Metric | One of: alerts, incidents, workflow runs, time to resolve | `/dashboard/metric-widgets` |
| Saved view | The number of alerts in a saved view, or a table of them | The [saved views](monitor-alerts.md) |
| Alert quality | For each tool: number of alerts, how many are in incidents, and which details are filled in | `/alerts/quality/metrics` |

- **Without a chosen period, the widgets on one page cover different times:**

| Widget | Without a period | Updated |
|---|---|---|
| Metric | The last 24 hours | When the page is opened, or the user returns to the browser tab |
| Saved view | All alerts that [can be found](monitor-alerts.md#finding-alerts) | Every 10 seconds |
| Alert quality | All alerts | When the page is opened or the period changes |

- The hours in the charts are UTC, without saying so. See the [low-level design](../lld/dashboard.md#periods-and-time-zones).
- Saving a dashboard also saves the figures shown at that moment. See open question 11.
- The layout is stored as one block (`dashboard_config`), which the API doesn't check.
- The web app finds a dashboard by its **name**, which is part of the page address.
- `KEEP_DASHBOARDS` creates dashboards at startup. An incomplete entry [stops Keep from starting](../class/dashboard.md#open-questions). An existing name isn't changed, so later changes to the setting have no effect.
- All dashboards are visible to everyone in the tenant. The table has `is_private`, but nothing sets it.

### The same measure, calculated differently

| | Dashboard | Incident report |
|---|---|---|
| Time to resolve | One average for each hour, in hours | One average, in seconds |
| Sorted by | The hour in which the incident was **created** | Doesn't apply |
| No start time | Left out | Uses the creation time |
| No end time (resolved by itself) | Left out | Left out |
| Nothing to show | **0**, which looks like "resolved at once" | 0, and the web app shows `0` |
| Deleted incidents | **Counted** in "Incidents", not in the time to resolve | Left out |
| Suggested and hidden incidents | **Counted** | Left out |

- The names "Alerts/Day", "Incidents/Day" and "Workflows/Day" are misleading. The values are for each **hour**.
- "Alerts" counts stored events. An alert that is sent ten times with changes counts ten times.
- Because the time to resolve belongs to the hour of creation, an old hour changes when an incident from that time is resolved later.

### What the incident report calculates

| Figure | How |
|---|---|
| Mean time to detect | From the first alert (`start_time`) to the creation of the incident |
| Mean time to resolve | From `start_time` to `end_time`, for resolved incidents that have an end time |
| Shortest and longest | The same times |
| Severities, services | Number of incidents for each |
| Recurring | Follows the links to past incidents (`same_incident_in_the_past_id`) |
| Most frequent causes | From the AI, for the newest 40 of the 100 incidents |

"Time to detect" doesn't measure when the problem began, only how long Keep took to raise an incident. If the first alert is newer than the incident, for example when a user creates the incident first, the value is negative, and the web app then shows no value at all.

### Figures for Prometheus

| | `/metrics/processing` | `/metrics` |
|---|---|---|
| About | Keep's own work: events, errors, durations, queue | Incidents and workflow runs of one tenant |
| Source | Counters in memory, reset when Keep restarts | The database |
| Tenants | All, some with the tenant's ID as a label | Only the tenant of the API key |
| Permission | `read:metrics`, or none with `KEEP_NO_AUTH_METRICS=true` | `read:metrics` |

`open_incidents_total` counts all incidents, not only the open ones. In the test, one open, one resolved and one deleted incident gave 3.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `OPENAI_API_KEY` | Not set | Adds the most frequent causes to the report |
| `KEEP_DASHBOARDS` | Not set | Dashboards created at startup |
| `KEEP_NO_AUTH_METRICS` | `false` | Opens `/metrics/processing` without an API key |
| `KEEP_METRICS` | `true` | Counts web requests as well |
| `PROMETHEUS_MULTIPROC_DIR` | Not set | Where the processes share their counters. [Without it](../lld/dashboard.md#configuration), `/metrics/processing` fails |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [dashboard](../class/dashboard.md), [incident](../class/incident.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [`Dashboard`](../04-object-model.md#diagram-7-access-and-saved-views) | [Dashboards](#diagram-1-building-and-viewing-a-dashboard) | [`dashboard`](../class/dashboard.md) |
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | [Incident states](../04-object-model.md#incident) | [Incident report](#diagram-2-the-incident-report) | [`IncidentReportsBl`](../class/incident.md#diagram-4-the-incident-report) |
| [UC-15](../00-business-use-cases.md#uc-15-report-on-operational-performance) | No concept in the object model. Nearest: [`metrics.py`](../02-high-level-design.md#reporting) in the high-level design | [Prometheus](#diagram-3-figures-for-prometheus) | [`dashboard`](../class/dashboard.md) |

`/metrics/processing` watches Keep itself, not the user's operations. It is marked as supporting.

## Sources

| Element | Source |
|---|---|
| Dashboard requests | `keep/api/routes/dashboard.py:88`, `:98`, `:115`, `:148` |
| Last 24 hours | `keep/api/routes/dashboard.py:161` |
| Dashboards from the setting | `keep/api/routes/dashboard.py:47`, `keep/api/config.py:44` |
| Counting by hour | `keep/api/core/db.py:3087`, `:3222`, `:3300` |
| Time to resolve by hour | `keep/api/core/db.py:3376` |
| Saving dashboards | `keep/api/core/db.py:3550`, `:3567` |
| Report request | `keep/api/routes/incidents.py:315` |
| Report | `keep/api/bl/incident_reports.py:96`, `:123`, `:213`, `:231`, `:278`, `:322` |
| Order of incidents | `keep/api/bl/incidents_bl.py:404`, `keep/api/core/incidents.py:412` |
| Alert quality | `keep/api/routes/alerts.py:1393`, `keep/api/core/db.py:5575` |
| Metrics | `keep/api/routes/metrics.py:27`, `:55`, `:103`, `:132`, `keep/api/core/metrics.py:11` |
| Counting web requests | `keep/api/api.py:361` |
| Example setup | `docker-compose.yml:32`, `prometheus/prometheus.yml` |
| Dashboard page | `keep-ui/app/(keep)/dashboard/[id]/dashboard.tsx`, `keep-ui/utils/hooks/useDashboardMetricWidgets.ts` |
| Report in the web app | `keep-ui/features/incidents/incident-list/ui/incidents-report/use-report-data.ts:12`, `keep-ui/features/incidents/incident-list/ui/incident-list.tsx:241` |
| Filter for the report | `keep-ui/features/incidents/incident-list/ui/useIncidentsTableData.tsx:131` |
| Existing tests | `tests/test_metrics.py`, `tests/test_provisioning.py` for `KEEP_DASHBOARDS`. None found for the report or the dashboard figures |

## Inferred

- **What the web app shows** comes from reading its code, except questions 8 and 9 and the display of a negative time, which were tested in a simulated browser. The web app as a whole wasn't run.
- **"A user sets it up"** for `/metrics`: the example setup doesn't use this address.
- **MySQL and PostgreSQL** weren't run. The alert quality widget uses `json_extract` when details are chosen, which PostgreSQL doesn't have, so it should fail there.

## Open questions

Questions 1 to 7 and 10 were tested with Keep's own routes and classes on a temporary SQLite database. Questions 8 and 9 were tested by running the web app's own code in a simulated browser, with a stand-in for the API. The rest come from reading the code. More questions about the report are in [Classes: incident](../class/incident.md#open-questions).

1. **Should the report cover the newest incidents?** (UC-15) It takes the first 100 in order of creation, starting with the oldest (`keep/api/bl/incidents_bl.py:404`). In the test with 120 incidents, the newest 20 were missing. A tenant with more than 100 incidents always gets the same old ones.
2. **Should the report use the user's filters?** (UC-15) Two faults add up:
   - The web app passes on only the period, not the chosen filters such as status or severity (`keep-ui/features/incidents/incident-list/ui/incident-list.tsx:241`).
   - The period is lost too, because the address isn't encoded and is cut off at the first `&`. In the test, a report for the last day also contained an incident from 30 days ago. With a correct address it didn't.
3. **What if links to past incidents form a circle?** (UC-15) The calculation then never ends, and uses more and more memory (`keep/api/bl/incident_reports.py:285`). In the test, I stopped it after 2,000 steps. The API accepts such links, even from an incident to itself. The user needs `write:incident`, and the web app has no field for it. **After that, every report that contains the incident hangs.**
4. **Should a chart show 0 when nothing was resolved?** (UC-15) An hour without resolved incidents looks better than any other.
5. **Should "Incidents" count deleted, suggested and hidden ones?** (UC-15) The dashboard counts all of them, and the report none.
6. **Should Prometheus get the newest incidents?** (UC-15) `/metrics` sends the oldest 1,000. In the test with 1,003 incidents, the newest was missing. An incident name with a line break also made the whole answer unreadable for a Prometheus reader.
7. **Which errors should users see?** (UC-15)
   - A dashboard name that is already used, an unknown dashboard ID and a period that doesn't contain dates cause server errors. A period that isn't JSON gives a 400.
   - The period has no limit. A request for the hours since 1990 took 48 seconds.
   - The text in `metrics.py` says to send the API key as `Bearer`. With `AUTH_TYPE=DB`, this was refused with 401. `X-API-KEY` works.
8. **Should a renamed dashboard be saved correctly the second time?** (UC-15) The page keeps the old name in its address. In the test, renaming and saving worked, but saving again tried to create a new dashboard with the same name, and the user saw "Failed to save dashboard". Opening the dashboard again from the menu solves this.
9. **Should a failed report give a message?** (UC-15) The web app doesn't handle the error (`keep-ui/features/incidents/incident-list/ui/incidents-report/use-report-data.ts:18`). In the test, it kept showing the loading sign.
10. **Should the report work without a filter?** (UC-15) `cel` is optional in the API, but without it the word `None` becomes part of the filter (`keep/api/bl/incident_reports.py:327`). In the test, the report was then empty, without an error. The web app always sends a filter.
11. **Should charts show old figures when loading fails?** (UC-15) A metric widget is saved together with its figures (`keep-ui/app/(keep)/dashboard/widget-types/metric/metric-widget-form.tsx:33`), and they are replaced only when new ones arrive (`keep-ui/app/(keep)/dashboard/GridLayout.tsx:69`). If the request fails, the chart therefore shows the figures from the last save, without a message. This comes from reading the code.
