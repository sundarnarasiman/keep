# Keep database model

> Reverse engineered from commit `80c47d8f` on 2026-12-26. Checked again against commit `3fe67ec2` on 2026-12-27.

## Summary

Keep stores its data in one relational database, which can be SQLite, MySQL or PostgreSQL. The code defines 47 tables. Most of them belong to a tenant through `tenant_id`, and most of the others through the row they link to. The centre of the model is the alert: `alert` keeps every event received, `lastalert` points to the newest event for each fingerprint, and `lastalerttoincident` links those to incidents. Many important links, such as an alert's provider or an incident's extra details, exist only by matching values in code. The database doesn't check those links, so they can point to rows that no longer exist.

## How to read the diagrams

- **Solid line:** a foreign key declared in the database.
- **Dashed line:** a link that exists only by convention. The code matches the values, and the database doesn't enforce it.
- Table names are the real names in the database. The table classes use the same words in CamelCase, such as `LastAlertToIncident` for `lastalerttoincident`.
- Only important columns are shown. `tenant_id` appears only where it is part of a key; the [table list](#all-tables) shows which tables have it.
- A table drawn without columns is described in another diagram.

## Diagram 1: How the areas connect

One main table stands for each area.

```mermaid
erDiagram
    provider |o..o{ alert : "sends"
    provider |o..o{ topologyservice : "supplies"
    alert ||--o| lastalert : "is newest for fingerprint"
    lastalert ||--o{ lastalerttoincident : "is grouped by"
    incident ||--o{ lastalerttoincident : "groups"
    rule |o--o{ incident : "creates"
    topologyapplication |o..o{ incident : "is affected by"
    workflow ||--o{ workflowexecution : "runs as"
    lastalert |o..o{ workflowtoalertexecution : "triggers"
    incident |o..o{ workflowtoincidentexecution : "triggers"
    workflowexecution ||--o{ workflowtoalertexecution : "records"
    workflowexecution ||--o{ workflowtoincidentexecution : "records"
```

## Diagram 2: Alerts

```mermaid
erDiagram
    alert {
        uuid id PK
        datetime timestamp
        string provider_type
        string provider_id "matches provider.id"
        json event "full alert"
        string fingerprint "identity across events"
        string alert_hash "used to find duplicates"
    }
    lastalert {
        string tenant_id PK, FK
        string fingerprint PK
        uuid alert_id FK
        datetime timestamp
        datetime first_timestamp
        string alert_hash
    }
    alertenrichment {
        uuid id PK
        string alert_fingerprint "fingerprint, incident id or alert id"
        json enrichments
        datetime timestamp
    }
    alertaudit {
        uuid id PK
        string fingerprint "fingerprint or incident id"
        string user_id
        string action
        text description
        datetime timestamp
    }
    alertraw {
        uuid id PK
        json raw_alert
        boolean error
        string error_message
        boolean dismissed
    }
    alertfield {
        uuid id PK
        string field_name
        string provider_id
        string provider_type
    }

    alert ||--o| lastalert : "is newest for fingerprint"
    lastalert |o..o| alertenrichment : "has details"
    alert |o..o| alertenrichment : "has details for one event"
    lastalert |o..o{ alertaudit : "has history"
```

`alertraw` and `alertfield` link to no other table except `tenant`.

## Diagram 3: Alert processing rules

```mermaid
erDiagram
    alertdeduplicationrule {
        uuid id PK
        string provider_id "empty for default rules"
        string provider_type
        json fingerprint_fields
        json ignore_fields
        boolean full_deduplication
        boolean enabled
    }
    alertdeduplicationevent {
        uuid id PK
        uuid deduplication_rule_id "may be a generated id"
        string deduplication_type "full, partial or none"
        string provider_id
        datetime date_hour
    }
    mappingrule {
        int id PK
        string type "csv or topology"
        json matchers
        json rows
        int priority
        boolean disabled
    }
    extractionrule {
        int id PK
        string attribute
        string regex
        string condition "CEL"
        boolean pre "run before formatting"
        int priority
    }
    enrichmentevent {
        uuid id PK
        string enrichment_type "mapping or extraction"
        int rule_id
        uuid alert_id
        string status
        json enriched_fields
    }
    enrichmentlog {
        uuid id PK
        uuid enrichment_event_id FK
        text message
    }
    maintenancewindowrule {
        int id PK
        string cel_query
        datetime start_time
        datetime end_time
        boolean suppress
        json ignore_statuses
    }
    alert {
        uuid id PK
    }

    alertdeduplicationrule |o..o{ alertdeduplicationevent : "is counted in"
    mappingrule |o..o{ enrichmentevent : "is recorded in"
    extractionrule |o..o{ enrichmentevent : "is recorded in"
    alert |o..o{ enrichmentevent : "was enriched by"
    enrichmentevent ||--o{ enrichmentlog : "has"
```

## Diagram 4: Incidents

```mermaid
erDiagram
    incident {
        uuid id PK
        int running_number "unique per tenant"
        string status
        int severity
        string assignee
        string incident_type "manual, ai, rule or topology"
        uuid rule_id FK
        text rule_fingerprint "group within the rule"
        uuid incident_application "matches topologyapplication.id"
        uuid same_incident_in_the_past_id FK
        uuid merged_into_incident_id FK
        int alerts_count "cached"
    }
    lastalerttoincident {
        string tenant_id PK, FK
        string fingerprint PK, FK
        uuid incident_id PK, FK
        datetime deleted_at PK "year 1000 means active"
        boolean is_created_by_ai
    }
    rule {
        uuid id PK
        string definition_cel
        int timeframe
        json grouping_criteria
        string create_on
        string resolve_on
        int threshold
        boolean is_deleted
    }
    commentmention {
        uuid id PK
        uuid comment_id FK
        string mentioned_user_id "email address"
    }
    aisuggestion {
        uuid id PK
        string suggestion_type
        string suggestion_input_hash
        json suggestion_content
    }
    aifeedback {
        uuid id PK
        uuid suggestion_id FK
        int rating
    }

    rule |o--o{ incident : "creates"
    incident |o--o{ incident : "is repeated by"
    incident |o--o{ incident : "absorbs merged"
    incident ||--o{ lastalerttoincident : "groups"
    lastalert ||--o{ lastalerttoincident : "is grouped by"
    incident |o..o| alertenrichment : "has details"
    incident |o..o{ alertaudit : "has history"
    alertaudit ||--o{ commentmention : "mentions"
    aisuggestion ||--o{ aifeedback : "is rated by"
```

## Diagram 5: Workflows

```mermaid
erDiagram
    workflow {
        string id PK
        text name
        text workflow_raw "current YAML"
        int revision
        int interval "seconds"
        boolean is_disabled
        boolean is_deleted
        boolean is_test
    }
    workflowversion {
        string workflow_id PK, FK
        int revision PK
        text workflow_raw
        boolean is_valid
        boolean is_current
    }
    workflowexecution {
        string id PK
        string workflow_id FK
        int workflow_revision
        datetime started
        text status
        text triggered_by
        int execution_number
        int is_running
        int timeslot "2-minute period"
        json results
    }
    workflowexecutionlog {
        int id PK
        string workflow_execution_id FK
        text message
        json context
    }
    workflowtoalertexecution {
        int id PK
        string workflow_execution_id FK
        string alert_fingerprint
        string event_id
    }
    workflowtoincidentexecution {
        int id PK
        string workflow_execution_id FK
        string incident_id
    }
    action {
        string id PK
        string use
        string name
        text action_raw
    }

    workflow ||--o{ workflowversion : "has"
    workflow ||--o{ workflowexecution : "runs as"
    workflowversion |o..o{ workflowexecution : "was run by"
    workflowexecution ||--o{ workflowexecutionlog : "writes"
    workflowexecution ||--o{ workflowtoalertexecution : "was triggered by"
    workflowexecution ||--o{ workflowtoincidentexecution : "was triggered by"
    lastalert |o..o{ workflowtoalertexecution : "triggers"
    incident |o..o{ workflowtoincidentexecution : "triggers"
```

`action` links to no other table except `tenant`. Workflows refer to actions in their YAML.

## Diagram 6: Service topology

```mermaid
erDiagram
    topologyservice {
        int id PK
        string service
        string display_name
        string environment
        string source_provider_id "matches provider.id"
        boolean is_manual
    }
    topologyservicedependency {
        int id PK
        int service_id FK
        int depends_on_service_id FK
        string protocol
    }
    topologyapplication {
        uuid id PK
        string name
        string description
    }
    topologyserviceapplication {
        int service_id PK, FK
        uuid application_id PK, FK
    }

    topologyservice |o--o{ topologyservicedependency : "depends through"
    topologyservice |o--o{ topologyservicedependency : "is needed through"
    topologyservice ||--o{ topologyserviceapplication : "belongs through"
    topologyapplication ||--o{ topologyserviceapplication : "contains through"
    topologyapplication |o..o{ incident : "is affected by"
    provider |o..o{ topologyservice : "supplies"
```

## Diagram 7: Providers and secrets

```mermaid
erDiagram
    provider {
        string id PK
        string name
        string type
        string configuration_key "name of the secret"
        json validatedScopes
        boolean consumer
        boolean pulling_enabled
        datetime last_pull_time
        boolean provisioned
    }
    providerexecutionlog {
        string id PK
        string provider_id FK
        string log_level
        text log_message
        string execution_id
    }
    providerimage {
        string id PK
        string image_name
        blob image_blob
    }
    secret {
        string key PK
        string value
    }

    provider |o--o{ providerexecutionlog : "writes"
    provider |o..o| secret : "is configured by"
    provider |o..o{ alert : "sends"
    provider |o..o{ alertdeduplicationrule : "is covered by"
```

`secret` is used only when the database is chosen as the secret store. It has no `tenant_id`: the tenant is part of the key.

## Diagram 8: Tenants, access and saved views

```mermaid
erDiagram
    tenant {
        string id PK
        string name
        json configuration
    }
    tenantapikey {
        string key_hash PK
        string tenant_id FK
        string reference_id
        string role
        boolean is_system
        boolean is_deleted
    }
    tenantinstallation {
        uuid id PK
        string tenant_id FK
        string bot_id
    }
    user {
        int id PK
        string tenant_id
        string username
        string password_hash
        string role
    }
    preset {
        uuid id PK
        string name
        json options "filter and columns"
        boolean is_private
        boolean is_noisy
    }
    tag {
        string id PK
        string name
    }
    presettaglink {
        string tenant_id PK, FK
        uuid preset_id PK, FK
        string tag_id PK, FK
    }
    dashboard {
        string id PK
        string dashboard_name
        json dashboard_config
    }
    facet {
        uuid id PK
        string entity_type
        string property_path
    }

    tenant ||--o{ tenantapikey : "has"
    tenant ||--o{ tenantinstallation : "has"
    tenant ||..o{ user : "has"
    tenant ||--o{ preset : "has"
    tenant ||--o{ tag : "has"
    tenant ||--o{ dashboard : "has"
    tenant ||--o{ facet : "has"
    preset ||--o{ presettaglink : "is labelled through"
    tag ||--o{ presettaglink : "labels through"
```

## Walkthrough

### Alerts and their newest version

- `alert` gets a new row for each event. `set_last_alert` then creates or updates the `lastalert` row for that fingerprint, but only if the event is newer than the current one.
- Incidents link to the fingerprint in `lastalert`, not to a single event. An incident therefore always shows the newest state of its alerts.
- `alertraw` stores alerts that failed processing, with the error. It stores every alert only if `KEEP_STORE_RAW_ALERTS` is on (off by default).

### Links the database doesn't enforce

| From | To | Why it matters |
|---|---|---|
| `alertenrichment.alert_fingerprint` | An alert's fingerprint, an incident's `id`, or one alert event's `id` | One column holds three kinds of value. A comment in the code says the table should be renamed |
| `alertaudit.fingerprint` | An alert's fingerprint or an incident's `id` | Same pattern |
| `alert.provider_id` | `provider.id` | On purpose: alerts can come from tools that were never installed. Keep calls these "linked" providers |
| `alertdeduplicationevent.deduplication_rule_id` | `alertdeduplicationrule.id` | Default rules aren't stored, so their IDs are calculated from the provider |
| `enrichmentevent.rule_id` | `mappingrule.id` or `extractionrule.id` | `enrichment_type` says which one |
| `enrichmentevent.alert_id` | `alert.id` | |
| `incident.incident_application` | `topologyapplication.id` | Remains after the application is deleted |
| `workflowexecution.workflow_revision` | `workflowversion.revision` | |
| `workflowtoalertexecution.alert_fingerprint` | `lastalert.fingerprint` | |
| `workflowtoincidentexecution.incident_id` | `incident.id` | Text here, but a UUID in `incident` |
| `topologyservice.source_provider_id` | `provider.id` | Default is `unknown` |
| `provider.configuration_key` | Name in the secret store | `secret.key` only when the database is the secret store |
| `commentmention.mentioned_user_id`, `alertaudit.user_id` | A user's email or name | Users may exist only in an external login system |
| `user.tenant_id`, `externalaiconfigandmetadata.tenant_id` | `tenant.id` | The second looks accidental, see [Open questions](#open-questions) |

**On SQLite, declared foreign keys aren't enforced either.** SQLite checks them only when `PRAGMA foreign_keys` is turned on, and nothing in the code does that. Cascading deletes in the database don't run there for the same reason. In a test, removing a provider left its `providerexecutionlog` rows behind on SQLite, and removed them once the check was turned on.

### Deleting data

| How | Tables |
|---|---|
| Marked as deleted, row kept | `incident` (`status`), `rule`, `workflow` and `tenantapikey` (`is_deleted`), `lastalerttoincident` (`deleted_at`) |
| Row removed | `provider`, `mappingrule`, `extractionrule`, `maintenancewindowrule`, `alertdeduplicationrule`, `preset` and its `presettaglink` rows, `dashboard`, `facet`, `action`, `user`, `secret`, topology tables |

- `lastalerttoincident.deleted_at` is part of the primary key, and MySQL doesn't allow empty values there. The date 1000-01-01 therefore means "not deleted".
- No code was found that removes old rows from `alert`, `alertaudit`, `alertraw`, `alertdeduplicationevent`, `enrichmentevent`, `workflowexecution` or the log tables, so they keep growing. The same goes for `workflowversion`, `aisuggestion` and unused `tag` rows.

### Keeping values unique

- `incident.running_number` is the highest number for the tenant plus one. A unique index prevents two incidents from getting the same number.
- `workflowexecution` is unique on workflow, execution number, running state and a 2-minute `timeslot`. This stops several processes from starting the same run, but only within that period, see [preventing double runs](sequence/run-workflows.md#preventing-double-runs).

### Table classes compared with migrations

All 93 migrations were run on an empty SQLite database, and the result was compared with the table classes. Every class has its table and columns. These differences remain:

| Table | Table class says | Migrations create | Databases |
|---|---|---|---|
| `alertenrichment` | `alert_fingerprint` is unique on its own | Unique per tenant: `tenant_id`, `alert_fingerprint` | All |
| `facet` | Indexes on `tenant_id` and `entity_type` | No indexes | All |
| `dashboard` | `dashboard_config` is JSON | Text. Migration `bdf252fbc1be` changes it to JSON only on PostgreSQL and MySQL | SQLite only |
| `commentmention` | Plain foreign key to `tenant` | Foreign key with cascading delete | All |
| `providerexecutionlog` | Foreign key to `tenant`, and two indexes | Both lost when migration `0dafe96ea97f` rebuilds the table | SQLite only |

"All" comes from reading the migrations; only SQLite was run. Small differences in whether a column may be empty, and in constraint names, are left out.

Three tables are created by migrations but have no table class:

- `alertenrichment_before_tenant_fingerprint_constraint`: a copy of `alertenrichment` made during an upgrade and never removed. On upgraded systems it can hold old customer data.
- `group` and `alerttogroup`: replaced by incidents. The lines that would drop them are commented out.

Alembic also keeps its own `alembic_version` table.

## All tables

"Tenant" shows how the table is tied to a tenant: **FK** (foreign key), **column only** (no foreign key), or **none**. Primary keys are left out of the indexes. "Migrated" constraints are listed where they differ from the class.

### Alert tables

| Table | Purpose | Tenant | Unique | Indexes |
|---|---|---|---|---|
| `alert` | Every alert event received | FK | | `timestamp`; `fingerprint`; `fingerprint, timestamp`; `tenant_id, fingerprint, timestamp`; `tenant_id, timestamp, fingerprint`; `tenant_id, provider_id` |
| `lastalert` | Newest event for each fingerprint | FK | | `fingerprint`; `timestamp`; `first_timestamp`; `alert_hash`; `tenant_id, timestamp`; `tenant_id, first_timestamp`; `tenant_id, first_timestamp, alert_id, fingerprint` |
| `alertenrichment` | Details added to alerts and incidents | FK | `tenant_id, alert_fingerprint` (migrated) | |
| `alertaudit` | Activity history and comments | FK | | `tenant_id`; `fingerprint`; `timestamp`; `tenant_id, fingerprint` |
| `alertraw` | Failed alerts, and optionally all original alerts | FK | | `tenant_id`; `error`; `tenant_id, error`; `tenant_id, timestamp` |
| `alertfield` | Known alert field names, for filters | FK | `tenant_id, field_name` | `tenant_id` (twice); `field_name`; `provider_id`; `provider_type`; `tenant_id, field_name`; `provider_id, provider_type` |

### Processing rule tables

| Table | Purpose | Tenant | Unique | Indexes |
|---|---|---|---|---|
| `alertdeduplicationrule` | How to recognise repeated alerts | FK | | `name` |
| `alertdeduplicationevent` | Result of each duplicate check, for statistics | FK | | `tenant_id`; `provider_id`; `provider_type`; `provider_id, date_hour`; `provider_type, date_hour` |
| `mappingrule` | Adds details from a table or the service map | FK | | |
| `extractionrule` | Extracts details with a regular expression | FK | | |
| `enrichmentevent` | Result of running a mapping or extraction rule | FK | | `tenant_id`; `status`; `alert_id`; `rule_id`; `tenant_id, date_hour` |
| `enrichmentlog` | Log lines for an enrichment event | FK | | `tenant_id`; `enrichment_event_id`; `tenant_id, timestamp` |
| `maintenancewindowrule` | Planned maintenance periods | FK | | `tenant_id`; `tenant_id, end_time` |

### Incident tables

| Table | Purpose | Tenant | Unique | Indexes |
|---|---|---|---|---|
| `incident` | Incidents | FK | `tenant_id, running_number` | `status` |
| `lastalerttoincident` | Which alerts belong to which incident | FK | | `tenant_id, fingerprint, deleted_at`; `tenant_id, deleted_at, fingerprint` |
| `rule` | Correlation rules | FK | | |
| `commentmention` | People mentioned in incident comments | FK | `comment_id, mentioned_user_id` | `comment_id`; `mentioned_user_id`; `tenant_id` |
| `aisuggestion` | Incident suggestions from AI, reused for the same input | FK | | `tenant_id`; `user_id`; `suggestion_input_hash`; `suggestion_type` |
| `aifeedback` | Ratings of AI suggestions | none | | `suggestion_id`; `user_id` |
| `externalaiconfigandmetadata` | Settings for an external correlation service | column only | | |

### Workflow tables

| Table | Purpose | Tenant | Unique | Indexes |
|---|---|---|---|---|
| `workflow` | Workflow definitions | FK | | |
| `workflowversion` | Every saved version of a workflow | none | | |
| `workflowexecution` | Each run | FK | `workflow_id, execution_number, is_running, timeslot` | `started`; `status, started`; `workflow_id, workflow_revision`; and four that combine workflow, tenant and start time |
| `workflowexecutionlog` | Log lines for a run | none | | |
| `workflowtoalertexecution` | Alert that triggered a run, unless `KEEP_AUDIT_EVENTS_ENABLED` is off | none | `workflow_execution_id, alert_fingerprint` | |
| `workflowtoincidentexecution` | Incident that triggered a run, unless `KEEP_AUDIT_EVENTS_ENABLED` is off | none | `workflow_execution_id, incident_id` | |
| `action` | Reusable actions | FK | `tenant_id, name, use` | |

### Topology tables

| Table | Purpose | Tenant | Unique | Indexes |
|---|---|---|---|---|
| `topologyservice` | Services | FK | | |
| `topologyservicedependency` | Which service depends on which | none | | |
| `topologyapplication` | Business applications | FK | | |
| `topologyserviceapplication` | Services in each application | none | | |

### Provider and secret tables

| Table | Purpose | Tenant | Unique | Indexes |
|---|---|---|---|---|
| `provider` | Connected tools | FK | `tenant_id, name` | |
| `providerexecutionlog` | Provider logs, if `KEEP_STORE_PROVIDER_LOGS` is on | FK (column only on SQLite) | | `tenant_id, provider_id`; `timestamp` (not on SQLite) |
| `providerimage` | Custom provider icons | FK | | |
| `secret` | Credentials, if stored in the database | none | | |

### Access, view and system tables

| Table | Purpose | Tenant | Unique | Indexes |
|---|---|---|---|---|
| `tenant` | Tenants and their settings. `configuration` also records which correlation rules came from files | | | |
| `tenantapikey` | API keys, stored as hashes | FK | `tenant_id, reference_id` | |
| `user` | Users with Keep's own login. Users of OAuth2 Proxy, OIDC, OneLogin and Azure AD are also added here when they first sign in, by default | column only | `username` | |
| `preset` | Saved views | FK | `name`; `tenant_id, name` | `tenant_id`; `created_by` |
| `tag` | Labels for saved views | FK | `name` | |
| `presettaglink` | Labels on each saved view | FK | | |
| `dashboard` | Dashboards | FK | `tenant_id, dashboard_name` | `dashboard_name` |
| `facet` | Custom filters | FK | | None after migration |
| `system` | Installation-wide values, such as the usage statistics ID | none | | |

### Tables that appear unused

These have a table class, but no code outside the models and migrations was found that reads or writes them.

| Table | Likely origin | Tenant |
|---|---|---|
| `alerttoincident` | Older link between alerts and incidents, replaced by `lastalerttoincident` | FK |
| `pmimatrix` | Statistics for an earlier correlation method | FK |
| `tenantinstallation` | Installations of a chat bot | FK |

## Traceability

**Previous:** [High-level design](02-high-level-design.md) · **Next:** [Object model](04-object-model.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-01](00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools) | [`ProvidersService`, `secretmanager`](02-high-level-design.md#provider-integrations) | [`provider`, `providerexecutionlog`, `providerimage`, `secret`](#diagram-7-providers-and-secrets) | [`Provider`, `BaseProvider`](04-object-model.md#diagram-6-providers-and-service-topology), [forms of a provider](04-object-model.md#how-a-provider-changes-form) |
| [UC-02](00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [`api/tasks`](02-high-level-design.md#alert-processing) | [`alert`, `lastalert`, `alertraw`, `alertfield`](#diagram-2-alerts) | [`Alert`, `LastAlert`, `AlertDto`](04-object-model.md#diagram-2-alerts), [forms of an alert](04-object-model.md#how-an-alert-changes-form) |
| [UC-03](00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [`api/tasks`](02-high-level-design.md#alert-processing), [`IncidentBl`](02-high-level-design.md#incidents-and-correlation) | [`incident`, `lastalerttoincident`](#diagram-4-incidents) | [`Incident`](04-object-model.md#diagram-4-incidents), [`BaseIncidentProvider`](04-object-model.md#diagram-6-providers-and-service-topology), [forms of an incident](04-object-model.md#how-an-incident-changes-form) |
| [UC-04](00-business-use-cases.md#uc-04-remove-duplicate-alerts) | [`api/alert_deduplicator`](02-high-level-design.md#alert-processing) | [`alertdeduplicationrule`, `alertdeduplicationevent`](#diagram-3-alert-processing-rules), [`lastalert`](#diagram-2-alerts) | [`AlertDeduplicationRule`](04-object-model.md#diagram-3-rules-applied-to-alerts) |
| [UC-05](00-business-use-cases.md#uc-05-add-business-context-to-alerts) | [`EnrichmentsBl`](02-high-level-design.md#alert-processing) | [`mappingrule`, `extractionrule`, `enrichmentevent`, `enrichmentlog`](#diagram-3-alert-processing-rules), [`alertenrichment`](#diagram-2-alerts) | [`MappingRule`, `ExtractionRule`, `EnrichmentEvent`](04-object-model.md#diagram-3-rules-applied-to-alerts), [`AlertEnrichment`](04-object-model.md#diagram-2-alerts) |
| [UC-06](00-business-use-cases.md#uc-06-silence-alerts-during-planned-maintenance) | [`MaintenanceWindowsBl`](02-high-level-design.md#alert-processing) | [`maintenancewindowrule`](#diagram-3-alert-processing-rules), [`alertaudit`](#diagram-2-alerts) | [`MaintenanceWindowRule`](04-object-model.md#diagram-3-rules-applied-to-alerts), [alert states](04-object-model.md#alert) |
| [UC-07](00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [api/core lists, `searchengine`](02-high-level-design.md#search-and-queries) | [`lastalert`, `alert`, `alertenrichment`, `alertfield`](#diagram-2-alerts), [`preset`, `tag`, `presettaglink`, `facet`](#diagram-8-tenants-access-and-saved-views) | [`LastAlert`, `AlertDto`](04-object-model.md#diagram-2-alerts), [`Preset`, `Tag`, `Facet`](04-object-model.md#diagram-7-access-and-saved-views) |
| [UC-08](00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [`EnrichmentsBl`, `DismissalExpiryBl`](02-high-level-design.md#alert-processing) | [`alertenrichment`, `alertaudit`](#diagram-2-alerts) | [`AlertEnrichment`, `AlertAudit`](04-object-model.md#diagram-2-alerts), [alert states](04-object-model.md#alert) |
| [UC-09](00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`rulesengine`](02-high-level-design.md#incidents-and-correlation), [`TopologyProcessor`](02-high-level-design.md#service-topology) | [`rule`, `incident`, `lastalerttoincident`](#diagram-4-incidents) | [`Rule`, `Incident`, `LastAlertToIncident`](04-object-model.md#diagram-4-incidents), [incident states](04-object-model.md#incident) |
| [UC-10](00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [`AISuggestionBl`](02-high-level-design.md#incidents-and-correlation) | [`aisuggestion`, `aifeedback`, `incident`](#diagram-4-incidents) | [`AISuggestion`, `AIFeedback`](04-object-model.md#diagram-4-incidents), [forms of an incident](04-object-model.md#how-an-incident-changes-form) |
| [UC-11](00-business-use-cases.md#uc-11-manage-an-incident-to-resolution) | [`IncidentBl`](02-high-level-design.md#incidents-and-correlation) | [`incident`, `lastalerttoincident`, `commentmention`](#diagram-4-incidents), [`alertaudit`, `alertenrichment`](#diagram-2-alerts) | [`Incident`, `CommentMention`](04-object-model.md#diagram-4-incidents), [incident states](04-object-model.md#incident) |
| [UC-12](00-business-use-cases.md#uc-12-map-services-and-applications) | [`TopologiesService`](02-high-level-design.md#service-topology) | [`topologyservice`, `topologyservicedependency`, `topologyapplication`, `topologyserviceapplication`](#diagram-6-service-topology) | [`TopologyService`, `TopologyServiceDependency`, `TopologyApplication`](04-object-model.md#diagram-6-providers-and-service-topology) |
| [UC-13](00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`workflowmanager`](02-high-level-design.md#workflow-automation) | [`workflow`, `workflowversion`, `workflowexecution`, `workflowexecutionlog`, `workflowtoalertexecution`, `workflowtoincidentexecution`, `action`](#diagram-5-workflows) | [`Workflow`, `Step`, `WorkflowExecution`](04-object-model.md#diagram-5-workflows), [workflow run states](04-object-model.md#workflow-run) |
| [UC-14](00-business-use-cases.md#uc-14-run-a-workflow-on-demand) | [`workflowmanager`](02-high-level-design.md#workflow-automation) | [`workflow`, `workflowexecution`](#diagram-5-workflows) | [`Workflow`, `WorkflowExecution`](04-object-model.md#diagram-5-workflows), [workflow run states](04-object-model.md#workflow-run) |
| [UC-15](00-business-use-cases.md#uc-15-report-on-operational-performance) | [`IncidentReportsBl`, `dashboard.py`, `metrics.py`](02-high-level-design.md#reporting) | [`dashboard`](#diagram-8-tenants-access-and-saved-views), [`incident`](#diagram-4-incidents), [`workflowexecution`](#diagram-5-workflows) | [`Dashboard`](04-object-model.md#diagram-7-access-and-saved-views), [incident states](04-object-model.md#incident) |
| [UC-16](00-business-use-cases.md#uc-16-control-who-can-access-keep) | [`identitymanager`](02-high-level-design.md#identity-and-access) | [`tenant`, `tenantapikey`, `user`](#diagram-8-tenants-access-and-saved-views) | [`Tenant`, `TenantApiKey`, `User`, `AuthenticatedEntity`, `Role`](04-object-model.md#diagram-7-access-and-saved-views) |

**Supporting:** `tenant` (used by every use case) and `system`.

**Serving no use case:** the three [unused tables](#tables-that-appear-unused), and `externalaiconfigandmetadata`, which belongs to the external AI service left out of the use cases.

## Sources

| Element | Source |
|---|---|
| Alert tables, deduplication, history and mentions | `keep/api/models/db/alert.py:20` to `:361` |
| `alertenrichment` also used for incidents | `keep/api/models/db/alert.py:181`, `keep/api/core/db.py:5965` |
| Enrichment of one alert event | `keep/api/bl/enrichments_bl.py:714` |
| Incident history and mentions | `keep/api/routes/incidents.py:895` |
| Newest alert | `keep/api/core/db.py:5841` |
| Raw and failed alerts | `keep/api/tasks/process_event_task.py:64`, `:143`, `:863` |
| Default deduplication rule IDs | `keep/api/alert_deduplicator/alert_deduplicator.py:247` |
| Linked providers | `keep/api/core/db.py:3066` |
| Incidents and running number | `keep/api/models/db/incident.py:78`, `:188`, `:213`, `:233` |
| Link between alerts and incidents, and unlinking | `keep/api/core/db.py:4559`, `:4749` |
| "Not deleted" date | `keep/api/models/db/helpers.py:16` |
| Correlation rules | `keep/api/models/db/rule.py:37` |
| Rules from files recorded on the tenant | `keep/api/core/db.py:2304` |
| Mapping, extraction, enrichment events | `keep/api/models/db/mapping.py:9`, `extraction.py:10`, `enrichment_event.py:23` |
| Maintenance windows | `keep/api/models/db/maintenance_window.py:18` |
| Workflows, and what triggered a run | `keep/api/models/db/workflow.py:12`, `keep/api/core/db.py:239` |
| Topology | `keep/api/models/db/topology.py:10`, `keep/topologies/topology_processor.py:236` |
| Providers, logs and icons | `keep/api/models/db/provider.py:8`, `keep/api/logging.py:207`, `keep/api/models/db/provider_image.py:7` |
| Secrets | `keep/api/models/db/secret.py:5`, `keep/providers/providers_service.py:191` |
| Tenants, API keys, users | `keep/api/models/db/tenant.py:8`, `keep/api/models/db/user.py:9` |
| Users added when they sign in | `keep/identitymanager/identity_managers/oauth2proxy/oauth2proxy_authverifier.py:137`, `keep/identitymanager/identity_managers/oidc/oidc_authverifier.py:214`, `keep/identitymanager/identity_managers/onelogin/onelogin_authverifier.py:107`, `ee/identitymanager/identity_managers/azuread/azuread_authverifier.py:301` |
| Removing providers, secrets and filters | `keep/providers/providers_service.py:368`, `keep/secretmanager/dbsecretmanager.py:79`, `keep/api/core/facets.py:248` |
| `dashboard_config` changed to JSON | `keep/api/models/db/migrations/versions/2025-04-03-12-09_bdf252fbc1be.py:23` |
| Saved views, dashboards, filters | `keep/api/models/db/preset.py:22`, `dashboard.py:9`, `facet.py:15` |
| AI suggestions and external AI settings | `keep/api/models/db/ai_suggestion.py:15`, `ai_external.py:84` |
| Deleting incidents, rules and workflows | `keep/api/core/db.py:4304`, `:2474`, `:1087` |
| `alertenrichment` unique per tenant, and the leftover copy | `keep/api/models/db/migrations/versions/2025-03-11-16-54_16309df224d1.py`, `2025-03-24-14-26_2a6132b443ab.py` |
| `facet` created without indexes | `keep/api/models/db/migrations/versions/2025-01-08-19-20_8a4ec08f2d6b.py` |
| `providerexecutionlog` rebuilt on SQLite | `keep/api/models/db/migrations/versions/2025-04-04-21-48_0dafe96ea97f.py` |
| `group` and `alerttogroup` kept | `keep/api/models/db/migrations/versions/2024-08-14-18-30_87594ea6d308.py:53` |

## Inferred

- **The areas** (one per diagram) are a grouping made for this document. They mostly follow the model files.
- **Dashed links** come from how the code compares or fills in the values, or from comments in the table classes.
- **At most one `lastalert` per `alert`.** The database would allow more, but an alert has one fingerprint, so the code creates only one.
- **The origin of the unused tables** is guessed from their names and columns.

## Open questions

These came from reading the code and the migrated SQLite schema. Unless an item says otherwise, the behaviour itself hasn't been tested. Answered questions keep their number, because other documents refer to it.

1. **Answered: can a service map be imported again once its services belong to an application?** Not correctly (UC-12). `keep/api/tasks/process_topology_task.py:55` deletes the provider's services without first deleting their `topologyserviceapplication` rows. In [tests](sequence/map-services.md#why-applications-change-after-a-pull), SQLite then connected the application to the wrong services. With the foreign key check on, as MySQL and PostgreSQL always have it, the deletion was refused, so the map would never be updated again.
2. **Should saved view and label names be unique across all tenants?** `preset.name` and `tag.name` are unique on their own, so two tenants can't both use the same name. (UC-07)
3. **Is there a plan for old data?** Nothing was found that removes old alerts, history or workflow logs.
4. **Can the leftover tables be dropped?** `alertenrichment_before_tenant_fingerprint_constraint` may matter for data retention rules, because it holds a copy of alert details.
5. **Should the `alertenrichment` class be corrected?** It still says `alert_fingerprint` is unique by itself. A database created from the classes instead of the migrations would get the wrong rule, and an autogenerated migration could bring it back.
6. **Were the `facet` indexes meant to exist?** The class declares them, but no migration creates them.
7. **Was `externalaiconfigandmetadata.tenant_id` meant to be a foreign key?** The class passes `ForeignKey(...)` as the default value of the field, so no foreign key is created (`keep/api/models/db/ai_external.py:91`).
8. **Is a missing ID default in `tenantinstallation` a problem?** Its `id` default is the `uuid4` function itself, not a generated value (`keep/api/models/db/tenant.py:38`). It has no effect while the table is unused.
