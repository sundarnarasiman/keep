# Classes: topologies

> Reverse engineered from commit `924a07d9` on 2026-12-27. Checked again against commit `f1b96a83` on 2026-12-28.

## Summary

The module `keep/topologies` has two main classes. `TopologiesService` reads and changes the map of services and applications, and is only a collection of functions: no object of it is ever created. `TopologyProcessor` is a background thread, turned off by default, that raises incidents for applications. The data they work with is in four tables, with 15 small classes for what goes in and out of the API. In my test, `TopologyProcessor` put alerts of **all** mapped services into the incident of **every** application, so its incidents can't be relied on when there is more than one application.

This document shows how the code is organised. For the order in which things happen, see [Map services and applications](../sequence/map-services.md) and [Incidents by application](../sequence/correlate-alerts.md#diagram-4-incidents-by-application).

## Diagram 1: TopologiesService and its callers

```mermaid
classDiagram
    class TopologiesService {
        +get_topology_services(tenant_id, session, services)$ list~TopologyService~
        +get_all_topology_data(tenant_id, session, services, include_empty_deps)$ list~TopologyServiceDtoOut~
        +get_applications_by_tenant_id(tenant_id, session)$ list~TopologyApplicationDtoOut~
        +create_application_by_tenant_id()$ TopologyApplicationDtoOut
        +update_application_by_id()$ TopologyApplicationDtoOut
        +create_or_update_application()$ TopologyApplicationDtoOut
        +delete_application_by_id()$
        +create_service()$ TopologyService
        +update_service()$ TopologyService
        +delete_services()$
        +create_dependency()$ TopologyServiceDependencyDto
        +update_dependency()$ TopologyServiceDependencyDto
        +delete_dependency()$
        +import_to_db(topology_data, session, tenant_id)$
        +clean_before_import(tenant_id, session)$
    }
    class topology_routes {
        <<module routes/topology.py>>
    }
    class process_topology {
        <<function>>
    }
    class TopologyProcessor
    class incident_routes {
        <<module routes/incidents.py>>
    }
    class TopologyException
    class ServiceNotManualException
    class ServiceNotFoundException
    class ApplicationNotFoundException

    topology_routes ..> TopologiesService : everything
    topology_routes ..> process_topology : pulled maps
    process_topology ..> TopologiesService : applications only
    TopologyProcessor ..> TopologiesService : reads
    incident_routes ..> TopologiesService : reads, for the AI
    TopologiesService ..> TopologyException : raises
    TopologyException <|-- ServiceNotManualException
    TopologyException <|-- ServiceNotFoundException
    TopologyException <|-- ApplicationNotFoundException
```

In all diagrams, `$` marks a method that needs no object, `-` marks an internal method, and parameter lists are shortened. `create_services`, `create_dependencies`, `create_applications_by_tenant_id` and two small search functions are left out. Three more exceptions exist: `ApplicationParseException`, `InvalidApplicationDataException` and `DependencyNotFoundException`.

## Diagram 2: The map

```mermaid
classDiagram
    class TopologyService {
        <<table>>
        +int id
        +string tenant_id
        +string source_provider_id
        +string service
        +string display_name
        +string environment
        +string team
        +bool is_manual
    }
    class TopologyServiceDependency {
        <<table>>
        +int id
        +int service_id
        +int depends_on_service_id
        +string protocol
    }
    class TopologyApplication {
        <<table>>
        +UUID id
        +string tenant_id
        +string name
        +string description
        +string repository
    }
    class TopologyServiceApplication {
        <<table>>
        +int service_id
        +UUID application_id
    }

    TopologyService "1" *-- "0..*" TopologyServiceDependency : dependencies
    TopologyServiceDependency "0..*" --> "1" TopologyService : dependent_service
    TopologyService "1" --> "0..*" TopologyServiceApplication
    TopologyApplication "1" --> "0..*" TopologyServiceApplication
```

`TopologyServiceDependency` and `TopologyServiceApplication` have no `tenant_id`. The tenant is known only through the service or the application.

## Diagram 3: What goes in and out

```mermaid
classDiagram
    class TopologyServiceDtoBase {
        +string source_provider_id
        +string service
        +string display_name
        +string environment
        +bool is_manual
    }
    class TopologyServiceInDto {
        +dict dependencies
        +dict application_relations
    }
    class TopologyServiceDtoOut {
        +string id
        +list~TopologyServiceDependencyDto~ dependencies
        +list~UUID~ application_ids
        +from_orm(service, application_ids)$
    }
    class TopologyServiceCreateRequestDTO {
        +string service
        +string display_name
    }
    class TopologyServiceUpdateRequestDTO {
        +int id
    }
    class TopologyServiceYAML {
        +int id
        +string source_provider_id
        +bool is_manual
    }
    class TopologyApplicationDtoIn {
        +UUID id
        +string name
        +list~TopologyServiceDtoIn~ services
    }
    class TopologyApplicationDto {
        +UUID id
        +string name
    }
    class TopologyApplicationDtoOut {
        +list~TopologyApplicationServiceDto~ services
        +from_orm(application)$
    }

    TopologyServiceDtoBase <|-- TopologyServiceInDto
    TopologyServiceDtoBase <|-- TopologyServiceDtoOut
    TopologyServiceCreateRequestDTO <|-- TopologyServiceUpdateRequestDTO
    TopologyServiceCreateRequestDTO <|-- TopologyServiceYAML
    TopologyApplicationDto <|-- TopologyApplicationDtoOut
```

| Class | Used for |
|---|---|
| `TopologyServiceInDto` | Services from a tool |
| `TopologyServiceCreateRequestDTO`, `TopologyServiceUpdateRequestDTO` | Services entered by hand |
| `TopologyServiceYAML` | Services from a file |
| `TopologyApplicationDtoIn` | Applications from all three |
| `TopologyServiceDtoOut`, `TopologyApplicationDtoOut` | Answers of the API |

## Diagram 4: TopologyProcessor

```mermaid
classDiagram
    class TopologyProcessor {
        +bool enabled
        +bool started
        +Thread thread
        +dict enabled_tenants
        +int process_interval
        +int look_back_window
        +get_instance()$ TopologyProcessor
        +start()
        +stop()
        -_start_processing()
        -_process_all_tenants()
        -_process_tenant(tenant_id)
        -_get_application_based_incident(tenant_id, application) Incident
        -_create_application_based_incident()
        -_update_application_based_incident()
    }
    class TenantConfiguration {
        +get_configuration(tenant_id, config_name)
    }
    class TopologiesService
    class Incident {
        <<table>>
        +string incident_type
        +UUID incident_application
    }
    class RulesEngine {
        +send_workflow_event()$
    }

    TopologyProcessor --> TenantConfiguration : which tenants
    TopologyProcessor ..> TopologiesService : services and applications
    TopologyProcessor ..> Incident : creates and updates
    TopologyProcessor ..> RulesEngine : announces changes
```

## Walkthrough

### TopologiesService

- **Each caller passes a session.** Methods that change services or dependencies close it at the end, even though the caller opened it. Methods for applications don't. Using the same session again after a change is therefore risky.
- **The tenant is checked in different ways** for services, applications and dependencies. See question 2 of the [sequence document](../sequence/map-services.md#open-questions).
- **Several parameters do less than their names suggest.** `provider_ids` and `environment` are never used, and of several `services` only one is looked up. See [Map services and applications](../sequence/map-services.md#walkthrough).
- `repository` is saved only by `update_application_by_id`. Both functions that create applications leave it out.
- `validate_non_manual_exists` answers "is one of these a pulled service of this tenant?".
- `get_all_topology_data` leaves out services without dependencies, unless `include_empty_deps` is set. Only the map request sets it. `TopologyProcessor` and the AI suggestions don't.
- **`process_topology` doesn't use this class for services.** It works with the tables directly, so the rules for deleting services exist twice.

### The tables

- `unique_together` in `TopologyService` has no effect, because it isn't something SQLModel knows. The same service can be saved several times.
- `updated_at` is set by the database.
- `source_provider_id` is `unknown` for services entered by hand.

### TopologyProcessor

Every 10 seconds, it goes through all tenants, and for each application looks at the last 1,000 alerts.

- **Every application gets the alerts of all mapped services.** `_process_tenant` checks whether one of the application's own services has an alert. If so, it hands on `services_to_alerts`, which holds the alerts of all services. In the test, "Shop" (`web`, `api`) and "Payments" (`pay`, `bank`) both ended up with the alerts of `web` and `pay`.
- **The status of the alerts isn't checked.** A resolved alert can also start an incident, see [question 4](../sequence/correlate-alerts.md#open-questions) of the sequence document.
- **Services without dependencies are ignored.** In the test, an application with one such service never got an incident, although the service had an alert.
- **A merged incident is still used.** Only deleted ones are skipped. In the test, an incident that had been merged into another stayed the application's incident, so later alerts go there and no new incident is raised.
- The incident of an application that is deleted stays, and isn't updated any more.
- `enabled_tenants` is read when Keep starts, and its values are never used: all tenants are checked, also those where it is off.
- `look_back_window`, `_topology_cache` and `_cache_lock` are never used. `_get_topology_based_incidents` and `_check_topology_for_incidents` have no callers.
- The type of `application` is given as `TopologyServiceApplication`, but it is a `TopologyApplicationDtoOut`.
- It uses `RulesEngine` only to announce changes, as described in the [rulesengine classes](rulesengine.md#topologyprocessor).

## Traceability

**Previous:** [Map services and applications](../sequence/map-services.md), [Correlate alerts](../sequence/correlate-alerts.md) · **Next:** [Low-level design](../lld/topologies.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [Pulling](../sequence/map-services.md#diagram-1-pulling-a-map-from-the-tools), [changing by hand](../sequence/map-services.md#diagram-2-changing-the-map-by-hand), [reading a file](../sequence/map-services.md#diagram-3-reading-a-map-from-a-file) | [`TopologiesService`](#diagram-1-topologiesservice-and-its-callers), [the map](#diagram-2-the-map), [what goes in and out](#diagram-3-what-goes-in-and-out) | [`topologies`](../lld/topologies.md) |
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [Incidents by application](../sequence/correlate-alerts.md#diagram-4-incidents-by-application) | [`TopologyProcessor`](#diagram-4-topologyprocessor) | [`topologies`](../lld/topologies.md) |

**Described elsewhere:** `process_topology` in [Classes: tasks](tasks.md#process_incident-and-process_topology), `BaseTopologyProvider` in [Classes: providers](providers.md), and `TenantConfiguration` in [Classes: rulesengine](rulesengine.md#diagram-3-incidents-by-application).

## Sources

| Element | Source |
|---|---|
| `TopologiesService` | `keep/topologies/topologies_service.py:115`, `:157`, `:209`, `:319`, `:448`, `:525`, `:573`, `:744` |
| Exceptions | `keep/topologies/topologies_service.py:31` |
| Tenant checks | `keep/topologies/topologies_service.py:102`, `:432`, `:442` |
| Leaving out services without dependencies | `keep/topologies/topologies_service.py:180`, `keep/topologies/topology_processor.py:250` |
| Closing the session | `keep/topologies/topologies_service.py:467` |
| Unused parameters | `keep/topologies/topologies_service.py:117`, `:132` |
| Saving `repository` | `keep/topologies/topologies_service.py:227`, `:283`, `:341` |
| Tables | `keep/api/models/db/topology.py:10`, `:28`, `:39`, `:85` |
| `unique_together` | `keep/api/models/db/topology.py:82` |
| Classes for the API | `keep/api/models/db/topology.py:116`, `:135`, `:158`, `:172`, `:194`, `:213`, `:255`, `:272`, `:294` |
| `TopologyProcessor` | `keep/topologies/topology_processor.py:29`, `:65`, `:133` |
| Alerts handed on | `keep/topologies/topology_processor.py:195`, `:203` |
| Finding the incident | `keep/topologies/topology_processor.py:239` |
| Tenants | `keep/topologies/topology_processor.py:49`, `:124` |
| Start | `keep/api/api.py:155` |
| `TenantConfiguration` | `keep/api/core/tenant_configuration.py:10` |
| Existing tests | `tests/test_topology.py`, for applications, import, and two parts of `TopologyProcessor` |

## Inferred

- **"Never used"** is based on searching for the names in `keep`, `ee`, `scripts` and `tests`.
- **"Using the same session again is risky"** follows from the code. No caller does this with a changed service today.

## Open questions

Questions 1 to 3 were tested by running the project's classes on a temporary SQLite database. More questions are in the documents for [the map](../sequence/map-services.md#open-questions) and for [correlation](../sequence/correlate-alerts.md#open-questions).

1. **Should an application's incident contain only its own alerts?** (UC-09, UC-12) See [TopologyProcessor](#topologyprocessor). This confirms [question 3 of the use cases](../00-business-use-cases.md#open-questions). It also affects when an incident is resolved, because it waits for alerts that have nothing to do with it.
2. **Should services without dependencies count?** (UC-09, UC-12) An application made of independent services never gets an incident, and nothing says so.
3. **Should a merged incident be replaced by a new one?** (UC-09, UC-11) Today, later alerts are added to the merged one, where people are unlikely to look.
4. **Should `process_topology` use `TopologiesService`?** (UC-12) Then the rules for deleting services and their links to applications would be in one place. This is a design choice.
