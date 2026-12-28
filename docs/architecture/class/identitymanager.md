# Classes: identitymanager

> Reverse engineered from commit `1e761a42` on 2026-12-27. Checked again against commit `9dae78c5` on 2026-12-28.

## Summary

The `keep/identitymanager` module decides who may use Keep and what they may do. Every login method consists of two classes: an "auth verifier", which checks each request, and an "identity manager", which manages users, groups and roles. `IdentityManagerFactory` finds both by name, using the `AUTH_TYPE` setting. There are nine login methods, six in `keep` and three in the enterprise folder `ee`. Only Keycloak supports groups, custom roles and permissions for single items.

This document shows how the code is organised. For the order in which things happen, see [Control who can access Keep](../sequence/control-access.md).

## Diagram 1: Choosing the login method

```mermaid
classDiagram
    class IdentityManagerFactory {
        +get_identity_manager(tenant_id)$ BaseIdentityManager
        +get_auth_verifier(scopes)$ AuthVerifierBase
        -_load_manager(manager_type, manager_class)$
    }
    class AuthVerifierBase {
        +list scopes
        +bool read_only
        +bool impersonation_enabled
        +authenticate(request, api_key, authorization, token) AuthenticatedEntity
        +authorize(authenticated_entity)
        -_verify_bearer_token(token)* AuthenticatedEntity
        -_verify_api_key(request, api_key) AuthenticatedEntity
        -_authorize(authenticated_entity)
        -_provision_user()
    }
    class BaseIdentityManager {
        <<abstract>>
        +string tenant_id
        +on_start(app)
        +get_users()* list~User~
        +create_user()* User
        +delete_user()*
        +update_user()
        +get_auth_verifier(scopes)* AuthVerifierBase
        +get_roles() list~Role~
        +get_user_permission_on_resource_type() list
    }
    class AuthenticatedEntity {
        +string tenant_id
        +string email
        +string api_key_name
        +string role
    }

    IdentityManagerFactory ..> AuthVerifierBase : finds and creates
    IdentityManagerFactory ..> BaseIdentityManager : finds and creates
    BaseIdentityManager ..> AuthVerifierBase : can also create
    AuthVerifierBase ..> AuthenticatedEntity : answers with
```

In all diagrams, `$` marks a member that belongs to the class itself instead of one object, `*` marks a method that each login method must supply, `-` marks an internal method, and parameter lists are shortened.

## Diagram 2: Checking requests

```mermaid
classDiagram
    class AuthVerifierBase
    class NoAuthVerifier {
        -_verify_bearer_token(token)
        -_verify_api_key(request, api_key)
    }
    class DbAuthVerifier {
        -_verify_bearer_token(token)
        -_provision_user()
    }
    class Oauth2proxyAuthVerifier {
        +dict role_mappings
        +authenticate()
    }
    class OidcAuthVerifier {
        +dict role_mappings
        -_verify_bearer_token(token)
    }
    class KeycloakAuthVerifier {
        +string protected_resource
        +dict keycloak_roles
        -_verify_bearer_token(token)
        -_authorize(authenticated_entity)
    }
    class Role {
        +get_name()$ string
        +has_scopes(scopes)$ bool
    }
    class Admin {
        +list SCOPES
    }
    class Noc {
        +list SCOPES
    }
    class Webhook {
        +list SCOPES
    }
    class WorkflowRunner {
        +list SCOPES
    }

    AuthVerifierBase <|-- NoAuthVerifier
    AuthVerifierBase <|-- DbAuthVerifier
    AuthVerifierBase <|-- Oauth2proxyAuthVerifier
    AuthVerifierBase <|-- OidcAuthVerifier
    AuthVerifierBase <|-- KeycloakAuthVerifier
    AuthVerifierBase ..> Role : asks what is allowed
    Role <|-- Admin
    Role <|-- Noc
    Role <|-- Webhook
    Role <|-- WorkflowRunner
```

These are five of the nine. `OktaAuthVerifier`, `OneLoginAuthVerifier`, `Auth0AuthVerifier` and `AzureadAuthVerifier` work like `OidcAuthVerifier`: they check a signed token from a login service.

## Diagram 3: Managing users

```mermaid
classDiagram
    class BaseIdentityManager {
        <<abstract>>
    }
    class DbIdentityManager {
        +on_start(app)
        +create_user()
        +update_user()
        +delete_user()
    }
    class AzureadIdentityManager {
        +DbIdentityManager db_identity_manager
        +get_users()
    }
    class OidcIdentityManager {
        +get_users()
    }
    class KeycloakIdentityManager {
        +on_start(app)
        +create_user()
        +update_user()
        +create_group()
        +update_group()
        +delete_group()
        +create_role()
        +update_role()
        +delete_role()
        +create_permissions(permissions)
        +get_user_permission_on_resource_type()
    }
    class User {
        +string email
        +string role
        +list~Group~ groups
    }
    class Group {
        +string name
        +list roles
        +list members
    }
    class ResourcePermission {
        +string resource_id
        +string resource_type
        +list~PermissionEntity~ permissions
    }
    class PermissionEntity {
        +string id
        +string type
    }

    BaseIdentityManager <|-- DbIdentityManager
    BaseIdentityManager <|-- AzureadIdentityManager
    BaseIdentityManager <|-- OidcIdentityManager
    BaseIdentityManager <|-- KeycloakIdentityManager
    AzureadIdentityManager "1" *-- "1" DbIdentityManager : reads users
    KeycloakIdentityManager ..> Group : manages
    KeycloakIdentityManager ..> ResourcePermission : manages
    User "0..*" o-- "0..*" Group
    ResourcePermission "1" *-- "0..*" PermissionEntity : who may use it
```

`User`, `Group` and `ResourcePermission` are what the API sends and receives. The `User` table has the same name, but is a different class.

## Walkthrough

### IdentityManagerFactory

- For `AUTH_TYPE=db`, it imports `db_authverifier` and `db_identitymanager`, first from `keep`, then from `ee`. In each file, it takes the first class whose name contains the right word, in alphabetical order.
- Old names still work: `NO_AUTH`, `SINGLE_TENANT` and `MULTI_TENANT`. Upper and lower case don't matter.
- An unknown name stops Keep from starting, with a `NotImplementedError`.
- `IdentityManagerTypes` doesn't list Azure AD, although `AUTH_TYPE=azuread` works.

### Two lifetimes

- **Auth verifiers** are created once for each route, when Keep starts, so there are almost 200 of them in each process. What they remember, such as when an API key was last used, is separate for each route.
- **Identity managers** are created for each use. The one created at startup also runs `on_start`, which can add routes: `/signin` for `DB`, `/tenant` for `NO_AUTH`, and `/auth/user/orgs` for Keycloak with `KEYCLOAK_ROLES_FROM_GROUPS=true`.

### What each login method supports

| | Users | Groups, custom roles | Permissions for single items |
|---|---|---|---|
| `DbIdentityManager` | Add, change, delete | No | No |
| `Auth0IdentityManager` | Add, change, delete, in Auth0 | No | No |
| `KeycloakIdentityManager` | Add, change, delete, in Keycloak | Yes | Yes |
| `Oauth2proxyIdentityManager`, `AzureadIdentityManager` | List only | No | No |
| `OidcIdentityManager`, `OktaIdentityManager`, `OneLoginIdentityManager` | Not in Keep | No | No |
| `NoAuthIdentityManager` | Not in Keep | No | No |

**Unsupported actions don't all behave in the same way:**

| Action | `DB`, `AUTH0`, `AZUREAD`, `OAUTH2PROXY`, `NO_AUTH` | OIDC, Okta, OneLogin |
|---|---|---|
| Create a role | Looks successful, but nothing is saved | The same |
| Change a role | Server error | Server error |
| Delete a role | Server error | Looks successful, but nothing happens |
| Create, change or delete a group | Server error | Looks successful, but nothing happens |
| Limit an item to certain users | **Answers "Permissions created successfully", but nothing is saved** | The same |

The server errors happen because `BaseIdentityManager` doesn't have these methods. Users are a separate case:

- With OIDC, Okta and OneLogin, creating a user is answered with "User management is disabled", but with a success code.
- With Azure AD, the proxy and `NO_AUTH`, creating a user looks successful, but does nothing. Deleting one with Azure AD causes a server error.

The web app offers groups, custom roles and permissions only for Keycloak, so this affects API users.

### Keycloak

At startup, `on_start` copies Keep's routes, permissions and the four built-in roles to the Keycloak server. `SKIP_KEYCLOAK_ONSTART=true` turns this off. For each request, Keycloak then decides whether it is allowed. API keys, and setups with several organisations, use Keep's own roles instead.

`create_permissions` can limit a saved view or an incident to certain users or groups. Two things are worth knowing:

- Don't rely on the limit to keep something secret. The [security details](../README.md#security-details) are kept out of this public document.
- **No permission at all means everything is allowed.** `get_user_permission_on_resource_type` returns an empty list, and its callers read that as "no limits".

### Unused code

- `check_permission` in `BaseIdentityManager` and `authorize_resource` in `KeycloakAuthVerifier` have no callers.
- `delete_resource` has no callers either.
- `KeycloakIdentityManager.RESOURCES` is empty, so the part of `on_start` that prepares single items does nothing. `KEYCLOAK_ABAC_ENABLED`, which turns this part on, therefore has no effect.
- `keep_controlled_keycloak` and `keycloak_id_connection` in `KeycloakIdentityManager` are set, but never read.

## Traceability

**Previous:** [Control who can access Keep](../sequence/control-access.md) · **Next:** [Low-level design](../lld/identitymanager.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-16](../00-business-use-cases.md#uc-16-control-who-can-access-keep) | [Signing in](../sequence/control-access.md#diagram-1-signing-in-with-a-keep-account), [external service](../sequence/control-access.md#diagram-2-signing-in-with-an-external-service), [checking a request](../sequence/control-access.md#diagram-3-checking-a-request), [managing users and keys](../sequence/control-access.md#diagram-4-managing-users-and-api-keys) | [`IdentityManagerFactory`](#diagram-1-choosing-the-login-method), [`AuthVerifierBase`, `Role`](#diagram-2-checking-requests), [`BaseIdentityManager`](#diagram-3-managing-users) | [`identitymanager`](../lld/identitymanager.md) |

Every other use case also relies on `AuthVerifierBase`, because it checks almost all requests. It is marked as supporting for them.

**Participants not shown as classes:** the functions for API keys in `keep/api/utils/tenant_utils.py`, the routes, and NextAuth in the web app. The secret store is described in [`providers`](providers.md#diagram-4-credentials-and-queue-readers).

## Sources

| Element | Source |
|---|---|
| `IdentityManagerFactory`, `IdentityManagerTypes` | `keep/identitymanager/identitymanagerfactory.py:31`, `:16` |
| Finding a class | `keep/identitymanager/identitymanagerfactory.py:87` |
| `AuthVerifierBase` | `keep/identitymanager/authverifierbase.py:43` |
| `BaseIdentityManager` | `keep/identitymanager/identitymanager.py:31` |
| `AuthenticatedEntity` | `keep/identitymanager/authenticatedentity.py:8` |
| Roles | `keep/identitymanager/rbac.py:28`, `:56`, `:62`, `:69`, `:74` |
| Keep accounts | `keep/identitymanager/identity_managers/db/db_authverifier.py:13`, `keep/identitymanager/identity_managers/db/db_identitymanager.py:20` |
| No login | `keep/identitymanager/identity_managers/noauth/noauth_authverifier.py:14`, `keep/identitymanager/identity_managers/noauth/noauth_identitymanager.py:11` |
| Proxy | `keep/identitymanager/identity_managers/oauth2proxy/oauth2proxy_authverifier.py:19` |
| OIDC, Okta, OneLogin | `keep/identitymanager/identity_managers/oidc/oidc_authverifier.py:78`, `keep/identitymanager/identity_managers/okta/okta_authverifier.py:15`, `keep/identitymanager/identity_managers/onelogin/onelogin_authverifier.py:14` |
| Auth0 | `ee/identitymanager/identity_managers/auth0/auth0_authverifier.py:60`, `ee/identitymanager/identity_managers/auth0/auth0_identitymanager.py:17` |
| Azure AD | `ee/identitymanager/identity_managers/azuread/azuread_authverifier.py:137`, `ee/identitymanager/identity_managers/azuread/azuread_identitymanager.py:12` |
| Keycloak | `ee/identitymanager/identity_managers/keycloak/keycloak_authverifier.py:48`, `ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:30` |
| `User`, `Group`, `ResourcePermission` | `keep/api/models/user.py:14`, `:6`, `:45` |
| Routes for users, groups, roles, permissions | `keep/api/routes/auth/users.py:58`, `keep/api/routes/auth/groups.py:23`, `keep/api/routes/auth/roles.py:26`, `keep/api/routes/auth/permissions.py:39` |
| What the base class offers | `keep/identitymanager/identitymanager.py:186`, `:283` |
| Startup | `keep/api/api.py:337` |
| What the web app offers | `keep-ui/app/(keep)/settings/settings.client.tsx:61` |
| Existing tests | `tests/test_auth.py`, `tests/test_auth_new.py`, `tests/test_oidc_auth.py`, `tests/test_change_password.py` |

## Inferred

- **"Unused code"** is based on searching for the names in `keep`, `ee`, `scripts` and `tests`.
- **The table of unsupported actions** comes from comparing the methods of all nine classes with the routes. The requests themselves weren't sent.
- **How a real Keycloak server answers** wasn't checked. The tests used a small stand-in that finds groups by part of their name. As far as I know, Keycloak does the same by default.

## Open questions

Questions 1 to 5 and 7 were tested by running the project's classes or methods. For Keycloak, a small stand-in took the place of the server. More questions, including those about tokens and secrets, are in [Control who can access Keep](../sequence/control-access.md#open-questions).

1. **Does changing a user's role with Keycloak work completely?** (UC-16) After lowering a role, check the user's roles in Keycloak itself. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
2. **Can the wrong group be changed or deleted?** (UC-16) Groups are looked up by searching for the name, and the first result is used (`ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:1191`). In the test, deleting the group `ops` deleted `devops`. `update_group` works in the same way.
3. **Should saving permissions again remove them?** (UC-16) If nothing has changed, `create_permissions` finds no new rules and saves an empty list (`ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:818`). In the test, saving the same permission twice removed the user from it. The user could then lose access to the item, or see everything if it was their only permission.
4. **Should a user be able to leave their last group?** (UC-16) An empty list of groups is ignored, so the last group stays.
5. **Should unsupported actions give a clear answer?** (UC-16) See [the list above](#what-each-login-method-supports). Deleting a Keycloak role that has no rule attached also causes a server error.
6. **Should "no permissions" mean "everything"?** (UC-16, UC-07, UC-11) An administrator who removes a user's last permission may expect the opposite.
7. **Should Keycloak names other than `keep` work?** (UC-16) Two places expect certain names, so the lists of users and groups can lack their roles:
   - `get_user_current_role` looks for the client under the name of the realm (`ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:512`). In the test, with a realm `company` and a client `keep`, an administrator was shown without a role.
   - `get_groups` always looks for a client named `keep` (`ee/identitymanager/identity_managers/keycloak/keycloak_identitymanager.py:651`).
   - Keep's documentation gives `keep` as the default for both names, but doesn't say that other names cause this.
