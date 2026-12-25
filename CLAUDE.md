# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Keep is an open-source AIOps / alert management platform: it ingests alerts from many monitoring tools ("providers"), deduplicates, enriches and correlates them into incidents, and runs YAML-defined workflows on them. The backend is Python/FastAPI (`keep/`), the frontend is Next.js (`keep-ui/`).

## Commands

### Run the stack

```bash
docker compose -f docker-compose.dev.yml up   # UI :3000, API :8080, soketi (websocket) :6001, source mounted
```

On Windows, use Docker for the backend: `uvloop` is an unconditional dependency and does not support Windows (`docs/development/getting-started.mdx` has a VS Code + Docker setup).

### Backend (Python 3.11, Poetry; run from repo root)

```bash
poetry install --with dev
poetry run keep api                            # start the API

# Unit tests, as CI runs them
poetry run pytest --timeout 20 -n auto --non-integration --ignore=tests/e2e_tests/
# Single file / single test
poetry run pytest tests/test_rules_engine.py --non-integration
poetry run pytest tests/<file>.py::<test_name>
# E2E (Playwright; needs Keep running locally)
poetry run playwright install && poetry run pytest -s tests/e2e_tests/

# Lint / format (CI pins ruff 0.11.4)
poetry run ruff check keep
poetry run black . && poetry run isort --profile black .

# New DB migration (migrations are applied automatically on server start)
poetry run alembic -c keep/alembic.ini revision --autogenerate -m "Your message"
```

### Frontend (run from `keep-ui/`)

```bash
npm ci
cp .env.local.example .env.local               # then set NEXTAUTH_SECRET
npm run dev
npm run test                                   # jest; single file: npm run test -- path/to/file.test.tsx
npm run typecheck
npm run lint
npm run test:workflow-examples                 # validates workflow examples; first run scripts/save_providers_list.py from the root
```

PR titles and commit messages must follow Conventional Commits (enforced in CI and pre-commit).

## Backend architecture

### Alert ingestion pipeline

This is the core flow, and most features hook into it:

1. `keep/api/routes/alerts.py` receives webhooks at `/alerts/event` (generic) or `/alerts/event/{provider_type}`. Alerts can also arrive through provider pulling, or consumer providers (e.g. Kafka) run in threads by `keep/event_subscriber`.
2. Processing is asynchronous. With `REDIS=true` the event is enqueued to an ARQ worker (`keep/api/arq_worker.py`); otherwise it runs in-process. Both paths end in `process_event` in `keep/api/tasks/process_event_task.py`.
3. `process_event` runs pre-format extraction rules, then the provider's `format_alert` converts the payload to `AlertDto`.
4. `__handle_formatted_events` then runs, in order: maintenance windows, deduplication (`alert_deduplicator/`), DB save with enrichment (`bl/enrichments_bl.py`), Elasticsearch indexing (optional), workflow triggering, the rules engine (correlation into incidents), and Pusher notifications telling the UI to refetch.

An alert's `fingerprint` is its identity across events: `Alert` stores every event, and `LastAlert` points to the latest one per fingerprint. Enrichments are stored separately in `AlertEnrichment`.

### Layers

- `keep/api/routes/`: FastAPI routers, registered in `keep/api/api.py`.
- `keep/api/bl/`: business logic.
- `keep/api/core/db.py`: a single ~6,000-line module with most DB queries. `core/alerts.py`, `core/incidents.py` and `core/workflows.py` hold the filterable list queries.
- `keep/api/models/db/`: SQLModel tables. DTOs live in `keep/api/models/`. Pydantic is v1.

Everything is tenant-scoped, so queries must filter on `tenant_id`. Self-hosted deployments use the constant `SINGLE_TENANT_UUID`.

A new model file must be imported in `keep/api/models/db/migrations/env.py` for Alembic autogenerate to see it.

SQLite, MySQL and PostgreSQL are all supported, so queries and migrations must work on all three.

### CEL

CEL expressions are the filter language for alerts, incidents, presets, rules and workflow triggers. They are evaluated in two different ways, which need to stay consistent:
- In memory with `celpy` (rules engine, workflow triggers, maintenance windows).
- Translated to SQL by `keep/api/core/cel_to_sql/`, with a provider per DB dialect (list queries and facets).

### Providers

Each integration is `keep/providers/<name>_provider/<name>_provider.py`, and is loaded dynamically by `ProvidersFactory` using naming conventions: `foo_bar` must define `FooBarProvider` and `FooBarProviderAuthConfig`. The base classes in `keep/providers/base/base_provider.py` are `BaseProvider`, `BaseTopologyProvider` and `BaseIncidentProvider`. Subclasses override `_query` (workflow steps), `_notify` (workflow actions), `_get_alerts` (pull), `_format_alert` (webhook payloads) and `setup_webhook`; callers use the public wrappers without the underscore.

Provider metadata is cached in `providers_cache.json` (gitignored). If provider changes don't show up, delete it.

CI checks provider docs. After adding or changing a provider:

```bash
cd scripts && poetry run python ./docs_get_providers_list.py --validate   # docs/providers/overview.mdx is complete
poetry run python ./scripts/docs_render_provider_snippets.py --validate   # from root; drop --validate to regenerate
```

### Workflows

`keep/parser/parser.py` turns workflow YAML into `Workflow` objects made of `Step`s (steps query, actions notify). `WorkflowManager` (singleton) matches alerts and incidents to triggers, and `WorkflowScheduler` runs event, manual and interval workflows in a thread pool. Pending event workflows are held in process memory, not in Redis. `keep/contextmanager` holds the run state, and `keep/iohandler` renders `{{ }}` templates and `keep.*` functions (defined in `keep/functions`).

### Pluggable services

- **Auth**: `IdentityManagerFactory` selects by `AUTH_TYPE`, looking in `keep/identitymanager/identity_managers/` and then `ee/identitymanager/`. Routes declare scopes with `Depends(IdentityManagerFactory.get_auth_verifier(["write:alert"]))`.
- **Secrets**: `SecretManagerFactory` selects by `SECRET_MANAGER_TYPE` (file, DB, GCP, AWS, Kubernetes, Vault). Provider credentials are stored there, not in the provider table.

### Startup

`keep/api/config.py:on_starting` runs once in the master process: migrations, provider loading, tenant creation, and provisioning of providers, workflows, dashboards and rules from env/files. `startup()` in `keep/api/api.py` runs in every worker and starts the scheduler, consumers and optional topology processor (toggled by `SCHEDULER`, `CONSUMER`, `KEEP_TOPOLOGY_PROCESSOR`). The DB engine is not fork-safe, which is why `core/db_on_start.py` is separate from `core/db.py`.

`api.py` monkey-patches `requests` so that redirects are never followed.

### Tests

The `db_session` fixture in `tests/conftest.py` uses in-memory SQLite by default. Tests that parametrize it with `{"db": "mysql"}` or similar start containers through Docker; set `SKIP_DOCKER=true` to use services that are already running.

## Frontend conventions (`keep-ui/`)

From `.cursor/rules/`:

- **Structure**: Feature-Sliced Design with layers `widgets`, `features`, `entities`, `shared`, and Next.js routes in `app/` in place of FSD's `app`/`pages`. Slices contain `ui`, `api`, `model`, `lib` and `config` segments. `components/` and `utils/` sit outside these layers.
- **Data fetching**: SWR hooks in `entities/<entity>/model/use<Entity>.ts`, cache keys in `entities/<entity>/lib/<entity>Keys.ts` (parts joined with `::`). Mutations go in `use<Entity>Actions.ts`, with a separate revalidation hook, and must revalidate both item and list queries and show success/error toasts.
- **Components**: check `@/shared/ui` before creating a base component. Use Tailwind; where it isn't enough, use a component-specific CSS file.
- **Code style**: functional code with no classes, named exports, no default exports. Avoid `useEffect` where a ref function works, and `useState` where the value can be derived from props.
- **Naming**: name files after their main export and avoid generic names such as `index.ts`. Props types end in `Props`; hook return types end in `Value`.
- **Tests**: place them in a `__tests__` folder inside the module.
