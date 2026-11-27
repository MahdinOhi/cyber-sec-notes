---
title: Token and Session Services
module: Identity and Access Management
category: IAM Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - iam-architecture
  - tokens
  - sessions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc6749
  - https://www.rfc-editor.org/rfc/rfc9700
---

# Token and Session Services

> [!info]+ Key idea
>
> Token services issue, validate, refresh, and revoke tokens. Session services manage the state that keeps a user signed in. Both are critical because a stolen token or session can grant access without repeating authentication.

## Introduction

After authentication succeeds, a system must remember the result. It does this with tokens and sessions. A token is a signed artifact that carries information about the authentication or authorization. A session is server-side or client-side state that tracks a signed-in user across requests.

This note explains the services that manage these artifacts, the main token types, and the security rules that govern them. Related notes include [[12-Authentication-and-Authorization-Services]], [[10-Identity-Providers-and-Service-Providers]], and [[36-Continuous-and-Context-Aware-Access]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and local test providers. Never place real tokens, secrets, or session identifiers in notes or scripts.

## Token Services

A token service performs several functions.

- Issue tokens after a successful flow.
- Sign tokens with a protected key.
- Publish metadata and signing keys so relying parties can validate tokens.
- Refresh tokens using a refresh grant.
- Revoke tokens when access is withdrawn.
- Track token lifetime and audience.

### Token Types

- An access token authorizes access to a protected resource. OAuth 2.0 defines bearer tokens in RFC 6750.
- A refresh token obtains a new access token without repeating user interaction.
- An ID token in OpenID Connect proves authentication and carries claims about the user.
- A SAML assertion carries authentication and attribute statements.

An ID token proves authentication. An access token authorizes API access. These roles must not be confused.

### Opaque and Structured Tokens

An opaque token is a random string whose meaning is known only to the issuer. A resource server validates it by calling an introspection endpoint. A structured token, such as a JSON Web Token defined in RFC 7519, carries claims and is signed. A resource server can validate a structured token locally using published keys.

Both designs are valid. Structured tokens scale well but are hard to revoke instantly. Opaque tokens are easy to revoke but require a network call. Tradeoffs are covered in the OAuth 2.0 module.

## Session Services

A session is the state that represents a signed-in user across requests.

### Server-Side Sessions

The server stores session data and the browser holds an identifier in a cookie. The server can revoke a session by deleting its record. Server-side sessions give strong control but require shared storage in a distributed application.

### Client-Side Sessions

The client holds the state, often in a signed cookie. The server verifies the signature on each request. Client-side sessions scale easily but revocation is harder because the state lives with the client.

### Session Security

- Generate identifiers with a cryptographically secure random source.
- Mark cookies as HTTP-only so scripts cannot read them.
- Mark cookies as Secure so they travel only over HTTPS.
- Use SameSite attributes to reduce cross-site request forgery risk.
- Rotate the session identifier at authentication and privilege change.
- Expire idle and absolute sessions.
- Revoke sessions on logout and on account suspension.

## A Mermaid Diagram of Token and Session Lifecycle

The diagram shows the lifecycle from issue to revocation.

```mermaid
flowchart TD
    A["Authentication succeeds"] --> B["Issue token and create session"]
    B --> C["Client stores session identifier"]
    C --> D["Client presents token on requests"]
    D --> V["Resource validates signature issuer audience and time"]
    V --> R["Access granted or denied"]
    R --> E["Token expires"]
    E --> F["Use refresh token if allowed"]
    F --> B
    R --> G["Revocation on logout or compromise"]
    G --> H["Session and token invalidated"]
```

Tokens are issued after authentication, presented on requests, validated, and eventually expire or are revoked. Refresh allows a new token without repeating authentication. Revocation ends access immediately when needed.

## Security Rules from RFC 9700

RFC 9700 is the current OAuth 2.0 Security Best Current Practice, published in January 2025. Important rules include the following.

- The implicit grant should not be used.
- The Resource Owner Password Credentials grant must not be used.
- Redirect uniform resource identifiers must use exact string matching.
- Public clients must use Proof Key for Code Exchange, abbreviated PKCE.
- PKCE is recommended for confidential clients.
- Refresh tokens for public clients must be sender-constrained or rotated.
- The S256 method is the only PKCE method that does not expose the verifier.
- Authorization servers must support PKCE and must mitigate PKCE downgrade.

Proof Key for Code Exchange is defined in RFC 7636. Bearer tokens are defined in RFC 6750. Demonstrating Proof of Possession is defined in RFC 9449. Mutual TLS-bound tokens are defined in RFC 8705.

> [!important]+ Validation is mandatory
>
> A token must be validated cryptographically and checked against issuer, audience, and time before use. Decoding a token is not validation.

## Security Analysis

### Assets

Assets include signing keys, tokens, refresh tokens, session identifiers, and session stores.

### Threats

- Token theft and replay.
- Session hijacking through stolen cookies.
- Cross-site request forgery.
- Refresh token abuse.
- Algorithm confusion that tricks a validator.
- Token leakage into logs.

### Trust Boundaries

The boundary between the token service and the resource server is a trust boundary. The resource server must validate tokens independently. It should not rely on a decoded payload alone.

### Mitigations

- Use short token lifetimes.
- Use sender-constrained tokens where practical.
- Rotate refresh tokens and detect reuse.
- Protect cookies with HTTP-only, Secure, and SameSite attributes.
- Validate all required claims.
- Never log tokens or session identifiers.

### Residual Risk

A bearer token is like cash. Anyone who holds it can use it until it expires. Sender constraining reduces but does not eliminate this risk.

## Practical Example: Checking Token Expiry in Python

This example checks the expiration claim of a synthetic token payload.

### Purpose

To illustrate one required validation check. It does not implement cryptography.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages. Use a maintained library for real validation.

### Code

```python
import time

# Synthetic claims. Signature validation is handled by a maintained library in production.
claims = {"exp": int(time.time()) + 300, "aud": "app-1"}

def expired(claims: dict, leeway: int = 0) -> bool:
    exp = claims.get("exp")
    if not isinstance(exp, (int, float)):
        return True
    return int(time.time()) > exp + leeway

print(expired(claims))
```

### Explanation

The function checks that the expiration claim exists and is in the future. A missing or malformed claim is treated as expired, which is the safe choice. A small leeway can account for clock skew.

### Execution and Expected Output Format

Run with `python token.py`. Illustrative output:

```text
False
```

### Error Handling

Treat validation errors as a denial. Never fall back to accepting a token when a check fails.

### Security Considerations

Do not implement signature verification from scratch. Do not trust `iss`, `aud`, or `exp` without verifying the signature.

### Limitations

This example checks only expiration. Full validation also checks signature, issuer, audience, and nonce where applicable.

### Testing

Assert that a past expiration returns true and a missing expiration returns true.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Treating a decoded token as validated.
- Using long-lived bearer tokens without rotation.
- Logging tokens during debugging.
- Accepting unsigned tokens.
- Skipping session identifier rotation at login.

## Summary

Token services issue, validate, refresh, and revoke tokens. Session services maintain signed-in state. Both are high-value targets because they let an attacker bypass authentication. RFC 9700 gives current rules for OAuth 2.0 token flows. Strong validation, short lifetimes, rotation, and careful cookie handling keep these services safe.

## References

- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
