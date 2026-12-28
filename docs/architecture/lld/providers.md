# Low-level design: providers

> Reverse engineered from commit `36f80f76` on 2026-12-27. Checked again against commit `38cae715` on 2026-12-28.

## Summary

This is the guide for changing the code that connects Keep to outside tools: `keep/providers`, and the two parts it relies on, `keep/secretmanager` and `keep/event_subscriber`. It covers how a tool is found and created, how tools are set up from files at startup, where credentials go, how to add a new tool, and what happens when something fails. The most important things to know are that names must follow a strict rule, that a mistake in one tool's file can stop Keep from starting, and that a mistake in the startup configuration can delete a working connection. Tests cover single tools and the basic setup from files, but not connecting, changing or removing a tool.

Read these first:

- [Connect a tool](../sequence/connect-tools.md) for the order in which things happen.
- [Classes](../class/providers.md) for how the code is organised.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `ProvidersService` | Connects, changes and removes tools, and sets them up from files | Talk to the tool itself |
| `ProvidersFactory` | Finds classes, creates tool objects, works out abilities | Check permissions |
| `BaseProvider` | Adds the shared steps around each tool's own code | Know about specific tools |
| Tool classes | Talk to one kind of tool | Save anything in the database, with few exceptions |
| `BaseSecretManager` classes | Read, write and delete credentials | Encrypt them. That depends on the store |
| `EventSubscriber` | Runs one thread for each queue reader | Restart a reader that has stopped |

## Diagram 1: Creating a connected tool

This is `get_installed_provider`, used for pulling, formatting alerts and queue readers.

```mermaid
flowchart TB
    start(["Tenant, type and ID"])
    db["Read the provider table"]
    secret["read_secret"]
    cls["get_provider_class<br/>import the module by name"]
    env["ProviderConfig<br/>fill in environment values"]
    init["BaseProvider.__init__<br/>calls validate_config"]
    changed{"Did the settings<br/>change?"}
    write["write_secret"]
    ok{"Was the object<br/>created?"}
    ready(["Ready to use"])
    err(["Error to the caller"])

    start --> db --> secret --> cls --> env --> init --> changed
    changed -->|"yes"| write --> ok
    changed -->|"no"| ok
    ok -->|"yes"| ready
    ok -->|"no"| err
```

The changed settings are saved even if creating the object failed. This is on purpose, so that a renewed sign-in token isn't lost.

**A setting written as `{{ env.NAME }}` is read only once.** Filling it in counts as a change, so the value itself is saved in its place. In the test, the environment variable was changed afterwards, and the tool still used the old value. To use the new one, change the tool's settings, or restart Keep if the tool comes from the configuration.

## Diagram 2: Setting up tools from files

This is `provision_providers` with `KEEP_PROVIDERS_DIRECTORY`. It runs once, before Keep starts accepting requests.

```mermaid
flowchart TB
    start(["Keep starts"])
    next{"Another file?"}
    read["Read the file"]
    known{"Is the name<br/>already connected?"}
    update["Mark as listed<br/>update_provider"]
    install["install_provider<br/>without checking permissions"]
    listed["Mark as listed"]
    rules["provision_deduplication_rules"]
    log["Log the error"]
    remove["Delete every tool set up from files<br/>that isn't marked as listed"]
    done(["Finished"])

    start --> next
    next -->|"yes"| read --> known
    known -->|"yes"| update --> next
    known -->|"no"| install --> listed --> rules --> next
    read -.->|"error"| log
    install -.->|"error"| log
    update -.->|"error"| log
    rules -.->|"error"| log
    log --> next
    next -->|"no"| remove --> done
```

**A file that can't be read is never marked as listed, so its tool is deleted.** See open question 1.

## Data structures

| Data | Where | Notes |
|---|---|---|
| Credentials | Secret store | JSON with `authentication` and `name` |
| Secret name | `provider.configuration_key` | `<tenant>_<type>_<id>` |
| Settings of a tool type | `<Name>ProviderAuthConfig` | A dataclass. The `metadata` of each field controls the web form |
| All tool types | `ProvidersFactory._loaded_providers_cache` | Kept for the life of the process, and optionally read from `providers_cache.json` |
| Queue readers | `EventSubscriber.consumers`, `consumer_threads` | Never shortened, even when a reader is removed |

**Always read the secret name from `configuration_key`.** `install_webhook`, three routes (`configured-alerts`, `logs` and `alerts`), and `get_provider` when it saves changed settings, rebuild it instead, so they would fail for a tool with a different key.

### Field metadata

| Key | Effect |
|---|---|
| `required`, `description`, `hint` | Shown in the form |
| `sensitive`, `hidden` | Masks or hides the field |
| `type` | The kind of input, such as `select`, `switch` or `file` |
| `options`, `file_type` | Choices, or accepted files |
| `validation` | The check in the form, such as `https_url` or `port` |
| `config_main_group`, `config_sub_group` | Groups fields, for example by login method |

## Algorithms

### From type to class name

1. Split the type at `.`. The first part gives the directory, and the second is optional.
2. Apply Python's `title()`, remove underscores, and add `Provider`.

| Type | Class it looks for |
|---|---|
| `service_now` | `ServiceNowProvider` |
| `servicenow` | `ServicenowProvider`, not `ServiceNowProvider` |
| `site24x7` | `Site24X7Provider`, with a capital X |

The reverse, `_extract_type`, gives a different answer if the type contains an underscore, or a digit followed by a letter. See [question 3](../class/providers.md#open-questions) in the class document.

### Setting up tools from configuration

I ran `provision_providers` with stand-ins for the database and for connecting, updating and deleting:

| Situation | `KEEP_PROVIDERS` | `KEEP_PROVIDERS_DIRECTORY` |
|---|---|---|
| Tool is listed and connected | Updated | Updated |
| Configuration can't be read | **All tools set up this way are deleted** | **The tool in that file is deleted** |
| Updating a tool fails | **Keep doesn't start** | Logged, and the tool is kept |
| Two tools have deduplication rules | Both kept (from reading) | **Only the rules of the last new file are kept** |
| Rules are added to a tool already connected | Applied at the next start (from reading) | **Not applied** |

- Updating a tool runs `validate_scopes`, which contacts the tool. Whether an outage counts as a failure depends on how each tool handles it.
- If a user already connected a tool with the same name, it is updated with the settings from the configuration, but isn't marked as set up from files.
- **Each start replaces all saved settings of a connected tool** with those from the configuration. Anything Keep or the tool added is lost, such as the `route_id` that Mailgun returns when alerts are set up. Alert setup itself runs only when the tool is first connected.
- **Each start also turns pulling on again,** even if a user turned it off for a tool they connected themselves. `pulling_enabled: false` under `authentication` prevents this, but only for a tool that is already connected. In the test, a new tool with this line wasn't connected at all.

### Formatting an alert

1. Load the connected tool, if there is one. If that fails, the error is logged and formatting continues without it.
2. Call the tool's `_format_alert`. If it returns nothing, the alert is dropped.
3. Set the provider ID and type.
4. If there is a custom deduplication rule, calculate the fingerprint again.

The fingerprint is made by `get_alert_fingerprint`. It adds the values of the chosen fields one after the other, without a separator and without the field names. Missing fields are left out. **Different alerts can therefore get the same fingerprint,** as in these tests:

| Fields in the rule | First alert | Second alert | Result |
|---|---|---|---|
| `labels.h`, `labels.s` | `web1` and `2` | `web` and `12` | Same |
| `labels.h`, `labels.s` | Only `labels.h`, with the value `x` | Only `labels.s`, with the value `x` | Same |
| `labels.q` | Doesn't have it | Doesn't have it | Same, with a warning in the log |

## Configuration

Settings for connecting are in [Connect a tool](../sequence/connect-tools.md#settings-that-change-this-flow). These are the others:

| Setting | Default | Effect |
|---|---|---|
| `KEEP_PROVIDER_<NAME>` | Not set | One more tool, as JSON. Used at startup only together with `KEEP_PROVIDERS`. See open question 3 |
| `PROVIDERS_CACHE_FILE` | `providers_cache.json` | File with all tool types. If it exists, new code isn't noticed |
| `KEEP_STORE_PROVIDER_LOGS` | `false` | Saves tool logs in the database |
| `KEEP_<ID>_PROVIDER_LOG_LEVEL` | `LOG_LEVEL` | Log level for one connected tool, by its ID |
| `KEEP_PROVIDER_DISTRIBUTION_ENABLED` | `true` | Shows recent alerts for each tool in the list |
| `PROVISION_RESOURCES` | `true` | Runs all setup from files at startup |
| `CONSUMER` | `true` | Runs queue readers |

### Secret stores

| `SECRET_MANAGER_TYPE` | Needs | Notes |
|---|---|---|
| `file` | `SECRET_MANAGER_DIRECTORY`, by default the working directory | Plain text, one file for each tool |
| `db` | Nothing | Plain text, in the `secret` table |
| `gcp` | `GOOGLE_CLOUD_PROJECT` | Each change adds a version |
| `aws` | `AWS_REGION` | Optional rotation, tags and key |
| `k8s` | `K8S_NAMESPACE` | Works only inside the cluster. Changes `_` to `-` in names |
| `vault` | `HASHICORP_VAULT_ADDR`, and a token or Kubernetes role | The namespace setting is misspelled: `HASHICORP_VALUT_NAMESPACE` |

## Error handling

- **Loading all tools:** only a missing module or a `TypeError` is skipped. **Any other error in one tool's file stops Keep from starting**, for example a syntax error or a class with the wrong name.
- **Creating a tool:** a `TypeError` becomes a `ProviderConfigurationException`, and other errors are passed on.
- **Listing tools:** a tool whose secret can't be read is left out, with a warning in the log.
- **Removing a tool:** errors from the tool or the queue reader are logged, and the removal continues. Only a missing secret stops it.
- **Methods called by users:** raise `ProviderMethodException` to show a message to the user. An unexpected error becomes "Internal server error".
- **Queue readers:** nothing restarts them. See open question 4. If Kafka can't be reached when the reader starts, the reader ends at once.

## Concurrency

- Tool objects are created for each use, so they don't need to be safe for several threads. Queue readers are the exception: they live as long as the process.
- **Each API process runs its own queue readers.** Kafka shares messages between them because they use the same group, `keephq-group`.
- A tool connected on a running system starts its reader only in the process that handled the request. The others start theirs after a restart.
- The lists of tool types are filled before the processes are split, and aren't protected by a lock.
- `ProviderDBHandler` saves log lines 2 seconds after the last one, from a timer thread.

## Extension points

### Adding a tool

1. Create `keep/providers/<type>_provider/`, with `__init__.py` and `<type>_provider.py`.
2. Name the classes by the rule in [From type to class name](#from-type-to-class-name). Avoid underscores in the type if the tool will be pulled.
3. Write `validate_config` and `dispose`. `validate_config` runs inside `super().__init__`, so it can't use anything that the tool's own `__init__` sets afterwards.
4. Override the internal methods the tool supports:

| Goal | Override |
|---|---|
| Use in workflow steps or actions | `_query`, `_notify` |
| Receive alerts | `_format_alert`, and the `webhook_*` texts for manual setup |
| Set up alerts automatically | `setup_webhook` |
| Pull alerts | `_get_alerts` |
| Import incidents or services | Inherit from `BaseIncidentProvider` or `BaseTopologyProvider` |
| Read a message queue | `start_consume`, `stop_consume` and `status` |
| Check permissions | `PROVIDER_SCOPES` and `validate_scopes` |
| Offer actions in the web app | `PROVIDER_METHODS` |

5. Set `FINGERPRINT_FIELDS` if the tool has no fingerprint of its own. Otherwise alerts with the same name count as one.
6. Add `alerts_mock.py` with an example alert, and the documentation page that CI checks.
7. Delete `providers_cache.json` if it exists.

**Don't create a tool by extending another tool class** without defining its methods again. Inherited methods aren't seen when Keep works out what a tool can do.

### Other additions

| To add | Where | Watch out for |
|---|---|---|
| A secret store | A `BaseSecretManager` class, `SecretManagerTypes` and `SecretManagerFactory` | Reading a missing secret must raise an error |
| A field check | `keep/validation/fields.py`, and `form-validation.ts` in the web app | Both sides are needed |
| A shared step for all tools | The public method in `BaseProvider` | Three tools override the public method and skip it |

## Tests

| Area | Tests |
|---|---|
| Finding types of method parameters, default fingerprint fields | `tests/test_provider_factory.py` |
| Calling a tool's methods through the API | `tests/test_providers_api.py` |
| Setup from files | `tests/test_providers_yaml_provisioning.py`, `tests/test_provider_reprovisioning.py`, `tests/test_provisioning.py` |
| Reading tools from environment variables | `tests/test_parser.py` |
| Deduplication rules on pulled alerts | `tests/test_get_alerts_custom_dedup.py` |
| Field checks | `tests/test_provider_validation_fields.py` |
| Secret stores, Vault only | `tests/test_secretmanager.py` |
| Single tools | `tests/providers/`, `tests/test_pagerduty_provider.py` and similar |

**No tests were found for:** removing a tool, permission checks when connecting, a name already in use, OAuth, `EventSubscriber`, either queue reader, `ProviderDBHandler`, settings that change at a restart, fingerprints that are the same for different alerts, broken configuration for a connected tool, or `{{ env.NAME }}` in settings. Add tests before changing any of these.

```bash
poetry run pytest tests/test_provider_factory.py tests/test_providers_api.py tests/test_providers_yaml_provisioning.py --non-integration
```

## Before you change something

1. **A type or class name:** the type is saved in `provider`, in alerts and in secret names, so renaming a tool breaks existing connections.
2. **`FINGERPRINT_FIELDS`:** existing alerts get a new fingerprint, so they appear again as new ones.
3. **The settings class:** saved credentials are passed to it by name. Removing or renaming a field makes existing connections fail.
4. **`BaseProvider`:** all 128 tool classes depend on it.
5. **The parameters of `_query` and `_notify`:** they are the parameters users write in workflows, and are also shown in the web app and the documentation.

## Traceability

**Previous:** [Classes: providers](../class/providers.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-01](../00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools) | [`ProvidersService`, `ProvidersFactory`](../class/providers.md#diagram-1-service-factory-and-tools), [secret managers](../class/providers.md#diagram-4-credentials-and-queue-readers) | [Creating a tool](#diagram-1-creating-a-connected-tool), [setup from files](#diagram-2-setting-up-tools-from-files), [adding a tool](#adding-a-tool) | `keep/providers`, `keep/secretmanager` |
| [UC-02](../00-business-use-cases.md#uc-02-receive-alerts-from-monitoring-tools) | [`format_alert`, `get_alerts`](../class/providers.md#public-and-internal-methods), [`EventSubscriber`](../class/providers.md#diagram-4-credentials-and-queue-readers) | [Formatting an alert](#formatting-an-alert), [concurrency](#concurrency), in part | `keep/providers/base/base_provider.py`, `keep/event_subscriber` |
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [`BaseIncidentProvider`](../class/providers.md#diagram-2-the-baseprovider-family) | [Adding a tool](#adding-a-tool), in part | `keep/providers/base/base_provider.py` |
| [UC-08](../00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [`ProviderMethod`](../class/providers.md#diagram-3-describing-a-tool) | [Error handling](#error-handling), in part | `keep/providers/models/provider_method.py` |
| [UC-12](../00-business-use-cases.md#uc-12-map-services-and-applications) | [`BaseTopologyProvider`](../class/providers.md#diagram-2-the-baseprovider-family) | [Adding a tool](#adding-a-tool), in part | `keep/providers/base/base_provider.py` |
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`query`, `notify`](../class/providers.md#public-and-internal-methods) | [Adding a tool](#adding-a-tool), in part | `keep/providers/base/base_provider.py` |

"In part" means only the tool side is covered.

## Sources

| Element | Source |
|---|---|
| Creating a connected tool | `keep/providers/providers_factory.py:582`, `:94`, `:129` |
| Filling in environment values | `keep/providers/models/provider_config.py:48` |
| Replacing settings at each start | `keep/providers/providers_service.py:271`, `:277` |
| Class name | `keep/providers/providers_factory.py:64` |
| Loading all tools, errors | `keep/providers/providers_factory.py:253`, `:463` |
| Setup from configuration | `keep/providers/providers_service.py:475`, `:563`, `:713`, `:719` |
| Tools from environment variables | `keep/parser/parser.py:307`, `:341` |
| Deduplication rules from files | `keep/api/alert_deduplicator/deduplication_rules_provisioning.py:12` |
| Runs at startup | `keep/api/config.py:40`, `:72` |
| Secret name rebuilt | `keep/providers/providers_service.py:417`, `keep/api/routes/providers.py:182` |
| Formatting an alert | `keep/providers/base/base_provider.py:429` |
| Fingerprint | `keep/providers/base/base_provider.py:541` |
| Secret stores | `keep/secretmanager/secretmanagerfactory.py:17`, `keep/secretmanager/filesecretmanager.py:7`, `keep/secretmanager/dbsecretmanager.py:11` |
| Vault namespace | `keep/secretmanager/vaultsecretmanager.py:16` |
| Queue readers | `keep/event_subscriber/event_subscriber.py:33`, `keep/providers/kafka_provider/kafka_provider.py:228`, `keep/providers/amazonsqs_provider/amazonsqs_provider.py:315` |
| Tool logs | `keep/api/logging.py:169`, `:240` |
| Form checks | `keep-ui/app/(keep)/providers/form-validation.ts:261` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on reading the test names and searching for the terms.
- **The effect of a deleted tool getting a new ID** (open question 1) follows from reading `install_provider`. It wasn't tested.

## Open questions

Questions 1 to 6 were tested by running the project's code, with stand-ins for the database, the network and the queue. Questions 9 to 11 were tested with a stand-in tool, a temporary SQLite database and secrets in files. Questions 7 and 8 come from reading the code. More questions are in [Connect a tool](../sequence/connect-tools.md#open-questions) and [Classes](../class/providers.md#open-questions).

1. **Should a typing mistake in a configuration file delete a connection?** (UC-01) If a YAML file or the JSON in `KEEP_PROVIDERS` can't be read, Keep treats its tools as no longer listed. It deletes them and their credentials at the next start (`keep/providers/providers_service.py:532`, `:720`). Fixing the file connects the tool again, but with a new ID, so a webhook that was already set up in the tool would still use the old one.
2. **Should several files be able to have deduplication rules?** (UC-01, UC-04) `provision_deduplication_rules` is called once for each new tool, and each call deletes the rules that came from the earlier files (`keep/providers/providers_service.py:709`). Rules added later to a connected tool are never read.
3. **Should `KEEP_PROVIDER_DISTRIBUTION_ENABLED` be readable as a tool?** (UC-01) Every variable that starts with `KEEP_PROVIDER_` is taken as a tool (`keep/parser/parser.py:341`), including this ordinary setting. With both it and `KEEP_PROVIDERS` set, `provision_providers` failed with an `AttributeError`, which would stop Keep from starting.
4. **Should queue readers survive a short network problem?** (UC-02) After one failed read, the Amazon SQS reader ended with an `AttributeError` (`keep/providers/amazonsqs_provider/amazonsqs_provider.py:318`). Nothing restarts it, so alerts from that queue would stop until Keep restarts. The Kafka reader also ends after an error while reading (from reading the code).
5. **Should checking permissions send a message to the queue?** (UC-01) The Amazon SQS check sends `KEEP_SCOPE_TEST_MSG_PLEASE_IGNORE` to the real queue. No code was found that ignores it, so Keep or another reader of the queue may treat it as an alert.
6. **Should tool logs be saved several times?** (UC-01) With `KEEP_STORE_PROVIDER_LOGS` on, every new object for the same tool adds another `ProviderDBHandler`, and none is removed (`keep/api/logging.py:247`). After creating a tool five times, one message was recorded five times. The number grows until Keep restarts.
7. **Which permission should testing a tool need?** (UC-01) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
8. **Is the contributor guide right about names?** It gives two types for `ServiceNowProvider`: `servicenow` in one place and `service.now` in another (`docs/providers/adding-a-new-provider.mdx:35`, `:244`). With the rule in the code, that class is only found for the type `service_now`. The real class is `ServicenowProvider`.
9. **Should different alerts be able to share a fingerprint?** (UC-02, UC-04) See [the table above](#formatting-an-alert) (`keep/providers/base/base_provider.py:569`). The second alert would then replace the first in the list. Choosing fields that every alert has makes this unlikely.
10. **Should a restart undo a user's choice?** (UC-01) Pulling is turned on again, and settings that were added later are lost (`keep/providers/providers_service.py:271`). This affects only tools named in the startup configuration.
11. **What should be left after a tool is removed?** (UC-01) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
