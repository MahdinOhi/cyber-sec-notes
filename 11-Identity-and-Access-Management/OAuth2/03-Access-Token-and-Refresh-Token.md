---
title: Access Token and Refresh Token
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth2
  - tokens
  - refresh-token
  - rfc-6749
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 6750
---

# Access Token and Refresh Token

> [!info]+ Key idea
>
> An access token is a short-lived credential that authorizes API calls. A refresh token is a longer-lived credential that lets a client obtain a new access token without involving the user. The two tokens have different jobs, lifetimes, and storage requirements.

> [!warning]+ Treat both tokens as secrets
>
> Anyone who holds an access token can use it until it expires. Anyone who holds a refresh token may be able to mint new access tokens. Never write either value to a note, a log line, or a source file.

## Introduction

OAuth 2.0 uses two kinds of token. They are easy to confuse because both arrive in the same response and both are strings. Their purposes are different.

The access token is presented to a resource server. It answers the question "what access has been delegated". The refresh token is presented only to the authorization server. It answers the question "may this client receive another access token". Keeping these paths separate limits exposure. An API never needs to see a refresh token. An authorization server never needs to accept an access token as a credential for renewal.

RFC 6749 defines the roles of both tokens but not their formats. This note explains what each token carries, how long each should live, how refresh tokens are rotated, and what RFC 9700 requires. [[31-Opaque-and-Bearer-Tokens]] and [[32-JWT-Access-Tokens]] examine formats. [[11-Token-Lifecycle]] places both tokens in a lifecycle. [[18-Refresh-Token-Grant]] shows the grant in detail.

## What an access token represents

An access token is a piece of data that represents an authorization decision made by the authorization server. It typically carries several pieces of information.

The issuer identifies the authorization server that created the token. The audience identifies the resource the token is intended for. The scope lists the permissions granted. The expiry states when the token stops being valid. The subject identifies the entity on whose behalf the client acts. In a user-delegated flow the subject is the resource owner. In the client credentials grant the subject is the client itself.

The token does not have to contain these values in readable form. An opaque token is a random string that the resource server resolves by calling the introspection endpoint. A structured token such as a JSON Web Token (JWT) carries them as claims that the resource server can read and verify. A claim is a named value in a signed data structure.

> [!important]+ An access token is not an ID token
>
> An access token authorizes an API call. It does not prove that a person authenticated. OpenID Connect defines a separate ID token for that purpose. Never use an access token to create a user session by itself.

## Access token properties

The following properties matter in almost every deployment.

Lifetime. Access tokens should be short-lived. A common range is minutes rather than hours. A short lifetime reduces the value of a stolen token. The exact value depends on the sensitivity of the API and the cost of refreshing.

Audience. A token should name the resource it is for. RFC 8707 defines a resource parameter that lets a client ask for a token bound to a specific resource. The authorization server places that value in the audience. Without audience restriction, a token minted for one API may be accepted by another API that trusts the same issuer.

Scope. The token should carry only the permissions that were granted. Scope names are defined by the service, not by RFC 6749. A resource server must check that the token contains the scope required by the endpoint.

Issuer. The token should identify its source. The resource server must compare the issuer with a configured expected value. This stops a malicious server from issuing tokens that a resource server would accept.

Transport. RFC 6750 recommends sending the token in the HTTP Authorization header with the Bearer scheme. A bearer token is usable by whoever holds it. TLS protects it in transit.

## Access token formats compared

| Property | Opaque token | Structured JWT |
|---|---|---|
| Readable content | None | Claims in JSON |
| Resource server check | Introspection call | Local signature verification |
| Revocation speed | Immediate at introspection service | Depends on short lifetime or revocation list |
| Network cost per call | Extra request | No extra request |
| Information leakage | Low | Claims are readable by anyone holding the token |
| Key management | Simpler | Requires key distribution and rotation |

Both formats are valid under RFC 6749. The choice is an engineering trade-off. [[35-JWT-vs-Opaque-Tradeoffs]] compares them in depth.

## What a refresh token represents

A refresh token is a credential that the client exchanges at the token endpoint for a new access token. It is issued alongside an access token in some grants. RFC 6749 does not require every token response to include one.

The refresh token has a longer lifetime than the access token. It may last for days, weeks, or until explicitly revoked. That longevity makes it more valuable to an attacker. For this reason RFC 9700 restricts how public clients may use it.

A refresh token is never sent to a resource server. It travels only over the back channel between client and authorization server. A client that accidentally sends a refresh token to an API has made a design error.

The refresh token may also carry a restricted scope set. RFC 6749 states that a refresh request must not include scopes that were not originally granted by the resource owner. A client cannot use refresh to escalate its permissions.

## Why refresh tokens exist

Without refresh tokens, an application would have to repeat the full authorization flow each time an access token expired. For a browser application that might mean redirecting the user every few minutes. That would be unusable.

The refresh token solves this by letting the client renew access silently. The user authenticates once. The client then keeps the session alive by exchanging the refresh token. If the user revokes consent or an administrator disables the account, the authorization server refuses the refresh. Access ends without waiting for the old access token to expire.

This design also allows short access token lifetimes. Short lifetimes are good for security because they limit replay windows. Refresh tokens make short lifetimes practical.

## Refresh token rotation

Rotation means issuing a new refresh token each time one is used. The old token is invalidated. The client must store the replacement. If an attacker steals a refresh token and uses it, the legitimate client will later present an invalid token. The authorization server can detect the reuse and revoke the whole token family.

RFC 9700 requires refresh tokens issued to public clients to be either sender-constrained or rotated. Sender-constraining binds the token to a client key. Rotation is easier to implement but requires careful storage and reuse detection. For confidential clients, sender-constraining is preferred where practical.

The diagram below shows the two token paths. The access token goes to the API. The refresh token stays on the connection to the authorization server.

```mermaid
flowchart TD
  AS["Authorization server"] -->|"issues access token and refresh token"| C["Client"]
  C -->|"access token in Authorization header"| RS["Resource server"]
  RS -->|"validates issuer, audience, scope, expiry"| V["Validation step"]
  C -->|"refresh token on back channel only"| AS
  AS -->|"new access token and rotated refresh token"| C
```

The diagram makes the separation visible. The resource server never sees the refresh token. When rotation is active, the return arrow from the authorization server carries a replacement refresh token as well as a new access token.

## Sender-constrained refresh tokens

A sender-constrained token cannot be used by a party that does not hold a specific key. RFC 9449 defines DPoP, which binds a token to a public key held by the client. RFC 8705 defines mutual TLS binding, which ties a token to a client certificate.

When a refresh token is sender-constrained, an attacker who reads it from storage cannot use it elsewhere. The attacker also needs the private key or the certificate. This is a strong defence for public clients, which cannot keep a secret. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] explains both mechanisms.

## Token storage guidance

Storage depends on the client type.

- Server-side web applications should keep tokens in a server-side store tied to the user session. The browser should hold only an opaque session cookie.
- Browser applications should keep access tokens in memory where possible. Persistent browser storage is exposed to script injection.
- Mobile applications should use platform key storage. Refresh tokens should be stored in secure storage provided by the operating system.
- Command-line tools should use the system credential store rather than plain files.

Never place a token in a URL. URLs appear in browser history, server logs, and referrer headers. RFC 6750 lists the query parameter method as a last resort for this reason.

## Practical example: handling a refresh response

The following Python example reads a token response and prepares a refresh request. It uses only the standard library. All values are synthetic or read from the environment.

```python
import json
import os
import urllib.parse
import urllib.request

token_url = os.environ["OAUTH_TOKEN_ENDPOINT"]
client_id = os.environ["OAUTH_CLIENT_ID"]
refresh_token = os.environ["OAUTH_REFRESH_TOKEN"]

body = urllib.parse.urlencode({
    "grant_type": "refresh_token",
    "refresh_token": refresh_token,
    "client_id": client_id,
}).encode("utf-8")

request = urllib.request.Request(token_url, data=body, method="POST")
request.add_header("Content-Type", "application/x-www-form-urlencoded")

with urllib.request.urlopen(request, timeout=5) as response:
    result = json.load(response)

access_token = result.get("access_token")
new_refresh = result.get("refresh_token", refresh_token)
print("access_token received:", bool(access_token))
print("expires_in:", result.get("expires_in"))
print("refresh rotated:", new_refresh != refresh_token)
```

Purpose: renew an access token with a refresh token and detect whether rotation occurred.

Prerequisites: Python 3 and a lab authorization server that supports the refresh token grant. Set the three environment variables before running.

Dependencies: none beyond the Python standard library.

Explanation: the script builds a form-encoded body with `grant_type=refresh_token` and the refresh token. It sends a POST request to the token endpoint. It parses the JSON response. It compares the old and new refresh token values to detect rotation. It prints only booleans and numeric lifetime, never the token values.

Expected output format: three lines reporting token presence, lifetime in seconds, and whether rotation happened. RFC 6749 uses `expires_in` as a number of seconds.

Error handling: `urllib.error.HTTPError` signals a rejected refresh. A common error value is `invalid_grant`, which may mean the token expired or was already used. With rotation, reuse indicates a possible compromise.

Security considerations: do not print token values, do not store them in shell history, and use HTTPS. A confidential client must also authenticate at the token endpoint.

Limitations: the example does not implement sender-constrained refresh tokens. It was not executed while writing this note, so no captured output is claimed. Treat the described output as illustrative.

## Token comparison

| Property | Access token | Refresh token |
|---|---|---|
| Presented to | Resource server | Authorization server |
| Purpose | Authorize an API call | Obtain a new access token |
| Typical lifetime | Minutes | Days or until revoked |
| Sent in browser redirect | No | No |
| Rotation required | Not applicable | Required for public clients by RFC 9700 |
| Sender constraint | Recommended | Required for public clients unless rotated |

## Common mistakes

A common error is treating the access token as a long-term session credential. Access tokens expire. A client that stores only an access token will force the user to sign in again too often. A client that stores only a refresh token but exposes it to script has a worse problem.

Another error is asking for new scopes during refresh. RFC 6749 forbids adding scopes that were not originally granted. If a client needs more permission, it must start a new authorization request so the user can decide.

A third error is logging token values. Logs are copied to support tickets, dashboards, and backups. Log a request identifier instead.

## How token lifetimes interact

The two token lifetimes are chosen together. If the access token lives for one hour and the refresh token lives for one day, a user who closes the application may still grant a full day of silent access when the application reopens. If the access token lives for five minutes and the refresh token lives for ten years, the client will refresh often but the long-lived credential becomes the real target for an attacker.

A sensible design sets the access token lifetime long enough to avoid constant refresh traffic but short enough to limit replay. Ten minutes is a common choice for APIs handling sensitive data. The refresh token lifetime should match the expected session length. A consumer application might keep a refresh token for weeks. A privileged administrative tool should use a much shorter value and require re-authentication more often.

Inactivity also matters. An authorization server can expire a refresh token after a period of non-use. This closes the gap for a stolen token that the attacker is afraid to use. Rotation with reuse detection is stronger because it turns any reuse into a signal.

Clients should refresh before the access token expires rather than after a failed call. A client that waits for a 401 response and then refreshes adds latency to the user's request. A client that refreshes early keeps a valid token available. The exact lead time depends on the token lifetime.

## Token issuance decisions at the authorization server

When the authorization server creates a token, it makes several decisions that later determine what the resource server will accept.

It decides which grant produced the token. A code flow with user consent produces a token whose subject is the user. A client credentials flow produces a token whose subject is the client. The resource server may treat these differently.

It decides the issuer value. This must be a stable, HTTPS-based identifier that matches the value in the server metadata. A resource server configured to expect one issuer will reject tokens bearing another.

It decides the audience. With RFC 8707, the audience comes from the resource parameter supplied by the client. Without it, the server uses a configured default for the client. An audience that is too broad weakens isolation between APIs.

It decides the scope set. The server must not grant a scope the client was not approved for. It may reduce the requested set. It returns the granted list so the client can adapt.

It decides the token format. A JWT can be verified locally but exposes claims to the holder. An opaque token keeps details private but requires introspection. The format is invisible to the grant protocol, which is why both are valid.

It decides expiry and, where applicable, the refresh token policy. RFC 9700 requires that public clients receive a sender-constrained refresh token or a rotated one. The server must also bind the refresh token to the client so that a different client cannot redeem it.

## Token validation at the resource server

Validation is the last line of defence before data is served. A resource server should perform the following checks in order.

1. Confirm that the token is present and uses the expected scheme. RFC 6750 recommends the Authorization header with Bearer.
2. Verify integrity. For a JWT, verify the signature with a key from the trusted issuer. For an opaque token, call introspection over TLS.
3. Check the issuer against a configured expected value.
4. Check the audience against this resource's identifier.
5. Check that the token is not expired and, if present, that it is already valid at the current time.
6. Check the required scope for the endpoint.
7. Apply object-level authorization for the specific record being accessed.

Steps three through six are easy to omit. Many tutorial implementations verify only the signature. A signed token from the wrong issuer, or a valid token intended for another API, would still pass such a check. [[39-Access-Token-Validation]] gives a complete validation routine.

## Practical example: a token response

The following JSON shows the shape of a typical token response. All values are synthetic strings. No real token is shown.

```json
{
  "access_token": "synthetic-access-value-do-not-use",
  "token_type": "Bearer",
  "expires_in": 600,
  "scope": "photos.read",
  "refresh_token": "synthetic-refresh-value-do-not-use"
}
```

Purpose: show the fields a client expects after a successful grant.

Explanation: `access_token` is presented to the API. `token_type` is normally Bearer under RFC 6750. `expires_in` is the lifetime in seconds. `scope` reports what was granted. `refresh_token` is present only when the authorization server issues one.

Expected use: store the access token in memory, store the refresh token in the appropriate protected store, and never display either value to the user.

Security considerations: the response body is sensitive. Do not write it to a terminal transcript or an application log. An error response uses different fields such as `error` and `error_description`.

Limitations: this is an illustrative structure, not captured output from a running server.

## Revocation and end of life

Tokens can end before their expiry. RFC 7009 defines a revocation endpoint where a client can tell the authorization server that a token is no longer needed. This is useful when a user signs out or removes a device.

For opaque tokens, revocation removes the server-side record, and introspection immediately reports the token as inactive. For JWTs, revocation is harder because the token carries its own validity data. Deployments either use short lifetimes or keep a revocation list that resource servers consult.

Consent revocation is different from token revocation. Removing a grant stops future token issuance. Existing access tokens may remain valid until they expire. A robust design keeps access token lifetimes short so that consent changes take effect quickly. See [[25-Token-Revocation]] for the full treatment.

## Tokens in a multi-service environment

When an organization runs many APIs, token handling becomes an operational problem. Each resource server must know which issuers it accepts, which audiences match its own identity, and which scopes map to its endpoints. If this configuration drifts, an API may reject valid tokens or accept tokens meant for another service.

A practical approach publishes a small configuration file per resource server. It lists the expected issuer, the expected audience, and the public key location. The resource server loads it at startup and refuses to serve traffic if configuration is missing. Key rotation is handled by fetching the published key set again when an unknown key identifier appears.

Clients also need discipline. A client that calls several APIs should obtain a separate access token for each one, using the resource parameter from RFC 8707. Reusing one token across APIs makes audience checks useless. A shared token also makes it impossible to revoke access to one API without affecting the others.

Refresh tokens in a multi-service environment should be scoped to a single client and audience. A client that needs access to two APIs should hold two refresh tokens rather than one broad token that can mint access for both. This limits the impact of a leak.

## Review questions

1. Which token is sent to a resource server, and which is sent only to the authorization server?
2. Why should an access token have a short lifetime?
3. What does RFC 9700 require for refresh tokens issued to public clients?
4. Why must a client check both audience and scope at the API?
5. What is the difference between token revocation and consent revocation?

## Reviewing token policy

A token policy should be written down and reviewed. It states the access token lifetime, refresh token lifetime, rotation rule, sender-constraining rule, audience rule, and storage rule for each client class. A review asks whether the lifetimes still match the risk of the data and whether the client classes are still accurate. See [[25-Access-Review-and-Certification]] for the general review process.

When a policy changes, old tokens may still follow the old rules. A deployment should record a policy version with each token or should simply wait for old tokens to expire. The second option is simpler and is one reason short lifetimes are valuable.

## Summary

Access tokens authorize API calls and should be short-lived and audience-restricted. Refresh tokens renew access without user interaction and must be protected more carefully. Public clients must receive sender-constrained or rotated refresh tokens under RFC 9700. Never send a refresh token to a resource server, never place tokens in URLs, and never store them in notes.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 7009: OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
