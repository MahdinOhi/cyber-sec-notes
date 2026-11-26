---
title: Access and Refresh Tokens
aliases:
  - Access Token and Refresh Token
  - Token Refresh Flow
tags:
  - web-security
  - authentication
  - tokens
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Access and Refresh Tokens

> [!info]+ Key idea
>
> An access token is short-lived and used on every request. A refresh token is long-lived and used only to obtain a new access token. Keeping the two separate limits exposure and gives a place to enforce revocation.

## 1. Fundamentals

An access token is the credential a client presents to an API on each request. It is typically a signed token with a short lifetime, such as 15 minutes. The server verifies its signature and claims and then processes the request. Because the lifetime is short, a stolen access token is useful only briefly.

A refresh token is a longer-lived credential used only to obtain a new access token. It is not sent on ordinary API requests. The client calls a dedicated token endpoint, presents the refresh token, and receives a new access token and often a new refresh token. Because the refresh token is used rarely, it can be stored more carefully and monitored more strictly.

The split solves a tension. Short access tokens are good for security but would force the user to log in frequently. Long tokens are convenient but increase exposure. The refresh token provides a way to renew access without repeating the full login, while keeping the token that travels on every request short-lived.

Refresh tokens are usually stateful. The server stores a record for each refresh token with a user identifier, an expiry time, and a family or rotation identifier. When a refresh token is used, the server looks up the record. This gives a revocation point that a purely stateless access token lacks. [[Stateless-and-Stateful-Authentication]] compares the designs.

Rotation replaces a refresh token each time it is used. The old token is invalidated and a new one is issued. This limits the value of a stolen refresh token: once the legitimate client uses it, the attacker's copy stops working. Rotation also enables replay detection, because a used token that appears again suggests theft. [[Token-Revocation-and-Rotation]] develops the mechanism.

Access tokens are commonly JSON Web Tokens, described in [[JWT-Structure]]. Refresh tokens can be opaque random strings, described in [[Opaque-Tokens-and-Introspection]], because the server looks them up rather than verifying them. Opaque refresh tokens avoid exposing claims to the client.

Storage differs by client type. A browser application may keep an access token in memory and a refresh token in a secure cookie. A native application uses platform secure storage. A server-to-server client keeps tokens in a secret manager. [[Token-Theft-and-Storage]] covers the options.

A helpful analogy is a day pass and a season ticket. The day pass is shown at every gate and expires at closing time. The season ticket is kept safe and exchanged for a new day pass each morning. Losing a day pass costs one day; losing the season ticket is more serious, so it is protected and can be cancelled.

## 2. Architecture and Technical Internals

The following diagram shows the refresh flow.

```mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  participant T as Token endpoint
  C->>A: Request with access token
  A-->>C: 401 when token expired
  C->>T: Present refresh token
  T->>T: Look up and rotate refresh record
  T-->>C: New access token and new refresh token
  C->>A: Retry with new access token
```

The client receives a 401 when the access token expires. It calls the token endpoint with the refresh token. The server looks up the record, rotates it, and returns new tokens. The client retries the original request.

Access token verification is stateless. The server checks the signature, expiry, issuer, audience, and any required claims. [[JWT-Verification]] lists the checks. The lifetime is short, typically 5 to 15 minutes. A shorter lifetime reduces theft value but increases refresh traffic.

Refresh token verification is stateful. The server hashes the presented token, looks up the record, checks expiry and revocation status, and identifies the user. Because it is a lookup, the token can be an opaque random string. The record stores a hash, not the token, so a database leak does not expose usable values.

Rotation records form a family. Each refresh token belongs to a family with an identifier. When a token is rotated, the new token inherits the family. If a token from a family is reused after rotation, the server treats it as a replay and revokes the entire family. This is a strong theft signal.

The token endpoint must be protected. It accepts a credential that grants new access, so it needs rate limiting and careful validation. Apply limits by client identifier and by source. Log every refresh event with a hashed token value. Reject a refresh token presented with a different client identifier than the one it was issued to, when the client type supports that binding.

Token response format usually follows OAuth 2.0 conventions, with fields such as `access_token`, `refresh_token`, `token_type`, and `expires_in`. Even when the application is not using OAuth, this shape is familiar to client libraries. [[OAuth-2.0-Architecture]] covers the standard flow.

Client handling matters. The client should refresh before the access token expires to avoid a failed request, using the `expires_in` value. It must handle a failed refresh by returning to login. It should never log token values. A single-flight mechanism prevents several concurrent requests from all trying to refresh at once.

> [!important]+ Refresh tokens are more sensitive
>
> An access token expires quickly. A refresh token can create many access tokens. Store it with stronger protection, restrict its use to one endpoint, and rotate it on every use.

## 3. Security Analysis

Access token theft has limited impact because of the short lifetime. The attacker can use it until expiry. Short lifetimes, TLS, and careful storage reduce the window. Rotation of access tokens is possible but adds complexity because the token is stateless.

Refresh token theft is more serious. The attacker can mint new access tokens repeatedly. Rotation and replay detection limit the damage. If the legitimate client uses the token first, the attacker's copy is invalidated. If the attacker uses it first, the legitimate client's next refresh triggers replay detection and the family is revoked.

Replay detection needs care. A legitimate client may retry a refresh after a network failure, causing the old token to appear twice. Distinguishing this from theft requires a small grace window or a retry token. Document the behavior and test it. A strict implementation that revokes on any reuse may log out legitimate users.

Refresh endpoint abuse is a concern. An attacker with a stolen refresh token can generate many access tokens. Rate-limit the endpoint and alert on unusual volume. Bind the token to a client identifier where possible.

Storage at rest matters. A refresh token in browser local storage is exposed to script. A `Secure`, `HttpOnly`, `SameSite` cookie is better for browser clients, though it brings CSRF considerations on the refresh endpoint. Native applications should use platform secure storage. [[Token-Theft-and-Storage]] compares the options.

Revocation is easier with refresh tokens. Deleting the refresh record stops future access tokens. Existing access tokens remain valid until expiry unless a deny list or version check is used. Short access token lifetimes keep this window small. This is the core reason for the split.

Token fixation is possible if a server accepts a client-supplied refresh token without validating it. Always look up the token in the server store and derive the user from that record. Never trust a client-supplied user identifier alongside the token.

The table below compares the two token types.

| Property | Access token | Refresh token |
|---|---|---|
| Lifetime | 5 to 15 minutes | Days or until revoked |
| Sent on requests | Every request | Only to token endpoint |
| Verification | Signature and claims | Server lookup |
| Storage | Often in memory | Secure cookie or keychain |
| Revocation | Needs deny list or short life | Delete record |
| Theft impact | Short window | Can mint new tokens |

Detection includes logging every refresh with a hashed token, the client identifier, and the source. Alert on a refresh token used from a new location, on rapid repeated refreshes, and on a replay event. A replay event should trigger an immediate alert.

Impact analysis is clear. A stolen refresh token can lead to prolonged account access if rotation and replay detection are absent. A stolen access token has a small window. The design deliberately concentrates risk in the token that is easier to protect.

Limitations matter. The split does not fix a broken verifier. It does not protect tokens sent over plain HTTP. It does not stop phishing that returns both tokens. Layer it with TLS, secure storage, and monitoring.

## 4. Practical Implementation

Examples use localhost and dummy data.

### Django

Django REST Framework with a simple JWT package supports both tokens.

```python
# settings.py — local lab configuration
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication"
    ]
}
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": {"minutes": 10},
    "REFRESH_TOKEN_LIFETIME": {"days": 1},
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
}
```

These settings give short access tokens and rotating refresh tokens. Blacklisting after rotation stops reuse. Dependencies are installed with `pip install djangorestframework-simplejwt`. Expected behavior is that each refresh returns a new refresh token and the old one is rejected. A common error is enabling rotation without blacklisting, which allows reuse. Verify locally with `curl` against a local token endpoint.

The vulnerable pattern accepts long access tokens:

```python
# VULNERABLE — do not use
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": {"days": 30},
    "ROTATE_REFRESH_TOKENS": False,
}
```

A stolen token remains useful for a month and refresh tokens never rotate. The secure configuration above replaces it.

### Express.js

A JWT library handles access tokens, while a Redis record handles refresh tokens.

```javascript
// tokens.js — local lab example
const jwt = require("jsonwebtoken");
const crypto = require("crypto");

const ACCESS_SECRET = process.env.ACCESS_SECRET;
const REFRESH_SECRET = process.env.REFRESH_SECRET;

function issueAccess(userId) {
  return jwt.sign({ sub: String(userId) }, ACCESS_SECRET, {
    algorithm: "HS256",
    expiresIn: "10m",
    issuer: "lab-app"
  });
}

function newRefreshToken() {
  return crypto.randomBytes(32).toString("hex");
}
```

The access token is short-lived and signed. The refresh token is an opaque random string. Dependencies are installed with `npm install jsonwebtoken`. Expected output is a JWT and a 64-character string. A common error is using the same secret for both token types. Verify locally by decoding the access token prefix.

The refresh endpoint rotates the token:

```javascript
// refresh.js — local lab example
app.post("/refresh", async (req, res) => {
  const token = req.body.refreshToken;
  if (!token) return res.status(401).json({ detail: "Invalid token" });
  const digest = hashToken(token);
  const record = await findRefreshRecord(digest);
  if (!record || record.revoked || record.expiresAt < Date.now()) {
    return res.status(401).json({ detail: "Invalid token" });
  }
  const replacement = newRefreshToken();
  await rotateRefreshRecord(record.id, hashToken(replacement));
  res.json({
    access_token: issueAccess(record.userId),
    refresh_token: replacement
  });
});
```

The endpoint looks up the hashed token, checks state, and rotates. Dependencies are the application data layer. Expected output is a pair of new tokens. A common error is skipping the rotation write, which leaves the old token valid. Verify locally with two sequential refresh calls and confirm the first token cannot be reused.

The vulnerable pattern trusts a client-supplied user identifier:

```javascript
// VULNERABLE — do not use
res.json({ access_token: issueAccess(req.body.userId) });
```

This lets anyone request a token for any user. The secure flow above replaces it.

## 5. Advanced Topics

Token families strengthen replay detection. Each refresh token carries a family identifier in its server record. When reuse is detected, revoke every token in the family. This stops an attacker who obtained several tokens from one device. Track families as an index in the store.

Sender-constrained tokens bind a token to a client. Mutual TLS or Demonstration of Proof-of-Possession (DPoP) are standards for this. A stolen token cannot be used without the corresponding key. These designs reduce token theft value but add client complexity. OAuth 2.0 security guidance discusses them.

Device binding is a simpler variant. The refresh record stores a device identifier derived at issuance. A refresh from a different device is rejected or requires step-up. This reduces theft value but can break legitimate device changes.

Refresh token rotation requires concurrency handling. Two parallel refreshes with the same token can both succeed if the store lacks atomic updates. Use a conditional update that only rotates if the current token still matches. A small grace window with a recorded replacement token can handle legitimate retries.

Key rotation for access tokens needs overlap. Publish the new verification key while accepting the old one until old tokens expire. Include a key identifier in the token header. [[JWKS]] covers distribution.

Compliance frameworks may require specific lifetimes and revocation. Document the chosen values and show tests. Short access token lifetimes help satisfy revocation requirements without complex deny lists.

Research on token design continues. Proof-of-possession tokens are gaining support because they address bearer theft directly. Until client support is widespread, short lifetimes and rotation remain the practical defense.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify token endpoints with local requests. Secrets shown are placeholders for a lab only.

## Design Decisions and Trade-offs

The first decision is access token lifetime. A short lifetime reduces theft value and the window after revocation. It increases refresh traffic and the load on the token endpoint. Ten minutes is a common balance. Choose based on how quickly you must cut off access.

The second decision is refresh token lifetime. A long lifetime improves usability but increases the value of theft. A common pattern is days with rotation on every use. An inactivity expiry on the refresh record adds another limit.

The third decision is rotation. Rotating on every use gives strong replay detection. It requires careful handling of concurrent refreshes and network retries. Not rotating simplifies the client but leaves a stolen token valid until expiry. Prefer rotation with a well-tested implementation.

The fourth decision is token type. A JWT access token is self-contained and fast to verify. An opaque refresh token hides claims and supports lookup-based revocation. Mixing types is normal. Do not put sensitive claims in an access token, because the client can decode it.

The fifth decision is storage. An access token in memory is ideal for browsers but disappears on reload. A refresh token in a secure cookie is better than local storage. Native applications use platform keychains. Choose the safest option each client supports.

The final decision is replay response. Revoking the whole family on reuse is strong but can log out a legitimate user after a network retry. A grace window reduces false positives. Document the behavior and test it with a simulated retry.

## Practical Rules

- Keep access tokens short-lived, around 10 minutes.
- Make refresh tokens long-lived but rotate them on every use.
- Store refresh tokens as hashes in a server record.
- Restrict refresh tokens to a dedicated endpoint.
- Bind refresh tokens to a client identifier where possible.
- Revoke the token family on detected replay.
- Rate-limit and log every refresh.
- Never log raw token values.

A final rule is to test the full refresh lifecycle. Obtain tokens, refresh, confirm the old refresh token fails, and confirm the new access token works. Then simulate reuse of the old token and verify the family is revoked. This suite catches the most common refresh flaws.

## Client Handling in Detail

The client is an active part of this design. A poor client can weaken a good server implementation. The most important rule is to refresh before expiry rather than after a failed request. The token response includes `expires_in`, so the client can schedule renewal with a small margin. Refreshing early avoids a race where the token expires between the decision and the request.

Concurrent requests create a common bug. Several parts of an application may notice an expired token at the same time and each send a refresh. With rotation, the first succeeds and the others present a used token, which may trigger replay detection. Use a single-flight mechanism so only one refresh runs at a time. Other requests wait for its result. This is a client-side concern that directly affects server-side security signals.

Failed refresh must lead to a clean logout. If the server rejects the refresh token because it was revoked or replayed, the client should discard all stored tokens and return to login. Retrying with the same token will not help and may accelerate revocation. Show a clear message to the user and preserve any work in progress where possible.

Storage in a browser deserves careful thought. An access token in memory is never written to disk, but it disappears on reload. A refresh token in a `Secure`, `HttpOnly`, `SameSite` cookie survives reloads and is hidden from script. The refresh endpoint then carries the cookie automatically, so it needs CSRF protection. A common pattern is to require a custom header or a CSRF token on that endpoint.

Native clients have different tools. Platform keychains provide encrypted storage with access control. Use them for refresh tokens. Do not store tokens in a plain configuration file or a world-readable preference store. A rooted device changes the threat model, but keychains still raise the cost.

Server-to-server clients should keep refresh tokens in a secret manager. They rarely need refresh because they can obtain a new token with client credentials, but when refresh is used, the token is a long-lived credential. Rotate it on a schedule and restrict which service identity can read it.

## Summary

Access tokens are short-lived and used on every request. Refresh tokens are long-lived, stateful, and used only to obtain new access tokens. Rotation and replay detection limit theft. The next note covers [[Bearer-Tokens]].

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, 2012. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Simple JWT Documentation](https://django-rest-framework-simplejwt.readthedocs.io/) — django-rest-framework-simplejwt project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
