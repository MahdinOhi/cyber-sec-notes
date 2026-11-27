---
title: OAuth 2.0 Fundamentals
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth2
  - authorization
  - delegation
  - rfc-6749
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
---

# OAuth 2.0 Fundamentals

> [!info]+ Key idea
>
> OAuth 2.0 is an authorization framework that lets an application obtain limited access to a protected resource on behalf of a user, without receiving that user's password. It delegates permission; it does not by itself prove who the user is.

> [!warning]+ Authorization is not authentication
>
> OAuth 2.0 answers "what may this application do on my behalf". It does not answer "who is the user". Treat any system that uses OAuth 2.0 alone as an authentication mechanism as incomplete. Use [[01-OpenID-Connect-Fundamentals]] when identity assertions are required.

## Introduction

Modern applications rarely keep all data inside one server. A photo printing service may need to read pictures stored in a separate photo cloud. A project management tool may need to create calendar events in a calendar service. A command-line tool may need to upload files to a storage API. In each case, one software component needs access to data held by another component.

The naive solution is to give the first component the user's username and password for the second service. This solution creates serious problems. The first component learns a credential that can be used for far more than the single task. The user cannot limit what the component does. The credential is often stored in a configuration file or a browser, where it can be stolen. If the user changes the password, every integration breaks. There is also no reliable way to revoke access for one integration without changing the password for all of them.

OAuth 2.0 was designed to remove this sharing of credentials. Instead of handing over a password, the user grants a narrowly scoped permission. The authorization server issues a short-lived token that represents that permission. The application presents the token to the resource server. The resource server validates the token and serves the request. The user's password stays at the authorization server and is never shown to the application.

This note explains the core ideas of that design. It introduces the terminology, the roles, the two main endpoints, and the idea of a grant. It also states clearly what the framework does not provide. Later notes in this category develop each idea in detail. [[02-Resource-Owner-Client-AS-RS]] examines the four roles. [[03-Access-Token-and-Refresh-Token]] examines the two token types.

## What OAuth 2.0 is

OAuth 2.0 is an authorization framework defined by RFC 6749, published by the Internet Engineering Task Force (IETF) in 2012. An authorization framework is a set of rules that describes how parties obtain and use delegated access. It is not a single program, a product, or a programming library. It is a specification that vendors and developers implement.

The specification uses the word "delegation". Delegation means giving limited authority to another party. In everyday life, a valet key is a form of delegation. It lets a parking attendant drive a car a short distance but does not open the glove compartment or the trunk. OAuth 2.0 creates digital valet keys for APIs (application programming interfaces). An API is a defined way for software to talk to a service over a network.

The framework defines four roles, two endpoints, several grants, and two token types. A role is a party in the exchange. An endpoint is a network address that accepts a specific kind of request. A grant is a method of obtaining an access token. A token is a string that carries authorization information.

The framework is deliberately flexible. RFC 6749 does not define the format of an access token. It does not define how a user authenticates. It does not define how scopes are named. It does not define how a resource server validates a token. These choices are left to implementations and to extension specifications. This flexibility helped OAuth 2.0 spread widely, but it also produced inconsistent implementations. The security community addressed the inconsistencies in 2025 with RFC 9700, the current OAuth 2.0 Security Best Current Practice. That document is normative for modern deployments and is discussed throughout this category.

## A short history

OAuth 1.0 appeared as a community specification and was published as RFC 5849 in 2010. It required clients to sign each request with a cryptographic message authentication code (MAC). A MAC is a short piece of data computed from a message and a secret key. It proves that the message was produced by someone holding the key. OAuth 1.0 was secure in skilled hands but awkward to implement. It demanded that developers understand signature base strings and parameter normalization.

OAuth 2.0 replaced that approach. It removed request signing and relied on Transport Layer Security (TLS) for transport protection. TLS is the cryptographic protocol behind HTTPS. It encrypts communication and authenticates servers. OAuth 2.0 simplified client development and enabled browser-based and mobile applications. The trade-off was that tokens became bearer credentials. A bearer token is a token that any party holding it can use. Possession equals permission. This trade-off is why token protection matters so much in modern OAuth 2.0 deployments.

RFC 6749 remains the base specification. Several extensions add missing pieces:

- RFC 6750 defines bearer token usage.
- RFC 7636 defines Proof Key for Code Exchange (PKCE), which protects authorization codes.
- RFC 8414 defines authorization server metadata, a standard way to discover endpoints.
- RFC 8707 defines resource indicators, which bind a token to a target resource.
- RFC 9207 defines the issuer parameter in authorization responses.
- RFC 9449 defines Demonstrating Proof-of-Possession (DPoP), a sender-constraining mechanism.
- RFC 9700 consolidates current security requirements.

Readers should not treat OAuth 2.0 as finished and static. The base framework is stable, but security guidance has evolved. Any design created today should follow RFC 9700 rather than copying patterns from older tutorials.

## The four roles

RFC 6749 defines four roles. Understanding them is the key to understanding every flow in this category.

The resource owner is the entity that owns the protected data. In most consumer cases, the resource owner is a person. In enterprise and machine cases, the resource owner can be an organization or a service account. A service account is an identity used by software rather than a person. The resource owner can grant or deny access.

The client is the application that wants access. A web application, a mobile application, a desktop application, and a command-line tool can all be clients. The word client does not imply a particular technology. It only means "the party asking for access".

The authorization server issues tokens after the resource owner grants permission. It holds the relationship with the resource owner. It authenticates the user and obtains consent. It also authenticates the client when required.

The resource server hosts the protected data. It accepts API requests that carry an access token. It checks whether the token is valid and whether it permits the requested operation. In small systems the authorization server and resource server can be the same product. In larger systems they are separate services, possibly operated by different organizations.

[[02-Resource-Owner-Client-AS-RS]] explains each role in depth, including trust boundaries and front-channel versus back-channel communication.

## Endpoints

The framework defines two protocol endpoints.

The authorization endpoint is where the resource owner grants access. The client sends the user's browser to this endpoint. The endpoint authenticates the user and asks for consent. It then redirects the browser back to the client with an authorization result. Because the user's browser carries the messages, this path is often called the front channel. The front channel is visible to the user and to anything controlling the browser.

The token endpoint is where the client exchanges an authorization result for a token. The client calls this endpoint directly, over a server-to-server connection. This path is called the back channel. The back channel is not visible to the user. It can support client authentication, which means the client proves its identity to the authorization server.

Keeping these two endpoints separate is intentional. A code returned through the browser can be observed, so it is useless without the client's secret or PKCE verifier. A token returned over the back channel is never exposed to the browser. [[07-Authorization-Endpoint]] and [[08-Token-Endpoint]] cover both endpoints in detail.

## Tokens and grants

An access token is a string that represents an authorization decision. The client sends it to the resource server. The resource server treats it as proof that some party granted specific access. RFC 6749 does not require a particular token format. Implementations use random strings, structured JSON Web Tokens (JWTs), or other formats. A JWT is a compact, signed data structure that carries claims. A claim is a named piece of information.

A refresh token is a longer-lived credential that lets a client obtain a new access token without asking the user again. Refresh tokens are powerful and must be protected carefully. RFC 9700 places strict requirements on their handling for public clients.

A grant is the procedure used to obtain an access token. RFC 6749 defines four grants and allows extensions:

- The authorization code grant uses an intermediate code and a back-channel exchange. It is the recommended browser-based grant when combined with PKCE.
- The implicit grant returns an access token directly in the redirect. RFC 9700 states that it SHOULD NOT be used.
- The resource owner password credentials grant asks the user for a password at the client. RFC 9700 states that it MUST NOT be used.
- The client credentials grant lets a client act for itself, with no user present.
- Extension grants include the device authorization grant and token exchange.

[[06-Grant-and-Delegated-Authorization]] explains grants as a concept. [[19-Legacy-Grant-Types-and-Status]] records the current status of every grant. [[14-Authorization-Code-Grant]], [[15-PKCE]], [[16-Client-Credentials-Grant]], [[17-Device-Authorization-Grant]], and [[18-Refresh-Token-Grant]] describe each recommended grant.

## Scope and consent

A scope is a named permission. Scopes are strings such as `photos.read` or `calendar.events.write`. Multiple scopes are sent as a space-separated list. RFC 6749 does not define scope names. The authorization server and resource server must agree on their meaning.

The purpose of scope is least privilege. Least privilege means granting only the access needed for a task. A printing service needs to read photos but does not need to delete them. A scoped token limits the damage if it leaks.

Consent is the user's decision to grant the requested scopes. Many authorization servers display a consent screen that lists the client name and requested scopes. The user approves or denies. The authorization server records the decision so the user is not asked on every login. Consent management is a separate discipline with its own security questions. See [[05-Consent-and-Client-Registration]] and [[13-Consent-Management]].

> [!important]+ Scopes are permissions, not identity attributes
>
> A scope such as `profile.read` describes what the client may do. It does not assert that the user is named Ada or that the user belongs to a particular group. Do not infer identity from scope. Use OpenID Connect for identity claims.

## OAuth architecture

The diagram below shows the four roles and the two endpoints. It uses a simplified authorization code flow. The client is the application. The authorization server issues tokens. The resource server hosts the API. The resource owner is the person who grants access.

```mermaid
flowchart TD
  RO["Resource owner (synthetic user Ada)"] -->|"authenticates and consents"| AZ["Authorization endpoint"]
  C["Client (PhotoPrint app)"] -->|"authorization request via browser"| AZ
  AZ -->|"authorization code via browser redirect"| C
  C -->|"code and client authentication over back channel"| TE["Token endpoint"]
  TE -->|"access token and optional refresh token"| C
  C -->|"API request with access token"| RS["Resource server (AlbumCloud API)"]
  RS -->|"validates token locally or by introspection"| AS["Authorization server signing keys or introspection endpoint"]
```

Read the diagram in order. The client first sends the user to the authorization endpoint. The authorization endpoint deals with the human. It authenticates the user and collects consent. It returns an authorization code to the client through the browser. The client then contacts the token endpoint directly. The token endpoint deals with the application. It exchanges the code for an access token. Finally, the client calls the resource server with the access token. The resource server validates the token before serving data.

Notice that the password never appears in the diagram. It is entered only at the authorization server. Notice also that the access token travels on the back channel and then to the API. It does not pass through the browser redirect. These two properties are the central security wins of the authorization code pattern.

## A concrete example with synthetic identities

Imagine a synthetic user named Ada. Ada has an account at a fictional photo cloud called AlbumCloud. The domain `albumcloud.synthetic.example` is reserved for documentation and does not exist. Ada wants to use a fictional printing service called PhotoPrint. PhotoPrint needs to read her photos to produce prints. It does not need to change or delete them.

The exchange proceeds as follows. PhotoPrint registers with the authorization server at `auth.synthetic.example`. Registration produces a client identifier and, for a confidential client, a client secret. A client identifier is a public string that names the application. A client secret is a private string that the application uses to prove its identity.

PhotoPrint sends Ada's browser to the authorization endpoint with a request for the `photos.read` scope. Ada authenticates at the authorization server and sees a consent screen. She approves. The authorization server redirects the browser to PhotoPrint with an authorization code. PhotoPrint then calls the token endpoint with that code and its own credentials. The authorization server returns an access token. PhotoPrint calls the AlbumCloud API with the token in an HTTP (Hypertext Transfer Protocol) request header. AlbumCloud validates the token and returns the photo list.

Nothing in this exchange gives PhotoPrint Ada's password. If PhotoPrint later misbehaves, the authorization server can revoke its grant. Ada can also review which applications she has approved. This is delegation in practice.

## Bearer tokens in brief

By default, OAuth 2.0 access tokens are bearer tokens. RFC 6750 defines how to send them. The recommended method is the HTTP Authorization header with the scheme `Bearer`. A form-encoded body parameter and a URI query parameter exist as alternatives, but the query parameter is a last resort because URLs are logged and shared.

Because possession equals permission, a stolen bearer token can be used by an attacker. TLS protects the token in transit. Short lifetimes limit the window of abuse. Sender-constrained tokens go further by binding a token to a particular client key. RFC 9449 defines DPoP and RFC 8705 defines mutual TLS binding. [[31-Opaque-and-Bearer-Tokens]] and [[29-Sender-Constrained-Tokens-DPoP-mTLS]] develop these ideas.

## What OAuth 2.0 does not define

Newcomers often expect the specification to answer questions it deliberately leaves open. The following list prevents confusion.

- It does not define user authentication. The authorization server authenticates users, but RFC 6749 does not prescribe how.
- It does not define token format. A token can be a random string or a signed structure.
- It does not define scope semantics. Each service defines its own scope names and meanings.
- It does not define consent user experience. The specification only requires that the resource owner grants access.
- It does not define token validation at the resource server. Local validation and introspection are both possible.
- It does not define client registration. RFC 7591 adds dynamic registration for systems that need it.
- It does not provide identity assertions. OpenID Connect adds an ID token for that purpose.

## Practical example: a token request

The example below shows a token request from a confidential client. It uses the client credentials grant, which is introduced in [[16-Client-Credentials-Grant]]. The command is written for a lab environment only. All identifiers are synthetic.

```bash
curl --request POST \
  --url https://auth.synthetic.example/token \
  --user "$OAUTH_CLIENT_ID:$OAUTH_CLIENT_SECRET" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "scope=photos.read"
```

Purpose: request an access token for a server-side application acting on its own behalf.

Prerequisites: a registered confidential client at the synthetic authorization server, and the two environment variables `OAUTH_CLIENT_ID` and `OAUTH_CLIENT_SECRET`. Never place a real secret in a shell history file or a note.

Dependencies: the `curl` command-line tool.

Explanation of each part:

- `--request POST` selects the HTTP method required by the token endpoint.
- `--url` names the token endpoint discovered from metadata.
- `--user` supplies client credentials using HTTP Basic authentication. The shell variables keep the values out of the command text.
- `--data-urlencode` encodes the form fields safely. `grant_type` selects the grant. `scope` requests the permission.

Expected output format: a JSON object containing `access_token`, `token_type` (normally `Bearer`), `expires_in`, and possibly `scope`. The RFC 6749 token response uses these field names.

Error handling: the endpoint returns HTTP 400 with a JSON error such as `invalid_client` or `invalid_scope`.

Security considerations: use TLS, keep the secret in an environment variable or secret store, and never log the response body.

Limitations: the exact endpoint and scope names depend on the lab configuration. This command was not executed while writing this note, so no captured result is claimed. Treat any sample response as illustrative, not observed.

## Common misconceptions

> [!note]+ Three ideas that cause repeated mistakes
>
> - A JWT is not automatically valid because it can be decoded. Signature, issuer, audience, and lifetime must all be checked.
> - Base64 encoding is not encryption. Anyone can read encoded data.
> - An access token is not proof of authentication. It is proof of delegated authorization.

Another misconception is that OAuth 2.0 always involves a human. The client credentials grant has no resource owner interaction. The device authorization grant involves a human on a different device. Both are legitimate parts of the framework.

A further misconception is that PKCE is only for mobile applications. PKCE protects the authorization code in any client that cannot keep a secret. RFC 9700 requires authorization servers to support it and requires public clients to use it.

## Security baseline

RFC 9700 is the current security best current practice. A new implementation should apply these rules from the start:

- Use the authorization code grant with PKCE for browser and application clients.
- Use the S256 PKCE method only.
- Do not use the implicit grant.
- Do not use the resource owner password credentials grant.
- Match redirect URIs by exact string comparison.
- Validate tokens for issuer, audience, signature, and expiry.
- Prefer sender-constrained tokens where the client can support them.

These rules appear throughout the notes in this category. [[30-RFC-9700-OAuth-Security-BCP]] gives the complete treatment.

## Where OAuth 2.0 is used

OAuth 2.0 appears in several common patterns. Social login providers expose APIs that third-party applications call with OAuth 2.0, then add OpenID Connect for sign-in. Cloud providers use OAuth 2.0 to let command-line tools obtain API access. Enterprises use it to connect software-as-a-service applications. Device manufacturers use the device authorization grant for televisions and printers that have no keyboard. Microservices use the client credentials grant for service-to-service calls.

In each case the value is the same. The caller receives a limited credential that can be revoked and expires. The user's long-lived password stays where it belongs.

## How the pieces fit together

It helps to trace one complete decision from start to finish. The client registers first. During registration the authorization server records the client identifier, the redirect URI, the allowed grant types, and the scopes the client may request. This record is the foundation of every later check. Without it, the authorization server would have no basis for deciding whether a request is legitimate.

At run time the client constructs an authorization request. It includes its client identifier, the requested response type, the redirect URI, the scopes it wants, and a value that binds the request to its own session. The authorization server authenticates the resource owner and asks for consent. If both steps succeed, it produces an authorization code and redirects the browser to the client.

The client now switches to the back channel. It sends the code to the token endpoint together with proof of its identity. For a confidential client that proof is a client credential. For a public client it is the PKCE verifier. The authorization server checks that the code was issued to this client, that it has not been used, and that it has not expired. It then creates an access token with a defined audience and lifetime.

The client sends the token to the resource server. The resource server checks the token before it reads or writes data. If the check fails, the request is denied. If it succeeds, the resource server applies its own authorization policy. This last point is important. A valid token does not guarantee access to every object. The resource server still decides whether the caller may act on a particular record.

This sequence repeats with variations across every grant. The device authorization grant moves the consent step to a second device. The client credentials grant removes the resource owner. The refresh token grant replaces the authorization code with a refresh token. The roles and checks remain the same.

## Privacy and user control

OAuth 2.0 gives the resource owner a degree of control that password sharing cannot. Because consent is recorded as a separate grant, a user can review which applications hold access. An authorization server can offer a dashboard that lists approved clients and the scopes each one received. The user can revoke one grant without affecting the others.

Scope granularity determines how useful that control is. If every client asks for a single broad scope such as `all`, revocation becomes an all-or-nothing decision. Good API design defines narrow scopes that match real tasks. A printing application needs `photos.read`, not `photos.write`. A calendar reader needs `calendar.events.read`, not full account access.

Developers should also avoid using OAuth 2.0 to collect more data than the task requires. Requesting broad scopes at login because they might be needed later violates least privilege. Incremental authorization, where a client asks for extra scopes only when a feature needs them, is the better pattern. See [[12-Scope-Enforcement]] for the enforcement side of this idea.

## Summary

OAuth 2.0 delegates authorization through tokens. It separates the user, the application, the authorization server, and the resource server. It keeps the password at the authorization server. It uses scope to limit access and consent to record permission. It is flexible by design, so modern deployments must add the security decisions of RFC 9700. It does not provide authentication; OpenID Connect builds that layer on top.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Response Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
