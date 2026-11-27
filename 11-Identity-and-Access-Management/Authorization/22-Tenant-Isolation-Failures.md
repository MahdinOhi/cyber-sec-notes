---
title: Tenant Isolation Failures
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - vulnerability
  - multi-tenancy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Tenant Isolation Failures

> [!info]+ Key idea
>
> A tenant isolation failure lets one customer access another customer's data or resources. In multi-tenant systems the tenant identifier must come from trusted server state and must constrain every query, cache, and log.

## Introduction

A multi-tenant application serves several organizations from one deployment. Each organization is a tenant. Tenants share infrastructure but their data must remain separate. That separation is a security boundary.

Isolation failures are severe because they expose data across organizational boundaries. They also undermine legal and contractual duties. OWASP covers related issues under broken access control and broken object level authorization.

> [!warning+] Authorized practice only
>
> Test isolation only in a lab with synthetic tenants. Never access a real tenant's data without explicit permission.

## Tenancy models

Isolation can be implemented at several levels.

1. Row-level isolation. All tenants share tables. A tenant identifier column separates rows. This is common and cost-efficient.
2. Schema-level isolation. Each tenant has its own database schema. The application selects the schema from the tenant context.
3. Database-level isolation. Each tenant has a separate database. Stronger separation, higher cost.
4. Infrastructure-level isolation. Each tenant has separate services or accounts. Strongest separation, highest cost.

Most web applications use row-level isolation. That makes correct tenant filtering essential.

## The isolation invariant

State the invariant clearly:

> A subject may read, change, or list only objects whose tenant identifier equals the subject's tenant identifier, unless an explicit and reviewed cross-tenant rule applies.

Every layer must preserve this invariant:

- Authentication binds the subject to a tenant.
- The security context carries the tenant from server state.
- Queries include the tenant condition.
- Caches include the tenant in their key.
- Logs and exports respect tenant scope.
- Background jobs carry tenant context.

> [!important]+ Never take the tenant from the client
>
> A tenant identifier in a query parameter, request body, or header is an attacker input. The server must derive the tenant from the verified session or token.

## Failure patterns

1. Missing tenant filter in a query.
2. Tenant identifier taken from a client parameter.
3. Object-level check performed after data is returned.
4. Cache key without tenant, causing one tenant to receive another's cached response.
5. Search or report endpoint that ignores tenant scope.
6. File storage paths based on predictable identifiers without tenant separation.
7. Background jobs that process all rows without tenant partitioning.
8. Logs or error messages that leak another tenant's identifiers.
9. Administrative impersonation that forgets to restore tenant scope.
10. Database views or functions that bypass application filters.

## Attack flow

```mermaid
flowchart TD
  A["User in tenant north signs in"] --> B["Server sets tenant north in session"]
  B --> C["Attacker calls endpoint with tenant=south parameter"]
  C --> D{"Server uses parameter"}
  D -- Yes --> E["Query returns south tenant data"]
  D -- No --> F["Server ignores parameter and uses session tenant"]
  F --> G["Query returns north data or nothing"]
  E --> H["Cross-tenant disclosure"]
```

Explanation: the safe path ignores the client parameter. The vulnerable path trusts it. A correct implementation also scopes the query, so even a missed parameter cannot widen access.

## Engineering fix: tenant-aware queryset

Purpose: enforce the invariant in a Django REST Framework viewset.

Prerequisites: Django with a `tenant_id` field on tenant-owned models and server-side sessions.

Dependencies: Django and DRF.

```python
# Synthetic tenant-scoped viewset, no real credentials
from rest_framework.exceptions import NotFound


class TenantScopedViewSet:
    tenant_field = "tenant_id"

    def get_queryset(self):
        tenant = self.request.user.tenant_id
        if not tenant:
            # Fail closed: no trusted tenant means no data.
            return self.model.objects.none()
        return self.model.objects.filter(**{self.tenant_field: tenant})

    def retrieve(self, request, pk=None):
        obj = self.get_queryset().filter(pk=pk).first()
        if obj is None:
            raise NotFound()
        return self.serialize(obj)
```

Explanation: `get_queryset` builds a filter from the trusted tenant. A missing tenant produces an empty queryset, not all rows. Purpose: enforce isolation for list and detail actions.

Expected output: 200 for in-tenant objects, 404 for missing or cross-tenant objects.

Common errors: calling `objects.all()` in a custom action; trusting `request.query_params["tenant"]`; adding tenant to the serializer as a writable field.

Security considerations: audit logs must include the tenant from the context, not from the object after fetch.

Limitations: custom actions and related objects need the same filter. Check every relationship traversal.

### Tenant-aware caching

```python
# Synthetic tenant-safe cache key, no real credentials
import hashlib


def cache_key(tenant_id, action, object_id):
    raw = f"{tenant_id}|{action}|{object_id}".encode("utf-8")
    return "authz:" + hashlib.sha256(raw).hexdigest()
```

Explanation: the tenant is part of the key. Without it, tenant north could receive tenant south's cached response.

Expected output: a stable key string.

Common errors: caching the entire response without tenant; using only the object identifier.

Security considerations: include the policy version in the key when decisions are cached.

Limitations: this key does not include the subject. Add it when responses are user-specific.

## Engineering fix: Express tenant middleware

```javascript
// Synthetic Express tenant scoping, no real secrets
app.use(function scopeTenant(req, res, next) {
  const tenant = req.ctx && req.ctx.tenantId;
  if (!tenant) {
    return res.status(403).json({ error: "no tenant context" });
  }
  // Ignore any client-supplied tenant value.
  delete req.query.tenantId;
  delete req.body.tenantId;
  req.store = scopedStore.forTenant(tenant);
  return next();
});

app.get("/api/documents/:id", async function (req, res) {
  const doc = await req.store.documents.findById(req.params.id);
  if (!doc) {
    return res.status(404).json({ error: "not found" });
  }
  return res.json({ id: doc.id, title: doc.title });
});
```

Explanation: the middleware derives the tenant from verified context, removes client tenant fields, and creates a tenant-scoped store. Handlers cannot accidentally query the global store.

Expected output: 403 without tenant context; 404 for objects outside the tenant; 200 for in-tenant objects.

Common errors: falling back to a default tenant; using the header value when context is missing.

Security considerations: fail closed. Log the tenant and subject on every denied request.

Limitations: a handler that imports the global store directly bypasses this pattern. Enforce it in code review and tests.

## Verification strategy

Build a two-tenant matrix with synthetic data.

| Test | Tenant | Expected |
|---|---|---|
| List objects | north | Only north objects |
| Detail object owned by south | north | 404 |
| Create with body tenant south | north | Created in north or rejected |
| Search across all objects | north | Only north results |
| Cached response reuse | south after north | South data only |
| Export job | north | North rows only |
| Audit log query | north | North events only |

Automate these cases in continuous integration. See [[30-Authorization-Testing]].

## Detection

Signals include a subject accessing objects from two tenants, report endpoints returning unexpected row counts, cache hit anomalies, and errors that mention foreign identifiers. Monitor cross-tenant access attempts as a high-severity event. See [[31-Authorization-Audit-Logging]].

## Summary

Tenant isolation is a security boundary in multi-tenant systems. State the invariant that a subject may access only objects in its tenant. Derive the tenant from verified server state, never from client input. Filter every query, include tenant in cache keys, scope jobs and exports, and test with a two-tenant matrix. Fail closed when tenant context is missing.

## Standards Mapping

OWASP API Security Top 10 API1 covers object-level authorization, which includes cross-tenant access. OWASP Top 10 A01 covers broken access control. NIST SP 800-53 family AC provides control objectives for boundary protection and access enforcement.

## Isolation Models Compared

Row-level isolation is cheap and flexible. It depends on correct query filters everywhere. Schema-level isolation reduces the chance of a missing filter because the schema is selected from context. Database-level isolation is strongest but costly. Infrastructure isolation is strongest of all.

The higher the isolation level, the fewer application mistakes can cross the boundary. The tradeoff is operational cost.

> [!important+] Row-level isolation needs a repository
>
> If every developer writes tenant filters by hand, one endpoint will miss it. Centralize the filter in a repository or query helper.

## Shared Resources

Some resources are shared across tenants: reference data, templates, and global configuration. Treat them explicitly. Mark them as shared in the data model and document why. Never make an entire table shared by accident.

## Incident Response

A suspected isolation failure needs a defined response. Identify the affected tenants, preserve logs, disable the offending access path, and determine whether data was read or changed. Notify according to policy. Forensics procedures belong in `09-Digital-Forensics/` notes.

## Common Mistakes and Misconceptions

Mistake one: deriving tenant from a request header.

Mistake two: caching responses without tenant.

Mistake three: exporting all rows in a background job.

Mistake four: assuming a single-tenant deployment will never become multi-tenant.

Mistake five: logging another tenant's identifiers in error messages.

## Review Questions

1. What is the isolation invariant?
2. Which isolation model reduces application dependency most?
3. How should shared resources be modeled?
4. What are the first steps after a suspected leak?

## Additional Practical Example: Tenant Guard

```python
# Synthetic tenant guard, no real credentials
def assert_same_tenant(context, record):
    if context is None or not context.tenant_id:
        raise PermissionError("no tenant")
    if record["tenant_id"] != context.tenant_id:
        raise PermissionError("tenant mismatch")
```

Explanation: the guard fails closed.

Expected output: `None` or an exception.

Testing: assert a cross-tenant record raises.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django queryset documentation](https://docs.djangoproject.com/en/5.2/ref/models/querysets/) — Django Software Foundation. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
