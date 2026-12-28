# Sequence: connect a tool

> Reverse engineered from commit `abab52c3` on 2026-12-26. Checked again against commit `a09e1a89` on 2026-12-28.

## Summary

This describes how an administrator connects an outside tool to Keep, and how that connection is used, changed and removed ([UC-01](../00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools)). In the code, a connected tool is called a provider. `ProvidersService` tests the credentials, saves them in the secret store, and saves the rest in the `provider` table. As a separate step, Keep can set up the tool to send its alerts to Keep. Providers can also be connected by signing in to the tool (OAuth), or from configuration files when Keep starts.

**Preconditions**

- The user has the `write:providers` scope to connect, `update:providers` to change, or `delete:providers` to remove.
- The user has valid credentials for the tool, and Keep can reach the tool over the network.
- For automatic alert setup, the tool must be able to reach `KEEP_API_URL`.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer.

## Diagram 1: Connecting with credentials

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant API as api/routes/providers.py
    participant PS as ProvidersService
    participant Prov as Provider class
    participant Tool as Outside tool
    participant Sec as Secret store
    participant DB as Database

    Admin->>API: POST /providers/install, with name and credentials
    API->>PS: install_provider
    PS->>Prov: create through ProvidersFactory, validate_config
    alt Settings are missing or invalid
        PS-->>Admin: 400
    end
    PS->>Prov: validate_scopes
    Prov->>Tool: check what the credentials allow
    Tool-->>Prov: result for each permission
    alt A mandatory permission is missing, or the check fails
        PS-->>Admin: 412, with the result for each permission
    end
    PS->>Prov: get_provider_metadata
    PS->>Sec: write_secret
    PS->>DB: insert Provider, commit
    alt The name is already used
        PS->>Sec: delete_secret
        PS-->>Admin: 409
    end
    opt The provider reads from a message queue
        PS-)Prov: start_consume in a new thread
    end
    PS-->>Admin: 200, with ID, settings and permissions
```

## Diagram 2: Setting up the tool to send alerts

```mermaid
sequenceDiagram
    autonumber
    participant UI as Browser (keep-ui)
    participant PS as ProvidersService
    participant Sec as Secret store
    participant Prov as Provider class
    participant Tool as Outside tool

    Note over UI: Sent after connecting, unless switched off or Keep is on localhost
    UI->>PS: POST /providers/install/webhook/{type}/{id}
    PS->>Sec: read_secret, the tool's credentials
    alt The provider doesn't support it
        PS-->>UI: 400
    end
    PS->>PS: get_or_create_api_key, named webhook
    opt It supports incidents
        PS->>Prov: setup_incident_webhook
        Prov->>Tool: register Keep's incident address and key
    end
    opt It supports alerts
        PS->>Prov: setup_webhook
        Prov->>Tool: register Keep's alert address and key
    end
    alt The tool refuses
        PS-->>UI: 400. The provider stays connected
    end
    opt The tool returned extra settings
        PS->>Sec: write_secret
    end
    PS-->>UI: 200
```

From then on, the tool sends alerts as described in [Receive an alert](receive-alerts.md#diagram-1-accepting-the-alert).

## Diagram 3: Connecting by signing in to the tool

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant UI as keep-ui
    participant Tool as Outside tool
    participant API as install_provider_oauth2
    participant Prov as Provider class
    participant Sec as Secret store
    participant DB as Database

    Admin->>UI: choose to sign in
    UI->>Tool: open the tool's sign-in page
    Admin->>Tool: sign in and allow access
    Tool-->>UI: return to Keep with a code
    UI->>API: POST /providers/install/oauth2/{type}
    API->>Prov: oauth2_logic(code)
    Prov->>Tool: exchange the code for a token
    API->>Prov: validate_scopes
    API->>Sec: write_secret
    API->>DB: insert Provider, commit
    opt Alert setup was chosen
        API->>API: install_provider_webhook (Diagram 2)
    end
    alt Everything worked
        UI-->>Admin: connected
    else Any step failed
        UI-->>Admin: connection failed, even if the provider was saved
    end
```

## Diagram 4: Changing and removing

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant PS as ProvidersService
    participant Prov as Provider class
    participant Sec as Secret store
    participant DB as Database

    Note over Admin,DB: Change
    Admin->>PS: PUT /providers/{id}
    alt It comes from configuration files
        PS-->>Admin: 403
    end
    PS->>Prov: create with the new settings, validate_scopes
    alt Settings are invalid, or the check itself fails
        PS-->>Admin: 400, nothing is saved
    end
    PS->>Sec: write_secret, replacing the old settings
    PS->>DB: update Provider, commit
    PS-->>Admin: 200, with settings and permissions

    Note over Admin,DB: Remove
    Admin->>PS: DELETE /providers/{type}/{id}
    alt It comes from configuration files
        PS-->>Admin: 403
    end
    PS->>Sec: read_secret
    alt The secret is missing
        PS-->>Admin: 400. See open question 3
    end
    PS->>Sec: delete_secret
    opt It reads from a message queue
        PS->>PS: remove_consumer. See open question 2
    end
    PS->>Prov: clean_up in the tool, if supported
    PS->>DB: delete Provider, commit
    PS-->>Admin: 200
```

## Walkthrough

### What is stored where

| Data | Place |
|---|---|
| Credentials and the name | Secret store, under `<tenant>_<type>_<id>` |
| Type, name, permissions, who connected it, pulling on or off | `provider` table |
| The key given to tools for sending alerts | Secret store, with a hash in `tenantapikey` |

- **Saving isn't one transaction.** The secret is written first, and is removed again only if the name is already used.
- The web app's form also sends its own fields, such as `install_webhook`. They are saved with the credentials, and have no effect there.
- Every installation gets one key named `webhook`, shared by all tools. It has the `webhook` role, which can only write alerts and incidents.

### Checking credentials

- **Checking is optional for each provider.** 81 of the 126 provider directories have their own `validate_scopes`. For the rest, connecting doesn't check any permissions.
- When connecting, all mandatory permissions must pass. If the check returns no results at all, the provider is accepted. **When changing a provider, the result is saved but a missing permission doesn't stop the change.** Only an error during the check does.
- **A slow tool holds up everyone.** Connecting, changing and signing in wait for the tool inside `async` routes, so that API process can't answer any other request meanwhile. In the test, a check of 1 second stopped the whole process for 1 second.

### Automatic alert setup

- 19 provider directories support it for alerts. PagerDuty supports it only for incidents.
- It is a second request. If it fails, the tool stays connected, and an administrator can try again with the "Install/Update Webhook" button.

### Changing a provider

- **The name can't be changed.** The form lets the user edit it, and Keep answers 200, but the old name stays. The new one is only saved among the credentials, and the form shows it from then on.
- The user who makes the change is recorded as the one who connected the provider.
- A queue reader that is already running keeps the old settings until Keep restarts.
- For tools that require alert setup (Icinga 2 and Mailgun), the web app also requests it on every change, without waiting for the new settings to be saved. Icinga 2 has no code for it, so that request is refused.

### Signing in with OAuth

Four provider directories have the code for it: Datadog, Monday, PagerDuty and Slack. The button appears only if the server has the tool's sign-in settings, such as `SLACK_OAUTH2_URL` or `PAGERDUTY_CLIENT_ID`. This route differs from the normal one:

- A provider that was saved is kept even if the alert setup fails afterwards, but the page reports that the connection failed.
- Every failure is a 400, including a missing permission and a name already in use.
- A secret isn't removed if saving to the database fails. This happens when the same Slack workspace is connected twice, because Keep uses the workspace name as the provider's name.
- On localhost, the form shows alert setup as off, but still asks for it when signing in to Datadog or PagerDuty.
- Message queue reading and tool details aren't set up.

### From configuration files

At startup, `provision_providers` compares the files with the connected providers. It adds new ones, updates existing ones by name, and removes those no longer listed.

| | `KEEP_PROVIDERS` (one setting) | `KEEP_PROVIDERS_DIRECTORY` (files) |
|---|---|---|
| Permissions checked when adding | No | No |
| Alert setup by default | **Yes** | **No** |
| Deduplication rules | Yes, in a later step | Yes, with limits. See the [low-level design](../lld/providers.md#setting-up-tools-from-configuration) |

- Setting both is an error that stops the startup, even if one of them is empty.
- `install_webhook` in a provider's own configuration overrides the default for alert setup.
- Providers added this way can't be changed or removed in the web app.
- If neither is set any more, providers added this way are removed.
- Some mistakes in the configuration delete a connection or stop the startup. See the [low-level design](../lld/providers.md#setting-up-tools-from-configuration).

### After a provider is removed

- Its alerts stay. Because they still carry its ID, Keep then shows the tool as "linked".
- Only PagerDuty has clean-up code in the tool. Others may keep sending alerts, because the shared key still works.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `SECRET_MANAGER_TYPE` | `FILE` | Where credentials are stored |
| `KEEP_API_URL` | Set at startup | The address given to tools |
| `KEEP_PROVIDERS`, `KEEP_PROVIDERS_DIRECTORY` | Not set | Providers from configuration |
| `KEEP_PROVIDERS_INSTALL_WEBHOOKS` | See the table above | Alert setup for providers from configuration |
| `KEEP_READ_ONLY` | `false` | For demos: hides credentials in lists, and refuses connecting, changing and removing |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** [Class diagram](../class/providers.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-01](../00-business-use-cases.md#uc-01-connect-monitoring-and-response-tools) | [`Provider`, `BaseProvider`](../04-object-model.md#diagram-6-providers-and-service-topology), [forms of a provider](../04-object-model.md#how-a-provider-changes-form) | All diagrams | [`providers`](../class/providers.md) |

Related flows: [Receive an alert](receive-alerts.md), including pulling and message queues, and [Run workflows](run-workflows.md), which uses connected tools.

## Sources

| Element | Source |
|---|---|
| Connect | `keep/api/routes/providers.py:471`, `keep/providers/providers_service.py:145` |
| Checking permissions | `keep/providers/providers_service.py:55` |
| Creating the provider object | `keep/providers/providers_factory.py:94`, `keep/providers/base/base_provider.py:125` |
| Name already used | `keep/providers/providers_service.py:215` |
| Message queues | `keep/providers/providers_service.py:235`, `keep/event_subscriber/event_subscriber.py:33`, `:77` |
| Alert setup | `keep/api/routes/providers.py:761`, `keep/providers/providers_service.py:406` |
| Shared key | `keep/api/utils/tenant_utils.py:273`, `keep/identitymanager/rbac.py:69` |
| OAuth | `keep/api/routes/providers.py:540`, `keep-ui/app/(keep)/providers/oauth2/[providerType]/page.tsx` |
| Change | `keep/api/routes/providers.py:431`, `keep/providers/providers_service.py:250`, `:279` |
| Remove | `keep/api/routes/providers.py:368`, `keep/providers/providers_service.py:318` |
| From configuration | `keep/providers/providers_service.py:475`, `keep/api/config.py:40` |
| Web app form | `keep-ui/app/(keep)/providers/provider-form.tsx:164`, `:416`, `:89`, `:189`, `:392` |
| List of providers | `keep/api/routes/providers.py:69`, `keep/providers/providers_factory.py:479` |
| Tools that require alert setup | `keep/providers/icinga2_provider/icinga2_provider.py:82`, `keep/providers/mailgun_provider/mailgun_provider.py:63` |
| Slack workspace name | `keep/providers/slack_provider/slack_provider.py:107` |
| Read-only mode | `keep/identitymanager/authverifierbase.py:123` |
| Secret store | `keep/secretmanager/secretmanagerfactory.py:17` |
| Existing tests | `tests/test_providers_api.py`, `tests/test_provider_reprovisioning.py`, `tests/test_providers_yaml_provisioning.py`, `tests/providers/` |

The numbers of provider directories come from searching for the method names.

## Inferred

- **"Others may keep sending alerts"** follows from the key being shared and not removed. It wasn't tested.
- **What the web app shows and sends** comes from reading its code. It wasn't run.

## Open questions

Questions 2 to 4 and 6, and the test results above, come from running Keep's own functions with a temporary SQLite database, secrets in files, and a stand-in for the tool. The rest come from reading the code.

1. **Who should be able to see the credentials of connected tools?** (UC-01) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
2. **Does removing a Kafka or Amazon SQS provider stop it?** The code passes the whole provider record where its ID is expected (`keep/providers/providers_service.py:351`). In the test, the consumer wasn't stopped, so it would keep reading messages until Keep restarts. Passing the right ID isn't enough for a newly connected queue, because its reader has the wrong ID too (question 4). The call also reaches only the process that handled the request.
3. **Can a provider get stuck?** If its secret is missing, removing it fails before anything is deleted (`keep/providers/providers_service.py:339`). The list also leaves it out, so an administrator couldn't see it, but its name would still be taken. If the provider came from configuration files that are no longer set, the same error stops Keep from starting (`:497`). With `KEEP_PROVIDERS_DIRECTORY`, removing an unlisted provider has the same risk (`:725`).
4. **Do messages from a newly connected queue get the right provider ID?** The reader is started with the ID sent in the request, not the new ID (`keep/providers/providers_service.py:174`, `:238`). In the test, the reader had the type as its ID. Alerts would carry the wrong ID until Keep restarts.
5. **Which methods should `invoke` allow?** It needs `write:providers`. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
6. **Should a failed sign-in leave a connected provider behind?** If alert setup fails, the page says that the connection failed, but the provider is saved (`keep/api/routes/providers.py:599`). This can happen with Datadog and PagerDuty, the two sign-in tools with alert setup. Trying again adds a second provider, because each gets a new generated name (`:565`).
7. **Should "Pulling Enabled" be ignored when a file is uploaded?** The form leaves out settings that are off when it sends a file (`keep-ui/app/(keep)/providers/provider-form.tsx:333`), and the server then uses the default, which is on (`keep/api/routes/providers.py:493`). Of the tools whose form takes a file, only Cilium can be pulled, for its service map.
