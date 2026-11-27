---
title: Resource Ownership Checks
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - engineering
  - object-level
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Resource Ownership Checks

> [!info]+ Key idea
>
> A resource ownership check verifies that the requesting subject has the required relationship to the specific object. It is the object-level defense that stops a user from reaching another user's record.

## Introduction

Function-level middleware answers whether a user may call an operation. It does not answer whether the user may operate on a particular record. Ownership checks fill that gap.

An ownership check compares the object's owner with the subject, or checks a relationship such as membership in a sharing group. The check must run before the object is returned or changed.

> [!important]+ Ownership is not the only relationship
>
> Some objects are shared with a team, inherited from a folder, or delegated by an owner. An ownership check may need to consider several relationships. Use a single helper so the logic stays consistent.

## Why middleware is not enough

Middleware sees the route and the HTTP method. It does not reliably see object attributes. The object identifier is often in the path, and the object's owner lives in the database. Only code that loads the object can check ownership.

The diagram shows the two layers.

```mermaid
flowchart TD
  A["Request to /api/documents/1042"] --> B["Middleware checks role for document.read"]
  B --> C{"Role present"}
  C -- No --> D["Return 403"]
  C -- Yes --> E["Handler fetches document with tenant filter"]
  E --> F{"Object found"}
  F -- No --> G["Return 404"]
  F -- Yes --> H["Ownership check compares owner and subject"]
  H --> I{"Allowed relationship"}
  I -- No --> J["Return 403"]
  I -- Yes --> K["Return or modify object"]
```

Explanation: the middleware gate is necessary but not sufficient. The handler adds the object-level gate.

## Check placement

Ownership checks can be applied in three places.

1. In the query. Add owner conditions to the SQL statement. Strongest because unauthorized rows are never loaded.
2. Immediately after fetch. Load the object with a tenant filter, then check ownership before use.
3. In a framework object permission. DRF calls `has_object_permission` after retrieval.

Use at least two. If a new handler forgets one check, the other may still protect the data.

## Relationship models

Simple ownership is one relationship. More complex cases include:

- Owner. The subject created or owns the object.
- Viewer. The owner shared the object with the subject.
- Group member. The subject belongs to a group that can access the object.
- Folder inheritance. The subject can access the parent folder.
- Delegated authority. An administrator or delegate may act on the object.

A centralized helper should answer one question: can this subject perform this action on this object? Return a boolean and a reason.

## Engineering example: central ownership helper

Purpose: centralize object-level decisions for a document model.

Prerequisites: Python 3.11 or later with Django models, in a lab.

Dependencies: Django.

```python
# Synthetic ownership helper, no real credentials
def can_access(user, document, action):
    """Return (allowed, reason) for an action on a specific document."""
    if document.tenant_id != user.tenant_id:
        return False, "tenant-mismatch"

    if action == "document.read":
        if document.owner_id == user.pk:
            return True, "owner"
        if "readers" in user.roles:
            return True, "reader-role"
        if user.pk in document.viewer_ids:
            return True, "explicit-viewer"
        return False, "no-read-relationship"

    if action in ("document.update", "document.delete"):
        if document.owner_id == user.pk:
            return True, "owner"
        return False, "write-requires-owner"

    return False, "unknown-action"
```

Explanation: the helper checks tenant first, then relationships by action. It returns a reason for audit.

Expected output format: a tuple of boolean and reason string.

Common errors: checking only ownership and forgetting shared viewers; allowing unknown actions; taking roles from client input.

Security considerations: `viewer_ids` must come from trusted storage. Log the reason on denial.

Limitations: no folder inheritance. Add it when the model supports folders.

Testing: assert owner read, reader read, explicit viewer read, non-owner write denial, and cross-tenant denial.

### Using the helper in a view

```python
# Synthetic view using the ownership helper
from django.http import JsonResponse


def update_document(request, document_id):
    doc = Document.objects.filter(
        pk=document_id, tenant_id=request.user.tenant_id
    ).first()
    if doc is None:
        return JsonResponse({"error": "not found"}, status=404)

    allowed, reason = can_access(request.user, doc, "document.update")
    if not allowed:
        audit.warning(
            "object-denied subject=%s object=%s reason=%s",
            request.user.pk, doc.pk, reason,
        )
        return JsonResponse({"error": "forbidden"}, status=403)

    apply_update(doc, request)
    return JsonResponse({"id": doc.pk})
```

Explanation: the query scopes by tenant. The helper checks the relationship. The denial is logged with a reason.

Expected output: 404 for missing or cross-tenant objects, 403 for unauthorized in-tenant users, 200 for the owner.

Common errors: calling `apply_update` before the check; logging the full request.

## Engineering example: DRF object permission

```python
# Synthetic DRF object permission, no real credentials
from rest_framework.permissions import BasePermission


class CanAccessDocument(BasePermission):
    message = "You may not access this document."

    def has_object_permission(self, request, view, obj):
        action = getattr(view, "object_action", "document.read")
        allowed, _ = can_access(request.user, obj, action)
        return allowed
```

Explanation: the permission delegates to the shared helper. Purpose: one source of truth for object decisions.

Expected output: 403 when the helper denies.

Common errors: duplicating logic in the permission class; forgetting to scope `get_queryset`.

Limitations: DRF calls this after retrieval, so pair it with a tenant-scoped queryset.

## Engineering example: Express handler check

```javascript
// Synthetic Express ownership check, no real secrets
app.put("/api/documents/:id", async function (req, res) {
  const doc = await documents.findOne({
    id: req.params.id,
    tenantId: req.ctx.tenantId,
  });
  if (!doc) {
    return res.status(404).json({ error: "not found" });
  }
  const allowed = doc.ownerId === req.ctx.subjectId;
  if (!allowed) {
    return res.status(403).json({ error: "forbidden" });
  }
  return res.json(await documents.update(doc.id, safePatch(req.body)));
});
```

Explanation: the query includes the tenant. The handler checks ownership. `safePatch` stands for an allow-list helper that prevents mass assignment. See [[21-Mass-Assignment]].

Expected output: 404, 403, or 200 as above.

Common errors: querying by identifier only; trusting a client-supplied owner field.

## Testing strategy

1. Create synthetic documents owned by alice and bob in the same tenant.
2. Create a document in another tenant.
3. Assert alice can read and update her own document.
4. Assert alice cannot read bob's document unless a viewer relationship exists.
5. Assert alice cannot access the cross-tenant document.
6. Assert an unknown action is denied.

Automate these as unit tests for the helper and integration tests for the endpoints. See [[30-Authorization-Testing]].

## Common mistakes

1. Checking ownership in the template or client.
2. Using the object identifier as proof of ownership.
3. Fetching with `objects.all()` and checking later without a tenant filter.
4. Allowing write access to every reader.
5. Forgetting export, download, and custom actions.
6. Letting a mass-assignment flaw change the owner field.

## Summary

Resource ownership checks enforce object-level authorization. Middleware cannot do this because it does not know the object. Check ownership in the query and immediately after fetch, centralize the relationship logic in one helper, and return a reason for audit. Pair framework object permissions with scoped querysets. Test owner, viewer, group, cross-tenant, and unknown-action cases with synthetic data.

## Relationship Depth

Ownership is one relationship. Many applications need more. A document may be visible to its owner, to members of a team, to viewers of a parent folder, and to an administrator. The helper should express all of these in one place.

Keep the relationship list small. Each added relationship widens access and adds test cases. Document why each exists.

> [!important+] Cache the decision carefully
>
> If you cache an ownership decision, include the object identifier and the subject identifier in the key. Invalidate on share changes.

## Query First or Check First

Query-first scoping prevents unauthorized rows from loading. Check-first retrieves the object and then decides. Query-first is stronger. Use check-first only when the object must be loaded to evaluate the policy.

Frameworks such as DRF call object permissions after retrieval. Pair them with a scoped queryset so the check-first model is still protected.

## Audit Reasons

Return a reason code from the helper. Reasons such as `owner`, `explicit-viewer`, and `no-read-relationship` make logs useful. Do not return them to clients.

## Common Mistakes and Misconceptions

Mistake one: checking ownership in the template.

Mistake two: allowing every reader to write.

Mistake three: forgetting custom actions.

Mistake four: letting mass assignment change the owner field.

## Review Questions

1. Why can middleware not check ownership?
2. Which is stronger, query scoping or post-fetch checking?
3. Why return a reason code?
4. Which actions need ownership checks beyond read?

## Additional Practical Example: Relationship Helper

```python
# Synthetic relationship helper, no real credentials
def relationships(user, doc):
    result = []
    if doc.owner_id == user.pk:
        result.append("owner")
    if user.pk in doc.viewer_ids:
        result.append("viewer")
    if user.team_id and user.team_id in doc.shared_team_ids:
        result.append("team")
    return result
```

Explanation: the helper lists all relationships. Purpose: one source of truth.

Testing: assert each relationship appears for a synthetic subject.

## References

- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [Django queryset documentation](https://docs.djangoproject.com/en/5.2/ref/models/querysets/) — Django Software Foundation. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
