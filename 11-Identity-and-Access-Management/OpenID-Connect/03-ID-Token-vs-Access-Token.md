---
title: ID Token vs Access Token
module: Identity and Access Management
category: OpenID Connect
difficulty: Beginner
tags:
  - openid-connect
  - id-token
  - access-token
  - jwt
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 RFC 6749
---

# ID Token vs Access Token

> [!info]+ Key idea
>
> An ID token proves that an authentication event happened. An access token authorizes access to a protected resource. They have different audiences, different contents, and different validation rules. Never use one in place of the other.

## Why this distinction matters

A token response from an OpenID Connect token endpoint usually contains two tokens. They arrive in the same JSON object. They look similar. They are not interchangeable.

Confusing them is one of the most damaging errors in identity engineering. An application that treats an access token as proof of login accepts a token that says nothing about authentication. An API that accepts an ID token as a bearer credential may grant access to the wrong party.

This note separates the two tokens. It defines their purposes, structures, audiences, lifetimes, and validation rules. It also shows how the protocol links them when both are issued.

## Definition of the ID token

The ID token is a JSON Web Token, shortened to JWT, that contains claims about the authentication of an end user by an authorization server. It is the primary extension that OpenID Connect makes to OAuth 2.0 to enable end-user authentication.

The ID token must be signed using JSON Web Signature, shortened to JWS. It may also be signed and then encrypted using JWS and JSON Web Encryption, shortened to JWE. If encryption is used, the order is fixed. Sign first, then encrypt. The result is a nested JWT.

Every ID token carries five required claims.

- `iss`. The issuer identifier. It is a case-sensitive HTTPS URL with no query or fragment.
- `sub`. The subject identifier. It is locally unique and never reassigned at the issuer. It must not exceed 255 ASCII characters.
- `aud`. The audiences. It must contain the client identifier of the relying party.
- `exp`. The expiration time. The relying party must not accept the token on or after this time.
- `iat`. The time at which the token was issued.

Other claims appear when conditions require them. The `nonce` claim appears when a nonce was sent in the authentication request. The `auth_time` claim appears when `max_age` was requested or when `auth_time` was requested as an essential claim. The `acr`, `amr`, `at_hash`, `c_hash`, and `s_hash` claims are optional.

The ID token is meant for the client. Its audience is the relying party. It is not meant for a resource API.

> [!important]+ ID token lifetime
>
> The expiration time of an ID token is unrelated to the lifetime of the login session between the relying party and the provider. A short-lived ID token does not force a short session. A long session does not extend an expired ID token.

## Definition of the access token

An access token is a token used to access protected resources. OAuth 2.0 defines it. The token represents an authorization grant. It says that a client may act on behalf of a resource owner within a scope.

OpenID Connect does not change the access token definition. The token may be a JWT. It may be an opaque string. The specification does not require a format. When the token is a JWT, a relying party must not assume that it is an ID token.

The access token is meant for a resource server. In OpenID Connect, the simplest resource server is the UserInfo endpoint. An access token presented to UserInfo returns claims about the user. The same access token may be accepted by other APIs if the scope permits.

The audience of an access token is a resource server, not the client. Some providers place a resource identifier in the `aud` claim. RFC 8707 defines resource indicators for OAuth 2.0. The relying party should request the audience it needs when the provider supports that feature.

Bearer access tokens are defined in RFC 6750. A bearer token is usable by anyone who holds it. Possession is the credential. This is why TLS and secure storage matter.

## Side-by-side comparison

| Property | ID token | Access token |
|---|---|---|
| Main purpose | Prove authentication | Authorize resource access |
| Defined by | OpenID Connect Core | OAuth 2.0 RFC 6749 |
| Format | JWT, signed and optionally encrypted | Any format, often JWT or opaque |
| Primary audience | Relying Party client identifier | Resource server or UserInfo endpoint |
| Required claims | `iss`, `sub`, `aud`, `exp`, `iat` | No standard claim set |
| Typical lifetime | Minutes | Minutes to hours, policy dependent |
| Sent to UserInfo | No | Yes |
| Sent to a business API | No | Yes |
| Proves user presence | Yes, with `auth_time` context | No |
| Can be refreshed | A new ID token may be issued on refresh | Yes, through refresh token |
| Validation focus | Signature, issuer, audience, time, nonce | Signature or introspection, audience, scope, time |

The table leads to one rule. Use the ID token to establish who logged in. Use the access token to call an API.

## Where the tokens appear

The flow decides where tokens are returned. The next diagram shows the common Authorization Code flow. Both tokens come from the token endpoint over the back channel.

```mermaid
flowchart TD
  A["Authorization request with openid scope"] --> B["OpenID Provider authenticates user"]
  B --> C["Authorization code returned to callback"]
  C --> D["Token endpoint receives code and client auth"]
  D --> E["ID token issued for relying party"]
  D --> F["Access token issued for resource server"]
  E --> G["Relying Party validates authentication proof"]
  F --> H["Relying Party calls UserInfo or API"]
  H --> I["Resource server checks access token"]
```

Read the diagram carefully.

- Both tokens are created by the same endpoint in this flow.
- The ID token travels to the RP and stops there.
- The access token travels to a resource server.
- Validation happens in two different places. The RP validates the ID token. The resource server validates the access token.

In the Implicit and Hybrid flows, tokens may come from the authorization endpoint through the browser. Those flows carry more exposure. Current guidance discourages their use. See [[16-Hybrid-Flow]] and [[17-Implicit-Flow-Legacy-Status]].

## Full flow showing both token paths

The sequence diagram below repeats the complete authentication flow. It highlights the two token paths and the hash claims that link them in front-channel responses.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider
  participant RS as UserInfo or API

  U->>RP: Request login
  RP->>U: Redirect with openid scope state and nonce
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with authorization code
  RP->>OP: Token request with code
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token issuer audience time nonce
  RP->>RS: Request with bearer access token
  RS->>RS: Validate access token and scope
  RS->>RP: Return resource or claims
  RP->>U: Establish local session
```

The resource server never receives the ID token in this flow. The RP never needs the access token for authentication. Each party uses the right token.

## How the tokens are linked

OpenID Connect defines hash claims for cases where tokens are delivered through the front channel. They bind a front-channel value to a signed ID token.

The `at_hash` claim carries an access token hash. It appears when an access token is issued from the authorization endpoint. The value is the base64url encoding of the left-most half of the SHA-256 hash of the ASCII representation of the access token.

The `c_hash` claim carries an authorization code hash. It appears when a code is issued from the authorization endpoint. The same hashing rule applies to the code value.

The `s_hash` claim carries a state hash. It appears in certain hybrid responses. It binds the state value to the signed token.

A relying party that receives a token through the front channel should compute the hash and compare it with the claim. A mismatch means the response was altered. In the Authorization Code flow, both tokens come from the token endpoint, so these claims are normally absent.

> [!note]+ Hashes are not secrets by themselves
>
> A hash binds two values. It does not hide either value. The security comes from the signature over the ID token that contains the hash.

## Validation rules compared

### ID token validation

The relying party must perform these checks.

1. If the token is encrypted, decrypt it with the agreed keys.
2. Verify the signature with a key from the trusted `jwks_uri`.
3. Confirm that the `iss` claim exactly matches the expected issuer.
4. Confirm that the `aud` claim contains this client identifier.
5. Confirm that the current time is before `exp`, with only small bounded leeway.
6. Check `iat` for extreme or impossible values.
7. Compare `nonce` with the stored nonce when one was sent.
8. Check `auth_time` and `acr` when the request required them.
9. Verify `at_hash` or `c_hash` when the token came from the front channel with those values.
10. Reject the token if any check fails.

See [[27-ID-Token-Validation-Steps]] for the full checklist.

### Access token validation

The resource server performs these checks.

1. If the token is a JWT, verify its signature using the issuer keys or a trusted key.
2. Confirm that the issuer is expected.
3. Confirm that the audience includes this resource server. A resource indicator may help here.
4. Confirm that the token is not expired.
5. Confirm that the scope covers the requested operation.
6. If the token is opaque, call the token introspection endpoint.
7. Apply sender-constraint checks when the token is bound to a key or a certificate.

OAuth 2.0 does not impose one token format. A resource server must know the provider's token policy. See `OAuth2/39-Access-Token-Validation.md` and `OAuth2/33-Token-Introspection.md`.

## Token issuance by flow

The flow determines where each token appears. The following table summarises the differences.

| Flow | ID token from authorization endpoint | Access token from authorization endpoint | Tokens from token endpoint | Refresh token possible |
|---|---|---|---|---|
| Authorization Code | No | No | Yes | Yes |
| Implicit | Yes | Yes | No | No |
| Hybrid with code and ID token | Yes | No | Yes | Yes |
| Hybrid with code and token | No | Yes | Yes | Yes |
| Hybrid with all values | Yes | Yes | Yes | Yes |

The Authorization Code flow keeps both tokens away from the browser. This is the main reason it is recommended. A token that appears in a URL may be stored in browser history, proxy logs, or referrer headers. A token that appears only in a POST response body from a server-to-server call has a much smaller exposure.

In the Hybrid flow, an ID token may arrive early through the front channel. The client can validate it before it exchanges the code. This gives an early signal about the authenticated user. It also means the client must handle fragment parsing and hash validation. Those tasks add complexity and risk.

The Implicit flow returns all tokens through the browser. Current OAuth security guidance says the implicit grant should not be used. OpenID Connect still defines it for compatibility. New applications should not choose it.

> [!note]+ Refresh tokens and ID tokens
>
> A token response from a refresh request may contain a new ID token. That token is still an ID token. It still needs full validation. It is not automatically trusted because it came from a refresh grant.

## Worked HTTP example of a token response

The following exchange is illustrative. It uses synthetic values. It is not captured output from a real provider.

The client sends a code and authenticates with HTTP Basic credentials. The credentials shown are a placeholder string, not a real secret.

```http
POST /connect/token HTTP/1.1
Host: idp.example.test
Content-Type: application/x-www-form-urlencoded
Authorization: Basic c3ludGhldGljLXJwLW9uZTpwbGFjZWhvbGRlcg==

grant_type=authorization_code&code=synthetic-code-7f3a&redirect_uri=https%3A%2F%2Frp.example.test%2Fcallback
```

The provider responds with both tokens.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "synthetic-access-token-value",
  "token_type": "Bearer",
  "expires_in": 300,
  "id_token": "eyJhbGciOiJSUzI1NiJ9.synthetic-payload.synthetic-signature",
  "scope": "openid profile email"
}
```

Explanation of the exchange.

- The `grant_type` is `authorization_code`.
- The code is single use. A second request with the same code fails.
- The redirect URI in the token request must exactly match the one used in the authorization request. This stops code injection.
- The `Cache-Control: no-store` header tells intermediaries not to keep the response.
- The access token is opaque in this example. The client must not try to read it as a JWT.
- The ID token has three parts. The client validates the signature before it trusts the payload.
- The `scope` value tells the client which claims may be available from UserInfo.

A failure response uses an error object. A typical example follows.

```json
{
  "error": "invalid_grant",
  "error_description": "Authorization code is invalid or expired"
}
```

The client must treat any error as a failed login. It must not continue with partially received tokens.

## Security analysis

### Assets

The ID token reveals identity and authentication context. It may contain profile claims. Exposure is a privacy issue. It can also enable replay if the nonce check is weak.

The access token grants resource access. Exposure is a direct authorization issue. A bearer access token can be used by any party that captures it.

### Threats and mitigations

| Threat | Token | Mitigation |
|---|---|---|
| Token substitution at the client | ID token | Validate issuer and audience for every login |
| Access token used as login proof | Access token | Accept only validated ID tokens for authentication |
| ID token sent to an API | ID token | API validates audience and token type |
| Cross-JWT confusion | Both | Require explicit type where supported and validate context |
| Token leakage in URL | Both | Use POST or fragment handling and never log URLs with tokens |
| Replay of old token | ID token | Nonce and expiry checks |
| Bearer token theft | Access token | TLS, short lifetime, sender constraining |

Residual risk exists. A bearer token stolen from a client can be used until expiry. Short lifetimes and rotation reduce the window. Sender-constrained tokens reduce the value of theft. See `OAuth2/29-Sender-Constrained-Tokens-DPoP-mTLS.md`.

> [!warning]+ Never decode and trust
>
> Base64url is an encoding, not a confidentiality control. A crafted JWT can contain any payload. Only a verified signature plus claim validation establishes trust.

## Practical example: inspecting a synthetic token response

The following Python code parses a token response and separates the two tokens. It uses a synthetic response. It does not validate signatures. The purpose is to show field handling, not to provide production validation.

Purpose. Show how a relying party reads the token endpoint response without mixing token roles.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only. A production system should use a maintained JWT library such as PyJWT or Authlib.

Installation. No install step for this example.

```python
import json
import os

token_response = json.loads(os.environ.get(
    "SYNTHETIC_TOKEN_RESPONSE",
    '{"access_token":"opaque-access-value",'
    '"token_type":"Bearer","expires_in":300,'
    '"id_token":"header.payload.signature",'
    '"scope":"openid profile email"}'
))

id_token = token_response.get("id_token")
access_token = token_response.get("access_token")
token_type = token_response.get("token_type")

if not id_token:
    raise RuntimeError("No ID token. OpenID Connect authentication failed")
if not access_token:
    raise RuntimeError("No access token. UserInfo may be unavailable")
if token_type.lower() != "bearer":
    raise RuntimeError("Unexpected token type")

print("ID token present:", bool(id_token))
print("Access token present:", bool(access_token))
print("Expires in seconds:", token_response.get("expires_in"))
print("Scopes:", token_response.get("scope"))
```

Explanation of the code.

- The response comes from an environment variable with a synthetic default. No real token appears.
- The code requires an ID token. A plain OAuth 2.0 response may omit it. An OpenID Connect login requires it.
- The access token is optional in the sense that a login can succeed without UserInfo access. Most deployments still issue one.
- The token type is checked. Bearer is the common type.
- The script prints presence flags, not values. Printing raw tokens would leak credentials.

Execution.

```bash
python3 inspect_token_response.py
```

Expected output format. Four lines of plain text. Illustrative output follows. It is not captured output.

```text
ID token present: True
Access token present: True
Expires in seconds: 300
Scopes: openid profile email
```

Error handling. Missing fields raise `RuntimeError`. A production client treats these as authentication failure and stops the login.

Security considerations. Never print token values. Never persist tokens in application logs. Store tokens only as long as needed. Prefer memory for short-lived values.

Limitations. This code does not verify the ID token signature. It does not call UserInfo. It does not check expiry against the current time. Code status: NOT_TESTED in this note.

Testing. Run once with the default. Run again with the environment variable set to a response that omits `id_token`. Confirm the error is raised.

## Common mistakes and misconceptions

Mistake one. Sending the ID token to a business API as a bearer credential. The API expects an access token with its own audience.

Mistake two. Reading `sub` from an access token and treating the user as logged in. The access token may not even be a JWT.

Mistake three. Assuming both tokens have the same lifetime. They are independent. ID token expiry is about the authentication statement. Access token expiry is about resource access.

Mistake four. Assuming `aud` means the same thing in both tokens. The ID token audience is the client. The access token audience is the resource.

Mistake five. Using a JWT access token from one API at another API. Audience checking exists to stop this.

Mistake six. Forgetting that a token response from the refresh grant may contain a new ID token. That new ID token still needs validation. See [[18-Refresh-Token-Usage]].

## Advanced considerations

Token design is a policy decision. Short access tokens reduce theft impact. Long refresh tokens improve user experience. The combination requires rotation and careful storage.

Resource indicators let a client request an access token for a specific resource. This narrows audience and reduces cross-API use. A provider that supports RFC 8707 should be used in multi-API systems.

Sender-constrained tokens bind a token to a client key. DPoP and mutual TLS are the two standard approaches. A stolen token then cannot be replayed without the key. See `OAuth2/29-Sender-Constrained-Tokens-DPoP-mTLS.md`.

In large systems, ID tokens are sometimes exchanged for access tokens at a downstream service. This must not be done by trusting the ID token alone. A token exchange follows defined rules and validates the subject token first. See `OAuth2/37-Token-Exchange.md`.

Audit logs should record token type, issuer, audience, and validation result. They should not record token values. A log of validation failures is far more useful than a log of successes.

## Design decisions for application developers

Four decisions recur in real projects. The right answer follows from the token roles.

Decision one. Where to store the tokens. The ID token is usually needed only during login. Process it, validate it, extract the subject, and discard it. The access token is needed for API calls. Keep it in memory for the lifetime of the session. A refresh token may need longer storage. Use a secure server-side store.

Decision two. What to put in the local session. Store the issuer and subject, not the raw tokens. A session key of issuer plus subject is stable and privacy-preserving. If the application needs claims, store only the approved values.

Decision three. How to call downstream services. Use the access token for the API it was issued for. If the API needs identity, it should validate the access token and read its own token design. Do not forward the ID token as a credential.

Decision four. What to do on expiry. An expired access token is refreshed. An expired ID token is not reused. If the application needs a fresh authentication statement, it can use `prompt=none` or a refresh grant that returns a new ID token. Both paths require validation.

These decisions keep the token roles clear. Confusion usually begins when one token is stored and reused for the other token's job.

## Summary

The ID token is authentication proof for the relying party. The access token is an authorization credential for a resource server. They differ in purpose, format rules, audience, lifetime, and validation. Hash claims link them when both travel through the front channel. Use each token only for its intended purpose.

The next note explains claims and the UserInfo endpoint.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. October 2012. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [JSON Web Signature, RFC 7515](https://www.rfc-editor.org/rfc/rfc7515) — IETF. May 2015. Accessed 2026-11-27.
- [Resource Indicators for OAuth 2.0, RFC 8707](https://www.rfc-editor.org/rfc/rfc8707) — IETF. November 2019. Accessed 2026-11-27.
- [OAuth 2.0 Token Exchange, RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) — IETF. January 2020. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
