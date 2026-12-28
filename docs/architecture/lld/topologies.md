# Low-level design: topologies

> Reverse engineered from commit `31d09d17` on 2026-12-27. Checked again against commit `92f065ab` on 2026-12-28.

## Summary

This is the guide for changing the service map and the incidents for applications: `keep/topologies`, the routes in `keep/api/routes/topology.py`, and `process_topology`. It covers how the map is changed, how `TopologyProcessor` decides about incidents, what happens when several processes work at once, what a check costs, and what the tests miss. The most important things to know are that several rules exist only in some of the paths, that nothing prevents two processes from doing the same work, and that the database (SQLite, or MySQL and PostgreSQL) decides how some faults show.

Read these first:

- [Map services and applications](../sequence/map-services.md) for the order in which things happen, and for why applications change after a pull.
- [Classes](../class/topologies.md) for how the code is organised, and for the faults in `TopologyProcessor`.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| Routes in `topology.py` | Check permissions, turn exceptions into answers, run a pull | Tell other browsers about changes by hand |
| `TopologiesService` | Changes the map, and reads it | Check that a service named in a dependency exists |
| `process_topology` | Replaces the services of one tool | Look at applications before deleting |
| `TopologyProcessor` | Raises, updates and resolves one incident for each application | Coordinate with other processes, or use the age of alerts |
| The database | On MySQL and PostgreSQL, refuses links to things that don't exist | On SQLite, nothing of the kind |

## Diagram 1: One check of an application

This is `_process_tenant`, for one application. It runs every 10 seconds.

```mermaid
flowchart TB
    start(["Application"])
    find["_get_application_based_incident<br/>not deleted"]
    own{"Does one of its own<br/>services have an alert?"}
    exists{"Is there an incident?"}
    create["_create_application_based_incident<br/>with the alerts of all services"]
    add["add_alerts_to_incident<br/>with the alerts of all services,<br/>except those removed by people"]
    rule{"resolve_on is<br/>all_resolved?"}
    all{"Are all alerts resolved<br/>or suppressed?"}
    resolve["Set to resolved"]
    was{"Is the incident<br/>resolved?"}
    reopen["Set to firing"]
    event["send_workflow_event"]
    skip(["Nothing happens"])
    done(["Done"])

    start --> find --> own
    own -->|"no"| skip
    own -->|"yes"| exists
    exists -->|"no"| create --> event
    exists -->|"yes"| add --> rule
    rule -->|"no"| event
    rule -->|"yes"| all
    all -->|"yes"| resolve --> event
    all -->|"no"| was
    was -->|"yes"| reopen --> event
    was -->|"no"| event
    event --> done
```

"Services" are only those on the map that depend on another one. An event is sent at every check, even if nothing changed. **Only the newest 1,000 alerts of the tenant are looked at.** In the test, an alert behind 1,000 newer ones of other services raised no incident (see [question 7](#open-questions)).

## Diagram 2: Which rules apply to which change

```mermaid
flowchart LR
    hand["By hand<br/>create_service, create_dependency, ..."]
    pull["Pulled<br/>process_topology"]
    file["From a file<br/>import_to_db"]
    manual["Pulled services are protected<br/>validate_non_manual_exists"]
    links["Links to applications<br/>are removed first"]
    push["Browsers are told<br/>topology-update"]
    check["Services of an application<br/>must exist"]

    hand -->|"yes, with gaps"| manual
    hand -->|"for applications"| check
    pull --> push
    pull --> check
    file --> links
    file --> check
```

A missing arrow means that the rule isn't applied on this path. Each missing one has led to a fault described in these documents.

## Algorithms

### How an application's incident develops

I ran one application with two services through these steps:

| Step | Incident |
|---|---|
| First alert, `low` | Created, `firing`, severity `low` |
| Second alert, `critical` | Severity `critical`, 2 alerts |
| Both alerts resolved | `resolved`, without an end time |
| One fires again | `firing` again, **the same incident** |
| One resolved, one suppressed | `resolved` |
| A person removes an alert | It stays removed |
| A person acknowledges it | It stays `acknowledged` |
| A person removes its last alert | `resolved` at the next check, if the application's service still has an alert |
| **A person resolves it while an alert still fires** | **`firing` again at the next check** |

- There is one incident for each application at any time, until it is deleted. It can become very old.
- **Severity changes only when alerts are added or removed.** It rises with a worse new alert, and falls when a person removes the worst one. If a linked alert gets worse, or is resolved, it stays the same.
- Services are compared with the alert's `service` by exact name. `WEB` and `web` are different. The tool and the environment play no part, so two services with the same name share their alerts.

### Changing by hand

- `update_service` and `update_dependency` skip only fields that are `null`. The web app sends an empty text when a field is cleared, and in the test this emptied it. A `null` sent through the API is answered with success, but changes nothing.
- **Fields left out of a request can be reset.** `environment` and `protocol` have the default `unknown`, which isn't skipped. In the tests, changing only the description set the environment from `prod` to `unknown`, and changing a dependency without naming its protocol set that to `unknown` too. The web app sends the environment along. When a user drags a connection to another service, though, it leaves out the protocol, so the protocol is lost (`keep-ui/app/(keep)/topology/ui/map/topology-map.tsx:316`, from reading the code).
- `validate_non_manual_exists` looks at the numbers in the request, not at the dependency itself. In the test, a **pulled** dependency could be changed by leaving out its services in the request.
- `create_dependency` saves first and builds the answer afterwards. With an unknown target, building the answer fails, but on SQLite the dependency has been saved. In the test, **the map then failed with a server error for everyone in the tenant**, because it could no longer find the target's name. MySQL and PostgreSQL should refuse to save it.
- A service can depend on itself.
- An application needs at least one service when it is created, but not when it is changed: in the test, an update with an empty list left it without services.

### Replacing a tool's services

See [`process_topology`](../class/tasks.md#process_incident-and-process_topology) in the tasks classes, and [why applications change](../sequence/map-services.md#why-applications-change-after-a-pull).

### Reading a map from a file

`import_to_db` empties the map first, and then saves services, applications and dependencies in three separate steps. **In a file written by hand, set `is_manual: true` for each service.** Without it, the service counts as pulled from a tool: in the test, it couldn't be changed afterwards (404). Exported files contain the setting.

## Data written

| Table | By hand | Pulled | From a file |
|---|---|---|---|
| `topologyservice` | One row | All of the tool, new numbers | Everything, numbers from the file |
| `topologyservicedependency` | One row | All of the tool, new numbers | Everything, new numbers |
| `topologyapplication` | One row | Only for Argo CD and Cilium | Everything, IDs from the file |
| `topologyserviceapplication` | With the application | With the application | Everything |
| `incident` | Never | Never | Never. Incidents of applications that are gone stay |

## Configuration

| Setting | Default | Note |
|---|---|---|
| `KEEP_TOPOLOGY_PROCESSOR` | `false` | Starts the thread in every API process |
| `KEEP_TOPOLOGY_PROCESSOR_INTERVAL` | 10 seconds | Pause between two checks |
| `KEEP_TOPOLOGY_PROCESSOR_LOOK_BACK_WINDOW` | 15 minutes | **Has no effect** |
| `topology_processor` in the tenant's configuration | Not set | **Has no effect** |

Keep's documentation describes the first three (`docs/overview/correlation-topology.mdx`), including the one without effect. It also says that an incident is created when alerts affect several services of an application. In the code, one service is enough.

## Error handling

| Situation | What happens |
|---|---|
| Error in one tenant | Logged. The tenant's remaining applications are skipped until the next check |
| Error while pulling from one tool | Logged, the next tool follows. The answer is 200 |
| Error after a file was read | 500, and the old map is gone |
| Changing a pulled service | 404 |
| Changing an unknown service, deleting an unknown dependency, or using an unknown service in a new dependency | 500 |
| Deleting unknown services, or changing an unknown dependency | 404 |
| New application without services | 400. When changing one, this is accepted |
| Application with unknown services, or the same one twice | 400 |

`TopologiesService` rolls back and passes the error on. It also closes the session it was given, except in the methods for single applications.

## Concurrency and speed

- **Two processes can create two incidents for one application.** Each API process has its own thread (4 processes by default), and nothing coordinates them.
   - If both save at exactly the same moment, a rule in the database for `running_number` stops one of them. In the test, this left one incident.
   - If one saves a moment after the other, both succeed. In the test, this left two incidents. Later checks update only one of them, and the other stays as it is.
- **Two pulls of the same tool at the same time create every service twice.** Both delete the old ones first, and then both insert. This stays until the next pull.
- **The cost grows with the size of the map, not with new alerts.** With 400 services, 41 applications and 41 alerts, in the test with SQLite:

| Check | Queries | Time |
|---|---|---|
| First, creating 41 incidents | 11,698 | 58 seconds |
| Every following one, with nothing new | 1,893 | 3.3 seconds |

- The first number is high because every application gets the alerts of all services, one by one. Loading applications takes several queries for each one.
- With four processes, all of this happens four times.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| A detail of a service | `TopologyService`, a migration, `TopologyServiceDtoBase`, `TopologyServiceCreateRequestDTO`, and `from_orm` in `TopologyServiceDtoOut` | `from_orm` lists every field by hand. A forgotten one is missing in the answer without an error |
| A detail of an application | `TopologyApplication`, `TopologyApplicationDtoIn`, `TopologyApplicationDtoOut` with its `from_orm`, and **three** methods in `TopologiesService` | `repository` is missing in both methods that create applications |
| A tool that supplies maps | A provider based on `BaseTopologyProvider`, with `pull_topology` | Return `(services, {})`. Name applications in `application_relations`, always with the same ID |
| Incidents for single services | `_check_topology_for_incidents`, which is empty today | See the comment in `_process_tenant` |
| Another rule for resolving | `_update_application_based_incident` | Only `all_resolved` is handled. The same rules exist in two other places |

## Tests

| Area | Tests in `tests/test_topology.py` |
|---|---|
| Applications, in the class and through the API | 8 |
| Reading the map | 1 |
| Import, and emptying before it | 2 |
| `TopologyProcessor` | 2: a new incident is marked as predicted, and deleted incidents aren't used again |

**No tests were found for:** services and dependencies by hand, export, a failed import, a file without `is_manual`, pulling, more than 1,000 alerts, applications after a second pull, several applications at once, resolving and reopening, two tenants, or a full check by `TopologyProcessor`.

```bash
poetry run pytest tests/test_topology.py --non-integration
```

## Before you change something

1. **Test with links checked.** SQLite accepts links to nothing, so tests pass that would fail on MySQL and PostgreSQL. `PRAGMA foreign_keys=ON` makes SQLite check them. I used this for the results in these documents.
2. **Use at least two applications and two tools in tests.** Most faults here can't be seen with one.
3. **When you limit the alerts to the application's own services, think of existing incidents.** They keep the wrong alerts, because nothing removes them.
4. **Keep the numbers of services when pulling.** Updating the existing rows by `service` and tool, instead of deleting them, would solve the problem with applications on all databases.
5. **The map is also used by mapping rules and AI suggestions.** Changing what `get_all_topology_data` returns affects both the AI and `TopologyProcessor`.

## Traceability

**Previous:** [Classes: topologies](../class/topologies.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [`TopologiesService`](../class/topologies.md#diagram-1-topologiesservice-and-its-callers), [the map](../class/topologies.md#diagram-2-the-map), [`TopologyProcessor`](../class/rulesengine.md#diagram-3-incidents-by-application) | [Rules for each change](#diagram-2-which-rules-apply-to-which-change), [changing by hand](#changing-by-hand), [data](#data-written) | `keep/topologies/topologies_service.py`, `keep/api/routes/topology.py` |
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`TopologyProcessor`](../class/topologies.md#diagram-4-topologyprocessor) | [One check](#diagram-1-one-check-of-an-application), [how an incident develops](#how-an-applications-incident-develops), [speed](#concurrency-and-speed) | `keep/topologies/topology_processor.py` |

**Not covered:** the map page in the web app is also part of UC-12. It has no low-level design.

## Sources

| Element | Source |
|---|---|
| One check | `keep/topologies/topology_processor.py:133`, `:153`, `:168`, `:178` |
| Updating and resolving | `keep/topologies/topology_processor.py:289`, `:298`, `:318`, `:326`, `:339` |
| Creating | `keep/topologies/topology_processor.py:359`, `:381` |
| Settings | `keep/topologies/topology_processor.py:44`, `:58`, `:61` |
| Limit of 1,000 alerts | `keep/topologies/topology_processor.py:153`, `keep/api/core/db.py:1761` |
| Errors in a tenant | `keep/topologies/topology_processor.py:130` |
| `null` values are skipped | `keep/topologies/topologies_service.py:510`, `:663` |
| Protecting pulled services | `keep/topologies/topologies_service.py:102`, `:581`, `:645` |
| Saving before answering | `keep/topologies/topologies_service.py:590` |
| Creating applications without `repository` | `keep/topologies/topologies_service.py:227`, `:283` |
| Defaults that reset a field | `keep/api/models/db/topology.py:260`, `:279` |
| Reading a file | `keep/topologies/topologies_service.py:709`, `:744` |
| Name of the target | `keep/api/models/db/topology.py:244` |
| `from_orm` | `keep/api/models/db/topology.py:220` |
| Unique running number | `keep/api/models/db/incident.py:188` |
| Start in every process | `keep/api/api.py:155` |

## Inferred

- **"Before you change something"** is advice drawn from the code and the tests, not a project rule.
- **"No tests were found"** is based on reading `tests/test_topology.py` and searching for the names.
- **MySQL and PostgreSQL** weren't run.
- **The times** are from one computer with SQLite. The number of queries is the more useful figure.

## Open questions

Questions 1 to 5 and 7 were tested by running the project's classes and routes on a temporary SQLite database. In question 3, the order of the two processes was forced. More questions are in [Classes](../class/topologies.md#open-questions) and in [Map services and applications](../sequence/map-services.md#open-questions).

1. **Can one request make the map unusable?** (UC-12) On SQLite, a dependency to an unknown service is saved, and then the map fails for the whole tenant (`keep/topologies/topologies_service.py:590`). It has to be removed from the database, or by its number through the API.
2. **Should a person be able to close an application's incident?** (UC-09, UC-11) While an alert still fires, the next check opens it again within seconds (`keep/topologies/topology_processor.py:326`).
3. **Should only one process check applications?** (UC-09) See [Concurrency and speed](#concurrency-and-speed). This confirms [question 8 of the architecture document](../01-architecture.md#open-questions).
4. **Should pulled dependencies be protected completely?** (UC-12) Leaving out the services in the request gets around the check (`keep/topologies/topologies_service.py:645`).
5. **Should a change reset fields that weren't sent?** (UC-12) See [Changing by hand](#changing-by-hand) (`keep/api/models/db/topology.py:260`, `:279`).
6. **Should an application keep one incident forever?** (UC-09) A new problem months later opens the old incident again, with its old alerts and comments.
7. **Should alerts be missed when there are many?** (UC-09) Each check reads the newest 1,000 alerts of the tenant, whatever their service or status (`keep/topologies/topology_processor.py:153`). A comment in the code (`:152`) already says that alerts can be hidden this way.
