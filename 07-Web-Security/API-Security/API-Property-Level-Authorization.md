---
title: API Property-Level Authorization
aliases:
  - Property Level Authorization
  - Field Level Authorization
tags:
  - web-security
  - api
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Property-Level Authorization

> [!info]+ Key idea
>
> Property-level authorization decides whether a caller may read or change a specific field on an object. A user may see their own name but not their internal status. A manager may see a salary field that a peer cannot. The OWASP API Security Top 10 2023 groups this with excessive data exposure under API3. Both write and read access need per-field checks.

## 1. Fundamentals: fields as decisions

An object is a collection of fields. Authorization often stops at the object level and treats all fields the same. That is too coarse. A caller may be allowed to read an object but not every field on it. A caller may be allowed to update some fields but not others.

Property-level authorization asks two questions for each field. May the caller read this field? May the caller change this field? A field can be read-only for most users and writable for administrators. A field may be visible to the owner and hidden from peers.

The OWASP API Security Top 10 2023 places Broken Object Property Level Authorization at API3. The category combines two related problems. Excessive data exposure means returning fields the client should not see. Mass assignment means accepting fields the client should not set. The note [[API-Mass-Assignment]] covers the write side. This note covers both, with emphasis on per-field policy.

> [!note]+ Terminology
>
> A property or field is a named value on an object. Property-level authorization decides access per field. Excessive data exposure means returning unnecessary or sensitive fields. A read-only field cannot be changed by the caller. A hidden field is omitted from a response. A field-level permission is an allowed action on a specific field.

### 1.1 A concrete example

A user object contains `id`, `name`, `email`, `role`, `balance`, and `password_hash`. An ordinary user should see `id`, `name`, and `email`. They should not see `role`, `balance`, or `password_hash`. They should be able to change `name` but not `role` or `balance`.

A single serializer that includes every field fails the read test. A single update model that accepts every field fails the write test. The secure design declares separate read and write allowlists and applies them based on the caller.

## 2. Architecture and technical internals

### 2.1 Two directions of control

```mermaid
flowchart TD
  A["Internal object"] --> B{"Read policy per field"}
  B -- "Allowed" --> C["Include in response"]
  B -- "Denied" --> D["Omit field"]
  E["Client update request"] --> F{"Write policy per field"}
  F -- "Allowed" --> G["Apply change"]
  F -- "Denied" --> H["Ignore or reject field"]
```

The figure shows that read and write policies are separate. A field can be readable but not writable, such as a status value. It can also be writable but not readable, such as a password field. The policy must cover both directions.

### 2.2 Dynamic response shapes

A response model may depend on the caller's role. An ordinary user receives a small model. An administrator receives a larger one. FastAPI can select a response model at runtime. Django REST Framework can choose a serializer in `get_serializer_class`. Express.js needs an explicit mapping function that branches on permissions.

A simpler and safer design is to keep one response shape and omit sensitive fields for everyone who lacks permission. This avoids maintaining several shapes that can drift. The note [[API-Output-Filtering]] explains allowlists.

### 2.3 Field-level write rules

For writes, use a writable-field allowlist that depends on the caller. A normal user may change `name`. An administrator may also change `role`. The server sets `balance` from its own logic. Unknown fields are rejected or ignored.

A common error is to rely on a denylist that blocks `password_hash` but forgets a newly added field. An allowlist fails safely because a new field is not writable until added deliberately.

### 2.4 Consistency across endpoints

The same object may be returned by a detail endpoint, a list endpoint, a search endpoint, and an export endpoint. Every one must apply the same field policy. A common flaw is to filter the detail response but return raw objects from search. Reuse a single serializer or mapping function everywhere.

## 3. Security analysis

### 3.1 Attack surface

The property-level surface includes:

- Every field in every response shape.
- Every field accepted by create and update endpoints.
- Nested objects with their own fields.
- Search, export, and report endpoints.
- GraphQL fields selected by the client.
- Different roles that produce different shapes.

An attacker enumerates fields by reading documentation, inspecting responses, and guessing common names. A field that appears for an administrator but not for a normal user is a target. The note [[API-Schema-Testing]] explains how to check documented shapes.

### 3.2 Root causes

Property-level failures come from four causes.

1. A serializer uses a wildcard and includes every field.
2. An update model accepts fields that the server should control.
3. A new field is added to a model without updating the allowlist.
4. A privileged field is filtered in one endpoint but not another.

The fixes are explicit read and write allowlists, read-only declarations, review of new model fields, and shared serializers across endpoints.

> [!warning]+ Common mistake
>
> A frequent mistake is to remove a sensitive field in the browser client. The field still exists in the API response and can be read by any script. Filtering must happen on the server before serialization. The note [[API-Output-Filtering]] explains this rule.

### 3.3 Impact

Excessive exposure leaks secrets, private data, and internal structure. Unauthorized writes can grant privileges, change balances, or bypass approval states. Because fields are valid in type, these attacks may pass generic validation. The note [[API3-2023-Broken-Object-Property-Level-Authorization]] covers the category.

### 3.4 Detection and prevention

Detection includes scanning responses for sensitive field names, testing writes with privileged fields, and comparing response shapes across roles. Prevention follows these steps.

1. Define read allowlists for every object and role.
2. Define write allowlists for every operation and role.
3. Reject or ignore unknown fields.
4. Mark server-controlled fields read-only.
5. Reuse one serializer or mapping function across endpoints.
6. Review new model fields for sensitivity.
7. Add regression tests that attempt unauthorized reads and writes.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure field exposure in FastAPI and the secure version

```python
# INSECURE: raw object exposes every field
@app.get('/users/{user_id}')
def get_user(user_id: int, user=Depends(require_user)):
    return fetch_user_row(user_id)
```

This handler returns a row that may include `password_hash`, `role`, and `balance`. The secure version selects a model based on the caller.

```python
# SECURE: field allowlist selected by permission
class PublicUser(BaseModel):
    id: int
    name: str
    email: str

class AdminUser(BaseModel):
    id: int
    name: str
    email: str
    role: str
    balance: float

@app.get('/users/{user_id}', response_model=PublicUser)
def get_user_secure(user_id: int, user=Depends(require_user)):
    row = owned_user_row(user_id, user)
    if 'admin' in user.roles:
        return AdminUser(**row)
    return PublicUser(**row)
```

Pydantic drops any field not declared in the selected model. The `owner` check comes from the shared helper. An insecure alternative returns the row directly. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. Illustrative ordinary response is `{"id":42,"name":"alice","email":"alice@example.local"}`. This output is not captured evidence.

### 4.2 Django REST Framework dynamic serializer

```python
class UserPublicSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'name', 'email']
        read_only_fields = fields

class UserAdminSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'name', 'email', 'role', 'balance']
        read_only_fields = fields

class UserViewSet(ModelViewSet):
    def get_serializer_class(self):
        if 'admin' in self.request.user.roles:
            return UserAdminSerializer
        return UserPublicSerializer
```

Each serializer declares an exact field list. An insecure alternative uses `fields = '__all__'`. A common error is to add a field to the admin serializer but forget that a different endpoint uses the public one.

### 4.3 Express.js mapping with role branch

```javascript
function mapUser(row, user) {
  const base = { id: row.id, name: row.name, email: row.email };
  if (user.permissions.includes('user:viewSensitive')) {
    base.role = row.role;
    base.balance = row.balance;
  }
  return base;
}

app.get('/users/:id', requireUser, async (req, res) => {
  const row = await ownedUserRow(req.params.id, req.user);
  res.json(mapUser(row, req.user));
});
```

An insecure alternative is `res.json(row)`. The mapping function includes sensitive fields only when the permission is present. Install with `npm install express`. Illustrative response for an ordinary user is a JSON object with three fields. This output is not captured evidence.

## 5. Advanced topics

### 5.1 GraphQL field authorization

GraphQL clients choose fields, so the resolver for each sensitive field must authorize. A top-level check is not enough because a client can request nested fields. The note [[GraphQL-Authorization]] explains the model. Introspection, covered in [[GraphQL-Introspection]], reveals field names, so disable it in production where appropriate.

### 5.2 Computed and derived fields

A computed field such as `accountBalance` may be derived from several records. The computation may be expensive and may reveal aggregated information. Authorize the field before computing it, so an unauthorized request does not trigger the work.

### 5.3 Field policies in policy engines

A central policy engine can store field-level rules. Each service asks whether a caller may read or write a field. This gives consistency across many endpoints. The cost is complexity and a network dependency. The note [[Service-to-Service-Authorization]] explains identity propagation.

### 5.4 Research and current practice

Research on property-level authorization shows that excessive exposure is common even when object checks are correct. Developers reuse internal models for output. Automated schema testing compares response fields with the documented schema and flags extras. OWASP places the issue at API3 in the API Security Top 10 2023.

> [!important]+ Key takeaway
>
> Property-level authorization controls access per field in both directions. Define read and write allowlists, reject unknown fields, mark server-controlled fields read-only, and reuse one policy across every endpoint. Test reads with a low-privilege account and test writes with privileged field names. A hidden field in the browser is still public if it appears in the response.

## 6. Summary

Property-level authorization decides whether a caller may read or change individual fields. The OWASP API Security Top 10 2023 covers excessive data exposure and mass assignment together at API3. Secure design uses separate read and write allowlists, dynamic response models based on role, read-only declarations, and shared serializers. FastAPI, Django REST Framework, and Express.js examples show field filtering based on permissions.

## 7. Field policy review

A useful review lists every object and every field in a table. For each field, record who may read it and who may write it. Compare the table with the serializers and input models in the code. Any field that is more permissive in code than in the table is a finding.

Then check that every endpoint that returns the object uses the same serializer. Search for raw object returns and wildcard field declarations. Finally, add a test that calls each endpoint as a low-privilege user and asserts that sensitive field names do not appear in the response body. This catches drift as new fields and endpoints are added.

## 7. Extended analysis: field policies in a multi-role system

A multi-role system makes field policy more interesting. A field may be visible to one role and hidden from another. It may be writable only during a specific workflow state. A policy that is correct at release can become wrong when a new role is added. This section describes a durable way to manage that complexity.

The core idea is to describe each field with two rules: who may read it and who may write it. Store these rules in one place rather than in each endpoint. A table is a good starting point. For each field, list the read roles and the write roles. A field that is server-controlled has no write roles. A field that is public has all read roles. This table becomes the source for serializers and input models.

| Field | Read roles | Write roles | Notes |
|---|---|---|---|
| id | all authenticated | none | Server generated |
| name | all authenticated | owner | Ordinary profile field |
| email | owner, admin | owner | Private but user managed |
| role | admin | admin | Privileged flag |
| balance | owner, admin | none | Derived by server logic |
| status | all authenticated | workflow service | State machine controlled |

This illustrative table shows how different the rules can be. A field such as `status` may be writable only by a service, not by a user. A server-controlled field has no write roles, which is the clearest way to express mass assignment protection. The note [[API-Mass-Assignment]] explains why.

The next step is to generate code from the table where the framework allows it. Django serializers can declare `read_only_fields` from the table. Pydantic models can be built with different field sets per role. Express.js mapping functions can branch on a permission check. A generated approach reduces the chance that a new endpoint uses the wrong shape. A hand-written approach is acceptable if a test compares the code with the table.

Workflow state adds another dimension. A field may be writable during a draft state and read-only after approval. The policy must check the object's current state, not only the caller's role. A common flaw is allowing a caller to change a field on an approved record because the role check passes. The note [[Business-Logic-Vulnerabilities]] in the vulnerabilities chapter explains state-related flaws.

```mermaid
flowchart TD
  A["Field access request"] --> B["Identify caller role"]
  B --> C["Read object state"]
  C --> D["Look up field policy"]
  D --> E{"Read or write allowed?"}
  E -- "No" --> F["Omit field or reject change"]
  E -- "Yes" --> G["Include field or apply change"]
```

The figure combines caller, state, and policy. A shared function that implements it can be called by every resolver and serializer. The note [[GraphQL-Authorization]] explains why resolvers need field-level checks in GraphQL.

Testing uses two roles and two states. Call each endpoint as an owner and as a peer. Then repeat after moving the object to an approved state. Assert that fields appear or disappear as the table says. Assert that writes to server-controlled fields are ignored. The note [[API-Schema-Testing]] explains how to compare responses with documented schemas.

A final consideration is documentation. A response schema that lists all fields for all roles misleads clients. Document the base shape and note which roles receive extra fields. Keep the field policy table beside the OpenAPI document so that reviewers can see both. The note [[OpenAPI-Specifications]] explains the document structure.

## 8. Final note on maintenance

A field policy table is useful only if it is maintained. A new field added to a model must be added to the table with read and write roles. A change in workflow state must be reflected in the state rules. A review that finds a field missing from the table has found a gap. A simple check in the build can compare model fields with table entries and fail on a mismatch.

A second point is that hidden fields still cost work. A resolver that computes a value before deciding not to return it wastes resources and may leak through timing. Authorize the field before computing it. The note [[GraphQL-Query-Depth-and-Complexity]] explains why cost control belongs before execution.

The final principle is consistency across representations. A field hidden in the JSON response but present in a CSV export is still exposed. Apply the field policy to every format the API supports. The note [[API-Output-Filtering]] explains how a shared serializer enforces this.

## Final deep dive: deriving field policies from workflow

A field policy that depends only on a role is incomplete in most business systems. A field may be writable in one state and read-only in another. An order total may be editable while the order is a draft and fixed after submission. A refund amount may be visible to an agent only after a manager approves it. A policy that ignores state will either block legitimate work or allow an action at the wrong time.

The durable approach stores the state alongside the role in the policy. A rule reads as a triple: for this role, in this state, this field is readable and writable. A shared function evaluates the triple. Resolvers and serializers call it rather than implementing their own logic. The note [[GraphQL-Resolvers]] explains why resolvers need field-level checks, and [[Business-Logic-Vulnerabilities]] explains state-related flaws in the vulnerabilities chapter.

A common failure is a time-of-check to time-of-use gap. A handler checks that an order is in draft state, then performs a write, but another request changes the state between the check and the write. The write then applies to an approved order. A transaction or a conditional update prevents this. A database update that includes the expected state in its condition will affect zero rows if the state changed. The handler can then return a conflict instead of silently applying an illegal change.

Another failure is a derived field that is accepted from the client. A total that should be computed from line items may be accepted as an input value. The client can then set an arbitrary total. The secure design computes the value on the server and declares the field read-only in the input model. The note [[API-Mass-Assignment]] explains the same rule from the binding perspective.

```json
{
  "error": "invalid_transition",
  "message": "The field cannot be changed in the current state.",
  "request_id": "a1b2c3"
}
```

This illustrative error is generic and does not reveal the full state machine. The detail belongs in a private log with the same identifier. This output is not captured evidence.

Testing uses a matrix of roles and states. For each combination, call each field-level operation and assert the expected read and write behaviour. A test that covers only the default state will miss the most interesting cases. Repeat the state transition test under concurrency to find a time-of-check gap. The note [[API-Schema-Testing]] explains how to compare responses with documented shapes.

The final principle is that a field policy is code, not documentation. A comment in a specification does not enforce anything. The policy must be evaluated at runtime in the path that reads or writes the field. A test must verify it with a low-privilege account. A review that finds a policy described but not evaluated has found a gap.

## References

- [OWASP API Security Top 10 2023: API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/2023/en/3-broken-object-property-level-authorization/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [FastAPI response model documentation](https://fastapi.tiangolo.com/tutorial/response-model/) - FastAPI project. Accessed 2026-11-26.
- [Django REST Framework serializers](https://www.django-rest-framework.org/api-guide/serializers/) - Django Software Foundation. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [GraphQL authorization guidance](https://graphql.org/learn/authorization/) - GraphQL Foundation. Accessed 2026-11-26.
- [CWE-213: Exposure of Sensitive Information Due to Incompatible Policies](https://cwe.mitre.org/data/definitions/213.html) - MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
