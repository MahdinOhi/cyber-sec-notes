---
title: Opaque and Bearer Tokens
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth-2.0
  - bearer-token
  - opaque-token
  - introspection
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Opaque and Bearer Tokens

> [!info]+ Key idea
>
> A bearer token is a credential that works for whoever holds it. An opaque token is a random string with no readable meaning; its details live in a server-side record. RFC 6750 defines bearer token usage, and RFC 7662 defines introspection, the way a resource server learns the state of an opaque token.

## 1. Introduction

OAuth 2.0 does not require a particular token format. The framework defines what a token is for, not how it is encoded. Two families dominate practice. Opaque tokens are random strings that carry no information themselves. JSON Web Tokens (JWTs) are self-contained structures whose claims can be read and verified by the resource server. This note explains opaque bearer tokens; the next note explains JWT access tokens, and [[35-JWT-vs-Opaque-Tradeoffs]] compares them.

Most OAuth access tokens in the wild are bearer tokens. A client sends the token in an HTTP Authorization header, and the resource server grants access. The server does not ask the client to prove anything else. That simplicity is the reason bearer tokens are common and the reason they need careful handling.

> [!warning]+ Bearer means possession
>
> A stolen bearer token is as useful as the original. TLS protects the token in transit, but it does not protect a token that leaks into logs, browser storage, or a referrer header. Sender-constrained tokens reduce this risk; see [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

## 2. What opaque means

An opaque token is a high-entropy random value, for example a 32-byte random string encoded as base64url. The token itself says nothing about the user, the client, the scope, or the expiry. Those details live in a record at the authorization server, keyed by a hash of the token.

The word opaque is important. A reader cannot decode the token to learn anything. This is different from encryption. The token is not an encrypted message; it is a random handle. Base64 encoding of a JWT is also not encryption. See [[32-JWT-Access-Tokens]].

A typical opaque access token response looks like this:

```json
{
  "access_token": "7mZ9kQ2pR8vT4wQ1mZ7cN6aE3bD5hJ1xL0sK3uW8",
  "token_type": "Bearer",
  "expires_in": 600,
  "scope": "read:profile",
  "refresh_token": "t9F2sK0pR8vT4wQ1mZ7cN6aE3bD5hJ1xL0sK3uW8qA"
}
```

Explanation: `token_type` tells the client how to present the token. `expires_in` is a lifetime in seconds, not an absolute time. `scope` is the granted set of permissions. The refresh token is also opaque. Neither value should be logged or placed in a URL.

## 3. Bearer token usage

RFC 6750 defines three ways to send a bearer token: the Authorization header, a form-encoded body parameter, and a URI query parameter. The header is the only recommended method.

```http
GET /api/profile HTTP/1.1
Host: api.example.test
Authorization: Bearer 7mZ9kQ2pR8vT4wQ1mZ7cN6aE3bD5hJ1xL0sK3uW8
```

A query parameter such as `?access_token=...` is deprecated because URLs are stored in browser history, server logs, and referrer headers. A body parameter works only for certain content types and is easy to log accidentally. Use the header.

When the server rejects a bearer token, it should return a 401 response with a `WWW-Authenticate` header containing an error code such as `invalid_token`. The client can then refresh or re-authenticate. Avoid including details that help an attacker distinguish token types.

## 4. How a resource server validates an opaque token

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Resource server
    participant A as Authorization server

    C->>R: API request with bearer token
    R->>A: Introspection request with own credentials
    A->>R: JSON with active scope aud iss exp
    R->>R: Check active audience issuer expiry
    R->>C: Resource or 401
```

The diagram shows the central property of opaque tokens: validation is a network call. The resource server cannot decide on its own. Introspection is defined in RFC 7662 and is covered in [[33-Token-Introspection]]. A short cache of introspection results reduces latency, but the cache lifetime bounds how quickly revocation takes effect.

## 5. Security analysis

| Property | Consequence |
|---|---|
| No readable claims | Attacker learns nothing from decoding the token |
| Central record required | Revocation is immediate at the server |
| Introspection call per request | Adds latency and a dependency |
| High entropy | Guessing is infeasible |
| Bearer semantics | Theft leads to immediate reuse |
| No local validation | Resource server must be registered and authenticated |

Residual risks: the resource server becomes dependent on the authorization server's availability; an attacker who steals a token can use it until revocation; introspection responses may be cached too long. Sender constraint and short lifetimes address the theft risk; caching policy addresses the propagation risk.

## 6. Practical implementation

### 6.1 Flask resource server with introspection

```python
import os
import requests
from flask import Flask, request, jsonify

app = Flask(__name__)
INTROSPECT_URL = os.environ["OAUTH_INTROSPECTION_ENDPOINT"]
API_AUDIENCE = os.environ["OAUTH_API_AUDIENCE"]
ISSUER = os.environ["OAUTH_ISSUER"]


def introspect(token: str) -> dict:
    response = requests.post(
        INTROSPECT_URL,
        data={"token": token, "token_type_hint": "access_token"},
        auth=(
            os.environ["RS_CLIENT_ID"],
            os.environ["RS_CLIENT_SECRET"],
        ),
        timeout=5,
    )
    response.raise_for_status()
    return response.json()


def valid_token(token: str) -> bool:
    info = introspect(token)
    return (
        info.get("active") is True
        and ISSUER in info.get("iss", "")
        and API_AUDIENCE in info.get("aud", "").split()
    )


@app.get("/api/profile")
def profile():
    header = request.headers.get("Authorization", "")
    if not header.startswith("Bearer "):
        return jsonify(error="invalid_token"), 401
    if not valid_token(header.removeprefix("Bearer ").strip()):
        return jsonify(error="invalid_token"), 401
    return jsonify(status="ok")
```

Explanation: the resource server authenticates to the introspection endpoint with its own credential, which must never be the client's secret. It checks `active`, `iss`, and `aud`. An `exp` check is performed by the authorization server in `active`, but a defensive resource server can also check it locally.

Prerequisites: Python 3.10+, Flask 3.x, requests, and an authorization server with a registered resource server credential. Install with `pip install flask requests`. This code is `NOT_TESTED` here.

Common errors: sending the wrong credential causes a 401 from introspection; caching the response for longer than the token lifetime delays revocation; treating `token_type_hint` as authoritative causes lookups in the wrong store.

### 6.2 Express introspection middleware

```javascript
import express from "express";

const app = express();

async function introspect(token) {
  const body = new URLSearchParams({
    token,
    token_type_hint: "access_token",
  });
  const res = await fetch(process.env.OAUTH_INTROSPECTION_ENDPOINT, {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body,
    auth: `${process.env.RS_CLIENT_ID}:${process.env.RS_CLIENT_SECRET}`,
  });
  if (!res.ok) throw new Error("introspection_failed");
  return res.json();
}

app.get("/api/profile", async (req, res) => {
  const match = (req.headers.authorization || "").match(/^Bearer\s+(\S+)$/i);
  if (!match) return res.status(401).json({ error: "invalid_token" });
  const info = await introspect(match[1]);
  if (!info.active) return res.status(401).json({ error: "invalid_token" });
  return res.json({ status: "ok" });
});
```

Explanation: the resource server credential comes from environment variables. Dependencies: Node 20+, Express. Install with `npm install express`. Add issuer and audience checks in production, and add a short cache with a bounded lifetime.

## 7. Advanced considerations

### 7.1 Entropy and generation

A token must be generated by a cryptographically secure random source. At least 128 bits of entropy is a reasonable minimum; 256 bits is common. A UUID version 4 provides 122 random bits and is acceptable when the generator is secure, but a purpose-built random token is clearer. Never derive a token from a timestamp, a counter, or a user identifier.

### 7.2 Storage at the server

Store only a hash of the token in the authorization server record. A high-entropy token is not a password, so a fast hash is acceptable, but a keyed hash limits the value of a database leak. Restrict access to the token store and exclude it from routine application backups where possible.

### 7.3 Sender-constrained opaque tokens

RFC 8705 binds opaque tokens to certificates and RFC 9449 binds JWTs to keys. The `cnf` information can be attached to an opaque token record as well. A resource server that supports sender constraint checks the proof or certificate after introspection. See [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

### 7.4 Token lifetime

Opaque tokens are easy to revoke, so longer access token lifetimes are sometimes used. Short lifetimes are still preferable because revocation depends on the introspection cache and network path. Ten minutes is a common choice. Refresh tokens handle longer sessions.

### 7.5 Opaque versus JWT decision

Choose opaque tokens when immediate revocation matters, when token contents should not be visible to clients, or when the resource server can tolerate an introspection dependency. Choose JWTs when many resource servers must validate locally and the system can accept harder revocation. The comparison is developed in [[35-JWT-vs-Opaque-Tradeoffs]].

## 8. Common mistakes and misconceptions

- Placing a bearer token in a query string.
- Assuming a random string is encrypted.
- Logging tokens in an API gateway access log.
- Using the client secret as a resource server credential.
- Caching introspection responses for hours.
- Treating `token_type_hint` as proof of token type.
- Believing that an opaque token is automatically sender-constrained.
- Forgetting to check audience and issuer in the introspection response.

## 9. Summary

Opaque bearer tokens are random handles whose meaning lives at the authorization server. Send them in the Authorization header, validate them through authenticated introspection, check active status plus issuer and audience, and keep caches short. Their strength is central control and easy revocation; their weakness is the validation dependency and bearer theft semantics. Combine them with short lifetimes and sender constraint where possible.

## 8. Background and standards evolution

Bearer tokens were formalised in RFC 6750, published alongside the OAuth 2.0 framework in 2012. The specification described three ways to present a token and recommended the Authorization header. It deliberately avoided defining token contents, because OAuth 2.0 was designed to support many implementations. That flexibility produced two families: random handles validated by lookup, and self-contained JWTs validated by signature.

Over time, incident reports shaped the guidance. Tokens appeared in web server access logs when developers placed them in query strings. Browser history retained tokens from implicit flows. Reverse proxies logged Authorization headers at debug level. RFC 9700 (BCP 240, January 2025) therefore recommends short access token lifetimes, sender-constrained tokens, and careful logging. The current view is that bearer semantics are a risk to manage, not a property to ignore.

> [!note]+ Standards status
>
> RFC 6750 remains the bearer token specification. RFC 9700 is the current security best current practice. An implementation that puts tokens in URLs is behind both documents.

## 9. Worked example of bearer token theft

The following lab uses synthetic identities and a local authorization server.

Setup: an API accepts opaque bearer tokens with a one-hour lifetime. A test harness intentionally prints a token into a log file to simulate a leak.

Step 1: the attacker reads the token from the log and sends it to the API in an Authorization header. The resource server introspects it, sees `active: true`, and serves the request. This demonstrates the baseline weakness of bearer semantics.

Step 2: the administrator revokes the token at the authorization server. The next introspection call returns `active: false`, and the API rejects the token immediately. This shows the main advantage of opaque tokens: central state makes revocation simple.

Step 3: the deployment adds DPoP sender constraint. The token is bound to a key thumbprint. The attacker replays the token without a proof and the API rejects it. The attacker replays it with a captured proof from a different URI and the proof check fails.

Step 4: repeat the test with a five-minute access token. Even if the attacker uses the token quickly, the window is small. Short lifetime and sender constraint are complementary.

Record status codes and failure categories only. Do not record real tokens. Related exercises are in [[Token-Validation-Lab]].

## 10. Entropy and storage in detail

A random token is only as strong as the generator. Use a cryptographically secure random number generator provided by the platform, such as `secrets.token_urlsafe` in Python or `crypto.randomBytes` in Node.js. Generate at least 32 bytes of randomness. Encode with base64url so the value survives HTTP headers without escaping.

Do not derive a token from a UUID if the UUID generator is not cryptographically secure. Do not use a timestamp, a counter, a user identifier, or a hash of a password. Do not reuse a token value across clients or environments.

At the authorization server, store a hash of the token rather than the raw value. A high-entropy token cannot be guessed, so a fast hash is sufficient for lookup, but a keyed hash limits the value of a database leak. Restrict access to the token store and exclude it from routine backups. Expire token records when the token expires.

At the client, treat an access token as short-lived data and a refresh token as a long-lived credential. Access tokens may live in memory. Refresh tokens need protected storage such as a server-side session, a platform keystore, or an encrypted cookie. See [[40-Refresh-Token-Handling]].

## 11. Validation checklist for reviewers

1. Are access tokens sent only in the Authorization header?
2. Is TLS enforced on every endpoint that handles a token?
3. Does the resource server authenticate to the introspection endpoint with its own credential?
4. Does the resource server check `active`, issuer, audience, and expiry?
5. Is the introspection cache lifetime shorter than the remaining token lifetime?
6. Are token values excluded from access logs, error messages, and analytics?
7. Are tokens generated with at least 128 bits of cryptographically secure randomness?
8. Does the server store hashes rather than raw token values?
9. Is revocation implemented and tested?
10. Are sender-constrained tokens available for high-value APIs?
11. Is the `token_type` field checked so that the client uses the right scheme?
12. Are opaque refresh tokens rotated or sender-constrained as RFC 9700 requires?

A "no" on items 3 or 4 should block deployment.

## 12. Testing opaque tokens in a lab

Use only synthetic clients and tokens.

- Obtain an access token and confirm that an API request succeeds.
- Revoke the token and confirm that the next request fails.
- Present a token for a different audience and confirm rejection.
- Present a random token string and confirm that the introspection response is a uniform `active: false`.
- Confirm that a query-string token is either rejected by the API or never used by the client.
- Confirm that the resource server credential cannot be used as a client credential.
- Inspect logs and confirm that no token value appears.

Record status codes and categories only. These are `NOT_TESTED` procedures here.

## 13. Token lifecycle perspective

Opaque tokens are created at the token endpoint, validated by introspection at every use, and ended by revocation or expiry. The lifecycle is short and centrally controlled.

```mermaid
flowchart TD
    A["Token endpoint issues random handle"] --> B["Server stores hash and claims"]
    B --> C["Client sends token in Authorization header"]
    C --> D["Resource server introspects"]
    D --> E{"Active and claims valid"}
    E -->|"No"| F["Reject request"]
    E -->|"Yes"| G["Serve request"]
    G --> H["Revocation or expiry ends validity"]
```

Related controls are in [[11-Token-Lifecycle]], [[33-Token-Introspection]], [[25-Token-Revocation]], and [[30-RFC-9700-OAuth-Security-BCP]].

## 14. Deployment patterns

Three patterns appear in production deployments of opaque tokens.

A single authorization server with one resource server is the simplest. The resource server holds one introspection credential and checks one issuer. This pattern is common in a first deployment and is easy to reason about.

A single authorization server with many resource servers requires one introspection credential per resource server. Each credential should be scoped to the APIs it serves. A central gateway can perform introspection once and pass verified claims to downstream services in signed internal headers. Those headers must not be spoofable from outside the gateway.

Several authorization servers require the resource server to select the introspection endpoint from the token's issuer. The mapping must be explicit configuration, not a value taken from the request. An attacker who could choose the endpoint could ask a server they control to approve a token.

> [!note]+ Caching trade-off
>
> A short cache reduces load and latency. A long cache makes revocation slow. Choose the cache lifetime from the sensitivity of the API and document it. See [[33-Token-Introspection]].

## 15. Operational logging and incident response

Log token events with a digest or an assigned identifier, never the token string. Useful fields are the event type, timestamp, client identifier, token type, issuer, and a coarse network location. Event types include issued, introspected, revoked, refresh_failed, and reuse_detected.

A sudden increase in introspection requests for unknown tokens may be enumeration. Rate-limit the introspection endpoint. A sudden increase in `active: false` results may mean a client is using stale tokens after a revocation event.

When a token leak is reported, revoke the token immediately, then search logs for its digest to establish where it was used. Revoke the refresh token family if the leak may include a refresh token. Rotate the client credential if the leak may include it. Preserve the log evidence without copying raw token values into the incident record.

## 16. Common mistakes and misconceptions

- Placing a token in a query string because it is convenient for a download link.
- Assuming that a random token is encrypted.
- Treating the `token_type_hint` field as authoritative.
- Reusing one resource server credential across unrelated APIs.
- Caching introspection responses for the full token lifetime.
- Assuming that opaque tokens are immune to replay.
- Logging the Authorization header at debug level.
- Forgetting to check audience and issuer in the introspection response.

## 10. Field notes on bearer token handling

A series of observations from real deployments helps a learner recognise the patterns behind the rules.

Observation one: tokens in query strings. A developer builds a download link with `?access_token=...`. The link works. The token then appears in the web server access log, the browser history, and the referrer header of any resource loaded from the download page. The fix is to keep the token in an Authorization header and use a short-lived signed URL for the download itself when needed. RFC 6750 recommends the header for exactly this reason.

Observation two: shared logging middleware. An API gateway logs all request headers at debug level during an incident. The Authorization headers contain bearer tokens. Anyone with access to the log store now has valid credentials. The fix is to redact Authorization before the log event is emitted, not after it is stored. Add a test that submits a synthetic token and asserts that its digest appears in logs but the value does not.

Observation three: the introspection cache. A high-traffic API caches introspection results for one hour to reduce load. A user is offboarded and the token is revoked, but the API continues to accept it for up to an hour. The fix is a cache lifetime of thirty seconds or less, bounded by the token's remaining expiry, with a shared cache across instances. See [[33-Token-Introspection]].

Observation four: loose token generation. A team generates tokens from a UUID library that is not cryptographically secure, or from a timestamp plus a counter. An attacker predicts the next value and obtains access. The fix is a platform cryptographic random generator with at least 128 bits of entropy, encoded with base64url.

Observation five: missing audience checks. A resource server checks `active` from introspection and treats that as sufficient. A token for a different API is accepted. The fix is to check `iss`, `aud`, and `exp` in the introspection response, exactly as for a JWT.

## 11. Verification matrix

Use this matrix when validating an opaque token deployment.

| Check | Expected result | Failure meaning |
|---|---|---|
| Authorization header with valid token | 200 | Baseline works |
| Token in query string | Rejected or never used | Leakage path open |
| Token for another audience | 401 | Audience check missing |
| Expired token | 401 | Expiry check missing |
| Revoked token | 401 after cache window | Cache too long |
| Random token string | Uniform 401 | Oracle risk if different |
| No introspection credential | 401 from introspection endpoint | Authentication missing |
| Token value in logs | Absent | Redaction missing |

Record status codes and categories only. These are `NOT_TESTED` procedures here.

## 12. Operational playbook

On suspicion of token theft, revoke the token at the authorization server first. Then search logs for its digest to establish where it was used. If a refresh token may be involved, revoke the family. Rotate the client credential if the leak may include it. Preserve log evidence without copying raw token values into the incident record.

For routine operations, rotate the resource server introspection credential on a schedule. Store it in a secret manager and inject it at startup. Scope the credential to the APIs the resource server serves. Monitor introspection error rates; a spike usually means a credential or endpoint configuration problem.

Review registered resource servers quarterly. Remove credentials for retired services. Confirm that no credential is shared between unrelated APIs. A single credential with broad introspection rights is a valuable target.

## 13. Summary

Opaque bearer tokens are random handles validated through authenticated introspection. Their strength is central revocation and minimal information leakage. Their weakness is the network dependency and bearer theft semantics. Send tokens in headers, check all claims, keep caches short, redact logs, and apply sender constraint where the risk justifies it.

## References

- [RFC 6750 — The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
