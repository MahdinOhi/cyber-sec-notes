---
title: API Mass Assignment
aliases:
  - Mass Assignment
  - Over-Posting
tags:
  - web-security
  - api
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Mass Assignment

> [!info]+ Key idea
>
> Mass assignment happens when an API binds client-supplied fields directly to an internal object. An attacker adds a field that the server should control, such as `is_admin` or `balance`, and the application accepts it. The fix is an explicit allowlist of writable fields. Type validation alone does not stop this, because a privileged field can be a perfectly valid boolean.

## 1. Fundamentals: binding input to objects

Many frameworks make it easy to create an object from a request body. A developer writes a single line that copies every field from the input into a model. This is convenient and is called mass assignment or over-posting. The danger is that the client chooses which fields are copied.

A user registration form may expose `name` and `email` to the user. The database model also has `is_admin`, `balance`, and `created_by`. If the binding accepts every field, an attacker sends `is_admin: true` and creates an administrator account. The field is valid in type. It is forbidden by policy.

Mass assignment is an authorization failure, not a validation failure. The note [[Request-Validation-and-Response-Serialization]] explains validation. The note [[API-Property-Level-Authorization]] explains field-level authorization. This note focuses on the binding step.

> [!note]+ Terminology
>
> Mass assignment is the automatic binding of many input fields to object properties. Over-posting is the same idea in web frameworks. A writable field is one the caller may change. A read-only field is one the server controls. An allowlist names the fields that may be bound. A hidden field is a form field not shown to the user but still submitted.

### 1.1 A simple example

An attacker sends this request.

```http
POST /api/users HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"name":"mallory","email":"m@example.local","is_admin":true,"balance":999999}
```

A vulnerable server copies all four fields into the user model. The attacker now has an administrative account with a large balance. A secure server copies only `name` and `email` and ignores or rejects the rest.

### 1.2 Why mass assignment is common

Frameworks optimise for developer speed. Django REST Framework serializers, FastAPI models, and Express.js body parsers all make it easy to accept whole objects. The secure behaviour depends on configuration that developers may overlook. A new field added to a model may become writable automatically unless the allowlist is updated deliberately.

## 2. Architecture and technical internals

### 2.1 The binding step

```mermaid
flowchart TD
  A["Request body parsed"] --> B["Schema validation"]
  B --> C{"Field in writable allowlist?"}
  C -- "No" --> D["Ignore or reject field"]
  C -- "Yes" --> E["Copy to internal object"]
  E --> F["Set server-controlled fields"]
  F --> G["Save to database"]
  D --> E
```

The figure shows the correct order. Validation checks shape. The allowlist decides which fields may be bound. Server-controlled fields are set by the application, not by the request. An insecure implementation skips the allowlist and copies everything.

### 2.2 Allowlist versus denylist

An allowlist names the permitted fields and rejects everything else. A denylist names forbidden fields and accepts everything else. The denylist fails when a new field is added to the model and nobody adds it to the deny list. The allowlist fails safely because a new field is not writable until someone adds it.

Always prefer an allowlist. The note [[API-Input-Validation]] explains strict schemas. A strict schema with unknown fields rejected is the strongest form.

### 2.3 Nested and related objects

Mass assignment can occur through nested objects. A request may include a related object such as `{"team": {"role": "admin"}}`. A framework that binds nested structures can change fields on related records. The allowlist must cover nested fields too. A safer design accepts identifiers for related objects and looks them up on the server.

### 2.4 Read-only fields

Fields such as `id`, `created_at`, `owner_id`, `is_admin`, and `balance` should be read-only. Different frameworks express this differently. Django REST Framework uses `read_only_fields`. Pydantic can use `Field(frozen=True)` or exclude fields from input models. Express.js needs manual construction of the update object. The developer must verify the behaviour rather than assume it.

## 3. Security analysis

### 3.1 Attack surface

The mass assignment surface includes:

- Create endpoints that bind a whole body.
- Update endpoints that merge input into an existing object.
- Nested objects and arrays of related records.
- Fields added to models after the original code was written.
- Bulk update endpoints that accept many objects.

An attacker discovers the surface by guessing field names based on common model properties. Error messages and OpenAPI documents may reveal field names. The note [[API-Discovery]] explains how documentation helps an attacker.

### 3.2 Root causes

Mass assignment comes from three causes.

1. The code binds the entire request body to a model.
2. The serializer has no read-only fields.
3. New model fields become writable by default.

The fixes are explicit writable-field lists, read-only declarations, and tests that send a privileged field and confirm it is ignored.

> [!warning]+ Common mistake
>
> A frequent mistake is to validate the type of `is_admin` and consider the input safe. A boolean `true` is a valid boolean. Validation confirms shape, not permission. Only an allowlist or field-level authorization prevents the assignment.

### 3.3 Impact

Mass assignment can grant administrative privileges, change balances, set ownership to another user, bypass approval states, or overwrite timestamps. Because it uses valid-looking fields, it may pass generic validation and evade simple filters. The note [[API3-2023-Broken-Object-Property-Level-Authorization]] covers the category.

### 3.4 Detection and prevention

Detection includes logging unexpected field names, comparing input fields with the allowlist, and testing create and update endpoints with privileged fields. Prevention follows these steps.

1. Define a strict schema with a writable-field allowlist.
2. Reject or ignore unknown fields explicitly.
3. Mark server-controlled fields read-only.
4. Set ownership and timestamps on the server.
5. Apply the same rules to nested objects.
6. Add regression tests that attempt privileged assignment.
7. Review models when new fields are added.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure mass assignment in FastAPI and the secure version

```python
# INSECURE: raw dictionary copied into the model
@app.post('/users')
def create_user(data: dict):
    user = User(**data)  # attacker can set is_admin
    db.add(user)
    db.commit()
    return user
```

This code copies every field from the request into the `User` model. The secure version uses separate input and response models.

```python
# SECURE: explicit writable fields
from pydantic import BaseModel, ConfigDict

class UserCreate(BaseModel):
    model_config = ConfigDict(extra='forbid')
    name: str
    email: str

class UserResponse(BaseModel):
    id: int
    name: str
    is_admin: bool

@app.post('/users', response_model=UserResponse)
def create_user_secure(data: UserCreate, request_user=Depends(require_admin)):
    user = User(name=data.name, email=data.email, is_admin=False)
    db.add(user)
    db.commit()
    return user
```

The input model allows only `name` and `email`. The `is_admin` field is set by the server to false. The response model may include `is_admin` for an administrator, but the client cannot set it. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. Illustrative response is `{"id":7,"name":"alice","is_admin":false}`. This output is not captured evidence.

### 4.2 Django REST Framework serializer guidance

```python
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'name', 'email', 'is_admin', 'balance']
        read_only_fields = ['id', 'is_admin', 'balance']
```

An insecure alternative omits `read_only_fields`, allowing a client to set `is_admin` and `balance`. Django REST Framework will raise an error if a field is in `read_only_fields` but not in `fields`, so declare both. A common error is to use `fields = '__all__'`, which makes every new model field writable unless declared otherwise.

### 4.3 Express.js manual update object

```javascript
// SECURE: construct update from known fields only
app.patch('/users/:id', requireUser, async (req, res) => {
  const allowed = ['name', 'displayName'];
  const update = {};
  for (const key of allowed) {
    if (Object.prototype.hasOwnProperty.call(req.body, key)) {
      update[key] = req.body[key];
    }
  }
  if (Object.keys(update).length === 0) {
    return res.status(400).json({ error: 'no writable fields' });
  }
  const row = await updateUserOwnedBy(req.user.id, req.params.id, update);
  res.json(row);
});
```

An insecure alternative is `Object.assign(user, req.body)`, which copies every field. The secure version builds a new object from known keys. The `hasOwnProperty` check avoids prototype pollution from inherited properties. Install with `npm install express`. Illustrative error for an empty update is `{"error":"no writable fields"}`. This output is not captured evidence.

## 5. Advanced topics

### 5.1 Mass assignment in GraphQL

GraphQL input types can include privileged fields. A resolver that spreads input arguments into a model has the same flaw. Define separate input types that contain only writable fields, and set server-controlled fields in the resolver. The note [[GraphQL-Resolvers]] explains resolver behaviour.

### 5.2 PATCH and partial updates

PATCH endpoints are especially prone to mass assignment because they merge fields. Use a dedicated patch schema that lists writable fields. Reject unknown fields rather than merging them. A common design is to have separate create and patch models with different allowlists.

### 5.3 Bulk operations

A bulk endpoint that accepts an array of objects multiplies the flaw. One privileged field in one element can change one record. Validate each element with the same strict schema and apply the same allowlist. The note [[API-Request-Limits]] explains why bulk operations also need size limits.

### 5.4 Research and current practice

Mass assignment has appeared in real vulnerabilities in many frameworks. Researchers find it by sending extra fields and checking whether the stored object changes. Automated tests can add a sentinel field such as `is_admin` and assert that the response or subsequent behaviour is unchanged. OWASP lists the issue under API3 in the API Security Top 10 2023.

> [!important]+ Key takeaway
>
> Mass assignment occurs when client fields are bound directly to internal objects. Use an allowlist of writable fields, mark server-controlled fields read-only, and set ownership and roles on the server. Validate shape separately from permission. Test create, update, nested, and bulk endpoints with privileged fields.

## 6. Summary

Mass assignment happens when an API copies client input into an object without restricting which fields may be set. An attacker can set administrative flags, balances, or ownership. The control is an explicit allowlist of writable fields with read-only declarations for server-controlled values. FastAPI input models, Django REST Framework read-only fields, and Express.js manual mapping provide the mechanism. Type validation does not solve the problem because privileged fields are often valid in type.

## 7. Regression tests for mass assignment

A robust test suite includes one test per writable model. The test sends a request containing a field that must never be client-controlled and then checks the stored record. For a user model, send `is_admin: true` and assert the stored value is false. For an order model, send `owner_id` of another user and assert the owner remains the authenticated caller. For a payment model, send `amount` and assert it is derived from the server's calculation.

Run these tests against create, update, and bulk endpoints. Add a new test whenever a model gains a sensitive field. This practice keeps the allowlist aligned with the model as the codebase evolves.

## 7. Extended analysis: auditing every binding point

Mass assignment is found by searching for binding points, not by guessing field names. A binding point is any place where client data is copied into an internal object. The audit starts with a route list from the OpenAPI document, covered in [[OpenAPI-Specifications]]. For each create or update operation, follow the request body to the constructor or merge operation. Record whether the copy is explicit or automatic.

Automatic copying is the danger. A dictionary unpacked into a model constructor, an `Object.assign` in JavaScript, or a serializer with `fields = '__all__'` all copy every supplied key. Explicit copying names each field. The audit should flag every automatic copy and verify that a strict allowlist runs first. A strict input model with `extra='forbid'` or Zod `.strict()` is a good first layer, but the bound object should still be constructed field by field.

Nested binding points need separate attention. A request may contain an array of related objects, and each element may be bound to a child model. The same allowlist must apply at every level. A common flaw is filtering the top-level object but passing a nested dictionary straight to a related model. The note [[API-Property-Level-Authorization]] explains the field policy.

> [!warning]+ New fields are the recurring cause
>
> A model gains a column during a feature change. A wildcard serializer or automatic constructor now makes that column writable. The developer never intended this. An allowlist fails safely because the new field is not writable until someone adds it. This is the main reason to prefer allowlists over denylists.

A test suite for mass assignment uses sentinel fields. For each writable model, choose a field that must never be client-controlled. Send it in a create request and an update request, then read the stored record through a trusted path. The stored value must match the server's rule, not the client's value. Repeat for nested and bulk operations. The note [[API-Input-Validation-Testing]] explains how to structure validation tests.

```bash
curl -s -X POST http://127.0.0.1:8000/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"alice","email":"a@example.local","is_admin":true,"balance":999999}'
curl -s -H 'Authorization: Bearer dummy-local-token' http://127.0.0.1:8000/users/me
```

The first command sends a create request with two privileged fields. The second reads the caller's own record through a local service. Illustrative response to the create is a 201 with an object where `is_admin` is false. This output is not captured evidence. Verify it against the running service. A common error is reading the created object from the create response, which may be built from input rather than from storage. Always verify the stored state.

Logs can support detection. A validation layer that rejects unknown fields should log the field name and endpoint without logging the value. A client that repeatedly sends `is_admin` or `role` is probing. The note [[API-Logging]] explains the log schema. A rise in such events is an early signal.

The final control is a code review rule. Any change that adds a model field or modifies a serializer must state whether the field is writable and by whom. This small discipline prevents the slow drift that turns a secure binding point into a vulnerability. The note [[API3-2023-Broken-Object-Property-Level-Authorization]] explains how the issue appears in the Top 10.

## 8. Final note on framework defaults

Every framework has a default behaviour for unknown fields. FastAPI ignores them unless strict mode is set. Django serializers read only declared fields. Express.js body parsers pass everything through. A developer who assumes strict behaviour in a permissive framework has already created a binding point. Read the documentation for the exact version in use and set the strict option explicitly in configuration that is shared by all endpoints.

Another practical point is generated code. A code generator that creates models from a database schema will mark every column as writable unless told otherwise. Review generated models before using them as input types. A generated output model is useful, but a generated input model is dangerous. Keep the input model hand-written with a small allowlist.

Finally, remember that mass assignment can be subtle. A field named `created_by` may be accepted as a string identifier and change the owner of a record. A field named `approved` may flip a workflow state. These fields look ordinary in a schema. The test with sentinel fields is the reliable way to find them.

## Closing analysis

Mass assignment is a binding error with authorization consequences. It happens when a client chooses which fields are copied into an internal object. The fix is not a clever filter. It is an explicit list of writable fields applied at every binding point. A field that is not on the list is not bound, regardless of its type or its name.

A final audit walks through every create, update, and bulk endpoint. For each, find the input model or serializer and check that it is strict. Confirm that server-controlled fields are set by code, not by input. Confirm that nested objects have their own allowlists. Then send sentinel fields in a local test and verify the stored state through a trusted read path.

The reason this control deserves so much attention is its silence. A mass assignment flaw produces no error, no log entry, and no obvious symptom. The attacker simply receives a 200 response. Only a test that checks the resulting object reveals the problem. A regression test with a privileged sentinel field is therefore one of the most valuable tests an API team can write.

## Final deep dive: binding in each framework

The mechanism of mass assignment differs by framework, and so does the default. A developer who moves between services must check the behaviour of each one rather than assume consistency. This section summarises what to look for.

In Django REST Framework, a `ModelSerializer` with `fields = '__all__'` exposes every model field as writable unless it is declared read-only. A serializer with an explicit `fields` list is safer, but a new model field still becomes writable if it is added to the list without thought. The `read_only_fields` option is the clearest declaration of server-controlled values. A view that calls `serializer.save()` passes all validated fields to the model constructor. An insecure alternative passes `request.data` directly.

In FastAPI, a Pydantic model declares fields and ignores extras by default in many configurations. Setting `extra='forbid'` changes that to rejection. A handler that accepts a raw dictionary and passes it to a model with `**data` bypasses the model entirely. An input model must be used in the signature so that FastAPI performs validation before the handler runs. A response model is separate and must not be reused as an input model.

In Express.js, the JSON body parser attaches a plain object to `req.body`. Nothing is filtered. A handler that calls `Object.assign(user, req.body)` copies every key, including inherited keys in some cases. The secure pattern builds a new object from a fixed list of property names. A validation library such as Zod with `.strict()` provides the schema, but the handler still controls what is copied.

In GraphQL, input types define accepted arguments. A resolver that spreads the arguments into a model has the same flaw. Define a create input type with only writable fields and set server-controlled fields in the resolver. The note [[GraphQL-Resolvers]] explains how resolvers access arguments.

A universal test works in all four cases. Send a request with a privileged field, then read the stored object through a trusted path. The stored value must follow the server rule. Repeat after each model change. A team that runs this test in the build will catch a permissive binding point before an attacker does.

## References

- [OWASP API Security Top 10 2023: API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/2023/en/3-broken-object-property-level-authorization/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Django REST Framework serializers](https://www.django-rest-framework.org/api-guide/serializers/) - Django Software Foundation. Accessed 2026-11-26.
- [Pydantic model configuration](https://docs.pydantic.dev/latest/concepts/config/) - Pydantic project. Accessed 2026-11-26.
- [Express.js documentation](https://expressjs.com/) - Express.js project. Accessed 2026-11-26.
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [CWE-915: Improperly Controlled Modification of Dynamically-Determined Object Attributes](https://cwe.mitre.org/data/definitions/915.html) - MITRE. Accessed 2026-11-26.
- [GraphQL input types](https://graphql.org/learn/schema/#input-types) - GraphQL Foundation. Accessed 2026-11-26.
