# Classes: providers

> Reverse engineered from commit `36f80f76` on 2026-12-27. Checked again against commit `77922058` on 2026-12-28.

## Summary

The `keep/providers` module holds the code that talks to outside tools. Each kind of tool has its own class, and all of them inherit from `BaseProvider`, which defines what a tool can do: read data, send messages, supply alerts and set up webhooks. `ProvidersFactory` finds these classes by name and creates them, and `ProvidersService` connects, changes and removes tools. There are 128 tool classes in 126 directories. Most override only a few methods, and Keep works out what a tool can do by checking which ones.

This document shows how the code is organised. For the order in which things happen, see [Connect a tool](../sequence/connect-tools.md).

## Diagram 1: Service, factory and tools

```mermaid
classDiagram
    class ProvidersService {
        +install_provider(tenant_id, provider_type, provider_config)$ dict
        +update_provider(tenant_id, provider_id, provider_info)$ dict
        +delete_provider(tenant_id, provider_id)$
        +install_webhook(tenant_id, provider_type, provider_id)$ bool
        +validate_scopes(provider, validate_mandatory)$ dict
        +provision_providers(tenant_id)$
        +get_installed_providers(tenant_id)$ list
    }
    class ProvidersFactory {
        +get_provider_class(provider_type)$ type
        +get_provider(context_manager, provider_id, provider_type, provider_config)$ BaseProvider
        +get_installed_provider(tenant_id, provider_id, provider_type)$ BaseProvider
        +get_all_providers(ignore_cache_file)$ list
        +get_installed_providers(tenant_id)$ list
        +get_linked_providers(tenant_id)$ list
        +get_consumer_providers()$ list
    }
    class BaseProvider {
        <<abstract>>
        +string provider_id
        +string provider_type
        +ProviderConfig config
    }
    class ContextManager
    class SecretManagerFactory {
        +get_secret_manager(context_manager)$ BaseSecretManager
    }
    class EventSubscriber
    class Step

    ProvidersService ..> ProvidersFactory : creates tools through
    ProvidersService ..> SecretManagerFactory : saves credentials
    ProvidersService ..> EventSubscriber : starts and stops readers
    ProvidersFactory ..> BaseProvider : finds and creates
    ProvidersFactory ..> SecretManagerFactory : reads credentials
    EventSubscriber ..> ProvidersFactory : loads readers at startup
    EventSubscriber "1" o-- "0..*" BaseProvider : consumers
    BaseProvider --> ContextManager : tenant and run state
    Step --> BaseProvider : query or notify
```

In all diagrams, `$` marks a member that belongs to the class itself instead of one object, `*` marks a method that every tool must supply, `-` marks an internal method, and parameter lists are shortened.

## Diagram 2: The BaseProvider family

```mermaid
classDiagram
    class BaseProvider {
        <<abstract>>
        +validate_config()*
        +dispose()*
        +validate_scopes() dict
        +query() any
        +notify() any
        +get_alerts() list~AlertDto~
        +format_alert(event)$ list~AlertDto~
        +setup_webhook()
        +clean_up()
        +start_consume()
        -_query()
        -_notify()
        -_get_alerts()
        -_format_alert(event)$
    }
    class BaseTopologyProvider {
        +pull_topology() tuple
    }
    class BaseIncidentProvider {
        +get_incidents() list~IncidentDto~
        +format_incident(event)$ IncidentDto
        +setup_incident_webhook()
        -_get_incidents()
        -_format_incident(event)$
    }
    class ProviderHealthMixin {
        +bool HAS_HEALTH_CHECK
        +get_health_report() dict
    }
    class SlackProvider {
        +oauth2_logic()$ dict
        -_notify()
    }
    class KafkaProvider {
        +start_consume()
        +stop_consume()
        +status() dict
    }
    class DatadogProvider {
        +pull_topology() tuple
        +setup_webhook()
        -_query()
        -_get_alerts()
        -_format_alert(event)$
    }
    class PagerdutyProvider {
        +setup_incident_webhook()
        +clean_up()
        -_notify()
        -_query()
        -_get_incidents()
    }

    BaseProvider <|-- BaseTopologyProvider
    BaseProvider <|-- BaseIncidentProvider
    BaseProvider <|-- SlackProvider
    BaseProvider <|-- KafkaProvider
    BaseTopologyProvider <|-- DatadogProvider
    ProviderHealthMixin <|-- DatadogProvider
    BaseTopologyProvider <|-- PagerdutyProvider
    BaseIncidentProvider <|-- PagerdutyProvider
    ProviderHealthMixin <|-- PagerdutyProvider
```

The four classes at the bottom are examples: one that only sends messages, one that reads a message queue, one that supplies alerts and services, and one that also supplies incidents.

## Diagram 3: Describing a tool

```mermaid
classDiagram
    class Provider {
        +string id
        +string name
        +string type
        +string configuration_key
        +dict validatedScopes
        +bool consumer
        +bool provisioned
    }
    class ProviderModel {
        +string type
        +dict config
        +dict details
        +bool can_query
        +bool can_notify
        +bool can_setup_webhook
        +bool installed
        +bool linked
    }
    class ProviderConfig {
        +dict authentication
        +string name
        +string description
    }
    class SlackProviderAuthConfig {
        +string webhook_url
        +string access_token
    }
    class ProviderScope {
        +string name
        +bool mandatory
        +bool mandatory_for_webhook
    }
    class ProviderMethod {
        +string name
        +string func_name
        +list scopes
        +string type
    }
    class ProviderMethodDTO {
        +list~ProviderMethodParam~ func_params
    }
    class SlackProvider

    ProviderMethod <|-- ProviderMethodDTO
    ProviderModel "1" *-- "0..*" ProviderScope
    ProviderModel "1" *-- "0..*" ProviderMethodDTO
    ProviderModel ..> Provider : filled in from
    SlackProvider --> ProviderConfig : config
    SlackProvider --> SlackProviderAuthConfig : authentication_config
```

Two classes in the code are named `Provider`. Here, `Provider` is the database table, and `ProviderModel` is the description sent to the web app. `providers_service.py` uses the same alias.

## Diagram 4: Credentials and queue readers

```mermaid
classDiagram
    class SecretManagerFactory {
        +get_secret_manager(context_manager, secret_manager_type)$ BaseSecretManager
    }
    class BaseSecretManager {
        <<abstract>>
        +read_secret(secret_name, is_json)*
        +write_secret(secret_name, secret_value)*
        +delete_secret(secret_name)*
    }
    class FileSecretManager
    class DbSecretManager
    class VaultSecretManager
    class EventSubscriber {
        +list consumers
        +list consumer_threads
        +get_instance()$ EventSubscriber
        +start()
        +stop()
        +add_consumer(consumer_provider)
        +remove_consumer(provider_id)
    }
    class KafkaProvider {
        +start_consume()
        +stop_consume()
    }
    class AmazonsqsProvider {
        +start_consume()
        +stop_consume()
    }

    SecretManagerFactory ..> BaseSecretManager : creates
    BaseSecretManager <|-- FileSecretManager
    BaseSecretManager <|-- DbSecretManager
    BaseSecretManager <|-- VaultSecretManager
    EventSubscriber "1" o-- "0..*" KafkaProvider : one thread each
    EventSubscriber "1" o-- "0..*" AmazonsqsProvider : one thread each
```

There are six secret managers. The others are `GcpSecretManager`, `AwsSecretManager` and `KubernetesSecretManager`.

## Walkthrough

### ProvidersFactory: finding a class by name

| Type | Directory | Class |
|---|---|---|
| `slack` | `slack_provider` | `SlackProvider` |
| `grafana_incident` | `grafana_incident_provider` | `GrafanaIncidentProvider` |
| `github.stars` | `github_provider` | `GithubStarsProvider` |

- The settings class is found the same way, by adding `AuthConfig`. It is optional.
- All 126 directories have the class name this rule expects. A 127th directory, `microsoft-planner-provider`, uses hyphens, so it is never loaded. `planner_provider` is the one in use.
- `get_all_providers` leaves out `mock`, `file` and `github_workflows`, and keeps its result for the life of the process. It describes one class for each directory, so `auth0.logs` and `github.stars` aren't in the list.

### Public and internal methods

Callers use the public method, and each tool overrides the internal one. The public method adds the shared steps:

| Public | Override | Shared steps | Tools that override it |
|---|---|---|---|
| `query` | `_query` | Records the result, adds details to the alert if asked | 63 |
| `notify` | `_notify` | The same, and also for incidents | 52 |
| `get_alerts` | `_get_alerts` | Sets the provider ID and type, applies custom deduplication rules | 24 |
| `format_alert` | `_format_alert` | Loads the connected provider first, then the same | 41 |
| `get_incidents` | `_get_incidents` | None | 3 |
| `format_incident` | `_format_incident` | Loads the connected provider | 2 |

- Three classes override the public method instead, so the shared steps don't run: `BigqueryProvider` and `PrometheusProvider` (`notify`), and `NewrelicProvider` (`get_alerts`).
- These have no internal version, and tools override them directly: `validate_scopes`, `setup_webhook` (19), `oauth2_logic` (4) and `clean_up` (1).

### How Keep knows what a tool can do

`get_all_providers` checks which methods and base classes a tool class has:

| Ability | Condition |
|---|---|
| Can be used in a workflow step or action | The class itself defines `_query` or `_notify` |
| Can set up alerts | The class itself defines `setup_webhook` or `setup_incident_webhook` |
| Can be pulled | It defines `_get_alerts`, or inherits from `BaseTopologyProvider` or `BaseIncidentProvider` |
| Reads a message queue | `start_consume` isn't the one from `BaseProvider` |
| Has a health report | `HAS_HEALTH_CHECK` is true |
| Offers actions | `PROVIDER_METHODS` lists them, and the class itself defines **every one** of them |

**"The class itself" matters.** Inherited methods don't count. This affects anyone who creates a tool by extending an existing one. It already affects ServiceNow: one of its three actions is inherited, so [none of them is offered](#open-questions).

### The three base classes

| Inherits from | Number of classes |
|---|---|
| `BaseProvider` | 118, of which 8 also use `ProviderHealthMixin` |
| `BaseTopologyProvider` | 7: Argo CD, Cilium, Datadog, Flux CD, Grafana, PagerDuty and ServiceNow |
| `BaseIncidentProvider` | 3: Grafana Incident, PagerDuty and ServiceNow |
| Another tool class | 2: `Auth0LogsProvider` and `GithubStarsProvider` |

PagerDuty and ServiceNow use both the topology and the incident class, so the rows add up to more than 128.

### Creating a tool object

- `BaseProvider.__init__` calls `validate_config`, so **bad settings stop the object from being created.** `validate_config` runs before `provider_type` is set.
- `ProviderConfig` replaces a setting that is entirely `{{ env.NAME }}` with that environment variable. Text around the braces turns this off.
- `ProvidersFactory.get_provider` compares the settings before and after creation, and saves them again if they changed. This keeps renewed sign-in tokens.
- To avoid the encoding described in [question 2](#open-questions), three braces work: in the test, `{{{ env.NAME }}}` kept the value unchanged.
- Any `TypeError` while creating the object is reported as a configuration problem, even if the cause is a fault in the tool's code.

### Shared state

- `ProvidersService` and `ProvidersFactory` have only static methods, and are never created as objects.
- `ProvidersFactory` keeps two lists in memory, one of all tools and one of default deduplication rules. Each process has its own. If the file `providers_cache.json` exists, the first list is read from it instead of from the tool classes. The Docker startup script (`keep/entrypoint.sh`) writes this file again at every start.
- `EventSubscriber` is one per process. Creating it isn't protected by a lock. `remove_consumer` stops a reader, but leaves it in `consumers`.

### Dependencies in both directions

`BaseProvider` imports `ProvidersFactory` inside its methods, because `ProvidersFactory` already imports `BaseProvider`. It also uses `EnrichmentsBl` and `db.py` directly, so a tool class can't be loaded without the rest of the backend.

### Unused code

No calls were found to these:

- `ProvidersService.prepare_provider`. It saves the credentials and deletes them again.
- `ProvidersService.validate_provider_scopes`. The route has its own copy of the same steps.
- `ProviderHealthMixin.get_health_report` and its checks. See open question 4.

## Traceability

**Previous:** [Connect a tool](../sequence/connect-tools.md) · **Next:** [Low-level design](../lld/providers.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-01](../00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools) | [Connecting with credentials](../sequence/connect-tools.md#diagram-1-connecting-with-credentials), [setting up alerts](../sequence/connect-tools.md#diagram-2-setting-up-the-tool-to-send-alerts), [signing in](../sequence/connect-tools.md#diagram-3-connecting-by-signing-in-to-the-tool), [changing and removing](../sequence/connect-tools.md#diagram-4-changing-and-removing) | [`ProvidersService`, `ProvidersFactory`](#diagram-1-service-factory-and-tools), [`BaseProvider`](#diagram-2-the-baseprovider-family), [`Provider`](#diagram-3-describing-a-tool), [secret managers](#diagram-4-credentials-and-queue-readers) | [`providers`](../lld/providers.md) |
| [UC-02](../00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [From raw message to saved alert](../sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), [two other ways in](../sequence/receive-alerts.md#diagram-5-two-other-ways-in) | [`format_alert`, `get_alerts`](#public-and-internal-methods), [`EventSubscriber`](#diagram-4-credentials-and-queue-readers), in part | [`providers`](../lld/providers.md), in part |
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [Pulling incidents](../sequence/import-incidents.md#diagram-2-keep-pulls-incidents) | [`BaseIncidentProvider`](#diagram-2-the-baseprovider-family), in part | [`providers`](../lld/providers.md), in part |
| [UC-08](../00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [Acting in the source tool](../sequence/act-on-alerts.md#diagram-4-acting-in-the-source-tool) | [`ProviderMethod`](#diagram-3-describing-a-tool), in part | [`providers`](../lld/providers.md), in part |
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [Pulling a map from the tools](../sequence/map-services.md#diagram-1-pulling-a-map-from-the-tools) | [`BaseTopologyProvider`](#diagram-2-the-baseprovider-family), in part | [`providers`](../lld/providers.md), in part |
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [Run workflows](../sequence/run-workflows.md) | [`query`, `notify`](#public-and-internal-methods), in part | [`providers`](../lld/providers.md), in part |

"In part" means only the tool side is covered.

**Participants not shown as classes:** `api/routes/providers.py` is a set of functions, and so is `install_provider_oauth2`.

**Described elsewhere:** `Step` and `ContextManager` in [`workflowmanager`](workflowmanager.md), and the import tasks in [`tasks`](tasks.md).

## Sources

| Element | Source |
|---|---|
| `ProvidersService` | `keep/providers/providers_service.py:36` |
| `ProvidersFactory` | `keep/providers/providers_factory.py:59` |
| Finding a class by name | `keep/providers/providers_factory.py:64` |
| Creating a tool, saving changed settings | `keep/providers/providers_factory.py:94`, `:131` |
| Working out abilities | `keep/providers/providers_factory.py:253`, `:317` |
| Listing actions | `keep/providers/providers_factory.py:212`, `:403` |
| List read from a file | `keep/providers/providers_factory.py:266` |
| `BaseProvider` | `keep/providers/base/base_provider.py:47` |
| Creation and type name | `keep/providers/base/base_provider.py:82`, `:135` |
| Queue readers | `keep/providers/base/base_provider.py:806`, `:814` |
| `BaseTopologyProvider`, `BaseIncidentProvider` | `keep/providers/base/base_provider.py:928`, `:933` |
| `ProviderHealthMixin` | `keep/providers/base/base_provider.py:1004` |
| `ProviderConfig`, `ProviderScope` | `keep/providers/models/provider_config.py:35`, `:13` |
| `ProviderMethod`, `ProviderMethodDTO` | `keep/providers/models/provider_method.py:20`, `:33` |
| `Provider` (table) | `keep/api/models/db/provider.py:8` |
| `ProviderModel` | `keep/api/models/provider.py:14` |
| Secret managers | `keep/secretmanager/secretmanager.py:7`, `keep/secretmanager/secretmanagerfactory.py:17` |
| `EventSubscriber` | `keep/event_subscriber/event_subscriber.py:8` |
| `SlackProvider`, `KafkaProvider` | `keep/providers/slack_provider/slack_provider.py:43`, `keep/providers/kafka_provider/kafka_provider.py:97` |
| `DatadogProvider`, `PagerdutyProvider` | `keep/providers/datadog_provider/datadog_provider.py:182`, `keep/providers/pagerduty_provider/pagerduty_provider.py:71` |
| Existing tests | `tests/test_provider_factory.py`, `tests/test_providers_api.py`, `tests/test_provider_validation_fields.py`, `tests/test_get_alerts_custom_dedup.py`, `tests/test_providers_yaml_provisioning.py`, `tests/test_provisioning.py`, `tests/test_secretmanager.py`, `tests/providers/` |

The numbers of classes and overrides come from a script that read every Python file in `keep/providers`.

## Inferred

- **"Unused code"** is based on searching for the names in `keep`, `ee`, `scripts` and `tests`.
- **What a user would see in open question 1** follows from the test and from reading `install_provider`. The whole request wasn't run.

## Open questions

The behaviour in questions 1 to 5 and 7 to 10 was tested by running the real base classes and factory, with stand-ins or a temporary SQLite database. More questions about this flow are in [Connect a tool](../sequence/connect-tools.md#open-questions).

1. **Which values should a tool's settings be able to use?** (UC-01) Settings can refer to environment variables (`keep/providers/models/provider_config.py:57`). Give `write:providers` only to people you trust. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
2. **Should special characters survive in environment values?** (UC-01, UC-13) Filling in environment variables also encodes text for web pages: `p&ss` became `p&amp;ss`. A password containing `&`, `<`, `>` or `"` would therefore be wrong, and the tool would reject it. The example workflows pass passwords this way. Three braces avoid it, as described [above](#creating-a-tool-object).
3. **Should custom deduplication rules work for LibreNMS and Site24x7 when alerts are pulled?** (UC-02, UC-04)
   - `_extract_type` works out the type from the class name, and gets `libre.nms` and `site24.x7` instead of `libre_nms` and `site24x7` (`keep/providers/base/base_provider.py:135`). In the test, the rule wasn't found.
   - `process_event` applies the rule again with the right name, but then puts the old fingerprint back (`keep/api/tasks/process_event_task.py:107`). In a second test, the alert was saved with the old fingerprint. Without a given fingerprint, the rule worked.
   - Six more tools with an underscore in their type get a wrong name too, but they don't pull alerts.
4. **Is the health report finished?** Nothing calls it. In the test it failed for a tool without `get_alerts_configuration`, and only Datadog and Grafana have that method, of the 11 classes that use the mixin. It also always reports 0 unused rules.
5. **Should queue messages that aren't JSON be reported?** (UC-02) `_push_alert` fails with an `UnboundLocalError` on plain text, because of a mistake in the error handling (`keep/providers/base/base_provider.py:826`). `KafkaProvider` catches it and logs only "Error pushing alert to API", so the message is lost without the reason.
6. **Can `microsoft-planner-provider` be deleted?** It looks like an old copy of `planner_provider`.
7. **Should ServiceNow offer its actions?** (UC-08) It declares three: `get_incidents`, `get_incident_activities` and `add_incident_activity` (`keep/providers/servicenow_provider/servicenow_provider.py:121`). `get_incidents` is inherited from `BaseIncidentProvider`, so reading its parameters fails (`keep/providers/providers_factory.py:217`). `get_all_providers` then leaves out all three, with only a warning in the log.
8. **Should a webhook action return the answer it gets?** (UC-13) `WebhookProvider._notify` sends the request but doesn't return the result (`keep/providers/webhook_provider/webhook_provider.py:157`). In the test:
   - Saving a value from the answer, such as a ticket number, raised a `TypeError` after the request had been sent. If the action is repeated, the other system gets the request twice.
   - The same request as a workflow step, or as an action of `HttpProvider`, did return the answer.
9. **How should alerts pulled from Prometheus be told apart?** (UC-02, UC-04) The Prometheus API sends no fingerprint, so Keep makes one from the alert's name (`keep/providers/prometheus_provider/prometheus_provider.py:223`). In the test, alerts for three servers got the same fingerprint, and one that was only `pending` was shown as `firing`. Alerts that Alertmanager sends have their own fingerprints and aren't affected.
10. **Should unknown Prometheus severities become `info`?** (UC-02) Only exact lower-case words are recognised (`keep/providers/prometheus_provider/prometheus_provider.py:205`). In the test, `Critical`, `page` and `P1` all became `info`.
