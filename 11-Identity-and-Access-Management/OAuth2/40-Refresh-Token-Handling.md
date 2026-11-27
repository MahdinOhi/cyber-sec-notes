---
title: Refresh Token Handling
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - refresh-token
  - storage
  - rotation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Refresh Token Handling

> [!info]+ Key idea
>
> Refresh tokens are the longest-lived credentials in an OAuth client. Store them outside browser-readable storage, send them only to the token endpoint, persist replacement values immediately on rotation, and revoke them on logout.

## 1. Introduction

A refresh token lets a client obtain a new access token without involving the user. This is convenient and dangerous. A stolen refresh token can maintain access for days. RFC 9700 requires public clients to use refresh tokens that are sender-constrained or rotated. See [[24-Refresh-Token-Rotation]].

This note focuses on client-side handling: storage, refresh requests, rotation updates, error handling, and revocation.

## 2. Storage rules

- Server-side web application: store in an encrypted database record keyed by the user session.
- Browser-only application: keep in memory where possible; avoid `localStorage` for shared devices.
- Mobile application: use the platform keychain or keystore.
- Desktop application: use an OS credential store.
- Never place a refresh token in a URL, log, analytics event, or error message.

A refresh token is not a client secret, but it deserves similar protection. Limit access to the storage location and encrypt it at rest.

## 3. Refresh request

```http
POST /token HTTP/1.1
Host: as.example.test
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&refresh_token=t9F2sK0pR8vT4wQ1mZ7cN6aE3bD5hJ1xL0sK3uW8qA
&client_id=lab-web-client
&scope=read%3Aprofile
```

A confidential client also authenticates. A public client sends `client_id` and relies on PKCE-era binding or sender constraint. The `scope` parameter may narrow the grant; it must not broaden it.

## 4. Handling the response

```python
import os
import requests


def refresh(refresh_token: str) -> dict:
    response = requests.post(
        os.environ["OAUTH_TOKEN_ENDPOINT"],
        data={
            "grant_type": "refresh_token",
            "refresh_token": refresh_token,
            "client_id": os.environ["OAUTH_CLIENT_ID"],
        },
        auth=(
            os.environ["CLIENT_ID"],
            os.environ["CLIENT_SECRET"],
        ) if os.environ.get("CLIENT_SECRET") else None,
        timeout=10,
    )
    response.raise_for_status()
    tokens = response.json()
    if "refresh_token" not in tokens:
        raise RuntimeError("Server did not rotate refresh token")
    return tokens
```

Explanation: the helper requires a new refresh token, which makes rotation failures visible. In production, persist the replacement before discarding the old value. Dependencies: Python and requests. This is `NOT_TESTED` here.

## 5. Error handling

- `invalid_grant`: the token expired, was revoked, or was reused. Clear local state and re-authenticate.
- `invalid_client`: client authentication failed. Check credential configuration.
- Network failure: keep the existing token and retry with backoff. Do not discard a valid refresh token because of a transient failure.

A concurrency coordinator prevents two workers from presenting the same token. Use a lock per session or a single refresh service.

## 6. Background and requirements

RFC 6749 defined the refresh token grant in 2012 without requiring rotation or sender constraint. Over the following decade, refresh token theft became a common incident pattern because these tokens live for days.

RFC 9700 (BCP 240, January 2025) now requires that refresh tokens issued to public clients be sender-constrained or rotated. The document recommends bounded lifetimes and replay detection. A browser or mobile application is a public client even if it is important; it cannot keep a static secret.

> [!important]+ Client type matters
>
> Rotation or sender constraint is mandatory for public clients under current guidance. See [[30-RFC-9700-OAuth-Security-BCP]].

## 7. Worked example of refresh token theft

The following lab uses synthetic accounts and a local server.

Setup: a client stores a refresh token in browser `localStorage` with no rotation. An attacker reads it from a shared device.

Step 1: the attacker sends the token to the token endpoint and receives an access token. There is no server-side signal.

Step 2: the attacker refreshes repeatedly for days. Access continues.

Step 3: enable rotation. The attacker's first refresh invalidates the client's copy. When the user returns, the client presents the old token, the server detects reuse, and the family is revoked.

Step 4: move the refresh token into a platform keystore and enable DPoP. The attacker now lacks the key and cannot use the stolen token even once.

Record status codes and event categories only. Do not record token values.

## 8. Validation checklist

1. Are refresh tokens stored outside browser-readable storage?
2. Are public clients using rotation or sender constraint?
3. Does the client persist a replacement token immediately?
4. Is concurrent refresh coordinated?
5. Are refresh requests authenticated for confidential clients?
6. Are absolute and inactivity lifetimes configured?
7. Is logout revoking the refresh token?
8. Are reuse events logged and alerted?
9. Are tokens excluded from logs?
10. Is there a recovery path after family revocation?

A "no" on items 2 or 3 should block deployment.

## 9. Common mistakes and misconceptions

- Ignoring the replacement refresh token.
- Storing refresh tokens in `localStorage`.
- Using one refresh token across several devices.
- Clearing the token on a transient network error.
- Never revoking on logout.
- Treating a refresh token as an access token.

## 10. Summary

Store refresh tokens in protected storage, send them only to the token endpoint, persist replacements immediately, coordinate concurrent refreshes, and revoke on logout. Combine with rotation, sender constraint, and bounded lifetimes.

## 8. Rotation deep dive

Rotation makes each refresh token single use. The authorization server marks a token spent before issuing its replacement. Those two operations must be atomic; otherwise two concurrent requests could both see the token as unused. Use a database transaction with a compare-and-set on the token state.

A token family links all descendants of one original issuance. When reuse is detected in any member, revoke the entire family. This prevents an attacker who stole an early token from continuing to use a later token obtained by the legitimate client. Some deployments revoke only the presented token and require re-authentication; family revocation is stronger.

The client must persist the replacement immediately. A crash between receiving and storing the new token causes the client to present the old one later, which looks like theft. Write the replacement to durable storage before discarding the old value. A short grace window in which a just-spent token may be exchanged once more reduces false alarms, but it must be very short to preserve detection.

Concurrency is the practical difficulty. Several worker processes in one service may refresh the same token at the same time. Solutions include a lock per session, a single refresh coordinator service, or a lease mechanism. Without coordination, one worker succeeds and the others trigger reuse detection.

## 9. Multi-device sessions

A user may sign in on several devices. Each device should receive its own refresh token family. Revoking one device must not revoke the others. Store the family identifier with a device label so the user can see and revoke individual sessions.

Sharing one refresh token across devices is dangerous. If one device is compromised, the family is revoked and all devices lose access. It also makes concurrent refresh races much more likely. Issue a separate token for each sign-in.

Session history is useful for incident response. Record the family identifier, a device label, a coarse network location, and issue time. Do not record the token value. When reuse is detected, the affected family can be identified and the user notified.

## 10. Incident response

When a refresh token leak is reported, follow a consistent procedure. Revoke the affected family first. Then review logs for the token digest to establish where it was used. Check whether an access token was issued to an unexpected client or network. Rotate the client credential if the leak may include it.

Notify the user through a trusted channel and require re-authentication. Provide a clear explanation without exposing technical details. Record the timeline in the incident log with token digests, never token values.

After the incident, review why the token leaked. Common causes are browser storage on a shared machine, a token in an application log, or a secret in source control. Fix the root cause before closing the incident.

## 11. Compliance and audit considerations

An auditor will ask for evidence of rotation, lifetime policy, and revocation. Useful artefacts include server configuration showing rotation is enabled, a policy document with absolute and inactivity lifetimes, a log sample showing a reuse event and family revocation, and a test result showing logout revokes the token.

Record the RFC basis for each control. RFC 9700 (BCP 240, January 2025) requires rotation or sender constraint for public clients. RFC 6749 defines the grant. RFC 7009 defines revocation. See [[30-RFC-9700-OAuth-Security-BCP]].

Do not treat compliance as a one-time event. Add automated tests for rotation, reuse detection, and logout revocation so a future change cannot silently remove them.

## 12. Worked example of refresh token theft

The following lab uses synthetic accounts and a local server.

Setup: a client stores a refresh token in browser `localStorage` with no rotation. An attacker reads it from a shared device.

Step 1: the attacker sends the token to the token endpoint and receives an access token. There is no server-side signal.

Step 2: the attacker refreshes repeatedly for days. Access continues.

Step 3: enable rotation. The attacker's first refresh invalidates the client's copy. When the user returns, the client presents the old token, the server detects reuse, and the family is revoked.

Step 4: move the refresh token into a platform keystore and enable DPoP. The attacker now lacks the key and cannot use the stolen token even once.

Record status codes and event categories only. Do not record token values.

## 13. Validation checklist

1. Are refresh tokens stored outside browser-readable storage?
2. Are public clients using rotation or sender constraint?
3. Does the client persist a replacement token immediately?
4. Is concurrent refresh coordinated?
5. Are refresh requests authenticated for confidential clients?
6. Are absolute and inactivity lifetimes configured?
7. Is logout revoking the refresh token?
8. Are reuse events logged and alerted?
9. Are tokens excluded from logs?
10. Is there a recovery path after family revocation?

A "no" on items 2 or 3 should block deployment.

## 14. Testing refresh handling in a lab

- Obtain a refresh token and refresh successfully.
- Confirm that a replacement token is returned and stored.
- Replay the old token and expect family revocation.
- Attempt a refresh after the absolute lifetime and expect rejection.
- Attempt a refresh with a different client and expect rejection.
- Confirm that logout revokes the token.
- Confirm that logs contain no token values.

Record result categories only. These are `NOT_TESTED` procedures here.

## 15. Common mistakes and misconceptions

- Ignoring the replacement refresh token.
- Storing refresh tokens in `localStorage`.
- Using one refresh token across several devices.
- Clearing the token on a transient network error.
- Never revoking on logout.
- Treating a refresh token as an access token.

## 16. Summary

Store refresh tokens in protected storage, send them only to the token endpoint, persist replacements immediately, coordinate concurrent refreshes, and revoke on logout. Combine with rotation, sender constraint, and bounded lifetimes.

## 17. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Valid refresh | New access and refresh tokens | Baseline works |
| Old token after rotation | Family revoked | Rotation not enforced |
| Refresh after absolute lifetime | Rejected | Lifetime policy missing |
| Refresh with wrong client | Rejected | Client binding missing |
| Concurrent workers | One success | Coordination missing |
| Logout | Token revoked server-side | Logout incomplete |
| Token value in logs | Absent | Redaction missing |

Record result categories only. These are `NOT_TESTED` procedures here.

## 18. Case study: the lost replacement

A client refreshes successfully but ignores the new refresh token in the response. It keeps using the original. After the first rotation, every subsequent refresh triggers reuse detection and the family is revoked. The fix is to persist the replacement before discarding the old value and to add a test that confirms the stored token changed.

## 19. Case study: the worker race

Three worker processes in one service present the same refresh token at the same moment. One succeeds; the other two trigger reuse detection and revoke the family. The fix is a per-session lock or a single refresh coordinator. Add a concurrency test to the deployment pipeline.

## 20. Case study: the shared token across devices

A user signs in on a laptop and a phone. The application stores one refresh token in a shared account record. When one device refreshes, the other device's token becomes spent and the family is revoked on the next attempt. The fix is one token family per device, with a device label and individual revocation.

## 21. Operational playbook

Monitor reuse events by client and device. A low steady rate usually indicates client bugs in older app versions. A sudden spike suggests a credential leak. Correlate with network location and client version.

Keep a documented recovery path for a user whose family was revoked. End the session, require re-authentication, and explain the reason without exposing technical detail. Do not disable the user account; revoke only the affected tokens.

## 22. Summary

Store refresh tokens in protected storage, send them only to the token endpoint, persist replacements immediately, coordinate concurrent refreshes, and revoke on logout. Combine with rotation, sender constraint, and bounded lifetimes.

## 23. Threat model of refresh handling

Spoofing: an attacker presenting a stolen refresh token is detected by rotation or sender constraint. Tampering: a modified token value fails lookup. Repudiation: log refresh events with token digests, family identifiers, and coarse location. Information disclosure: a refresh token in browser storage or a log is a long-lived credential leak. Denial of service: an attacker replaying a spent token may revoke a legitimate family; rate limit and monitor. Elevation of privilege: a refresh request that broadens scope must be rejected by server policy.

Residual risk: rotation detects theft after the first use. Sender constraint prevents first use where the client can support it.

## 24. Decision record for lifetimes

Record the absolute lifetime, the inactivity timeout, the rotation policy, and the sender constraint choice in a reviewable document.

```yaml
absolute_lifetime_days: 30
inactivity_timeout_days: 7
rotation: required
sender_constraint: dpop_when_available
family_revocation_on_reuse: true
concurrency_strategy: per_session_lock
logout_revokes_server_side: true
```

Explanation: the values are a lab baseline, not a universal rule. Choose from the session risk. A longer lifetime increases theft value; a shorter one increases re-authentication frequency.

## 25. Migration to rotation

If a deployment currently uses non-rotating refresh tokens, enable rotation in three phases. First, update the server to accept its existing tokens and issue replacements on refresh. Second, update the client to persist the replacement immediately. Third, enable reuse detection and family revocation once all clients have deployed the change.

Enabling reuse detection before all clients persist replacements causes false revocations. Announce the change to client owners and monitor reuse events closely during the rollout.

## 26. Practice questions with answers

Question one: why must a client persist a replacement refresh token immediately? Answer: rotation makes the original spent. If the client keeps using it, the next refresh triggers reuse detection and revokes the family. Write the replacement to durable storage before discarding the old value.

Question two: what happens when two workers refresh the same token at once? Answer: one succeeds and the other may trigger reuse detection. Coordinate with a per-session lock or a single refresh coordinator.

Question three: should a client discard a refresh token on a network timeout? Answer: no. The token may still be valid. Keep it and retry with backoff. A transient failure is not evidence of theft.

Question four: why should each device have its own token family? Answer: sharing one token across devices makes concurrent refresh races likely and causes one device's rotation to invalidate the other. Separate families support individual session revocation.

## 27. Summary

Store refresh tokens in protected storage, send them only to the token endpoint, persist replacements immediately, coordinate concurrent refreshes, and revoke on logout. Combine with rotation, sender constraint, and bounded lifetimes.

## 28. Final review checklist

1. Store refresh tokens in server-side sessions, keychains, or encrypted stores.
2. Use rotation or sender constraint for every public client.
3. Persist replacement tokens immediately and atomically.
4. Coordinate concurrent refreshes within each client.
5. Authenticate confidential clients on every refresh request.
6. Configure absolute and inactivity lifetimes at the server.
7. Revoke refresh tokens on logout at the server.
8. Revoke the whole family when reuse is detected.
9. Log rotation and reuse events with token digests and family identifiers.
10. Exclude token values from logs, traces, and analytics.
11. Provide a re-authentication path after family revocation.
12. Test rotation, reuse detection, concurrency, and logout in a lab.

A failure on items 2, 3, or 7 should block deployment.

## 29. Summary

Store refresh tokens in protected storage, send them only to the token endpoint, persist replacements immediately, coordinate concurrent refreshes, and revoke on logout. Combine with rotation, sender constraint, and bounded lifetimes.

## 33. Additional case study: rotation rollout across client versions

A large client application has five releases in the field. Only the newest release persists a replacement refresh token. The team enables rotation at the server while older releases are still active. Older releases keep presenting the original token, which is now spent, and the family is revoked on the next attempt. Users are logged out repeatedly.

The correct sequence is to deploy a client release that persists replacements, wait until usage of older releases falls below a threshold, and only then enable rotation with reuse detection. During the transition, a grace window of a few seconds absorbs clients that received a replacement but wrote it slightly late. The team adds telemetry for clients that present a spent token; the metric by application version shows exactly which releases need attention. After all old releases are retired, the grace window is removed.

## 34. Additional case study: background worker

A background synchronisation job runs without user interaction. It holds an offline refresh token with a thirty-day absolute lifetime and refreshes every ten minutes. Rotation is enabled and the job persists each replacement to an encrypted store before using the access token.

One day the job crashes after receiving a replacement but before writing it. On restart it presents the old token, which is spent. Reuse detection revokes the family and the job loses access. The recovery path requires an administrator to re-authorise the job. The team adds a write-ahead record so the replacement is durable before the response is acknowledged. This is the same principle used by databases for transactions: make the durable write before acknowledging.

## 35. Additional case study: multi-device family

A user signs in on a laptop, a phone, and a tablet. The application issues one refresh token family per device, each with a device label shown in a session history view. When the phone is lost, the user revokes only that family. The other devices keep working.

Had the application used one shared token, the phone's rotation would have invalidated the laptop's copy and triggered a family revocation across all three devices. The per-device design costs a small amount of extra storage and gives a much better incident response. The session history view is also a user-facing security feature: it lets a person notice a session they do not recognise.

## 36. Summary

Store refresh tokens in protected storage, send them only to the token endpoint, persist replacements immediately, coordinate concurrent refreshes, and revoke on logout. Combine with rotation, sender constraint, and bounded lifetimes.

## 37. Closing note on user experience

Strong refresh token handling changes what a user sees when something goes wrong. Reuse detection ends the affected session, so the user must sign in again. Explain this in plain language and offer a session history view. A surprising logout without an explanation generates support tickets and undermines trust in the security control. The security design and the user-facing message should be planned together.

## 38. Final note

A refresh token is a session credential with a long lifetime. Every decision about storage, rotation, and revocation should be made with that fact in mind. Short access tokens limit theft; refresh token controls decide how long a theft remains useful.

## 39. Final note on depth

Refresh handling spans client, server, and operations. The client stores and rotates the credential; the server enforces single use and lifetimes; operations monitor reuse and revoke families. A gap in any of the three weakens the session. Reviewers should follow one refresh request end to end across all three layers rather than examining each in isolation. See [[24-Refresh-Token-Rotation]] for the server-side mechanics.

## References

- [RFC 6749 — The OAuth 2.0 Authorization Framework, Section 6](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7009 — Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
- [RFC 9449 — DPoP](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705 — Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
