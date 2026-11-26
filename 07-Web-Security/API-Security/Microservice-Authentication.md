---
title: "Microservice Authentication"
aliases:
  - Microservice Authentication
tags:
  - web-security
  - api-security
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Microservice Authentication

> [!info]+ Key idea
>
> In a microservice system, authentication must answer two questions: who is the external user who started the request, and which service is calling now. Both identities need verification at each hop, or a compromised service can claim a user or a privilege it does not have.

## 1. Fundamentals

### Two kinds of identity

A request that reaches a microservice system carries two distinct identities. The end user identity comes from the original client token. The workload identity comes from the service that is calling. A payment service may be acting on behalf of user Alice; the system must know both facts.

Confusing them is a common failure. A service that trusts a user identity header from a peer cannot tell whether the peer verified it. A service that trusts only workload identity cannot apply user-level object authorization. A sound design carries both and validates each through its own mechanism.

### Why authentication is harder across services

A monolith validates a token once and uses the result in one process. A microservice call chain may cross five services. Each hop is a trust boundary. Tokens may be exchanged, headers may be rewritten, and an internal service may be reachable directly. The system needs a consistent rule for what each service validates and what it trusts.

Authentication in this context also includes service-to-service calls that have no end user, such as a scheduled job calling a reporting service. Those calls need a client identity with a narrow scope. See [[Service-to-Service-Authorization]] and [[Client-Credentials-Flow]] in the authentication domain.

### Simple examples

1. A gateway validates a user token and forwards a signed assertion to services.
2. A service accepts `X-User-Id` from a peer without verification.
3. A background job uses a long-lived shared secret to call five services.
4. A user token with a broad audience is accepted by an internal service.
5. A service calls another service with its own identity plus the original user context.

> [!warning]+ A shared internal secret is not an identity
>
> If every service uses the same secret, a compromise of one service grants access to all of them. Each workload needs its own identity and credentials.

### Terminology

| Term | Meaning |
|---|---|
| End user identity | The human or client account that started the request. |
| Workload identity | The cryptographic identity of the calling service. |
| Token exchange | Swapping an external token for a shorter-lived internal one. |
| Signed assertion | A cryptographically protected statement about the user. |
| Audience | The intended recipient of a token. |

## 2. Technical Internals

### Propagation models

Three models are common:

1. Pass the original token. Every service validates it against the same issuer and checks a scope that names the service. Simple, but the token lives for the whole chain and may carry more claims than needed.
2. Token exchange. The gateway swaps the external token for a short-lived internal token with a narrow audience. Each service validates the internal token. This limits exposure but adds an issuer component.
3. Signed context assertion. The gateway signs a small statement with the user id and roles; services verify the signature with a public key. Fast to verify, but revocation is harder and the assertion must be short-lived.

Each model needs a rule that prevents a service from minting an arbitrary user identity. Only a designated issuer may produce user assertions.

### Validation at each hop

A receiving service checks the workload identity of its caller through mutual TLS or a signed service token. It then checks the user assertion: signature, issuer, audience, expiry, and required claims. Only after both checks does it build a context object for the handler. A local illustration:

```python
# Local illustration of building a dual identity context
def build_context(request):
    workload = verify_client_certificate(request)
    user = verify_internal_assertion(request.headers.get("X-Lab-Assertion"))
    if workload.name not in ALLOWED_CALLERS:
        raise PermissionError("caller not allowed")
    return {"workload": workload, "user": user}
```

This function depends on lab verification helpers and an allowlist. Expected behaviour is that a missing or invalid assertion produces an error. The resulting context gives handlers both identities for policy decisions.

```mermaid
flowchart TD
  C["External client"] --> G["Gateway validates user token"]
  G --> E["Gateway issues internal assertion"]
  E --> A["Service A verifies workload and assertion"]
  A --> B["Service B verifies workload and assertion"]
  B --> D["Handler uses both identities"]
```

The diagram shows verification repeated at each service. A chain that verifies only at the gateway trusts every internal hop completely.

### Audience and scope design

An internal token should name the intended service in its audience claim. A service that receives a token with a different audience rejects it. This stops a token minted for one service from being replayed against another. Scopes should be narrow: a reporting service needs `reports:read`, not full user scope. See [[JWT-Structure]] in `04-Authentication-Security/` for claim details.

### Machine-only callers

A scheduled job or a message consumer has no end user. It authenticates with a workload identity and a scope tied to its function. The resource it accesses must accept that identity without requiring a user claim. Mixing the two paths in one middleware leads to awkward exceptions and mistakes; keep separate validation functions for user-backed and machine-only calls.

## 3. Security Analysis

### Root causes

1. Trusting identity headers from peers.
2. A shared secret across services.
3. Tokens with a broad audience accepted anywhere.
4. No expiry on internal assertions.
5. Replay of a captured internal token.
6. A service able to mint user assertions.
7. Missing workload identity on internal calls.

### Prerequisites

The attacker needs a foothold in one service or a captured credential. Internal services often have weaker monitoring than the edge, so a compromise can persist.

### Exploitation mechanism

The attacker calls another service with a crafted identity header or a captured token. If the receiver trusts the header, the attacker assumes a user identity. If a shared secret is used, the attacker can impersonate any service. A token with a broad audience can be replayed against unintended services.

### Impact

Impact includes lateral movement, unauthorised data access, privilege escalation, and bypass of object level authorization because the receiver believes a false principal. A single weak hop undermines controls at every other hop.

### Detection and prevention

Verify both identities at every hop. Use mutual TLS for workload identity. Give each workload unique credentials. Use short-lived internal tokens with narrow audiences. Log both identities with each decision. Alert when a workload presents an unexpected audience or an identity that does not match its usual call pattern. See [[Service-Meshes]] and [[Mutual-TLS]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests pyjwt
uvicorn service_a:app --host 127.0.0.1 --port 9001
uvicorn service_b:app --host 127.0.0.1 --port 9002
```

This starts two loopback services. All keys and tokens are generated locally. Expected output is two startup lines, which are illustrative.

### Testing a forged user header

```bash
curl -s -i "http://127.0.0.1:9002/api/profile" \
  -H "X-User-Id: alice"
```

A secure service ignores the header and rejects an unauthenticated request. A vulnerable one treats the caller as Alice. These are illustrative lab outcomes, not captured output.

### A Python verification check

```python
import requests

headers = {"X-Lab-Assertion": "<valid-lab-assertion>"}
r = requests.get("http://127.0.0.1:9002/api/profile",
                 headers=headers, timeout=5)
print(r.status_code)
```

This script sends a locally minted assertion to the second service. Install `requests` first. A secure service returns `200` only when the assertion is valid and the workload identity matches. Printed values are expected classes, not captured output.

### Framework support

FastAPI dependencies can perform both verifications before handlers run. Express middleware can do the same. A service mesh can provide workload identity so application code only verifies the user assertion. Keep the two checks explicit so a reviewer can see them.

## 5. Advanced Topics

### Token exchange services

A dedicated exchange service issues internal tokens after validating an external one. It becomes a high-value target, so it needs strong isolation, short-lived signing keys, and careful auditing. The benefit is that internal tokens can have a narrow audience and a short life, limiting the damage from a leak.

### Revocation propagation

If a user is disabled, internal assertions already issued may remain valid. Short lifetimes reduce the window. A denylist checked by each service closes it faster but adds a shared dependency. A middle ground is a revocation event published to services, with each service caching a short-lived list.

### Relationship to authorization

Authentication says who is calling. Authorization says what they may do. Both user and workload identities feed the policy. A rule may allow the orders service to call payments only when the user has a paid plan. That rule needs both identities and is an example of [[Service-to-Service-Authorization]].

> [!note]+ What was not tested
>
> The code and commands are lab illustrations written for this note. They were not executed. Token formats depend on the lab issuer.

### Applied context

This section applies the ideas above to microservice authentication. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses user and workload identity, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

Consider how this topic appears in an ordinary development task. A developer adds a small feature, runs it locally, and sees it work. The security question is what happens when a caller does something the developer did not intend. Build that unintended call in the lab: use a different principal, a different identifier, a larger value, or a field the user interface never sends. The mock exists so this question can be answered without risk.

Observe both the response and the server state. A denial is only meaningful if the positive control succeeded with the same setup. Confirm the positive control first. Then change one thing at a time so the cause of each difference is clear. A test that changes five values at once produces a result nobody can interpret.

After the behaviour is understood, write it down as a pair of cases: one expected to succeed and one expected to fail. Those two cases become the seed of an automated regression test. The effort of writing them is small compared with the cost of rediscovering the same defect later.

### What the client controls

A browser or mobile application is a convenient place to validate input, but it is not a trusted place. Every value it sends can be changed in transit. The server must treat each value as hostile even when it came from a well designed screen. This is why the same rule is often written twice: once to give the user a good experience and once to protect the API.

The distinction becomes important when two values are easy to confuse. A user identifier in the URL and a user identifier in a token are not equivalent. Only the token, after verification, is a trusted statement about who is calling. A value in a request body is a claim, not a fact.

Write the trust boundary explicitly in design documents. State which values are verified and where. A reviewer can then check the implementation against the statement. Without it, two teams can each assume the other validated a value, and the gap survives until an incident reveals it.

### Common mistakes in review

One recurring mistake is to test only the happy path. A request that succeeds with the right principal proves that the feature works. It says nothing about what happens with the wrong principal, the wrong object, or the wrong value. A security test is mostly a collection of negative cases.

Another mistake is to treat a status code as the whole result. A `200` response may hide a side effect, and a `403` may confirm that an object exists. Check the stored state and compare responses with a known missing case. Response differences are information even when access is denied.

A third mistake is to trust the labels in a request. An operation name, a client identifier, or a role claim that the client can set is a claim, not a verified fact. Derive security decisions from verified context. A reviewer who asks 'who chose this value' for each security relevant input will find most of the defects before they reach production.

### Operational checklist

Use these questions when a change touches this area. What new request values did the change introduce? Where are they validated? Which new operation or field became reachable? Who is allowed to use it? What happens when the value is missing, too large, or of the wrong type? Is the failure recorded with enough context to investigate?

Then ask about removal. When a version, route, or field is retired, is it removed from the running service and not only from the documentation? Is the sunset date enforced? Does a monitor report traffic to the retired path? Retirement is where many controls quietly expire, because attention moves to the new version.

Answer the questions in writing for significant changes. A short note attached to the change request is enough. The value is that a future reviewer can see the reasoning instead of reconstructing it.

### How this fails in production

Production differs from the lab in three ways: many clients, long lived credentials, and independent teams. A rule that works for one client may break another. A credential created for a migration may remain valid for years. A service added by one team may not be visible to another. Each difference widens the gap between what the design says and what runs.

Mitigate the gap with automation at creation time. Require an owner, a purpose, and a retirement date when an endpoint or credential is created. Generate tests from the deployed artifact so a new operation enters the suite automatically. Compare observed traffic with the declared inventory on a schedule.

Accept that some drift will happen. The goal is a short gap between deployment and detection, not a perfect static state. A drift that is found and corrected in a day is very different from one that survives for a year.

### Verification and regression tests

Write the expected decision before you send the request. If you decide afterwards, any response can be rationalised. A small policy file that lists principal, operation, object, and expected decision gives the test a clear oracle. Keep that file under review alongside the code.

Use two layers of testing. A fast unit level test checks the policy function directly. A slower integration test sends real requests through the running service and confirms the decision is actually enforced. The first catches logic errors; the second catches wiring errors. Skipping either leaves a common failure mode untested.

When a defect is found, add its exact request to the suite before fixing it. Watch it fail, then fix the code and watch it pass. This sequence proves the test detects the defect. A test added after the fix may pass for the wrong reason.

### Connecting the five depth levels

Beginners often want a rule to memorise. This subject rewards a different approach. Learn the definition, then learn where the decision happens, then learn how it fails, then practise the fix, and finally learn how the same idea behaves across services. Each level makes the next one easier.

The internals are the hinge. Without them, the security analysis looks like a list of unrelated attacks. With them, each attack is a specific decision that was skipped at a specific point. That is a much smaller thing to remember and much easier to recognise in code.

Use the advanced section as a map for later study. It points to identity systems, policy engines, distributed tracing, and automation. Those topics are easier once the single service case is understood.

### Questions for a threat model

Start with the assets. What data or capability does this feature expose? Who should never see it? Then list the entry points: routes, fields, methods, messages, and jobs. For each entry point, identify the principal and the object it can reach.

Follow the data backwards from the most sensitive field to every resolver or handler that can produce it. Each path needs a decision. A policy applied only at the first path leaves the others open. This backwards walk is more reliable than reading handlers in file order.

Finish with the failure cases. If a dependency is unavailable, does the system deny or allow? If a limit store cannot be reached, does the limit fail open? If a certificate expires, does the connection stop? Secure defaults in failure cases are a hallmark of a resilient design.

### Evidence and reporting

Keep raw evidence inside the authorised environment. A report is a summary with redacted snippets. This protects secrets and personal data and keeps the report readable. A reviewer who needs full detail can open the evidence by its identifier in the system that holds it.

Label anything you did not observe as illustrative. A status code you expect is not a status code you captured. Recording that distinction builds trust in the report. It also prevents a reader from treating a lab example as proof about a production system.

Write the root cause in one sentence. 'The handler did not compare the object owner with the authenticated principal' is useful. 'Access control was weak' is not. A precise root cause points to the fix and helps the reader recognise the same defect elsewhere.

### Change management

Security regressions are cheap to prevent and expensive to find. The cheapest prevention is a gate in the pipeline that fails when a declared expectation is violated. The next cheapest is a reviewer who asks the same four questions on every change. The most expensive is an incident response team discovering the gap months later.

Keep the expectations in a small, readable file. If the file grows large, split it by domain rather than removing detail. A test that cannot be read cannot be trusted. A reviewer should be able to see that the new endpoint has a decision without searching through code.

Track the age of exceptions. A temporary exception with no expiry becomes permanent. An exception that expires forces a fresh decision, which is exactly what a changing system needs.

### Relationship to adjacent controls

A useful exercise is to take one request and list every control that touches it, in order. Transport security protects the bytes. The gateway authenticates and counts. The application validates, authorises, and executes. The database scopes the query. The response is filtered, logged, and cached according to policy. Each control answers a different question.

A defect in one control can make another irrelevant. If identity can be forged, authorization cannot help. If a response is cached without identity in the key, field policy cannot help. Understanding the order tells you which fix has priority.

Keep this ordered list for your own system. Update it when architecture changes. A reviewer who can see the whole chain will notice when a new path skips a step.

## References

- [RFC 8693 — OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — IETF. 2020. Accessed 2026-11-26.
- [RFC 7519 — JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. 2015. Accessed 2026-11-26.
- [NIST SP 800-207 — Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST. 2020. Accessed 2026-11-26.
- [SPIFFE documentation](https://spiffe.io/docs/latest/) — SPIFFE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API2](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-287: Improper Authentication](https://cwe.mitre.org/data/definitions/287.html) — MITRE. Accessed 2026-11-26.
- [FastAPI security dependencies](https://fastapi.tiangolo.com/tutorial/security/) — FastAPI. Accessed 2026-11-26.
