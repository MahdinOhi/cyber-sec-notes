---
title: Backend for Frontend
aliases:
  - BFF
  - Backend-for-Frontend Pattern
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Backend for Frontend

> [!info]+ Key idea
>
> A backend for frontend is a thin server layer created for one client application. It gathers and shapes data from several internal services into exactly what that client needs. It reduces client complexity and can keep secrets off the device, but it becomes another trust boundary that needs authentication, authorization, and careful input handling.

## What a Backend for Frontend Is

A backend for frontend, often abbreviated BFF, is a server-side component that serves a specific client. A web application may have one BFF, a mobile application another, and a television application a third. Each BFF talks to internal services and presents a tailored API to its client.

The pattern addresses a common problem. A general-purpose API must serve many clients, so it returns data in a neutral shape. A mobile client may need fewer fields to save bandwidth. A web client may need data combined from three services. Without a BFF, each client performs that work, which duplicates logic and exposes internal service details.

> [!note]+ Thin layer
>
> A BFF should stay thin. It should aggregate, reshape, and enforce client-facing policy. Business rules belong in domain services. A BFF that accumulates business logic becomes a hidden monolith and is hard to secure consistently.

## History and Evolution

The pattern was described by engineers at SoundCloud around 2015 and gained wider use as microservices spread. When internal services multiplied, clients faced many network calls and complex data stitching. A dedicated backend for each client allowed teams to evolve the client and its API together.

It is closely related to the API gateway pattern. An API gateway is a single entry point for all clients, often with cross-cutting functions such as authentication and rate limiting. A BFF is client-specific and focuses on shaping responses. Some systems use both: a gateway at the edge and BFFs behind it. See [[API-Communication-Layers]] and [[Reverse-Proxies]].

## Architecture

The diagram shows two clients with separate BFFs accessing shared internal services.

```mermaid
flowchart TD
    WEB["Web client"] --> BFF1["Web BFF"]
    MOB["Mobile client"] --> BFF2["Mobile BFF"]
    BFF1 --> AUTH["Auth service"]
    BFF2 --> AUTH
    BFF1 --> USER["User service"]
    BFF2 --> USER
    BFF1 --> ORDER["Order service"]
    BFF2 --> ORDER
    BFF1 --> CACHE["BFF cache"]
    BFF2 --> CACHE
    AUTH --> SEC["Token validation and policy"]
```

Each BFF calls the same internal services but returns a different shape. Both must validate client identity and enforce authorization. A cache may reduce repeated calls.

### Responsibilities of a BFF

- Aggregate data from several services into one response.
- Remove fields the client does not need.
- Translate client-facing parameters into internal service calls.
- Hold client-specific secrets, such as credentials for a third-party service.
- Enforce response formatting and versioning for that client.
- Apply rate limits and input limits appropriate to the client.
- Handle cross-cutting concerns such as logging with a correlation identifier.

### What a BFF Should Not Do

- Own core business rules that other clients also need.
- Trust that a request is authorized just because it came through the BFF.
- Store long-lived secrets in the client.
- Expose internal service addresses or tokens to the browser.
- Skip validation because internal services are considered friendly.

## Security Analysis

A BFF sits in the middle of several trust boundaries. Data from the client is untrusted. Data from internal services should also be treated as untrusted, because a compromised service could send harmful content.

Threats and root causes:

- Missing client authentication. If the BFF does not verify the user's token, anyone can call it.
- Confused authorization. The BFF may call internal services using a powerful service account, bypassing the user's real permissions. This is a classic privilege escalation path.
- Excessive data exposure. A BFF that returns whole internal objects may leak fields the client should never see.
- Client-controlled aggregation. If the client can choose which internal services to call through the BFF, the BFF becomes an open proxy or a server-side request forgery (SSRF) channel.
- Token leakage. If the BFF sends internal tokens to the browser, any script on the page can steal them.
- Cache leakage. Responses cached without including user identity may be served to the wrong user. See [[HTTP-Caching-and-Conditional-Requests]].
- Input amplification. One client request that triggers many internal calls can be used for denial of service.

Prerequisites for exploitation are low for missing authentication: the attacker only needs the endpoint address. Confused authorization needs a valid session with limited rights.

Impact includes unauthorized data access, privilege escalation, and disclosure of internal credentials.

Detection includes checking that every BFF route enforces authentication, reviewing which identity is used for internal calls, and monitoring unusual aggregation patterns.

Prevention and mitigation:

- Validate the user's token at the BFF and pass a scoped identity to internal services.
- Use on-behalf-of flows or delegated tokens when a service must act for a user.
- Return explicit response shapes built from allowlisted fields.
- Map client parameters to fixed internal calls. Never accept arbitrary URLs or service names.
- Keep internal tokens on the server and never include them in browser responses.
- Include user or tenant identity in cache keys, or disable caching for personalized responses.
- Limit the number and depth of aggregation calls per request.
- Log the user, the internal calls made, and the authorization decision.

> [!warning]+ A service account is not the user
>
> If the BFF calls internal services with its own broad credentials, a low-privilege user can read high-privilege data. Propagate the user's identity or use a narrowly scoped delegated token.

Limitations include latency and availability. Each aggregation call adds delay and a new failure point. Timeouts and fallbacks must be designed carefully so a partial failure does not produce a partial but misleading response.

## Practical Examples

The examples use local services and lab tokens.

### Example 1: Unsafe aggregation with a client-provided URL

```python
from flask import Flask, request
import requests

app = Flask(__name__)

@app.get("/aggregate")
def aggregate_unsafe():
    url = request.args.get("url", "")
    return requests.get(url, timeout=5).text
```

Purpose: this endpoint fetches any URL supplied by the client. An attacker can point it at an internal service or a cloud metadata address, producing an SSRF flaw.

Prerequisites: Flask, requests, and a local service to act as the target.

Expected output is illustrative: a request with `url=http://127.0.0.1:9000/admin` returns internal content.

Security implications: never accept arbitrary URLs. Map client parameters to fixed internal endpoints.

Verification: confirm that the unsafe version reaches internal paths, then apply the fix below and confirm rejection.

### Example 2: Secure aggregation with fixed mapping

```python
from flask import Flask, request, jsonify
import requests

app = Flask(__name__)

SOURCES = {
    "profile": "http://127.0.0.1:9001/profile",
    "orders": "http://127.0.0.1:9002/orders",
}

@app.get("/aggregate")
def aggregate_safe():
    kind = request.args.get("kind", "")
    if kind not in SOURCES:
        return jsonify({"error": "unknown source"}), 400
    upstream = requests.get(
        SOURCES[kind],
        headers={"X-User-Id": request.headers.get("X-User-Id", "")},
        timeout=5,
    )
    upstream.raise_for_status()
    return jsonify({"data": upstream.json().get("safe_fields")})
```

Purpose: the `SOURCES` dictionary maps allowed keys to fixed internal addresses. Unknown keys are rejected. Only allowlisted fields are returned.

Prerequisites: Flask, requests, and two local services on ports 9001 and 9002.

Expected output is illustrative: `kind=profile` returns a small JSON object; `kind=internal` returns a 400 error.

Security implications: allowlists remove the SSRF path and limit data exposure. The user identifier is forwarded so internal services can authorize.

Common errors: a 502 status means an upstream service is down. Handle it with a generic error, not a stack trace.

Verification: try an unexpected `kind` value and confirm rejection.

### Example 3: Calling the BFF with curl and requests

```bash
curl -s -H "X-User-Id: lab-user" \
  "http://127.0.0.1:8000/aggregate?kind=profile"
```

```python
import requests

r = requests.get(
    "http://127.0.0.1:8000/aggregate",
    params={"kind": "orders"},
    headers={"X-User-Id": "lab-user"},
    timeout=5,
)
print(r.status_code, r.json())
```

Purpose: these commands call the BFF with a lab user identifier. The bash example uses curl; the Python example uses requests. Both show how the client supplies only a logical key, not a URL.

Prerequisites: the secure BFF from Example 2.

Expected output is illustrative: a 200 status and a small JSON object.

Security implications: in a real system the user identifier must come from a validated token, not a plain header the client can forge. Use a signed token and verify it at the BFF.

Verification: omit the header and confirm the BFF rejects the request or returns no data.

## Advanced Topics

Delegated authorization between services can use the OAuth 2.0 token exchange grant, where a service swaps one token for a narrower token intended for another service. This prevents the BFF from holding a broad credential. The detailed flows are covered in the Authentication Security chapter.

GraphQL BFFs are common. A GraphQL layer lets the client request exactly the fields it needs, which reduces over-fetching. However, it introduces depth and complexity limits, query cost analysis, and field-level authorization requirements. See the GraphQL notes in the API Security chapter.

Server-side rendering and BFFs can be combined. A server-rendered application uses a BFF to fetch data during rendering. The same authorization rules apply, and cookies or tokens must be forwarded correctly. See [[Server-Side-and-Client-Side-Rendering]].

Trade-offs include duplication. Each BFF repeats some logic, which can lead to inconsistent security checks. Shared libraries and automated tests help keep behavior aligned.

## Common Misconceptions

- Misconception: a BFF is the same as an API gateway. Correction: a gateway is usually shared across clients; a BFF is dedicated to one client.
- Misconception: a BFF can safely fetch any URL the client provides. Correction: that creates SSRF. Use fixed mappings.
- Misconception: internal services trust the BFF automatically. Correction: the BFF must present a verified identity, ideally delegated from the user.
- Misconception: a BFF removes the need for client security. Correction: the client still needs safe storage and encoding.

## Worked Scenario: Reviewing a BFF Before Launch

A team builds two clients for a lab application: a web application and a mobile application. Each has a backend for frontend. A reviewer examines the web BFF before launch.

The first question is identity. The BFF accepts a bearer token from the browser. The reviewer confirms that the BFF validates the signature, expiry, issuer, and audience before any handler runs. A token that is merely present is not proof of identity. The BFF then passes a delegated identity to internal services rather than using a single powerful service account.

The second question is aggregation. The BFF calls a user service and an order service. The initial code accepted a `service` query parameter and built the target URL from it. The reviewer rejects this because it creates an SSRF path. The code is changed to a fixed mapping with two allowed keys. Requests with any other key are rejected with 400. The reviewer tests an internal address as the key and confirms rejection.

The third question is data exposure. The user service returns a full object including an internal risk score. The BFF previously returned the whole object. The reviewer changes it to an explicit allowlist of display name and avatar URL. The risk score no longer reaches the client.

The fourth question is caching. The aggregated profile response was cached by a shared cache with a key of the path only. Two users received the same response. The team adds the user identifier to the cache key and then decides that the safest option is `no-store` for personalized data. They verify by making requests as two lab users and comparing bodies.

The fifth question is error handling. When an internal service fails, the BFF returned the upstream error body, which included an internal hostname. The reviewer changes it to a generic message and logs details server-side.

The sixth question is duplication. Both BFFs implement token validation independently. The reviewer extracts shared validation into a reviewed library so a fix applies to both. Without this, one client could silently lag behind the other in security behavior.

The final question is testing. The reviewer adds automated checks for missing tokens, unknown aggregation keys, cross-user cache leakage, and extra fields in responses. These tests run on every build. The scenario shows that a BFF concentrates many decisions in a small layer, which makes it efficient to review but dangerous to leave unchecked.

## Operational Trade-offs and Maintenance

A BFF is small, but it is not free. Each client-specific layer duplicates some work. Two BFFs may both implement token validation, error formatting, and retry logic. If one team fixes a bug in its copy and the other does not, the clients diverge and one becomes weaker. The remedy is a shared library for cross-cutting behavior, with the client-specific parts kept thin. Security review should include both BFFs together so a change in one is compared with the other.

Availability is another concern. A BFF sits in the request path for its client. If it fails, that client stops working even when all downstream services are healthy. Teams often add timeouts and fallbacks, but a fallback that skips authorization would be worse than an outage. Any degraded mode must preserve the same security decisions as the normal path.

Caching in a BFF needs care. Aggregated responses are attractive to cache because they are expensive to build. If the response includes user-specific fields, the cache key must include identity. A safer default is no-store for personalized data and caching only for public aggregates. When a cache is used, add a test that requests the same path as two lab users and confirms different bodies.

Versioning is simpler with a BFF than with a shared public API. Because the BFF serves one client, the team can change the internal contract without affecting other clients. This is a real benefit, but it can hide inconsistent security behavior. If the mobile BFF enforces a stricter policy than the web BFF, an attacker may use the weaker client. Document the security contract explicitly and test both.

Logging must include the correlation identifier and the identity used for downstream calls. When an incident occurs, the team needs to know which service acted on behalf of which user. A BFF that logs only its own endpoint gives an incomplete picture. Centralized tracing across services solves this, but only if the identifier is propagated.

Finally, consider the boundary between the BFF and client. A BFF should never become a place to hide secrets that the client needs. If the browser needs a value, the browser can read it, so hiding it behind a BFF changes nothing. Secrets used only by the server belong in server-side services and must never be returned in aggregated responses.

## Summary

A backend for frontend is a client-specific layer that aggregates and shapes data from internal services. It reduces client complexity and keeps secrets off the device. Its security duties include authenticating the user, propagating a scoped identity, using fixed service mappings, returning allowlisted fields, and caching carefully. Mishandling any of these turns the BFF into a privilege escalation or SSRF path. The next note traces the complete journey of a browser request from DNS to response.

## References

- [Backend For Frontend pattern](https://microservices.io/patterns/apigateway/bff.html) — Chris Richardson. Accessed 2026-11-26.
- [SoundCloud: Backend for Frontend](https://developers.soundcloud.com/blog/building-products-at-soundcloud-part-2-battle-tested-microservices-architecture) — SoundCloud Engineering. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. Accessed 2026-11-26.
- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — M. Jones et al., RFC 8693 — RFC Editor. Accessed 2026-11-26.
- [GraphQL Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Flask Documentation](https://flask.palletsprojects.com/) — Pallets Projects. Accessed 2026-11-26.
- [Microsoft Learn: API gateway and BFF patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) — Microsoft. Accessed 2026-11-26.
