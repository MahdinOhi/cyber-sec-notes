---
title: "Reverse Proxies for APIs"
aliases:
  - Reverse Proxy API
tags:
  - web-security
  - api-security
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Reverse Proxies for APIs

> [!info]+ Key idea
>
> A reverse proxy accepts client requests and forwards them to one or more backend servers. For APIs it provides TLS termination, header control, buffering, caching, and network isolation. Misconfiguration can expose internal services or let a client spoof trusted identity headers.

## 1. Fundamentals

### Reverse proxy versus forward proxy

A forward proxy acts on behalf of a client going out to the internet. A reverse proxy acts on behalf of servers receiving requests from the internet. Clients think they are talking to the proxy; the proxy forwards to a backend and returns the response. This is the same basic role as an API gateway, but a reverse proxy is usually a general-purpose component, while an API gateway adds API-specific policy such as token validation and quota management. See [[API-Gateways]].

### Why APIs sit behind a reverse proxy

A reverse proxy gives an API several useful properties. It terminates TLS so backend services do not each need certificates. It can buffer slow clients so a slow reader does not occupy a backend worker. It can compress responses, set security headers, and control caching. It hides backend addresses, which limits direct access. It can also split traffic between versions for a staged rollout.

### Simple examples

1. A proxy forwards `/api` to a local backend and blocks all other paths.
2. A proxy sets `X-Forwarded-For` from the client address without sanitising an existing header.
3. A proxy caches a response containing a user's data and serves it to another user.
4. A proxy allows a request with an oversized body to reach the backend.
5. A proxy forwards an internal `X-Authenticated-User` header supplied by the client.

> [!warning]+ Forwarded headers are client input
>
> Headers such as `X-Forwarded-For` and `X-Forwarded-Proto` are set by proxies, but a client can also send them. A backend that trusts them without knowing which proxy set them can be tricked.

### Terminology

| Term | Meaning |
|---|---|
| Upstream | The backend server a proxy forwards to. |
| TLS termination | Ending the TLS connection at the proxy. |
| Buffering | Holding a request or response before forwarding it. |
| Proxy header | A header that carries information about the original request. |
| Canonical path | A normalised path used for routing decisions. |

## 2. Technical Internals

### Routing and normalisation

A proxy matches a request path to a rule. The exact matching behaviour matters. A rule for `/api/` may or may not match `/api/../admin`. Path normalisation differs between proxies and backends. If the proxy allows a request that the backend interprets differently, an access control rule at the proxy can be bypassed. Normalise the path once, reject ambiguous forms, and configure both layers consistently.

```nginx
# Local illustration of a strict reverse proxy rule
server {
    listen 8080;
    server_name 127.0.0.1;

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Authenticated-User "";
        client_max_body_size 1m;
        proxy_read_timeout 10s;
    }
}
```

This block forwards `/api/` to a local backend, resets a trusted identity header, limits body size, and sets a timeout. The `X-Forwarded-For` value is set from the connection address, not copied from the client. Expected behaviour is that an oversized body is rejected and a client-supplied identity header is blanked. The syntax is illustrative; verify it against your proxy version.

### Request and response flow diagram

```mermaid
flowchart TD
  C["Client request"] --> P["Proxy enforces size and timeout"]
  P --> H["Proxy resets untrusted headers"]
  H --> S["Proxy sets connection headers"]
  S --> U["Backend service"]
  U --> R["Proxy receives response"]
  R --> F["Proxy applies caching and headers"]
  F --> O["Client response"]
```

The diagram shows header handling as an explicit step before forwarding. It also shows response controls at the end. Both directions matter.

### Caching rules

By default, many proxies cache responses only when headers permit it. An API that omits caching headers may still be cached by an intermediary if a heuristic applies. Authenticated responses should carry `Cache-Control: no-store` unless a deliberate design exists. When caching is intentional, the cache key must include the identity and the relevant request parameters. A response for one user must never be served to another. See [[API8-2023-Security-Misconfiguration]].

### TLS and header behaviour

When the proxy terminates TLS, the backend sees plain HTTP. A backend that generates absolute links may use `http://` unless it knows the original scheme. The `X-Forwarded-Proto` header communicates that, but it must be set by the proxy and ignored when received from a client. A robust proxy removes all forwarded headers on ingress and sets fresh values.

## 3. Security Analysis

### Root causes

1. Forwarded headers trusted from clients.
2. Path normalisation differences between proxy and backend.
3. Caching of authenticated responses without identity in the key.
4. No body size or timeout limits.
5. A broad forwarding rule that exposes internal paths.
6. Verbose upstream errors passed to clients.

### Prerequisites

The attacker needs to reach the proxy and send crafted headers or paths. Both are trivial with a proxy tool.

### Exploitation mechanism

The attacker sets `X-Authenticated-User`, `X-Forwarded-For`, or `X-Original-URL` to influence backend decisions. Path patterns with encoded characters test whether proxy and backend agree. Cached responses are probed by sending the same URL with different tokens. Oversized bodies and slow requests test limits.

### Impact

Impact includes authentication bypass, access to internal endpoints, cross-user data disclosure through cache, and denial of service through resource exhaustion.

### Detection and prevention

Strip and reset all forwarded headers at ingress. Normalise paths and reject ambiguous encodings. Set `no-store` on authenticated responses. Enforce body and timeout limits. Compare proxy and backend route tables. Test header spoofing in the lab with a proxy tool. See [[API-Traffic-Inspection]].

## 4. Practical Implementation

### Local lab setup

```nginx
# Start the backend mock on port 8000 first, then the proxy.
nginx -c /path/to/lab-nginx.conf
```

This command starts Nginx with a lab configuration file on loopback. Replace the path with your local file. Expected output is no output on success; verify with a request. Do not bind to a shared interface.

### Testing header spoofing

```bash
curl -s -i "http://127.0.0.1:8080/api/whoami" \
  -H "X-Authenticated-User: admin" \
  -H "Authorization: Bearer $LAB_TOKEN"
```

A secure proxy blanks the injected header, and the backend reports the identity from the token. These are illustrative lab outcomes, not captured output.

### Testing body limits

```bash
curl -s -i -X POST "http://127.0.0.1:8080/api/echo" \
  -H "Content-Type: application/json" \
  --data-binary "@large-lab-file.json"
```

The file should be created locally with dummy content. A secure proxy rejects the request with `413`. Do not use a real file containing personal data.

### A verification script

```python
import requests

url = "http://127.0.0.1:8080/api/whoami"
headers = {"Authorization": "Bearer <lab-token>",
           "X-Authenticated-User": "admin"}
r = requests.get(url, headers=headers, timeout=5)
print(r.status_code, "admin" in r.text.lower())
```

This script tests whether a spoofed identity header influences the local backend. Install `requests` first. A secure result is `False` for the spoof check. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### Mutual TLS between proxy and backend

A stronger design authenticates the proxy to the backend with a client certificate. The backend accepts requests only from a workload holding the correct certificate, so a client cannot bypass the proxy even if it learns the backend address. See [[Mutual-TLS]]. The certificate identity can also be used to decide which headers to trust.

### Observability

A proxy sees every request and is a good place to add a correlation identifier. Forward the identifier in a header and record it in both proxy and backend logs. This supports tracing across layers. See [[Distributed-Tracing]]. Avoid logging full request bodies, which may contain secrets.

### Relationship to gateways

Use a reverse proxy for transport and buffering, and an API gateway for API policy. Deploying both is common. Keep the policy split documented so a team does not assume the other layer performs a check. A periodic test that sends requests directly to the backend confirms that network policy blocks bypass.

> [!note]+ What was not tested
>
> The Nginx configuration and commands are lab illustrations written for this note. They were not executed. Syntax and defaults depend on the proxy version.

### Applied context

This section applies the ideas above to reverse proxies for APIs. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses header and caching behavior, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

### Practice exercise

To test your understanding, answer these without looking back. What is the trust boundary in this topic? Which values cross it? Which decision should happen there? What is the smallest request that shows the decision is missing? Where would you put a regression test? If any answer is unclear, the corresponding section of the note is the place to revisit.

Then do the practical part. A clear explanation that has never been tested in a lab is fragile. Running one positive and one negative case anchors the idea. Keep the output, redacted, as evidence for your own notes.

End by writing a three sentence summary in your own words. If the summary is accurate and short, you understand the topic well enough to explain it to someone else, which is the standard this vault aims for.

## References

- [Nginx documentation — Reverse proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — Nginx. Accessed 2026-11-26.
- [Envoy Proxy documentation](https://www.envoyproxy.io/docs/envoy/latest/) — Envoy. Accessed 2026-11-26.
- [MDN — X-Forwarded-For](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For) — Mozilla. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API8](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/) — OWASP. 2023. Accessed 2026-11-26.
- [RFC 7239 — Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239) — IETF. 2014. Accessed 2026-11-26.
- [CWE-290: Authentication Bypass by Spoofing](https://cwe.mitre.org/data/definitions/290.html) — MITRE. Accessed 2026-11-26.
- [HAProxy documentation](https://docs.haproxy.org/) — HAProxy. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Configuration testing](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
