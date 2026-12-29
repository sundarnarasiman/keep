# Architecture documentation

Reverse engineered from the code with the `/reverse-engineer` skill. Each document lists its sources, what was inferred, and open questions.

The documents follow a top-down flow, linked by use case IDs such as `UC-01`:

**Use cases → Architecture → High-level design → Low-level design**

| Stage | Command | Status |
|---|---|---|
| 1. Business use cases | `/reverse-engineer use-cases` | Written, checked against the code on 2026-12-27, awaiting review |
| 2. Architecture | `/reverse-engineer architecture` | Written, linked to use cases, checked against the code on 2026-12-27 |
| 3. High-level design | `/reverse-engineer hld` | Written, linked to architecture and use cases, checked against the code on 2026-12-27 |
| 4. Low-level design | `/reverse-engineer erd` | Written, linked to high-level design and use cases, checked against the code on 2026-12-27 |
| 4. Low-level design | `/reverse-engineer object-model` | Written, linked to database model and use cases, checked against the code on 2026-12-27 |
| 4. Low-level design | `/reverse-engineer sequence` | Written: UC-01, UC-02, UC-03, UC-07, UC-08, UC-09, UC-10, UC-11, UC-12, UC-13, UC-15 and UC-16. The other four are covered by these. Checked again on 2026-12-27: UC-02, UC-09, UC-11 and UC-13. Checked again on 2026-12-28: UC-01, UC-03, UC-07, UC-08, UC-10, UC-12, UC-15 and UC-16 |
| 4. Low-level design | `/reverse-engineer class` | Written: `workflowmanager`, `rulesengine`, `tasks`, `providers`, `incident`, `cel_to_sql`, `identitymanager`, `ai_suggestion_bl`, `dashboard` and `topologies`. Checked again on 2026-12-28: `workflowmanager`, `rulesengine`, `tasks`, `providers`, `incident`, `cel_to_sql`, `identitymanager`, `ai_suggestion_bl`, `dashboard` and `topologies` |
| 4. Low-level design | `/reverse-engineer lld` | Written: `workflowmanager`, `rulesengine`, `tasks`, `providers`, `incident`, `cel_to_sql`, `identitymanager`, `ai_suggestion_bl`, `dashboard`, `topologies` and `searchengine`. Checked again on 2026-12-28: `workflowmanager`, `rulesengine`, `tasks`, `providers`, `incident`, `cel_to_sql`, `identitymanager`, `ai_suggestion_bl`, `dashboard` and `topologies`. On 2026-12-29: `searchengine` |

## Documents

| Document | Summary | Date |
|---|---|---|
| [Business use cases](00-business-use-cases.md) | Actors, use case diagrams and 16 use cases in six business areas | 2026-12-26 |
| [System architecture](01-architecture.md) | Containers, data stores, external systems and how they communicate | 2026-12-26 |
| [High-level design](02-high-level-design.md) | Modules, how they depend on each other, shared concerns and design trade-offs | 2026-12-26 |
| [Database model](03-database-model.md) | 47 tables in eight diagrams, links the database doesn't enforce, and differences from the migrations | 2026-12-26 |
| [Object model](04-object-model.md) | Main concepts, their different forms in the code, and the states of alerts, incidents and workflow runs | 2026-12-26 |
| [Sequence: receive an alert](sequence/receive-alerts.md) | How an alert is accepted, processed, saved and shown, including failures, pulling and message queues (UC-02) | 2026-12-26 |
| [Sequence: correlate alerts into incidents](sequence/correlate-alerts.md) | How rules and the topology processor create, show, update and resolve incidents (UC-09) | 2026-12-26 |
| [Sequence: run workflows automatically](sequence/run-workflows.md) | How alerts, incidents and timers start workflows, and how steps, actions and failures are handled (UC-13) | 2026-12-26 |
| [Sequence: manage an incident](sequence/manage-incident.md) | What happens when people review, assign, resolve, comment on, merge or split an incident, and use the AI assistant (UC-11) | 2026-12-26 |
| [Classes: workflowmanager](class/workflowmanager.md) | The classes that choose, queue, build and run workflows, and how to add conditions and throttles (UC-13, UC-14) | 2026-12-26 |
| [Low-level design: workflowmanager](lld/workflowmanager.md) | How to change the workflow code safely: data, algorithms, settings, errors, threads and tests (UC-13, UC-14) | 2026-12-26 |
| [Classes: rulesengine](class/rulesengine.md) | The classes that group alerts into incidents, and how rules read CEL differently from saved views (UC-09) | 2026-12-26 |
| [Low-level design: rulesengine](lld/rulesengine.md) | How to change correlation safely: how rules are read, grouping, naming, errors, threads and tests (UC-09) | 2026-12-26 |
| [Classes: tasks](class/tasks.md) | The background tasks and the classes that silence, deduplicate and add details to alerts, plus the watcher (UC-02, UC-04, UC-05, UC-06) | 2026-12-26 |
| [Low-level design: tasks](lld/tasks.md) | How to change alert processing safely: failures, repeats, extraction, mapping, threads and tests (UC-02, UC-04, UC-05, UC-06) | 2026-12-26 |
| [Sequence: connect a tool](sequence/connect-tools.md) | How tools are connected, set up to send alerts, changed and removed, by form, sign-in or files (UC-01) | 2026-12-26 |
| [Classes: providers](class/providers.md) | The classes that talk to outside tools, how they are found by name, and how Keep works out what each can do (UC-01) | 2026-12-27 |
| [Low-level design: providers](lld/providers.md) | How to add or change a tool safely: naming, setup from files, secret stores, errors, queue readers and tests (UC-01) | 2026-12-27 |
| [Classes: incident](class/incident.md) | The classes that manage incidents, the forms an incident takes, and the incident report (UC-11, partly UC-03, UC-10 and UC-15) | 2026-12-27 |
| [Low-level design: incident](lld/incident.md) | How to change incident code safely: calculated figures, automatic resolving, merging, failures and tests (UC-11, partly UC-03, UC-09, UC-10 and UC-15) | 2026-12-27 |
| [Sequence: monitor and find alerts](sequence/monitor-alerts.md) | How the alert list is searched, filtered and kept up to date, and how saved views and their sounds work (UC-07) | 2026-12-27 |
| [Classes: cel_to_sql](class/cel_to_sql.md) | The classes that turn filters into database searches and count filter values, and which filters give wrong results (UC-07) | 2026-12-27 |
| [Low-level design: cel_to_sql](lld/cel_to_sql.md) | How to change filters safely: comparisons, sorting, filter counts, where user text enters the SQL, and tests (UC-07) | 2026-12-27 |
| [Low-level design: searchengine](lld/searchengine.md) | How to change the search for alerts safely: database or Elasticsearch, time limits, changes that are not copied, outages, settings and tests (UC-07, partly UC-13) | 2026-12-29 |
| [Sequence: control who can access Keep](sequence/control-access.md) | How people sign in, how every request is checked, what each role can do, and how users and API keys are managed (UC-16) | 2026-12-27 |
| [Classes: identitymanager](class/identitymanager.md) | The classes behind the nine login methods, what each supports, and how Keycloak permissions work (UC-16) | 2026-12-27 |
| [Low-level design: identitymanager](lld/identitymanager.md) | How to change access control safely: how each login method finds the role, settings, failures, adding a login method, and tests (UC-16) | 2026-12-27 |
| [Sequence: group alerts into incidents with AI](sequence/suggest-incidents.md) | How AI suggestions are requested, reviewed and turned into incidents, what is sent out, and what goes wrong without a message (UC-10) | 2026-12-27 |
| [Classes: ai_suggestion_bl](class/ai_suggestion_bl.md) | The class that asks the AI for incident suggestions, the forms a suggestion takes, and what is saved (UC-10) | 2026-12-27 |
| [Low-level design: ai_suggestion_bl](lld/ai_suggestion_bl.md) | How to change AI suggestions safely: the question, reading the answer, failures, changing the model, and tests (UC-10) | 2026-12-27 |
| [Sequence: report on operational performance](sequence/report-performance.md) | How dashboards, the incident report and the Prometheus figures are calculated, and why they differ (UC-15) | 2026-12-27 |
| [Classes: dashboard](class/dashboard.md) | The code behind dashboards, their widgets, alert quality and the Prometheus figures (UC-15) | 2026-12-27 |
| [Low-level design: dashboard](lld/dashboard.md) | How to change dashboards and figures safely: counting by hour, time zones, settings, adding widgets, and tests (UC-15) | 2026-12-27 |
| [Sequence: import incidents from other tools](sequence/import-incidents.md) | How incidents from PagerDuty, ServiceNow and Grafana Incident are received or pulled, recognised and saved (UC-03) | 2026-12-27 |
| [Sequence: take ownership of and act on alerts](sequence/act-on-alerts.md) | How alerts are assigned, commented on, changed, dismissed and handled in the source tool, and when these changes end (UC-08) | 2026-12-27 |
| [Sequence: map services and applications](sequence/map-services.md) | How service maps are pulled, edited, exported and imported, and what happens to applications (UC-12) | 2026-12-27 |
| [Classes: topologies](class/topologies.md) | The classes behind the service map and its applications, and the background check that raises incidents for them (UC-12, UC-09) | 2026-12-27 |
| [Low-level design: topologies](lld/topologies.md) | How to change the service map and application incidents safely: rules for each change, incident life cycle, several processes, cost, and tests (UC-12, UC-09) | 2026-12-27 |

## Decisions

| Date | Decision | What follows from it |
|---|---|---|
| 2026-12-28 | **Use Redis (`REDIS=true`) for alerts and the workflows they start** | Alerts sent to Keep wait in Redis, and [ARQ workers process them](01-architecture.md#where-background-work-runs). Workflows started by these alerts then run in the same worker processes. Redis doesn't hold the workflows themselves, so [a run is lost if its process stops](01-architecture.md#where-background-work-runs) |

With this decision, these open questions matter more:

- [Should a retry skip workflows and correlation?](sequence/receive-alerts.md#open-questions) (question 3)
- [Should `KEEP_WATCHER_LAPSED_TIME` allow more than 60 seconds with Redis?](class/tasks.md#open-questions) (question 7)
- [Can the API start before migrations finish in Redis mode?](01-architecture.md#open-questions) (question 5)

## Security details

This repository is public. Some questions in these documents are about security weaknesses in Keep. They name the topic, but how a weakness works, where it is in the code and how it was tested are kept in private notes. Please don't add such details here, and don't report them in a public issue.

If you run Keep:

- Turn login on, and don't let the API be reached from networks you don't trust.
- Set your own long, random `KEEP_JWT_SECRET`, and don't reuse a value from an example file.
- With a login proxy, make sure that the API can be reached only through it.
- With Redis, don't let its port be reached from other networks.
- Treat every API key as sensitive, whatever its role, and give the `noc` role only to people you trust.
- Give `write:providers` and the right to create workflows only to administrators.
- Be careful with sharing one installation between organisations that shouldn't see each other's data.
