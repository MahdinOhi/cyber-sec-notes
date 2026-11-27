---
title: API Authorization and Rate Limiting
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - authorization
  - rate-limiting
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-api-security/
  - https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
---

# API Authorization and Rate Limiting

> [!info]+ Key idea
>
> Every API request needs two decisions: may this caller perform this action on this object, and may the caller send this many requests. Both decisions must be made on the server.

## Introduction

Application programming interfaces (APIs) expose data and functions directly. A browser application may hide a button, but an attacker can call the endpoint behind it. This makes server-side authorization essential.

APIs also have a availability dimension. A client can call an endpoint thousands of times per minute. Without limits, one client can exhaust CPU, database connections, or a third-party quota. Rate limiting protects availability and reduces the speed of guessing attacks.

Two OWASP risks dominate this area. Broken object level authorization lets a caller access another user's record by changing an identifier. Unrestricted resource consumption lets a caller exhaust shared resources. See [[17-API1-BOLA]], [[21-API5-Broken-Function-Level-Authorization]], [[19-API3-Broken-Object-Property-Level-Authorization]], and [[20-API4-Unrestricted-Resource-Consumption]].

## Authorization Fundamentals

Three questions are often confused.

1. Authentication: who is calling? This depends on a token or session.
2. Function-level authorization: may this caller use this endpoint or action? A normal user must not reach an administrative function.
3. Object-level authorization: may this caller act on this specific object? A user may read their own order but not another user's order.

A fourth question matters for modern APIs: property-level authorization. Even when a caller may update an object, they may not be allowed to change every field. A user can update their display name but not their role.

> [!important]+ Absence of a button is not authorization
>
> Hiding a control in the user interface changes what a normal user sees. It does not stop a request sent directly to the API. Every endpoint must enforce authorization itself.

## Authorization Architecture

A sound design makes authorization a central decision rather than scattered checks.

```mermaid
flowchart TD
  A["Incoming request"] --> B["Authenticate token or session"]
  B --> C["Resolve requested action and object"]
  C --> D["Authorization policy decision"]
  D --> E{"Allowed?"}
  E -->|no| F["Return generic 403 or 404"]
  E -->|yes| G["Validate request body fields"]
  G --> H["Apply rate limit"]
  H --> I["Execute operation and log"]
```

The diagram shows the order. Authentication comes first. Authorization happens before the body is trusted or the operation runs. Rate limiting is shown after authorization; some teams place it earlier to reduce load on policy checks. Both orders are defensible. Record the choice.

### Deny by Default

An authorization system must deny access unless a rule explicitly allows it. A system that allows access unless a rule denies it will fail when a new endpoint is added and nobody writes the rule.

### Centralize the Decision

Put authorization in middleware, a policy layer, or a shared service. Hand-written checks inside every handler drift apart. A central layer also gives you one place to log decisions and one place to add tests.

### Check Ownership and Tenancy

In a multi-tenant system, every query must include the tenant or owner constraint. The safest pattern is to derive the tenant from the authenticated principal, not from a request parameter. A caller must never choose their own tenant identifier in a query.

```python
def orders_for(caller):
    return db.query(
        "SELECT id, total FROM orders WHERE owner_id = ?",
        (caller.id,),
    )
```

Explanation: the owner filter comes from the authenticated caller. An attacker cannot change it through the request. Code status: NOT_TESTED.

### Property-Level Checks

When a caller updates an object, compare the submitted fields against an allowlist for that caller's role. Reject unexpected fields instead of ignoring them. Silently ignoring a `role` field can hide a flaw in the client while leaving the server vulnerable to a direct request.

## Vulnerable and Corrected API Code

Purpose: demonstrate object-level authorization failure and its correction in a local Flask API.
Prerequisites: Python 3.9 or later. Dependencies: Flask. Installation: `pip install flask`.

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.get("/api/orders/<order_id>")
def get_order_vulnerable(order_id):
    row = db.fetch_order(order_id)          # no ownership check
    return jsonify(row)
```

Vulnerable version explanation: any caller who knows an order identifier can read the order. The identifier is the only access control. Code status: NOT_TESTED.

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get("/api/orders/<order_id>")
def get_order_corrected(order_id):
    caller = authenticate(request)
    if caller is None:
        return jsonify({"error": "unauthorized"}), 401
    row = db.fetch_order(order_id)
    if row is None or row.owner_id != caller.id:
        return jsonify({"error": "not found"}), 404
    return jsonify({"id": row.id, "total": row.total})
```

Corrected version explanation: the function authenticates the caller, loads the object, and compares ownership. It returns 404 for both a missing object and an unauthorized object, which avoids revealing that the identifier exists. The response includes only fields the caller may see.

Expected output format: a JSON object on success; a JSON error with status 401 or 404 on failure. Error handling: database errors should be caught at the boundary and logged without exposing details. Limitations: this example assumes a synchronous helper `authenticate`; a real application should use a framework integration. Code status: NOT_TESTED.

> [!tip]+ Use 404 consistently for object denial
>
> Returning 403 confirms that the object exists. Returning 404 for both missing and unauthorized objects reduces information disclosure. Choose one behaviour and apply it consistently.

## Function-Level Authorization

A route that performs an administrative action must check the caller's role or permission before doing work.

```python
ADMIN_ACTIONS = {"export_all", "disable_user"}

@app.post("/api/admin/<action>")
def admin_action(action):
    caller = authenticate(request)
    if caller is None:
        return jsonify({"error": "unauthorized"}), 401
    if action not in ALLOWED_ADMIN_ACTIONS:
        return jsonify({"error": "not found"}), 404
    if "admin" not in caller.roles:
        return jsonify({"error": "not found"}), 404
    return perform_admin_action(action)
```

Explanation: the action is checked against a fixed set, and the role is checked before execution. Using a fixed set prevents an attacker from choosing an arbitrary internal function name. Code status: NOT_TESTED.

## Rate Limiting Fundamentals

Rate limiting restricts the number of requests a client may make in a window. It is not the same as throttling, which smooths traffic. A rate limit enforces a policy and returns an explicit rejection.

Common algorithms include the following.

- Fixed window: count requests in a calendar window such as one minute. Simple, but a client can send twice the limit around a boundary.
- Sliding window log: keep timestamps for each request and discard old ones. Accurate but memory-heavy.
- Sliding window counter: combine counts from the current and previous windows. A good balance of accuracy and cost.
- Token bucket: a bucket fills at a fixed rate and each request removes a token. Allows short bursts within a sustained limit.
- Leaky bucket: requests enter a queue that drains at a fixed rate. Smooths traffic.

> [!important]+ Choose the key carefully
>
> A limit keyed only by source address punishes users behind a shared address and fails when an attacker has many addresses. Use a combination of account, API key, and source address. Apply stricter limits to unauthenticated traffic.

### Rate Limiting in Practice

Apply limits to authentication endpoints, password reset, search, export, and any endpoint that calls a paid external service. Use different limits for different endpoints because their costs differ.

Return HTTP 429 with a `Retry-After` header. Include a short, consistent error body. Do not return details that help an attacker tune their behaviour.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Derive limit key"]
  B --> C["Increment counter in shared store"]
  C --> D{"Count within limit?"}
  D -->|no| E["Return 429 with Retry-After"]
  D -->|yes| F["Process request"]
  F --> G["Log limit usage"]
```

The diagram shows the decision. The counter must live in a shared store such as Redis when multiple application instances serve traffic. A per-process counter gives each instance a separate budget and is easy to bypass.

## Vulnerable and Corrected Rate Limiters

The following vulnerable function has no limit at all.

```python
def handle_login_vulnerable(username, password):
    return verify_credentials(username, password)
```

Explanation: an attacker can call this function as fast as the network allows. Code status: NOT_TESTED.

A simple single-process limiter illustrates the idea.

```python
import time

EVENTS = {}

def allow_request(key: str, limit: int = 5, window: int = 60) -> bool:
    now = time.monotonic()
    recent = [stamp for stamp in EVENTS.get(key, []) if now - stamp < window]
    recent.append(now)
    EVENTS[key] = recent
    return len(recent) <= limit

def handle_login_corrected(username, password, source):
    key = f"login:{source}:{username}"
    if not allow_request(key):
        return None
    return verify_credentials(username, password)
```

Explanation: the function keeps timestamps in a dictionary and rejects requests beyond the limit. The key combines source and account.

Expected output format: a boolean from `allow_request` and either a credential result or `None`. Error handling: this example has no persistence or concurrency control. Limitations: the dictionary grows without cleanup, is lost on restart, and is not shared across processes. Use a maintained library and a shared store in production. Code status: NOT_TESTED.

## Verification Script

The following script sends repeated requests to a local endpoint and reports status codes. It uses `requests`.

Purpose: confirm that a local API rejects requests beyond its limit.
Prerequisites: Python 3.9 or later and a running local API. Dependencies: `requests`. Installation: `pip install requests`.

```python
import requests

BASE = "http://127.0.0.1:5000"

codes = []
for _ in range(10):
    response = requests.post(
        f"{BASE}/api/login",
        json={"username": "synthetic", "password": "synthetic"},
        allow_redirects=False,
        timeout=5,
    )
    codes.append(response.status_code)
    retry_after = response.headers.get("Retry-After")
    if retry_after:
        print(f"Retry-After: {retry_after}")

print(f"status codes: {codes}")
print(f"rate limited: {429 in codes}")
```

Explanation: the script sends ten synthetic login attempts and prints the status codes. A working limiter produces at least one 429. The `Retry-After` header is printed when present.

Expected output format: optional header lines, then two summary lines. This note does not print results because it was not executed. Error handling: connection errors raise exceptions. Limitations: the script does not verify that the limit is shared across instances. Code status: NOT_TESTED.

Testing method: run the script against the vulnerable and corrected versions. The vulnerable version never returns 429; the corrected version does.

## Common Mistakes

1. Trusting a client-supplied tenant or owner identifier.
2. Checking authorization only in the browser application.
3. Allowing unexpected fields in update requests.
4. Using a global rate limit that one noisy client can exhaust.
5. Counting requests in process memory on several instances.
6. Returning 403 for an unauthorized object when 404 is the consistent policy.
7. Forgetting to limit expensive endpoints and external calls.
8. Logging full tokens alongside authorization decisions.

## Mapping to Standards

| Control | API risk | ASVS area | WSTG area |
|---|---|---|---|
| Object ownership check | [[17-API1-BOLA]] | Access control | Authorization tests |
| Function role check | [[21-API5-Broken-Function-Level-Authorization]] | Access control | Authorization tests |
| Field allowlist | [[19-API3-Broken-Object-Property-Level-Authorization]] | Data protection | Input validation tests |
| Request limits | [[20-API4-Unrestricted-Resource-Consumption]] | Business logic | Denial of service tests |

## Token Validation and Scope

Authorization is only as good as the identity it uses. A JSON Web Token (JWT) is a signed credential. The server must validate its signature, issuer, audience, and expiry on every request. Skipping audience validation allows a token intended for another service to be accepted.

```python
def validate_token(token: str, expected_audience: str):
    claims = decode_and_verify_signature(token)
    if claims["iss"] != TRUSTED_ISSUER:
        raise ValueError("untrusted issuer")
    if expected_audience not in claims["aud"]:
        raise ValueError("wrong audience")
    if claims["exp"] < current_time():
        raise ValueError("expired token")
    return claims
```

Explanation: the helper checks issuer, audience, and expiry in addition to the signature. Prerequisites: a maintained JWT library. Do not implement signature verification by hand. Limitations: this is illustrative; a real library also checks algorithms and key identifiers. Code status: NOT_TESTED.

Scope and permissions in a token should be narrow. A token that grants all actions to a client is a single point of failure. Prefer short-lived tokens with limited scope, and check the required permission for each operation.

> [!warning]+ Do not trust an unverified claim
>
> Reading a JWT without verifying its signature is equivalent to trusting a statement made by the caller. Always verify before using any claim for authorization.

## Batch and GraphQL Endpoints

Batch endpoints accept many identifiers in one request. They make object-level authorization harder because the server must check every identifier. A common flaw is to check the first identifier and then process the rest.

```python
@app.post("/api/orders/batch")
def batch_orders():
    caller = authenticate(request)
    ids = request.json.get("ids", [])
    if len(ids) > 50:
        return jsonify({"error": "too many ids"}), 400
    results = []
    for order_id in ids:
        row = db.fetch_order(order_id)
        if row is None or row.owner_id != caller.id:
            return jsonify({"error": "not found"}), 404
        results.append({"id": row.id, "total": row.total})
    return jsonify(results)
```

Explanation: the ownership check is inside the loop, so every identifier is validated. The batch size limit prevents a caller from turning one request into a massive database query. Code status: NOT_TESTED.

GraphQL has a similar issue. A single request can contain several queries and mutations. Authorization must be applied at the field and object level for each item in the request. Depth and complexity limits protect against expensive queries. Do not rely on the client to send only permitted fields.

## Distributed Rate Limiting

A single-process counter fails when an application runs several instances. Use a shared store with atomic operations.

- Redis with an increment command and an expiry on the key is a common choice.
- The key should include the limit scope, such as `login:source:user`.
- Set an expiry so that keys do not live forever.
- Use an atomic increment so that concurrent requests cannot race.
- Decide what happens when the store is unavailable. Failing open allows abuse; failing closed causes an outage. Document the choice.

Cost-based limits are more accurate than request counts. A search that scans a large table costs more than a health check. Assign a cost to each endpoint and deduct tokens accordingly. This protects expensive operations without penalizing cheap ones.

## Review Checklist

1. List every endpoint and the action it performs.
2. Confirm that each endpoint authenticates the caller.
3. Confirm that each endpoint checks function-level permission.
4. Confirm that each endpoint checks object ownership using identity from the token.
5. Confirm that update endpoints use a field allowlist.
6. Confirm that batch endpoints check every identifier.
7. Confirm that limit keys include account and source where appropriate.
8. Confirm that limits use a shared store across instances.
9. Confirm that 429 responses include `Retry-After`.
10. Add tests that call endpoints as a second synthetic user.

## Worked Multi-Tenant Example

A tenant boundary is a common place for authorization failure. The safe pattern is to select the tenant from the authenticated principal on every query.

```python
def list_projects(caller):
    tenant_id = caller.tenant_id
    return db.query(
        "SELECT id, name FROM projects WHERE tenant_id = ?",
        (tenant_id,),
    )
```

The unsafe pattern accepts a tenant identifier from the request and trusts it. An attacker changes the value and reads another tenant's projects. If a privileged user legitimately needs to switch tenants, implement an explicit impersonation flow with audit logging and a separate permission.

## Testing Authorization Systematically

Authorization testing needs a second identity. Create two synthetic users with different data and permissions. Then run the same request matrix with each identity.

| Request | User A | User B |
|---|---|---|
| Read own object | 200 | 200 for own object |
| Read other user's object | 404 | 404 |
| Administrative action | 404 | 200 if admin |
| Update own object | 200 | 200 |
| Update other user's object | 404 | 404 |
| Update forbidden field | 400 | 400 |

A result that differs from the table is a finding. Record the endpoint, the identifier, the identity, and the status code. Repeat the test after remediation. This matrix is a practical application of [[28-WSTG]] authorization tests and supports [[27-ASVS]] verification.

## Rate Limit Testing

Rate limit testing uses a small number of requests and a synthetic identity. Send requests up to the limit and just beyond it. Record the status code and the `Retry-After` value. Confirm that a legitimate request still works after the window resets.

Test more than one key. If the limit is per account, a second account should have its own budget. If the limit is per source address, note that a shared address changes the result. Test an expensive endpoint separately, because its limit should be lower.

> [!note]+ Respect the lab boundary
>
> These tests send repeated requests. Run them only against a local or authorized test environment. Do not run them against a shared service, where they can look like an attack.

## Observability and Alerting

Authorization and rate limiting produce useful signals. Log denied decisions with a reason code, a correlation identifier, and the authenticated principal. Do not log tokens or full request bodies.

Useful alerts include a spike in denied object accesses, many rate-limit responses from one key, and a successful login followed by many denied actions. These patterns are described in [[13-A09-2025-Security-Logging-and-Alerting-Failures]]. Keep the alert rules simple at first and tune them with real data.

Avoid alert fatigue. A rule that fires constantly will be muted. Choose thresholds that indicate a change in behaviour rather than routine noise.

## Choosing Between Central and Local Checks

Central checks in middleware are consistent and easy to test. Local checks inside a handler can express fine-grained rules that a central layer cannot know. Most systems need both.

A practical split is to let middleware answer "is this caller authenticated and do they have the general permission for this route?" and let the handler answer "does this caller own this specific object?". Document the split so that no reviewer assumes the other layer covered a question.

If a route changes its permission requirements, update the central rule and the test together. A stale route table is a common source of function-level authorization flaws.

## Common Failure Patterns

Reviewers can find most authorization flaws by looking for a short list of patterns.

1. An endpoint that accepts an owner or tenant identifier from the request body.
2. An ownership check that happens only for one HTTP method.
3. A batch endpoint that checks the first identifier and processes the rest.
4. An update endpoint that accepts any field from the client.
5. A role check that relies on a claim that was read without signature verification.
6. A path that is exempted from the central middleware "temporarily".

Each pattern has a concrete fix. Derive identity from the verified token. Apply the check to every method. Validate every identifier in a batch. Use a field allowlist. Verify the token before reading claims. Remove exemptions or replace them with an explicit control.

## Explaining Rate Limits to Clients

A rate limit is part of an API contract. Document the limits for each endpoint group and the behaviour when a limit is reached. Clients can then back off gracefully rather than retrying in a tight loop.

Use `Retry-After` to tell a client when to try again. Use a consistent error body so that client code can parse it. Avoid changing the limit without notice, because a small change can break a client that assumed a larger budget.

> [!note]+ Limits are not a security boundary alone
>
> Rate limiting slows abuse. It does not replace authorization, input validation, or authentication. Treat it as one layer in a defence-in-depth design.

## Measuring Both Controls

Track denied authorization decisions and rate-limit rejections separately. A spike in one does not explain a spike in the other. Denied object access may indicate a broken client or a probing attempt. Rate-limit rejections may indicate a misconfigured integration.

Record the identity, the endpoint, and the reason code without logging secrets. Review the top five endpoints by denial count each week. This is a small routine that catches both attacks and bugs.

## Final Checklist

Run this review before approving an API release.

1. Every endpoint authenticates the caller with a verified credential.
2. Every endpoint checks the required permission and the specific object.
3. Owner and tenant values come from the authenticated principal.
4. Update endpoints use a field allowlist.
5. Batch endpoints validate every identifier.
6. Limits use a shared counter and return 429 with `Retry-After`.
7. Denied decisions are logged without secrets.
8. A two-user test matrix exists and passes.

The checklist is deliberately short. It covers the failures that appear most often in API assessments. See [[16-OWASP-API-Security-Top-10-2023-Overview]] for the full risk catalog.

## Summary

APIs need server-side authorization for every action and object, plus limits on how much work a caller may request. Centralize the decisions, deny by default, derive identity from the authenticated principal, and use shared counters for limits.

## References

- [OWASP API Security Project](https://owasp.org/www-project-api-security/) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Denial of Service Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [RFC 6585 status code 429](https://www.rfc-editor.org/rfc/rfc6585) — IETF. Accessed 2026-11-27.
