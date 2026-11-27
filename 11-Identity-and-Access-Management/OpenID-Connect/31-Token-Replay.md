---
title: Token Replay
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - replay
  - nonce
  - pkce
  - tokens
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc7636
  - https://www.rfc-editor.org/rfc/rfc9700
---

# Token Replay

> [!info]+ Key idea
>
> A replay attack presents a previously valid token again. An ID token has no built-in one-time property, so the relying party must bind it to one request with a nonce, keep its lifetime short, and track one-time use where the protocol allows it.

## Introduction

A signed token remains valid until it expires, no matter how many times it is presented. That is a feature for access tokens, which are meant to be used repeatedly. It is a problem for an ID token, which is meant to prove one specific login. If an attacker captures an ID token and presents it again, a relying party that only checks signature and time will accept it.

Replay is not a theoretical concern. Tokens appear in browser URLs, server logs, proxy traces, analytics systems, and cross-site script payloads. A token captured from any of those places can be reused within its lifetime. The purpose of the nonce, described in [[25-Nonce-and-Auth-Time]], is to make that reuse detectable.

This note explains replay scenarios, the controls that stop them, and how to implement one-time checks with maintained libraries. It also covers authorization code replay, which PKCE addresses, and sender-constrained tokens, which reduce the value of a stolen access token.

## What Can Be Replayed

Several artefacts in an OpenID Connect flow can be captured and reused.

An ID token can be replayed to start a new application session. It proves an authentication event, so a successful replay signs the attacker in as the victim.

An authorization code can be replayed at the token endpoint. The code is a short-lived credential that the provider exchanges for tokens. Without PKCE, an attacker who intercepts it can exchange it before the legitimate client does.

An access token can be replayed against an API. Access tokens are bearer credentials: whoever holds one may use it. Sender-constrained token designs such as DPoP and mutual TLS change that property.

A refresh token can be replayed to obtain new access tokens. RFC 9700 requires refresh tokens for public clients to be sender-constrained or rotated, and rotation with replay detection is the common mitigation.

A logout token can be replayed to disrupt sessions. A relying party that receives a back-channel logout token must apply expiration and one-time checks.

## Attack Scenarios

### Network Capture

If a token travels over an unencrypted connection, an observer on the network can copy it. Transport security is the primary defence. Every endpoint in a real deployment must use HTTPS with certificate validation, and tokens must not appear in URLs where they can be recorded by browser history and reverse proxies.

### Log and Analytics Leakage

Applications often log request URLs and headers. A token placed in a query string ends up in access logs, application logs, and analytics events. Those stores are frequently readable by more people than the session database. Keep tokens out of URLs and redact them from logs.

### Browser Compromise

Cross-site scripting can read values from browser storage. A single-page application that keeps an ID token in local storage exposes it to any script running in the page. A server-side session with an `HttpOnly` cookie removes that exposure, because script cannot read the cookie. [[33-OIDC-Session-Security]] covers session storage design.

### Code Interception

A native application with a custom redirect scheme may have its authorization code intercepted by another application on the device. PKCE prevents the attacker from exchanging that code, because they do not know the code verifier. RFC 7636 defines PKCE, and RFC 9700 requires it for public clients.

## Replay and the Nonce

The nonce is the primary replay defence for ID tokens. The relying party creates a random value, stores it in the browser session, sends it in the authorization request, and expects it back in the ID token. After a successful check, the relying party consumes the value so that it cannot be used again.

This design has two properties. First, a token captured from another login carries a different nonce and is rejected. Second, the same token presented twice in the same session is rejected because the nonce was consumed. The combination catches both cross-session and same-session replay.

The nonce must be unpredictable. An attacker who can guess it could include it in a forged token. Generate at least 128 bits with a cryptographically secure random source and compare with a constant-time function.

## Replay Diagram

The diagram below shows a captured token and the two gates that reject it.

```mermaid
flowchart TD
  A["Attacker captures ID token"] --> B["Replays token in new browser"]
  B --> C["Signature and time checks pass"]
  C --> D["Nonce from stored session differs"]
  D --> E["Token rejected"]
  F["Replay in same browser"] --> G["Nonce already consumed"]
  G --> E
```

The attacker's token is cryptographically valid. Only the per-request binding distinguishes it from the legitimate response. This is why removing the nonce check from a login flow is a serious regression even though all other checks still pass.

## Additional Controls

### Short Lifetimes

A short expiration limits the replay window. A token valid for five minutes gives an attacker only a few minutes to use a captured value. A token valid for a day gives a much larger window. Keep ID tokens short and manage the application session separately.

### PKCE and State

PKCE stops code interception. The client sends a challenge derived from a random verifier, and later sends the verifier to the token endpoint. An attacker who captures the code cannot exchange it. Use the S256 method; the plain method exposes the verifier in the authorization request. RFC 9700 requires authorization servers to support PKCE and to mitigate downgrade attacks.

State protects the browser round trip against cross-site request forgery. It must be unpredictable and bound to the browser session. A response that arrives without the expected state is rejected before any token is processed.

### One-Time Identifiers

JWTs may carry a `jti` claim, a unique identifier for the token. A relying party can store recently seen values and reject duplicates. OpenID Connect does not require `jti` in ID tokens, so this is an optional extra control. When the provider does not send it, the nonce provides the one-time property.

### Sender-Constrained Tokens

A bearer token can be used by anybody who holds it. RFC 9449 defines DPoP, which binds a token to a public key held by the client. RFC 8705 defines mutual TLS bound tokens. Both make a captured token much less useful, because the attacker also needs the client's private key or certificate. These mechanisms apply mainly to access and refresh tokens; check provider support before designing around them.

### Cookie Hygiene

Store the application session in a server-side record and give the browser only a random identifier in an `HttpOnly`, `Secure`, `SameSite` cookie. Do not put the ID token in a cookie that script can read. Set a short session idle timeout and regenerate the session identifier at login to prevent session fixation.

## Practical Implementation

### Python: One-Time Nonce Store

Purpose: create, store, and consume a nonce with a bounded lifetime. Prerequisites: Python 3.9 or later. No external dependency is needed for the store; use `secrets` for random values.

```python
import secrets
import time

NONCE_TTL = 300
nonces = {}

def create_nonce(session_id):
    value = secrets.token_urlsafe(32)
    nonces[session_id] = {"value": value, "expires": time.time() + NONCE_TTL}
    return value

def consume_nonce(session_id, received):
    record = nonces.pop(session_id, None)
    if record is None:
        raise ValueError("No nonce for session")
    if time.time() > record["expires"]:
        raise ValueError("Nonce expired")
    if not isinstance(received, str) or not secrets.compare_digest(
        received, record["value"]
    ):
        raise ValueError("Nonce mismatch")
    return True
```

`secrets.token_urlsafe` generates 256 bits of randomness. `pop` removes the record before the comparison, so even a failed attempt consumes the nonce and forces a new login. Expected output is a string from `create_nonce` and `True` from a successful `consume_nonce`. Security considerations: a real store uses a shared cache with an expiry, not a module dictionary. Limitations: the store does not persist across restarts. Testing: call `consume_nonce` twice with the same token and confirm the second call fails.

### Python: Tracking Token Identifiers

Purpose: reject a token whose `jti` has been seen before, when the provider supplies one. Prerequisites: Python 3.9 or later and the validated claims from [[27-ID-Token-Validation-Steps]].

```python
import time

seen = {}

def reject_if_seen(claims, window=300):
    jti = claims.get("jti")
    if jti is None:
        return True
    now = time.time()
    for key, expiry in list(seen.items()):
        if expiry < now:
            del seen[key]
    if jti in seen:
        raise ValueError("Token identifier already used")
    seen[jti] = now + window
    return True
```

The function prunes old entries, rejects duplicates, and records new identifiers. Expected output is `True` on first use. Security considerations: this is defence in depth, not a replacement for nonce. Limitations: an in-process store is not shared across servers; use a shared cache in production.

### Node.js: Nonce and State Together

Purpose: bind a returning response to a browser session and validate the token. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const expectedNonce = process.env.OIDC_EXPECTED_NONCE;
const JWKS = createRemoteJWKSet(new URL(process.env.OIDC_JWKS_URI));
const { payload } = await jwtVerify(process.env.OIDC_ID_TOKEN, JWKS, {
  issuer: process.env.OIDC_ISSUER,
  audience: process.env.OIDC_CLIENT_ID,
  algorithms: ["RS256"],
  requiredClaims: ["iss", "sub", "aud", "exp", "iat", "nonce"],
});
if (payload.nonce !== expectedNonce) {
  throw new Error("Replayed or mismatched nonce");
}
console.log("accepted", payload.sub);
```

Expected output is `accepted` followed by the subject. A replayed token throws the mismatch error. Security considerations: delete the stored nonce immediately after success. Limitations: `jose` does not manage the store; the application must do so.

## Detection

Replay attempts are visible in logs. Watch for the same nonce presented twice, the same `jti` within its window, a token arriving from an unexpected network location, and a rise in nonce mismatches. A single event may be a user with two browser tabs; a burst suggests an attack.

Record the issuer, client identifier, key identifier, and rejection reason. Do not record the raw token. Correlate with session identifiers so you can tell whether the same browser is retrying or a different one is presenting a captured token.

When a replay is confirmed, end the affected session, rotate any related refresh token, and review how the token may have leaked. Common causes include verbose logging, tokens in analytics, and browser storage exposed to script.

## Lab Exercise

Purpose: replay a synthetic ID token and observe rejection. Prerequisites: the Python nonce store above and a validated token from the local provider. Use only synthetic users.

Procedure. Create a session with `create_nonce`, validate a token carrying that nonce, and consume it. Present the same token again to the same session. The expected result is a `ValueError` naming the missing nonce. Present it to a fresh session with a different nonce. The expected result is a mismatch error.

Expected output format is `True` on the first validation and an error message on each replay. Error handling: if the provider does not include a nonce, confirm the authorization request included the parameter. Security considerations: delete the token file after the exercise. Limitations: this tests ID token replay only; add PKCE tests in [[OIDC-Login-Lab]].

## Replay Across Token Types in Detail

Each token type has a different exposure and a different defence. Understanding the differences prevents a developer from applying one control everywhere.

An ID token is consumed once by the client. The nonce is its one-time binding. The token may still be cryptographically valid after use, but the client refuses it because the request context no longer matches.

An authorization code is consumed once by the token endpoint. The provider enforces this, and PKCE ensures that only the client that created the verifier can redeem it. A code that is redeemed twice should produce an error at the provider. A client that sees such an error must treat the login as failed, not retry indefinitely.

An access token is used many times by design. It cannot be one-time. Its replay risk is reduced by short lifetime, narrow scope, and sender constraint. An API must validate its signature, issuer, audience, and expiration on every request. [[03-ID-Token-vs-Access-Token]] explains why the two token types are not interchangeable.

A refresh token is long lived and particularly valuable. Rotation replaces it on every use and detects replay when an old value is presented again. The provider then revokes the whole chain. RFC 9700 requires this or sender constraint for public clients.

A logout token is delivered to several clients through back-channel logout. It carries its own expiration and should be tracked for one-time use so that an old message cannot disrupt a newly created session.

## Nonce Lifetime and Concurrency

A nonce needs a lifetime. If it never expires, an abandoned login leaves a valid value that could be used later. If it expires too quickly, a slow user or a delayed response fails. A few minutes is a practical range for interactive logins.

Concurrency matters in real applications. A user may open two tabs and start two logins at the same time. A store keyed only by a global user identifier will let the second login overwrite the first nonce, causing one of the flows to fail. Key the store by a per-request state value or a browser session record with a unique flow identifier. Each flow then has its own nonce, state, and PKCE verifier.

When a nonce is consumed, remove it atomically. In a shared cache, use an atomic pop or compare-and-delete operation. A read followed by a delete in two separate steps creates a race in which two requests can both observe the value before either removes it. That race reintroduces replay under concurrent requests.

## Sender-Constrained Tokens in Depth

A bearer token works like cash: possession is enough. A sender-constrained token works like a passport: the holder must also prove possession of a key. Two standards provide this property for OAuth 2.0 tokens.

DPoP, defined in RFC 9449, lets a client prove possession of a private key on each request. The client creates a proof JWT signed with that key and includes it in a header. The token is bound to a hash of the public key, so an attacker who copies the token cannot use it without the proof and the private key.

Mutual TLS, defined for OAuth 2.0 in RFC 8705, binds a token to a client certificate. The TLS connection itself proves possession of the private key. This is common in server-to-server deployments where certificate management is already in place.

Both mechanisms require provider support and careful key management. They reduce the value of a stolen token but do not remove the need for short lifetimes and audience checks. In OpenID Connect they apply mainly to access and refresh tokens, not to the ID token, which is consumed by the client at login.

## Incident Response

When replay is suspected, the first step is to preserve evidence. Record the rejection logs, the affected session identifiers, and the time window. Do not delete logs while investigating.

The second step is containment. End the affected application session and revoke refresh tokens issued in that flow. If the provider supports token revocation, revoke access tokens as well. Force affected users to sign in again.

The third step is root cause analysis. Determine how the token leaked. Check access logs for tokens in URLs, review browser storage practices, examine cross-site scripting findings, and inspect log redaction rules. Fix the leak before resuming normal operation.

The final step is detection improvement. Add a rule for the observed pattern, such as repeated nonce mismatches from one network range, and test that the rule fires. Record the incident in the lab or organisational log with synthetic details only.

## PKCE Downgrade and Code Injection

PKCE has two methods. The S256 method sends a hash of the verifier in the authorization request and the verifier at the token endpoint. The plain method sends the verifier itself in the authorization request, where it can be observed. Use S256.

A downgrade attack tries to make a client or provider fall back to the plain method. RFC 9700 requires authorization servers to support PKCE and to mitigate downgrade. A client should generate a verifier, compute the S256 challenge, send the method explicitly, and reject any response that does not match its stored flow record.

Authorization code injection is a related attack in which the attacker supplies a code obtained for a different client or session. State binding stops the browser side, PKCE stops the token endpoint side, and provider enforcement of single-use codes stops replay. A robust client checks that the code arrives in the session that started the flow and that the PKCE verifier for that session is used.

## Session Fixation

Session fixation is a replay-adjacent attack in which the attacker fixes the victim's session identifier before login. If the application keeps the same identifier after authentication, the attacker already knows it and can reuse it.

The defence is to regenerate the session identifier at the moment of successful authentication. Create a new server-side record, copy only the non-security attributes that are needed, and set a fresh cookie with `HttpOnly`, `Secure`, and `SameSite` attributes. Delete the old record. [[38-OIDC-Session-Creation]] shows the implementation.

A related rule is to bind the per-request nonce and state to the pre-authentication session record. When the identifier is regenerated, transfer or consume those values deliberately. If they are simply discarded, the login fails; if they are left in the old record, an attacker who knows the old identifier may be able to complete a flow.

## Testing Checklist

A replay test suite should cover six cases. First, a valid token with the expected nonce is accepted. Second, the same token presented again in the same session is rejected. Third, the token presented in a new session is rejected. Fourth, a token with a missing nonce is rejected. Fifth, a response with the wrong state is rejected before any token validation. Sixth, an authorization code exchanged without the correct PKCE verifier is rejected by the provider.

Assert the rejection reason in each case. A token rejected because of a network error does not prove the replay control works. Run the suite with two concurrent flows to confirm that nonce storage is isolated per flow, and repeat it after any change to the session layer.

Record the results with synthetic identities and version numbers. Do not include real tokens in the report. Limitations: the suite cannot prove that tokens never leak into logs; that requires a separate review of logging configuration.

## Common Mistakes

The first mistake is relying on expiration alone. The second is treating state as a replay defence for ID tokens. The third is generating a predictable nonce. The fourth is checking the nonce but not consuming it.

The fifth mistake is storing tokens in browser storage that script can read. The sixth is placing tokens in URLs. The seventh is omitting PKCE for a public client. The eighth is using the plain PKCE method, which exposes the verifier. Each mistake widens the window in which a captured token or code is useful.

A ninth mistake is sharing one nonce store across several applications. Each relying party must keep its own per-request values, because a nonce is meaningful only to the client that created it. A tenth is logging the nonce with the authentication result, which turns a one-time secret into a long-lived log entry.

### Practical Nonce Store

The nonce store needs three operations: create, consume, and expire. Create writes a random value with a short time-to-live. Consume removes it atomically and returns the stored value so the caller can compare. Expire removes abandoned entries. A shared cache with compare-and-delete support provides all three.

A module-level dictionary works only for a single process. A deployment with several servers must use a shared store, or requests will land on a server that never saw the nonce. The store key should include a flow identifier, not just a user identifier, so that concurrent logins remain isolated.

Log when a nonce is consumed and when a consumption attempt finds no record. The second event is a replay signal. Record the flow identifier and issuer, never the nonce value.

### Authorization Server Side Controls

The provider also enforces single-use codes. A code that is exchanged twice produces an error. A client should not automatically retry a failed exchange, because the first attempt may have succeeded and the response may have been lost. A retry would then fail and could confuse the user.

PKCE downgrade is a provider-side concern as well. RFC 9700 requires authorization servers to mitigate downgrade attacks. A client should send the method explicitly and reject any flow that does not use S256.

### Operational View

Replay detection is a metric worth tracking. Count nonce mismatches, reused flow records, and unknown key identifiers. A burst of nonce mismatches from one network range may indicate an attacker testing captured tokens. A single mismatch is usually a stale browser tab.

When a replay is confirmed, end the affected session, rotate refresh tokens, and investigate the leak. Common causes are tokens in URLs, verbose logging, browser storage exposed to script, and shared machines. Fix the cause before closing the incident.

## Summary

Replay presents a previously valid token again. An ID token is a bearer artefact with no built-in one-time property, so the relying party must bind it to one request with a random nonce, consume that nonce, keep the token lifetime short, and use PKCE for the code exchange. Sender-constrained tokens and `jti` tracking add further protection where supported. Detect replay through logs and fail closed on every mismatch.

## References

- [OpenID Connect Core 1.0, Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 9449: Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
