---
title: "API5:2023 Broken Function Level Authorization"
aliases:
  - BFLA
  - Broken Function Level Authorization
tags:
  - web-security
  - api-security
  - owasp-api-top-10
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API5:2023 Broken Function Level Authorization

> [!info]+ Key idea
>
> Broken Function Level Authorization happens when an API lets a caller use a function they are not allowed to use, such as an administrative endpoint or an HTTP method reserved for managers. OWASP ranks this as API5 in the 2023 API Security Top 10, and distinguishes it from object level failures by the fact that the function itself should have been denied.

## 1. Fundamentals

### Function level versus object level

Authorization in an API has two common layers. Object level authorization asks whether the caller may touch a particular record. Function level authorization asks whether the caller may invoke a particular operation at all.

The distinction matters because the fix is different. If an ordinary user reads another user's invoice, the endpoint is legitimate for ordinary users and the missing check is on the record: that is [[API1-2023-Broken-Object-Level-Authorization]]. If an ordinary user calls `/api/admin/users` and the API returns the user list, the endpoint itself should have been denied: that is API5.

The official OWASP description points to complex access control policies with hierarchies, groups, and roles, and to an unclear separation between administrative and regular functions. Exploiting these issues gives attackers access to other users' resources or administrative functions.

### Why APIs make this easy

A browser application may hide an administrative link when the current user is not an administrator. An API has no such screen. Every endpoint is reachable by sending a request to its URL. A client cannot be trusted to omit a request because a button was hidden. If the server does not check the caller's privilege for the function, the function is public.

HTTP methods add another dimension. A developer may protect `GET /api/users` and forget `DELETE /api/users/7`. A routing framework may treat `PUT` and `PATCH` with different handlers, and only one has a privilege check. Attackers try every method on every path.

Administrative functions are often less tested than ordinary ones because few developers use them during routine work. That makes them a productive target.

### Simple examples

1. A regular user calls `POST /api/admin/invite` and creates a new administrator account.
2. A read-only API key calls `DELETE /api/orders/7` because only `GET` had a scope check.
3. A user with a free plan calls the paid export endpoint `/api/reports/full` directly.
4. A client sends `GET /api/users/export` where the developer expected only `GET /api/users/7` to exist.
5. A GraphQL mutation named `promoteUser` is present in the schema and any authenticated caller can execute it.

Each example is a function the caller should not reach. The object may not even exist yet, as with an invite endpoint.

> [!note]+ Overlap with other categories
>
> An endpoint that both requires admin and operates on a user-supplied identifier can have two defects. If the admin check is missing, record it as API5. If the admin check exists but the ownership check does not, record it as API1. See also [[API-Function-Level-Authorization]] for the general mechanism.

### Terminology

| Term | Meaning |
|---|---|
| Role | A named set of permissions, such as `user`, `manager`, or `admin`. |
| Scope | A permission attached to a token, common in OAuth 2.0. |
| Privilege | An approved ability to perform an action. |
| Elevation of privilege | Gaining abilities beyond those assigned to the caller. |
| Administrative function | An operation that changes system-wide state or other users. |
| Route | The mapping from a URL and method to a handler function. |
| Default deny | A policy where access is denied unless a rule explicitly allows it. |

## 2. Technical Internals

### Where the decision lives

A secure route declares its required privilege and a middleware or dependency enforces it before the handler runs. The declaration belongs beside the route, so a reviewer sees the requirement and the implementation together.

```python
# Vulnerable local mock - DO NOT USE
@app.post("/api/admin/invite")
def invite(body: InviteBody, user=Depends(current_user)):
    # Any authenticated user reaches this handler.
    return admin_service.invite(body.email)
```

This handler requires a token through `Depends(current_user)` but never checks a role. It depends on lab objects `InviteBody` and `admin_service`. Expected behaviour is that any authenticated caller can create an invite. That is the finding.

```python
# Corrected local mock with an explicit role requirement
from fastapi import Depends, HTTPException

def require_admin(user=Depends(current_user)):
    if "admin" not in user.roles:
        raise HTTPException(status_code=403, detail="Forbidden")
    return user

@app.post("/api/admin/invite")
def invite(body: InviteBody, admin=Depends(require_admin)):
    return admin_service.invite(body.email)
```

The `require_admin` dependency runs before the handler. It checks the `roles` collection on the validated principal and raises `403` when `admin` is absent. The handler receives the admin principal. The expected output for a regular user is `403`; for an admin it is the invite result.

### Method-aware authorization

A privilege rule must cover every method. One clean pattern is to attach the rule to the route object and to apply it in middleware that runs for all methods:

```python
# Local illustration of a route policy map
ROUTE_POLICY = {
    ("GET", "/api/users"): "user",
    ("POST", "/api/admin/invite"): "admin",
    ("DELETE", "/api/users/{id}"): "manager",
}

def required_role(method, path):
    return ROUTE_POLICY.get((method, path), "deny")
```

This map returns `deny` for any route not listed, which implements default deny. The path matching here is illustrative and does not handle templates in a real router; a production system uses the framework's route metadata instead. The key idea is that an unknown route has no privileges.

### Execution flow diagram

```mermaid
flowchart TD
  C["Client sends request with method and path"] --> A["Authentication builds principal"]
  A --> M["Authorization middleware finds required role"]
  M --> D{"Does principal have required role?"}
  D -- "No" --> F["Return 403 and log decision"]
  D -- "Yes" --> H["Run handler"]
  H --> O["Return response"]
  F --> L["Alert on repeated admin attempts"]
```

The diamond is placed before the handler. A common broken design puts the check inside only one branch of the handler, so other branches bypass it. Middleware placement makes the check unavoidable.

### Role hierarchies and scopes

Simple role strings break down in large systems. A manager in one department should not be a manager in another. A token may carry a scope such as `orders:read` rather than a role. An effective design separates three inputs: the principal's global role, the principal's relationship to the target tenant or department, and the token's scope. The function policy combines them. For example, `DELETE /api/orders/{id}` may require the scope `orders:write`, a department manager role in the order's department, and a state where the order is not yet paid.

### GraphQL function authorization

In GraphQL, operations are named in the document rather than in the URL. A client can send any query or mutation name it knows. A mutation that changes system state needs the same privilege check as an administrative route. Field level authorization is covered in [[GraphQL-Authorization]] and schema exposure in [[GraphQL-Introspection]].

## 3. Security Analysis

### Root cause

The root cause is a missing or incomplete privilege check on an operation. Incomplete checks are common: a rule covers `GET` but not `POST`, one admin route but not a sibling, the production hostname but not a staging hostname that reaches the same database, or the current API version but not an older one. Version drift and shadow deployments are frequent sources. See [[API9-2023-Improper-Inventory-Management]].

### Prerequisites

An attacker needs authentication on an endpoint that has no privilege check, or a valid token whose scope is broader than intended. Discovery is straightforward because API documentation, JavaScript bundles, error messages, and GraphQL introspection reveal route names. Even without documentation, attackers guess conventional paths such as `/admin`, `/export`, and `/internal`.

### Exploitation mechanism

The attacker enumerates routes and methods, then sends each request with a low-privilege token and observes the response. A `200` with data or a state change is a finding. A `403` means the check held. A `404` may mean the route does not exist or that the API hides it; the attacker then checks for differences in response time or headers.

Two variants deserve attention. Method override headers such as `X-HTTP-Method-Override` can turn a permitted `POST` into a forbidden `DELETE` if the framework honours the header after authorization. Path normalization differences can let a request match a protected route at the gateway and an unprotected route in the application.

### Impact

OWASP names access to other users' resources and administrative functions. Consequences include creating accounts, changing roles, reading system-wide data, exporting databases, deleting records, modifying configuration, and triggering internal workflows. Because administrative functions often have wide reach, impact can be higher than a single-object BOLA.

### Detection

Reviewers build a matrix of roles against routes and methods. Each cell must show an explicit decision. Testers automate the matrix with a low-privilege token and assert `403` for every administrative route. Logs should record the required role, the principal's roles, and the outcome for denied requests. A client that probes many administrative paths in a short time is a strong signal; see [[Endpoint-Enumeration]].

### Prevention and mitigation

1. Enforce authorization in middleware or a central policy layer before the handler runs.
2. Declare the required privilege on every route, and default to deny when no declaration exists.
3. Cover every HTTP method on every path, including uncommon methods and method overrides.
4. Separate administrative routes into their own application or network segment where practical.
5. Validate token scopes as well as roles.
6. Apply the same policy to every API version and environment.
7. Write role-by-route tests and block deployment on failure.
8. Log denials without exposing sensitive data.

> [!warning]+ Deny by default
>
> If a new route is added and nobody declares a privilege, the route must be inaccessible. A framework that defaults to allowing is one forgotten line away from an administrative backdoor.

### Common mistakes

- Checking `isAdmin` in the frontend only.
- Protecting `/api/admin/*` with a wildcard that misses `/api/internal/*`.
- Adding a new method to an existing route without adding a check.
- Assuming a hidden route is a protected route.
- Trusting a scope claim that was not validated as part of token verification.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock with two roles, `user` and `admin`, and the invite route shown above. The expected Uvicorn startup line is illustrative. Tokens are lab-only strings.

### Testing the matrix with curl

```bash
curl -s -i -X POST "http://127.0.0.1:8000/api/admin/invite" \
  -H "Authorization: Bearer $USER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"new@lab.local"}'
```

`-X POST` selects the method, and `-d` supplies a dummy body. With the vulnerable handler the response is `200` and an invite is created. With `require_admin` the response is `403`. These are illustrative lab outcomes, not captured output.

```bash
curl -s -i -X DELETE "http://127.0.0.1:8000/api/users/7" \
  -H "Authorization: Bearer $USER_TOKEN"
```

This checks a second method on a different route. A secure mock returns `403` for an ordinary user. Always test methods beyond `GET`.

### A role matrix script

```python
import requests

BASE = "http://127.0.0.1:8000"
ROUTES = [
    ("GET", "/api/users"),
    ("POST", "/api/admin/invite"),
    ("DELETE", "/api/users/7"),
]
USER_HEADERS = {"Authorization": "Bearer <lab-user-token>"}

for method, path in ROUTES:
    r = requests.request(method, BASE + path,
                         headers=USER_HEADERS, json={}, timeout=5)
    print(method, path, r.status_code)
```

This script walks a small role matrix against the loopback mock and prints each status. Install `requests` first. Expected classes are `200` for the permitted route and `403` for the two privileged routes. The printed values are illustrative; run the lab to record real ones. Do not point the script at a shared system.

### Framework support

Django REST Framework permission classes provide a central place to check roles and scopes. Express middleware can wrap route groups with a role guard. FastAPI dependencies work as shown. In each case the critical requirement is that the guard runs before business logic for every method.

## 5. Advanced Topics

### Policy as code

Large organisations express function authorization as declarative policy, for example: a principal with role manager in the same department as the resource may cancel an order. A policy engine evaluates the rule against attributes of the principal, the action, and the resource. This approach avoids dozens of hand-written role checks. It also makes audits possible, because the policy file is the single source of truth. The trade-off is a new component that must itself be secured and monitored.

### Administrative plane separation

A strong architecture places administrative functions on a different hostname, in a different network segment, behind a separate identity provider, or in a separate service with no public route. A regular user token is not accepted there. This is defence in depth: even if a role check is missed, the attacker cannot reach the function. The cost is operational complexity and a second deployment pipeline.

### Version and environment drift

Older API versions often keep weaker authorization because they are frozen for compatibility. Attackers look for `/v1/admin` routes that the current version removed. Inventory management, covered in [[API9-2023-Improper-Inventory-Management]], is the control. Every version must either inherit the current policy or be retired with a documented date.

### Automation and detection engineering

A continuous integration job reads the route table and asserts that each route has a declared privilege and a negative test with a low-privilege token. A runtime rule alerts when a low-privilege principal requests an administrative path more than a few times. Burp Suite and OWASP ZAP can drive the negative tests; Postman collections can store them. See [[API-Authorization-Testing]] and [[API-Security-Automation]].

### Trade-offs

Fine-grained function policies reduce blast radius but increase the number of decisions to maintain. Broad admin roles are simple but dangerous. A compromise is to keep a small number of well-understood roles, add scopes for cross-cutting abilities such as export, and use relationship checks only where the data model demands them.

> [!note]+ What was not tested
>
> The code and commands are lab illustrations written for this note. They were not executed for this note. Status codes depend on the mock implementation and the token used.

### Worked example: a full route matrix

A small matrix makes the design concrete. Imagine a lab API with six routes and three roles. The matrix below records the decision for each cell. An empty decision is a defect, because silence means somebody forgot to choose.

| Route and method | Anonymous | User | Manager | Admin |
|---|---|---|---|---|
| `GET /api/users/me` | Deny | Allow | Allow | Allow |
| `GET /api/orders` | Deny | Allow own | Allow department | Allow all |
| `POST /api/orders` | Deny | Allow | Allow | Allow |
| `DELETE /api/orders/{id}` | Deny | Deny | Allow own department | Allow |
| `POST /api/admin/invite` | Deny | Deny | Deny | Allow |
| `GET /api/audit/export` | Deny | Deny | Deny | Allow with scope |

Notice that the cells are not just allow and deny. Some require an object level or relationship condition, shown as "Allow own" and "Allow department". Those cells need two checks: the function check from this note and the object or relationship check from API1. A test suite that only checks status codes for a fixed identifier misses the conditional cells. The test must create objects owned by different principals and verify each combination.

The anonymous column is where many defects hide. A route that calls the authentication dependency is not necessarily protected from anonymous access if the dependency is optional or placed after the handler logic. Verify by sending the request with no credential at all.

### Administrative surfaces beyond routes

Function level authorization also applies to background jobs, message queue consumers, scheduled tasks, and internal endpoints used by other services. These surfaces have no browser and often no route policy. A queue message that says "promote user" is a function call in disguise. The consumer must verify that the sender is allowed to request that action, using a signed message or a service identity. A service mesh can restrict which workloads may publish to a queue topic, but the consumer still validates the action. See [[Service-to-Service-Authorization]] and [[Microservice-Authentication]] for the supporting architecture.

The same reasoning applies to command line administration tools and database migration scripts. A script that resets a password is a privileged function even though it has no HTTP route. Access to the host is then the effective authorization control, which is why host hardening and SSH key management belong to the same design review. A report that lists only HTTP routes understates the attack surface. When you map functions, include every way a human or a service can trigger a state change: routes, queues, jobs, scripts, and administrative consoles. Each one needs an identified caller and an explicit decision.

A final practical point concerns client caches. A frontend that caches an administrative response may display it to a user who no longer has the role. Authorization must be enforced on each request, not only at login. If a role is removed, existing tokens remain valid until expiry unless the system supports revocation. High privilege tokens should therefore be short-lived, and a role change should invalidate them. See `04-Authentication-Security/` for the token lifecycle.

### Applied context

This section applies the ideas above to Broken Function Level Authorization. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses operation level privileges, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

A useful way to fix the ideas in this note is to build a tiny end to end scenario. Start two dummy principals on the loopback mock and give each one a small object. Walk the scenario once with the correct principal and observe the expected result. Then walk it again with the other principal and observe the difference. The contrast is the lesson: a control is real only when the wrong principal is denied.

Write down each step before you send it. Record the request method, the path, the headers that carry identity, and the body. After each request, check the stored state as well as the status code. A response can be polite while a change still happened. This habit of checking state separates a careful test from a quick probe.

Repeat the scenario after you apply a fix. The same two requests should now produce different results. Keep both recordings as a regression pair. Future changes can then be compared against a known good and a known bad case, which makes review faster and less subjective.

### What the client controls

It helps to separate values the client controls from values the server owns. The client controls the document or request body, the headers it sends, the query string, the chosen method, and the order of operations. The server owns the schema, the policy, the identity derived from a validated credential, and the state stored in the database. Security failures appear when a server-owned decision is moved into the client or derived from a client-controlled value.

A frontend may hide a button, omit a field, or validate a number before sending it. None of that is a security control. An attacker does not use that frontend. They send requests directly. Every rule that matters must be enforced again on the server, using a principal that the client cannot choose.

When you review a feature, list the client-controlled values first. For each one, ask where the server validates it and which decision depends on it. A value that reaches a database query, a redirect, an outbound request, or a response field without a clear check is a candidate finding. This simple inventory of inputs and decisions catches more issues than a checklist of attack names.

## References

- [OWASP API Security Top 10 2023 — API5:2023 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authorization Testing Automation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) — FastAPI documentation. Accessed 2026-11-26.
- [Django REST Framework Permissions](https://www.django-rest-framework.org/api-guide/permissions/) — Django REST Framework documentation. Accessed 2026-11-26.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Testing for Bypassing Authorization Schema](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/02-Testing_for_Bypassing_Authorization_Schema) — OWASP. Accessed 2026-11-26.
