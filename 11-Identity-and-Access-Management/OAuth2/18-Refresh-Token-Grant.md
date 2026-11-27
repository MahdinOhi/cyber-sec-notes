---
title: Refresh Token Grant
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - refresh-token
  - rotation
  - rfc-9700
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 9449
---

# Refresh Token Grant

> [!info]+ Key idea
>
> The refresh token grant exchanges a long-lived refresh token for a fresh access token. It lets a client keep working without asking the user to sign in again. RFC 9700 requires public clients to use sender-constrained or rotated refresh tokens.

> [!warning]+ A refresh token is more powerful than an access token
>
> An access token expires quickly. A refresh token can mint new access tokens for days. Protect it with secure storage, rotation, or sender constraining.

## Introduction

Access tokens are short-lived by design. Without a renewal mechanism, an application would redirect the user every few minutes. The refresh token grant removes that need.

A refresh token is issued alongside an access token in some grants. The client keeps it. When the access token expires, the client sends the refresh token to the token endpoint and receives a new access token. No browser interaction is required.

This note explains the request, the response, the restrictions on scope, and the modern requirements for public clients. [[03-Access-Token-and-Refresh-Token]] introduces both token types. [[24-Refresh-Token-Rotation]] covers rotation in depth.

## When a refresh token is issued

RFC 6749 does not require a refresh token for every grant. The authorization code grant and the resource owner password credentials grant normally produce one. The client credentials grant normally does not. The implicit grant never does, which is one reason it is deprecated.

The authorization server decides whether to issue a refresh token. It may apply policy based on the client type, the requested scopes, and the user. A public client that receives a refresh token must meet the RFC 9700 requirements.

## Request and response

A refresh request is an HTTPS POST to the token endpoint with a form-encoded body.

```http
POST /token HTTP/1.1
Host: auth.synthetic.example
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=synthetic-refresh-value&scope=photos.read
```

Purpose: show the shape of a refresh request.

Explanation: the grant type is `refresh_token`. The refresh token value is synthetic. The optional scope parameter may request a smaller set than originally granted.

A confidential client also authenticates. A public client sends its client identifier and relies on rotation or sender constraining.

A successful response contains a new access token, the token type, an expiry, and possibly a new refresh token. With rotation, a new refresh token is always present and the old value is invalid.

Common errors include `invalid_grant` for an expired, used, or revoked refresh token and `invalid_scope` for a scope that was not originally granted.

## Scope restrictions

RFC 6749 states that the scope in a refresh request must not include scopes that were not granted by the resource owner. The authorization server must reject an attempt to expand permissions this way.

A client may request a smaller scope. This is useful when a feature no longer needs a permission. A service that once needed write access but now only reads can downgrade its own token.

The authorization server may also reduce the scope set unilaterally. If a scope was removed from the client's registration, the refreshed token should omit it.

## Rotation

Rotation means issuing a new refresh token with every successful refresh. The old value becomes invalid. The client must store the replacement immediately.

RFC 9700 requires refresh tokens issued to public clients to be sender-constrained or rotated. Rotation is the more common choice because it needs no special client cryptography.

The security value comes from reuse detection. If an attacker steals a refresh token and uses it first, the legitimate client later presents the old value. The authorization server sees the reuse and revokes the token family. The attacker loses access even though they moved first.

Rotation requires careful client behaviour. A client must not send the same refresh token twice. A retry after a network failure should reuse the token only if the first request definitely failed. Even then, the server may have processed it. Clients should handle `invalid_grant` by restarting the authorization flow rather than looping.

## Sender constraining

A sender-constrained token is bound to a key held by the client. RFC 9449 defines DPoP, which uses a public key and a proof sent with each request. RFC 8705 defines mutual TLS binding, which ties the token to a client certificate.

With sender constraining, an attacker who reads the refresh token from storage cannot use it elsewhere. The attacker also needs the private key or certificate.

Sender constraining is often preferred for confidential clients that already manage keys. Public clients can use DPoP, but rotation is simpler to deploy. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] explains both mechanisms.

## Refresh flow diagram

The diagram below shows the renewal path. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  C["Client holds refresh token"] -->|"POST grant type and refresh token"| TE["Token endpoint"]
  TE -->|"authenticate client or check sender constraint"| CHK["Credential checks"]
  TE -->|"check expiry, reuse, and scope"| RT["Refresh token state"]
  RT -->|"valid"| ISS["Issue new access token"]
  ISS -->|"rotate refresh token"| NEW["Issue replacement refresh token"]
  NEW -->|"store new value before discarding old"| C
  ISS -->|"access token"| C
  RT -->|"reuse detected"| REV["Revoke token family"]
  RT -->|"consent withdrawn"| DENY["Return invalid_grant"]
```

Read the diagram as a decision tree. The refresh token can be valid, reused, or associated with withdrawn consent. Only the valid path issues tokens. Rotation adds a replacement token to the response.

## Practical example: handling rotation safely

The example below shows a small Python function that stores a replacement token before discarding the old one.

```python
import json
import os
import urllib.parse
import urllib.request

store = {"refresh_token": os.environ.get("SEED_REFRESH_TOKEN", "synthetic-seed")}

def refresh(client_id, endpoint):
    body = urllib.parse.urlencode({
        "grant_type": "refresh_token",
        "refresh_token": store["refresh_token"],
        "client_id": client_id
    }).encode("utf-8")
    request = urllib.request.Request(endpoint, data=body, method="POST")
    request.add_header("Content-Type", "application/x-www-form-urlencoded")
    with urllib.request.urlopen(request, timeout=5) as response:
        result = json.load(response)
    new_refresh = result.get("refresh_token", store["refresh_token"])
    store["refresh_token"] = new_refresh
    return result["access_token"]
```

Purpose: demonstrate the store-then-discard order for rotation.

Prerequisites: Python 3, a lab authorization server that rotates refresh tokens, and a seed refresh token in the environment.

Dependencies: none beyond the Python standard library.

Explanation: the function sends the current refresh token. It reads the response. It writes the replacement into the store before returning the access token. If no replacement is present, it keeps the existing value.

Expected output format: the function returns the new access token string to the caller. The example does not print it.

Error handling: an HTTP error should be parsed and mapped to a flow restart for `invalid_grant`.

Security considerations: the in-memory store is for demonstration only. A real client uses platform secure storage. Never log the token values.

Limitations: the function does not handle concurrency. Two simultaneous refreshes could both use the old token. It was not executed while writing this note, so no output is claimed.

## Security considerations

A refresh token should never be sent to a resource server. Its only destination is the token endpoint. An API that receives a refresh token should reject it.

Client storage matters. Browser applications should avoid persistent storage where script can read the token. Mobile applications should use platform secure storage. Server-side applications should keep tokens in a store tied to the user session.

The authorization server should bind a refresh token to a client. A token issued to one client must not be redeemable by another. It should also track consent state so that a withdrawn grant stops renewal.

Rate limiting at the token endpoint reduces the value of a stolen token. Monitoring reuse detection events gives an early warning of compromise.

## Comparison with other grants

| Property | Refresh grant | Authorization code grant |
|---|---|---|
| User interaction | None | Required |
| Credential presented | Refresh token | Authorization code |
| Endpoint | Token endpoint only | Authorization then token endpoint |
| Produces refresh token | Often yes | Often yes |
| Modern requirement | Rotation or sender constraint | PKCE |

## Common mistakes

A common mistake is issuing a refresh token to a public client without rotation or sender constraining. RFC 9700 forbids this. Another is adding a new scope during refresh. A third is retrying the same refresh token after a successful response was lost.

A fourth mistake is storing the refresh token in browser local storage. A fifth is omitting client binding, which lets a different client redeem the token.

## Refresh token binding and client identity

A refresh token must be bound to the client that received it. The authorization server stores the client identifier with the token. At refresh time it compares the authenticated client with the stored value.

For a public client, the client identifier in the request is not proof of identity. Rotation or sender constraining supplies the missing property. A public client that receives a non-rotating, non-constrained refresh token is out of compliance with RFC 9700.

A confidential client should still authenticate at the token endpoint. A client that authenticates with a secret should not be treated as public merely because it also uses PKCE.

Some authorization servers bind a refresh token to the user session. If the user's session at the authorization server ends, refresh fails. This gives administrators a fast way to end access.

## Rotation state machines

A robust rotation implementation tracks token families. Each family begins with an issued token. Each refresh creates a child token and marks the parent as used.

If a used token is presented again, the server detects reuse. The safe response is to revoke all tokens in the family. This may invalidate the legitimate client, which is acceptable because the family is compromised.

The client must store the child token before it considers the refresh complete. A crash between issuance and storage can lose the session. A client can reduce the risk by writing the new value durably before discarding the old one.

Concurrent refreshes are a known problem. Two threads that read the same token may both send it. One succeeds and the other triggers reuse detection. A client should serialize refresh operations.

## Consent checks on refresh

Refresh is a good place to re-evaluate consent. The authorization server can check whether the grant is still active and whether the client registration is still valid. It can also check whether the user account is enabled.

A scope that was removed from the registration should not be included in the new access token. A client that requests it should receive `invalid_scope` or receive a token with a reduced set.

An organization may require fresh authentication after a period. The authorization server can refuse refresh and force a new authorization request. This is a form of step-up policy.

## Refresh in browser clients

A browser application that stores a refresh token faces a storage problem. Local storage and session storage are readable by script. A cross-site scripting flaw can steal the token.

One option is to avoid refresh tokens in the browser and use short access tokens with silent authorization requests. Another is to use a rotated refresh token with strict storage and a short lifetime. The choice depends on the platform and the risk of the data.

A backend-for-frontend pattern moves tokens to a server component. The browser holds only an HTTP-only cookie for its session with that component. The server component holds the OAuth tokens. This keeps tokens away from browser script.

## Testing refresh behaviour

A lab test should verify the following cases.

- A refresh token produces a new access token.
- A refresh request for a new scope fails.
- With rotation, the old refresh token fails after use.
- Reuse of the old token revokes the family.
- Refresh after consent revocation fails.
- A refresh token from one client fails at another client.

Use synthetic tokens and a local authorization server. Never test refresh tokens from a real provider.

## Review questions

1. Why must a refresh token be bound to a client?
2. What should happen when a used refresh token appears again?
3. Why should consent be checked during refresh?
4. What is a backend-for-frontend pattern?
5. What must a client do concurrently to avoid false reuse detection?

## Synthetic case study: a mobile application

A synthetic mobile application lets employees view expense reports. It is a public client. The team registers it for authorization code with S256 PKCE and the refresh token grant. The authorization server is configured to rotate refresh tokens for public clients.

The user signs in once. The application receives an access token valid for ten minutes and a refresh token valid for thirty days. It stores the refresh token in the platform secure storage.

Every eight minutes the application refreshes. Each response carries a new access token and a new refresh token. The application writes the new refresh token to secure storage before it uses the access token.

One day an attacker copies the refresh token from a backup of the device. The attacker uses it. The legitimate application later presents the same token and receives `invalid_grant`. The authorization server detects reuse and revokes the family. The attacker loses access and the user is asked to sign in again.

This outcome is possible because rotation turns reuse into a signal. Without rotation, the attacker would have retained access for the full thirty days.

## Security analysis with STRIDE

Spoofing. An attacker who steals a refresh token may impersonate the client. Mitigate with rotation or sender constraining, and bind the token to the client identifier.

Tampering. An attacker may alter a refresh request to add scopes. The authorization server must reject any scope not originally granted.

Repudiation. Log refresh events with a request identifier and client identifier. Never log the token value.

Information disclosure. A refresh token in browser storage is readable by script. Prefer secure platform storage or a backend-for-frontend pattern.

Denial of service. An attacker may replay an old token repeatedly. Rate limit the token endpoint and treat reuse as an incident signal.

Elevation of privilege. A client may attempt to add a write scope during refresh. Reject it with `invalid_scope`.

## Operational runbook

Configure rotation for every public client. Document the storage location of refresh tokens for each client class. Monitor `invalid_grant` events and alert on reuse detection.

When a device is lost, revoke the refresh token family and the client registration if needed. Access tokens expire on their own, but refresh must stop immediately.

When consent is withdrawn, revoke refresh tokens at the same time. A grant that stops issuance but leaves refresh active is a serious gap.

Review refresh token lifetimes each quarter. A lifetime that was reasonable for a consumer application may be excessive for an administrative tool.

## Review questions

1. What signal does rotation provide during a compromise?
2. Why must a client store the replacement refresh token first?
3. Which STRIDE category covers scope expansion during refresh?
4. What should happen when a device is lost?
5. Why should refresh token lifetimes be reviewed?

## Comparison with repeated authorization

A client could repeat the authorization code grant each time a token expires. That would require a browser redirect and a user session every few minutes. It is unusable. The refresh grant exists to avoid that.

The trade-off is a long-lived credential. A refresh token is more dangerous than an access token because it can mint many access tokens. RFC 9700 addresses this with rotation and sender constraining.

A client that cannot store a refresh token safely should not receive one. A browser application with untrusted script may be better served by short access tokens and silent authorization requests. A backend-for-frontend component can hold tokens on behalf of the browser.

## Handling refresh failures

`invalid_grant` is the most important refresh error. It may mean the token expired, was revoked, was rotated and reused, or no longer matches consent. A client should not retry the same token. It should start a new authorization request.

`invalid_scope` means the client asked for a scope that was not granted. The client should drop the extra scope and retry with the original set, or start a new authorization request.

A network error is ambiguous. The server may have processed the refresh and issued a replacement. A client that holds the old token should treat it as possibly consumed. The safest behaviour after an ambiguous failure is to start a new authorization flow if the old token fails.

## Review questions

1. Why not repeat the code grant for every token expiry?
2. Which refresh error must not be retried with the same token?
3. What should a client do after `invalid_scope`?
4. Why is a network error during refresh ambiguous?
5. When should a browser client avoid a refresh token?

## Returning to first principles

The grant exists because access tokens must be short. Short tokens limit the damage from a bearer token leak. Renewal without user interaction makes short tokens practical. The refresh token is therefore the price paid for short access tokens.

Every design choice follows from that trade. Rotation limits the value of a stolen refresh token. Sender constraining binds it to a client key. Scope restrictions prevent silent escalation. Consent checks stop renewal after withdrawal. A client that stores the token carelessly gives away the benefit.

A reader who keeps this trade in mind can evaluate any refresh design. A long-lived access token without refresh is usually worse than a well-protected refresh token. A long-lived refresh token without rotation or sender constraining is worse than both.

## Relationship to session management

An application session and an OAuth refresh token have different lifetimes. Ending one does not automatically end the other. A sign-out handler should revoke tokens as well as clear the local session. An account suspension at the authorization server should stop refresh even if the client still holds a token. [[33-OIDC-Session-Security]] discusses session boundaries in the identity domain.

## Checklist for a refresh deployment

A deployment should confirm the following points. Access tokens are short-lived. Refresh tokens are bound to a client. Public clients use rotation or sender constraining. Scope cannot expand during refresh. Consent is checked on each renewal. Reuse detection revokes the family. The client stores replacements before discarding old values. Refresh tokens never reach a resource server. Logs record events without token values. A procedure exists for revoking tokens during incidents.

A deployment missing any of these items has a weaker renewal path than RFC 9700 requires. The controls work together. Rotation without secure storage still leaks. Secure storage without scope checks still permits escalation.

## Common questions

Is a refresh token sent to the API? No. Its only destination is the token endpoint. An API that receives one should reject it.

Can scopes be added during refresh? No. RFC 6749 forbids adding scopes that were not originally granted. A new authorization request is required.

Is rotation required everywhere? RFC 9700 requires rotation or sender constraining for public clients. Rotation is recommended more broadly.

What happens after consent revocation? Refresh should fail. The authorization server must check consent state on each renewal.

These answers address the points most often misunderstood by client developers.

## Reviewing a refresh deployment

An auditor should be able to obtain the refresh token policy, the rotation configuration, the sender-constraining configuration, the consent check behaviour, and the reuse detection alerts. Logs should show refresh events and outcomes without token values. A deployment that cannot produce these artifacts cannot demonstrate that renewal is controlled.

A useful test is to present an old rotated token and confirm that the family is revoked. A second test is to request a new scope on refresh and confirm rejection. These two checks cover the main RFC 9700 requirements.

## Relationship to offline access

Some applications need access when the user is not present. A refresh token provides that offline access, which is why it must be protected carefully. A device that is lost or a browser profile that is copied can expose an offline credential. A deployment should define whether offline access is necessary and should set lifetimes accordingly.

An application that does not need offline access should not request a refresh token. Authorization code with a short-lived access token may be enough. Avoiding a refresh token removes an entire class of risk.

## Final perspective

The grant is a practical compromise. It keeps access tokens short and users undisturbed. The cost is a credential that must be protected more carefully than the access token. Rotation and sender constraining are the price of that convenience. A team that treats the refresh token as a low-value string will eventually pay for that mistake.

## Summary

The refresh token grant renews access without user interaction. Keep refresh tokens off APIs, restrict scope changes, and rotate or sender-constrain them for public clients. Treat reuse detection as a security signal and restart the flow when renewal fails.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 7009: OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
