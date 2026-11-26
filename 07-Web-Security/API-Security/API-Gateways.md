---
title: "API Gateways"
aliases:
  - API Gateway
tags:
  - web-security
  - api-security
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Gateways

> [!info]+ Key idea
>
> An API gateway is a single entry point that sits in front of many backend services. It can enforce authentication, rate limits, request size limits, routing, and observability in one place. It is a control point, not a replacement for checks inside each service.

## 1. Fundamentals

### What a gateway does

A gateway receives client requests and forwards them to the appropriate backend service. It hides the internal topology, so clients see one hostname and one set of paths. Along the way it can perform cross-cutting tasks: terminate TLS, validate tokens, apply rate limits, reject oversized bodies, add correlation identifiers, rewrite headers, and record metrics.

The gateway is attractive for security because it is one place. Rather than implementing token validation in twenty services, a team can do it once at the edge. But the benefit is limited to what the gateway can see. It cannot decide whether a caller owns a particular order because that knowledge lives in the application data model. It cannot judge whether a GraphQL field is sensitive unless it parses the document.

### Why use one

Without a gateway, each service exposes its own address and implements its own cross-cutting controls. That leads to inconsistency: one service rate limits, another does not; one logs the principal, another logs nothing. A gateway centralises these decisions and gives a single place to observe traffic. It also reduces attack surface because backend services need not be reachable from outside the network.

### Simple examples

1. A gateway rejects requests without a valid bearer token before they reach a service.
2. A gateway applies a token bucket per API key and returns `429` with `Retry-After`.
3. A gateway routes `/api/orders/*` to the orders service and `/api/users/*` to the users service.
4. A gateway strips an internal header that a client tried to inject.
5. A gateway forwards a trusted principal header to a backend that trusts it without verification.

> [!warning]+ A gateway is not an authorization layer for objects
>
> Object level decisions belong in the service that owns the data. A gateway that tries to enforce ownership needs a copy of the data model, which becomes stale. See [[API1-2023-Broken-Object-Level-Authorization]].

### Terminology

| Term | Meaning |
|---|---|
| North-south traffic | Traffic between external clients and services. |
| East-west traffic | Traffic between services inside the network. |
| Reverse proxy | A server that forwards requests to backend servers. See [[Reverse-Proxies-API]]. |
| Route | A rule mapping a path and method to a backend. |
| Upstream | The backend service behind the gateway. |
| Header injection | Adding or overriding a header to influence backend behaviour. |

## 2. Technical Internals

### Request path through a gateway

A request arrives on a listener with TLS. The gateway parses headers, identifies the route, and applies policies in a defined order. A typical order is: connection and size limits, token validation, rate limiting, request rewriting, forwarding, response filtering, and logging. Order matters. A rate limit applied after token validation can be keyed to the authenticated subject; a limit before validation can only use the source address.

```mermaid
flowchart TD
  C["Client request"] --> T["Terminate TLS and enforce size"]
  T --> A["Validate token"]
  A --> R{"Token valid?"}
  R -- "No" --> F["Return 401"]
  R -- "Yes" --> L["Apply rate limit for principal"]
  L --> X{"Quota available?"}
  X -- "No" --> G["Return 429"]
  X -- "Yes" --> W["Strip untrusted headers"]
  W --> U["Forward to upstream service"]
  U --> B["Filter response and log decision"]
```

The diagram puts authentication before rate limiting so limits can be keyed to identity. It also includes a header stripping step, which prevents a client from claiming an internal role by setting a header.

### Header trust and spoofing

A gateway often adds headers such as `X-Authenticated-User` for the backend. The backend must reject any such header that arrives from a client. The gateway must strip it on the way in and set it itself on the way out. If the backend trusts the header without checking that it came from the gateway, an attacker can send `X-Authenticated-User: admin` directly and bypass authentication. Network policy that only allows the gateway to reach the backend reduces this risk; mutual TLS provides a stronger identity check. See [[Mutual-TLS]].

### Configuration as code

Gateway rules should live in version-controlled configuration and be validated in the pipeline. A rule set can assert that every public route requires authentication, that no route forwards arbitrary host headers, and that size and timeout limits are set. Manual changes through a management console drift over time; a periodic export and diff detects them.

```yaml
# Local illustration of a gateway route policy
routes:
  - path: /api/orders/*
    methods: [GET, POST]
    auth: required
    rateLimit: 100/minute
    stripHeaders: ["X-Authenticated-User", "X-Role"]
    upstream: http://orders.lab.local:8080
```

This block describes one route with authentication, a rate limit, header stripping, and an upstream. The upstream is a lab-only hostname. Expected behaviour is that a request without a token is rejected and an incoming role header is removed. Real gateways have their own schema; treat this as a design illustration, not a copyable configuration.

## 3. Security Analysis

### Root causes of gateway failures

1. A route added without authentication because a developer needed a quick test.
2. A wildcard route that matches more paths than intended.
3. Trusted headers accepted from clients.
4. Rate limits keyed to source address, which fails behind shared network address translation.
5. A legacy version routed directly to a backend that bypasses current policy.
6. Verbose upstream errors forwarded to clients.
7. No timeout on upstream calls, so one slow service occupies gateway workers.

### Prerequisites

An attacker needs to discover routes. Path patterns, documentation, and error messages help. A misconfigured route may be found by probing common prefixes.

### Exploitation mechanism

The attacker sends requests to routes that skip authentication or rate limits, sets trusted headers, or reaches an old version through a forgotten route. A slow upstream can be used to exhaust gateway capacity. A verbose error reveals backend internals.

### Impact

Impact includes unauthorised access to backend functions, bypass of rate limits, privilege escalation through header injection, information disclosure, and denial of service. Because the gateway is a choke point, a failure there affects every service behind it.

### Detection and prevention

Compare the route table with the declared policy in continuous integration. Alert on unauthenticated routes and on routes without rate limits. Strip all internal headers on ingress. Forward generic errors. Set timeouts and circuit breakers on upstream calls. See [[Gateway-Rate-Limiting]] and [[API8-2023-Security-Misconfiguration]].

## 4. Practical Implementation

### Local lab setup

A local gateway can be simulated with a small Python proxy that forwards to the mock API on port 8000.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn httpx requests
uvicorn gateway_mock:app --host 127.0.0.1 --port 8080
```

This starts a loopback gateway on port 8080. The mock forwards to the API on 8000. Expected output is a local startup line, which is illustrative.

### Testing authentication enforcement

```bash
curl -s -i "http://127.0.0.1:8080/api/orders" 
curl -s -i "http://127.0.0.1:8080/api/orders" \
  -H "Authorization: Bearer $LAB_TOKEN"
```

The first request should return `401` and the second should be forwarded. These are illustrative lab outcomes, not captured output. Do not expose the mock on a shared interface.

### Testing header stripping

```bash
curl -s -i "http://127.0.0.1:8080/api/whoami" \
  -H "Authorization: Bearer $LAB_TOKEN" \
  -H "X-Role: admin"
```

A secure gateway removes `X-Role` before forwarding. The backend should report the role from the validated token, not from the header. Run this against the local lab only.

### A verification script

```python
import requests

BASE = "http://127.0.0.1:8080"
r1 = requests.get(BASE + "/api/orders", timeout=5)
r2 = requests.get(BASE + "/api/orders",
                  headers={"Authorization": "Bearer <lab-token>"},
                  timeout=5)
print(r1.status_code, r2.status_code)
```

This script checks that an anonymous request is rejected and an authenticated one is accepted. Install `requests` first. Expected classes are `401` and `200`. Printed values are illustrative.

## 5. Advanced Topics

### Gateways with GraphQL awareness

A general gateway counts HTTP requests. A GraphQL-aware gateway parses documents and can apply limits per root field or complexity score. It can block introspection and enforce batch size at the edge. Precise field authorization still belongs in the GraphQL server because the gateway lacks the data model. See [[GraphQL-Query-Depth-and-Complexity]].

### Service meshes and east-west traffic

A gateway protects north-south traffic. Communication between services, called east-west traffic, needs a different control point. A service mesh provides mutual TLS, identity, and policy for service-to-service calls. The two systems should share an identity model so a principal can be traced from the client through every hop. See [[Service-Meshes]] and [[Distributed-Tracing]].

### High availability and failure modes

A gateway is a single point of failure unless deployed redundantly. If it fails open, traffic reaches backends without controls. If it fails closed, users see an outage. Most teams choose fail closed for security-sensitive routes and document the behaviour. Rate limit state shared across gateway instances prevents a multiplied limit.

> [!note]+ What was not tested
>
> The YAML and commands are lab illustrations written for this note. They were not executed. Gateway configuration syntax differs by product.

### Applied context

This section applies the ideas above to API gateways. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses edge policy and upstream trust, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

The fastest way to learn this material is to make the failure visible. On the local mock, create the smallest possible version of the feature this note discusses. Give it one endpoint, one record, and two identities. Exercise the normal path first so the baseline is clear. Then introduce the single change that breaks the assumption: a different identity, a different object, an unexpected field, or a value beyond the allowed range.

Watch what the server does. Does it reject the request before doing work, or after? Does the error describe the internal reason? Does the state change anyway? Each answer maps to a control described in this note. When an answer surprises you, trace the request through the layers discussed in the internals section and find the decision that was missing.

Finish by correcting the mock and rerunning both cases. The corrected behaviour should be obvious from the pair of results. Keeping this small lab alongside the notes turns abstract guidance into something you can reason about from memory.

### What the client controls

The most common conceptual error in API security is treating the client as a partner in enforcement. A client can cooperate, but it cannot be relied upon. It can be replaced by a script that sends the same request with different values. Those values are the raw material of most API attacks.

Make a habit of marking every request value that the caller can influence. Path segments, query parameters, headers, cookies, and body fields all qualify. Even a value the frontend never displays qualifies, because an attacker can add it. The server side check must exist for each value that influences a security decision.

This principle explains why the controls in this note belong on the server even when they feel redundant. A duplicate server side check is cheap. A missing one can expose data to every user at once.

### Common mistakes in review

Teams often assume that a control applied at one layer covers the whole request path. A gateway can reject an anonymous request but cannot judge object ownership. An application can check ownership but may forget a rate limit. A database can scope a query but cannot decide whether an external callback came from the expected sender. Each layer sees only part of the picture.

Write down which layer makes which decision. A gap in that document is a gap in the design. When a new feature arrives, add its decisions to the same document before code is written. This takes minutes and prevents the long debugging sessions that follow a missing check.

The final common mistake is treating documentation as a control. Documentation helps reviewers and testers, but it does not stop a request. Only enforcement points stop requests. Keep the documentation accurate so reviewers know what to expect, then verify by sending the request.

### Operational checklist

For day to day operation, watch a few concrete signals. A rise in rejected requests from one principal may mean probing. A rise in successful requests from a principal that rarely uses a feature may mean a stolen credential. A change in average request size or shape may mean a new client or a new attack. An unexpected destination in outbound logs may mean a server side request forgery attempt.

Keep a small set of dashboards that show these signals with identity and request id. A dashboard that shows only total traffic will miss all of them. Link the dashboard to the log records so an analyst can move from a signal to the individual decision quickly.

Review the thresholds after a month of baseline data. A threshold chosen before data exists is a guess. Record why each value was chosen so a future operator can tell whether it is still appropriate.

### How this fails in production

The most dangerous production failure is a control that exists but does not run on every path. A check placed in one handler misses a sibling handler. A middleware configured for one route group misses another. A gateway rule applied to one hostname misses an old hostname that still resolves. Attackers find these gaps by comparing behaviour across paths.

Prevent them by placing the decision in a shared component that every path must pass through, and by testing from outside the application. An internal unit test proves the function works; an external request proves the function is wired in. Both are needed.

After a fix, verify the paths that were not changed. A correction to one version should be checked against every version. A rule added at the edge should be checked against a direct backend address. This habit catches the bypasses that are otherwise discovered by an attacker.

### Verification and regression tests

Verification answers a narrow question: does the deployed system make the decision the design requires? It is not the same as validation of the design itself. A system can correctly enforce a bad rule. Keep a human review of the expected decisions so a bad rule is caught before it is encoded.

Automate the repetitive part. Generate cases from the schema, run them with each test principal, and compare the observed decision with the expected one. Put the results in a short report that names any mismatch. A generated suite covers every operation, which a manual suite rarely does.

Keep a record of skipped checks. A check that could not run because of a missing test fixture is a known gap, not a pass. Visibility of gaps is what makes an automated programme trustworthy over time.

### Connecting the five depth levels

A good study session follows the order of this note. Read the overview, then draw the request flow from the internals section on paper. Add the decision points. For each decision, write one way it could be wrong. Then read the security analysis and compare your list with the one in the text.

Next, run the local example and confirm at least one failure and one success case. Finally, read the advanced section and note which ideas depend on infrastructure beyond one service. That structure turns passive reading into an active exercise.

Repeating the exercise for several notes builds a consistent mental model. The same request path appears again and again with different controls attached. Recognising that path is the goal.

### Questions for a threat model

Ask what the attacker learns from each response. A status code can confirm that an object exists. An error can reveal a field name or a library version. A timing difference can reveal whether a record was found. Even a correct denial can be an information leak if it differs from a missing object case.

Ask what the attacker can repeat. A single allowed action may be harmless; the same action repeated a million times may not. Identify operations that cost money, send messages, reserve stock, or write audit records, and give them separate budgets.

Ask what happens after a compromise. If one service or credential is taken, which other services can be reached? The answer should be small. If it is large, the policy needs tightening. This question turns a theoretical design review into a practical containment exercise.

### Evidence and reporting

A good report supports three readers. A developer needs enough detail to reproduce and fix the issue. A reviewer needs the expected decision and the observed one side by side. A manager needs the impact in business terms. Write a short entry that serves all three without repeating itself.

State the scope and the environment at the top. A finding found on a local mock is evidence about the mock, even when the same code runs in production. If you did not test production, say so. Extrapolation is legitimate only when it is labelled as such.

Close the loop after remediation. Rerun the exact evidence and record the new result. Attach it to the finding. A closed finding with before and after evidence is far more valuable than a finding marked fixed by assertion.

### Change management

Treat the deployed configuration and the deployed schema as production artifacts. They deserve the same review and version history as code. A change made through a management console should be exported and diffed so the declared state remains accurate. A change that cannot be exported is a blind spot.

Before a release, compare the candidate state with the approved state. Unexpected additions are either a mistake or an unreviewed feature. Both should stop the release until a human explains them. This check is mechanical and fast.

After a release, verify from outside. Send a request that should be denied and confirm that it is. A successful external check is stronger evidence than a configuration dump, because it proves the whole path is wired correctly.

### Relationship to adjacent controls

Controls overlap by design. A rate limit helps with credential guessing and also with object enumeration. A generic error prevents disclosure and also removes a discovery oracle. A scoped query prevents cross tenant access and also reduces accidental over fetching. Recognising the overlap helps you choose a fix that solves more than one finding.

Overlap is not redundancy. Two controls that address different failure modes are both needed. A rate limit that fails open and a scoped query that is missing are independent problems. Removing one because the other exists creates a single point of failure.

When you document a finding, name both the primary control and the adjacent controls that support it. This guides a remedy that is robust rather than minimal in the wrong way.

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP API Gateway guidance](https://owasp.org/www-project-api-security/) — OWASP. Accessed 2026-11-26.
- [Kong Gateway documentation](https://docs.konghq.com/gateway/latest/) — Kong. Accessed 2026-11-26.
- [Nginx reverse proxy documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — Nginx. Accessed 2026-11-26.
- [Envoy Proxy documentation](https://www.envoyproxy.io/docs/envoy/latest/) — Envoy. Accessed 2026-11-26.
- [RFC 6585 — 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585) — IETF. 2012. Accessed 2026-11-26.
- [CWE-290: Authentication Bypass by Spoofing](https://cwe.mitre.org/data/definitions/290.html) — MITRE. Accessed 2026-11-26.
- [Google Cloud API Gateway overview](https://cloud.google.com/api-gateway/docs) — Google Cloud. Accessed 2026-11-26.
