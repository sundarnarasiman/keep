# Sequence: map services and applications

> Reverse engineered from commit `924a07d9` on 2026-12-27. Checked again against commit `e50e4179` on 2026-12-28.

## Summary

This describes how Keep gets a map of services and their dependencies, how people add to it, and how services are grouped into applications ([UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications)). Services come from seven kinds of connected tools, are entered by hand, or are read from a file. Every pull from a tool deletes that tool's services and creates them again. **Applications don't survive this well:** in my test with SQLite, an application contained entirely different services after the next pull. Reading a map from a file replaces everything, and deletes the old map before checking the new one.

**Preconditions**

- The user has `read:topology` to see the map, and `write:topology` to change it. Only `admin` has the second.
- For pulling, a tool that supplies service maps is connected ([UC-01](connect-tools.md)): Argo CD, Cilium, Datadog, Flux CD, Grafana, PagerDuty or ServiceNow.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the session that the functions work with directly.

## Diagram 1: Pulling a map from the tools

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/topology.py
    participant Prov as BaseTopologyProvider
    participant PT as process_topology
    participant TS as TopologiesService
    participant DB as Database
    participant Push as soketi

    User->>UI: pull the topology
    UI->>API: POST /topology/pull
    loop Each connected tool that supplies maps
        API->>Prov: pull_topology
        Prov-->>API: services with dependencies
        API->>PT: process_topology
        alt The tool returned no services
            PT-->>API: nothing changes
        else
            PT->>DB: delete this tool's dependencies and services, commit
            PT->>DB: insert all services, then dependencies, commit. See open question 8
            opt The services name their applications (Argo CD, Cilium)
                PT->>TS: create_or_update_application
            end
            PT-)Push: topology-update
        end
        opt Something fails
            API->>API: log the error, go on with the next tool
        end
    end
    API-->>UI: 200, with the whole map
```

The answer is 200 even if every tool failed. The web app then says "Topology pull initiated". It also shows "Topology pulled from ..." for each tool that succeeded, if soketi is running, so a tool that failed can be noticed only by its missing message.

If a tool has no services any more, its old ones stay on the map, because an empty answer changes nothing.

Service maps are also pulled together with alerts, once a week by default, as described in [Receive an alert](receive-alerts.md).

## Diagram 2: Changing the map by hand

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/topology.py
    participant TS as TopologiesService
    participant DB as Database

    Note over User,DB: Services and dependencies
    User->>UI: add a service, or draw a line between two
    UI->>API: POST, PUT or DELETE /topology/service(s) or /dependency
    API->>TS: create, update or delete
    alt A service involved came from a tool
        TS-->>API: ServiceNotManualException
        API-->>UI: 404
    else
        TS->>DB: save, commit
        API-->>UI: result
    end

    Note over User,DB: Applications
    User->>UI: select services, then create an application
    UI->>API: POST /topology/applications
    API->>TS: create_application_by_tenant_id
    alt No service, or an unknown one
        API-->>UI: 400
    else
        TS->>DB: insert TopologyApplication and its links, commit
        API-->>UI: application
    end
```

Only services entered by hand can be changed or connected by hand. The API has a gap here: it changes a dependency between pulled services if the request doesn't name them. The web app doesn't allow this. Applications can contain both kinds. Other browsers aren't told about any of these changes.

## Diagram 3: Reading a map from a file

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/topology.py
    participant TS as TopologiesService
    participant DB as Database

    User->>UI: import, and confirm that everything is replaced
    UI->>API: POST /topology/import, with the file
    alt Not valid YAML
        API-->>UI: 400, nothing changed
    end
    API->>TS: import_to_db
    TS->>DB: clean_before_import, delete the tenant's whole map, commit
    TS->>TS: read services, applications and dependencies from the file
    TS->>DB: insert services, commit
    TS->>DB: insert applications, commit
    TS->>DB: insert dependencies, commit
    alt Any step after the deletion fails
        API-->>UI: 500. The old map is gone, but stays on the screen until a reload. See open question 3
    else
        API-->>UI: 200
    end
```

## Walkthrough

### What the map is used for

| Use | How |
|---|---|
| Context for alerts ([UC-05](../00-business-use-cases.md#uc-05-add-business-context-to-alerts)) | A mapping rule of the type `topology` copies details of the service to the alert |
| Incidents by application ([UC-09](correlate-alerts.md#diagram-4-incidents-by-application)) | `TopologyProcessor` groups alerts of an application's services, if it is turned on |
| AI suggestions ([UC-10](suggest-incidents.md#what-is-sent-to-the-ai-service)) | All services with dependencies are sent to the AI |
| Showing | The map page, and a small map next to an alert and an incident |

### Why applications change after a pull

An application is linked to the **internal numbers** of its services, and a pull creates the services with new numbers. What happens next depends on the database:

| Database | Next pull, when a service of the tool belongs to an application |
|---|---|
| SQLite (default) | The numbers are given out again from the start. In the test, "Shop" had `web` and `api`. After the next pull, which delivered the same services and a new one in another order, it had `cache` and `db` |
| MySQL, PostgreSQL | The deletion should be refused, so the tool's map **is never updated again**. The old map stays, and the only sign is an error in the log |

I tested the second case with SQLite and its check for links turned on. With SQLite, wrong services also lead to wrong incidents, because `TopologyProcessor` uses the same links. This answers [question 1 of the database model](../03-database-model.md#open-questions).

Applications from Argo CD are repaired in the same pull, because the tool names them each time, always with the same ID. Changes made to them in Keep are lost: in the test, the name went back to the tool's, and the description and repository were emptied. **Cilium makes a new ID at every pull**, so a new application with the same name is added each time. In the test, three pulls left three of them.

The pull request can also create applications that a tool returns separately from its services (`applications_to_create`). None of the seven tools uses this today.

### After a tool is disconnected

- Its services stay on the map. No code that removes them was found.
- They can't be deleted by hand, because they came from a tool. In the test, the answer was 404. Only reading a map from a file removes them.
- If the tool is connected again, it gets a new ID, so all its services appear twice.

### What the filters do

- `services=api` returns `api` and the services that **need** it, not those it needs. Only one service in the list is used: the one the database finds first, whatever their order in the request.
- `provider_ids` and `environment` are accepted, but ignored.

### File format

- The export contains services, applications and dependencies, with their internal numbers. The import uses these numbers again, for the whole database.
- An application's `repository` is exported, but lost on import. It is also lost when an application is created in the web app, and saved only when it is edited afterwards.
- Import and export are `async` routes that work with the database directly, so that API process answers no other request meanwhile.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `KEEP_PULL_DATA_ENABLED`, `KEEP_PULL_INTERVAL` | `true`, one week | Automatic pulling. The button works regardless |
| `KEEP_TOPOLOGY_PROCESSOR` | `false` | Incidents by application |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [topologies](../class/topologies.md), [tasks](../class/tasks.md), [providers](../class/providers.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [`BaseTopologyProvider`](../04-object-model.md#diagram-6-providers-and-service-topology) | [Pulling](#diagram-1-pulling-a-map-from-the-tools) | [`tasks`](../class/tasks.md), [`providers`](../class/providers.md) |
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [`TopologyService`, `TopologyServiceDependency`, `TopologyApplication`](../04-object-model.md#diagram-6-providers-and-service-topology) | [Changing by hand](#diagram-2-changing-the-map-by-hand), [reading a file](#diagram-3-reading-a-map-from-a-file) | [`topologies`](../class/topologies.md) |

`TopologyProcessor`, which uses the map to raise incidents, is in the same class document.

## Sources

| Element | Source |
|---|---|
| Pulling on demand | `keep/api/routes/topology.py:157`, `:199`, `:216`, `:274` |
| Pulling with alerts | `keep/api/routes/preset.py:154` |
| Saving a pulled map | `keep/api/tasks/process_topology_task.py:22`, `:29`, `:46`, `:56`, `:61`, `:79`, `:127` |
| Message for each pulled tool | `keep-ui/app/(keep)/topology/model/TopologyPollingContext.tsx:23` |
| Services and dependencies by hand | `keep/api/routes/topology.py:295`, `:342`, `:372`, `keep/topologies/topologies_service.py:102`, `:448`, `:525`, `:573` |
| Applications | `keep/api/routes/topology.py:84`, `keep/topologies/topologies_service.py:209`, `:319`, `:384` |
| Filters | `keep/topologies/topologies_service.py:117`, `:129` |
| Export and import | `keep/api/routes/topology.py:456`, `:499`, `keep/topologies/topologies_service.py:709`, `:744` |
| Links between services and applications | `keep/api/models/db/topology.py:10`, `keep/api/models/db/migrations/versions/2024-09-22-14-16_01ebe17218c0.py:38` |
| Providers | `keep/providers/argocd_provider/argocd_provider.py:197`, `keep/providers/cilium_provider/cilium_provider.py:125`, `keep/providers/pagerduty_provider/pagerduty_provider.py:1034` |
| Web app | `keep-ui/app/(keep)/topology/topology-client.tsx:37`, `keep-ui/app/(keep)/topology/ui/map/topology-map.tsx:181` |
| Existing tests | `tests/test_topology.py`, for applications and import. None found for pulling, `process_topology`, or services and dependencies by hand |

## Inferred

- **MySQL and PostgreSQL** weren't run. They check links between tables by themselves, which SQLite does only when told to.
- **What users see** comes from reading the web app's code. It wasn't run.
- **"No code that removes them was found"** is based on searching for the topology tables in `keep` and reading `delete_provider`.
- **PagerDuty's way of answering** in question 4 is taken from general knowledge of its interface, not from a real account.

## Open questions

Questions 1 to 6 and 8 were tested with Keep's own routes and classes on a temporary SQLite database.

1. **Should applications keep their services after a pull?** (UC-12, UC-09) See [above](#why-applications-change-after-a-pull). `process_topology` deletes the services without looking at their applications (`keep/api/tasks/process_topology_task.py:56`).
2. **How well are service maps separated between tenants?** (UC-12) This matters only for installations with several tenants. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
3. **Should the file be checked before the old map is deleted?** (UC-12) In the test, **choosing a wrong file was enough to delete the whole map:** an empty file, a text file with a single word, and a file without `dependencies` all left an empty map. An application with an unknown service left the services, but no applications or dependencies. An export can't be imported into another tenant of the same installation, because its numbers are already used.
4. **Can PagerDuty stop pulling altogether?** (UC-12, UC-02) `__get_all_services` always asks for the same page (`keep/providers/pagerduty_provider/pagerduty_provider.py:1052`). In the test with 150 services, I stopped it after 25 equal requests. It wouldn't have ended by itself, and it keeps every answer in memory. Up to 100 services, it works.
5. **Should services in applications be deletable?** (UC-12) With SQLite, the application then quietly loses the service. With links checked, the user gets a server error.
6. **Are these smaller points intended?** (UC-12)
   - Changing an unknown service, or deleting an unknown dependency, gives a server error instead of "not found".
   - The same service can be entered twice.
   - Each pull from Cilium adds its applications again (`keep/providers/cilium_provider/cilium_provider.py:290`).
   - Between deleting and inserting, a pull shows other users a map without the tool's services.
7. **Should the user be told when a tool fails?** (UC-12) The errors are only in the log.
8. **Should a failed pull keep the old map?** (UC-12) The old services are deleted and saved first (`keep/api/tasks/process_topology_task.py:61`). In the test, I forced an error while the new ones were being inserted, and the tool's part of the map was empty afterwards. It stays empty until the next successful pull.
9. **Should disconnecting a tool remove its services?** (UC-12, UC-01) See [above](#after-a-tool-is-disconnected).
