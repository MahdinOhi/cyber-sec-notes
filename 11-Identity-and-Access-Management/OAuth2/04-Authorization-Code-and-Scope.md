---
title: Authorization Code and Scope
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth2
  - authorization-code
  - scope
  - pkce
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 7636
  - RFC 9700
---

# Authorization Code and Scope

> [!info]+ Key idea
>
> An authorization code is a short-lived, single-use value that a client exchanges for tokens on the back channel. Scope is the named permission recorded in the resulting token. Together they let a client obtain exactly the access the user approved.

> [!important]+ Use PKCE with the authorization code
>
> RFC 9700 requires public clients to use PKCE and requires authorization servers to support it. The plain PKCE method MUST NOT be used. Only S256 is acceptable because it does not expose the verifier.

## Introduction

The authorization code grant is the central pattern of OAuth 2.0. It appears in web applications, mobile applications, desktop applications, and single-page applications. The pattern inserts an intermediate value between user approval and token issuance. That intermediate value is the authorization code.

Scope is the other half of the story. A code by itself says that some authorization happened. Scope says what was authorized. The authorization server uses scope when it builds the token. The resource server uses scope when it decides whether an operation is allowed.

This note explains the code, the exchange, and the scope model. [[14-Authorization-Code-Grant]] gives the complete grant sequence. [[15-PKCE]] explains the code protection mechanism. [[12-Scope-Enforcement]] explains enforcement at the resource server.

## What an authorization code is

An authorization code is a string issued by the authorization server after the resource owner grants access. It is delivered to the client through a browser redirect. The client then sends it to the token endpoint over a direct connection. RFC 6749 does not define the internal structure of the code. An implementation may use a random value stored in a database, or it may use a signed structure.

The code has several important properties.

It is short-lived. RFC 6749 recommends a maximum lifetime of ten minutes. Implementations often use a shorter value such as one minute. A short lifetime limits the value of an intercepted code.

It is single-use. The authorization server records that a code was redeemed and rejects a second attempt. Reuse detection can also trigger revocation of related tokens.

It is bound to a client. The authorization server remembers which client received the code. A different client that presents the code is rejected.

It is bound to a redirect URI. RFC 9700 requires exact string matching of redirect URIs. If the redirect URI in the token request differs from the one in the authorization request, the exchange fails.

It is protected by PKCE. The client proves that it initiated the request by presenting a verifier derived earlier. An attacker who observes the code in the browser cannot redeem it without the verifier.

## Why an intermediate code exists

One might ask why the authorization server does not simply return an access token in the redirect. That was the implicit grant, and RFC 9700 states that it SHOULD NOT be used.

The browser redirect travels through the front channel. It can be observed in browser history, proxy logs, and referrer headers. A redirect containing an access token exposes a directly usable credential. A redirect containing a code exposes only a value that requires a second step.

That second step happens on the back channel, where the client can authenticate. A confidential client presents its secret. A public client presents a PKCE verifier that never appeared in the request. Both cases give the authorization server a way to distinguish the real client from an attacker who merely saw the redirect.

The code therefore acts as a controlled hand-off. It proves that the authorization server made a decision, but it is not directly useful until the client proves who it is.

## The code exchange step by step

The following sequence is typical of a confidential web application.

1. The client registers with the authorization server and records its client identifier and redirect URI.
2. The client builds an authorization request. It includes the response type `code`, its client identifier, the redirect URI, the requested scopes, a state value, and a PKCE challenge.
3. The browser sends the request to the authorization endpoint.
4. The authorization server authenticates the resource owner and obtains consent.
5. The authorization server redirects the browser to the registered redirect URI with a `code` parameter and the echoed `state` parameter.
6. The client checks the state value and that the issuer matches the expected issuer when the `iss` parameter is present.
7. The client sends a POST request to the token endpoint. The body contains `grant_type=authorization_code`, the code, the redirect URI, and the PKCE verifier. A confidential client also authenticates.
8. The authorization server validates everything and returns an access token and optionally a refresh token.
9. The client uses the access token at the resource server.

Each step is a check point. Step 6 protects against cross-site request forgery. Step 7 protects the code. Step 8 applies the scope decision. See [[20-State-Parameter]] and [[21-Redirect-URI-Validation]] for the security details.

## Scope fundamentals

A scope is a string that names a permission. RFC 6749 describes scopes as space-separated, case-sensitive strings. The specification deliberately does not define their meaning. Each API defines its own vocabulary.

For example, a photo service might define `photos.read`, `photos.write`, and `photos.delete`. A calendar service might define `calendar.events.read` and `calendar.events.write`. A client requests a subset of these values. The authorization server decides which ones to grant. The token records the result.

Scope supports least privilege. Least privilege means giving a component only the access it needs. A printing service should receive read access to photos and nothing more. If that service is compromised, the attacker cannot delete photos with its token.

> [!note]+ Scopes are not groups and not roles
>
> A group is a collection of users. A role is a collection of permissions assigned to a user. A scope is a permission granted to a client for an API call. These concepts are related but not interchangeable. See [[12-Role-Based-Access-Control]] for role models.

## Scope syntax and naming

RFC 6749 allows any string that does not contain a space within a single scope value. Multiple scopes are separated by spaces. Because values are case-sensitive, `Photos.Read` and `photos.read` are different scopes. Most services use lowercase names with dots or colons as separators.

Good scope names are specific and stable. A name such as `read` is ambiguous when an API has many resource types. A name such as `reports.financial.read` is clearer. Services should document the meaning of each scope and the endpoints that require it.

Scope names should not encode identity attributes. A scope such as `user.is.admin` confuses authorization for the client with authorization for the user. The resource server should make object-level decisions using its own policy.

## Scope in the token response

When a client requests scopes, the authorization server may grant all, some, or none. If the request includes an invalid or unknown scope, RFC 6749 requires the authorization server to return an `invalid_scope` error. If the user approves a reduced set, the token response may include a `scope` parameter listing what was actually granted.

Clients must use the granted scope list rather than assuming the request was fully approved. A client that assumes full approval may show features that then fail at the API.

The resource server must check scope on every protected request. Checking only at login is not sufficient. See [[41-Scope-Checking]] for implementation patterns.

## Scope and audience together

Scope says what the token may do. Audience says where the token may be used. Both checks are required. A token with `photos.read` scope but an audience of the calendar API should be rejected by the photo API.

RFC 8707 defines the `resource` parameter. The client sends it in the authorization request to name the target resource. The authorization server records that value as the token audience. This prevents a token obtained for one API from being replayed at another API that shares the same authorization server. [[23-Token-Audience-and-Issuer]] explains the attack this prevents.

## Practical example: building an authorization request

The example below constructs an authorization request URL in Python. It uses only the standard library. All host names are reserved synthetic domains.

```python
import os
import urllib.parse

authorization_endpoint = os.environ["OAUTH_AUTHORIZATION_ENDPOINT"]
client_id = os.environ["OAUTH_CLIENT_ID"]
redirect_uri = os.environ["OAUTH_REDIRECT_URI"]

params = {
    "response_type": "code",
    "client_id": client_id,
    "redirect_uri": redirect_uri,
    "scope": "photos.read",
    "state": "synthetic-state-value-7f3c",
    "code_challenge": "syntheticS256ChallengeValue",
    "code_challenge_method": "S256",
    "resource": "https://albumcloud.synthetic.example/api",
}

url = authorization_endpoint + "?" + urllib.parse.urlencode(params)
print(url)
```

Purpose: produce the URL that sends the user's browser to the authorization endpoint.

Prerequisites: Python 3 and environment variables for the endpoint, client identifier, and redirect URI. Use a real state value and a real S256 challenge in a deployed client. The values shown are placeholders for illustration.

Dependencies: none beyond the Python standard library.

Explanation: `response_type=code` selects the authorization code grant. `redirect_uri` must match a registered value exactly. `scope` requests read access. `state` binds the response to this request. `code_challenge` and `code_challenge_method=S256` activate PKCE. `resource` asks the authorization server to bind the token audience to the photo API.

Expected output format: one URL line with encoded query parameters.

Error handling: if required environment variables are missing, Python raises a `KeyError`. A client should validate configuration at startup rather than at request time.

Security considerations: generate state and the PKCE verifier with a cryptographically secure random generator. Never reuse either value. Do not log the full URL if it contains sensitive parameters.

Limitations: the example does not generate the PKCE verifier or its challenge. It was not executed while writing this note, so no captured output is claimed. Treat the output description as illustrative.

## Common mistakes

A frequent mistake is relying on the implicit grant because it looks simpler. RFC 9700 states that it SHOULD NOT be used. The authorization code grant with PKCE is the correct choice for browser clients.

Another mistake is using the plain PKCE method. The plain method sends the verifier itself as the challenge. An attacker who reads the request can redeem the code. S256 sends only a hash of the verifier, so the verifier stays secret.

A third mistake is hardcoding scope strings in many places. Define scopes centrally and reuse the constants. A typo in a scope name produces an `invalid_scope` error or a silent loss of permission.

## Authorization request parameters in detail

The authorization request is a URL with query parameters. Each parameter has a precise role.

| Parameter | Required | Purpose |
|---|---|---|
| `response_type` | Yes | Must be `code` for this grant |
| `client_id` | Yes | Identifies the registered client |
| `redirect_uri` | Conditionally | Must match a registered URI exactly |
| `scope` | No | Requests permissions as a space-separated list |
| `state` | Recommended | Binds the response to the client's request |
| `code_challenge` | Required for PKCE | Derived from the verifier using S256 |
| `code_challenge_method` | Required for PKCE | Must be `S256` |
| `resource` | Recommended | Names the target resource per RFC 8707 |

If more than one redirect URI is registered, RFC 6749 requires the request to include one. If exactly one is registered, the parameter may be omitted. Modern clients include it in all cases so the behaviour is predictable.

The `state` value should be unpredictable and tied to the user's browser session. The client stores it before sending the request and compares it after the redirect. A client that uses a fixed value has no protection against cross-site request forgery. PKCE also provides binding for the code exchange, but state still protects the redirect itself.

The `resource` parameter may be repeated to request multiple resources. A deployment that uses one token per API usually sends a single value. The authorization server returns an `aud` claim that matches the resource indicator.

## Authorization response parameters

A successful response arrives as a redirect to the client's registered URI. It contains the following values.

- `code` is the authorization code. It is opaque to the client.
- `state` is the exact value the client sent earlier.
- `iss` is the issuer identifier when the authorization server follows RFC 9207.

The client must check the state value before using the code. It must also check the issuer when present. A mismatch means the response came from a different authorization server, which is a sign of a mix-up attack.

An error response uses `error` and `error_description` instead of a code. Common values include `access_denied` when the user refuses and `invalid_scope` when a requested scope is unknown. The client should present a clear message and stop the flow.

## Code injection and PKCE

Authorization code injection is an attack in which the adversary obtains a code issued to one client and injects it into a different client session. If the victim client redeems the injected code, it receives tokens that belong to the attacker's context. The client may then store data in the wrong account.

PKCE stops this because the code is bound to a challenge created by the original client. The attacker does not know the verifier. When the victim client redeems the injected code, it supplies its own verifier, which does not match. The authorization server rejects the exchange.

RFC 9700 requires PKCE for public clients and recommends it for confidential clients. It also requires authorization servers to support PKCE and to mitigate attempts to downgrade a request to a flow without PKCE. The only acceptable method is S256. The plain method sends the verifier directly and must not be used. [[15-PKCE]] computes the challenge and explains why hashing protects the verifier. [[26-Authorization-Code-Injection]] analyses the attack in detail.

## Scope approval and incremental authorization

The authorization server does not have to grant every requested scope. It may apply policy that denies a scope to a particular client. It may also ask the user to approve each scope separately. The token response reports the scopes actually granted.

Incremental authorization means asking for additional scopes only when the user reaches a feature that needs them. A document editor can request file read access at sign-in and request file write access only when the user edits a file. This keeps the initial grant small and gives the user better control.

Incremental authorization requires the client to repeat the authorization request with a larger scope set. The authorization server must combine the new scopes with the existing grant. It should not silently drop permissions already approved.

> [!note]+ Scope creep
>
> Scope creep happens when a client requests broad permissions because a feature might need them later. Each extra scope increases the impact of a token leak. Request the smallest set that works today.

## Resource indicators in practice

Consider two APIs at the same authorization server. One is a photo API and one is a billing API. A token minted for the photo API must not work at the billing API. Without an audience restriction, a resource server that checks only the signature and scope might accept it.

RFC 8707 solves this by letting the client send a `resource` value during authorization. The authorization server records that value in the token audience. The billing API checks that the audience matches its own identifier and rejects the photo token.

The client should send the resource indicator in both the authorization request and the refresh request when it refreshes. Otherwise the renewed token might receive a default audience that is too broad. [[34-Token-Expiration-and-Audience]] covers audience lifetime behaviour.

## Threat model for the code flow

A short threat model clarifies why the code flow has so many checks. The main asset is the access token. A secondary asset is the authorization code, because it can be exchanged for that token. A third asset is the PKCE verifier, because it authorizes the exchange.

The attacker can observe front-channel traffic. This covers browser history, proxy logs, and malicious script on the client page. The attacker may also control a browser redirect or operate a malicious client registered with the same authorization server. The attacker cannot read the client's server-side configuration or the PKCE verifier held in memory.

Against these capabilities, the code is short-lived and single-use. The verifier never appears in the front channel. The redirect URI must match exactly. The state value binds the response to the client's request. The issuer parameter identifies the server that replied. Together these measures reduce the value of anything the attacker can observe.

Residual risk remains. A fully compromised client device can read the verifier and the token. A malicious authorization server can issue tokens for its own purposes. RFC 9700 does not remove these risks; it defines the baseline that keeps ordinary attacks from succeeding.

## Scope design example

Consider a synthetic document service with three operations: listing document names, reading document content, and deleting documents. A naïve design defines one scope called `documents`. Every client that can list names can also delete content. A better design defines `documents.list`, `documents.read`, and `documents.delete`.

A reporting client requests `documents.list` and `documents.read`. A cleanup job requests `documents.delete` using client credentials. The authorization server can refuse to issue delete permission to public clients. The resource server checks the exact scope for each endpoint. A leaked reporting token cannot delete anything.

This example shows why scope design belongs in API design, not in client code. The service must publish the list of scopes and document which endpoints require each one.

## Error handling in the code flow

The authorization endpoint may return an error instead of a code. The client should handle these responses as first-class cases, not as unexpected failures. RFC 6749 defines standard error values.

`invalid_request` means a parameter is missing or malformed. The client should fix its request construction. `unauthorized_client` means the client is not registered for this response type. `access_denied` means the user refused. `unsupported_response_type` means the server does not support the requested response type. `invalid_scope` means a requested scope is not valid. `server_error` and `temporarily_unavailable` indicate server-side conditions.

The token endpoint also returns errors. `invalid_grant` is the most important for the code flow. It may mean the code expired, was already used, was issued to a different client, or failed the PKCE check. A client should not retry the same code. It should start a new authorization request.

A client should present errors to the user in plain language. It should never display raw error details that might include internal information. It should log a request identifier so support staff can correlate the event.

## Review questions

1. Why is an authorization code exchanged on the back channel rather than returned as a token?
2. Which response parameter binds the redirect to the client's request?
3. Why is the S256 PKCE method required instead of plain?
4. What should a client do if the granted scope list is smaller than the requested list?
5. How does a resource indicator prevent cross-API token replay?

## Testing the code flow safely

A lab test should use synthetic clients and a local authorization server. Record the authorization request, confirm that state and challenge are present, then capture the redirect and confirm the code is single-use. Redeem it once and attempt a second redemption; the second must fail with `invalid_grant`. Repeat with a modified verifier to confirm the PKCE check. Finally, use a modified redirect URI to confirm exact matching. These four negative tests cover the main defences without touching a real system.

## Practical scope audit

A small audit script can compare requested scopes with granted scopes in synthetic logs. A mismatch may indicate a policy that silently reduces permissions. A client that repeatedly requests a scope it never receives should update its configuration. An audit should also confirm that no scope outside the registered set was ever granted.

## Security reminder for scope values

A scope value is a permission, not a fact about the user. A client that receives `photos.read` knows what it may attempt. It does not know who the user is or whether the user is an administrator. Identity information requires OpenID Connect. This distinction prevents many broken authorization designs.

## Summary

The authorization code is a short-lived, single-use hand-off value exchanged on the back channel. Scope is the named permission granted by the user and recorded in the token. Use PKCE with S256, request only the scopes needed, check audience as well as scope, and never assume a requested scope was granted.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Response Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
