---
title: IDOR and BOLA
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - vulnerability
  - idor
  - bola
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IDOR and BOLA

> [!info]+ Key idea
>
> Insecure direct object reference and broken object level authorization occur when a server uses a client-supplied identifier to fetch an object without checking that the requester may access that specific object.

## Introduction

An application often exposes objects by identifier. A URL such as `/api/invoices/4417` tells the server which invoice to return. If the server checks only that the caller is logged in, any logged-in user can request any invoice by changing the number. This is insecure direct object reference, shortened to IDOR. The API Security community calls the same class broken object level authorization, shortened to BOLA. OWASP lists BOLA as API1 in the 2023 API Security Top 10.

> [!warning+] Authorized practice only
>
> Test this class of flaw only in a lab or an application you own. Use synthetic tenants and records. Never enumerate identifiers on a system without permission.

## Terminology

IDOR is the older web application term. BOLA is the API-focused term. They are not exactly identical. IDOR emphasizes the direct reference in the request. BOLA emphasizes the missing authorization check on the object. In practice both describe the same failure: the object identifier is trusted as an authority.

The common standard identifier is CWE-639, Authorization Bypass Through User-Controlled Key.

## Technical mechanism

A vulnerable handler follows this pattern.

1. The client sends an object identifier in the path, query string, or body.
2. The server authenticates the caller.
3. The server queries the object using the client-supplied identifier.
4. The server returns the object without checking ownership or tenant.

The diagram contrasts the vulnerable and correct flows.

```mermaid
flowchart TD
  A["Request with object id"] --> B{"Vulnerable path"}
  B --> C["Fetch object by id only"]
  C --> D["Return object to any authenticated caller"]
  E["Request with object id"] --> F{"Correct path"}
  F --> G["Fetch object with tenant and owner conditions"]
  G --> H{"Object visible to subject"}
  H -- No --> I["Return 404"]
  H -- Yes --> J["Apply action-level policy"]
  J --> K{"Allowed"}
  K -- No --> L["Return 403"]
  K -- Yes --> M["Return object"]
```

Explanation: the correct path attaches the subject's scope to the query and then applies a policy. A missing object and an unauthorized object both return 404 in the tenant case, which avoids existence disclosure.

## Where identifiers appear

Attackers look for identifiers in many places.

- Path segments, such as `/users/1042`.
- Query parameters, such as `?account=1042`.
- Request bodies, such as `{"document_id": 1042}`.
- Headers, such as `X-Tenant-Id`.
- File names and download links.
- WebSocket messages.
- GraphQL arguments.
- Import and export files that reference internal identifiers.

Every one of these needs the same authorization discipline.

> [!note+] Unique identifiers are not a fix
>
> Replacing sequential integers with unique identifiers makes enumeration harder. It does not enforce authorization. If an attacker learns a valid identifier through a log, a share link, or another endpoint, the flaw remains.

## Variants

### Horizontal IDOR

The attacker accesses an object belonging to a peer at the same privilege level. Example: a user reads another user's invoice.

### Vertical IDOR

The attacker accesses an object or action reserved for a higher role. Example: a normal user fetches an administrative report object.

### Cross-tenant IDOR

The attacker accesses an object in another tenant. This is both an IDOR and a tenant isolation failure. See [[22-Tenant-Isolation-Failures]].

### Boolean-based blind IDOR

The endpoint does not return the object but reveals existence through a different status, timing, or error message. An attacker can still enumerate.

### Parameter-based IDOR

The identifier is accepted in a body field that the application trusts. This often combines with mass assignment. See [[21-Mass-Assignment]].

## Root causes

1. Fetching by identifier alone.
2. Checking authentication but not authorization.
3. Relying on hidden UI elements. Hiding a link does not remove the endpoint.
4. Trusting a tenant identifier from the client.
5. Using an identifier that is really a secret, such as a capability URL, without expiry.
6. Checking ownership after the response is serialized.
7. Inconsistent enforcement across read, update, delete, and export endpoints.

> [!important]+ The primary rule
>
> Every request that names an object must be checked against the subject and the action. Do this in the query or immediately after fetch, before any data leaves the server.

## Safe reproduction in a lab

Purpose: demonstrate an IDOR against a local application you own, then fix it.

Prerequisites: a local web application with two synthetic users and two synthetic documents, an isolated network, and no real data.

Dependencies: Python and Django, or any local stack you control. Install with `pip install "Django>=5.0,<6.0"`.

Steps:

1. Create users `lab-alice` and `lab-bob` with synthetic passwords stored only in the local environment.
2. Create document 1 owned by alice and document 2 owned by bob.
3. Log in as alice and request `/api/documents/2`.
4. Observe whether alice receives bob's document.
5. Apply the fix below and repeat the request.
6. Confirm the response is now 404 or 403.

Stop immediately if the application is not yours or is not isolated.

## Engineering fix: query scoping

The strongest fix attaches the subject scope to the query.

```python
# Synthetic safe query, no real credentials
from django.http import JsonResponse


def document_detail(request, document_id):
    # Scope the query so another tenant's row is never loaded.
    doc = Document.objects.filter(
        pk=document_id,
        tenant_id=request.user.tenant_id,
    ).first()
    if doc is None:
        return JsonResponse({"error": "not found"}, status=404)

    # Check action-level rights on the loaded object.
    if doc.owner_id != request.user.pk and not request.user.groups.filter(
        name="readers"
    ).exists():
        return JsonResponse({"error": "forbidden"}, status=403)

    return JsonResponse({"id": doc.pk, "title": doc.title})
```

Explanation: the `filter` call includes both the object identifier and the tenant identifier. A cross-tenant identifier returns no row. The owner check then handles in-tenant authorization.

Expected output format: 200 with JSON for an allowed read; 404 for missing or cross-tenant objects; 403 for in-tenant unauthorized users.

Common errors: using `get(pk=document_id)` and catching `DoesNotExist` only; taking `tenant_id` from a query parameter; returning a different status for cross-tenant versus missing objects if existence disclosure is a concern.

Security considerations: return the same response for missing and cross-tenant objects when privacy matters. Log denied attempts with subject, object identifier, and reason.

Limitations: this fix covers one endpoint. Apply the same pattern to update, delete, export, and any custom action.

Testing: create three synthetic documents. Assert that alice can read her own, cannot read bob's in the same tenant, and cannot read a document in another tenant.

## Engineering fix: DRF object permissions

Django REST Framework calls `has_object_permission` after fetching the object. Pair it with a scoped queryset.

```python
# Synthetic DRF object permission, no real credentials
from rest_framework.permissions import BasePermission


class IsOwnerInTenant(BasePermission):
    message = "You may not access this object."

    def has_object_permission(self, request, view, obj):
        if obj.tenant_id != request.user.tenant_id:
            return False
        if request.method in ("GET", "HEAD", "OPTIONS"):
            return obj.owner_id == request.user.pk or "reader" in request.user.roles
        return obj.owner_id == request.user.pk


class DocumentViewSet:
    def get_queryset(self):
        return Document.objects.filter(tenant_id=self.request.user.tenant_id)
```

Explanation: the queryset filter blocks cross-tenant objects before the permission runs. The permission checks ownership and role for the action. Purpose: defense in depth.

Expected output: 404 for cross-tenant objects, 403 for in-tenant denial, 200 for allowed reads.

Common errors: relying on `has_object_permission` alone while `get_queryset` returns all rows; forgetting safe methods in the permission.

Limitations: custom actions need their own permission logic.

## Engineering fix: Express with scoped store query

```javascript
// Synthetic Express object check, no real secrets
app.get("/api/documents/:id", async function getDocument(req, res) {
  const doc = await documents.findOne({
    id: req.params.id,
    tenantId: req.ctx.tenantId,
  });
  if (!doc) {
    return res.status(404).json({ error: "not found" });
  }
  if (doc.ownerId !== req.ctx.subjectId && !req.ctx.roles.includes("reader")) {
    return res.status(403).json({ error: "denied" });
  }
  return res.json({ id: doc.id, title: doc.title });
});
```

Explanation: the query includes the tenant from the server-side context. The owner check runs before the response. `req.ctx` must never be populated from client headers.

Expected output: 401 for anonymous callers from earlier middleware, 404 for missing or cross-tenant objects, 403 for unauthorized in-tenant callers, 200 otherwise.

Security considerations: parameterize store queries. Log denials without logging document contents.

Limitations: this example covers a single route. Add a central helper for all object routes.

## Detection

Useful signals:

- One subject requests many sequential or random object identifiers.
- A high ratio of 404 responses on object routes.
- Access to objects owned by other users in audit logs.
- Requests to identifiers from another tenant.
- Successful reads followed by rapid updates on the same objects.

Build a test that enumerates all registered routes and asserts each object route has an object-level check. See [[30-Authorization-Testing]] and [[31-Authorization-Audit-Logging]].

## Summary

IDOR and BOLA occur when a client-supplied object identifier is trusted without an object-level authorization check. They appear in paths, bodies, headers, and messages. Use unique identifiers to raise enumeration cost, but never as the defense. Scope queries by tenant, check ownership and role before returning data, apply the same rules to every action, and test with synthetic users across tenants. Return consistent responses to avoid existence disclosure, and log denials.

## Standards Mapping

OWASP API Security Top 10 lists Broken Object Level Authorization as API1. OWASP Top 10 places insecure direct object reference within A01. CWE-639 is the standard identifier for authorization bypass through a user-controlled key.

These sources agree on the root cause: the application trusts an identifier supplied by the client as if it carried authority.

## Identifier Design

Sequential integers are convenient but easy to enumerate. Unique identifiers raise the cost of discovery. Neither provides authorization. Treat an identifier as a locator, never as a secret or a permission.

If a capability URL is used as a secret locator, add expiry and narrow rights. See [[15-Capability-Based-Security]].

> [!important+] A leaked identifier must not be enough
>
> Assume every valid identifier will eventually be known. Authorization must still deny unauthorized subjects.

## Testing Beyond Read

Object-level flaws often appear in non-read operations. Test update, delete, export, download, comment, share, and custom actions. A read endpoint may be safe while an export endpoint leaks everything.

Parameter location also matters. Test path segments, query strings, body fields, and headers. The same object may be referenced in several places across endpoints.

## Detection Engineering

Build a detection rule for many object identifiers accessed by one subject in a short window. Combine it with denial rates. A subject that requests mostly nonexistent identifiers is likely enumerating.

Record the object identifier and the reason in each decision log. Do not record object contents.

## Common Mistakes and Misconceptions

Mistake one: fixing only the endpoint that was reported.

Mistake two: returning 403 for cross-tenant objects and revealing existence.

Mistake three: assuming a single tenant means no object-level risk. Peers still exist.

Mistake four: relying on the browser to hide identifiers.

## Review Questions

1. What is the difference between IDOR and BOLA?
2. Why are unique identifiers not a fix?
3. Which actions beyond read need object checks?
4. Why return 404 for foreign objects?
5. What detection signal suggests enumeration?

## Additional Practical Example: Reference Monitor

```python
# Synthetic reference monitor, no real credentials
def fetch_visible(store, subject, object_id):
    record = store.get(object_id)
    if record is None:
        return None
    if record["tenant"] != subject["tenant"]:
        return None
    if record["owner"] != subject["id"] and subject["id"] not in record.get("viewers", []):
        return None
    return record
```

Explanation: the monitor applies tenant and ownership before returning data.

Expected output: a record or `None`.

Testing: assert peer and cross-tenant subjects receive `None`.

## References

- [OWASP API Security Top 10: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
