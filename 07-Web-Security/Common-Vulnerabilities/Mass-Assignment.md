---
title: Mass Assignment
aliases:
  - Automatic Binding
  - Overposting
tags:
  - web-security
  - access-control
  - api
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Mass Assignment

> [!info]+ Key idea
>
> Mass assignment happens when a framework binds request fields directly to an object, allowing an attacker to set properties the interface never exposed. A hidden field such as `role=admin` or `owner_id=other` becomes a privilege escalation or object takeover. The fix is an explicit allowlist of writable fields.

## 1. Definition and purpose

Many web frameworks can take a request body and assign its fields to a model object in one step. This is convenient. Mass assignment, also called automatic binding or overposting, becomes a vulnerability when the model contains fields that the user should not control.

For example, a user model may have `username`, `email`, and `is_admin`. A profile form shows only username and email. If the update handler binds the whole request body to the model, an attacker adds `is_admin=true` and becomes an administrator.

> [!note+] Why it is access control
>
>Mass assignment is API3 Broken Object Property Level Authorization in the OWASP API Security Top 10 2023. In the OWASP Top 10 2025 it sits under A01 Broken Access Control. The flaw is that the user can write a property they are not allowed to write.

### A second example

An order model has `status` and `total`. A checkout form should set only delivery details. If binding includes `status=shipped` and `total=1`, the attacker can manipulate the order. Any property with business meaning is a target.

## 2. Fundamentals: how binding works

A framework binding step typically does this:

1. Parse the request body into a map of names and values.
2. Look for matching attributes on the target model.
3. Set each matching attribute to the supplied value.
4. Validate and save the model.

The vulnerability appears at steps two and three. If the model has sensitive attributes, the binder will set them. The developer intended only a subset.

```mermaid
flowchart TD
  A["Request body with many fields"] --> B["Framework binder matches model attributes"]
  B --> C{"Field on allowlist?"}
  C -->|No| D["Ignore or reject"]
  C -->|Yes| E["Assign value"]
  E --> F["Validate and save"]
```

A secure binder checks an allowlist before assigning. A vulnerable binder assigns everything that matches.

## 3. Technical internals: which fields are dangerous

### Privilege fields

`role`, `is_admin`, `is_staff`, `permissions`, and `groups`. Setting these causes vertical escalation. See [[Privilege-Escalation-Web]].

### Ownership fields

`owner_id`, `user_id`, `tenant_id`, and `account_id`. Setting these lets an attacker move an object to their own account or into another tenant. See [[IDOR]] and [[Multi-Tenant-Isolation-Failures]].

### State and workflow fields

`status`, `approved`, `verified`, `paid`, and `balance`. Setting these skips business steps. See [[Business-Logic-Vulnerabilities]].

### Audit and identity fields

`created_by`, `updated_at`, and `id`. Changing these confuses logs and traceability.

### Relationship fields

Lists of related objects, such as `roleIds` or `teamIds`. These can grant access indirectly.

## 4. Root cause and affected components

The root cause is using a generic binding mechanism with a model that has more attributes than the user should control. The developer thinks in terms of the form; the binder thinks in terms of the model.

Affected components:

- Create and update handlers that pass the whole request body to a model.
- Serializers and schemas that expose all model fields.
- GraphQL mutations that accept broad input types. See [[GraphQL-Security-Issues]].
- Administrative endpoints built on the same models.
- Import features that accept structured data.

## 5. Prerequisites and impact

The attacker needs an authenticated account and access to a create or update endpoint. They add extra fields to the request. No special tooling is required beyond an intercepting proxy or a script.

Impact ranges from privilege escalation to data manipulation across tenants. It can also break business workflows, such as marking an unpaid order as paid. Because the values are written through normal model logic, logs may show an apparently legitimate change.

## 6. Request and response flow

Illustrative vulnerable request:

```http
PATCH /api/profile HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer alice-lab-token
Content-Type: application/json

{"displayName": "Alice", "role": "admin", "isVerified": true}
```

A vulnerable server saves all three fields. A corrected server either ignores `role` and `isVerified` or rejects the request as invalid. These examples use a lab host and dummy data.

## 7. Detection

Testing in an authorized lab:

1. Inspect the model or schema for sensitive fields.
2. Send each sensitive field in a create or update request.
3. Reload the object and confirm the field did not change.
4. Try nested and relationship fields.
5. Try alternative casing and array forms, such as `role[]=admin`, in case the binder parses them differently.
6. Repeat across create, update, bulk import, and GraphQL mutation endpoints.
7. Check the response for echoed sensitive values, which often confirms the write succeeded.

Illustrative Python test:

```python
# Illustrative only. Local lab.
import requests
h = {"Authorization": "Bearer alice-lab-token"}
r = requests.patch("http://127.0.0.1:3000/api/profile", headers=h,
                   json={"displayName": "Alice", "role": "admin"})
print(r.status_code, r.json())
# Then read the profile and confirm role is still "user".
```

The token and values are illustrative lab data.

## 8. Prevention and mitigation

### Prevention

- Use an explicit allowlist of writable fields for every create and update operation.
- Define separate schemas for input and output. Never reuse the full model schema as input.
- Mark sensitive fields as read-only in serializers and schemas.
- Set ownership and tenant fields on the server from the verified identity.
- Reject unknown fields with a validation error so mistakes are visible.
- Add tests that send sensitive fields and confirm they are ignored.
- Apply the same rule to GraphQL inputs and bulk imports.

### Mitigation

If mass assignment is found, correct the field lists, revert unauthorized changes from a trusted backup, audit logs for suspicious updates, and reset any privileges gained through the flaw.

## 9. Practical implementation

### Vulnerable Express.js handler

```javascript
// VULNERABLE - lab demonstration only.
app.patch("/api/profile", async (req, res) => {
  const user = await db.users.findByPk(req.auth.userId);
  await user.update(req.body);                // binds every field
  res.json(user);
});
```

### Corrected Express.js handler

```javascript
// CORRECTED - explicit allowlist.
app.patch("/api/profile", async (req, res) => {
  const allowed = ["displayName", "email", "bio"];
  const updates = {};
  for (const key of allowed) {
    if (Object.prototype.hasOwnProperty.call(req.body, key)) {
      updates[key] = req.body[key];
    }
  }
  const user = await db.users.findByPk(req.auth.userId);
  await user.update(updates);
  res.json({ displayName: user.displayName, email: user.email, bio: user.bio });
});
```

Only named fields reach the model. The response also avoids echoing sensitive attributes.

### Vulnerable Django REST Framework serializer

```python
# VULNERABLE - lab demonstration only.
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = "__all__"                 # exposes role and is_staff
```

### Corrected Django REST Framework serializer

```python
# CORRECTED - read-only sensitive fields and narrow input.
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["id", "username", "email", "display_name", "role"]
        read_only_fields = ["id", "role"]

class ProfileUpdateSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["email", "display_name"]
```

The update serializer omits privilege fields entirely. `read_only_fields` protects values that may be shown but not changed.

### Vulnerable Python Flask pattern

```python
# VULNERABLE - lab demonstration only.
@app.post("/api/projects")
def create_project():
    project = Project(**request.get_json())   # all fields accepted
    db.session.add(project)
    db.session.commit()
    return jsonify(to_dict(project))
```

### Corrected Python Flask pattern

```python
# CORRECTED - construct from named fields.
@app.post("/api/projects")
def create_project():
    data = request.get_json() or {}
    project = Project(
        name=data.get("name", ""),
        description=data.get("description", ""),
        owner_id=current_user.id,             # set on the server
    )
    db.session.add(project)
    db.session.commit()
    return jsonify({"id": project.id, "name": project.name})
```

The owner comes from the authenticated user, not from the request.

## 10. Testing method

1. Run the local app with a dummy account.
2. Send a profile update with `role`, `is_admin`, and `owner_id` fields.
3. Read the object back and confirm those fields did not change.
4. Send unknown fields and confirm they are ignored or rejected.
5. Try nested objects and arrays for the same fields.
6. Repeat on create, bulk import, and GraphQL mutation endpoints.
7. Verify the output schema never contains sensitive fields.

Illustrative command:

```bash
curl -s -X PATCH http://127.0.0.1:3000/api/profile \
  -H "Authorization: Bearer alice-lab-token" \
  -H "Content-Type: application/json" \
  -d '{"displayName":"Alice","role":"admin"}'
```

Confirm in the lab database that the role is unchanged.

## 11. Advanced considerations

Mass assignment interacts with serialization libraries that accept a full object as input. Keep input and output types separate. An output type may include `role` for display, while the input type excludes it.

Partial updates need care. A `PATCH` that accepts a null value may clear a required field. Validate types and required fields after applying the allowlist.

Object-relational mapping defaults can change between framework versions. Pin versions and review upgrade notes for binder behaviour. Automated tests that send sensitive fields catch regressions early.

> [!important]+ Key takeaway
>
>Never let a request write directly to a model. Name the fields the user may change, and set identity, role, and ownership on the server. Test create and update endpoints with extra fields in every release.

## 12. Summary

Mass assignment binds request fields to model attributes the user should not control. It enables privilege escalation, cross-tenant object changes, and workflow bypass. Detect by adding sensitive fields to create and update requests. Prevent with allowlists, separate input and output schemas, read-only fields, and server-set ownership. Audit and revert changes if the flaw was exploited.

## Background and framework behaviour

Mass assignment became widely known through incidents where framework binding let attackers set model attributes that forms did not expose. Ruby on Rails and other frameworks popularised one-step binding, and the same pattern later appeared in Django REST Framework, Sequelize, and many others. The convenience is real; the risk is that a model has more attributes than the interface intends to expose.

The OWASP API Security Top 10 2023 calls the input side API3 Broken Object Property Level Authorization. The output side, where a response exposes fields the caller should not see, is covered by the same category. In the Web Top 10 2025 the issue falls under A01 Broken Access Control.

Random identifiers do not help. The attack works by adding a field to a request, not by guessing a value. The defence is a strict description of which fields a caller may write and read.

## Worked example in a local lab

A lab profile endpoint binds the whole request body to a user model. A student sends `role=admin` and `isVerified=true` along with a display name. Both fields change. After the fix, the handler copies only display name, email, and bio, and the response omits sensitive fields.

The student repeats the test on a project creation endpoint and a GraphQL mutation. Both now use explicit input types. A final test sends unknown fields and confirms they are ignored rather than stored.

Illustrative allowlist:

```javascript
// CORRECTED - named fields only.
const allowed = ["displayName", "email", "bio"];
const updates = {};
for (const k of allowed) {
  if (Object.prototype.hasOwnProperty.call(req.body, k)) updates[k] = req.body[k];
}
await user.update(updates);
```

The owner and role fields can never be written through this path.

## Input schemas and output schemas

A robust design uses separate schemas for input and output. The output may include a role for display in an administrator view. The input for a normal user must exclude it. Reusing one schema for both purposes is a common mistake.

Read-only fields provide a middle ground. A serializer can list a field as readable but not writable. This is useful when the client needs to see a value such as an account identifier but must not change it.

Nested objects need care. A field such as `roles` may be an array of identifiers. An allowlist that includes the name but not the structure can still grant privileges. Validate the type and the allowed values.

## Testing strategy

Start from the model definition. List every attribute and mark which ones a normal user may write. Then send each forbidden attribute in create and update requests. Confirm it is ignored or rejected. Repeat for bulk import and GraphQL mutation endpoints.

Include alternative encodings. Some binders accept `role[]=admin` or differently cased names. Test arrays and nested objects. Add the test matrix to continuous integration.

## Common mistakes and misconceptions

- Passing the entire request body to a model constructor.
- Using a serializer with `fields = "__all__"` for input.
- Reusing the output schema as the input schema.
- Trusting a field because the interface never shows it.
- Forgetting relationship fields such as role identifiers.
- Allowing a partial update to clear required fields with null.

## Defence in depth checklist

1. Define explicit writable fields for every create and update operation.
2. Use separate input and output schemas.
3. Mark sensitive fields read-only.
4. Set owner and role fields on the server.
5. Validate types and allowed values.
6. Apply the same rules to bulk imports and GraphQL mutations.
7. Reject or ignore unknown fields consistently.
8. Test every sensitive attribute in continuous integration.

## Deployment and operational notes

Define input schemas separately from output schemas. An output may show a role for display; an input for a normal user must not accept it. Reusing one schema for both purposes is a common mistake.

Review every create and update handler, including bulk import and GraphQL mutations. Each should construct objects from named fields. A generic binder is the source of the flaw.

Include nested and relationship fields in the allowlist decision. A field named `roles` may be an array of identifiers and can grant privileges even when the name looks harmless.

## Trade-offs and residual risk

Strict input schemas reject unknown fields, which may break clients that send extra data. Rejecting is safer than silently ignoring because mistakes become visible. If compatibility matters, ignore unknown fields but log them.

Read-only fields are a middle ground for values that must be shown but not changed. Use them deliberately.

## Worked observation

Send role, owner, and verification fields to create and update endpoints in the lab. Reload each object and confirm the fields did not change. Repeat with arrays and alternate casing. After the fix, all extra fields should be ignored or rejected.

## Review checklist

1. Define explicit writable fields.
2. Use separate input and output schemas.
3. Mark sensitive fields read-only.
4. Set owner and role on the server.
5. Validate types and values.
6. Apply rules to bulk imports and GraphQL.
7. Reject or ignore unknown fields consistently.
8. Test every sensitive attribute.

## Detailed review notes

Mass assignment happens when a framework binds request fields to model attributes without an explicit list of which attributes the caller may write. The developer thinks about the fields shown in the form. The binder thinks about every attribute on the model. The difference is the vulnerability.

The most common consequence is privilege escalation. A user model has a role or an administrator flag that the profile form does not show. An attacker adds the field to a request and the binder sets it. Ownership fields create a similar problem: an attacker can move an object to their own account or into another tenant. Workflow fields such as approved or paid skip business steps.

The defence is an allowlist at every create and update path. Construct the object from named fields rather than passing the whole request. Apply the same rule to bulk imports and GraphQL mutations, which are often forgotten. Validate types and allowed values after selecting the fields.

Input and output schemas should be separate. An output may include a role for display in one view; an input for a normal user must exclude it. Reusing one schema for both purposes is a frequent mistake. Read-only fields provide a middle ground for values that must be visible but not writable.

Nested and relationship fields need care. A field named roles may be an array of identifiers. An allowlist that includes the name but not the structure can still grant privileges. Validate the shape and the permitted values.

Tests should start from the model definition. List every attribute, mark the ones a normal user may write, and send each forbidden attribute in create and update requests. Confirm it is ignored or rejected. Include alternative encodings and arrays. Add the matrix to continuous integration.

When a flaw is found, correct the field lists rather than blocking one payload. Review the data for unauthorized changes and restore it from a trusted source. Rotate any privileges that were gained through the flaw.

## Detailed final review

Mass assignment is a binding problem, and binding happens in many places. A create handler, an update handler, a bulk import, and a GraphQL mutation each need the same field discipline. Reviewing only the profile form leaves the other paths open. Start from the model definition, not the interface.

A reliable pattern is to construct objects from named fields. Never pass a request map directly to a model constructor or an update method. Build a small object containing only the values the caller may write, and set identity, ownership, and role on the server from verified state.

Separate schemas reinforce the pattern. The output schema may include a role for display in one view; the input schema for an ordinary user must exclude it. Read-only fields are useful when a value must be visible but not changed. Nested fields need structural validation, because a name on an allowlist does not make every possible value safe.

Rejecting unknown fields is safer than silently ignoring them. A rejected field produces a visible error during development and testing, so a developer notices that a client is sending something unexpected. If compatibility requires ignoring, log the ignored names so the behaviour is observable.

Testing starts from the attribute list. For each attribute a normal user must not write, send it in a create request and an update request with a dummy lab account. Reload the object and confirm nothing changed. Repeat with arrays, alternate casing, and nested forms. Add the matrix to continuous integration.

If a flaw was exploited, correct the field lists first. Then audit stored objects for unauthorized changes and restore them from a trusted source. Revoke any privileges gained through the flaw and notify the affected users.

## References

- [OWASP API Security Top 10 2023: API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django REST Framework serializers documentation](https://www.django-rest-framework.org/api-guide/serializers/) — Django REST Framework project. Accessed 2026-11-26.
- [Sequelize model instances documentation](https://sequelize.org/docs/v6/core-concepts/model-instances/) — Sequelize project. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Mass assignment](https://portswigger.net/web-security/api-testing) — PortSwigger. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
