---
title: Token Introspection
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - introspection
  - opaque-token
  - rfc-7662
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Token Introspection

> [!info]+ Key idea
>
> Token introspection (RFC 7662) lets a resource server ask the authorization server whether a token is active and what claims it carries. It is the standard way to validate opaque tokens. The endpoint must be authenticated, and the response must be checked for issuer, audience, and expiry, not just the `active` flag.

## 1. Introduction

A resource server that receives an opaque token cannot validate it locally. The token is a random string with no readable claims. Introspection solves this by letting the resource server send the token to the authorization server and receive a JSON description of its current state.

The same endpoint can help with JWTs. A resource server may introspect a JWT to check revocation status even after verifying its signature. This combines local cryptographic validation with central state. RFC 7662 defines the request and response format; it does not define how the authorization server stores tokens.

> [!important]+ Introspection is not authentication of the caller
>
> The resource server authenticates itself to the introspection endpoint. That proves the resource server is allowed to ask. It does not prove the token holder is allowed to use the API. The response claims still need validation.

## 2. Request format

The resource server sends a POST request with the token and an optional hint. It authenticates with its own credential, typically HTTP Basic.

```http
POST /introspect HTTP/1.1
Host: as.example.test
Authorization: Basic cmVzLXNlcnZlcjpycy1zZWNyZXQtZnJvbS1zZWNyZXQtc3RvcmU=
Content-Type: application/x-www-form-urlencoded

token=7mZ9kQ2pR8vT4wQ1mZ7cN6aE3bD5hJ1xL0sK3uW8
&token_type_hint=access_token
```

Explanation of the fields:

- `token` is the value to inspect. The server should accept both access and refresh tokens if it supports both.
- `token_type_hint` is a hint only. The server must look up the token in all supported stores if the first lookup fails.

A successful response for an active token:

```json
{
  "active": true,
  "scope": "read:profile write:profile",
  "client_id": "lab-web-client",
  "username": "user-1042",
  "token_type": "Bearer",
  "exp": 1764168000,
  "iat": 1764164400,
  "nbf": 1764164400,
  "sub": "user-1042",
  "aud": "https://api.example.test",
  "iss": "https://as.example.test",
  "jti": "7f3c2a1e-9b4d-4f6a-8c21-0d5e3f7a9b12"
}
```

For an inactive, expired, revoked, or unknown token, the response is simply `{"active": false}`. The server must not distinguish these cases, or the endpoint becomes an oracle for token validity.

## 3. Validation flow

```mermaid
flowchart TD
    A["Resource server receives bearer token"] --> B["POST token to introspection endpoint"]
    B --> C{"Response active true"}
    C -->|"No"| D["Return 401"]
    C -->|"Yes"| E{"iss matches configured issuer"}
    E -->|"No"| D
    E -->|"Yes"| F{"aud contains this API"}
    F -->|"No"| D
    F -->|"Yes"| G{"exp and nbf acceptable"}
    G -->|"No"| D
    G -->|"Yes"| H["Apply scope checks and serve request"]
```

The diagram shows that `active` is only the first check. A token can be active but intended for another API or issuer. Resource servers that check only `active` are vulnerable to cross-API replay.

## 4. Security analysis

| Threat | Mitigation |
|---|---|
| Unauthorised party queries token metadata | Authenticate the resource server |
| Endpoint used as validity oracle | Return only `active: false` for all inactive cases |
| Revocation delayed by cache | Keep cache TTL short |
| Token leakage in logs | Send token in form body over TLS, redact logs |
| Wrong audience accepted | Check `aud` in response |
| Wrong issuer accepted | Check `iss` in response |

Residual risks: the resource server depends on authorization server availability; a cache introduces a propagation window for revocation; an over-privileged resource server credential can inspect many tokens. Scope the introspection credential to the APIs it serves.

## 5. Practical implementation

### 5.1 Flask middleware with a short cache

```python
import os
import time
import requests

INTROSPECT_URL = os.environ["OAUTH_INTROSPECTION_ENDPOINT"]
CACHE_TTL = 30
_cache = {}


def introspect(token: str) -> dict:
    cached = _cache.get(token)
    if cached and cached[0] > time.time():
        return cached[1]
    response = requests.post(
        INTROSPECT_URL,
        data={"token": token},
        auth=(os.environ["RS_CLIENT_ID"], os.environ["RS_CLIENT_SECRET"]),
        timeout=5,
    )
    response.raise_for_status()
    info = response.json()
    ttl = min(CACHE_TTL, max(0, info.get("exp", 0) - int(time.time())))
    _cache[token] = (time.time() + ttl, info)
    return info


def is_valid(token: str) -> bool:
    info = introspect(token)
    return (
        info.get("active") is True
        and info.get("iss") == os.environ["OAUTH_ISSUER"]
        and os.environ["OAUTH_API_AUDIENCE"] in info.get("aud", "").split()
        and info.get("exp", 0) > time.time()
    )
```

Explanation: the cache is keyed by token and bounded by both a fixed TTL and the token's remaining lifetime. In production use a shared cache with hashing of the token key, not a process-local dictionary. Dependencies: Python 3.10+, requests. This is `NOT_TESTED` here.

### 5.2 Express middleware

```javascript
const cache = new Map();

async function introspect(token) {
  if (cache.has(token)) return cache.get(token);
  const body = new URLSearchParams({ token });
  const res = await fetch(process.env.OAUTH_INTROSPECTION_ENDPOINT, {
    method: "POST",
    body,
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    auth: `${process.env.RS_CLIENT_ID}:${process.env.RS_CLIENT_SECRET}`,
  });
  const info = await res.json();
  cache.set(token, info);
  setTimeout(() => cache.delete(token), 30000);
  return info;
}
```

Explanation: a thirty-second cache reduces load. Use a shared store in production and hash the token key. Dependencies: Node 20+. This is `NOT_TESTED` here.

## 6. Advanced considerations

### 6.1 Introspection for JWTs

A resource server can verify a JWT locally and then introspect it to check revocation. This adds a network call but gives immediate revocation. Use this pattern for high-value operations only.

### 6.2 Refresh token introspection

Some servers allow introspection of refresh tokens. The response may include `client_id` and `scope`. A resource server rarely needs this; it is useful for administrative tools and audit workflows.

### 6.3 Caching strategy

Cache active responses briefly. Do not cache inactive responses for long; a token may be created after a lookup, although in practice a token value is issued once. Bound the cache size to prevent memory exhaustion from random token values submitted by attackers.

### 6.4 Metadata discovery

The introspection endpoint is advertised as `introspection_endpoint` in RFC 8414 metadata. Load it from metadata rather than hardcoding it.

### 6.5 Relationship to revocation

Revocation (RFC 7009) changes server state; introspection reveals that state. Together they give opaque tokens immediate revocation. See [[25-Token-Revocation]] and [[31-Opaque-and-Bearer-Tokens]].

## 7. Common mistakes and misconceptions

- Checking only the `active` flag.
- Allowing unauthenticated introspection requests.
- Returning different responses for expired and unknown tokens.
- Caching responses for the full token lifetime.
- Using the client's secret as the resource server credential.
- Logging tokens in the introspection handler.
- Treating `token_type_hint` as authoritative.

## 8. Summary

Token introspection lets a resource server learn an opaque token's state. Authenticate the introspection request, check `active`, issuer, audience, and expiry, keep caches short, and return uniform responses for inactive tokens. Combine introspection with revocation for immediate token termination.

## 7. Background and protocol details

RFC 7662 was published in 2015 to fill a gap in OAuth 2.0. OAuth defined how tokens are issued but not how a resource server could ask about their state. Products had invented incompatible administrative APIs. Introspection gave them a common endpoint with a small, predictable response.

The response fields are deliberately optional. An authorization server may return `active`, `scope`, `client_id`, `username`, `token_type`, `exp`, `iat`, `nbf`, `sub`, `aud`, `iss`, and `jti`. A resource server must not assume a field is present just because it is listed in the specification. Configure required fields per deployment and fail closed when a critical field is missing.

The endpoint must require authentication. RFC 7662 does not mandate a specific method; HTTP Basic with a resource server credential is common. The credential must belong to the resource server, not to the client that obtained the token. Using the client's secret would give a client the ability to inspect arbitrary tokens.

> [!important]+ Uniform inactive responses
>
> An expired token, a revoked token, and a random string must all produce `{"active": false}`. Any difference lets an attacker use the endpoint as an oracle to learn which token values exist.

## 8. Worked example of cross-API replay

The following lab uses synthetic APIs and a local authorization server.

Setup: two APIs share an authorization server. Both accept opaque tokens but check only `active`.

Step 1: a client obtains a token for the reporting API with scope `read:reports`.

Step 2: an attacker captures the token and presents it to the admin API. Introspection returns `active: true`, so the admin API serves the request.

Step 3: the admin API adds an audience check. The introspection response contains `aud` naming the reporting API, so the same request now fails.

Step 4: the attacker presents a random token. The server returns `active: false`, and the API returns 401 with no detail.

Record status codes and reason categories only.

## 9. Caching strategy in detail

Introspection on every request adds latency and load. A short cache is a reasonable optimisation. Use a time-to-live of thirty seconds or less for high-value APIs, bounded also by the token's remaining lifetime. Store a hash of the token as the cache key so a memory dump does not reveal credentials.

A shared cache is required when several API instances serve the same traffic. A per-process cache lets a revoked token remain valid at one instance for the cache duration. If a distributed cache is unavailable, keep the lifetime very short and accept the load.

Do not cache inactive responses for long. A random token string submitted by an attacker should not occupy cache space for minutes. Bound the total number of entries and evict oldest entries under pressure.

## 10. Validation checklist for reviewers

1. Is the introspection endpoint authenticated with a resource server credential?
2. Does the resource server check `active` before any other claim?
3. Does it check issuer against configured metadata?
4. Does it check that its own identifier is in `aud`?
5. Does it check expiry locally as a defence in depth?
6. Is the cache lifetime short and shared across instances?
7. Are inactive responses uniform?
8. Are tokens excluded from logs?
9. Is the endpoint rate limited?
10. Is the endpoint URL loaded from metadata?

A "no" on items 2, 3, or 4 should block deployment.

## 11. Testing introspection in a lab

- Obtain a token and confirm introspection returns `active: true` with expected claims.
- Revoke the token and confirm `active: false`.
- Submit a random string and confirm the same uniform response.
- Submit a token for another audience and confirm the API rejects it.
- Attempt introspection without credentials and confirm rejection.
- Confirm that the resource server credential cannot obtain a token for itself.
- Confirm that caches expire within the configured lifetime.

Record result categories only. These are `NOT_TESTED` procedures here.

## 12. Token lifecycle perspective

```mermaid
flowchart TD
    A["Token issued at token endpoint"] --> B["Server stores token record"]
    B --> C["Client calls API with token"]
    C --> D["API introspects token"]
    D --> E{"Active and claims valid"}
    E -->|"No"| F["Reject"]
    E -->|"Yes"| G["Serve request"]
    G --> H["Revocation updates record"]
    H --> I["Next introspection reports inactive"]
```

Related controls are in [[11-Token-Lifecycle]], [[31-Opaque-and-Bearer-Tokens]], [[25-Token-Revocation]], and [[39-Access-Token-Validation]].

## 8. Background and protocol details

RFC 7662 was published in 2015 to fill a gap in OAuth 2.0. OAuth defined how tokens are issued but not how a resource server could ask about their state. Products had invented incompatible administrative APIs. Introspection gave them a common endpoint with a small, predictable response.

The response fields are deliberately optional. An authorization server may return `active`, `scope`, `client_id`, `username`, `token_type`, `exp`, `iat`, `nbf`, `sub`, `aud`, `iss`, and `jti`. A resource server must not assume a field is present just because it is listed in the specification. Configure required fields per deployment and fail closed when a critical field is missing.

The endpoint must require authentication. RFC 7662 does not mandate a specific method; HTTP Basic with a resource server credential is common. The credential must belong to the resource server, not to the client that obtained the token. Using the client's secret would give a client the ability to inspect arbitrary tokens.

> [!important]+ Uniform inactive responses
>
> An expired token, a revoked token, and a random string must all produce `{"active": false}`. Any difference lets an attacker use the endpoint as an oracle to learn which token values exist.

## 9. Discovery and configuration

RFC 8414 defines Authorization Server Metadata. A client or resource server fetches the metadata document and reads `introspection_endpoint`, `introspection_endpoint_auth_methods_supported`, and `issuer`. Hardcoding the endpoint is acceptable only when the deployment never changes it. Loading from metadata is more robust.

When a client talks to several authorization servers, keep an explicit mapping from issuer to introspection endpoint. Select the endpoint from the validated token issuer, never from a request parameter. An attacker who could choose the endpoint could ask a server they control to approve a token. See [[27-Mix-Up-Attacks]].

## 10. Worked example of cross-API replay

The following lab uses synthetic APIs and a local authorization server.

Setup: two APIs share an authorization server. Both accept opaque tokens but check only `active`.

Step 1: a client obtains a token for the reporting API with scope `read:reports`.

Step 2: an attacker captures the token and presents it to the admin API. Introspection returns `active: true`, so the admin API serves the request.

Step 3: the admin API adds an audience check. The introspection response contains `aud` naming the reporting API, so the same request now fails.

Step 4: the attacker presents a random token. The server returns `active: false`, and the API returns 401 with no detail.

Record status codes and reason categories only.

## 11. Caching strategy in detail

Introspection on every request adds latency and load. A short cache is a reasonable optimisation. Use a time-to-live of thirty seconds or less for high-value APIs, bounded also by the token's remaining lifetime. Store a hash of the token as the cache key so a memory dump does not reveal credentials.

A shared cache is required when several API instances serve the same traffic. A per-process cache lets a revoked token remain valid at one instance for the cache duration. If a distributed cache is unavailable, keep the lifetime very short and accept the load.

Do not cache inactive responses for long. A random token string submitted by an attacker should not occupy cache space for minutes. Bound the total number of entries and evict oldest entries under pressure.

## 12. Introspection for refresh tokens

Some servers allow introspection of refresh tokens. The response may include `client_id`, `scope`, and `sub`. Resource servers rarely need this; it is useful for administrative tools and audit workflows. A client should not introspect its own refresh token as a routine operation, because the value would then cross an additional trust boundary.

## 13. Detailed server-side considerations

The authorization server implements introspection by looking up the token in its store. Store a hash of the token, not the raw value. Check the token type against the hint but fall back to all stores if the first lookup fails. Check expiry, revocation status, and client binding before returning `active: true`.

The server should rate-limit the endpoint. An attacker who can submit many random tokens may try to enumerate valid values, even though the response is uniform. Rate limiting also protects the token store from denial of service.

Audit logging should record who asked about a token and when, using a digest of the token rather than the value. An unexpected resource server querying many tokens may indicate a credential compromise.

## 14. Validation checklist for reviewers

1. Is the introspection endpoint authenticated with a resource server credential?
2. Does the resource server check `active` before any other claim?
3. Does it check issuer against configured metadata?
4. Does it check that its own identifier is in `aud`?
5. Does it check expiry locally as a defence in depth?
6. Is the cache lifetime short and shared across instances?
7. Are inactive responses uniform?
8. Are tokens excluded from logs?
9. Is the endpoint rate limited?
10. Is the endpoint URL loaded from metadata?

A "no" on items 2, 3, or 4 should block deployment.

## 15. Testing introspection in a lab

- Obtain a token and confirm introspection returns `active: true` with expected claims.
- Revoke the token and confirm `active: false`.
- Submit a random string and confirm the same uniform response.
- Submit a token for another audience and confirm the API rejects it.
- Attempt introspection without credentials and confirm rejection.
- Confirm that the resource server credential cannot obtain a token for itself.
- Confirm that caches expire within the configured lifetime.

Record result categories only. These are `NOT_TESTED` procedures here.

## 16. Comparison with JWT validation

JWT validation is local: the resource server verifies the signature and claims without a network call. Introspection is central: the resource server asks the authorization server. The choice is described in [[35-JWT-vs-Opaque-Tradeoffs]]. A hybrid design verifies the JWT locally and introspects it only for revocation status at high-value operations.

Both approaches must check issuer, audience, and expiry. Introspection is not a shortcut that removes those checks. The `active` flag only states that the authorization server considers the token valid; it does not state that this API is the intended recipient.

## 17. Token lifecycle perspective

```mermaid
flowchart TD
    A["Token issued at token endpoint"] --> B["Server stores token record"]
    B --> C["Client calls API with token"]
    C --> D["API introspects token"]
    D --> E{"Active and claims valid"}
    E -->|"No"| F["Reject"]
    E -->|"Yes"| G["Serve request"]
    G --> H["Revocation updates record"]
    H --> I["Next introspection reports inactive"]
```

Related controls are in [[11-Token-Lifecycle]], [[31-Opaque-and-Bearer-Tokens]], [[25-Token-Revocation]], and [[39-Access-Token-Validation]].

## 18. Common mistakes and misconceptions

- Checking only the `active` flag.
- Allowing unauthenticated introspection requests.
- Returning different responses for expired and unknown tokens.
- Caching responses for the full token lifetime.
- Using the client's secret as the resource server credential.
- Logging tokens in the introspection handler.
- Treating `token_type_hint` as authoritative.
- Skipping audience and issuer checks.

## 19. Summary

Token introspection lets a resource server learn an opaque token's state. Authenticate the introspection request, check `active`, issuer, audience, and expiry, keep caches short, and return uniform responses for inactive tokens. Combine introspection with revocation for immediate token termination.

## 12. Field notes on introspection deployment

Observation one: uniform responses. An authorization server returns `{"active": false, "reason": "expired"}` for an expired token and a bare false for a random string. An attacker can now test token values and learn when a stolen token expires. The fix is one identical response for every inactive case.

Observation two: wrong credential. A resource server uses its own client secret from a shared configuration file that also contains the web client's secret. The introspection endpoint cannot distinguish the two. The fix is a dedicated, scoped resource server credential.

Observation three: long cache. An API caches introspection for five minutes. A token is revoked after an incident but remains accepted for five minutes at one instance. The fix is a short shared cache with eviction on revocation where the products support it.

Observation four: endpoint discovery. A deployment hardcodes the introspection URL. The provider moves the endpoint and every API breaks. The fix is to read `introspection_endpoint` from RFC 8414 metadata and validate the metadata issuer.

Observation five: ignored claims. A resource server checks `active` and `exp` but not `aud`. A token for another API is accepted. The fix is to treat introspection claims exactly like JWT claims.

## 13. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Valid token | Active with expected claims | Baseline works |
| Revoked token | Uniform inactive | Revocation propagation broken |
| Random string | Uniform inactive | Oracle risk |
| Wrong audience | API rejects | Audience check missing |
| No credential | Endpoint rejects | Authentication missing |
| Cache after revocation | Rejected within TTL | Cache too long |

Record result categories only. These are `NOT_TESTED` procedures here.

## 14. Operational playbook

Rate limit the introspection endpoint. An attacker submitting random values may try to enumerate tokens or exhaust the token store. Log who asked about a token with a digest, not the value. An unexpected resource server querying many tokens may indicate a credential compromise.

Rotate resource server credentials on a schedule. Store them in a secret manager. Scope each credential to the APIs that server serves. Review the list of registered resource servers quarterly and remove credentials for retired services.

## 15. Summary

Token introspection lets a resource server learn an opaque token's state. Authenticate the introspection request, check `active`, issuer, audience, and expiry, keep caches short, and return uniform responses for inactive tokens. Combine introspection with revocation for immediate token termination.

## References

- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
- [RFC 8414 — OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
