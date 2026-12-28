# Keep object model

> Reverse engineered from commit `40087df1` on 2026-12-26. Checked again against commit `b917c2dd` on 2026-12-27.

## Summary

This document describes the things Keep works with, such as alerts, incidents and workflows, how they relate, and which states they pass through. The two central concepts are the alert, identified by its fingerprint, and the incident, which groups alerts. Most concepts exist in the code in two or three forms: a table class for storage, a DTO (data transfer object) for the API and processing, and sometimes a runtime class. The forms often share a name, and converting between them can lose information. States are plain values: the code defines the possible statuses but doesn't restrict which one can follow another.

## Diagram 1: Main concepts

```mermaid
classDiagram
    direction LR
    class LastAlert
    class AlertEnrichment
    class Incident
    class Rule
    class Workflow
    class WorkflowExecution
    class Provider
    class TopologyService
    class TopologyApplication

    Provider "0..1" ..> "0..*" LastAlert : sends
    Provider "0..1" ..> "0..*" TopologyService : supplies
    LastAlert "0..1" ..> "0..1" AlertEnrichment : has details
    Incident "0..1" ..> "0..1" AlertEnrichment : has details
    Incident "0..*" o-- "0..*" LastAlert : groups
    Rule "0..1" --> "0..*" Incident : creates
    TopologyApplication "0..*" o-- "0..*" TopologyService : contains
    TopologyApplication "0..1" ..> "0..*" Incident : is affected by
    Workflow "1" --> "0..*" WorkflowExecution : runs as
    LastAlert ..> WorkflowExecution : triggers
    Incident ..> WorkflowExecution : triggers
    Workflow ..> Provider : uses
```

- In this diagram, **solid lines** are links the database enforces and **dashed lines** are matched by the code only. The [database model](03-database-model.md#links-the-database-doesnt-enforce) lists them.
- A hollow diamond means "groups": the grouped items exist on their own. A filled diamond, used later, means the part belongs to one owner. In the later diagrams, a dashed arrow means "uses" or "matched by the code".
- `LastAlert` stands for the alert as a user knows it: one entry per fingerprint, showing the newest event.

## Diagram 2: Alerts

```mermaid
classDiagram
    class Alert {
        +UUID id
        +string fingerprint
        +datetime timestamp
        +dict event
        +string alert_hash
    }
    class LastAlert {
        +string fingerprint
        +UUID alert_id
        +datetime first_timestamp
    }
    class AlertEnrichment {
        +string alert_fingerprint
        +dict enrichments
    }
    class AlertAudit {
        +string fingerprint
        +string user_id
        +string action
        +string description
    }
    class AlertDto {
        +string id
        +string event_id
        +string name
        +AlertStatus status
        +AlertSeverity severity
        +string lastReceived
        +string assignee
        +bool dismissed
        +string dismissUntil
        +list~string~ source
    }
    class AlertStatus {
        <<enumeration>>
        FIRING
        RESOLVED
        ACKNOWLEDGED
        SUPPRESSED
        PENDING
        MAINTENANCE
    }
    class AlertSeverity {
        <<enumeration>>
        CRITICAL
        HIGH
        WARNING
        INFO
        LOW
    }

    LastAlert "0..1" --> "1" Alert : newest event
    LastAlert "0..1" ..> "0..1" AlertEnrichment : has details
    LastAlert "0..1" ..> "0..*" AlertAudit : has history
    AlertDto ..> Alert : built from event
    AlertDto ..> AlertEnrichment : overridden by
    AlertDto --> AlertStatus
    AlertDto --> AlertSeverity
```

`AlertDto` accepts any extra field, so an alert can carry whatever its tool sends.

## Diagram 3: Rules applied to alerts

```mermaid
classDiagram
    class AlertDeduplicationRule {
        +list~string~ fingerprint_fields
        +list~string~ ignore_fields
        +bool full_deduplication
    }
    class ExtractionRule {
        +string condition
        +string attribute
        +string regex
        +bool pre
    }
    class MappingRule {
        +string type
        +list matchers
        +list rows
    }
    class MaintenanceWindowRule {
        +string cel_query
        +datetime start_time
        +datetime end_time
        +bool suppress
        +list ignore_statuses
    }
    class EnrichmentEvent {
        +string enrichment_type
        +string status
        +dict enriched_fields
    }

    AlertDeduplicationRule ..> AlertDto : detects repeats of
    ExtractionRule ..> AlertDto : extracts details from
    MappingRule ..> AlertDto : adds details to
    MappingRule ..> TopologyService : can read from
    MaintenanceWindowRule ..> AlertDto : silences
    ExtractionRule ..> EnrichmentEvent : is recorded as
    MappingRule ..> EnrichmentEvent : is recorded as
```

## Diagram 4: Incidents

```mermaid
classDiagram
    class Incident {
        +UUID id
        +int running_number
        +string status
        +int severity
        +string assignee
        +string incident_type
        +string resolve_on
        +bool is_candidate
        +bool is_visible
        +int alerts_count
    }
    class Rule {
        +string definition_cel
        +int timeframe
        +list grouping_criteria
        +int threshold
        +bool require_approve
        +string create_on
        +string resolve_on
    }
    class IncidentStatus {
        <<enumeration>>
        FIRING
        ACKNOWLEDGED
        RESOLVED
        MERGED
        DELETED
    }
    class IncidentType {
        <<enumeration>>
        MANUAL
        AI
        RULE
        TOPOLOGY
    }
    class ResolveOn {
        <<enumeration>>
        FIRST
        LAST
        ALL
        NEVER
    }
    class LastAlertToIncident {
        +string fingerprint
        +bool is_created_by_ai
        +datetime deleted_at
    }
    class CommentMention {
        +string mentioned_user_id
    }
    class AISuggestion {
        +string suggestion_input_hash
        +dict suggestion_content
    }
    class AIFeedback {
        +int rating
    }

    Rule "0..1" --> "0..*" Incident : creates
    Incident "0..1" --> "0..*" Incident : repeated by
    Incident "0..1" --> "0..*" Incident : absorbs merged
    Incident "1" *-- "0..*" LastAlertToIncident : groups alerts through
    LastAlertToIncident "0..*" --> "1" LastAlert
    Incident "0..1" ..> "0..*" AlertAudit : has history
    AlertAudit "1" *-- "0..*" CommentMention : mentions
    Incident ..> IncidentStatus
    Incident ..> IncidentType
    Incident ..> ResolveOn
    AISuggestion "1" --> "0..*" AIFeedback : is rated by
```

`Incident` stores status, type and resolve rule as plain text, and severity as a number from 1 (low) to 5 (critical). The enumerations list the values the code uses.

## Diagram 5: Workflows

This shows the runtime classes, which exist only while a workflow is loaded.

```mermaid
classDiagram
    class Workflow {
        +string workflow_id
        +int workflow_revision
        +list~dict~ workflow_triggers
        +list~Step~ workflow_steps
        +list~Step~ workflow_actions
        +Step on_failure
        +WorkflowStrategy workflow_strategy
        +run_steps()
        +run_actions()
    }
    class Step {
        +string step_id
        +StepType step_type
        +dict provider_parameters
        +list conditions
        +run()
    }
    class StepType {
        <<enumeration>>
        STEP
        ACTION
    }
    class WorkflowStrategy {
        <<enumeration>>
        NONPARALLEL
        NONPARALLEL_WITH_RETRY
        PARALLEL
    }
    class ContextManager {
        +string tenant_id
        +string workflow_execution_id
        +dict steps_context
    }
    class BaseProvider {
        +query()
        +notify()
    }
    class WorkflowExecution {
        +string id
        +string status
        +string triggered_by
        +int workflow_revision
        +dict results
    }
    class WorkflowVersion {
        +int revision
        +string workflow_raw
        +bool is_current
    }

    Workflow "1" *-- "0..*" Step : steps and actions
    Workflow --> ContextManager : keeps run data in
    Workflow --> WorkflowStrategy
    Step --> StepType
    Step --> BaseProvider : calls
    Step --> ContextManager : reads and writes
    Workflow "1" --> "0..*" WorkflowExecution : runs as
    Workflow "1" --> "0..*" WorkflowVersion : is saved as
```

A step reads data with `query`, and an action changes something with `notify`. Both are the same class, `Step`.

## Diagram 6: Providers and service topology

```mermaid
classDiagram
    class BaseProvider {
        <<abstract>>
        +query()
        +notify()
        +get_alerts()
        +format_alert()
    }
    class BaseTopologyProvider {
        +pull_topology()
    }
    class BaseIncidentProvider {
        +get_incidents()
        +format_incident()
    }
    class Provider {
        +string id
        +string type
        +bool consumer
        +bool pulling_enabled
        +bool provisioned
    }
    class TopologyService {
        +string service
        +string display_name
        +string environment
        +bool is_manual
    }
    class TopologyServiceDependency {
        +string protocol
    }
    class TopologyApplication {
        +string name
        +string description
    }

    BaseProvider <|-- BaseTopologyProvider
    BaseProvider <|-- BaseIncidentProvider
    Provider ..> BaseProvider : is run by a subclass of
    BaseProvider ..> AlertDto : produces
    BaseIncidentProvider ..> IncidentDto : produces
    BaseTopologyProvider ..> TopologyService : supplies data for
    TopologyService "1" *-- "0..*" TopologyServiceDependency : depends through
    TopologyServiceDependency "0..*" --> "1" TopologyService : on
    TopologyApplication "0..*" o-- "0..*" TopologyService : contains
```

`Provider` is one connected tool and its settings. The `BaseProvider` subclass holds the code that talks to that kind of tool.

## Diagram 7: Access and saved views

```mermaid
classDiagram
    class AuthenticatedEntity {
        +string tenant_id
        +string email
        +string api_key_name
        +string role
    }
    class User {
        +string username
        +string role
    }
    class TenantApiKey {
        +string reference_id
        +string role
        +bool is_deleted
    }
    class Role {
        +has_scopes()
    }
    class Preset {
        +string name
        +list options
        +bool is_private
        +bool is_noisy
    }
    class Tag {
        +string name
    }
    class Dashboard {
        +string dashboard_name
        +dict dashboard_config
    }
    class Facet {
        +string entity_type
        +string property_path
    }
    class Tenant {
        +string id
        +dict configuration
    }

    AuthenticatedEntity ..> User : can represent
    AuthenticatedEntity ..> TenantApiKey : can represent
    AuthenticatedEntity ..> Role : is allowed by
    Tenant "1" --> "0..*" TenantApiKey : has
    Tenant "1" ..> "0..*" User : has
    Tenant "1" --> "0..*" Preset : has
    Tenant "1" --> "0..*" Dashboard : has
    Tenant "1" --> "0..*" Facet : has
    Preset "0..*" o-- "0..*" Tag : is labelled with
```

`AuthenticatedEntity` is whoever is making the current request. It exists only for that request.

## One concept, several forms

### Names used more than once

| Name | Table class | API or processing class | Runtime class |
|---|---|---|---|
| Alert | `Alert`, `LastAlert` | `AlertDto`, `AlertWithIncidentLinkMetadataDto` | None |
| Incident | `Incident` | `IncidentDtoIn` (from users), `IncidentDto` | None |
| Workflow | `Workflow` in `models/db/workflow.py` | `WorkflowDTO` | `Workflow` in `workflowmanager/workflow.py` |
| Provider | `Provider` in `models/db/provider.py` | `Provider` in `models/provider.py`, `ProviderDTO` | Subclass of `BaseProvider` |
| User | `User` in `models/db/user.py` | `User` in `models/user.py` | `AuthenticatedEntity` |
| Role | None | `Role` in `models/user.py` | `Role` in `identitymanager/rbac.py` |
| Correlation rule | `Rule` | `RuleCreateDto` | None |
| Service | `TopologyService` | `TopologyServiceInDto` (from providers), `TopologyServiceDtoOut` (to the API) | None |
| Saved view | `Preset` | `PresetDto` | None |
| Filter | `Facet` | `FacetDto` | None |
| History entry | `AlertAudit` | `AlertAuditDto` | None |

`WorkflowStore` and `Parser` work with both `Workflow` classes, so check the import when reading them. The frontend has its own TypeScript versions, such as `AlertDto` and `IncidentDto` in `keep-ui/entities`, which are kept in step by hand.

### How an alert changes form

```mermaid
flowchart LR
    raw["Message from a tool"]
    dto["AlertDto"]
    db["Alert<br/>event as JSON"]
    enr["AlertEnrichment"]
    out["AlertDto<br/>as shown to users"]
    es["Elasticsearch document"]

    raw -->|"format_alert"| dto
    dto -->|"dict, then sanitize_alert"| db
    db -->|"convert_db_alerts_to_dto_alerts"| out
    enr -->|"overrides event fields"| out
    out -->|"index_alert"| es
```

- **Enrichments win.** `convert_db_alerts_to_dto_alerts` copies the enrichments over the event before building the `AlertDto`. A status set by a user therefore hides the status reported by the tool.
- **Two IDs.** `AlertDto.id` comes from the tool or is generated. `AlertDto.event_id` is the `Alert.id` in the database.
- **Unknown values are replaced.** An unknown status becomes `firing`, and an unknown severity becomes `info`. Only a log message records this.
- **Alerts that can't be converted are left out.** The error is logged, and the user sees a shorter list.

### How an incident changes form

```mermaid
flowchart LR
    form["IncidentDtoIn<br/>from a user"]
    imported["IncidentDto<br/>from a provider"]
    ai["IncidentCandidate<br/>from AI"]
    aidto["IncidentDto<br/>shown for approval"]
    db["Incident"]
    out["IncidentDto<br/>as shown to users"]

    form -->|"create_incident_from_dto"| db
    imported -->|"to_db_incident"| db
    ai -->|"AISuggestionBl"| aidto
    aidto -->|"create_incident_from_dto"| db
    db -->|"from_db_incident"| out
```

- **Converting back loses information.** `to_db_incident` doesn't copy `tenant_id`, `incident_type`, `incident_application`, `resolve_on`, `rule_id` or `forced_severity`, so they return to their defaults.
- **AI details are dropped.** The confidence score and recommended actions aren't saved on the `Incident`. They remain only in `AISuggestion`.
- **Alerts are loaded at every use.** `IncidentDto.alerts` reads the database each time it is used, unless alerts were supplied. In a test, three uses caused three reads.
- **Missing application becomes text.** `from_db_incident` turns an empty `incident_application` into the word `"None"`.

### How a workflow changes form

`Workflow` (table) holds the YAML text. `WorkflowStore.get_workflow` passes it to `Parser`, which builds the runtime `Workflow` with its `Step` objects and providers. `WorkflowDTO` is built separately for the web app.

### How a provider changes form

`ProvidersFactory.get_installed_providers` copies the general description of the tool type and fills in the values from the `Provider` table. The credentials come from the secret store. When the credentials are asked for (`include_details`), an installed provider whose secret is missing is left out of the list, with only a warning in the log.

## States

In the state diagrams, arrows show the changes made by the code. They aren't restrictions: users and the API can set most statuses at any time.

### Alert

```mermaid
stateDiagram-v2
    [*] --> firing : tool reports a problem
    firing --> acknowledged : user takes ownership
    firing --> resolved : tool or user resolves
    firing --> suppressed : dismissed, or maintenance by default
    firing --> maintenance : maintenance with recovery on
    acknowledged --> resolved : tool or user resolves
    acknowledged --> firing : new event, if the change was temporary
    suppressed --> firing : dismissal ends, or new event if temporary
    maintenance --> firing : window ends
    resolved --> firing : tool reports it again, unless a user's change is permanent
```

- **The visible status has two sources:** the newest event, and any enrichment on top of it. Removing the enrichment brings back the status from the tool.
- **`pending`** ("no data") isn't shown. A tool can report it at any time.
- **An alert can start in any state.** For example, the first event may already be `resolved`.
- **Temporary changes** are stored with a `disposable_` copy. They are removed when the next event for the alert is saved. Resolving or acknowledging an incident changes its alerts this way.
- **Permanent changes** stay on top of every later event. The API makes a change permanent unless `dispose_on_new_alert` is set. An alert resolved this way stays `resolved`, even when its tool reports it as firing again.
- **Dismissal:** the API sets `suppressed` together with `dismissed`. When `dismissUntil` passes, `DismissalExpiryBl` turns off `dismissed` and removes the status, but only if the watcher runs. That needs `WATCHER=true` or ARQ workers. Otherwise the alert [stays `suppressed`](sequence/act-on-alerts.md#dismissal-with-an-end-date).
- **Maintenance windows** change the status only if `suppress` is on; otherwise the alert isn't saved at all. By default the event itself is saved as `suppressed`, so the alert stays that way until its next event after the window. With `MAINTENANCE_WINDOW_STRATEGY=recover_previous_status`, the earlier status is kept in `previous_status` and restored when the window ends. The diagram shows `firing`, but any status not ignored by the window can be affected.

### Incident

```mermaid
stateDiagram-v2
    [*] --> firing : created
    firing --> acknowledged : user
    firing --> resolved : user, or all required alerts resolved
    acknowledged --> resolved : user, or all required alerts resolved
    acknowledged --> firing : user
    resolved --> firing : user, or application alert returns
    firing --> merged : merged into another
    acknowledged --> merged : merged into another
    resolved --> merged : merged into another
    firing --> deleted : user
    acknowledged --> deleted : user
    resolved --> deleted : user
    deleted --> firing : imported again
    merged --> firing : imported again
    deleted --> resolved : user resolves its last open alert
```

| `resolve_on` | The incident resolves by itself when |
|---|---|
| `all_resolved` | Every alert in it is resolved. The default for incidents |
| `first_resolved` | The earliest alert is resolved |
| `last_resolved` | Meant to be when the latest alert is resolved. The code checks the alert that changed longest ago. See the [low-level design](lld/incident.md#open-questions) |
| `never` | It doesn't. The default for correlation rules |

- **When a user resolves an alert,** only `all_resolved` is checked. The other two are checked when a new event arrives.
- **Rule incidents don't reopen by themselves.** If the incident is resolved, merged or deleted, or its newest alert is older than the rule's `timeframe`, the next firing alert creates a new incident, linked through `same_incident_in_the_past_id`.
- **Application incidents can reopen.** `TopologyProcessor` sets a resolved incident back to `firing` when its alerts return. It counts suppressed alerts as resolved. This happens only with `all_resolved`, the default. A merged incident [stays the application's incident](class/topologies.md#topologyprocessor), so from reading the code it can also change from `merged` to `resolved`.
- **Deleted and merged incidents can come back.** Importing the incident again [sets it to the tool's status](sequence/import-incidents.md#what-an-import-does-to-work-done-in-keep), and resolving its last open alert sets it to `resolved` (open question 2).
- **`end_time`** is set when a user resolves the incident, not when it resolves by itself.

Two more fields decide whether an incident is shown:

| `is_visible` | `is_candidate` | Meaning |
|---|---|---|
| Yes | No | A normal incident |
| No | No | A rule matched, but its conditions, such as `threshold`, aren't met yet |
| No | Yes | The rule needs approval (`require_approve`) |
| Yes | Yes | A suggestion from AI, before it is saved |

### Workflow run

```mermaid
stateDiagram-v2
    [*] --> in_progress : started
    in_progress --> success : all steps finished
    in_progress --> error : a step failed, or 2 hours passed
    in_progress --> providers_not_configured : a provider is missing
    in_progress --> timeout : scheduled run took over 1 hour
    success --> [*]
    error --> [*]
    providers_not_configured --> [*]
    timeout --> [*]
```

- The `WorkflowStatus` enumeration lists only `success`, `error` and `providers_not_configured`. `in_progress` and `timeout` are plain text in `db.py`.
- `timeout` applies only to scheduled runs, when the next run is due. A new run then takes over.
- `providers_not_configured` is recorded only for scheduled runs and repeated attempts. When an alert or incident triggers a workflow with a missing provider, [no run is recorded](sequence/run-workflows.md#failures).
- These limits only change the recorded status. Nothing was found that stops the run itself.

## Traceability

**Previous:** [Database model](03-database-model.md) · **Next:** Sequence diagrams: [connect a tool](sequence/connect-tools.md), [receive an alert](sequence/receive-alerts.md), [correlate alerts](sequence/correlate-alerts.md), [run workflows](sequence/run-workflows.md), [manage an incident](sequence/manage-incident.md), [monitor alerts](sequence/monitor-alerts.md), [control access](sequence/control-access.md), [suggest incidents](sequence/suggest-incidents.md), [report on performance](sequence/report-performance.md), [import incidents](sequence/import-incidents.md), [act on alerts](sequence/act-on-alerts.md), [map services](sequence/map-services.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-01](00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools) | [`provider`, `secret`](03-database-model.md#diagram-7-providers-and-secrets) | [`Provider`, `BaseProvider`](#diagram-6-providers-and-service-topology), [forms of a provider](#how-a-provider-changes-form) | [Connect a tool](sequence/connect-tools.md) |
| [UC-02](00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [`alert`, `lastalert`](03-database-model.md#diagram-2-alerts) | [`Alert`, `LastAlert`, `AlertDto`](#diagram-2-alerts), [forms of an alert](#how-an-alert-changes-form) | [Receive an alert](sequence/receive-alerts.md) |
| [UC-03](00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [`incident`, `lastalerttoincident`](03-database-model.md#diagram-4-incidents) | [`Incident`](#diagram-4-incidents), [`BaseIncidentProvider`](#diagram-6-providers-and-service-topology), [forms of an incident](#how-an-incident-changes-form) | [Import incidents](sequence/import-incidents.md) |
| [UC-04](00-business-use-cases.md#uc-04-remove-duplicate-alerts) | [`alertdeduplicationrule`](03-database-model.md#diagram-3-alert-processing-rules) | [`AlertDeduplicationRule`](#diagram-3-rules-applied-to-alerts) | [Receive an alert](sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), as one step |
| [UC-05](00-business-use-cases.md#uc-05-add-business-context-to-alerts) | [`mappingrule`, `extractionrule`, `enrichmentevent`](03-database-model.md#diagram-3-alert-processing-rules), [`alertenrichment`](03-database-model.md#diagram-2-alerts) | [`MappingRule`, `ExtractionRule`, `EnrichmentEvent`](#diagram-3-rules-applied-to-alerts), [`AlertEnrichment`](#diagram-2-alerts) | [Receive an alert](sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), as one step |
| [UC-06](00-business-use-cases.md#uc-06-silence-alerts-during-planned-maintenance) | [`maintenancewindowrule`](03-database-model.md#diagram-3-alert-processing-rules) | [`MaintenanceWindowRule`](#diagram-3-rules-applied-to-alerts), [alert states](#alert) | [Receive an alert](sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), as one step |
| [UC-07](00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [`lastalert`, `alertenrichment`](03-database-model.md#diagram-2-alerts), [`preset`, `tag`, `facet`](03-database-model.md#diagram-8-tenants-access-and-saved-views) | [`LastAlert`, `AlertDto`](#diagram-2-alerts), [`Preset`, `Tag`, `Facet`](#diagram-7-access-and-saved-views) | [Monitor alerts](sequence/monitor-alerts.md) |
| [UC-08](00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [`alertenrichment`, `alertaudit`](03-database-model.md#diagram-2-alerts) | [`AlertEnrichment`, `AlertAudit`](#diagram-2-alerts), [alert states](#alert) | [Act on alerts](sequence/act-on-alerts.md) |
| [UC-09](00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`rule`, `incident`, `lastalerttoincident`](03-database-model.md#diagram-4-incidents) | [`Rule`, `Incident`, `LastAlertToIncident`](#diagram-4-incidents), [incident states](#incident) | [Correlate alerts](sequence/correlate-alerts.md); [Receive an alert](sequence/receive-alerts.md#diagram-3-after-the-alert-is-saved), as one step |
| [UC-10](00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [`aisuggestion`, `aifeedback`](03-database-model.md#diagram-4-incidents) | [`AISuggestion`, `AIFeedback`](#diagram-4-incidents), [forms of an incident](#how-an-incident-changes-form) | [Suggest incidents](sequence/suggest-incidents.md) |
| [UC-11](00-business-use-cases.md#uc-11-manage-an-incident-to-resolution) | [`incident`, `commentmention`](03-database-model.md#diagram-4-incidents), [`alertaudit`](03-database-model.md#diagram-2-alerts) | [`Incident`, `CommentMention`](#diagram-4-incidents), [incident states](#incident) | [Manage an incident](sequence/manage-incident.md) |
| [UC-12](00-business-use-cases.md#uc-12-map-services-and-applications) | [`topologyservice`, `topologyservicedependency`, `topologyapplication`](03-database-model.md#diagram-6-service-topology) | [`TopologyService`, `TopologyServiceDependency`, `TopologyApplication`](#diagram-6-providers-and-service-topology) | [Map services](sequence/map-services.md), [Correlate alerts](sequence/correlate-alerts.md#diagram-4-incidents-by-application), as one step |
| [UC-13](00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`workflow`, `workflowversion`, `workflowexecution`](03-database-model.md#diagram-5-workflows) | [`Workflow`, `Step`, `WorkflowExecution`](#diagram-5-workflows), [workflow run states](#workflow-run) | [Run workflows](sequence/run-workflows.md); [Receive an alert](sequence/receive-alerts.md#diagram-3-after-the-alert-is-saved), as one step; [Correlate alerts](sequence/correlate-alerts.md#diagram-1-checking-an-alert-against-the-rules), as one step; [Manage an incident](sequence/manage-incident.md#diagram-2-changing-the-status), as one step |
| [UC-14](00-business-use-cases.md#uc-14-run-a-workflow-on-demand) | [`workflow`, `workflowexecution`](03-database-model.md#diagram-5-workflows) | [`Workflow`, `WorkflowExecution`](#diagram-5-workflows), [workflow run states](#workflow-run) | [Run workflows](sequence/run-workflows.md#diagram-3-running-one-workflow), as one step |
| [UC-15](00-business-use-cases.md#uc-15-report-on-operational-performance) | [`dashboard`](03-database-model.md#diagram-8-tenants-access-and-saved-views), [`incident`](03-database-model.md#diagram-4-incidents) | [`Dashboard`](#diagram-7-access-and-saved-views), [incident states](#incident) | [Report on performance](sequence/report-performance.md) |
| [UC-16](00-business-use-cases.md#uc-16-control-who-can-access-keep) | [`tenant`, `tenantapikey`, `user`](03-database-model.md#diagram-8-tenants-access-and-saved-views) | [`Tenant`, `TenantApiKey`, `User`, `AuthenticatedEntity`, `Role`](#diagram-7-access-and-saved-views) | [Control access](sequence/control-access.md) |

**Tables without a concept here:** these support the concepts above and add no behaviour of their own.

- **Logs, statistics and technical data:** `alertraw`, `alertfield`, `alertdeduplicationevent`, `enrichmentlog`, `workflowexecutionlog`, `providerexecutionlog`, `providerimage`, `secret`, `system`.
- **Links drawn as lines:** `presettaglink`, `topologyserviceapplication`, `workflowtoalertexecution`, `workflowtoincidentexecution`.
- **Reusable workflow parts:** `action`, which `Parser` merges into a `Step`.
- **Outside the use cases:** `externalaiconfigandmetadata`, and the [tables that appear unused](03-database-model.md#tables-that-appear-unused).

## Sources

| Element | Source |
|---|---|
| `AlertDto`, statuses, severities, default values | `keep/api/models/alert.py:40`, `:48`, `:75`, `:250` |
| Alert table classes | `keep/api/models/db/alert.py:43`, `:107`, `:179`, `:312` |
| `AlertDto` to `Alert` | `keep/api/tasks/process_event_task.py:249` |
| `Alert` and enrichments to `AlertDto` | `keep/api/utils/enrichment_helpers.py:183` |
| Elasticsearch document | `keep/api/core/elastic.py:203` |
| Temporary enrichments added and removed | `keep/api/bl/enrichments_bl.py:784`, `:882` |
| Dismissing an alert | `keep/api/routes/alerts.py:1057`, `keep/api/bl/dismissal_expiry_bl.py:168` |
| Maintenance status and recovery | `keep/api/bl/maintenance_windows_bl.py:107`, `:155`, `keep/api/core/db.py:6108`, `keep/api/consts.py:31` |
| Mapping from the service map | `keep/api/bl/enrichments_bl.py:429` |
| `Incident`, its types and statuses | `keep/api/models/db/incident.py:31`, `:51`, `:78` |
| `IncidentDto`, its alerts and its conversions | `keep/api/models/incident.py:63`, `:140`, `:174`, `:228` |
| Creating incidents from DTOs | `keep/api/core/db.py:4172` |
| AI suggestions to `IncidentDto` | `keep/api/bl/ai_suggestion_bl.py:468` |
| Changing status, automatic resolution | `keep/api/bl/incidents_bl.py:432`, `:478` |
| Resolution after a user resolves an alert | `keep/api/bl/enrichments_bl.py:1003`, `keep/api/routes/alerts.py:1016` |
| Expired incidents and new ones from a rule | `keep/api/core/db.py:2496`, `:2532`, `keep/rulesengine/rulesengine.py:249` |
| Incident becomes visible | `keep/rulesengine/rulesengine.py:140` |
| Deleted incidents imported again | `keep/api/tasks/process_incident_task.py:54`, `keep/api/core/db.py:4241` |
| Merging and deleting | `keep/api/core/db.py:4930`, `:4304` |
| Application incidents | `keep/topologies/topology_processor.py:263`, `:342` |
| `Rule`, `ResolveOn` | `keep/api/models/db/rule.py:12`, `:37`, `keep/api/models/rule.py:6` |
| Runtime `Workflow`, `WorkflowStrategy` | `keep/workflowmanager/workflow.py:13`, `:22` |
| `Step` | `keep/step/step.py:14`, `:19` |
| YAML to `Workflow` | `keep/workflowmanager/workflowstore.py:152`, `keep/parser/parser.py:146` |
| `WorkflowDTO` | `keep/api/models/workflow.py:25` |
| Workflow run states and limits | `keep/workflowmanager/workflowscheduler.py:41`, `:151`, `:374`, `:454`, `keep/api/core/db.py:110`, `:229`, `:418` |
| Provider base classes | `keep/providers/base/base_provider.py:47`, `:928`, `:933` |
| Provider forms | `keep/api/models/provider.py:14`, `keep/providers/providers_factory.py:479` |
| Topology classes | `keep/api/models/db/topology.py:28`, `:39`, `:85`, `:135`, `:213` |
| `AuthenticatedEntity`, `Role` | `keep/identitymanager/authenticatedentity.py:8`, `keep/identitymanager/rbac.py:28` |
| Saved views, filters, dashboards | `keep/api/models/db/preset.py:42`, `facet.py:15`, `dashboard.py:9` |

## Inferred

- **"Concept" is a term of this document.** The code has no separate domain layer; table classes and DTOs are used directly in the business logic.
- **The meaning of the `is_visible` and `is_candidate` combinations** comes from how the fields are set and filtered.
- **State arrows** combine changes made by the code with typical user actions. The API doesn't check the previous status.
- **Dashed lines** follow the conventions in the [database model](03-database-model.md#links-the-database-doesnt-enforce).

## Open questions

Question 1 was partly tested by running the code, and question 2 was tested on a temporary SQLite database. The rest come from reading the code. Answered questions keep their number, because other documents refer to them.

1. **Can incidents that need approval ever be approved?** (UC-09) Three problems were found:
   - They are saved with `is_visible` off, and the incident list hides those unless a filter mentions `is_visible` (`keep/api/core/incidents.py:297`). The web app's request for suggestions doesn't mention it.
   - Confirming one should always fail. `keep/api/core/db.py:5047` uses `joinedload(Incident.alerts)`, but `alerts` is a plain Python property. Building that query with the project's library versions raised `ArgumentError`.
   - Even without that error, confirming sets `is_visible` but leaves `is_candidate` on.
2. **Answered: can a deleted incident come back?** (UC-11) Yes, in the test it became `resolved`. Deleting an incident keeps its alert links. When a user then resolves the last open alert, `check_incident_resolution` sets every linked incident with `all_resolved` to `resolved`, without checking whether it was deleted (`keep/api/bl/enrichments_bl.py:1003`).
3. **Should incidents that resolve by themselves have an end time?** (UC-15) Without `end_time`, they are left out of the average time to resolve (`keep/api/bl/incident_reports.py:231`), so the report covers only incidents resolved by hand or imported with an end time.
4. **Do `first_resolved` and `last_resolved` work on PostgreSQL?** (UC-09) The query uses `HAVING max(timestamp)` without a comparison (`keep/api/core/db.py:5566`). PostgreSQL accepts only true-or-false conditions there.
5. **Should status changes be restricted?** Today a merged or deleted incident can be set back to `firing` through the API.
6. **Should an empty `incident_application` be sent as the text `"None"`?** API users may mistake it for a real value (`keep/api/models/incident.py:212`).
