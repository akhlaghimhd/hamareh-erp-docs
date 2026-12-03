# ADD — Token vs Request Context (F4)

- **Version:** 1.1
- **Date:** 2026-08-29 / amended 2026-12-03
- **Status:** Approved
- **Layer concern:** **Layer 4 — Identity & Access Core** (not Layer 2 SaaS Admin)
- **Related:** Law 4.4, LoadUserScopesMiddleware, AuthenticationService, Tenant Isolation v1.2

---

## 1. Decision

| Concern | Source of truth | Carrier |
|---------|-----------------|--------|
| **Authentication** (who is the user?) | Sanctum personal access token | `Authorization: Bearer` |
| **Tenant binding** (which tenant?) | Request header + DB membership check | `X-Tenant-ID` + `tenant_users` |
| **Authorization** (roles, permissions, scopes) | **Database at request time** | `LoadUserScopesMiddleware` → ScopeContext |

**Forbidden:** Treating roles, permissions, or scopes embedded in the login response, JWT claims, or client-supplied headers/body as authoritative for access control.

## 2. Token responsibilities (Sanctum)

Token proves **identity** (and optional tenant ability hint). It does **not** store the live role/permission/scope set for enforcement.

Login response may include a **snapshot** `security_context` for the client UI only. That snapshot is informational and may become stale.

## 3. Request Context lifecycle

1. `TenantContextMiddleware` — validates `X-Tenant-ID`, membership, sets RLS `app.current_tenant_id`.
2. `auth:sanctum` — resolves authenticated user from token.
3. `LoadUserScopesMiddleware` — **reloads from DB** scopes, roles, permissions.
4. Fills ScopeContext / container bindings.
5. `RequirePermission` evaluates permission codes from **DB** (optional tenant-tagged cache).

## 4. Rules

1. Role/permission/scope changes take effect on the **next request** after DB commit (and cache invalidation if used).
2. Clients must not send roles/scopes for authorization.
3. Background jobs rebuild Tenant + Scope context from DB (or trusted payload loaded from DB at enqueue).

## 5. Implementation references

- `AuthenticationService.php`
- `LoadUserScopesMiddleware.php`
- `RequirePermission.php`
- `ScopeAccessGuard` / `ScopeScoped` / `TenantScoped`

## 6. Test expectation

- After revoking a permission in DB, the **same** token is denied on the next API call (F4 regression).

**Changelog:** v1.1 — corrected layer label to L4; aligned wording with Law 4.4 / Tenant Isolation v1.2.
