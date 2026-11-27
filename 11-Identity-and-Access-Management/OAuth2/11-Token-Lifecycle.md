---
title: Token Lifecycle
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - token-lifecycle
  - expiry
  - revocation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 7009
---

# Token Lifecycle

> [!info]+ Key idea
>
> A token is issued, used, renewed, expired, and eventually revoked or discarded. Each state has a security consequence. Short access token lifetimes and controlled refresh token handling keep the useful window small.

> [!important]+ Refresh tokens need a stricter lifecycle
>
> RFC 9700 requires refresh tokens issued to public clients to be sender-constrained or rotated. A refresh token that lives forever without rotation gives an attacker a durable credential.

## Introduction

A token is not simply created and used. It moves through states over time. Understanding those states helps developers choose lifetimes, design revocation, and reason about incidents.

The lifecycle of an access token is short. It is issued after a grant, used for API calls, and expires. It may be revoked early. The lifecycle of a refresh token is longer. It is issued, used to mint access tokens, possibly rotated, and finally expired or revoked.

This note describes both lifecycles, the state transitions, and the operational controls around them. [[03-Access-Token-and-Refresh-Token]] introduces the two token types. [[18-Refresh-Token-Grant]] shows the renewal grant. [[24-Refresh-Token-Rotation]] covers rotation.

## Token states

An access token can be in the following states.

- Issued but not yet used. The token is valid and waiting for the client.
- Active. The token is being presented to a resource server.
- Renewed. A new access token has been issued, and the old one may still be valid until expiry.
- Expired. The token is no longer accepted, even if its signature is valid.
- Revoked. The authorization server has explicitly disabled it.
- Discarded. The client no longer stores it.

A refresh token has a similar set of states with an extra one. A refresh token can be rotated, which means it has been exchanged for a replacement and the old value is no longer valid.

## Lifecycle diagram

The diagram below shows the states of an access token. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  I["Token issued after grant"] -->|"client stores it"| A["Active token"]
  A -->|"presented to API"| U["Token used successfully"]
  U -->|"still within lifetime"| A
  A -->|"refresh occurs"| N["New token issued"]
  A -->|"expiry reached"| E["Expired token"]
  A -->|"explicit revocation"| R["Revoked token"]
  N -->|"old token remains briefly valid"| E
  E -->|"client discards value"| D["Discarded"]
  R -->|"client discards value"| D
```

Read the diagram carefully. Refresh does not immediately invalidate the old access token in most designs. The new token is issued while the old one remains valid until its expiry. This is why access token lifetimes should be short. Revocation is the only way to end an access token early.

## Issuance

Issuance happens at the token endpoint after a grant succeeds. The authorization server decides the subject, audience, scopes, issuer, and lifetime. These decisions shape the rest of the lifecycle.

A token issued with a broad audience can be replayed at other APIs. A token issued with excessive scopes grants more than the task needs. A token issued with a long lifetime remains useful to an attacker for a long time. The issuance decision is the best place to control risk.

The server returns `expires_in` so the client knows when to refresh. The client should schedule renewal before expiry rather than after a failed API call.

## Active use

During active use the token travels from client to resource server on each request. RFC 6750 recommends the Authorization header. TLS protects it in transit.

The resource server validates the token on every request. It does not keep a trusted copy from the first call. A token that was revoked after the first call must fail on the next one.

Clients should not place tokens in URLs, logs, or analytics events. Each copy is another place an attacker can find it.

## Renewal

Renewal replaces an expiring access token with a fresh one. The refresh grant is described in [[18-Refresh-Token-Grant]]. The client sends the refresh token to the token endpoint. The authorization server checks that the token belongs to the client and has not been used.

Renewal is a good moment to re-evaluate policy. The authorization server can check whether consent is still active, whether the user account is still enabled, and whether the client is still registered. If any check fails, it returns `invalid_grant` and access ends.

Renewal must not expand scope. RFC 6749 forbids adding scopes that were not originally granted. A client that needs more permission must start a new authorization request.

## Rotation

Rotation replaces the refresh token each time it is used. The old value becomes invalid. The client must store the replacement immediately.

RFC 9700 requires rotation or sender constraining for public clients. Rotation is widely used because it works without special cryptographic support. Its strength comes from reuse detection. If an attacker uses a stolen token first, the legitimate client later presents the old value and the server detects reuse. The server then revokes the related tokens.

Rotation has an operational cost. A client that crashes between receiving the new token and storing it may lose its session. Implementations should write the new value before discarding the old one and should handle network retries carefully.

## Expiry

Expiry is determined by the `exp` claim or by the server's record for an opaque token. A resource server rejects an expired token. Clock skew between the authorization server and resource server can cause early or late rejection. Use network time synchronization.

Short expiry limits the value of a stolen token. A sensitive API may use five minutes. A low-risk API may use an hour. The right value balances security against refresh traffic.

Expiry is not revocation. An expired token cannot be used, but it may still be present in logs or storage. Clients should discard expired values.

## Revocation

RFC 7009 defines a revocation endpoint. A client can tell the authorization server that a token is no longer needed. This happens on sign-out or when a device is removed.

For opaque tokens, revocation marks the server-side record inactive. Introspection immediately reports the token as inactive. For signed tokens, the resource server does not contact the authorization server on each call. Revocation therefore requires either a short lifetime or a revocation list that the resource server consults.

Consent revocation is different. Removing a grant stops future issuance. Existing access tokens may remain valid until expiry. [[13-Consent-Management]] covers consent operations.

## Lifecycle policy table

| Token class | Typical lifetime | Rotation | Sender constraint |
|---|---|---|---|
| Access token for sensitive API | 5 to 15 minutes | Not applicable | Recommended |
| Access token for low-risk API | Up to 1 hour | Not applicable | Optional |
| Refresh token, public client | Days to weeks | Required or sender-constrained | Required if not rotated |
| Refresh token, confidential client | Weeks to months | Recommended | Preferred |
| Device code | Minutes | Not applicable | Bound to device code |
| Authorization code | One to ten minutes | Single use | PKCE bound |

The values are typical choices, not protocol constants. An organization should set them from its own risk assessment.

## Practical example: token state checker

The example below classifies a token from its claims. It is a small lab utility.

```python
import time

def classify_token(claims, now=None):
    now = now if now is not None else int(time.time())
    if claims.get("revoked"):
        return "revoked"
    exp = claims.get("exp")
    if exp is None:
        return "missing-expiry"
    if now >= exp:
        return "expired"
    if now < claims.get("nbf", now):
        return "not-yet-valid"
    return "active"
```

Purpose: demonstrate how a resource server can classify token state from verified claims.

Prerequisites: Python 3. The caller must have already verified the token signature.

Dependencies: none beyond the Python standard library.

Explanation: the function checks a revocation marker, then expiry, then the optional `nbf` claim. It returns a short state string. The caller should use this only after cryptographic validation.

Expected output format: one of the state strings listed in the function.

Error handling: a missing `exp` is treated as an error state rather than as an infinite lifetime.

Security considerations: a `revoked` claim inside the token is not a reliable revocation mechanism unless the resource server checks a current list. Do not trust a self-declared revocation flag from an attacker-crafted token.

Limitations: the example ignores audience and scope. It was not executed while writing this note, so no output is claimed.

## Monitoring the lifecycle

A deployment should monitor token events. Useful signals include issuance rate, refresh rate, failed refresh rate, revocation events, and rotation reuse detection.

A sudden rise in refresh failures may mean a client stored an old token after rotation. A burst of revocations may mean a credential leak was discovered. A rise in issuance with a stable user count may mean an automated client is looping.

Logs should contain a request identifier, client identifier, event type, and outcome. They must not contain token values. [[16-Audit-and-Monitoring-Systems]] describes monitoring architecture in the identity domain.

## The refresh token lifecycle in detail

A refresh token begins life at the token endpoint after a user-delegated grant. The authorization server associates it with a client, a user, a scope set, and an audience. It stores either the token itself or a reference to it.

During its active life the token is presented only at the token endpoint. Each successful use produces a new access token. With rotation, it also produces a replacement refresh token. The old value is invalidated at that moment.

The end of life can come from expiry, revocation, reuse detection, or client withdrawal. Reuse detection is special. When an old rotated token is presented again, the server treats it as evidence of compromise and revokes the family. This behaviour is required for a robust rotation design under RFC 9700.

A refresh token should never be accepted from a browser redirect or an API request. Its only destination is the token endpoint over TLS.

## Timing and clock skew

Token lifetimes depend on time. The authorization server stamps the token. The resource server checks it. If the two systems disagree about the current time, valid tokens may be rejected or expired tokens accepted.

A small tolerance is common. A verifier may accept a token whose expiry is slightly in the past. The tolerance should be seconds, not minutes. A large tolerance weakens expiry.

Clock skew also affects authorization codes. A code with a one-minute lifetime can be rejected by a resource server whose clock is ahead. Synchronize all participants with a reliable time source. In a lab, verify that the host and container clocks agree before testing short lifetimes.

## Revocation mechanics

Revocation behaves differently for opaque and signed tokens. An opaque token is resolved at the authorization server. Removing its record makes introspection report it inactive on the next call. The effect is immediate.

A signed token is self-contained. The resource server does not call the authorization server. To revoke it early, the deployment must add a check. Options include a short lifetime, a revocation list fetched by the resource server, or a per-token version number checked against user state.

Consent withdrawal and token revocation are different operations. Withdrawing consent stops new issuance. It does not automatically invalidate tokens already in circulation. A deployment should revoke refresh tokens at the same time and keep access token lifetimes short.

## Incident response and lifecycle

When a client is compromised, the responder needs to end all tokens associated with it. The first action is to disable the client registration. That stops new issuance. The second is to revoke refresh tokens. The third is to rely on short access token lifetimes for the remainder.

If the authorization server supports a revocation list, the responder can push the affected token identifiers. A resource server that consults the list will reject them. Without such a mechanism, waiting for expiry is the only option.

Logs are essential. A responder needs to know which client received tokens, when, with what scopes, and for which users. The logs must not contain token values. A request identifier links events across roles.

## Testing lifecycle controls

A lab should verify the following behaviours with synthetic tokens.

- An access token is accepted before expiry and rejected after.
- A refresh token produces a new access token.
- With rotation, the old refresh token is rejected after use.
- Reuse of an old refresh token revokes the family.
- Revocation stops introspection from reporting an opaque token as active.
- Withdrawing consent stops refresh but may not stop an existing access token.

Each test uses a local authorization server and synthetic identities. Never run these tests against a real provider without written permission.

## Review questions

1. What happens to an access token when a refresh occurs?
2. Why is reuse detection valuable with rotation?
3. How does revocation differ between opaque and signed tokens?
4. What role does clock synchronization play in token expiry?
5. What are the first three actions after a client compromise?

## Common mistakes

A common mistake is issuing access tokens with very long lifetimes because refresh seems complicated. Another is ignoring rotation reuse events. A third is treating consent revocation as immediate for all existing tokens.

A fourth mistake is discarding the old refresh token before the replacement is safely stored. A fifth is using local time without synchronization on the resource server.

## Synthetic case study: a two-token session

A synthetic employee named Ada uses a reporting application. The authorization server issues an access token valid for ten minutes and a refresh token valid for fourteen days with rotation.

Ada opens the application at nine in the morning. The client exchanges an authorization code and stores both tokens. At nine-oh-eight it refreshes before the access token expires. The authorization server issues a new access token and a new refresh token. The client stores the replacement first.

At noon Ada closes the laptop. The refresh token remains in platform secure storage. When she returns two days later, the client presents the refresh token. It has not been used by anyone else, so the server accepts it and issues fresh tokens. Ada never signs in again.

A week later an attacker obtains a copy of an older refresh token from a device backup. The attacker uses it. The authorization server recognizes that the token was already rotated and revokes the family. When Ada's client next refreshes, it receives `invalid_grant` and starts a new authorization request. Ada notices a new sign-in prompt but continues working.

The case shows how short access token lifetimes and rotation cooperate. The attacker gains a few minutes at most, and the family is disabled automatically.

## Security analysis with STRIDE

Spoofing. An attacker who steals a refresh token may impersonate the client. Rotation and sender constraining address this.

Tampering. An attacker may try to extend an access token's lifetime by changing its claims. Signature verification prevents this.

Repudiation. Log issuance, refresh, revocation, and reuse events with a request identifier. Do not log token values.

Information disclosure. A token left in logs or browser storage is a disclosure. Use short lifetimes and safe storage.

Denial of service. An attacker may replay old tokens to trigger revocations. Rate limit the token endpoint and alert on repeated reuse.

Elevation of privilege. An attacker may try to add scopes during refresh. Reject any scope not originally granted.

## Operational runbook

Set lifetimes per client class and review them quarterly. Keep access tokens short enough that revocation is effective within the risk tolerance.

Enable rotation for every public client. Document where the replacement token is stored.

Monitor reuse detection events as incidents. A single event may mean an accidental retry, but a pattern indicates compromise.

Define a revocation procedure for a compromised client. Disable registration, revoke refresh tokens, and rely on access token expiry for the remainder.

## Review questions

1. Why does the client refresh before expiry?
2. How does rotation limit the damage from a stolen token?
3. Which STRIDE category covers scope expansion on refresh?
4. What should a responder do after a reuse detection event?
5. Why should lifetimes be reviewed quarterly?

## Policy choices by client class

A browser public client should use short access tokens and rotated refresh tokens. The refresh token should be stored only as long as the user remains active. A mobile application can use platform secure storage and a longer refresh lifetime.

A confidential web application can use a client secret and sender-constrained tokens. Its refresh token may live longer because the server-side store is more controlled.

A machine client using client credentials does not normally receive a refresh token. It requests a new access token when needed. Its lifetime should match the work interval.

An administrative tool should have the shortest lifetimes of all. A ten-minute access token and a refresh token that requires re-authentication after a short idle period are appropriate.

## Recording lifecycle events

A lifecycle event record should contain a request identifier, client identifier, event type, outcome, and timestamp. Event types include issuance, refresh, rotation, reuse detection, revocation, and expiry observation. Token values must never appear.

A reviewer can reconstruct a session from these records without handling credentials. A correlation identifier shared between the authorization server and resource server makes the reconstruction possible across roles.

Retention should balance investigation needs against privacy. Lifecycle records reveal usage patterns. Apply the same data handling rules as other identity logs.

## Review questions

1. Which token policy suits a browser public client?
2. Why does a machine client not need a refresh token?
3. What lifetimes suit an administrative tool?
4. Which fields belong in a lifecycle event record?
5. Why must token values never appear in logs?

## Lifecycle of a device flow token

A device authorization flow produces an access token and often a refresh token. The device stores them in memory because it may have no secure persistent store. If the device restarts, the user may need to approve again.

The refresh token lifetime should match the expected device session. A conference-room display may stay signed in for weeks. A shared kiosk should use a much shorter lifetime and require approval each day.

A device that is lost or stolen should be revoked through the registration record. The responder disables the client and revokes its refresh tokens. Access tokens expire naturally.

## Common operational errors

A client that discards the old refresh token before storing the replacement loses its session. A client that retries a refresh after an ambiguous network failure may trigger reuse detection. A client that caches an access token without checking expiry sends expired tokens to the API.

An authorization server that issues long-lived access tokens makes revocation slow. An authorization server that never expires refresh tokens creates a durable target for attackers. Both are policy problems rather than protocol limitations.

## Lifecycle and session boundaries

An OAuth token lifecycle is not the same as an application session. A user may sign out of the client while the refresh token remains valid. A client that wants sign-out to end all access must revoke both the session and the tokens. [[33-OIDC-Session-Security]] covers session boundaries in the identity domain.

## Lifecycle checklist for deployments

A deployment should answer the following questions. What is the access token lifetime for each API? What is the refresh token lifetime for each client class? Is rotation enabled for public clients? Is sender constraining used where practical? How is consent withdrawal propagated? How are reuse events detected and alerted? How are tokens revoked during an incident? Where are lifecycle events logged without token values?

An organization that cannot answer these questions is operating without a token policy. The answers do not need to be complex. They need to be written down and enforced in configuration.

## The cost of poor lifecycle choices

A long-lived access token makes revocation slow. A long-lived refresh token without rotation gives an attacker a durable credential. A missing expiry check at the resource server allows indefinite use. A client that never discards old tokens leaves copies in memory and storage. Each choice is a small saving today and a larger risk tomorrow.

The lifecycle view makes these costs visible. A token is not valid forever. It has a begin, a useful middle, and an end. Good engineering makes the middle short and the end enforceable.

## Summary

Tokens move through issue, active use, renewal, expiry, revocation, and discard. Access tokens should be short-lived. Refresh tokens for public clients must be rotated or sender-constrained. Monitor lifecycle events without logging token values.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7009: OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 7662: OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
