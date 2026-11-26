---
title: "API3:2023 Broken Object Property Level Authorization"
aliases:
  - BOPLA
  - Broken Object Property Level Authorization
tags:
  - web-security
  - api-security
  - owasp-api-top-10
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API3:2023 Broken Object Property Level Authorization

> [!info]+ Key idea
>
> Broken Object Property Level Authorization happens when an API exposes fields the caller should not see, or accepts fields the caller should not change. OWASP combines excessive data exposure and mass assignment into API3 of the 2023 API Security Top 10 because both come from the same root cause: no authorization decision at the level of an individual object property.

## 1. Fundamentals

### What a property is

An object is a record such as a user profile. A property is one field of that record: an email address, a role, a password hash, an internal identifier, a discount flag, or a balance. APIs usually serialise objects to JSON (JavaScript Object Notation), where each property becomes a key and value pair.

Authorization decisions can be made at three levels:

1. Function level: may the caller use this endpoint?
2. Object level: may the caller touch this record?
3. Property level: may the caller see or set this particular field?

API3 is the third level. API1 covers the second, and API5 covers the first. A single endpoint can be correct at two levels and broken at the third. A user profile endpoint may correctly require a token, correctly return only the caller's own record, and still include the internal `isAdmin` field or accept a `role` field supplied by the caller.

### The two halves of API3

OWASP formed this category by merging two older 2019 categories. The official 2023 page names API3:2019 Excessive Data Exposure and API6:2019 Mass Assignment, and says the new category focuses on their shared root cause.

Excessive data exposure is an output problem. The API returns a full internal object to the client and relies on the frontend to hide sensitive fields. A browser that displays only the name field does not matter. An attacker calls the API directly and reads everything.

Mass assignment is an input problem. The API binds request fields directly onto a model object or database row. An attacker adds a field the user interface never sends, such as `role: admin`, `price: 0.01`, or `balance: 999999`, and the server writes it.

Both are property level failures. The first grants unauthorised read access to a property. The second grants unauthorised write access to a property.

### Why APIs are prone to this

Developers often reuse one object model for storage, business logic, and transport. That object is convenient, but it couples three different views of the data. The storage view needs every column. The transport view needs only the fields a client should receive. The write view needs only the fields a client may change. When one class serves all three, a change to the database schema silently changes the API contract. A new `internalNotes` column appears in every response without anyone deciding to expose it.

The same coupling makes mass assignment easy. A framework that binds JSON keys to model attributes will happily set `isAdmin` if it exists on the model. The developer never wrote code to accept that field, but the framework did.

### A simple example

A local mock API returns:

```json
{"id": 7, "name": "Alice", "email": "alice@lab.local", "role": "user", "passwordHash": "..."}
```

A frontend shows only `name` and `email`. An attacker calls the endpoint with `curl` and sees `role` and `passwordHash`. That is excessive data exposure.

The same API accepts a profile update body. An attacker sends:

```json
{"name": "Alice", "role": "admin"}
```

If the handler binds the whole body onto the user model and saves it, the attacker becomes an administrator. That is mass assignment. Both problems are property level authorization failures.

> [!warning]+ Hiding a field in the frontend is not protection
>
> The client is attacker-controlled. Any field delivered to the client can be read, modified, and replayed. The server must decide which properties leave and which properties enter.

### Terminology

| Term | Meaning |
|---|---|
| Serialization | Converting an internal object into a transport format such as JSON. |
| Binding or binding model | A framework feature that maps request fields onto an object. |
| Allowlist | An explicit set of permitted fields. Anything not listed is rejected or ignored. |
| Denylist | An explicit set of forbidden fields. Anything not listed is allowed, which is fragile. |
| DTO | Data Transfer Object, a dedicated structure for one API view of data. |
| Overposting | Sending more fields than the intended form or client would send. |

## 2. Technical Internals

### The serialization boundary

The trust boundary sits where internal state becomes a response. A correct API builds a response object field by field, or uses a serializer that declares fields explicitly. A broken API returns the database entity directly. In a local FastAPI lab, the difference looks like this:

```python
# Vulnerable local mock - DO NOT USE
@app.get("/api/users/{user_id}")
def get_user(user_id: int):
    row = database.get_user(user_id)   # full ORM object
    return row                          # everything is serialized
```

This handler depends on a lab `database` object and returns the whole row. The expected output is all stored columns, including any sensitive ones. That behaviour is the finding.

```python
# Corrected local mock with an explicit DTO
from pydantic import BaseModel

class PublicUser(BaseModel):
    id: int
    name: str
    email: str

@app.get("/api/users/{user_id}")
def get_user(user_id: int):
    row = database.get_user(user_id)
    if row is None:
        raise HTTPException(status_code=404, detail="Not found")
    return PublicUser(id=row.id, name=row.name, email=row.email)
```

The `PublicUser` model declares exactly three fields. FastAPI serialises only those fields, because Pydantic (a Python data validation library) drops undeclared keys by default. The `HTTPException` handles a missing record. Expected output is `id`, `name`, and `email` only.

### The binding boundary

Input binding is the reverse direction. A vulnerable handler accepts the request body as the model itself:

```python
# Vulnerable local mock - DO NOT USE
@app.patch("/api/users/me")
def update_user(body: UserModel, user=Depends(current_user)):
    user.name = body.name
    user.role = body.role          # caller controls this
    database.save(user)
```

The `body: UserModel` annotation lets the caller supply every field on the model. If `role` is on the model, it is writable.

```python
# Corrected local mock - explicit update DTO
class UserUpdate(BaseModel):
    name: str | None = None
    email: str | None = None

@app.patch("/api/users/me")
def update_user(body: UserUpdate, user=Depends(current_user)):
    if body.name is not None:
        user.name = body.name
    if body.email is not None:
        user.email = body.email
    database.save(user)
```

The `UserUpdate` model contains only fields an ordinary user may change. A `role` key in the request is ignored by Pydantic's default behaviour. Some teams prefer to reject unknown keys with `model_config = ConfigDict(extra="forbid")`, which turns a silent ignore into a visible `422` error and a log entry. Rejecting is better for detection because probing becomes obvious.

### Request and response flow diagram

```mermaid
flowchart TD
  C["Client sends update body"] --> S["Framework binds body to DTO"]
  S --> X{"Every field in allowlist?"}
  X -- "No" --> E["Return 422 and log field names"]
  X -- "Yes" --> H["Handler applies allowed changes"]
  H --> D["Database stores record"]
  D --> O["Response DTO selects public fields"]
  O --> R["Client receives response"]
```

The diagram shows two gates. The input gate at `Every field in allowlist?` prevents mass assignment. The output gate at `Response DTO selects public fields` prevents excessive data exposure. Both gates are explicit, and both are testable.

### Property level policy

Not every field is simply public or private. A manager may see a salary field for their team but not edit it. An accountant may edit an invoice total but not the customer address. A field may be writable only during creation and read-only afterwards. These rules need a policy that takes the principal, the action, and the field name. The serializer should call that policy instead of hardcoding one static list.

In GraphQL, this maps to field level resolvers and schema design. See [[GraphQL-Authorization]] and [[API-Property-Level-Authorization]] in this domain.

## 3. Security Analysis

### Root cause

The root cause is the absence of a per-property authorization decision on input and output. The API treats an object as an indivisible unit. It checks whether the caller may access the object, then returns or writes all of it. The real requirement is finer grained.

### Prerequisites

For excessive data exposure, the attacker only needs a valid request to the endpoint. For mass assignment, the attacker needs to know which fields exist on the model. Field names leak through error messages, API documentation, frontend JavaScript, mobile binaries, GraphQL introspection, and predictable naming conventions. An attacker can also discover fields by sending guesses and observing which ones change behaviour.

### Exploitation mechanism

The attack is a shape change, not a code injection. The attacker reads a normal request or response, then adds, removes, or changes keys.

For output, the attacker calls the API directly instead of through the application. A browser proxy shows the raw JSON. Scripts make the process repeatable.

For input, the attacker adds a key that the user interface does not send. A framework binder writes it onto the model. The server saves the model. The privilege change persists. A variant targets related objects by sending identifiers such as `ownerId` or `teamId`, effectively combining with [[API1-2023-Broken-Object-Level-Authorization]].

### Impact

OWASP describes the impact as information exposure or manipulation by unauthorised parties. Concrete outcomes include:

- Disclosure of password hashes, internal identifiers, private notes, API keys, or personal data.
- Privilege escalation through `role`, `isAdmin`, `scope`, or `tenantId`.
- Financial manipulation through price, discount, credit, or balance fields.
- Bypass of workflow state by setting `status` or `approved` directly.
- Corruption of audit fields such as `createdBy` or `updatedAt`.

### Detection

Detection focuses on diffs between the API contract and actual behaviour. Testers compare the response fields with the documented schema. Any extra field is a candidate finding. Testers also send each known field in an update request and check whether it changes. Automated schema testing is covered in [[API-Schema-Testing]].

Server-side logging can record rejected field names. A sudden appearance of `role` or `isAdmin` in update attempts is a strong signal. See [[API-Output-Filtering]] and [[API-Input-Validation]] for related controls.

### Prevention and mitigation

1. Use a separate DTO or schema for every API view. Never serialise a storage entity directly.
2. Apply an allowlist to writable fields. Reject unknown fields rather than ignoring them.
3. Evaluate a field level policy for sensitive properties, especially role, status, and money fields.
4. Treat fields that should never be client-set, such as owner and audit fields, as server-owned. Derive them from the principal and the system clock.
5. Add contract tests that assert the response contains no forbidden keys and that forbidden update fields produce an error.
6. Keep documentation in sync with the DTOs so reviewers notice new fields.
7. Log rejected fields with the principal and endpoint, but never log secrets.

> [!important]+ Allowlist, never denylist
>
> A denylist of forbidden fields breaks whenever a new sensitive column is added. An allowlist breaks safely: an unknown field is rejected until a human adds it deliberately.

### Common mistakes

- Returning an ORM object and assuming the frontend will ignore extra fields.
- Using `extra = "ignore"` everywhere, so dangerous overposting is silent.
- Relying on a database column being hidden because the UI has no input for it.
- Trusting a mobile app to send only safe fields.
- Adding a new internal column and forgetting that the shared model now exposes it.

## 4. Practical Implementation

### Local lab

Run a FastAPI mock on `127.0.0.1` with Pydantic models as shown above. Install with:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn pydantic requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This sets up an isolated lab and starts the local server. The expected Uvicorn startup line is illustrative. The mock database contains a single user named Alice with an extra `role` column to demonstrate the flaw.

### Reproducing excessive data exposure

```bash
curl -s -i "http://127.0.0.1:8000/api/users/7" \
  -H "Authorization: Bearer $ALICE_TOKEN"
```

The `-s` flag quiets progress output and `-i` shows headers. Against the vulnerable handler, the response body includes `role`. Against the corrected DTO, it does not. These are illustrative lab outcomes, not captured results.

### Reproducing mass assignment

```bash
curl -s -i -X PATCH "http://127.0.0.1:8000/api/users/me" \
  -H "Authorization: Bearer $ALICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","role":"admin"}'
```

The `-X PATCH` sets the method, `-H "Content-Type: application/json"` declares the body format, and `-d` supplies the JSON. A vulnerable handler saves the `role` change. A corrected handler returns `422` with `extra=forbid` or safely ignores the field with the default setting. Run this only against your local mock.

### A scripted field probe

```python
import requests

BASE = "http://127.0.0.1:8000/api/users/me"
HEADERS = {"Authorization": "Bearer <lab-token>"}

for field in ["role", "isAdmin", "balance", "ownerId"]:
    body = {field: "attacker-value"}
    r = requests.patch(BASE, json=body, headers=HEADERS, timeout=5)
    print(field, r.status_code)
```

This script sends four overposting attempts to the loopback mock. Install `requests` first. A secure API returns a client error for each. The printed lines are expected output classes, not captured output. The probe is safe because the target is a local lab with dummy data.

### Framework support

Django REST Framework serializers declare explicit fields and ignore undeclared ones, but developers must ensure the serializer does not include every model field by using `fields = "__all__"`. Express applications using Mongoose can set `strict: "throw"` or build a separate update object. SQLAlchemy models should never be passed directly to a JSON response helper. In each framework, the rule is the same: declare the fields.

## 5. Advanced Topics

### Field level policy engines

Large systems combine object level and property level rules in a policy service. A rule set may say that a manager may read salary for direct reports, that only payroll may write it, and that nobody may read another tenant's salary. The serializer asks the policy for each field. This centralises decisions and makes them auditable. The cost is latency, which teams reduce by batching field decisions into one call per object.

### Time-dependent and state-dependent fields

Some fields are writable only in certain states. An order's `status` may move from `draft` to `submitted` through a defined workflow. A generic update endpoint that accepts `status` breaks the workflow. The secure design exposes separate action endpoints such as `/submit` and `/cancel`, each with its own authorization and state machine. The same idea applies to email verification flags and payment confirmation fields.

### GraphQL considerations

GraphQL makes property level decisions visible in the schema. Every field has a resolver, and a field level resolver can check policy before returning a value. However, clients can request any field in the schema, so a sensitive field in the schema is a sensitive field on the wire unless introspection and field policy are restricted. See [[GraphQL-Schema]], [[GraphQL-Introspection]], and [[GraphQL-Authorization]].

### Automation in the pipeline

A contract test reads the OpenAPI (a machine-readable API description) schema and compares the response fields with the declared properties. A fuzzer sends known model field names as overposting attempts and flags any that persist. [[OpenAPI-Based-Testing]] and [[API-Fuzzing]] describe these techniques. The tests must include sensitive field names from the data model, not only from the public schema, otherwise the dangerous fields are never tried.

### Trade-offs

Rejecting unknown fields can break older clients that send harmless extra keys. A staged rollout that logs first and enforces later reduces disruption. Keeping a strict model per endpoint increases code volume but makes the security boundary explicit. The extra code is small compared with the cost of a data exposure incident.

> [!note]+ What was not tested
>
> The curl commands and Python script were written for a local lab and were not executed for this note. Field names and status codes are illustrative expectations. Confirm behaviour in your own mock before treating a result as verified.

### A worked comparison of the three authorization levels

It helps to hold one endpoint up to all three levels at once. Take `PATCH /api/users/7`, an endpoint that changes a profile.

At the function level, the API asks whether the caller is allowed to use a profile update endpoint at all. A read-only service account fails this check, and the response is `403`. At the object level, the API asks whether the caller owns user 7. A different ordinary user fails this check, and the response is `404`. At the property level, the API asks which fields in the body the caller may change. The owner may change `name` and `email` but not `role`, `tenantId`, or `passwordHash`. A request containing `role` fails this check, and the response is `422` or a documented field error.

Three separate decisions, three separate tests, three separate log entries. A team that records authorization decisions in one place can answer the question "why was this request denied" without reading handler code. A team that scatters checks cannot. The DTO pattern described earlier implements the property decision in a way that a reviewer can see at a glance, and the object decision belongs in a dependency or a scoped query that is reused everywhere.

This separation also guides incident response. If an incident shows that one user read another user's profile, the broken decision is at the object level. If an incident shows that users became administrators, the broken decision is at the property level. If an incident shows that an unauthenticated script reached a write endpoint, the broken decision is at the function level or in authentication. Naming the level correctly makes the fix precise instead of broad.

### How field names leak

A frequent objection is that an attacker cannot know a field exists. In practice, field names are among the easiest things to learn. Browser developer tools show the JSON returned to the frontend. A bundler may ship a TypeScript interface containing internal names. Error messages from a validation layer often list the expected model fields. A GraphQL schema publishes field names by design. Public documentation and example responses include them. Database naming conventions such as `is_admin`, `created_by`, and `account_balance` are predictable across projects. An attacker does not need a complete model; guessing a handful of common sensitive names is enough. This is why an allowlist is safe and a denylist is not: the attacker's guess set is larger than any denylist a developer can maintain.

## References

- [OWASP API Security Top 10 2023 — API3:2023 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Pydantic documentation — Models and Extra Fields](https://docs.pydantic.dev/latest/concepts/models/) — Pydantic maintainers. Accessed 2026-11-26.
- [FastAPI documentation — Response Models](https://fastapi.tiangolo.com/tutorial/response-model/) — FastAPI documentation. Accessed 2026-11-26.
- [CWE-915: Improperly Controlled Modification of Dynamically-Determined Object Attributes](https://cwe.mitre.org/data/definitions/915.html) — MITRE. Accessed 2026-11-26.
- [CWE-213: Exposure of Sensitive Information Due to Incompatible Policies](https://cwe.mitre.org/data/definitions/213.html) — MITRE. Accessed 2026-11-26.
- [Django REST Framework Serializers](https://www.django-rest-framework.org/api-guide/serializers/) — Django REST Framework documentation. Accessed 2026-11-26.
