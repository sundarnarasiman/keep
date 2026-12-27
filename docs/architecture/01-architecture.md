# Keep system architecture

> Reverse engineered from commit `0f521f61` on 2026-12-26. Checked again against commit `2a8ba508` on 2026-12-27.

## Summary

Keep collects alerts from monitoring tools, deduplicates and correlates them into incidents, and runs workflows in response. By default it runs as three containers: a Next.js frontend, a Python (FastAPI) backend and a soketi websocket server. The backend stores its data in a SQLite file and its secrets in plain files on the same volume. It also does all background work itself, using threads inside the API processes. Setting `REDIS=true` moves the processing of alerts and incidents sent to Keep to separate worker processes, but they still run in the same backend container. Everything else, such as another database, Elasticsearch, external login or monitoring, is optional and switched on through environment variables.

The [business use cases](00-business-use-cases.md) explain why each part exists. The [Traceability](#traceability) section links the two.

## Diagram 1: System context

```mermaid
flowchart LR
    user["User (browser)"]
    cli["keep CLI"]
    mon["Monitoring tools<br/>e.g. Datadog, Grafana"]
    broker["Message brokers<br/>Kafka, Amazon SQS"]
    keep["Keep"]
    action["Notification and ticketing tools<br/>e.g. Slack, Jira"]
    idp["Identity provider<br/>(optional)"]
    llm["OpenAI<br/>(optional)"]
    mail["SendGrid email<br/>(optional)"]
    telemetry["PostHog and Sentry<br/>(on by default)"]

    user -->|"HTTP and websocket"| keep
    cli -->|"HTTP, API key"| keep
    mon -->|"Webhooks"| keep
    keep -->|"Pull alerts, run queries"| mon
    keep -->|"Consume messages"| broker
    keep -->|"Workflow actions"| action
    keep -->|"Verify logins"| idp
    keep -->|"AI suggestions and reports"| llm
    keep -->|"Assignment and failure emails"| mail
    keep -->|"Usage and error telemetry"| telemetry
```

Monitoring, messaging and notification tools are all "providers": there are 126 provider directories in `keep/providers/`. One provider can both send alerts and receive actions.

## Diagram 2: Default deployment

This is what `docker compose up` starts from `docker-compose.yml`.

```mermaid
flowchart TB
    browser["Browser"]
    ext["Monitoring tools"]
    out["Provider APIs"]

    subgraph fe["keep-frontend container, port 3000"]
        next["Next.js server"]
    end

    subgraph be["keep-backend container, port 8080"]
        api["Gunicorn: 4 API processes<br/>FastAPI"]
        threads["Threads in each API process<br/>alert processing, workflow scheduler, consumers"]
        bg["server_jobs_bg.py<br/>uptime reporting, demo mode"]
    end

    subgraph ws["keep-websocket-server container, port 6001"]
        soketi["soketi"]
    end

    subgraph vol["./state volume"]
        db[("SQLite<br/>db.sqlite3")]
        secrets[("Secret files")]
    end

    posthog["PostHog"]

    browser -->|"HTTP: pages and /backend/*"| next
    next -->|"HTTP: rewrites /backend/* to API_URL"| api
    browser -->|"Websocket"| soketi
    ext -->|"HTTP POST /alerts/event/TYPE"| api
    api -->|"submits work"| threads
    threads -->|"HTTP: publish 'refresh' events"| soketi
    api -->|"HTTP: publish after a user's change"| soketi
    threads -->|"HTTP: query and notify"| out
    api -->|"HTTP: test credentials, import service map"| out
    api -->|"SQL"| db
    threads -->|"SQL"| db
    api -->|"store provider credentials"| secrets
    threads -->|"read provider credentials"| secrets
    bg -->|"HTTP: wait until API is up"| api
    bg -->|"activity counts, SQL"| db
    bg -->|"HTTPS, hourly"| posthog
```

## Diagram 3: Optional components

Dashed boxes are off by default. The table below lists the setting for each.

```mermaid
flowchart LR
    next["Next.js server"]

    subgraph be["keep-backend container"]
        api["API processes"]
        arq["ARQ worker processes<br/>(default 2)"]
    end

    redis[("Redis")]
    arqdash["ARQ dashboard"]
    sql[("MySQL or PostgreSQL")]
    es[("Elasticsearch")]
    sm["External secret store"]
    idp["Identity provider"]
    ai["OpenAI"]
    prom["Prometheus"]
    graf["Grafana"]
    otel["OTLP collector"]
    extai["External correlation AI"]

    api -->|"enqueue jobs"| redis
    arq -->|"take jobs"| redis
    arqdash -->|"read queue"| redis
    api -->|"SQL"| sql
    arq -->|"SQL"| sql
    api -->|"search and index alerts"| es
    arq -->|"index alerts"| es
    api -->|"read and write secrets"| sm
    arq -->|"read secrets"| sm
    next -->|"login"| idp
    api -->|"verify tokens"| idp
    next -->|"incident assistant"| ai
    api -->|"suggestions, reports"| ai
    prom -->|"GET /metrics/processing"| api
    graf -->|"query"| prom
    api -->|"traces, metrics"| otel
    arq -->|"traces, metrics"| otel
    api -->|"API key and address to call back"| extai

    classDef optional stroke-dasharray: 5 5
    class arq,redis,arqdash,sql,es,sm,idp,ai,prom,graf,otel,extai optional
```

| Component | Turned on by | What changes |
|---|---|---|
| Redis and ARQ workers | `REDIS=true`, `REDIS_HOST` | Alerts and incidents sent to Keep are queued and processed by worker processes. Redis Sentinel is supported. |
| MySQL or PostgreSQL | `DATABASE_CONNECTION_STRING` | Replaces SQLite. On Google Cloud Run, Cloud SQL (MySQL) is used unless `KEEP_FORCE_CONNECTION_STRING` is set. |
| Elasticsearch | `ELASTIC_ENABLED=true`, `ELASTIC_HOSTS` | Alerts are also indexed there and can be searched from it. The database remains in use. |
| External secret store | `SECRET_MANAGER_TYPE` = `gcp`, `aws`, `k8s`, `vault` or `db` | Replaces the secret files. `db` keeps secrets in Keep's own database. |
| Login | `AUTH_TYPE` | `DB` uses Keep's own users. `KEYCLOAK`, `AUTH0`, `AZUREAD`, `OKTA`, `ONELOGIN` and `OIDC` use an external identity provider. `OAUTH2PROXY` trusts headers from a proxy in front of Keep. |
| OpenAI | `OPENAI_API_KEY` (backend), `OPEN_AI_API_KEY` or `OPENAI_API_KEY` (frontend) | Enables AI features. Each container needs its own key; the default compose file passes one only to the backend. |
| Prometheus and Grafana | `--profile grafana` | Prometheus collects backend metrics every 5 seconds. The backend needs `PROMETHEUS_MULTIPROC_DIR`, which only `docker-compose.yml` sets. |
| OTLP collector | `OTEL_EXPORTER_OTLP_ENDPOINT` (or `OTLP_ENDPOINT`), plus `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` for traces, or `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` and `METRIC_OTEL_ENABLED=true` for metrics | Exports traces and metrics. Google Cloud Trace is available through `CLOUD_TRACE_ENABLED`. |
| SendGrid email (shown in diagram 1) | `KEEP_EMAILS_ENABLED=true`, `SENDGRID_API_KEY` | Emails users when they assign an alert to themselves, and a workflow's author when it starts failing. |
| Topology processor | `KEEP_TOPOLOGY_PROCESSOR=true` | Adds a thread that groups alerts using the service topology. |
| Watcher | `WATCHER=true`, or maintenance windows with `recover_previous_status` | Adds a periodic job for expired maintenance windows and dismissals. ARQ workers run it on a schedule regardless. |
| External correlation AI | `KEEP_EXTERNAL_AI_TRANSFORMERS_URL` | Each time Keep's AI page loads its figures, Keep contacts the service, passing it an API key and URL to call back. This also needs `KEEP_EXTERNAL_AI_TRANSFORMERS_API_KEY`. |

## Walkthrough

### How the browser reaches the backend

By default the browser doesn't call the API directly. It calls `/backend/*` on the frontend, and Next.js middleware forwards the request to `API_URL`. Setting `API_URL_CLIENT` makes the browser use that address instead. Next.js also calls the API itself when rendering pages on the server.

The default compose file also gives the frontend container the `./state` volume, which holds the database and the secrets. No use of it was found in the frontend's code.

### Live updates

The browser opens a websocket straight to soketi and joins the channel `private-TENANT_ID`. The API authorizes this through `/pusher/auth`. The backend mostly sends small "something changed" messages such as `poll-alerts`, and the browser then fetches the data over HTTP.

### How alerts arrive

1. **Webhooks** are the main route: `POST /alerts/event/TYPE`. The API replies immediately and processes the alert in the background.
2. **Pulling** isn't on a timer. It runs as a background task when someone loads alerts, and at most once per `KEEP_PULL_INTERVAL` for each provider (10,080 minutes, or 7 days, by default). The same task also fetches incidents and service maps from providers that have them. It always runs in the API process, even with `REDIS=true`. `KEEP_PULL_DATA_ENABLED=false` turns it off.
3. **Message consumers** (Kafka and Amazon SQS) run as threads, and every API process starts its own. They post each message back to Keep's own `/alerts/event` endpoint over HTTP, so `KEEP_API_URL` must be reachable from inside the backend.

### Where background work runs

| Work | Default | With `REDIS=true` |
|---|---|---|
| Webhook alert processing: maintenance windows, deduplication, enrichment, correlation | Thread pool in the API process | ARQ worker |
| Import of incidents sent by a tool | Background task in the API process | ARQ worker |
| Pulled alerts, incidents and service maps | Background task in the API process | Background task in the API process |
| Workflows triggered by incoming alerts, and by incidents those alerts create | Same process that handled the alert | Same process that handled the alert |
| Workflows triggered by the topology processor or the watcher | Same process that did the work | Same process that did the work |
| Workflows triggered by a user changing an alert or incident | API process that handled the request | API process that handled the request |
| On-demand workflows | API process that received the request | API process that received the request |
| Interval workflows | Any API process | Any API process or ARQ worker |
| Message consumers | API processes | API processes |
| Topology processor, if enabled | Every API process | Every API process |
| Watcher, for expired maintenance and dismissals | One API process at a time, if enabled | One ARQ worker at a time, on a schedule |
| Database migrations | API startup | ARQ worker startup |
| Loading of providers, workflows, dashboards and rules from configuration | API startup | ARQ worker startup, and again at API startup |

- **Workflows don't go through Redis.** Each process keeps its pending event workflows in memory, so they are lost if that process stops. The Redis version exists only as commented-out code.
- **Interval workflows are protected from running twice, but only for a while.** Every process runs a scheduler, and a unique constraint on workflow executions lets only one claim each run. The claim covers a period of 2 minutes, so a longer run could be [started again](sequence/run-workflows.md#preventing-double-runs).
- **The API and ARQ workers share a container.** `entrypoint.sh` starts both, and if either exits the container stops.

### What runs while the user waits

Some work happens inside the request. Where it calls an external service, a slow response delays the user:

- Actions on alerts and incidents, such as assigning, resolving or merging, update the database directly.
- AI incident suggestions and the incident report call OpenAI.
- Importing the service map calls each connected topology provider in turn.
- Connecting a provider tests its credentials.
- An action in the source tool, such as acknowledging there, calls that tool.

### Startup

`entrypoint.sh` starts the background jobs script, builds the provider cache, then starts Gunicorn. Before serving requests, Gunicorn's `on_starting` hook applies migrations, creates the default tenant and loads any providers, workflows, dashboards and rules defined in configuration. With `REDIS=true`, the hook runs twice: first for the ARQ workers and then for the API, where only the migrations are skipped.

### Data leaving the system

Unless disabled, the backend reports usage counts to PostHog every hour (`POSTHOG_DISABLED=true` turns this off). The frontend has its own reporting: the browser sends usage to the address in `POSTHOG_HOST` (`https://ingest.keephq.dev` by default), and the Next.js server sends errors to Sentry. Turn these off on the frontend with `POSTHOG_DISABLED=true` and `SENTRY_DISABLED=true`. This matters for private or air-gapped installations.

When AI features are configured, alert and incident details are sent to OpenAI. When email is turned on, messages go through SendGrid.

## Traceability

**Previous:** [Business use cases](00-business-use-cases.md) · **Next:** [High-level design](02-high-level-design.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-01](00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools) | Connect monitoring and response tools | [API processes and secret files](#diagram-2-default-deployment), [External secret store](#diagram-3-optional-components) | [`ProvidersService`](02-high-level-design.md#provider-integrations), [`secretmanager`](02-high-level-design.md#provider-integrations) |
| [UC-02](00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | Receive alerts from monitoring tools | [Webhooks, pulling and consumers](#how-alerts-arrive), [Alert processing](#where-background-work-runs), [Redis and ARQ workers](#diagram-3-optional-components) | [`api/routes`](02-high-level-design.md#alert-processing), [`event_subscriber`](02-high-level-design.md#alert-processing), [`api/tasks`](02-high-level-design.md#alert-processing), [`providers`](02-high-level-design.md#provider-integrations) |
| [UC-03](00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | Import incidents from other tools | [Incident import](#where-background-work-runs), [Pulling](#how-alerts-arrive) | [`api/tasks`](02-high-level-design.md#alert-processing), [`IncidentBl`](02-high-level-design.md#incidents-and-correlation) |
| [UC-04](00-business-use-cases.md#uc-04-remove-duplicate-alerts) | Remove duplicate alerts | [Alert processing](#where-background-work-runs) | [`api/alert_deduplicator`](02-high-level-design.md#alert-processing) |
| [UC-05](00-business-use-cases.md#uc-05-add-business-context-to-alerts) | Add business context to alerts | [Alert processing](#where-background-work-runs) | [`EnrichmentsBl`](02-high-level-design.md#alert-processing) |
| [UC-06](00-business-use-cases.md#uc-06-silence-alerts-during-planned-maintenance) | Silence alerts during planned maintenance | [Alert processing and watcher](#where-background-work-runs) | [`MaintenanceWindowsBl`](02-high-level-design.md#alert-processing) |
| [UC-07](00-business-use-cases.md#uc-07-monitor-and-find-alerts) | Monitor and find alerts | [Browser to backend](#how-the-browser-reaches-the-backend), [soketi](#live-updates), [Elasticsearch](#diagram-3-optional-components) | [api/core lists and cel_to_sql](02-high-level-design.md#search-and-queries), [`searchengine`](02-high-level-design.md#search-and-queries), [`widgets`](02-high-level-design.md#frontend) |
| [UC-08](00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | Take ownership of and act on alerts | [API processes](#what-runs-while-the-user-waits), [Watcher](#where-background-work-runs), [SendGrid](#data-leaving-the-system) | [`EnrichmentsBl`](02-high-level-design.md#alert-processing), [`DismissalExpiryBl`](02-high-level-design.md#alert-processing), [`providers`](02-high-level-design.md#provider-integrations), [`features`](02-high-level-design.md#frontend) |
| [UC-09](00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | Correlate alerts into incidents | [Alert processing and topology processor](#where-background-work-runs) | [`rulesengine`](02-high-level-design.md#incidents-and-correlation), [`TopologyProcessor`](02-high-level-design.md#service-topology) |
| [UC-10](00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | Group alerts into incidents with AI | [OpenAI, called by the API](#what-runs-while-the-user-waits) | [`AISuggestionBl`](02-high-level-design.md#incidents-and-correlation) |
| [UC-11](00-business-use-cases.md#uc-11-manage-an-incident-to-resolution) | Manage an incident to resolution | [API processes](#what-runs-while-the-user-waits), [OpenAI, called by Next.js](#diagram-3-optional-components) | [`IncidentBl`](02-high-level-design.md#incidents-and-correlation), [`features`](02-high-level-design.md#frontend) |
| [UC-12](00-business-use-cases.md#uc-12-map-services-and-applications) | Map services and applications | [Topology import](#what-runs-while-the-user-waits), [Pulling](#how-alerts-arrive), [Topology processor](#where-background-work-runs) | [`TopologiesService`](02-high-level-design.md#service-topology) |
| [UC-13](00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | Automate the response to alerts and incidents | [Workflow scheduler](#where-background-work-runs), [Provider APIs](#diagram-2-default-deployment), [SendGrid](#data-leaving-the-system) | [`workflowmanager`](02-high-level-design.md#workflow-automation), [`parser`](02-high-level-design.md#workflow-automation), [`step`](02-high-level-design.md#workflow-automation), [`providers`](02-high-level-design.md#provider-integrations) |
| [UC-14](00-business-use-cases.md#uc-14-run-a-workflow-on-demand) | Run a workflow on demand | [On-demand workflows](#where-background-work-runs) | [`workflowmanager`](02-high-level-design.md#workflow-automation) |
| [UC-15](00-business-use-cases.md#uc-15-report-on-operational-performance) | Report on operational performance | [OpenAI, called by the API](#what-runs-while-the-user-waits), [Prometheus and Grafana](#diagram-3-optional-components) | [`IncidentReportsBl`](02-high-level-design.md#reporting), [`dashboard.py`](02-high-level-design.md#reporting), [`metrics.py`](02-high-level-design.md#reporting) |
| [UC-16](00-business-use-cases.md#uc-16-control-who-can-access-keep) | Control who can access Keep | [Identity provider](#diagram-3-optional-components) | [`identitymanager`](02-high-level-design.md#identity-and-access) |

These parts serve no single use case. They are **supporting** parts: the main database (used by all), `server_jobs_bg.py`, PostHog, Sentry, the ARQ dashboard and the OTLP collector. The external correlation AI also serves none, because it was left out of the use cases.

## Sources

| Element | Source |
|---|---|
| Default containers, ports, volume | `docker-compose.yml:1`, `docker-compose.common.yml:1` |
| SQLite and file secrets by default | `docker-compose.common.yml:21` |
| Backend image and Gunicorn command | `docker/Dockerfile.api:70` |
| 4 API processes | `keep/api/config.py:26` |
| Backend process layout, with and without Redis | `keep/entrypoint.sh:12`, `keep/entrypoint.sh:22`, `keep/entrypoint.sh:43` |
| Startup hook | `keep/api/config.py` (`on_starting`) |
| Per-process services | `keep/api/api.py:133` (scheduler), `:143` (consumers), `:155` (topology), `:164` (watcher) |
| `/backend/*` forwarding | `keep-ui/middleware.ts:35`, `keep-ui/shared/lib/getApiUrlFromConfig.ts:14` |
| Server-side API calls | `keep-ui/shared/api/ApiClient.ts:61` |
| Browser websocket and authorization | `keep-ui/utils/hooks/usePusher.ts:43`, `keep/api/routes/pusher.py:11` |
| Backend to soketi | `keep/api/core/dependencies.py:52`, `keep/api/tasks/process_event_task.py:583` |
| Webhook endpoints | `keep/api/routes/alerts.py:599`, `:686` |
| In-process alert processing | `keep/api/routes/alerts.py:562` |
| Queueing to Redis | `keep/api/routes/alerts.py:624`, `:750`, `keep/api/routes/incidents.py:779` |
| Redis settings and Sentinel | `keep/api/redis_settings.py:13` |
| ARQ workers | `keep/api/arq_worker.py`, `keep/api/arq_worker_gunicorn.py:49` |
| Redis and ARQ dashboard containers | `docker-compose-with-arq.yml:36` |
| Pulling, always in the API process | `keep/api/routes/preset.py:50`, `:175` (alerts), `:126` (incidents), `:154` (service maps), `keep/api/routes/alerts.py:210`, `keep/api/consts.py:9` |
| Consumers posting back to the API | `keep/providers/base/base_provider.py:863`, `keep/event_subscriber/event_subscriber.py` |
| In-memory workflow queue | `keep/workflowmanager/workflowmanager.py` (`insert_events`), `keep/workflowmanager/workflowscheduler.py:75` |
| Interval workflow claim | `keep/api/core/db.py:322`, `keep/api/models/db/workflow.py:79` |
| Database selection | `keep/api/core/db_utils.py:139` |
| Secret stores | `keep/secretmanager/secretmanagerfactory.py:8` |
| Elasticsearch | `keep/api/core/elastic.py:29`, `keep/searchengine/searchengine.py:31`, `keep/api/tasks/process_event_task.py:498` |
| Login types | `keep/identitymanager/identitymanagerfactory.py:16`, `keep-ui/auth.config.ts:179` |
| OpenAI | `keep/api/bl/ai_suggestion_bl.py:40`, `keep/api/bl/incident_reports.py:86`, `keep-ui/app/api/copilotkit/route.ts:12`, `keep-ui/shared/lib/server/getConfig.ts:77` |
| External correlation AI | `keep/api/models/ai_external.py:66`, `keep/api/models/db/ai_external.py:29`, `keep/api/routes/ai.py:34` |
| Metrics | `prometheus/prometheus.yml:5`, `keep/api/routes/metrics.py:42` |
| Traces and metrics export | `keep/api/observability.py:40`, `:75` (metrics), `keep/api/arq_worker_gunicorn.py:359` |
| Background jobs script and PostHog | `keep/server_jobs_bg.py:12`, `keep/api/core/report_uptime.py:21` |
| Incident import | `keep/api/routes/incidents.py:777` |
| Workflows triggered by user changes | `keep/api/bl/incidents_bl.py:214`, `keep/api/routes/alerts.py:491` |
| On-demand workflows | `keep/api/routes/workflows.py:417` |
| Topology processor in every API process | `keep/api/api.py:155`, `keep/topologies/topology_processor.py:65` |
| Watcher and its lock | `keep/api/tasks/process_watcher_task.py:13`, `:18`, `:47`, `keep/api/arq_worker.py` (`cron_jobs`) |
| Service map import | `keep/api/routes/topology.py:157` |
| Loading from configuration, and what is skipped | `keep/api/config.py:35`, `keep/api/core/db_on_start.py:175`, `keep/entrypoint.sh:64` |
| Messages to browsers after a user's change | `keep/api/routes/alerts.py:993`, `keep/api/bl/incidents_bl.py:199` |
| Actions in the source tool | `keep/api/routes/providers.py:677` |
| Email | `keep/api/utils/email_utils.py:39`, `keep/api/routes/alerts.py:467`, `keep/workflowmanager/workflowscheduler.py:747` |
| Workflows reading credentials | `keep/parser/parser.py:246` |
| Frontend telemetry | `keep-ui/app/posthog-provider.tsx:15`, `keep-ui/instrumentation.ts:6`, `keep-ui/sentry.server.config.ts:8`, `docker/Dockerfile.ui:76`, `docker/Dockerfile.ui:80` |

## Inferred

- **One replica is assumed by default.** SQLite and secret files live on a local volume, so running several backend replicas would need an external database and secret store. The code doesn't state this.
- **Sentry reports errors from the Next.js server, but probably not from the browser.** Neither the default compose file nor the image build sets `SENTRY_DISABLED`. The Sentry address (`NEXT_PUBLIC_SENTRY_DSN`) is set only when the container runs. Next.js puts such values into browser code when the image is built, so the browser part has no address. This wasn't confirmed by running it.
- **Example tools in diagram 1** (Datadog, Grafana, Slack, Jira) are illustrative choices from the provider directories.

## Open questions

These came from reading the code. Unless an item says otherwise, they haven't been tested. Answered questions keep their number, because other documents refer to it.

1. **Does the bundled OpenTelemetry setup export anything?** `docker-compose-with-otel.yaml:109` sets only `OTLP_ENDPOINT`, but `keep/api/observability.py:69` exports traces only when `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` is also set, and metrics export likewise needs `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`. As written, neither appears to be sent.
2. **Answered: does the frontend need `OPEN_AI_API_KEY`?** No, `OPENAI_API_KEY` works too. The assistant reads only `OPEN_AI_API_KEY`, but when that is missing, the OpenAI library (version 4.86.2) reads `OPENAI_API_KEY` itself. The default compose file passes neither to the frontend, so its AI features are off even when the backend has a key. Is that intended?
3. **Is incident summary generation still supported?** `keep/api/bl/incidents_bl.py:236` queues a job called `process_summary_generation`, but no function with that name exists in this repository. It is only queued when `EE_ENABLED=true` and Redis is on.
4. **Should workflows survive a restart?** Pending event workflows exist only in memory.
5. **Can the API start before migrations finish in Redis mode?** The entrypoint waits a fixed 5 seconds, then starts the API with migrations skipped (`keep/entrypoint.sh:59`).
6. **Answered: do metrics work in the Redis setup?** No. `docker-compose-with-arq.yml` doesn't set `PROMETHEUS_MULTIPROC_DIR`, and without it `/metrics/processing` answers with a server error. This was [tested](lld/dashboard.md#configuration).
7. **Is the OAuth2 Proxy example only for demos?** Don't use `oauth2proxy/nginx.conf` for a real installation without checking which roles it gives. This is a security topic, so the [security details](README.md#security-details) are kept out of this public document.
8. **Answered: can the topology processor create duplicate incidents?** Yes. It starts in every API process (4 by default) without a lock between them. In a [test](lld/topologies.md#concurrency-and-speed), two processes left two incidents for the same application (UC-09).
9. **Are the email (SMTP) settings used?** The Settings page can save and test them, but the only emails Keep itself sends go through SendGrid. No other use of the saved settings was found.
10. **Is the watcher job at API startup needed with Redis?** Each API process queues a watcher job on a queue named `maintenance` (`keep/api/api.py:169`), but the ARQ workers read only `basic_processing` (`keep/api/arq_worker_gunicorn.py:44`). So nothing takes these jobs. The watcher still runs, because the workers have their own schedule (`keep/api/arq_worker.py:160`).
