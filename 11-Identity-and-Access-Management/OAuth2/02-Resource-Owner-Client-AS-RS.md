---
title: Resource Owner, Client, Authorization Server, Resource Server
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth2
  - roles
  - trust-boundaries
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
---

# Resource Owner, Client, Authorization Server, Resource Server

> [!info]+ Key idea
>
> OAuth 2.0 separates a system into four roles: the party that owns data, the application that wants access, the server that issues tokens, and the server that hosts the data. The security of the whole design depends on keeping those roles and their trust boundaries distinct.

> [!warning]+ Logical roles, not necessarily separate machines
>
> The four roles describe responsibilities. One product may perform two roles, and one role may be spread across several services. What matters is that the boundaries are enforced in code and configuration, not that different physical servers exist.

## Introduction

A protocol is easier to understand when each participant has a clear job. OAuth 2.0 defines four jobs. RFC 6749 calls them roles. When a developer blurs two roles, security bugs follow. A client that tries to validate its own tokens will accept anything. A resource server that trusts any token without checking the audience will accept tokens meant for another API. An authorization server that trusts a redirect URI supplied in the request will send codes to an attacker.

This note explains each role, what it knows, what it does, and what it must never trust. It also explains the two communication channels that connect the roles. [[01-OAuth-2.0-Fundamentals]] introduces the framework as a whole. [[07-Authorization-Endpoint]] and [[08-Token-Endpoint]] describe the endpoints operated by the authorization server.

## The resource owner

The resource owner is the entity that can grant access to a protected resource. In consumer systems, the resource owner is usually a person. In enterprise systems, the resource owner can be a company department, a team, or a service account. A service account is a non-human identity used by software. The essential property is the ability to grant or refuse access.

The resource owner does not issue tokens. The resource owner authenticates to the authorization server and expresses a decision. Authentication is the process of proving an identity. Consent is the process of approving a requested access. These are two separate events. A user may authenticate correctly and still deny consent.

The resource owner is often absent. In the client credentials grant, no person approves anything. The client acts on its own authority, and the authorization server decides whether that client is allowed to receive a token. In the device authorization grant, the resource owner uses a second device. In automated systems, policy may replace a human decision. The role still exists conceptually because somebody or something owns the data.

> [!important]+ Identity data stays with the authorization server
>
> The client should not collect the resource owner's password. RFC 9700 states that the resource owner password credentials grant MUST NOT be used. If a client needs identity information, use OpenID Connect as described in [[01-OpenID-Connect-Fundamentals]].

## The client

The client is the application that requests access. Examples include a single-page application running in a browser, a native mobile application, a server-side web application, a desktop tool, and a background service. The word says nothing about trustworthiness. It only identifies the requester.

RFC 6749 divides clients into two types. A confidential client can keep a secret. A server-side web application with a protected configuration store is confidential. A public client cannot keep a secret. A browser application and a mobile application are public because their code can be inspected or reversed.

This distinction drives several requirements. Confidential clients authenticate to the token endpoint with a client secret or a stronger method. Public clients cannot do that reliably. RFC 9700 therefore requires public clients to use PKCE (Proof Key for Code Exchange). It also requires authorization servers to support PKCE and to prevent an attacker from downgrading a PKCE request to a non-PKCE request.

Client registration is the process of giving the client an identity at the authorization server. Registration produces a client identifier. A confidential client also receives a credential. The registration record contains approved redirect URIs, allowed grant types, allowed scopes, and other metadata. [[05-Consent-and-Client-Registration]] covers registration in detail.

A client must never treat a token as an identity assertion. An access token authorizes API access. It does not tell the client who logged in. Confusing these two ideas leads to broken authentication.

## The authorization server

The authorization server issues access tokens. It is the trusted authority of the OAuth 2.0 system. It authenticates the resource owner, obtains consent, authenticates the client when required, and creates tokens with the right audience and scope.

The authorization server operates at least two endpoints. The authorization endpoint handles interactive requests through the user's browser. The token endpoint handles direct requests from the client. Many authorization servers also expose a metadata endpoint, a JSON Web Key Set (JWKS) endpoint, a token revocation endpoint, and a token introspection endpoint. A JWKS is a published collection of public keys used to verify signatures.

The authorization server makes several critical decisions:

- Is this client registered and allowed to use the requested grant?
- Is the redirect URI exactly equal to one registered for this client?
- Did the user authenticate with sufficient assurance?
- Did the user approve the requested scopes?
- What audience should the token carry?
- How long should the token remain valid?

RFC 9700 adds obligations that shape these decisions. Exact string matching of redirect URIs is required. PKCE support is required for authorization servers. PKCE downgrade must be mitigated. Refresh tokens issued to public clients must be sender-constrained or rotated. Authorization servers should use the issuer parameter from RFC 9207 in authorization responses so clients can detect mix-up attacks. They should also honor the resource parameter from RFC 8707 when deciding token audience.

## The resource server

The resource server hosts the protected resource. It exposes an API and accepts requests that carry an access token. Typical resource servers include a photo storage API, a calendar API, a payment API, and an internal microservice.

The resource server must validate every token before using it. Validation means checking that the token is authentic, unexpired, intended for this resource, and carries sufficient scope. If the token is a signed JWT, the resource server verifies the signature with the authorization server's published key. If the token is an opaque string, the resource server calls the introspection endpoint. An opaque token is a random string with no readable meaning. [[10-Resource-Server-Validation]] explains both paths.

> [!warning]+ Decoding is not validation
>
> Decoding a JWT only reads its contents. An attacker can craft any JSON payload. A resource server must verify the signature, issuer, audience, expiry, and any required context before trusting a claim.

The resource server does not authenticate the user for each API call. It relies on the token as proof of a prior authorization decision. This is why token validation is a trust boundary. If validation is weak, an attacker can inject a forged token or replay a token issued for a different service.

Audience checking deserves special attention. The audience of a token is the resource it was meant for. RFC 8707 lets a client send a resource indicator during authorization so the token is bound to one API. Without that binding, a token minted for one service might be accepted by another service that shares the same authorization server. [[23-Token-Audience-and-Issuer]] develops this topic.

## Trust boundaries between the roles

A trust boundary is a place where one component stops trusting another and starts checking evidence. OAuth 2.0 places several trust boundaries.

The client does not trust the authorization response blindly. It checks the state value or uses PKCE so it can bind the response to its own request. It also checks the issuer parameter when available.

The authorization server does not trust the client's redirect URI claim. It compares the supplied value with the registered value using exact string matching. It does not trust a client to assert its identity without authentication when the client is confidential.

The resource server does not trust the token until it has validated it. It does not trust a scope name supplied by the client in a separate parameter. It reads scopes from the validated token.

The user does not trust the client to handle a password. OAuth 2.0 removes that requirement entirely.

The diagram below shows the roles and where checks happen. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  RO["Resource owner"] -->|"authenticates and grants consent"| AS["Authorization server"]
  C["Client"] -->|"request with redirect URI and state"| AS
  AS -->|"authorization code through browser"| C
  C -->|"code plus authentication"| AS
  AS -->|"access token over back channel"| C
  C -->|"API call with access token"| RS["Resource server"]
  RS -->|"signature, issuer, audience, expiry, scope"| CHK["Token validation boundary"]
  AS -->|"published keys or introspection"| CHK
```

The diagram highlights token validation as a distinct step. Everything before that step is about obtaining a token. Everything after it is about using the token safely. The authorization server helps validation by publishing keys or an introspection endpoint. The resource server still performs the check itself.

## Front channel and back channel

Two communication paths connect the roles. The front channel passes messages through the user's browser. The authorization request and the authorization response use this path. The browser can be controlled by the user, intercepted by malware, or redirected by an attacker. Messages on the front channel must be designed to tolerate observation and manipulation.

The back channel is a direct connection between the client and the authorization server. The token request and token response use this path. The back channel supports client authentication and is protected by TLS. Secrets belong here.

This split explains the authorization code pattern. The front channel carries only a short-lived code. The back channel exchanges that code for a token. Even if an attacker observes the code, the attacker cannot use it without the client's credential or the PKCE verifier. PKCE adds a verifier held by the client, so public clients gain a similar protection without a secret.

## A worked example with synthetic identities

Consider a synthetic organization called Northwind Labs. A synthetic employee, Ada, works there. Northwind uses a fictional identity provider at `auth.northwind.synthetic.example`. A fictional reporting tool called ChartBot runs at `chartbot.synthetic.example`. A fictional metrics API runs at `metrics.synthetic.example`.

The roles map as follows. Ada is the resource owner. ChartBot is the client. The identity provider is the authorization server. The metrics API is the resource server.

ChartBot was registered with the client identifier `chartbot-lab`. Its registered redirect URI is `https://chartbot.synthetic.example/callback`. It is a confidential web application with a client secret held in a secret store. It requests the scope `metrics.read`.

Ada opens ChartBot. ChartBot sends her browser to the authorization endpoint. The authorization server checks that the redirect URI matches the registered value exactly. Ada authenticates and consents. The authorization server returns a code to the callback URL. ChartBot sends the code to the token endpoint over the back channel with its client credential. The authorization server validates the code and issues an access token with audience `metrics.synthetic.example`. ChartBot calls the metrics API. The API validates the token signature, issuer, audience, expiry, and scope before returning data.

Notice that ChartBot never sees Ada's password. Notice also that the API rejects a token intended for a different API because the audience does not match. Both properties come from role separation.

## Client types in comparison

| Property | Confidential client | Public client |
|---|---|---|
| Can keep a secret | Yes | No |
| Typical example | Server-side web application | Browser or mobile application |
| Token endpoint authentication | Client secret or stronger method | Not reliable |
| PKCE requirement | Recommended | Required by RFC 9700 |
| Refresh token rule | Sender-constrain where possible | Sender-constrain or rotate |
| Main risk | Secret leakage | Code or token interception |

The table is a summary. The normative requirements live in RFC 9700. Implementations should read the specification rather than relying on a table alone.

## Discovering the roles from metadata

A client often needs to find the authorization server endpoints automatically. RFC 8414 defines a metadata document at a well-known path. The example below uses Python and the standard library only. It reads metadata from the synthetic authorization server used in the earlier example.

```python
import json
import os
import urllib.request

issuer = os.environ.get("OAUTH_ISSUER", "https://auth.northwind.synthetic.example")
url = issuer.rstrip("/") + "/.well-known/oauth-authorization-server"

with urllib.request.urlopen(url, timeout=5) as response:
    metadata = json.load(response)

for field in ("issuer", "authorization_endpoint", "token_endpoint", "jwks_uri"):
    print(field, metadata.get(field))
```

Purpose: fetch authorization server metadata and print the endpoint addresses.

Prerequisites: Python 3, network access to the lab authorization server, and the `OAUTH_ISSUER` environment variable. The default value is a reserved documentation domain and will not resolve on a real network.

Dependencies: none beyond the Python standard library.

Explanation: the script builds the well-known URL from the issuer. It uses `urllib.request` to perform an HTTPS GET. It parses the JSON body and prints selected fields. The `issuer` value in the returned document must be compared with the expected issuer. RFC 8414 requires this check because a metadata document from the wrong server must not be trusted.

Expected output format: four lines, each containing a field name and a URL.

Error handling: `urllib.error.URLError` indicates a network or TLS failure. A `json.JSONDecodeError` indicates a malformed document. A missing field means the server does not advertise that capability.

Security considerations: use HTTPS, pin the expected issuer, and treat metadata as untrusted input until it has been checked.

Limitations: the example prints values only. It does not attempt a token request. It was not executed while writing this note, so no result is claimed. Treat the output description as illustrative.

## Security considerations

Role confusion is a recurring source of vulnerabilities. The following points help keep the boundaries clear.

- The client must not ask the user for a password. That would collapse the resource owner and client roles into one unsafe design.
- The authorization server must not accept unregistered redirect URIs. Exact matching is required.
- The resource server must not accept tokens from an unexpected issuer. Check the issuer against a configured value.
- The authorization server must issue tokens with a clear audience. A token without an audience is easy to replay.
- The client must bind the authorization response to its request. Use PKCE and, where available, check the issuer parameter.

RFC 9700 also requires protection against PKCE downgrade and forbids the plain PKCE method. These rules matter because an attacker who can edit a front-channel request may try to strip security parameters. See [[15-PKCE]] and [[30-RFC-9700-OAuth-Security-BCP]].

## Common mistakes

A frequent mistake is placing the client secret in a browser application. Secrets in browser code are public by definition. A browser client must be treated as public and must use PKCE.

Another mistake is letting the client decide the token audience. The authorization server should choose the audience from the registered client and the resource indicator. A client that can choose an audience may obtain a token for a service it should not access.

A third mistake is assuming that a successful token response means the user authenticated recently. OAuth 2.0 does not guarantee that. OpenID Connect provides authentication context through the ID token and the `auth_time` claim.

## What each role must know about the others

Role separation is only useful if each role holds the right information. Too little information leads to weak checks. Too much information creates unnecessary risk.

The resource owner needs to know which client is asking and what that client wants to do. A consent screen that says only "an application requests access" does not support a meaningful decision. It should name the client and describe the scopes in plain language. The resource owner does not need to know the client's secret or the token format.

The client needs to know where to send the user, where to exchange the code, and what redirect URI was registered. It should know the expected issuer so it can reject a response from a different server. It does not need to know the user's password or the resource server's internal data model.

The authorization server needs a registration record for the client, a way to authenticate the user, and a policy for scopes and audiences. It must know the exact redirect URIs. It does not need to understand the internal logic of the resource server.

The resource server needs the issuer it trusts, the keys or introspection endpoint it uses, the audience it accepts, and the scopes required for each operation. It does not need the client secret. A resource server that stores client secrets has taken on a responsibility that belongs to the authorization server.

> [!note]+ The principle behind the split
>
> Each role should receive just enough information to do its job and no more. This is the principle of least privilege applied to protocol participants, not only to human users.

## Role separation in distributed systems

Large organizations often split these roles across teams. A central identity team operates the authorization server. Individual product teams operate resource servers. Application teams build clients. This arrangement works only when the contract between the roles is explicit.

The contract starts with metadata. RFC 8414 publishes the endpoints and capabilities of the authorization server. Clients can read that document instead of hardcoding addresses. The client must still check that the issuer in the document matches the issuer it expected. Without that check, an attacker could serve a metadata document and point the client at a malicious endpoint.

The contract continues with token design. The authorization server and resource servers must agree on issuer, audience, and scope names. If a resource server accepts tokens with no audience restriction, any token from the same authorization server may work. RFC 8707 gives clients a way to request a token for one resource. The authorization server records that value as the audience.

The contract ends with logging. Each role should log the decisions it makes. The authorization server logs authentication, consent, and token issuance. The resource server logs token validation failures and authorization decisions. The client logs request identifiers and response errors, but never tokens or secrets. Together these logs allow an investigator to reconstruct a transaction without storing sensitive credential material.

## How roles map to real products

In practice the four roles are implemented by recognizable products. A resource owner usually corresponds to a user record in a directory. A client corresponds to an application registration. An authorization server corresponds to an identity provider or a dedicated token service. A resource server corresponds to an API gateway or a microservice.

Small systems often combine roles. A single application may host both its own login page and its own API. This is acceptable as long as the code keeps the responsibilities separate. A common failure is a resource server that accepts a session cookie from its own login flow and also accepts an OAuth token, then applies different authorization rules to each. The two paths diverge and one is usually weaker.

Large systems split roles further. A central authorization server may issue tokens for many APIs owned by different teams. Each API must independently decide which issuers, audiences, and scopes it accepts. If one team assumes the authorization server checks everything, it may skip validation. The correct rule is that the resource server always validates, even when the authorization server is trusted.

## A note on the confused deputy

Role confusion is closely related to the confused deputy problem. A confused deputy is a component that holds authority and can be tricked into misusing it on behalf of an attacker. In OAuth 2.0 the client is a deputy for the resource owner. If the client can be tricked into redeeming a code that it did not request, it may store data in the attacker's account. PKCE and the state parameter exist mainly to prevent this.

The resource server can also become a confused deputy. If it accepts a token intended for another API, it performs actions the token holder was never authorized to perform there. Audience checking is the defence. [[23-Token-Audience-and-Issuer]] describes the resulting attacks.

## Review questions

1. Which role can grant access to a protected resource, and which role issues the token that represents that grant?
2. Why must a browser application be treated as a public client?
3. What is the difference between the front channel and the back channel?
4. Why does the resource server check the audience of a token?
5. What information should never appear in client logs?

## Summary

The four roles divide responsibility. The resource owner grants permission. The client requests and uses access. The authorization server issues tokens. The resource server checks tokens and serves data. Front-channel messages are exposed; back-channel messages are protected. Trust boundaries require explicit checks at every step. Modern deployments add PKCE, exact redirect matching, issuer identification, resource indicators, and careful token validation.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Response Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
