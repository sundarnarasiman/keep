# Low-level design: identitymanager

> Reverse engineered from commit `9666b720` on 2026-12-27. Checked again against commit `657b8345` on 2026-12-28.

## Summary

This is the guide for changing the code that decides who may use Keep: `keep/identitymanager`, and its enterprise part `ee/identitymanager`. It covers how a request is checked step by step, how each login method finds the role, which settings exist, what happens when something fails, and how to add a login method. The most important things to know are that each route has its own checker with its own memory, that some yes-or-no settings are switched **on** by the word `false`, that some login services must be reachable when Keep starts, and that several Keycloak functions find things by name.

Read these first:

- [Control who can access Keep](../sequence/control-access.md) for the order in which things happen, and for what each role allows.
- [Classes](../class/identitymanager.md) for how the code is organised, and what each login method supports.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `IdentityManagerFactory` | Finds the classes for `AUTH_TYPE` | Remember what it created |
| `AuthVerifierBase` | Finds out who is asking, and checks the role | Look at single items, such as one incident |
| The login methods' auth verifiers | Check a token, and turn it into a role | Sign people in. The web app does that, except for `DB` |
| `rbac.py` | Lists the four built-in roles and compares permissions | Know custom roles. Only Keycloak does |
| `BaseIdentityManager` and its classes | Manage users, groups and roles | Check the caller's role. The route does that first |
| The routes in `keep/api/routes/auth` | Check the caller, then call the identity manager | Limit the caller to their own rights |

## Diagram 1: Finding out who is asking

This is `authenticate` in `AuthVerifierBase`, after the check for read-only mode.

```mermaid
flowchart TB
    start(["Request"])
    token{"Bearer token?"}
    verify["_verify_bearer_token<br/>by login method"]
    key{"API key in the header<br/>or the address?"}
    mesh{"Alert route, and<br/>KEEP_ALLOW_MESH_ALERT_INGESTION?"}
    sns{"Sent by Amazon SNS,<br/>without a password?"}
    allow{"KEEP_CLOUDWATCH_<br/>DISABLE_API_KEY, and<br/>the CloudWatch route?"}
    basic{"Basic or Digest?"}
    check["_verify_api_key"]
    hook(["Allowed as webhook"])
    who(["AuthenticatedEntity"])
    e401(["401"])

    start --> token
    token -->|"yes"| verify --> who
    verify -.->|"not valid"| e401
    token -->|"no"| key
    key -->|"yes"| check --> who
    check -.->|"unknown key"| e401
    key -->|"no"| mesh
    mesh -->|"yes"| hook
    mesh -->|"no"| sns
    sns -->|"yes"| allow
    allow -->|"yes"| hook
    allow -->|"no"| e401
    sns -->|"no"| basic
    basic -->|"yes, the password is the key"| check
    basic -->|"no"| e401
```

- **A bearer token always wins.** If it isn't valid, an API key in the same request isn't tried.
- `Oauth2proxyAuthVerifier` replaces `authenticate`. It tries the API key first. If that fails, it uses the headers from the proxy.
- `NoAuthVerifier` accepts any token and any key as `admin`.

## Diagram 2: From a token to a role with Keycloak

This is `_verify_bearer_token` and `_authorize` in `KeycloakAuthVerifier`.

```mermaid
flowchart TB
    start(["Token"])
    decode["decode_token<br/>check the signature and end date"]
    mode{"KEYCLOAK_ROLES_<br/>FROM_GROUPS?"}
    client["Take the first client role"]
    groups["Find groups that start with the<br/>prefix and end with a role"]
    tenant["Create a tenant for<br/>each new organisation"]
    chosen{"Did the user choose<br/>an organisation?"}
    inorg["_get_role_in_org<br/>search the groups"]
    first["Use the first group"]
    uma["Ask Keycloak:<br/>route and first scope"]
    rbac["Compare with the<br/>built-in role"]
    ok(["Allowed"])
    e401(["401"])
    e403(["403"])

    start --> decode --> mode
    decode -.->|"not valid"| e401
    mode -->|"no"| client --> uma --> ok
    client -.->|"no role"| e403
    uma -.->|"refused, or any error"| e403
    mode -->|"yes"| groups --> tenant --> chosen
    chosen -->|"yes"| inorg --> rbac
    chosen -->|"no"| first --> rbac
    inorg -.->|"no role"| e401
    rbac --> ok
    rbac -.->|"not enough"| e403
```

## Algorithms

### Comparing permissions

- A route lists what it needs, such as `write:alert`. `has_scopes` checks that the role has **all** of them, either exactly or as `write:*`.
- All 190 places in `keep/api` that use `get_auth_verifier` ask for exactly one permission. This matters, because the Keycloak check only looks at the first one.
- Every permission used in a route is added to `ALL_RESOURCES`. This list is offered when a custom role is made. It contains read, write, delete and update, but not `execute`.

### How each login method finds the role

| Login method | Looks at | If several fit |
|---|---|---|
| `OIDC`, `ONELOGIN`, `OAUTH2PROXY` | Groups, compared with the settings | The strongest: `admin`, `noc`, then `webhook` |
| `AZUREAD` | Two group IDs | The strongest |
| `OKTA` | `keep_role`, `role`, then the first group | **The first group only** |
| `AUTH0` | `keep_role` | Doesn't apply |
| `KEYCLOAK`, one organisation | Client roles | The first, but only as information. Keycloak decides |
| `KEYCLOAK`, several organisations | Groups such as `keep-orga-admin` | See [below](#keycloak-with-several-organisations) |

**With Okta, the order of the groups matters.** In my test, `admin, everyone` gave the administrator role, and `everyone, admin` was refused with "Role everyone not found".

### Keycloak with several organisations

`KEYCLOAK_ROLES_FROM_GROUPS=true` turns each group into an organisation (a tenant) and a role. `/keep-orga-admin` is the role `admin` in `keep-orga`.

1. A group counts if it starts with `KEYCLOAK_GROUPS_ORG_PREFIX` and ends with a role name.
2. The last part is removed to get the organisation. If it is new, a tenant is created.
3. If the user chose an organisation in the web app, the token starts with `keepActiveTenant=<tenant id>&`, and `_get_role_in_org` finds the role from the groups.
4. If they chose none, the first group is used.

See [question 1](#open-questions) before using this mode.

### Changing things in Keycloak

`KeycloakIdentityManager` finds things by name, and the search in Keycloak normally also returns names that only contain the text:

| Function | Looks up | Protected? |
|---|---|---|
| `update_group`, `delete_group` | Group name | **No.** Takes the first result |
| `update_user`, `delete_user`, `get_user_id_by_email` | Email | **Partly.** Refuses several results, but not one wrong result |
| `create_group_policy` | Group name | **Partly**, in the same way |
| `create_user_policy` | Email | Yes. Compares the whole email |

In the test, deleting `ann@b.c`, who didn't exist, deleted `joann@b.c`.

Roles, rules ("policies") and permissions are linked by names such as `Permission for <role>`. Renaming a role in Keycloak breaks this link.

Changing a group uses the name in the request's body. The name in the address is ignored (`keep/api/routes/auth/groups.py:60`), so a group can't be renamed this way: Keep would look for a group with the new name.

## Data

| What | Where it is kept | For how long |
|---|---|---|
| `scopes`, `protected_resource` | In each auth verifier | As long as the process runs |
| `key_last_used_updates` | In each auth verifier | As long as the process runs. See [open question 6](../sequence/control-access.md#open-questions) in the sequence document |
| Public keys for OIDC | `_jwks_clients`, shared by all routes | Read again when a key is unknown |
| Public keys for Azure AD | `AzureADKeysManager`, shared by all routes | 24 hours, or until a key is unknown |
| Public keys for Auth0 | `jwks_client`, shared by all routes | Handled by PyJWT |
| Public keys for Okta, OneLogin | In each auth verifier | Handled by PyJWT |
| Tokens already seen, as hashes (Azure AD) | `saw_tokens` in each auth verifier | **Never removed**, so it keeps growing |
| Organisations (Keycloak) | `_tenants` in each auth verifier | Until `_reload_tenants` runs |
| Users | The `user` table, or the login service | Until deleted |

With OIDC, OneLogin, the proxy and Azure AD, the `user` table is only a list for display and assignment. The role is always taken from the token or header. **Azure AD doesn't update the saved role**, so after a change the list shows the old one.

**With Azure AD, the tenant is the Azure tenant ID,** taken from the token. OIDC, OneLogin and the proxy always use the fixed tenant `keep`. See [question 10](#open-questions).

## Configuration

Settings that are already explained in [the sequence document](../sequence/control-access.md#settings-that-change-this-flow) aren't repeated here.

| Login method | Required | Optional |
|---|---|---|
| All | None | `KEEP_IMPERSONATION_USER_HEADER` (`X-KEEP-USER`), `KEEP_IMPERSONATION_ROLE_HEADER` (`X-KEEP-ROLE`), `KEEP_IMPERSONATION_AUTO_PROVISION`, `KEEP_UPDATE_KEY_INTERVAL` |
| `OAUTH2PROXY` | None | `KEEP_OAUTH2_PROXY_USER_HEADER` (`x-forwarded-email`), `KEEP_OAUTH2_PROXY_ROLE_HEADER` (`x-forwarded-groups`), `KEEP_OAUTH2_PROXY_ADMIN_ROLES`, `_NOC_ROLES`, `_WEBHOOK_ROLES`, `KEEP_OAUTH2_PROXY_AUTO_CREATE_USER` |
| `OIDC` | `KEEP_OIDC_ISSUER`, `KEEP_OIDC_CLIENT_ID` | `KEEP_OIDC_AUDIENCE`, `KEEP_OIDC_GROUPS_CLAIM` (`groups`), `KEEP_OIDC_ADMIN_ROLES`, `_NOC_ROLES`, `_WEBHOOK_ROLES`, `KEEP_OIDC_JWKS_URL`, `KEEP_OIDC_AUTO_CREATE_USER` |
| `ONELOGIN` | `ONELOGIN_ISSUER`, `ONELOGIN_CLIENT_ID`, `ONELOGIN_CLIENT_SECRET` | `ONELOGIN_ADMIN_ROLE` (`keep_admin`), `ONELOGIN_NOC_ROLE` (`keep_noc`), `ONELOGIN_WEBHOOK_ROLE` (`keep_webhook`), `ONELOGIN_AUTO_CREATE_USER` |
| `OKTA` | `OKTA_DOMAIN`, `OKTA_ISSUER`, `OKTA_CLIENT_ID`, `OKTA_CLIENT_SECRET` | `OKTA_AUDIENCE` (the client ID), `OKTA_JWKS_URL` (made from the issuer) |
| `AUTH0` | `AUTH0_DOMAIN`, and `AUTH0_AUDIENCE` if the tokens name an audience. To manage users: `AUTH0_MANAGEMENT_DOMAIN`, `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET` | `AUTH0_DB_NAME` (`keep-users`) |
| `AZUREAD` | `KEEP_AZUREAD_TENANT_ID`, `KEEP_AZUREAD_CLIENT_ID`, `KEEP_AZUREAD_ADMIN_GROUP_ID`, `KEEP_AZUREAD_NOC_GROUP_ID` | None |
| `KEYCLOAK` | `KEYCLOAK_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET`, and `KEYCLOAK_ADMIN_USER` with `KEYCLOAK_ADMIN_PASSWORD` | `KEYCLOAK_VERIFY_CERT` (`true`), `KEYCLOAK_ROLES_FROM_GROUPS` (`false`), `KEYCLOAK_GROUPS_CLAIM` (`groups`), `KEYCLOAK_GROUPS_CLAIM_ADMIN`, `_NOC`, `_WEBHOOK`, `KEYCLOAK_GROUPS_ORG_PREFIX` (`keep`), `KEYCLOAK_GROUPS_SEPERATOR` (`-`, spelled this way in the code), `KEYCLOAK_ABAC_ENABLED`, `SKIP_KEYCLOAK_ONSTART` |

- **The identity manager checks some of these settings, not only the auth verifier.** Keep creates it at startup, so both classes must be satisfied.
- **Without `AUTH0_AUDIENCE`,** Keep still starts. In the test, a token with an audience was then refused with "Invalid audience".
- **An issuer that ends in `/` doesn't work with Okta or OneLogin.** Keep removes the last `/` from the setting, but then compares it with the whole issuer in the token. In the test with Okta, such a token was refused. OIDC compares the issuer as it was written.

### Settings where `false` means `true`

`config()` returns text, and any text counts as "yes". For these settings, the word `false` therefore switches the option **on**:

| Setting | Without it | With `false` |
|---|---|---|
| `KEEP_OAUTH2_PROXY_AUTO_CREATE_USER` | Users are created | Users are still created |
| `ONELOGIN_AUTO_CREATE_USER` | Users are created | Users are still created |

Setting them to an empty value does switch them off. `OidcAuthVerifier` already compares with `"true"`, and can serve as the example for a fix.

`KEEP_UPDATE_KEY_INTERVAL` has a similar problem: a number set in the environment stays text. Every later use of a key then logs "Failed to update API Key last used", but the request still works.


## Error handling

| Situation | Answer | Note |
|---|---|---|
| Unknown `AUTH_TYPE` | Keep doesn't start | `NotImplementedError` |
| A needed package is missing | Keep doesn't start | **The same message**, "not implemented". The real cause is hidden |
| A required setting is missing | Keep doesn't start | The message names the setting |
| Azure AD or Keycloak can't be reached at startup | Keep doesn't start | Azure AD's keys are read when the file is loaded, and `KeycloakIdentityManager` signs in when it is created |
| Unexpected error while checking a token | 401 | Logged |
| No group with a role: OIDC, Azure AD | 403 | |
| No group with a role: OneLogin | **401** | The 403 is caught and changed. The web app signs the user out |
| No fitting group: Keycloak, several organisations | 401 | |
| Keycloak can't be reached later | 401 or 403 | Nobody is let in by mistake |
| Impersonating with an unknown role | 403 | With auto-provisioning, the user is created anyway |
| Impersonating with auto-provisioning | 401, except with `DB` | Only `DbAuthVerifier` has `_provision_user` |

**401 and 403 aren't interchangeable.** The web app signs people out on 401. If the real problem is a missing role, they sign in again, get 401 again, and never see why. A comment in `KeycloakAuthVerifier` describes this problem.

## Concurrency and speed

- **Two first requests at the same time.** With OIDC, OneLogin, Azure AD and the proxy, a request first checks whether the user exists, and then creates them. If two do this together, the second fails. For OIDC, I forced this in a test, and the second request got a 401, although the token was valid.
- **Work for each request.** With OIDC, one check makes four reads and one write in the database. By reading the code, Keycloak needs two web requests: one for its public key and, with one organisation, one for the decision.
- **Web requests at startup.** With Auth0, every route reads the same address again: 191 requests for 190 routes in the test, one after the other. The value read by each route isn't used, except the one read when the file is loaded. Azure AD makes one request, because its keys are shared.
- **A new organisation in Keycloak.** Each route has its own list. If one route has created the organisation, another route that doesn't know it yet stores an empty ID, because `create_tenant` returns nothing for a tenant that already exists. In the test, that route then answered 401 each time the organisation was chosen, until a request without a chosen organisation refreshed the list.

## Extension points

### Adding a login method

For `AUTH_TYPE=foo`:

1. Create `keep/identitymanager/identity_managers/foo/` with `__init__.py`, `foo_authverifier.py` and `foo_identitymanager.py`.
2. In the first file, write `FooAuthVerifier`, based on `AuthVerifierBase`, with `_verify_bearer_token`.
3. In the second, write `FooIdentityManager` (it is created once at startup, and again for each request that manages users), based on `BaseIdentityManager`, with `get_users`, `create_user`, `delete_user` and `get_auth_verifier`.
4. Add the login to the web app, in `keep-ui/auth.config.ts`.
5. Add the name to `IdentityManagerTypes`. This isn't needed to make it work, but the list is where people look.

**Watch out for:**

- **The factory takes the first fitting class name in alphabetical order, including imported ones.** In the test, a new `LdapIdentityManager` that imported `DbIdentityManager` was ignored, and Keep used `DbIdentityManager`. `AzureadIdentityManager` does the same import, and works only because A comes before D. Import the module instead of the class to avoid this.
- **Don't make web requests in `__init__`.** It runs about 190 times. `OidcAuthVerifier` waits until the first token, and shares the result.
- Let `HTTPException` through before a general `except`, or a 403 turns into a 401.
- Check the issuer and the audience of a token, as well as its signature.

### Other changes

| To add | Where | Watch out for |
|---|---|---|
| A permission | `get_auth_verifier(["verb:thing"])` in the route | Without a colon, Keep doesn't start. `noc` gets every new `read:` permission automatically |
| A built-in role | A class in `rbac.py`, plus `Roles` and `get_role_by_role_name` | All three are needed, or listing roles fails with 403 |
| A route that needs no particular permission | Nothing suitable exists | With Keycloak and one organisation, a route with an empty list always answers 403 |
| A route that needs two permissions | Not safe with Keycloak | Only the first is checked |

## Tests

| Area | Tests |
|---|---|
| API keys, impersonation, proxy, alerts without a key | `tests/test_auth.py` |
| Auth0 with several organisations, Keycloak without a role | `tests/test_auth_new.py` |
| OIDC, 14 tests | `tests/test_oidc_auth.py` |
| Changing passwords and roles with `DB` | `tests/test_change_password.py` |
| A real Keycloak server | `test_keycloak_sanity` in `tests/test_auth.py`: one request to `/providers` |

**No tests were found for:** Okta, OneLogin, Azure AD, Keycloak with several organisations, anything in `KeycloakIdentityManager` that changes users, groups, roles or permissions, `KEEP_READ_ONLY`, `KEEP_CLOUDWATCH_DISABLE_API_KEY`, or how the factory picks a class. Add tests before changing any of these.

```bash
poetry run pytest tests/test_auth.py tests/test_auth_new.py tests/test_oidc_auth.py tests/test_change_password.py --non-integration
```

## Before you change something

1. **Test what must be refused, not only what must work.** Nobody reports it when too much is allowed.
2. **Test with names that resemble each other.**
3. **Check every login method.** `OidcAuthVerifier`, `OneLoginAuthVerifier` and `Oauth2proxyAuthVerifier` contain nearly the same code three times, so a fix in one doesn't reach the others.
4. **Remember that memory isn't shared**, neither between routes nor between processes.
5. **Settings are read when Keep starts.** A change needs a restart. `KEEP_JWT_SECRET` and `KEEP_CLOUDWATCH_DISABLE_API_KEY` are read for each request, but still come from the environment of the running process.

## Traceability

**Previous:** [Classes: identitymanager](../class/identitymanager.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-16](../00-business-use-cases.md#uc-16-control-who-can-access-keep) | [`IdentityManagerFactory`](../class/identitymanager.md#diagram-1-choosing-the-login-method), [`AuthVerifierBase`, `Role`](../class/identitymanager.md#diagram-2-checking-requests), [`BaseIdentityManager`](../class/identitymanager.md#diagram-3-managing-users) | [Who is asking](#diagram-1-finding-out-who-is-asking), [Keycloak](#diagram-2-from-a-token-to-a-role-with-keycloak), [algorithms](#algorithms), [settings](#configuration), [adding a login method](#adding-a-login-method) | `keep/identitymanager`, `ee/identitymanager` |

**Not covered:** the functions for API keys in `keep/api/utils/tenant_utils.py`, and sign-in in the web app. Both are part of UC-16. They are described in [Control who can access Keep](../sequence/control-access.md#api-keys), but have no low-level design.

## Sources

| Element | Source |
|---|---|
| Finding out who is asking | `keep/identitymanager/authverifierbase.py:143`, `:239` |
| Alerts without a key | `keep/identitymanager/authverifierbase.py:262`, `:286` |
| API key and impersonation | `keep/identitymanager/authverifierbase.py:334`, `:426`, `:439` |
| Interval for "last used" | `keep/identitymanager/authverifierbase.py:87`, `:372` |
| List of permissions | `keep/identitymanager/authverifierbase.py:28`, `:67` |
| Comparing permissions | `keep/identitymanager/rbac.py:34`, `:79` |
| Finding a class, hidden errors | `keep/identitymanager/identitymanagerfactory.py:130`, `:138` |
| Proxy | `keep/identitymanager/identity_managers/oauth2proxy/oauth2proxy_authverifier.py:30`, `:45`, `:137` |
| OIDC | `keep/identitymanager/identity_managers/oidc/oidc_authverifier.py:24`, `:95`, `:190`, `:214` |
| OneLogin | `keep/identitymanager/identity_managers/onelogin/onelogin_authverifier.py:22`, `:101`, `:159` |
| Okta | `keep/identitymanager/identity_managers/okta/okta_authverifier.py:66` |
| Auth0 | `ee/identitymanager/identity_managers/auth0/auth0_authverifier.py:52`, `:71`, `:93` |
| Azure AD | `ee/identitymanager/identity_managers/azuread/azuread_authverifier.py:92`, `:126`, `:153`, `:304` |
| Keycloak, organisations | `ee/identitymanager/identity_managers/keycloak/keycloak_authverifier.py:147`, `:183`, `:241`, `:254`, `:301` |
| Keycloak, checking | `ee/identitymanager/identity_managers/keycloak/keycloak_authverifier.py:51`, `:205`, `:321`, `:348`, `:362` |
| Keycloak, users and groups | `ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:472`, `:492`, `:1128`, `:1169` |
| Settings checked by the identity managers | `keep/identitymanager/identity_managers/okta/okta_identitymanager.py:28`, `keep/identitymanager/identity_managers/onelogin/onelogin_identitymanager.py:28`, `ee/identitymanager/identity_managers/auth0/auth0_utils.py:7`, `ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:53` |
| Identity manager created at startup | `keep/api/api.py:337` |
| Creating a tenant | `keep/api/core/db.py:6035`, `keep/api/config.py:77` |
| `config()` | `keep/api/core/config.py:9` |
| Routes for users, groups, roles and permissions | `keep/api/routes/auth/users.py`, `keep/api/routes/auth/groups.py`, `keep/api/routes/auth/roles.py`, `keep/api/routes/auth/permissions.py` |
| Signing out on 401 | `keep-ui/shared/api/ApiClient.ts:78` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on searching the test files for the names.
- **How Keycloak searches, and what it does without a list of roles,** comes from reading its source code for version 24.0.4, not from running a server. Keep's own image uses the latest Phase Two version, which could differ.

## Open questions

Questions 1 to 8 were tested, and question 10 in part, by running the project's classes on a temporary SQLite database, with made-up tokens and with stand-ins for the login services. More questions are in [Classes](../class/identitymanager.md#open-questions) and in [Control who can access Keep](../sequence/control-access.md#open-questions).

1. **How well are organisations separated with Keycloak?** (UC-16) This matters only with `KEYCLOAK_ROLES_FROM_GROUPS=true`. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
2. **When should CloudWatch messages need a key?** (UC-16, UC-02) Leave `KEEP_CLOUDWATCH_DISABLE_API_KEY` unset unless you need it. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
3. **Can the wrong user be changed or deleted?** (UC-16) With Keycloak, `get_user_id_by_email` accepts a single result, even if it is a different email (`ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:493`).
4. **Does removing one role from a group remove all of them?** (UC-16) For Keycloak, `update_group` sends the role to remove in the address instead of the body (`ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:1169`). In the test, the body was empty. According to Keycloak's source code, all of the group's Keep roles are then removed, including the ones that should stay.
5. **Should a missing role sign OneLogin users out?** (UC-16) They get 401 instead of 403 (`keep/identitymanager/identity_managers/onelogin/onelogin_authverifier.py:159`), and can end up signing in again and again.
6. **Should Okta use all groups?** (UC-16) Only the first counts, so an administrator can be refused, depending on the order.
7. **Should a user be created if the rest fails?** (UC-16) With Keycloak, `POST /auth/users` without `groups` creates the user, and then answers with a server error (`ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:472`). Trying again gives "already exists".
8. **Should new organisations work at once on every route?** (UC-16) See [Concurrency and speed](#concurrency-and-speed). Users may see some pages work and others sign them out.
9. **Are all parts of a Keycloak token checked?** (UC-16) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
10. **Does Azure AD work with a new database?** (UC-16) In the test, the user belonged to the tenant with the Azure tenant ID. From reading the code:
    - Nothing creates that tenant in the `tenant` table, and `on_starting` doesn't create `keep` for this login method either (`keep/api/config.py:77`). 33 columns in other tables refer to `tenant`, so MySQL and PostgreSQL should refuse to save most data. SQLite doesn't check this. It wasn't tested with MySQL or PostgreSQL.
    - Tools, workflows and dashboards set up from files belong to `keep`, so users who sign in with Azure AD wouldn't see them.
11. **Should Keep start when the login service is down?** (UC-16) With Azure AD and Keycloak it doesn't, so a short outage during a restart also stops alerts from being received.
