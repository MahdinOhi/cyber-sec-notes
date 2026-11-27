---
title: Access Decision Flow
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - access-decision
  - architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Access Decision Flow

> [!info]+ Key idea
>
> An access decision is a pipeline: identify the subject, identify the object and action, build a security context, evaluate policy, enforce the result, and log the outcome. Every stage must fail closed.

## Introduction

When a request arrives at a protected resource, the system performs a sequence of checks. Engineers often call this the access decision flow. A clear flow makes it possible to reason about where a check belongs and what happens when a stage fails.

The flow in this note is the reference flow for the Authorization category. Later notes refine individual stages. [[06-Policy-Architecture-PDP-PEP]] splits the decision into separate components. [[17-Broken-Access-Control]] describes what happens when stages are skipped.

> [!note]+ Deny by default
>
> If any stage fails, the request is denied. There is no stage whose failure means "allow". This rule sounds obvious, but many real systems violate it through catch-all handlers or default allow rules.

## The canonical flow

The diagram shows the complete decision from request to response.

```mermaid
flowchart TD
  A["Request arrives at edge"] --> B["Transport security and request parsing"]
  B --> C["Route resolves to an action"]
  C --> D{"Authentication required"}
  D -- Yes --> E["Verify session or token"]
  E --> F{"Credential valid"}
  F -- No --> G["Return 401 and record event"]
  D -- No --> H["Use anonymous subject"]
  F -- Yes --> I["Build security context from trusted sources"]
  H --> I
  I --> J["Resolve object and load object attributes"]
  J --> K{"Object exists"}
  K -- No --> L["Return 404"]
  K -- Yes --> M["Evaluate policy with subject, action, object, context"]
  M --> N{"Decision"}
  N -- Deny --> O["Return 403 and record event"]
  N -- Allow --> P["Apply data-layer filters"]
  P --> Q["Handler produces response"]
  Q --> R["Write audit log with decision inputs"]
```

The diagram has several important features.

First, authentication is conditional. Public endpoints skip it and use an anonymous subject. That is acceptable only when the policy explicitly allows anonymous access.

Second, object existence is checked before policy evaluation in many systems. Returning 404 for missing objects avoids confirming existence. The order is not universal; some systems evaluate policy first. What matters is that a missing object never produces a data leak.

Third, data-layer filters run after the decision. This is the second line of defense against object reference attacks.

Fourth, audit logging happens at the end and records the inputs, not only the outcome. See [[31-Authorization-Audit-Logging]].

## Stage details

### Stage 1: Edge checks

The edge performs transport security, request size limits, and parsing. Transport Layer Security (TLS) protects data in transit. Request limits reduce denial-of-service risk. Parsing produces a structured request object.

Authorization relevance: the edge may set trusted attributes such as the observed client network. These attributes must be set by infrastructure, not by the client.

### Stage 2: Route and action resolution

The router maps the path and method to a handler. The handler identifies the business action. Do not rely on the HTTP method alone. A POST route may perform a read, and a GET route may perform a privileged export.

Authorization relevance: function-level authorization belongs here or immediately after. See [[19-Broken-Function-Level-Authorization]].

### Stage 3: Authentication

The system verifies the session or token. A session cookie is looked up in server-side storage. A token is checked for signature, issuer, audience, expiry, and required claims. A mutual Transport Layer Security connection supplies a client certificate identity.

Authorization relevance: this stage produces the subject. It does not decide permission.

### Stage 4: Security context construction

The system loads current attributes from trusted stores. These include roles, group memberships, tenant, and employment status. Object attributes are loaded when the object is resolved.

Authorization relevance: attribute freshness determines decision freshness. Short-lived caches reduce stale decisions. See [[04-Security-Context-and-Access-Policy]].

### Stage 5: Policy evaluation

The policy engine or helper evaluates rules. It receives subject, action, object, and context. It returns allow or deny. It may also return an obligation, such as "allow but log details" or "allow only during business hours".

Authorization relevance: this is the decision point. It must be deterministic and testable.

### Stage 6: Enforcement

The handler or middleware enforces the decision. Enforcement must be close to the resource. A denial returns 401 or 403. An allow proceeds.

### Stage 7: Data-layer filtering

Queries include tenant and ownership conditions. This catches mistakes in higher layers. It is the key defense against [[18-IDOR-and-BOLA]].

### Stage 8: Audit logging

The system records the decision with enough detail to reconstruct it later. Logs include subject identifier, action, object identifier, decision, policy version, and request identifier. Secrets and tokens are never logged.

## Failure behavior

Each stage has a defined failure response.

| Stage | Failure | Response | Reason |
|---|---|---|---|
| Edge | Malformed request | 400 | Cannot parse inputs safely |
| Authentication | Missing or invalid credential | 401 | Identity not established |
| Object resolution | Object not found | 404 | Avoid existence disclosure |
| Policy evaluation | No matching rule | 403 | Deny by default |
| Policy engine | Engine unavailable | 403 or 503 | Fail closed, not open |
| Data layer | Filter yields no row | 404 | Resource not visible to subject |

> [!warning]+ Availability failures must not become allow
>
> If a policy engine times out, a fail-open design allows the request. That is a severe vulnerability. Return a denial or an error, and alert operators. Availability of authorization is important, but confidentiality and integrity come first.

## Decision variants

Not every system runs all stages in the same order. Three variants are common.

Early enforcement. Middleware denies function-level requests before handlers run. Fast and simple. Object-level checks still belong deeper.

Late enforcement. The service layer makes the decision after loading business data. More accurate but easier to forget in some handlers.

Externalized decision. A policy decision point answers allow or deny over a network call. Consistent across services but adds latency and a dependency. See [[06-Policy-Architecture-PDP-PEP]].

## Worked example: a complete Django flow

Purpose: show all stages in one Django view with a permission helper and a scoped query.

Prerequisites: Django 5.x with the auth app, a synthetic `Invoice` model with `tenant_id` and `owner_id`, and server-side sessions.

Dependencies: Django. Install with `pip install "Django>=5.0,<6.0"`.

```python
# Synthetic Django view, no real credentials
from django.http import JsonResponse
from django.contrib.auth.decorators import login_required


def policy_allows(user, invoice, action):
    """Closed policy for invoice reads."""
    if user.tenant_id != invoice.tenant_id:
        return False
    if action == "invoice.read":
        return invoice.owner_id == user.pk or user.groups.filter(name="readers").exists()
    return False


@login_required
def invoice_detail(request, invoice_id):
    # Stage 6 and 7: query is already scoped by tenant.
    invoice = Invoice.objects.filter(
        pk=invoice_id, tenant_id=request.user.tenant_id
    ).first()

    # Stage 5: object-level decision.
    if invoice is None or not policy_allows(request.user, invoice, "invoice.read"):
        return JsonResponse({"error": "not found"}, status=404)

    # Stage 8: audit without secrets.
    audit.info(
        "decision subject=%s action=invoice.read object=%s result=allow",
        request.user.pk,
        invoice.pk,
    )
    return JsonResponse({"id": invoice.pk, "amount": str(invoice.amount)})
```

Explanation of the code:

- `@login_required` handles the authentication stage by redirecting anonymous users.
- The `filter` call combines the object identifier with the tenant identifier. This is the data-layer filter.
- `policy_allows` is a pure function of user, invoice, and action. It is easy to unit test.
- The 404 response avoids revealing that an object exists in another tenant.
- The audit line logs identifiers and the decision. It does not log cookies or tokens.
- The module-level `audit` stands for a configured logger.

Expected output format: status 200 with a JSON object for allowed reads. Status 404 for missing, cross-tenant, or unauthorized objects. Anonymous requests redirect.

Common errors: fetching the object with `get(pk=invoice_id)` before checking tenant; trusting a tenant value from the query string; logging the full request object.

Security considerations: the policy reads current group membership, so removal takes effect on the next request. For very sensitive actions, add step-up authentication from `MFA/` notes.

Limitations: the helper handles one action. A larger system should use a central policy module or engine.

Testing: write unit tests for the four cases: owner in tenant, reader in tenant, unrelated user in tenant, and user from another tenant. Assert the exact status codes. See [[30-Authorization-Testing]].

## Worked example: Express flow

Purpose: show the same stages in an Express application.

Prerequisites: Node.js with Express and a synthetic document store.

Dependencies and installation: `npm install express`.

```javascript
// Synthetic Express flow, no real secrets
const express = require("express");
const app = express();

app.use(express.json());

// Stages 3 and 4: verify credentials and build context.
app.use(async function buildContext(req, res, next) {
  const sub = req.verifiedSubject; // set by trusted auth middleware
  if (!sub) {
    return res.status(401).json({ error: "authentication required" });
  }
  const roles = await directory.rolesFor(sub.id);
  req.ctx = { subjectId: sub.id, tenantId: sub.tenant, roles };
  return next();
});

// Stages 6 and 7: function and object checks with scoped query.
app.get("/api/documents/:id", async function getDocument(req, res) {
  const doc = await documents.findOne({
    id: req.params.id,
    tenantId: req.ctx.tenantId,
  });
  if (!doc) {
    return res.status(404).json({ error: "not found" });
  }
  const allowed =
    doc.ownerId === req.ctx.subjectId || req.ctx.roles.includes("reader");
  if (!allowed) {
    return res.status(403).json({ error: "denied" });
  }
  return res.json({ id: doc.id, title: doc.title });
});
```

Explanation: `req.verifiedSubject` must come from earlier verification middleware. The store query includes the tenant from the context. The owner check is object-level. Denials return distinct statuses.

Expected output: 401 without a verified subject; 404 for missing or cross-tenant objects; 403 for unauthorized in-tenant subjects; 200 with JSON otherwise.

Security considerations: never set `req.ctx` from request headers. Fail closed when the directory call fails.

Limitations: this example does not show logging. Add structured audit events in production.

Testing: use a synthetic HTTP test client and assert each status code. Add a test where a crafted `tenantId` header is ignored.

## Measuring the flow

A healthy flow produces measurable signals.

- Denial rate by action and subject. A sudden spike may indicate an attack or a broken deployment.
- Policy evaluation latency. High latency may cause fail-open shortcuts.
- Cache hit rate for attribute lookups. Very low rates may overload stores; very high rates may hide stale data.
- Ratio of 404 to 403 responses on object routes. A high 404 rate may indicate enumeration.

These signals support detection engineering. They also guide performance work without weakening checks.

## Summary

The access decision flow has eight stages: edge checks, route resolution, authentication, context construction, policy evaluation, enforcement, data-layer filtering, and audit logging. Every stage fails closed. Authentication establishes the subject; it does not grant permission. Policy evaluation returns a decision from trusted inputs. Enforcement and data filters sit close to the resource. Logs capture the decision inputs so reviewers can reconstruct any decision. Test each stage with synthetic requests and verify the exact status codes.

## Decision Ordering and Semantics

The order of checks affects what an attacker learns. A system that checks object existence before permission reveals that an object exists through a different response. A system that checks permission first may return the same denial for missing and unauthorized objects.

Choose one of two consistent policies. The privacy policy returns 404 for missing, foreign, and unauthorized objects. The diagnostic policy returns 404 for missing and 403 for unauthorized. Both are defensible. Mixing them accidentally is not.

Status codes also matter to clients. A 401 tells a client to re-authenticate. A 403 tells the client not to retry with the same identity. Blurring them causes clients to loop on a denial.

> [!important+] Every failure path is a denial
>
> Do not create a branch that skips checks because an earlier stage failed. The safe behavior is always deny and log.

## Timing and Performance

A complete flow may involve several lookups. Each adds latency. Common optimizations include caching role lookups, batching attribute requests, and evaluating coarse rules before fine ones.

Keep two rules in mind. First, never cache a decision without its inputs. Second, keep cached decisions short-lived for privileged actions. A cached allow can outlive a revocation.

Policy evaluation may be local or remote. A local call is fast. A remote call needs a timeout and a fail-closed response. Set the timeout low enough that a dependency failure does not hang requests.

## Audit Fields at Each Stage

A useful decision record covers the whole flow.

| Stage | Field to log | Never log |
|---|---|---|
| Authentication | subject identifier, method | credential value |
| Context | tenant, roles, policy version | raw headers |
| Object | object identifier and type | object contents |
| Decision | effect, reason | none |
| Enforcement | status code | session cookie |

See [[31-Authorization-Audit-Logging]].

## Common Mistakes and Misconceptions

Mistake one: checking the session after the handler has already queried data. Check before work begins.

Mistake two: applying the policy in the template layer. By then data has already left the server.

Mistake three: treating the route as the action. Use business actions.

Mistake four: allowing an unknown route to fall through to a generic handler with no checks.

Mistake five: logging only successful decisions. Denials are the most useful signal.

Mistake six: assuming a gateway check makes object checks unnecessary.

## Review Questions

1. Name the eight stages of the canonical flow.
2. Why does authentication come before context construction?
3. What is the difference between 401 and 403?
4. Why should data-layer filters run after the decision?
5. What should happen when the policy engine is unavailable?
6. Why log decision inputs rather than only outcomes?
7. How would you reduce latency without accepting stale permissions?

## Additional Practical Example: Flow Instrumentation

Purpose: wrap each stage with a timing and decision record.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: standard library.

```python
# Synthetic flow instrumentation, no real credentials
import time


def run_flow(request, stages):
    record = {"request_id": request.request_id, "stages": []}
    for name, stage in stages:
        started = time.monotonic()
        outcome = stage(request, record)
        record["stages"].append({
            "name": name,
            "outcome": outcome,
            "ms": round((time.monotonic() - started) * 1000, 2),
        })
        if outcome == "deny":
            break
    return record
```

Explanation: each stage appends a record. Execution stops at the first denial.

Expected output format: a dictionary with a list of stage records.

Common errors: continuing after a denial; logging token values in the record.

Security considerations: restrict access to flow records. They reveal decision logic.

Limitations: this example does not include retries.

Testing: pass synthetic stages that allow and deny. Assert the recorded sequence length.

## References

- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [Django authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-27.
