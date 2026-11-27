---
title: Token Expiration and Audience
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - expiration
  - audience
  - jwt
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Token Expiration and Audience

> [!info]+ Key idea
>
> Expiry limits how long a stolen token is useful. Audience limits where it may be used. Together they turn a bearer credential into a short-lived, addressed credential. Both must be checked at every API request.

## 1. Introduction

Two claims control the useful life and reach of an access token. The expiry time (`exp`) ends its validity. The audience (`aud`) names the API that may accept it. A token that is valid forever or acceptable everywhere is dangerous. RFC 7519 defines these claims for JWTs, and RFC 8707 lets a client request a specific audience.

Access tokens should be short lived. Ten minutes or less is common for interactive applications. Long-lived access is provided by refresh tokens, which are protected by rotation or sender constraint. See [[24-Refresh-Token-Rotation]].

## 2. Time claims

- `exp`: the time after which the token must not be accepted. Required in most profiles.
- `nbf`: the time before which the token must not be accepted. Optional but useful.
- `iat`: the time at which the token was issued. Used for age limits and diagnostics.

All times are NumericDate values: seconds since 1 January 1970 UTC. A resource server compares them with its own clock. Clock skew between machines is normal, so a small leeway of thirty seconds is acceptable. A larger leeway extends the useful life of an expired token.

```python
import os
import time
import jwt

def validate_times(claims: dict) -> bool:
    now = int(time.time())
    leeway = 30
    if claims.get("exp", 0) + leeway < now:
        return False
    if claims.get("nbf", 0) - leeway > now:
        return False
    if claims.get("iat", 0) - leeway > now:
        return False
    return True
```

Explanation: the function rejects a token past its expiry plus leeway, a token that is not yet valid, and a token issued in the future. Dependencies: Python standard library. This is `NOT_TESTED` here.

## 3. Audience

Audience identifies the recipient. A resource server must accept a token only if its own identifier appears in `aud`. RFC 8707 defines the `resource` parameter that lets a client request a target audience, and RFC 9700 recommends its use.

```mermaid
flowchart TD
    A["Client sends resource parameter"] --> B["AS sets aud in token"]
    B --> C["Client sends token to API"]
    C --> D{"aud contains this API"}
    D -->|"No"| E["Reject"]
    D -->|"Yes"| F{"exp and nbf valid"}
    F -->|"No"| E
    F -->|"Yes"| G["Authorize"]
```

The diagram places audience before time checks, but the order is not security-critical as long as all checks run. What matters is that a failure at any step rejects the token.

## 4. Security analysis

| Threat | Control |
|---|---|
| Stolen token used for months | Short `exp` |
| Token replay at another API | Audience check |
| Token from the future accepted | `nbf` and `iat` checks |
| Clock skew causes false rejection | Small leeway |
| Missing expiry accepted | Require `exp` claim |
| Token with broad audience | Resource indicator, narrow registration |

Residual risks: a stolen token remains valid until expiry; a deny list is needed for immediate revocation. See [[25-Token-Revocation]].

## 5. Implementation with PyJWT

```python
import os
import jwt

claims = jwt.decode(
    token,
    signing_key,
    algorithms=["RS256"],
    audience=os.environ["OAUTH_API_AUDIENCE"],
    issuer=os.environ["OAUTH_ISSUER"],
    options={"require": ["exp", "iat", "aud", "iss"]},
    leeway=30,
)
```

Explanation: PyJWT performs signature, audience, issuer, and time checks together. The `require` option blocks tokens missing critical claims. Dependencies: PyJWT. This is `NOT_TESTED` here.

For opaque tokens, the same checks apply to the introspection response. See [[33-Token-Introspection]].

## 6. Advanced considerations

### 6.1 Choosing lifetimes

Access token lifetime is a risk calculation. A shorter lifetime reduces theft value but increases refresh traffic. Ten minutes is a common baseline. High-value APIs may use five minutes. Machine-to-machine clients often use one hour. Choose deliberately and document the reason.

### 6.2 Multiple audiences

A token may list several audiences. Accept it only if this API's identifier is present. A broad audience list increases replay potential and should be reviewed.

### 6.3 Audience versus scope

Audience says which API; scope says what the token may do there. Both are required. See [[41-Scope-Checking]].

### 6.4 Rotation of signing keys

Publish new keys before use and retain old keys until all tokens signed with them expire. The maximum token lifetime therefore sets the minimum key retention period. See [[32-JWT-Access-Tokens]].

## 7. Background and standards evolution

The registered claim names for time and audience came from RFC 7519 in 2015. OAuth 2.0 already had an `expires_in` field in the token response, but that value is a relative lifetime known to the client, not a claim the resource server can check. JWT `exp` solved the resource-server problem.

RFC 8707 added the `resource` parameter in 2022 so that a client could state which API a token was for. Before that, audience assignment was product-specific. RFC 9700 (BCP 240, January 2025) recommends resource indicators and strict validation as current practice. RFC 8725 recommends short lifetimes and careful time validation.

> [!note]+ Reading older material
>
> An older tutorial that shows a token with no audience claim reflects a pre-8707 deployment. It is not current guidance. Configure an audience for every issued token and require it at every API.

## 8. Worked example of cross-API replay

The following lab uses synthetic APIs and a local authorization server.

Setup: an authorization server issues tokens for a reporting API and an admin API. A developer configures both APIs to check signature and expiry but not audience.

Step 1: a client obtains a token with `aud` naming the reporting API and scope `read:reports`.

Step 2: an attacker captures that token and sends it to the admin API. The signature is valid and the token is not expired, so access is granted.

Step 3: the developer adds an audience check to the admin API. The same request is now rejected because the token's audience does not match.

Step 4: repeat with a token that has no `aud` claim. The required-claim configuration rejects it.

Record status codes and reason categories only. Do not record tokens.

## 9. Validation checklist for reviewers

1. Does every issued token contain an expiry?
2. Does every resource server require the expiry claim?
3. Is leeway thirty seconds or less?
4. Does the client send a resource indicator for each target API?
5. Does the authorization server place that value into `aud`?
6. Does the API require its own identifier in `aud`?
7. Are time claims checked with synchronised clocks?
8. Are opaque tokens checked for expiry in the introspection response?
9. Are tokens short lived enough to limit theft?
10. Are key rotation windows aligned with token lifetime?

A "no" on items 1, 5, or 6 should block deployment.

## 10. Common mistakes and misconceptions

- Accepting a token without an `exp` claim.
- Using a leeway of several minutes.
- Skipping audience because the token signature is valid.
- Confusing audience with subject.
- Using a long-lived access token because refresh is inconvenient.
- Assuming introspection removes the need for expiry checks.

## 11. Summary

Expiry bounds token lifetime; audience bounds token reach. Require an expiry claim, check time claims with a small leeway, and require this API's identifier in the audience. Apply the same rules to JWT and opaque tokens, and keep lifetimes short enough that revocation is not the only defence.

## 10. Background and standards evolution

The registered claim names for time and audience came from RFC 7519 in 2015. OAuth 2.0 already had an `expires_in` field in the token response, but that value is a relative lifetime known to the client, not a claim the resource server can check. JWT `exp` solved the resource-server problem.

RFC 8707 added the `resource` parameter in 2022 so that a client could state which API a token was for. Before that, audience assignment was product-specific. RFC 9700 (BCP 240, January 2025) recommends resource indicators and strict validation as current practice. RFC 8725 recommends short lifetimes and careful time validation.

> [!note]+ Reading older material
>
> An older tutorial that shows a token with no audience claim reflects a pre-8707 deployment. It is not current guidance. Configure an audience for every issued token and require it at every API.

## 11. Worked example of cross-API replay

The following lab uses synthetic APIs and a local authorization server.

Setup: an authorization server issues tokens for a reporting API and an admin API. A developer configures both APIs to check signature and expiry but not audience.

Step 1: a client obtains a token with `aud` naming the reporting API and scope `read:reports`.

Step 2: an attacker captures that token and sends it to the admin API. The signature is valid and the token is not expired, so access is granted.

Step 3: the developer adds an audience check to the admin API. The same request is now rejected because the token's audience does not match.

Step 4: repeat with a token that has no `aud` claim. The required-claim configuration rejects it.

Record status codes and reason categories only. Do not record tokens.

## 12. Choosing lifetimes deliberately

Lifetime is a risk decision. A shorter access token lifetime reduces the window in which a stolen token is useful. It also increases refresh traffic and adds dependence on the authorization server availability.

A common baseline is ten minutes for interactive web applications. High-value APIs may use five minutes. Machine-to-machine clients with strong client authentication may use one hour. Choose deliberately and document the reason.

Refresh tokens carry the long-lived session. They should have an absolute lifetime and an inactivity timeout. See [[40-Refresh-Token-Handling]]. The maximum access token lifetime also sets the minimum JWKS key retention period after rotation.

## 13. Multiple audiences in detail

A JWT may carry `aud` as a string or an array. A resource server accepts the token if its own identifier is present in the list. Do not require the array to have exactly one element, because some ecosystem tokens legitimately list several. However, a token with many audiences increases replay potential and should be reviewed.

A broad audience such as `*` or `any` is never acceptable. It recreates the situation where a token works everywhere. Configure one audience per API and use token exchange when a service needs to call several downstream services. See [[37-Token-Exchange]].

## 14. Time validation in detail

Clock skew is inevitable. Servers synchronise with NTP but can differ by seconds. A leeway of thirty seconds absorbs ordinary skew without extending token life meaningfully. A leeway of several minutes turns an expired token into a valid one for those minutes.

The `nbf` claim blocks a token that is not yet valid. It is useful when a token is issued in advance for a future operation. The `iat` claim supports age checks: a token presented long after issuance may be suspicious even if its `exp` has not passed. Most profiles require `exp` and treat `iat` as informational.

All comparisons use NumericDate values, which are seconds since 1 January 1970 UTC. A malformed time value must cause rejection, not a default of zero.

## 15. Validation checklist

1. Does every issued token contain an expiry?
2. Does every resource server require the expiry claim?
3. Is leeway thirty seconds or less?
4. Does the client send a resource indicator for each target API?
5. Does the authorization server place that value into `aud`?
6. Does the API require its own identifier in `aud`?
7. Are time claims checked with synchronised clocks?
8. Are opaque tokens checked for expiry in the introspection response?
9. Are tokens short lived enough to limit theft?
10. Are key rotation windows aligned with token lifetime?

A "no" on items 1, 5, or 6 should block deployment.

## 16. Testing expiry and audience in a lab

- Obtain a token for API A and present it to API B. Expect rejection.
- Present an expired token. Expect rejection with small leeway.
- Present a token with `nbf` in the future. Expect rejection.
- Remove the `aud` claim from a crafted token. Expect rejection.
- Change the audience to an array that does not include this API. Expect rejection.
- Confirm that the resource indicator in the authorization request appears in `aud`.
- Confirm that a stale signing key is still accepted until its tokens expire.

Record result categories only. These are `NOT_TESTED` procedures here.

## 17. Operational considerations

Issuer and audience values change during deployments. Store them in version-controlled configuration with review. When an API changes its audience identifier, deploy the change to all instances before the authorization server switches. A partial rollout produces valid tokens that some instances reject.

Monitor validation failures by category. A spike in audience failures usually means a client started calling the wrong API or an audience changed without a coordinated rollout. A spike in expiry failures may indicate clock drift. Log a token digest and the expected and observed audience values, never the token itself.

## 18. Common mistakes and misconceptions

- Accepting a token without an `exp` claim.
- Using a leeway of several minutes.
- Skipping audience because the token signature is valid.
- Confusing audience with subject.
- Using a long-lived access token because refresh is inconvenient.
- Assuming introspection removes the need for expiry checks.
- Treating a wildcard audience as a convenience.

## 19. Summary

Expiry bounds token lifetime; audience bounds token reach. Require an expiry claim, check time claims with a small leeway, and require this API's identifier in the audience. Apply the same rules to JWT and opaque tokens, and keep lifetimes short enough that revocation is not the only defence.

## 16. Advanced audience patterns

A large organisation may operate several APIs under a shared authorization server. Each API should have its own audience identifier. A client that calls several APIs should request a separate token for each with the resource indicator (RFC 8707). This prevents a token obtained for one API from being replayed at another.

Some protocols allow an audience array. A resource server accepts the token when its identifier is present. Keep the array short and document why multiple audiences are needed. A token addressed to five APIs is effectively valid at all five, which increases the impact of theft.

Token exchange (RFC 8693) is the clean way to move between audiences. A service trades its incoming token for a new token addressed to the downstream API. The new token has its own lifetime and audience. See [[37-Token-Exchange]].

Audience identifiers should be stable, human-readable URIs. Do not use an opaque identifier that no one can recognise. A URI such as `https://api.example.test` is clear and matches the resource indicator. Document the identifier in the API's developer guide so client authors request it correctly.

## 17. Advanced time patterns

Short-lived access tokens reduce theft value. Ten minutes is a common baseline. Some systems use five minutes for high-value APIs and one hour for machine-to-machine clients with strong authentication. The choice is a risk decision with an operational cost: shorter tokens mean more refresh traffic.

An expiry claim is an absolute time, not a duration. The token response also carries `expires_in`, which tells the client how long to cache the token. These are different values with different audiences. The client uses `expires_in` for scheduling; the resource server uses `exp` for validation.

A token issued far in the past but not yet expired is unusual. An `iat` age check can reject it. This protects against a token that was stored and replayed much later. Most deployments rely on `exp` alone, but an age limit is useful in high-security contexts.

`nbf` supports tokens that become valid at a future time. It is common in scheduled operations and in some federation scenarios. A verifier that ignores `nbf` may accept a token before it should be used.

## 18. Operational runbook for time and audience incidents

When tokens are rejected after a deployment, follow a consistent procedure.

1. Compare the issuer in the rejected token with the configured issuer. A difference indicates a metadata or rollout problem.
2. Compare the audience in the token with the API's configured identifier. A difference indicates a client requesting the wrong resource or a changed identifier.
3. Check the machine clocks on the API instances and the authorization server. A large skew causes expiry failures.
4. Check the signing key identifier in the token header against the published JWKS. A rotation that removed an old key too early causes valid tokens to fail.
5. Review recent configuration changes for the affected API.

Record the findings with a token digest, never the token value. Add a regression test for the root cause so the same failure cannot recur silently.

## 19. Detection and monitoring

Log validation failures with a category such as `invalid_issuer`, `invalid_audience`, or `expired`. Do not log the token. Monitor the rate of each category by API and by client identifier.

A rise in `invalid_audience` usually means a client started sending tokens to the wrong API or an audience identifier changed without a coordinated rollout. A rise in `expired` may indicate clock drift or a client that stopped refreshing. A rise in `invalid_issuer` may indicate a configuration change or an attack.

Alert on statistical change rather than single events. Users abandon login flows and clients retry requests, so a low baseline of failures is normal. Preserve the raw events for investigation.

## 20. Relationship to revocation

Expiry and revocation are different controls. Expiry ends a token automatically. Revocation ends it early. A short lifetime reduces the importance of revocation, but an incident may still require immediate termination.

For JWTs, revocation requires a deny list or an introspecting gateway because the token is self-contained. For opaque tokens, revocation is a record change. See [[25-Token-Revocation]]. A deny-list entry should expire when the token would have expired, so the list does not grow without bound.

## 21. Summary

Expiry bounds token lifetime; audience bounds token reach. Require an expiry claim, check time claims with a small leeway, and require this API's identifier in the audience. Apply the same rules to JWT and opaque tokens, and keep lifetimes short enough that revocation is not the only defence.

## 15. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Token for API A at API A | Accepted | Baseline works |
| Token for API A at API B | Rejected | Audience check missing |
| Expired token | Rejected | Expiry check missing |
| `nbf` in future | Rejected | Not-before check missing |
| Missing `aud` | Rejected | Required claim missing |
| Audience array without this API | Rejected | Array handling broken |
| Resource indicator in request | Appears in `aud` | Audience assignment broken |

Record result categories only. These are `NOT_TESTED` procedures here.

## 16. Operational playbook

Store issuer and audience in version-controlled configuration with review. When an identifier changes, roll the resource servers before the authorization server switches. A partial rollout produces valid tokens that some instances reject.

Monitor validation failures by category. A rise in audience failures usually means a client started calling the wrong API or an identifier changed without coordination. A rise in expiry failures may indicate clock drift. Search recent configuration changes first.

Keep NTP synchronised across all machines that issue or validate tokens. A small leeway absorbs ordinary skew. Do not increase leeway to hide a clock problem; fix the clock.

## 17. Case study: aud claim with multiple values

A token carries `aud` as an array with three API identifiers. A resource server implements a check that requires the array to have exactly one element. The token is rejected even though this API's identifier is present. The fix is to accept the token when its own identifier appears anywhere in the array. A broad array is a policy concern, not a validation failure. Review why three audiences were granted and consider token exchange to narrow them.

## 18. Case study: audit time validation

A user reports intermittent token failures that resolve after a few minutes. Logs show expiry failures clustered on one API instance. The instance clock is five minutes fast. The fix is to correct NTP configuration on that host. The leeway should stay small; increasing it would mask the problem and extend token life everywhere.

## 19. Summary

Expiry bounds token lifetime; audience bounds token reach. Require an expiry claim, check time claims with a small leeway, and require this API's identifier in the audience. Apply the same rules to JWT and opaque tokens, and keep lifetimes short enough that revocation is not the only defence.

## References

- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-27.
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
