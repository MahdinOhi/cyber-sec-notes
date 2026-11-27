---
title: OpenID Connect Fundamentals
module: Identity and Access Management
category: OpenID Connect
difficulty: Beginner
tags:
  - openid-connect
  - oidc
  - identity-layer
  - authentication
  - id-token
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OAuth 2.0 RFC 6749
---

# OpenID Connect Fundamentals

> [!info]+ Key idea
>
> OpenID Connect is an identity layer built on top of OAuth 2.0. It lets a client learn who a user is and receive proof of that authentication, while OAuth 2.0 alone only provides delegated access to resources.

## Why this note exists

A new reader often meets two names at the same time: OAuth 2.0 and OpenID Connect. The names sound similar. The protocols solve different problems. This note separates them. It explains what OpenID Connect adds, why the addition exists, and how the pieces fit together.

By the end of this note you should be able to answer four questions. What is OpenID Connect? Why is it not the same as OAuth 2.0? What does it give to an application? Where does it sit in a wider identity system?

## Definition

OpenID Connect 1.0 is an identity layer on top of the OAuth 2.0 protocol. The OpenID Foundation publishes the specification. The current core document is OpenID Connect Core 1.0, incorporating errata set 2, dated 15 December 2023.

The specification states the purpose directly. It enables clients to verify the identity of an end user based on the authentication performed by an authorization server. It also lets clients obtain basic profile information about the end user in an interoperable and REST-like manner.

Two terms need explanation at once.

- A client is an application that wants to know who the user is. In OpenID Connect this client has a special name. It is a Relying Party, shortened to RP.
- An authorization server that can authenticate users and issue identity information also has a special name. It is an OpenID Provider, shortened to OP.

The word "relying" matters. The RP relies on the OP to perform authentication. The RP does not collect the password itself. The RP trusts a signed statement from the OP. That trust is the centre of the protocol.

> [!important]+ OAuth 2.0 is not an authentication protocol
>
> OAuth 2.0 is an authorization framework. It answers the question "what may this application do on behalf of a user?" It does not define how the application learns who the user is. OpenID Connect adds that missing piece. Never describe OAuth 2.0 alone as authentication.

## The problem OpenID Connect solves

OAuth 2.0 defines a framework for third-party applications to obtain limited access to HTTP resources. It defines access tokens and refresh tokens. It defines authorization endpoints and token endpoints. It does not define a standard way to tell the application about the authentication event.

Without a profile on top of OAuth 2.0, the framework cannot provide information about the authentication of an end user. An application may hold an access token that can read a calendar. That token does not say who the user is. It does not say when the user logged in. It does not say which method the user used to log in.

Before OpenID Connect, developers invented their own solutions. Some called a custom API with the access token and guessed the response shape. Others placed a user identifier in a non-standard token claim. These approaches did not interoperate. They also created security gaps. A custom endpoint might accept any token. A custom claim might not be protected by a signature.

OpenID Connect fixes this with three ideas.

1. It adds a standard scope value called `openid`. This value requests an authentication event.
2. It defines a standard token called an ID token. This token carries claims about the authentication.
3. It defines a standard endpoint called UserInfo. This endpoint returns profile claims about the user.

The `openid` scope is the switch. When an authorization request contains `openid`, the request becomes an OpenID Connect authentication request. When the scope is absent, the request is a plain OAuth 2.0 authorization request. The specification says that behaviour is then entirely unspecified from an OpenID Connect point of view.

## A short history

Understanding the history prevents confusion about current guidance.

OpenID 1.0 and OpenID 2.0 came first. They were dedicated authentication protocols. They used identifiers such as URLs and used extensions such as PAPE for authentication policy. They did not share code with OAuth 2.0.

OAuth 2.0 was published as RFC 6749 in October 2012. It became the dominant delegation framework. It deliberately left authentication out of scope.

OpenID Connect was published as a final specification in February 2014. It chose a different path from OpenID 2.0. Instead of building a separate protocol, it built a thin identity layer on OAuth 2.0. This choice let one authorization server serve both authorization and authentication. It also let existing OAuth 2.0 infrastructure carry identity.

Errata set 1 followed in November 2014. Errata set 2 followed in December 2023. The related Discovery, Registration, and logout specifications also received updated versions. A careful reader cites the version that matters for a deployment.

> [!note]+ Version awareness
>
> Some older documents reference the November 2014 text. The concepts did not change. Some security guidance did. Always state the specification version when a difference matters.

## Core terminology

The following table defines the words used throughout this domain. Learn these before reading the flow notes.

| Term | Meaning |
|---|---|
| End user | The human participant who authenticates. |
| User agent | The browser that carries the requests and responses. |
| Relying Party, RP | The client application that requests authentication and claims. |
| OpenID Provider, OP | The authorization server that authenticates the end user and issues tokens. |
| Issuer | The entity that issues a set of claims. The OP is the issuer of ID tokens. |
| Issuer Identifier | A case-sensitive HTTPS URL that identifies the issuer. It has no query or fragment. |
| Subject Identifier | A locally unique, never reassigned identifier for the end user at the issuer. |
| ID token | A JWT that contains claims about the authentication event. |
| Access token | A token that authorizes access to a protected resource. |
| Claim | A piece of information asserted about an entity. |
| Authentication request | An OAuth 2.0 authorization request with OpenID Connect extensions. |
| UserInfo Endpoint | A protected resource that returns claims about the end user. |
| Response type | A value that selects the protocol flow. |

Two distinctions need emphasis.

First, the subject identifier is not the username. It is an opaque string chosen by the issuer. It must not exceed 255 ASCII characters. It is case-sensitive. Applications should treat it as a key, not as display text.

Second, the issuer identifier is not the same as the authorization endpoint. The issuer is the identity of the provider. The endpoint is a URL used to perform a step. A single issuer advertises several endpoints through discovery.

## The abstract five-step flow

OpenID Connect Core describes the protocol in five abstract steps. The steps are simple. The details live in the flows.

```mermaid
flowchart TD
  A["Relying Party sends authentication request"] --> B["OpenID Provider authenticates end user"]
  B --> C["OpenID Provider obtains authorization"]
  C --> D["OpenID Provider returns ID token and usually access token"]
  D --> E["Relying Party calls UserInfo with access token"]
  E --> F["UserInfo returns claims about end user"]
```

The diagram shows the main path. Step one is a redirect through the browser. Step two may involve a password, a passkey, or a multi-factor method. Step three is consent. Step four returns tokens. Steps five and six are optional. The RP calls UserInfo only when it needs profile data.

Three points make the diagram accurate.

- The OP performs authentication. The RP does not see the user's password.
- The ID token is the proof of authentication. The access token is the key to UserInfo.
- Consent is separate from authentication. A user may be logged in and still need to approve a new client.

## Full authentication flow with message detail

The abstract diagram hides the browser and the back channel. The next diagram shows the complete Authorization Code flow. This is the recommended flow for most applications.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected page
  RP->>U: Redirect to authorization endpoint
  U->>OP: GET authorization request with openid scope
  OP->>U: Authenticate user and obtain consent
  U->>RP: Redirect to callback with authorization code and state
  RP->>OP: POST token endpoint with code and client credentials
  OP->>RP: Return ID token access token and optional refresh token
  RP->>RP: Validate ID token signature and claims
  RP->>OP: GET UserInfo with access token
  OP->>RP: Return profile claims
  RP->>U: Create local session and show page
```

Read the diagram in order.

1. The user asks the RP for a page that needs login.
2. The RP builds an authentication request. The request contains `scope=openid`, a client identifier, a redirect URI, a response type, and state.
3. The browser sends the request to the OP authorization endpoint.
4. The OP authenticates the user. It may show a login page. It may reuse an existing session. It obtains consent when needed.
5. The OP redirects the browser back to the RP with an authorization code. The code is a short-lived, one-time value.
6. The RP sends the code to the token endpoint over a server-to-server connection. It authenticates itself with client credentials.
7. The OP returns an ID token, an access token, and possibly a refresh token.
8. The RP validates the ID token. Validation is mandatory. Decoding is not validation. See [[27-ID-Token-Validation-Steps]].
9. The RP may call UserInfo with the access token to obtain more claims.
10. The RP creates its own application session and serves the page.

Notice the two channels. The front channel carries the browser redirects. The back channel carries the token exchange. Tokens stay out of the browser in this flow. That is a major security benefit.

The full flow appears again in [[14-Authorization-Code-Flow]] and [[15-Authorization-Code-with-PKCE]] with parameter detail.

## What OpenID Connect adds to OAuth 2.0

The following table compares the two protocols. Keep this table in memory. It prevents a common design error.

| Question | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Main purpose | Delegated authorization | Authentication plus delegated authorization |
| Defines identity of user | No | Yes, through ID token and UserInfo |
| Defines authentication event | No | Yes, through ID token claims |
| Required scope | Not defined | `openid` |
| Standard identity token | No | ID token as JWT |
| Standard profile endpoint | No | UserInfo Endpoint |
| Standard discovery | RFC 8414 metadata | `/.well-known/openid-configuration` |
| Standard logout | No base definition | RP-initiated, front-channel, back-channel |
| Client role | OAuth client | Relying Party |
| Server role | Authorization server | OpenID Provider |

OAuth 2.0 remains inside OpenID Connect. The OP is an authorization server. The RP is a client. The token endpoint and authorization endpoint are OAuth 2.0 endpoints. The ID token is an addition carried in the OAuth 2.0 token response.

This layering explains an important rule. An access token from a plain OAuth 2.0 flow is not proof of authentication. It only grants access. Only a validated ID token proves that an authentication event happened.

## The building blocks

OpenID Connect is a small set of cooperating parts. Each part has a dedicated note in this domain.

### The ID token

The ID token is a JSON Web Token, shortened to JWT. A JWT is a compact, URL-safe way to carry a set of claims. The ID token must be signed with JSON Web Signature, shortened to JWS. It may also be encrypted with JSON Web Encryption, shortened to JWE. If encryption is used, the token is signed first and encrypted second.

Required claims in every ID token are `iss`, `sub`, `aud`, `exp`, and `iat`. The `nonce` claim appears when a nonce was sent in the request. The `auth_time` claim appears when `max_age` was used or when `auth_time` was requested as an essential claim. See [[03-ID-Token-vs-Access-Token]] and [[25-Nonce-and-Auth-Time]].

### The UserInfo endpoint

The UserInfo endpoint is a protected resource. The RP presents an access token. The endpoint returns claims such as name and email. The response is normally a JSON object. It may be a signed JWT. The `sub` claim in the response must match the `sub` claim in the ID token. See [[04-Claims-and-UserInfo]] and [[10-UserInfo-Endpoint]].

### Discovery

An RP needs to know where the endpoints live. Discovery publishes that information at `/.well-known/openid-configuration` under the issuer URL. The document is JSON. It includes the authorization endpoint, token endpoint, UserInfo endpoint, and `jwks_uri`. See [[06-Discovery-and-Dynamic-Registration]] and [[07-Provider-Metadata-and-Discovery]].

### Keys and signatures

The OP signs ID tokens with a private key. The RP verifies with the public key. The public keys are published at the `jwks_uri` as a JSON Web Key Set. The RP caches those keys and refreshes them when a new key identifier appears. See [[08-JWKS-Endpoint]].

### Client registration

Before a flow can start, the RP must be registered at the OP. Registration supplies the redirect URIs and other client metadata. Registration may be manual or dynamic. See [[12-Client-Registration]].

### Scopes and claims

Scopes request sets of claims. The `profile` scope requests profile claims. The `email` scope requests email claims. The `address` scope requests address claims. The `phone` scope requests phone claims. The `offline_access` scope requests a refresh token. The `claims` request parameter can request individual claims with specific properties. See [[04-Claims-and-UserInfo]].

## Security foundations

OpenID Connect relies on several security controls.

- TLS protects every endpoint. The specification requires TLS support. The RP must check the server certificate against the issuer URL.
- The issuer URL must match exactly. The value in the discovery document must match the URL used to fetch it. The `iss` claim in the ID token must match the same value.
- The audience must match. The `aud` claim must contain the RP's client identifier.
- The signature must verify. The RP must use a key from the trusted `jwks_uri`.
- The token must be current. The RP must check `exp` and, where relevant, `iat`.
- The nonce must match. When a nonce was sent, the RP must compare it with the `nonce` claim.
- The redirect URI must match exactly. The specification requires simple string comparison with a registered value.

> [!warning]+ Decoding is not validation
>
> Base64url encoding is not encryption. Anyone can read a JWT payload. Anyone can craft a JWT with chosen claims. A token is trustworthy only after signature verification and claim validation against the current request context. Never make an access decision from raw decoded claims.

The threat model is covered in more depth in the security notes of this domain. Cross-JWT confusion, algorithm confusion, and key substitution are real attacks. See [[29-Signature-and-Algorithm-Confusion]] and [[30-Key-Substitution]].

## Practical example: reading a discovery document

The following Python example fetches a discovery document and prints selected fields. It uses only the standard library. It is useful for a first lab check against a local provider.

Purpose. Verify that a local OP publishes the expected endpoints.

Prerequisites. Python 3.9 or later. A local OP reachable over HTTPS. Network access to the issuer URL.

Dependencies. No third-party packages are required. The `urllib` and `json` modules are in the standard library.

Installation. No install step. Confirm the interpreter with `python3 --version`.

```python
import json
import os
import urllib.request

issuer = os.environ.get("OIDC_ISSUER", "https://idp.example.test")
url = issuer.rstrip("/") + "/.well-known/openid-configuration"

with urllib.request.urlopen(url, timeout=10) as response:
    if response.status != 200:
        raise RuntimeError("Discovery request failed")
    metadata = json.load(response)

required = ["issuer", "authorization_endpoint", "token_endpoint", "jwks_uri"]
for name in required:
    value = metadata.get(name)
    print(name, "=", value)

if metadata.get("issuer") != issuer:
    raise RuntimeError("Issuer mismatch. Stop using this metadata")
```

Explanation of the code.

- The issuer comes from an environment variable. No endpoint is hardcoded to a real service.
- The URL is formed by appending the well-known path to the issuer. A trailing slash is removed first.
- The response status is checked. A non-200 result stops the script.
- Four required fields are printed.
- The issuer check is the most important line. If the returned `issuer` does not match the requested issuer, the document must not be used.

Execution. Set the environment variable and run the script.

```bash
export OIDC_ISSUER="https://idp.example.test"
python3 read_discovery.py
```

Expected output format. The output is four lines of `name = value`. Example illustrative output follows. It is not captured output from a real run.

```text
issuer = https://idp.example.test
authorization_endpoint = https://idp.example.test/connect/authorize
token_endpoint = https://idp.example.test/connect/token
jwks_uri = https://idp.example.test/jwks.json
```

Error handling. `urllib.error.URLError` indicates a transport or certificate failure. A `ValueError` from `json.load` indicates a malformed document. The issuer mismatch raises `RuntimeError`. In production, catch these errors and fail closed.

Security considerations. Never disable TLS certificate checking in this script. Never accept a discovery document from an untrusted URL. Pin the expected issuer in configuration. Treat discovery as configuration input, not as a trust anchor.

Limitations. This script does not validate every metadata field. It does not fetch keys. It does not implement caching. It is a teaching aid.

Testing. Point the script at two issuers. One should return a matching issuer. One should return a different issuer. Confirm that the second case raises an error. Code status: NOT_TESTED in this note.

## Common mistakes and misconceptions

Mistake one. Treating an access token as proof of login. An access token grants resource access. Only a validated ID token proves authentication.

Mistake two. Calling the JWT payload "valid" after decoding it. Decoding only parses bytes. Validation checks signature, issuer, audience, time, and context.

Mistake three. Using the implicit flow in a new application. Current OAuth security guidance says the implicit grant should not be used. See [[17-Implicit-Flow-Legacy-Status]] and `OAuth2/30-RFC-9700-OAuth-Security-BCP.md`.

Mistake four. Hardcoding endpoints instead of using discovery. Hardcoding breaks when the provider rotates hosts or adds paths.

Mistake five. Using the subject identifier as a display name. The subject is opaque and may be pairwise. Use UserInfo claims for display.

Mistake six. Assuming the end user has one session. A user may have several browser sessions. Session identifiers exist to distinguish them. See [[33-OIDC-Session-Security]].

Mistake seven. Forgetting that OpenID Connect does not define authorization policy. It transports identity. The application still decides what the identity may do.

## OpenID Connect in the larger identity system

OpenID Connect is one tool in the IAM toolkit. It works next to other protocols and models.

- Authentication factors and assurance are described in `Authentication/01-Authentication-Fundamentals.md` and `MFA/01-MFA-Fundamentals.md`.
- Authorization decisions after login are described in `Authorization/01-Authentication-vs-Authorization.md`.
- Web session handling is described in `07-Web-Security/` notes and in [[33-OIDC-Session-Security]].
- Single sign-on architecture uses OpenID Connect alongside SAML. See `SSO/` notes.
- Zero Trust designs use identity signals as inputs to access policy. See `IAM-Fundamentals/35-Zero-Trust-Identity-Principles.md`.

Inside this domain, the natural reading order is [[02-OpenID-Provider-and-Relying-Party]], then [[03-ID-Token-vs-Access-Token]], then [[05-Authentication-Request-and-Response]].

> [!note]+ Scope boundary
>
> This note explains fundamentals. It does not repeat the full claim catalogue or the validation checklist. Those live in [[04-Claims-and-UserInfo]] and [[27-ID-Token-Validation-Steps]]. Duplication is avoided on purpose.

## Advanced considerations

At large scale, several practical issues appear.

Multi-tenant providers host many issuers on one host. The issuer URL includes a path component. Discovery is fetched from that path. The issuer value must still match exactly. A mismatch is a common cause of silent login failures.

Key rotation happens without notice. An RP that caches keys forever will fail when the OP signs with a new key. The cache must refresh on an unknown key identifier. A bounded retry is enough. See [[26-Key-Rotation]].

Clock skew causes false expiry failures. A small leeway, usually no more than a few minutes, is acceptable. The leeway must be documented and bounded.

High-volume RPs should cache discovery and keys with a time-to-live. They should not fetch discovery on every login. They should still refetch on failure.

Audit logs should record issuer, subject, audience, nonce, and validation result. Logs must not contain tokens or secrets. Audit limits matter. A log that records only success cannot reconstruct an attack.

In a Zero Trust design, OpenID Connect supplies an authenticated identity and authentication context. The policy engine uses that context with device and network signals. The protocol alone is not a Zero Trust control. It is one input.

## Summary

OpenID Connect adds identity to OAuth 2.0. It uses the `openid` scope to request authentication. It returns an ID token as proof. It can return an access token for UserInfo. The OP authenticates the user. The RP validates the result. OAuth 2.0 alone is authorization, not authentication.

The next note defines the two main roles in detail.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [JSON Web Signature, RFC 7515](https://www.rfc-editor.org/rfc/rfc7515) — IETF. May 2015. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
