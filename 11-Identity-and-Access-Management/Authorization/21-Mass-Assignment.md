---
title: Mass Assignment
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - vulnerability
  - mass-assignment
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Mass Assignment

> [!info]+ Key idea
>
> Mass assignment happens when a framework binds client input directly into an object without restricting which fields may be set. An attacker can then write fields such as role, owner, or tenant that should be server-controlled.

## Introduction

Modern frameworks make it easy to create or update a record from request data. A serializer or binder copies fields from the body into a model. This is convenient. It is also dangerous when the model contains fields that represent authority.

If a user object has a field `role`, and an update endpoint binds all submitted fields, a crafted request can set `role` to `admin`. The server has performed an authorization-relevant write using client input.

The common weakness identifier is CWE-915, Improperly Controlled Modification of Dynamically-Determined Object Attributes. In API security discussions this is often grouped with excessive data exposure and privilege escalation.

> [!warning+] Authorized practice only
>
> Demonstrate mass assignment only in a lab application you own, with synthetic users and records. Never test crafted field injection against a production system without permission.

## Technical mechanism

A vulnerable update follows this pattern.

1. The client sends a JSON body with several fields.
2. The framework binds every field to the model.
3. The server saves the model.
4. A field that should be protected changes value.

The diagram shows the flow.

```mermaid
flowchart TD
  A["Client submits update body"] --> B["Framework binds all fields to model"]
  B --> C["Field role is set to admin"]
  C --> D["Server saves model without validation"]
  D --> E["Attacker gains elevated privileges"]
  F["Client submits update body"] --> G["Allow-list serializer permits safe fields only"]
  G --> H["Server sets role from trusted context"]
  H --> I["Save record with verified values"]
```

Explanation: the safe path uses an allow list and sets authority fields from trusted values. The vulnerable path trusts the entire body.

## Which fields are dangerous

Fields that represent authority or identity deserve protection.

- Role, group, or permission fields.
- Owner or creator identifiers.
- Tenant or organization identifiers.
- Account status flags such as `active`, `verified`, or `approved`.
- Balance, credit, quota, or limit fields.
- Price or discount fields in commerce systems.
- Foreign keys that link a record to another object.
- Audit or workflow state fields such as `approved_at`.

> [!important]+ Any field that changes a decision is dangerous
>
> If an authorization policy reads a field, the client must not be able to set that field directly. Trace policy inputs back to their source.

## Variants

### Direct field injection

The attacker sends `{"role": "admin"}` in a JSON body.

### Nested object injection

The attacker sends a nested structure, such as `{"profile": {"is_verified": true}}`, that the binder expands into related objects.

### Type confusion

The attacker sends a value of an unexpected type that the binder coerces. For example, a string that becomes a boolean true.

### Mass assignment on create

Create endpoints are often more vulnerable than update endpoints because developers assume new objects have no sensitive fields.

### Partial update methods

PATCH endpoints may use a different binder than PUT. Test both.

## Root causes

1. Binding all request fields to a model object.
2. Using the same model for input and output.
3. Trusting that the UI would never send a protected field.
4. No allow list on serializers.
5. Business rules enforced only in the browser.
6. Storing authorization state in the same table as user-editable profile data.

Hiding a field in the UI does not help. The attacker sends the field directly. This is the same principle as hidden buttons in [[17-Broken-Access-Control]].

## Engineering fix: allow-list serializers

Django REST Framework serializers provide explicit field lists. Use `read_only_fields` for authority fields and set them in the view.

Purpose: prevent clients from setting role, owner, and tenant.

Prerequisites: a Django REST Framework project with a synthetic `Profile` model.

Dependencies: Django and DRF. Install with `pip install django djangorestframework`.

```python
# Synthetic DRF serializer, no real credentials
from rest_framework import serializers


class ProfileSerializer(serializers.ModelSerializer):
    class Meta:
        model = Profile
        fields = ["id", "display_name", "bio"]
        read_only_fields = ["id"]


class UserUpdateSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["id", "display_name", "role", "tenant_id", "owner_id"]
        read_only_fields = ["id", "role", "tenant_id", "owner_id"]
```

Explanation: the serializer declares an explicit allow list. `read_only_fields` tells DRF to ignore submitted values for those fields. A crafted `role` value in the request body is discarded.

Expected output: a successful update changes only `display_name`. The response does not show a changed role.

Common errors: using `fields = "__all__"`, which includes every model field; placing a protected field in the writable list; relying on validation alone instead of read-only status.

Security considerations: validate that the saved object still has the expected role and tenant after save. Log attempts to submit protected fields.

Limitations: nested serializers need their own allow lists. Inspect them separately.

Testing: submit a body with `role` set to `admin`. Assert the stored role is unchanged.

### Safe view code

```python
# Synthetic safe update view, no real credentials
from rest_framework.decorators import action


class UserViewSet:
    @action(detail=True, methods=["patch"])
    def profile(self, request, pk=None):
        target = self.get_queryset().filter(pk=pk).first()
        if target is None or target.tenant_id != request.user.tenant_id:
            return Response(status=404)
        serializer = ProfileSerializer(target, data=request.data, partial=True)
        serializer.is_valid(raise_exception=True)
        serializer.save()
        return Response(serializer.data)
```

Explanation: the queryset is scoped by tenant. The serializer controls writable fields. The response uses serializer data, not the raw model.

Expected output: 200 with safe fields for an allowed update; 404 for cross-tenant targets.

## Engineering fix: Express with explicit field copies

Never pass `req.body` directly to an update function. Copy only approved fields.

```javascript
// Synthetic Express safe update, no real secrets
app.patch("/api/users/:id", async function updateUser(req, res) {
  const allowed = ["displayName", "bio"];
  const patch = {};
  for (const key of allowed) {
    if (Object.prototype.hasOwnProperty.call(req.body, key)) {
      patch[key] = req.body[key];
    }
  }
  if (req.body.role !== undefined) {
    securityLog.warn("blocked protected field role", { subject: req.ctx.subjectId });
  }
  const updated = await users.updateScoped(req.params.id, req.ctx.tenantId, patch);
  if (!updated) {
    return res.status(404).json({ error: "not found" });
  }
  return res.json(updated);
});
```

Explanation: the loop copies only allow-listed keys. `hasOwnProperty` prevents prototype pollution. The store update is scoped by tenant. A blocked field is logged.

Expected output: 200 with the safe patched object; 404 for a target outside the tenant.

Common errors: using `Object.assign({}, req.body)`; accepting a field list from the client; skipping the scoped update.

Security considerations: validate value types after copying. Do not log full request bodies.

Limitations: nested objects need recursive allow lists. Keep the update surface small.

Testing: send a body with `role` and `displayName`. Assert the role is unchanged and the display name changes.

## Detection

Signals include request bodies containing protected field names, privilege changes shortly after profile updates, and validation errors on fields the UI never sends. Add a rule that alerts when `role`, `tenant_id`, or `owner_id` appears in a user-facing request body.

## Testing checklist

1. For every create and update endpoint, list writable fields.
2. Confirm that authority fields are not writable.
3. Submit crafted values for each protected field in a lab.
4. Assert stored values remain unchanged.
5. Repeat for PATCH, PUT, and alternate content types.
6. Test nested objects.
7. Log and alert on blocked attempts.

See [[30-Authorization-Testing]].

## Summary

Mass assignment lets client input set fields that represent authority. Protect role, owner, tenant, status, and state fields with allow lists. Use DRF `read_only_fields` and explicit serializer fields. In Express, copy only approved keys and scope updates by tenant. Never rely on the UI to omit fields. Test crafted bodies against every create and update endpoint and log blocked attempts.

## Standards Mapping

CWE-915 covers improperly controlled modification of dynamically determined object attributes. OWASP API Security Top 10 groups this under Broken Object Property Level Authorization. The root cause is a binder that copies client input into fields representing authority.

## Allow Lists and Deny Lists

An allow list names the fields a client may set. Everything else is ignored or rejected. A deny list names fields the client may not set. Allow lists are safer because new model fields are protected by default.

Use an allow list at every layer that binds input: serializers, request DTOs, form objects, and query builders. A single layer that copies `request.data` wholesale defeats the others.

> [!important+] New fields are protected by an allow list
>
> When a model gains a field such as `is_verified`, an allow list ignores it automatically. A deny list must be updated or the field becomes writable.

## Nested Input

Nested objects need their own allow lists. A top-level serializer may be correct while a nested serializer accepts every field. Review recursive structures carefully.

Type coercion is another risk. A string that becomes a boolean can flip a status flag. Validate types explicitly after binding.

## Testing Template

1. List every writable field for each endpoint.
2. For each protected field, submit a crafted value.
3. Assert the stored value is unchanged.
4. Repeat for create, update, PATCH, and alternate content types.
5. Assert a blocked attempt is logged.

## Common Mistakes and Misconceptions

Mistake one: using `fields = "__all__"` in a serializer.

Mistake two: relying on the UI to omit fields.

Mistake three: trusting a nested serializer without review.

Mistake four: logging full request bodies, which may contain secrets.

Mistake five: allowing the client to supply the field list itself.

## Review Questions

1. What is the difference between an allow list and a deny list?
2. Why are new fields safer with an allow list?
3. Why do nested structures need separate review?
4. Which endpoints need crafted-body tests?

## Additional Practical Example: Allow List Copy

```python
# Synthetic allow list, no real credentials
def safe_patch(body, allowed):
    return {key: body[key] for key in allowed if key in body}
```

Explanation: the function copies only approved keys.

Expected output: a dictionary.

Testing: assert a crafted `role` key is dropped.

## References

- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10: API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [CWE-915: Improperly Controlled Modification of Dynamically-Determined Object Attributes](https://cwe.mitre.org/data/definitions/915.html) — MITRE. Accessed 2026-11-27.
- [Django REST Framework serializers](https://www.django-rest-framework.org/api-guide/serializers/) — DRF. Accessed 2026-11-27.
- [Django model field validation](https://docs.djangoproject.com/en/5.2/ref/models/instances/) — Django Software Foundation. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
