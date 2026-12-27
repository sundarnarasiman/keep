# Keep high-level design

> Reverse engineered from commit `dd7e2361` on 2026-12-26. Checked again against commit `2a99dee9` on 2026-12-27.

## Summary

The backend is one Python package, `keep`, split into modules but deployed as a whole. API routes accept requests, `keep/api/tasks` runs each alert through a fixed series of steps, and separate modules handle correlation, workflows, service maps and connections to outside tools. Nearly every module uses the same database layer in `keep/api/core`. The frontend, `keep-ui`, is a Next.js application organised by business concept. The design makes it easy to add integrations and login methods, but the core modules are closely tied together, so changes there need care.

## Diagram 1: Backend modules

Arrows mean "uses". They follow the imports in the code, showing the main ones only. A double arrow means that each uses the other.

```mermaid
flowchart TB
    subgraph entry["Entry points"]
        routes["api/routes"]
        worker["api/arq_worker.py"]
        sub["event_subscriber"]
    end

    subgraph logic["Business logic"]
        tasks["api/tasks"]
        dedup["api/alert_deduplicator"]
        bl["api/bl"]
        rules["rulesengine"]
        topo["topologies"]
        wf["workflowmanager"]
    end

    subgraph shared["Shared services"]
        idm["identitymanager"]
        prov["providers"]
        sec["secretmanager"]
        core["api/core"]
        models["api/models"]
    end

    routes --> idm
    routes --> tasks
    routes --> bl
    routes --> wf
    routes --> topo
    routes --> prov
    routes --> core
    worker --> tasks
    sub <--> prov
    tasks --> dedup
    dedup <--> prov
    tasks <--> prov
    tasks --> bl
    tasks --> rules
    tasks --> wf
    topo --> rules
    rules <--> bl
    bl --> wf
    wf <--> prov
    prov --> sec
    rules --> core
    core --> models
```

`keep/api/core` and `keep/api/models` are used by almost every module, so most arrows to them are left out.

## Diagram 2: Alert processing

The steps run in this order inside `process_event`, whichever way the alert arrived. An alert can leave early: a maintenance window may drop it, and an exact repeat is recorded but goes no further.

```mermaid
flowchart LR
    alert["Incoming alert"]
    ext1["EnrichmentsBl<br/>extraction, before formatting"]
    fmt["providers<br/>format_alert"]
    mw["MaintenanceWindowsBl"]
    dd["AlertDeduplicator"]
    save["Save and enrich<br/>EnrichmentsBl"]
    es["ElasticClient<br/>(optional)"]
    wfm["WorkflowManager"]
    re["RulesEngine"]
    push["Pusher<br/>notify browsers"]

    alert --> ext1 --> fmt --> mw --> dd --> save --> es --> wfm --> re --> push
```

## Diagram 3: Workflow engine

```mermaid
flowchart LR
    trigger["Alert or incident event"]
    manual["Manual run"]
    timer["Interval check"]
    mgr["WorkflowManager<br/>matches triggers"]
    sched["WorkflowScheduler<br/>queue and thread pool"]
    store["WorkflowStore"]
    parser["Parser<br/>YAML to Workflow"]
    workflow["Workflow"]
    step["Step<br/>conditions, throttling"]
    ctx["ContextManager<br/>data for this run"]
    io["IOHandler<br/>fills in templates"]
    prov["providers<br/>query or notify"]

    trigger --> mgr --> sched
    manual --> sched
    timer --> sched
    mgr --> store
    sched --> store
    store --> parser
    parser --> workflow
    sched -->|"runs, through WorkflowManager"| workflow
    workflow --> step
    step --> io
    io --> ctx
    step --> prov
```

## Diagram 4: Frontend layers

```mermaid
flowchart TB
    app["app<br/>pages and routes"]
    widgets["widgets<br/>large page sections"]
    features["features<br/>user actions"]
    entities["entities<br/>data and hooks per concept"]
    shared["shared<br/>API client, base UI"]
    legacy["components, utils<br/>outside the layers"]

    app --> widgets
    app --> features
    app --> entities
    app --> shared
    widgets --> features
    widgets --> entities
    widgets --> shared
    features --> entities
    features --> shared
    entities --> shared
    features --> legacy
    widgets --> legacy
    app --> legacy
    entities --> legacy
    legacy --> shared
```

## Modules

### Alert processing

| Module | Responsibility |
|---|---|
| `keep/api/routes` | HTTP endpoints. Checks permissions, then starts work or reads data |
| `keep/event_subscriber` | Runs providers that listen to message queues |
| `keep/api/tasks` | Runs the processing steps for alerts, incidents and service maps, plus the periodic watcher |
| `keep/api/alert_deduplicator` | Decides whether an alert is an exact repeat, an update or new |
| `keep/api/bl` | `EnrichmentsBl` adds details to alerts and records manual changes. `MaintenanceWindowsBl` drops or suppresses alerts. `DismissalExpiryBl` ends timed dismissals |

`process_event` is the single path for all new alerts: webhooks, pulled alerts, alerts attached to imported incidents and alerts created by a workflow through the `keep` provider.

Once an alert is saved, a later failure doesn't lose it, but not every failure is contained:

- **Contained:** sending an alert to Elasticsearch, triggering workflows, running correlation rules and telling browsers. The error is logged, and the next step runs.
- **Not contained:** saving the list of field names, and connecting to Elasticsearch with incomplete settings, such as a missing `ELASTIC_INDEX_SUFFIX`. The alert is saved, but no workflow or correlation rule runs for it. ARQ workers then try the whole alert again.

### Incidents and correlation

| Module | Responsibility |
|---|---|
| `keep/rulesengine` | Matches alerts to correlation rules, then creates or updates incidents. Also filters alerts for saved views |
| `keep/api/bl` | `IncidentBl` handles incident changes, live updates and workflow triggers. `AISuggestionBl` asks OpenAI for suggested incidents. `IncidentReportsBl` calculates the incident report |

`rulesengine` and `api/bl` depend on each other: the engine uses `IncidentBl` to resolve incidents and trigger workflows, and `MaintenanceWindowsBl` uses the engine to reprocess restored alerts.

### Workflow automation

| Module | Responsibility |
|---|---|
| `keep/workflowmanager` | Matches events to workflows, and queues, runs, stores and versions them |
| `keep/parser` | Turns workflow YAML into `Workflow` and `Step` objects |
| `keep/step` | Runs one step or action, including loops |
| `keep/conditions`, `keep/throttles` | Decide whether an action should run |
| `keep/iohandler`, `keep/functions` | Fill in templates and provide `keep.*` functions |
| `keep/contextmanager` | Holds the tenant, event, step results and secrets for one run |
| `keep/actions` | Reusable actions that workflows can refer to |

### Provider integrations

| Module | Responsibility |
|---|---|
| `keep/providers/base` | The contract every integration follows: query, notify, format alerts, set up webhooks |
| `keep/providers/*_provider` | One directory for each outside tool |
| `ProvidersFactory` | Finds and loads providers by naming convention, and caches their details |
| `ProvidersService` | Installs, updates, tests and removes a tenant's providers |
| `keep/secretmanager` | Stores credentials in files, a cloud secret store or the database |

`keep/providers` makes up roughly half of the backend code (about 48,000 lines).

### Service topology

| Module | Responsibility |
|---|---|
| `TopologiesService` | Manages services, dependencies and applications |
| `TopologyProcessor` | Optional background thread that creates incidents for applications |

### Search and queries

| Module | Responsibility |
|---|---|
| `keep/api/core/db.py` | Most database access: 193 functions in one file |
| `keep/api/core/alerts.py`, `incidents.py`, `workflows.py`, `facets.py` | Filterable lists and filter counts |
| `keep/api/core/cel_to_sql` | Translates CEL filters to SQL for SQLite, MySQL and PostgreSQL |
| `keep/searchengine` | Runs saved-view searches on the database or Elasticsearch |

### Reporting

| Module | Responsibility |
|---|---|
| `keep/api/routes/dashboard.py` | Stores dashboards and supplies their figures |
| `IncidentReportsBl` | Calculates the incident report |
| `keep/api/routes/metrics.py` | Exposes figures for Prometheus |

### Identity and access

| Module | Responsibility |
|---|---|
| `IdentityManagerFactory` | Loads the login method set by `AUTH_TYPE` |
| `keep/identitymanager/identity_managers` | Database, no login, OAuth2 Proxy, OIDC, Okta, OneLogin |
| `ee/identitymanager/identity_managers` | Auth0, Azure AD, Keycloak |
| `keep/identitymanager/rbac.py` | Built-in roles and what they allow |

### Frontend

| Layer | Responsibility |
|---|---|
| `keep-ui/app` | Pages, plus server endpoints for login, the AI assistant, AWS Marketplace sign-up and a health check |
| `keep-ui/widgets` | The alerts table and workflow builder |
| `keep-ui/features` | User actions, such as dismissing an alert or merging incidents |
| `keep-ui/entities` | Data types and data-loading hooks, by concept |
| `keep-ui/shared` | API client, base components and helpers |

The layers are a convention, and the code doesn't always follow it. For example, 11 `features` files import from `app`, 5 `shared` files import from `entities`, and `components` and `utils` are still widely used.

## Shared concerns

| Concern | How it works |
|---|---|
| **Login and permissions** | Almost every endpoint names the scopes it needs, and `AuthVerifierBase` checks them against the user's role before the endpoint runs. A few endpoints need no login, such as the health checks, `/cel/validate` and a provider's alert format (`/providers/TYPE/schema`). `KEEP_READ_ONLY` blocks every endpoint that needs more than reading. |
| **Tenant separation** | All tenants share the same tables. Each query must filter by `tenant_id` itself; nothing applies the filter automatically. Self-hosted installations use a single tenant called `keep`. |
| **Secrets** | Credentials are kept in the secret store, and the provider table holds only a reference to them. Workflow secrets are loaded only when a workflow runs. |
| **Configuration** | Environment variables, read directly in each module. The backend refers to over 350 different names, in two styles (`os.environ` and `config()`). A few settings are stored per tenant and reloaded every 5 minutes. |
| **Setup from files** | Providers, workflows, dashboards and rules can be loaded from environment variables or files at startup. `PROVISION_RESOURCES=false` turns this off. |
| **Background work** | A thread pool by default, or Redis and ARQ workers for alerts and incidents that tools send. What Keep fetches itself is always processed in the API. Workflows always use in-memory queues and threads. |
| **Filtering** | CEL is the common filter language. It is evaluated in memory for correlation rules, extraction rules, triggers and maintenance windows, and translated to SQL for lists. |
| **Live updates** | The backend tells browsers that something changed, and they reload the data. |
| **Audit trail** | Most changes to alerts and incidents are written to an activity log in the database. [Actions in the source tool aren't](sequence/act-on-alerts.md#diagram-4-acting-in-the-source-tool). |
| **Logging and tracing** | Structured logs carry the tenant, workflow and step. OpenTelemetry covers requests and processing steps. |

## Design decisions and trade-offs

The decisions are visible in the code. The reasons are inferred unless a source is given.

| Decision | Benefit | Cost |
|---|---|---|
| **One package, one deployment** | Simple to install and run | Parts can't be scaled separately, except alert processing through Redis |
| **Providers found by naming convention** | A new integration needs only a new directory | Mistakes in naming show up only when the provider is loaded |
| **One processing path for all alerts** | Consistent behaviour for every source | `process_event_task.py` depends on most of the business logic |
| **Redis is optional** | Easy to start with | Two ways of running to test and support |
| **Workflow queue kept in memory** | No extra infrastructure | Waiting workflows are lost on restart. A comment in the code says it should move to the database |
| **CEL evaluated in two ways** | Fast lists and flexible rules | The same filter can behave differently in the two places |
| **Three databases supported** | Fits existing company standards | Queries and migrations need care on each one |
| **Tenant filtering by hand** | Simple queries | One missed filter can expose another tenant's data |
| **Most database access in one file** | Easy to find | `db.py` is over 6,000 lines, and changes there can affect everything |
| **Routes often use the database directly** | Less code for simple operations | Rules are spread between routes and `api/bl`: of 28 route files, 4 use `api/bl`, while 17 import from `db.py` |

### Circular dependencies

These modules depend on each other, so they can't easily be changed, tested or separated on their own:

- `rulesengine` and `api/bl`
- `workflowmanager` and `parser`
- `workflowmanager` and `providers`, because the `keep` provider manages workflows through `WorkflowStore`
- `api/tasks` and `providers`, because the `keep` provider creates alerts through `process_event`
- `providers` and `event_subscriber`, `api/alert_deduplicator` or `parser`, because `ProvidersService` starts consumers, and loads deduplication rules and workflows from files
- `api/bl` and `api/tasks`, because `MaintenanceWindowsBl` uses the notification cache
- `step` and `iohandler`
- `api/core` and several modules above it: `identitymanager`, `secretmanager` and `contextmanager` when creating the default tenant, and `providers` and `api/tasks` for demo mode

Some imports are placed inside functions to work around this. `ContextManager` has a comment saying so.

## Traceability

**Previous:** [Architecture](01-architecture.md) · **Next:** [Database model](03-database-model.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-01](00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools) | [API processes and secret files](01-architecture.md#diagram-2-default-deployment), [External secret store](01-architecture.md#diagram-3-optional-components) | [`ProvidersService`](#provider-integrations), [`secretmanager`](#provider-integrations) | [`provider`, `providerexecutionlog`, `providerimage`, `secret`](03-database-model.md#diagram-7-providers-and-secrets) |
| [UC-02](00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [Webhooks, pulling and consumers](01-architecture.md#how-alerts-arrive), [Alert processing](01-architecture.md#where-background-work-runs), [Redis and ARQ workers](01-architecture.md#diagram-3-optional-components) | [`api/routes`](#alert-processing), [`event_subscriber`](#alert-processing), [`api/tasks`](#alert-processing), [`providers`](#provider-integrations) | [`alert`, `lastalert`, `alertraw`, `alertfield`](03-database-model.md#diagram-2-alerts) |
| [UC-03](00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [Incident import](01-architecture.md#where-background-work-runs), [Pulling](01-architecture.md#how-alerts-arrive) | [`api/tasks`](#alert-processing), [`IncidentBl`](#incidents-and-correlation) | [`incident`, `lastalerttoincident`](03-database-model.md#diagram-4-incidents) |
| [UC-04](00-business-use-cases.md#uc-04-remove-duplicate-alerts) | [Alert processing](01-architecture.md#where-background-work-runs) | [`api/alert_deduplicator`](#alert-processing) | [`alertdeduplicationrule`, `alertdeduplicationevent`](03-database-model.md#diagram-3-alert-processing-rules), [`lastalert`](03-database-model.md#diagram-2-alerts) |
| [UC-05](00-business-use-cases.md#uc-05-add-business-context-to-alerts) | [Alert processing](01-architecture.md#where-background-work-runs) | [`EnrichmentsBl`](#alert-processing) | [`mappingrule`, `extractionrule`, `enrichmentevent`, `enrichmentlog`](03-database-model.md#diagram-3-alert-processing-rules), [`alertenrichment`](03-database-model.md#diagram-2-alerts) |
| [UC-06](00-business-use-cases.md#uc-06-silence-alerts-during-planned-maintenance) | [Alert processing and watcher](01-architecture.md#where-background-work-runs) | [`MaintenanceWindowsBl`](#alert-processing) | [`maintenancewindowrule`](03-database-model.md#diagram-3-alert-processing-rules), [`alertaudit`](03-database-model.md#diagram-2-alerts) |
| [UC-07](00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [Browser to backend](01-architecture.md#how-the-browser-reaches-the-backend), [soketi](01-architecture.md#live-updates), [Elasticsearch](01-architecture.md#diagram-3-optional-components) | [api/core lists and cel_to_sql](#search-and-queries), [`searchengine`](#search-and-queries), [`widgets`](#frontend) | [`lastalert`, `alert`, `alertenrichment`, `alertfield`](03-database-model.md#diagram-2-alerts), [`preset`, `tag`, `presettaglink`, `facet`](03-database-model.md#diagram-8-tenants-access-and-saved-views) |
| [UC-08](00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [API processes](01-architecture.md#what-runs-while-the-user-waits), [Watcher](01-architecture.md#where-background-work-runs), [SendGrid](01-architecture.md#data-leaving-the-system) | [`EnrichmentsBl`](#alert-processing), [`DismissalExpiryBl`](#alert-processing), [`providers`](#provider-integrations), [`features`](#frontend) | [`alertenrichment`, `alertaudit`](03-database-model.md#diagram-2-alerts) |
| [UC-09](00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [Alert processing and topology processor](01-architecture.md#where-background-work-runs) | [`rulesengine`](#incidents-and-correlation), [`TopologyProcessor`](#service-topology) | [`rule`, `incident`, `lastalerttoincident`](03-database-model.md#diagram-4-incidents) |
| [UC-10](00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [OpenAI, called by the API](01-architecture.md#what-runs-while-the-user-waits) | [`AISuggestionBl`](#incidents-and-correlation) | [`aisuggestion`, `aifeedback`, `incident`](03-database-model.md#diagram-4-incidents) |
| [UC-11](00-business-use-cases.md#uc-11-manage-an-incident-to-resolution) | [API processes](01-architecture.md#what-runs-while-the-user-waits), [OpenAI, called by Next.js](01-architecture.md#diagram-3-optional-components) | [`IncidentBl`](#incidents-and-correlation), [`features`](#frontend) | [`incident`, `lastalerttoincident`, `commentmention`](03-database-model.md#diagram-4-incidents), [`alertaudit`, `alertenrichment`](03-database-model.md#diagram-2-alerts) |
| [UC-12](00-business-use-cases.md#uc-12-map-services-and-applications) | [Topology import](01-architecture.md#what-runs-while-the-user-waits), [Pulling](01-architecture.md#how-alerts-arrive), [Topology processor](01-architecture.md#where-background-work-runs) | [`TopologiesService`](#service-topology) | [`topologyservice`, `topologyservicedependency`, `topologyapplication`, `topologyserviceapplication`](03-database-model.md#diagram-6-service-topology) |
| [UC-13](00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [Workflow scheduler](01-architecture.md#where-background-work-runs), [Provider APIs](01-architecture.md#diagram-2-default-deployment), [SendGrid](01-architecture.md#data-leaving-the-system) | [`workflowmanager`](#workflow-automation), [`parser`](#workflow-automation), [`step`](#workflow-automation), [`providers`](#provider-integrations) | [`workflow`, `workflowversion`, `workflowexecution`, `workflowexecutionlog`, `workflowtoalertexecution`, `workflowtoincidentexecution`, `action`](03-database-model.md#diagram-5-workflows) |
| [UC-14](00-business-use-cases.md#uc-14-run-a-workflow-on-demand) | [On-demand workflows](01-architecture.md#where-background-work-runs) | [`workflowmanager`](#workflow-automation) | [`workflow`, `workflowexecution`](03-database-model.md#diagram-5-workflows) |
| [UC-15](00-business-use-cases.md#uc-15-report-on-operational-performance) | [OpenAI, called by the API](01-architecture.md#what-runs-while-the-user-waits), [Prometheus and Grafana](01-architecture.md#diagram-3-optional-components) | [`IncidentReportsBl`](#reporting), [`dashboard.py`](#reporting), [`metrics.py`](#reporting) | [`dashboard`](03-database-model.md#diagram-8-tenants-access-and-saved-views), [`incident`](03-database-model.md#diagram-4-incidents), [`workflowexecution`](03-database-model.md#diagram-5-workflows) |
| [UC-16](00-business-use-cases.md#uc-16-control-who-can-access-keep) | [Identity provider](01-architecture.md#diagram-3-optional-components) | [`identitymanager`](#identity-and-access) | [`tenant`, `tenantapikey`, `user`](03-database-model.md#diagram-8-tenants-access-and-saved-views) |

### Where the modules run

| Architecture element | Modules |
|---|---|
| [API processes](01-architecture.md#diagram-2-default-deployment) | All backend modules |
| [ARQ workers](01-architecture.md#where-background-work-runs) | `keep/api/tasks` and everything it uses, plus `keep/workflowmanager` |
| [Next.js server](01-architecture.md#how-the-browser-reaches-the-backend) | `keep-ui` |
| [soketi](01-architecture.md#live-updates) | Reached through `get_pusher_client` in `keep/api/core/dependencies.py` |

**Supporting** modules, which serve no single use case: `keep/api/core`, `keep/api/models`, `keep/api/utils`, `keep/api/logging.py`, `keep/api/observability.py`, `keep/validation`, `keep/exceptions`, `keep/cli` and `keep/server_jobs_bg.py`.

## Sources

| Element | Source |
|---|---|
| Entry points and routers | `keep/api/api.py:246`, `keep/api/arq_worker.py:33` |
| Providers using the modules above them | `keep/providers/keep_provider/keep_provider.py:14`, `:21`, `keep/providers/providers_service.py:12`, `:27`, `:524` |
| `api/core` using the modules above it | `keep/api/core/db_on_start.py:39`, `:105`, `keep/api/core/demo_mode.py:17`, `:19` |
| Failures that aren't contained | `keep/api/tasks/process_event_task.py:480`, `:498`, `keep/api/core/elastic.py:70` |
| Endpoints without login | `keep/api/routes/cel.py:23`, `keep/api/routes/providers.py:237`, `:836` |
| Read-only mode | `keep/identitymanager/authverifierbase.py:124` |
| Order of processing steps | `keep/api/tasks/process_event_task.py:361`, `:662` |
| Correlation, and its use of `IncidentBl` | `keep/rulesengine/rulesengine.py:58`, `:197`, `:757` |
| Restored alerts reprocessed by the rules engine | `keep/api/bl/maintenance_windows_bl.py:266` |
| `IncidentBl` triggering workflows | `keep/api/bl/incidents_bl.py:214` |
| Workflow matching, queue and run | `keep/workflowmanager/workflowmanager.py:287`, `:686`, `keep/workflowmanager/workflowscheduler.py:75` |
| Queue should move to the database | `keep/workflowmanager/workflowscheduler.py` (`_handle_event_workflows`) |
| YAML to workflow | `keep/workflowmanager/workflowstore.py:152`, `keep/parser/parser.py:56` |
| Step execution | `keep/step/step.py:73`, `:162` |
| Templates | `keep/iohandler/iohandler.py:88` |
| Run context, and the circular import comment | `keep/contextmanager/contextmanager.py:20`, `:96` |
| Workflow secrets loaded at run time | `keep/workflowmanager/workflow.py` (`run`), `keep/contextmanager/contextmanager.py:131` |
| Provider contract and loading | `keep/providers/base/base_provider.py:47`, `keep/providers/providers_factory.py:64`, `:253` |
| Provider installation | `keep/providers/providers_service.py:145` |
| Topology | `keep/topologies/topologies_service.py:157`, `keep/topologies/topology_processor.py:29` |
| Search | `keep/searchengine/searchengine.py:84`, `:126` |
| Permission check | `keep/identitymanager/authverifierbase.py:99`, `:220` |
| Login method loading | `keep/identitymanager/identitymanagerfactory.py:87` |
| Single tenant | `keep/api/core/dependencies.py:14` |
| Per-tenant settings | `keep/api/core/tenant_configuration.py:10` |
| Setup from files | `keep/api/config.py:35` |
| Frontend layer rules | `.cursor/rules/keep-ui-react-typescript.mdc` |

Module dependencies, line counts and setting names were measured with a script over the source, not read from documentation.

## Inferred

- **Module groups** ("Entry points", "Business logic", "Shared services") are a grouping made for this document. The code has no such division.
- **Reasons for the design decisions**, except where a code comment is mentioned.
- **"Supporting" modules** are those that no single use case depends on more than another.

## Open questions

These came from reading the code. Unless an item says otherwise, they haven't been tested.

1. **How well are saved-view tags separated between tenants?** This is a security topic, so the [security details](README.md#security-details) are kept out of this public document.
2. **Should workflows be allowed to run code on the server?** The `bash` and `python` providers are meant to be blocked for the hosted, multi-tenant login types (`keep/workflowmanager/workflowmanager.py:617`). Elsewhere, allow only people you trust to create workflows, and don't leave login turned off on a network that others can reach. This is a security topic, so the [security details](README.md#security-details) are kept out of this public document.
3. **Is link shortening still used?** `keep/iohandler/iohandler.py:602` leads to a call to an `/s` endpoint that isn't among the API's routers. It is switched on only by command-line options, and no command that has them creates an `IOHandler`, so it looks unused.
4. **Which layer should hold business rules?** Some are in routes and some in `api/bl`. A stated direction would help future changes.
