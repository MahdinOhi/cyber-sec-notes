---
title: Tenant-Aware Authorization
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - engineering
  - multi-tenancy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Tenant-Aware Authorization

> [!info]+ Key idea
>
> Tenant-aware authorization makes the tenant an input to every decision and every query. The tenant comes from verified server state, and it scopes data, caches, jobs, and logs.

## Introduction

A multi-tenant system needs authorization that understands tenants. Function-level checks say what a role may do. Tenant-aware checks say which customer's data the role may act on.

The topic overlaps with [[22-Tenant-Isolation-Failures]]. That note explains the vulnerability. This note explains the engineering pattern.

> [!important]+ One invariant
>
> An object is visible to a subject only when the object's tenant equals the subject's tenant, unless a reviewed cross-tenant rule applies. Every layer must preserve this invariant.

## Architecture

Tenant awareness starts at authentication. When a subject signs in, the system binds the subject to a tenant and stores it in the session or token. Middleware builds a security context that includes the tenant. Every downstream component reads the tenant from that context.

```mermaid
flowchart TD
  A["Subject signs in"] --> B["Verify credentials and resolve tenant"]
  B --> C["Store tenant in server-side session"]
  C --> D["Middleware builds immutable context with tenant"]
  D --> E["Permission middleware checks function"]
  E --> F["Handler builds tenant-scoped query"]
  F --> G["Data store returns rows in tenant only"]
  G --> H["Cache key includes tenant"]
  H --> I["Audit log records tenant and subject"]
```

Explanation: the tenant flows from authentication to storage and logging. Each hop uses the same value.

## Tenant context sources

The tenant must come from a trusted source.

- Server-side session created after authentication.
- Verified token claim, validated for signature, issuer, audience, and expiry.
- Directory or membership record that maps a subject to a tenant.

Untrusted sources include query parameters, request headers, body fields, and cookies that are not signed.

> [!warning+] Ignore client tenant hints
>
> A user may legitimately switch tenants. Implement switching as a verified server-side flow that records the active tenant in the session. Do not accept a tenant value on each request.

## Scoping data access

### Query-level scoping

Add the tenant condition to every query that touches tenant data.

```sql
-- Synthetic tenant-scoped query
SELECT id, title
FROM document
WHERE id = %(document_id)s
  AND tenant_id = %(context_tenant_id)s;
```

Purpose: prevent cross-tenant reads at the data layer.

Prerequisites: a lab database with a `tenant_id` column.

Explanation: `context_tenant_id` comes from the server-side context. A modified object identifier cannot widen the result.

Expected output format: zero or one row.

Common errors: taking the tenant from the request; fetching all rows and filtering in Python.

Security considerations: use parameterized statements. Add an index on `tenant_id` for performance.

Limitations: this query protects one table. Related tables need the same condition.

### Repository pattern

A tenant-scoped repository removes the need for every developer to write the filter.

```python
# Synthetic tenant-scoped repository, no real credentials
class TenantRepository:
    def __init__(self, tenant_id, model):
        if not tenant_id:
            raise ValueError("tenant is required")
        self.tenant_id = tenant_id
        self.model = model

    def base(self):
        return self.model.objects.filter(tenant_id=self.tenant_id)

    def get(self, object_id):
        return self.base().filter(pk=object_id).first()

    def list(self):
        return list(self.base().all())
```

Explanation: the constructor requires a tenant. Purpose: make it hard to query without scope.

Expected output: only rows in the configured tenant.

Common errors: exposing `model.objects` directly; allowing an empty tenant.

Security considerations: log repository creation for audit. Do not cache a repository across requests with different tenants.

Limitations: custom queries can bypass the repository. Enforce use in code review.

## Tenant-aware caching

Caches must include the tenant in their key. A response cached for tenant north must never be served to tenant south.

```python
# Synthetic cache key builder, no real credentials
import hashlib


def build_cache_key(tenant_id, subject_id, resource, policy_version):
    parts = [tenant_id, subject_id or "anonymous", resource, policy_version]
    raw = "|".join(parts).encode("utf-8")
    return "authz:" + hashlib.sha256(raw).hexdigest()
```

Explanation: the key includes tenant, subject, resource, and policy version. Purpose: prevent cross-tenant cache hits and stale decisions.

Expected output: a stable string.

Common errors: omitting tenant; using only the resource identifier; ignoring policy version.

Security considerations: invalidate or expire keys when roles change.

Limitations: no distributed invalidation in this example.

## Tenant-aware jobs and exports

Background jobs often lack a request context. Developers may pass only an object identifier and forget the tenant. The job then queries globally.

Rules for jobs:

1. Carry tenant in the job payload from a trusted source.
2. Scope the job's queries by tenant.
3. Check permissions again inside the job.
4. Write outputs to tenant-specific paths.
5. Log the tenant on every job event.

```python
# Synthetic tenant-scoped job, no real credentials
def generate_export(tenant_id, requester_id):
    if not tenant_id:
        raise ValueError("tenant is required")
    if not can_export(requester_id, tenant_id):
        raise PermissionError("export not allowed")
    rows = Document.objects.filter(tenant_id=tenant_id)
    return render_export(rows, destination=f"/srv/exports/{tenant_id}/")
```

Explanation: the job requires a tenant and checks permission. Purpose: avoid a global scan.

Expected output: an export file in a tenant-specific directory.

Common errors: using an output path derived from a client value, which enables path traversal.

Security considerations: validate `tenant_id` against a known set. Never interpolate raw client strings into paths.

## Cross-tenant rules

Some systems need controlled cross-tenant access. Examples include a support engineer viewing a customer's data or a consolidated report across tenants.

These rules need extra controls:

1. Explicit policy that names the allowed cross-tenant relationship.
2. Strong authentication and step-up verification.
3. Full audit logging with the reason.
4. Time limits and approval where practical.
5. Tests that confirm the rule does not apply elsewhere.

> [!warning]+ Cross-tenant access is high risk
>
> Treat every cross-tenant path as a security-sensitive feature. A single mistake can expose many customers. Review it separately from normal access.

## Testing matrix

Create two synthetic tenants with users and documents. Test these cases.

| Case | Subject tenant | Object tenant | Expected |
|---|---|---|---|
| Own object | north | north | Allow |
| Peer object same tenant | north | north | Depends on role |
| Foreign object | north | south | Deny or 404 |
| List | north | mixed | North rows only |
| Cache reuse | south after north | north | South data only |
| Export job | north | mixed | North rows only |
| Crafted tenant field | north | body says south | Ignored or rejected |

Automate the matrix in continuous integration. See [[30-Authorization-Testing]].

## Summary

Tenant-aware authorization carries the tenant from authentication through context, queries, caches, jobs, and logs. Derive the tenant from server state, scope repository queries, include tenant in cache keys, and pass tenant context into jobs. Allow cross-tenant access only through explicit, audited rules. Test with a two-tenant matrix.

## Tenant Switching

A user may belong to several tenants. Switching tenants should be a server-side operation that updates the active tenant in the session and logs the change. The client may request a switch, but it cannot assert the active tenant on each data request.

After a switch, invalidate cached decisions for that subject. Otherwise the old tenant's cached response may still be served.

## Cross-Tenant Support Access

Support scenarios need controlled cross-tenant access. Implement an explicit grant that names the subject, the target tenant, the allowed actions, and an expiry. Require approval and step-up authentication. Log every use with a reason.

> [!warning+] Never implement support access by trusting a client tenant field
>
> A client-controlled tenant parameter is an attack input. The server must bind the active tenant to the verified session.

## Observability

Monitor the distribution of tenants in requests and denials. A subject that suddenly accesses a tenant it has never used deserves review. Monitor cache hit rates by tenant to detect a key that omits tenant.

## Common Mistakes and Misconceptions

Mistake one: storing active tenant in a client cookie without a signature.

Mistake two: omitting tenant from job payloads.

Mistake three: allowing a report to query all tenants by default.

Mistake four: reusing a repository across tenants in one process.

## Review Questions

1. How should tenant switching work?
2. What should a cross-tenant grant contain?
3. What does a cache key need?
4. Which monitoring signals matter?

## Additional Practical Example: Active Tenant Update

```python
# Synthetic tenant switch, no real credentials
def switch_tenant(session, requested_tenant, memberships):
    if requested_tenant not in memberships:
        raise PermissionError("not a member")
    session["tenant"] = requested_tenant
    audit.info("tenant switch subject=%s tenant=%s",
               session["subject"], requested_tenant)
```

Explanation: the switch checks membership and logs.

Expected output: an updated session.

Testing: assert a non-member cannot switch.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django queryset documentation](https://docs.djangoproject.com/en/5.2/ref/models/querysets/) — Django Software Foundation. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
