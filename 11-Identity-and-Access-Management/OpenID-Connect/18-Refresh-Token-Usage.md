---
title: Refresh Token Usage
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - refresh-token
  - offline-access
  - rotation
  - rfc-9700
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 RFC 6749
  - OAuth 2.0 Security Best Current Practice RFC 9700
---

# Refresh Token Usage

> [!info]+ Key idea
>
> A refresh token lets a client obtain new access tokens without asking the user to log in again. In OpenID Connect it is requested with the offline_access scope. Public clients must use sender-constrained tokens or rotation, according to RFC 9700.

## Why refresh tokens exist

Access tokens are short-lived. A short lifetime limits the value of a stolen token. It also creates a problem. When the token expires, the application needs a new one. Sending the user through a full login every few minutes would be unacceptable.

A refresh token solves this. The client presents it at the token endpoint and receives a fresh access token. The user does not need to be present.

OpenID Connect defines the `offline_access` scope for this purpose. The specification says the scope requests a refresh token that can obtain an access token for UserInfo even when the end user is not logged in.

The specification also requires consent. When offline access is requested, a prompt value of `consent` must be used unless other conditions permit offline access. The provider must always obtain consent to returning a refresh token. A previously saved consent is not always sufficient.

> [!important]+ Refresh tokens are not authentication
>
> A refresh grant does not prove that the user is present. It proves that a grant exists. Any new ID token returned from a refresh must be validated. Do not treat a refresh as a new login.

## The refresh grant

A refresh request is a POST to the token endpoint. The grant type is `refresh_token`.

```http
POST /connect/token HTTP/1.1
Host: idp.example.test
Content-Type: application/x-www-form-urlencoded
Authorization: Basic c3ludGhldGljLXJwLW9uZTpwbGFjZWhvbGRlcg==

grant_type=refresh_token&refresh_token=synthetic-refresh-token-value&scope=openid+profile+email
```

The client still authenticates at the token endpoint. A public client identifies itself with `client_id` and uses a sender-constrained token or rotation.

A successful response follows.

```json
{
  "access_token": "synthetic-new-access-token",
  "token_type": "Bearer",
  "expires_in": 300,
  "id_token": "eyJhbGciOiJSUzI1NiJ9.synthetic-payload.synthetic-signature",
  "refresh_token": "synthetic-rotated-refresh-token",
  "scope": "openid profile email"
}
```

OpenID Connect Core says the response body is the normal token response except that it might not contain an ID token. A new refresh token may be present. Its presence indicates rotation.

## ID tokens from refresh

A refresh response may contain a new ID token. When it does, the client must validate it fully. The validation rules do not change because the token came from a refresh grant.

The authentication time in a refreshed ID token should reflect the original authentication. It does not mean the user authenticated again. An application that needs fresh presence should use `prompt=login` or `max_age` in a new authorization request.

A nonce is not normally sent in a refresh request. A client should not require a nonce comparison for a token from refresh unless one was supplied through an extension. Other checks still apply.

The full validation checklist is in [[27-ID-Token-Validation-Steps]].

## Full flow with refresh

The following diagram shows login followed by two refresh cycles.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request login
  RP->>U: Redirect with offline_access scope
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with code
  RP->>OP: Token request
  OP->>RP: ID token access token and refresh token
  RP->>RP: Validate and store refresh token securely
  U->>RP: Use app after access token expires
  RP->>OP: Refresh grant with refresh token
  OP->>RP: New access token and rotated refresh token
  RP->>RP: Store new refresh token and discard old one
  U->>RP: Continue using app
```

Read the diagram in two parts. The first part obtains the refresh token through a normal login with consent. The second part uses it without the browser.

## Rotation and reuse detection

Rotation means the provider issues a new refresh token on each refresh and invalidates the old one. The client must store the new token immediately.

Reuse detection is the other half. If a provider sees an old refresh token presented after it was rotated, it treats that as a signal of theft. It revokes the whole token family. This stops an attacker who captured an old token from continuing to use it.

RFC 9700 requires that refresh tokens issued to public clients be sender-constrained or rotated. Sender constraining binds the token to a key. Rotation detects reuse. Both reduce the value of theft.

A client that implements rotation must handle concurrency. Two threads may refresh at the same time. Only one should win. A lock or a single refresh worker prevents a race that could invalidate the valid token.

## Architecture diagram

The following flowchart shows refresh token handling. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Login with offline_access scope"] --> B["Provider obtains consent"]
  B --> C["Token response includes refresh token"]
  C --> D["Client stores token in secure store"]
  D --> E["Access token expires"]
  E --> F["Client sends refresh grant"]
  F --> G["Provider validates token and client"]
  G --> H["Provider issues new access token"]
  G --> I["Provider rotates refresh token"]
  I --> J["Client stores new token"]
  J --> K["Old token invalidated"]
```

The diagram shows rotation as a normal step. A provider that does not rotate should use sender constraining for public clients.

## Security analysis

### Assets

A refresh token is a long-lived credential. It can often obtain new access tokens for days or months. It is more valuable than an access token.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Refresh token theft | Long-term access | Rotation and sender constraining |
| Reuse of rotated token | Attacker access | Provider revokes token family |
| Token in logs | Theft | Never log token values |
| Token in browser storage | XSS theft | Keep in memory or secure server store |
| Missing client authentication | Unauthorized refresh | Require client auth at token endpoint |
| Overbroad scope | Excess access | Request minimal scopes |

Residual risk remains. A refresh token stored in a browser is exposed to any script on the page. A native application may store it in platform secure storage. A server-side application should use a secret manager or an encrypted store.

## Practical example: rotation-safe refresh handler

The following Python example handles a refresh response with rotation. It uses the standard library. It uses synthetic tokens and environment variables.

Purpose. Show safe storage ordering during rotation.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import json
import os
import urllib.parse
import urllib.request

TOKEN_STORE = {"refresh_token": "synthetic-old-refresh-token"}

def refresh_access_token(current_token):
    body = urllib.parse.urlencode({
        "grant_type": "refresh_token",
        "refresh_token": current_token,
        "scope": "openid profile email"
    }).encode("utf-8")
    request = urllib.request.Request(
        "https://idp.example.test/connect/token",
        data=body,
        headers={"Content-Type": "application/x-www-form-urlencoded"},
        method="POST"
    )
    with urllib.request.urlopen(request, timeout=10) as response:
        return json.load(response)

result = refresh_access_token(TOKEN_STORE["refresh_token"])
new_token = result.get("refresh_token")

if new_token:
    if new_token == TOKEN_STORE["refresh_token"]:
        print("provider did not rotate token")
    else:
        TOKEN_STORE["refresh_token"] = new_token
        print("rotated refresh token stored")

print("new access token present:", bool(result.get("access_token")))
print("new id token present:", bool(result.get("id_token")))
```

Explanation of the code.

- The current token comes from a simple in-memory store standing in for a secure store.
- The grant type is `refresh_token`.
- The response may contain a new refresh token. The code handles both cases.
- A rotated token replaces the stored value immediately.
- The script prints presence flags, not token values.
- A production handler adds a lock to prevent concurrent refreshes.

Execution.

```bash
python3 refresh_handler.py
```

Expected output format. Three lines. Illustrative output follows. It is not captured output.

```text
rotated refresh token stored
new access token present: True
new id token present: False
```

Error handling. An HTTP 400 with `invalid_grant` means the token is no longer valid. The client must start a new login. A network error should be retried with backoff and without discarding the current token.

Security considerations. Never log the request body. Store tokens encrypted at rest. Use a lock for concurrency.

Limitations. The example omits client authentication. It does not validate a returned ID token. Code status: NOT_TESTED in this note.

Testing. Simulate a response without a refresh token and confirm the no-rotation path. Simulate an invalid grant and confirm the error path.

## Common mistakes and misconceptions

Mistake one. Treating refresh as a new authentication. Use an authorization request when user presence matters.

Mistake two. Ignoring a rotated refresh token. The old token will stop working.

Mistake three. Storing a refresh token in local storage in a browser. Any script can read it.

Mistake four. Skipping client authentication at the token endpoint. Refresh grants need the same protection as code grants.

Mistake five. Assuming a refresh response always has an ID token. It may not.

Mistake six. Requesting offline_access without consent. The specification requires consent.

## Advanced considerations

Sender-constrained refresh tokens use DPoP or mutual TLS. See `OAuth2/29-Sender-Constrained-Tokens-DPoP-mTLS.md`. A stolen token cannot be used without the bound key.

Revocation endpoints let a client or user end a grant. Logout should revoke refresh tokens that were not issued with offline access in certain flows. The back-channel logout specification says refresh tokens issued without offline_access to a logged-out session should be revoked. Those issued with offline_access normally should not be revoked. See [[20-Front-Channel-and-Back-Channel-Logout]].

High-volume clients refresh before expiry with jitter. A synchronised fleet that refreshes at the same moment creates a spike. Randomised lead time spreads the load.

Audit records should record issuer, client identifier, subject, time, and whether rotation occurred. Do not record token values.

## Offline access and consent

The `offline_access` scope is the switch for long-lived refresh tokens in OpenID Connect. The specification says the scope requests a refresh token that can obtain an access token for UserInfo when the end user is not present.

The consent rule is strict. The provider must obtain consent for a refresh token that enables offline access. A previously saved consent is not always sufficient. The specification says that when offline access is requested, a prompt value of consent must be used unless other conditions permit offline access.

This matters for user trust. A refresh token allows access after the user leaves. The user should know that. A consent screen that says only "view your profile" is inadequate when a long-lived token is issued.

A client should request offline access only when it has a real need. A web application that runs only while the user is present does not need it. A mobile application that syncs in the background may need it.

A provider may choose not to issue refresh tokens even when asked. It may limit their lifetime. It may require step-up authentication. The client must handle a token response without a refresh token.

## Rotation and reuse detection in depth

Rotation and reuse detection work as a pair. Rotation issues a new token and invalidates the old one. Reuse detection watches for the old token coming back.

Consider a synthetic sequence. The provider issues refresh token R1. The client uses R1 and receives R2. R1 is now invalid. An attacker who captured R1 later tries to use it. The provider sees that R1 was already rotated. It treats this as evidence of theft. It revokes R2 and the rest of the token family.

The client that legitimately holds R2 now gets an invalid grant error. It must start a new login. That is disruptive but safe. The attacker loses access too.

A client must store R2 before it discards R1. A crash between those two steps can lose the new token. A robust client writes the new token durably before it acknowledges the response.

Concurrency is the other challenge. Two background workers may refresh at the same time. Worker A uses R1 and gets R2. Worker B also uses R1 and is flagged as reuse. The provider revokes the family. A single refresh worker or a lock prevents this.

A provider may allow a small grace window where both tokens work. That reduces concurrency failures but weakens reuse detection. Clients should not rely on a grace window.

## Storage patterns by client type

A server-side web application should store refresh tokens in a server-side store. An encrypted database column or a secret manager is appropriate. The token must never be sent to the browser.

A native application should use platform secure storage. On mobile platforms, keychain or keystore facilities protect data at rest. The token should not be written to ordinary files or preferences.

A browser-only application has no secure storage. A refresh token in local storage is readable by any script. A refresh token in memory disappears on reload. This is why the security guidance requires sender constraining or rotation for public clients. Even then, a browser-only client should use refresh with care.

A backend-for-frontend pattern moves tokens out of the browser. The browser keeps only a session cookie. The backend holds tokens. This pattern works well for single-page applications.

Storage lifetime matters. A token should be deleted on logout when policy requires. Offline-access tokens may intentionally survive logout. The application should document that choice.

## Testing rotation

A lab should verify five cases.

Case one. Refresh with a valid token. Confirm that a new access token is returned.

Case two. Refresh with a rotated token. Confirm that a new refresh token is returned and the old one is invalid.

Case three. Reuse the old token. Confirm that the provider rejects it. Confirm the family revocation behaviour if the provider implements it.

Case four. Refresh without client authentication for a confidential client. Confirm rejection.

Case five. Refresh with an expired or revoked token. Confirm rejection and an invalid grant error.

All clients and users are synthetic. The lab provider should be isolated from production.

## Refresh token lifetime policy

A provider chooses how long a refresh token remains valid. The choice balances user experience against risk.

A long lifetime means fewer logins. A user may return after days and still have access. A stolen token remains useful for the same period.

A short lifetime means more logins. A stolen token has a smaller window. High-assurance systems prefer shorter lifetimes.

Inactivity expiration is a useful control. A token is valid only while the application is used periodically. A user who disappears for a week must log in again.

Absolute expiration caps the total life of a grant. Even a busy user must reauthenticate eventually. This limits the lifetime of a compromised token.

Providers may apply different policies to different clients. A confidential client with strong storage may receive a longer token. A public client may receive a shorter one.

The client should handle an expired refresh token gracefully. An `invalid_grant` error means a new login is required. The client should not loop on refresh failures.

## Scope handling on refresh

A refresh request may include a `scope` parameter. The requested scope must not exceed the scope originally granted. A provider that receives a broader scope must reject the request or narrow the response.

A client should request only the scopes it needs for the current operation. A background sync job may need fewer scopes than an interactive session.

The response `scope` field tells the client what was actually granted. The client should use that value, not the requested value. A provider may reduce scope.

If the response contains a new ID token, the client validates it. The claims may reflect the current grant. The authentication time should not be treated as a fresh login.

## Relationship to logout

Logout and refresh interact. A refresh token represents a grant. Ending a session may or may not end the grant.

The back-channel logout specification gives specific guidance. Refresh tokens issued without `offline_access` to a session being logged out should be revoked. Refresh tokens issued with `offline_access` normally should not be revoked.

A client should align its behaviour with that guidance. After a normal logout, a token issued for offline access may still work. After an administrative revocation, all tokens should stop working.

A token revocation endpoint allows explicit termination. RFC 7009 defines it. A client can revoke a refresh token when the user signs out. The provider then invalidates the token and related access tokens.

## Monitoring refresh activity

Refresh grants are a useful signal. A login happens rarely. A refresh happens often.

A sudden spike in refresh failures may indicate a stolen token that was revoked. A steady increase in refresh volume may indicate a client bug that refreshes too often.

Record issuer, client identifier, subject, time, and outcome. Do not record token values. A token identifier, if the provider exposes one, is safe to log.

A client should refresh with jitter. A fleet that refreshes at the same moment creates a spike. Random lead time spreads the load.

## Common integration errors

A client that treats refresh as authentication is the most serious error. It skips user presence. Use an authorization request when presence matters.

A client that ignores rotation loses access. The provider invalidates the old token. The client keeps using it. Refresh fails with an invalid grant. The client must store the new token immediately.

A client that uses the wrong scope on refresh gets reduced access. The requested scope must not exceed the original grant. The client should read the response scope.

A client that logs refresh tokens creates a long-lived credential in a log. Logs are often copied to systems with weaker controls. Never log token values.

A client that refreshes at the exact expiry time creates a race. Use a lead time and jitter. A few minutes of lead time is common.

A client that refreshes from multiple processes at once can trigger reuse detection. Use one refresh worker or a lock.

A client that requests offline access without consent creates a privacy problem. The provider may reject the request. The user may be surprised.

## Final note

A refresh token is a long-lived credential. Treat it with more care than an access token. Use it only when the application truly needs access without the user. Rotate it. Store it securely. Revoke it when policy requires.

## Security review questions

A review of refresh handling should ask the following questions.

Is offline access truly needed? A client that runs only while the user is present does not need a refresh token.

Was consent obtained for offline access? The specification requires it. A saved consent may not be enough.

Is the token stored in a location appropriate for the client type? Browser storage is weak. Platform secure storage is stronger. A server-side store is strongest.

Is rotation enabled? A provider that rotates must be matched by a client that stores the new token.

Is reuse detection enabled? A provider that detects reuse should revoke the family. The client must handle the resulting invalid grant.

Is client authentication required at refresh? A confidential client must authenticate.

Are scopes limited? A refresh should not increase the grant.

Is there a revocation path? Users and administrators need a way to end a grant.

Are refresh events logged without token values? Monitoring depends on it.

## Closing perspective

A refresh token extends an authorization grant through time. That is useful and dangerous. The controls around it are about limiting what happens if the token is stolen. Rotation, constraining, storage, and short lifetimes each reduce the value of theft.

## Sender-constrained refresh tokens

Rotation is one protective strategy. Sender constraining is the other. RFC 9700 requires one of them for public clients.

A sender-constrained token is bound to a key or a certificate. The client proves possession at the token endpoint. A stolen token cannot be used without that proof.

DPoP, defined in RFC 9449, binds tokens to a public key held by the client. The client signs a proof JWT for each request. The provider checks the proof against the key associated with the token.

Mutual TLS, defined for OAuth 2.0 in RFC 8705, binds tokens to a client certificate. The TLS connection itself carries the proof. The provider maps the certificate to the client.

Both approaches work for refresh tokens and access tokens. They raise the bar for token theft. A client that uses sender constraining may not need rotation, though many deployments use both.

A browser-only client has difficulty holding a private key securely. Rotation is the more practical option there. A native application can use platform key storage.

## Offline access and UserInfo

OpenID Connect ties offline access to UserInfo in particular. The scope definition says the refresh token can obtain an access token that grants access to the UserInfo endpoint when the end user is not present.

A client may use offline access for other APIs if the provider supports it. Resource indicators can narrow the target. The client should request the smallest audience it needs.

A provider may issue an access token without an ID token on refresh. The client must handle both cases. It must not assume that each refresh produces fresh authentication information.

## Revocation semantics

Revocation ends a grant. RFC 7009 defines the endpoint. A client can revoke a refresh token. The provider then invalidates it and any related access tokens.

A user may revoke consent at the provider. The provider should invalidate grants for that client and user. The client then receives an invalid grant error on refresh.

An administrator may revoke a session. The logout guidance distinguishes tokens issued with and without offline access. A client should not be surprised when an offline token survives a normal logout.

## Summary

A refresh token obtains new access tokens without user presence. OpenID Connect requests it with offline_access and requires consent. The refresh grant goes to the token endpoint. A new ID token may be returned and must be validated. RFC 9700 requires public clients to use sender constraining or rotation. Refresh is not authentication.

The next note covers RP-initiated logout.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OAuth 2.0 Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. October 2012. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Token Revocation, RFC 7009](https://www.rfc-editor.org/rfc/rfc7009) — IETF. September 2013. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html) — OpenID Foundation. December 2023. Accessed 2026-11-27.
