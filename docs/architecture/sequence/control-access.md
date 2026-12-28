# Sequence: control who can access Keep

> Reverse engineered from commit `7e1a63c9` on 2026-12-27. Checked again against commit `a84258b7` on 2026-12-28.

## Summary

This describes how people sign in, how Keep checks every request, and how administrators manage users and API keys ([UC-16](../00-business-use-cases.md#uc-16-control-who-can-access-keep)). `AUTH_TYPE` decides which login method is used. Each API request first finds out who is asking (from a token, an API key or a header), and then checks whether that person's role allows the action. In the default compose file, login is turned off and everyone is an administrator.

**Preconditions**

- `AUTH_TYPE` is set the same for the web app and the API.
- For Keep's own accounts, `KEEP_JWT_SECRET` is set. For external login, the login service is set up.
- The administrator has `write:settings` and `delete:settings`, which only the `admin` role has.

## Diagram 1: Signing in with a Keep account

This applies to `AUTH_TYPE=DB`.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as keep-ui (NextAuth)
    participant API as /signin
    participant DB as Database

    User->>UI: user name and password
    UI->>API: POST /signin
    alt The password is empty
        API-->>UI: 401
    end
    API->>DB: get_user, by name and password hash
    alt No match
        API-->>UI: 401
        UI-->>User: sign-in failed
    else Match
        API->>DB: save the sign-in time
        API->>API: make a token with email, tenant and role
        Note over API: See open question 1
        API-->>UI: token and role
        UI->>UI: keep it in the session, for 30 days
        UI-->>User: signed in
    end
```

## Diagram 2: Signing in with an external service

This applies to OIDC. OneLogin and Azure AD work in a similar way. Differences are in the [table](#login-methods).

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as keep-ui (NextAuth)
    participant IdP as Login service
    participant AV as OidcAuthVerifier
    participant DB as Database

    User->>UI: sign in
    UI->>IdP: send the user there
    User->>IdP: sign in
    IdP-->>UI: token
    UI->>AV: first request to the API, with the token
    AV->>IdP: read the public keys, if not known yet
    AV->>AV: check signature, end date, issuer and audience
    alt The token isn't valid
        AV-->>UI: 401, and the web app signs the user out
    end
    AV->>AV: turn the user's groups into a role
    alt No group has a role
        AV-->>UI: 403
    end
    alt The user is new, and creating users is allowed
        AV->>DB: create_user, without a password
    else The user is known
        AV->>DB: update the sign-in time and role
    end
    AV-->>UI: the request continues
```

The last part runs on **every** request, so a change of group takes effect with the next token.

## Diagram 3: Checking a request

```mermaid
sequenceDiagram
    autonumber
    participant Client as Browser, tool or script
    participant AV as AuthVerifierBase
    participant DB as Database
    participant Role as Role (rbac.py)
    participant Route as API route

    Client->>AV: request
    opt Keep is read-only, and the route changes something
        AV-->>Client: 403, unless the special key was sent
    end
    alt It has a bearer token
        AV->>AV: _verify_bearer_token, by login method
    else It has an API key
        AV->>DB: get_api_key, by its hash
        DB-->>AV: tenant, creator and role
        opt KEEP_IMPERSONATION_ENABLED, and both headers were sent
            AV->>AV: use the name and role from the headers, or 401 if the key isn't an administrator's
        end
    else It has neither
        AV-->>Client: 401
    end
    AV->>Role: has_scopes, what the route needs
    alt The role doesn't allow it
        AV-->>Client: 403
    end
    AV->>Route: AuthenticatedEntity, with tenant, email and role
    Route-->>Client: answer
```

Exceptions:

- **Keycloak** normally makes the check in step "has_scopes" itself. For API keys, and with several organisations, Keep makes it.
- **`OAUTH2PROXY`** tries the API key first. If the key is missing or wrong, it uses the name and role in the headers. It doesn't look at bearer tokens.
- **`NO_AUTH`** accepts any token or key, even a made-up one. A request with neither still gets a 401.

## Diagram 4: Managing users and API keys

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant API as Keep API
    participant IM as DbIdentityManager
    participant DB as Database
    participant Sec as Secret store

    Note over Admin,Sec: Users
    Admin->>API: POST /auth/users, with name, password and role
    API->>IM: create_user
    IM->>DB: insert User, commit
    API-->>Admin: user, or 409
    Admin->>API: DELETE /auth/users/{email}
    API->>IM: delete_user
    IM->>DB: delete User, commit
    API-->>Admin: 200, also if the user didn't exist

    Note over Admin,Sec: API keys
    Admin->>API: POST /settings/apikey, with name and role
    API->>Sec: write_secret, the new key
    API->>DB: insert TenantApiKey, with a hash, commit
    alt The name is already used
        API-->>Admin: 400. See open question 2
    end
    API-->>Admin: the key
    Admin->>API: PUT /settings/apikey, to replace a key
    API->>Sec: write_secret, the new key
    API->>DB: save the new hash, commit
    API-->>Admin: the new key. The old one stops working
    Admin->>API: DELETE /settings/apikey/{name}
    API->>Sec: delete_secret
    API->>DB: mark as deleted, commit
    API-->>Admin: 200
```

## Walkthrough

### Login methods

| `AUTH_TYPE` | Who checks the password | Where the role comes from | Without a role |
|---|---|---|---|
| `NO_AUTH` (default compose file) | Nobody | Always `admin`, also for API keys with a lower role | Doesn't apply |
| `DB` | Keep | Saved with the user, copied into the token | **`admin`** |
| `OAUTH2PROXY` | A proxy in front of Keep | A header set by the proxy | 401 or 403 |
| `OIDC`, `ONELOGIN` | The login service | Groups, using a mapping in the settings | 403 with `OIDC`, 401 with `ONELOGIN` |
| `OKTA` | Okta | The token, or the first group | `noc`. If the first group isn't the name of a Keep role: 403 |
| `AUTH0` (enterprise) | Auth0 | The token | **`admin`** |
| `AZUREAD` (enterprise) | Azure AD | Two group IDs in the settings | 403 |
| `KEYCLOAK` (enterprise) | Keycloak | Client roles, or groups | 403, or 401 with several organisations |

- Users can be managed in Keep only with `DB`, `AUTH0` and `KEYCLOAK`. With the others, the request does nothing, or reports that it isn't available.
- Custom roles, groups and permissions for single items work only with `KEYCLOAK`.

### What the built-in roles allow

| Role | Allows |
|---|---|
| `admin` | Everything |
| `noc` | Reading **everything**, and running workflows |
| `webhook` | Adding and changing alerts and incidents. No reading |
| `workflowrunner` | Creating and running workflows |

"Everything" is meant literally, so give this role only to people you trust. See open question 4.

In the web app, `noc` users see only the alert pages. The API doesn't have this limit. The web app works out the role in its own way, so **the limit doesn't apply with every login method**:

| Login method | Are `noc` users limited to the alert pages? |
|---|---|
| `DB` | Yes |
| `OIDC` | Yes, if the groups are in a claim named `groups`. `KEEP_OIDC_GROUPS_CLAIM` isn't used here |
| `OAUTH2PROXY` | Only if the header contains exactly `noc` |
| `AUTH0`, `OKTA`, `ONELOGIN` | Only if the login service sends `keep_role` |
| `AZUREAD` | Only if the first entry in the `roles` claim is `noc`. The group IDs aren't used here |
| `KEYCLOAK` | No |

What a user can change is still checked by the API.

Some actions need only a read permission, so `noc` users can do them: assigning an alert to themselves, changing an alert's note, testing a tool, and changing their own password.

### Requests that aren't checked

| Request | Why it matters |
|---|---|
| `/`, `/healthcheck`, `/status`, `/providers/healthcheck` | For monitoring Keep itself |
| `/metrics/processing`, only with `KEEP_NO_AUTH_METRICS=true` | Figures about processing |
| `/metrics/dumb` | A fixed text, for testing |
| `/cel/validate`, `/providers/{type}/schema`, `/alerts/event/netdata` | No tenant data |
| `/signin` (with `DB`) | Needed to sign in |
| `/tenant` (with `NO_AUTH`) | Creates a tenant. Meant for tests |

### API keys

- Only a hash is saved in the database. The key itself is kept in the secret store.
- A key can be sent in the `X-API-KEY` header, as a password, or in the address (`?api_key=`). Addresses are often saved in logs.
- An API key acts under the name of the person who created it, for example in the activity of an alert.
- A deleted key stops working at once. Its name can't be used again.
- Replacing a deleted key (`PUT /settings/apikey`) returns a new key without an error, but that key doesn't work.

### The first user

If there are no users, Keep creates an administrator with the name and password from `KEEP_DEFAULT_USERNAME` and `KEEP_DEFAULT_PASSWORD`. **Both are `keep` by default.** Nothing asks the user to change the password. If all users are deleted, this user is created again at the next start.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `AUTH_TYPE` | `noauth` | The login method |
| `KEEP_JWT_SECRET` | Not set | Signs the tokens of Keep accounts |
| `AUTH_SESSION_TIMEOUT` | 30 days | How long the web app keeps a session |
| `KEEP_DEFAULT_API_KEYS` | Not set | API keys created at startup, as `name:role:key`. See open question 11 |
| `KEEP_FORCE_RESET_DEFAULT_PASSWORD` | `false` | At startup, gives the first user in the table the default name and password. See open question 11 |
| `KEEP_READ_ONLY`, `KEEP_READ_ONLY_BYPASS_KEY` | `false`, not set | Refuses changes, except with this key |
| `KEEP_IMPERSONATION_ENABLED` | `false` | Lets administrator keys act as another user |
| `KEEP_ALLOW_MESH_ALERT_INGESTION` | `false` | Accepts alerts without a key |
| `KEEP_CLOUDWATCH_DISABLE_API_KEY` | Not set | Changes how messages from Amazon SNS are accepted. Leave it unset unless you need it. See [question 2](../lld/identitymanager.md#open-questions) in the low-level design |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** [Class diagram](../class/identitymanager.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-16](../00-business-use-cases.md#uc-16-control-who-can-access-keep) | [`AuthenticatedEntity`, `User`, `TenantApiKey`, `Role`](../04-object-model.md#diagram-7-access-and-saved-views) | All diagrams | [`identitymanager`](../class/identitymanager.md) |

**Not shown in detail:** Keycloak's groups, roles and permissions. They are described in the [class document](../class/identitymanager.md#keycloak).

## Sources

| Element | Source |
|---|---|
| Choosing the login method | `keep/identitymanager/identitymanagerfactory.py:71` |
| Checking a request | `keep/identitymanager/authverifierbase.py:99`, `:143`, `:220` |
| Finding and checking an API key | `keep/identitymanager/authverifierbase.py:239`, `:334`, `keep/api/core/db.py:2033` |
| Read-only mode | `keep/identitymanager/authverifierbase.py:91` |
| Roles | `keep/identitymanager/rbac.py:56` |
| Sign-in with a Keep account | `keep/identitymanager/identity_managers/db/db_identitymanager.py:33`, `:54`, `keep/api/core/db.py:2049` |
| Checking its token | `keep/identitymanager/identity_managers/db/db_authverifier.py:18`, `:33` |
| No login | `keep/identitymanager/identity_managers/noauth/noauth_authverifier.py:14` |
| Proxy | `keep/identitymanager/identity_managers/oauth2proxy/oauth2proxy_authverifier.py:45` |
| OIDC | `keep/identitymanager/identity_managers/oidc/oidc_authverifier.py:78` |
| Okta | `keep/identitymanager/identity_managers/okta/okta_authverifier.py:15` |
| Auth0, Azure AD, Keycloak | `ee/identitymanager/identity_managers/auth0/auth0_authverifier.py`, `ee/identitymanager/identity_managers/azuread/azuread_authverifier.py`, `ee/identitymanager/identity_managers/keycloak/keycloak_authverifier.py` |
| Users | `keep/api/routes/auth/users.py:58`, `:70`, `:83`, `:110`, `:146` |
| API keys | `keep/api/routes/settings.py:246`, `:298`, `:326`, `:363`, `keep/api/utils/tenant_utils.py:50`, `:100`, `:177`, `:273` |
| First user | `keep/api/core/db_on_start.py:48`, `:75` |
| Web app sign-in | `keep-ui/auth.config.ts`, `keep-ui/middleware.ts` |
| Role in the web app | `keep-ui/auth.config.ts:58`, `:407`, `:498`, `keep-ui/shared/lib/oauth2proxy-auth.ts`, `keep-ui/middleware.ts:77` |
| Default compose files | `docker-compose.yml`, `docker-compose-with-auth.yml` |
| Existing tests | `tests/test_auth.py`, `tests/test_auth_new.py`, `tests/test_oidc_auth.py`, `tests/test_change_password.py`, `tests/test_settings_api.py` |

The list of unchecked requests, and what `noc` can do, come from a script that read the permission of every route.

## Inferred

- **"Addresses are often saved in logs"** is general knowledge about web servers, not something seen in the code.
- **The table about `noc` users in the web app** comes from reading the code. No login service was used.

## Open questions

Questions 1 to 6 and 9 to 11 were tested by running the project's classes on a temporary SQLite database. The rest come from reading the code.

1. **What should happen to a user's existing sign-ins when they are changed or removed?** (UC-16) This concerns `AUTH_TYPE=DB`. A new `KEEP_JWT_SECRET` ends all existing sign-ins. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
2. **Should a rejected API key name change anything?** (UC-16, UC-01) The new key is saved in the secret store before the name is checked (`keep/api/utils/tenant_utils.py:135`), and isn't removed when the name turns out to be used.
   - In the test, trying to create a key named `webhook` failed with an error, but replaced the saved copy of the shared key.
   - From then on, Keep gave a key that doesn't work to newly connected tools. Tools connected earlier weren't affected.
3. **Should the API start without `KEEP_JWT_SECRET`?** (UC-16) Always set your own long, random value, and never use the one from an example file. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
4. **What should `noc` users be able to read?** (UC-16) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
5. **Can the API be reached without going through the proxy?** (UC-16) With `OAUTH2PROXY`, make sure it can't: the default compose file opens the API's port 8080 directly. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
6. **Are these smaller points intended?** (UC-16)
   - Creating a user without a password fails with "User already exists".
   - A user can be created with a role that doesn't exist, and then can't do anything.
   - "Last used" for an API key is saved only once for each route and process, so it can be long out of date (`keep/identitymanager/authverifierbase.py:377`).
7. **How should passwords be stored?** (UC-16) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
8. **Should an administrator be able to delete or demote the last administrator?** (UC-16) Nothing prevents it.
9. **What should an API key be able to read?** (UC-16) Treat every API key as sensitive, whatever its role. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
10. **Should the shared `webhook` key be protected?** (UC-16, UC-01) The web app doesn't list it, but an administrator can name it in the API.
    - Replacing it stops all tools that use it from sending alerts.
    - In the test, after deleting it, Keep could no longer give any tool a key: the deleted entry is still found, but its secret is gone (`keep/api/utils/tenant_utils.py:301`). Alert setup and `GET /settings/webhook` would then fail, and the name can't be used again.
11. **Are these startup settings safe to use?** (UC-16)
    - `KEEP_FORCE_RESET_DEFAULT_PASSWORD` takes the first user in the table, whoever that is (`keep/api/core/db_on_start.py:73`). In the test, a `noc` user named `ann` was renamed to `keep` and got the default password, but stayed `noc`. If another user is already named `keep`, Keep fails to start.
    - One badly written entry in `KEEP_DEFAULT_API_KEYS` stops the rest of the setup, and only the log shows it (`keep/api/core/db_on_start.py:110`). In the test with a new database, no first user was created, so nobody could sign in.
