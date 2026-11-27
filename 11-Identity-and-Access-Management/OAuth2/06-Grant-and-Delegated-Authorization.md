---
title: Grant and Delegated Authorization
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth2
  - grants
  - delegation
  - rfc-6749
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 8628
---

# Grant and Delegated Authorization

> [!info]+ Key idea
>
> A grant is the method a client uses to obtain an access token. OAuth 2.0 defines several grants for different situations, and RFC 9700 states which of them are acceptable today. Delegation means the client acts with limited authority given by another party.

> [!warning]+ Legacy grants are not current practice
>
> RFC 9700 states that the implicit grant SHOULD NOT be used and that the resource owner password credentials grant MUST NOT be used. New designs should use authorization code with PKCE, client credentials, device authorization, or refresh tokens.

## Introduction

The word grant appears throughout OAuth 2.0 documentation. It has a specific meaning. A grant is a defined procedure for obtaining an access token. The procedure determines who is involved, which endpoint is used, what evidence is presented, and whether the resource owner participates.

Choosing a grant is an architecture decision. A browser application cannot keep a secret. A background service has no user to ask. A television has no keyboard. Each situation needs a different procedure. RFC 6749 defines four grants and allows extensions. Later specifications add more.

This note explains grants as a concept and compares them. It records the current status of each grant under RFC 9700. [[19-Legacy-Grant-Types-and-Status]] gives the full historical treatment. The individual grant notes cover the recommended procedures in detail.

## What delegation means

Delegation is the transfer of limited authority. In OAuth 2.0 the resource owner delegates a subset of their access to a client. The authorization server records the delegation as a grant and issues a token. The client presents the token to the resource server.

The authority chain has three links. First, the resource owner has access to a resource. Second, the resource owner approves a client's request. Third, the authorization server issues a token that represents the approved access. The client never receives the resource owner's full credential.

This chain is different from impersonation. When one service impersonates another, it acts exactly as the other party. When a client uses OAuth 2.0 delegation, it acts with a smaller set of permissions than the user. Scope defines that smaller set.

> [!note]+ Delegation does not transfer identity
>
> A delegated token says what the client may do. It does not say that the client is the user. An API that treats an access token as proof of user identity has confused authorization with authentication.

## The authority chain in a diagram

The diagram below shows how authority moves from the resource owner to the API call. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  RO["Resource owner holds access"] -->|"approves requested scopes"| AS["Authorization server records grant"]
  C["Client registers and requests access"] -->|"authorization request"| AS
  AS -->|"issues access token with scope and audience"| C
  C -->|"presents token"| RS["Resource server"]
  RS -->|"validates token then applies policy"| DATA["Protected resource"]
```

Read the diagram as a chain of checks. The resource owner approves. The authorization server records. The client presents. The resource server validates. If any check fails, the chain is broken and access is denied.

## Grants defined by RFC 6749

RFC 6749 defines four grants. Each has a `grant_type` value used at the token endpoint.

The authorization code grant uses an intermediate code. The client receives the code through the browser and exchanges it on the back channel. With PKCE it is the recommended grant for user-facing clients. Its `grant_type` is `authorization_code`.

The implicit grant returns an access token directly in the redirect. Its response type is `token`. RFC 9700 states that it SHOULD NOT be used because tokens are exposed in the front channel.

The resource owner password credentials grant asks the client to collect the user's password and send it to the token endpoint. Its `grant_type` is `password`. RFC 9700 states that it MUST NOT be used. It destroys the central benefit of OAuth 2.0.

The client credentials grant lets the client act on its own behalf. Its `grant_type` is `client_credentials`. No resource owner interacts. It is suitable for service-to-service calls.

## Authorization code with PKCE

The authorization code grant is the default choice when a user is present. PKCE adds a verifier created by the client. The client sends a hashed challenge in the authorization request and the verifier in the token request. The authorization server compares them.

RFC 7636 defines PKCE. RFC 9700 requires public clients to use it, recommends it for confidential clients, requires authorization servers to support it, and requires mitigation of downgrade attempts. S256 is the only acceptable method because the plain method exposes the verifier.

The grant works for server-side web applications, single-page applications, mobile applications, and desktop applications. It keeps tokens off the front channel and gives the authorization server a way to authenticate the client. [[14-Authorization-Code-Grant]] and [[15-PKCE]] describe it fully.

## Implicit grant

The implicit grant was designed for browser applications that could not keep a secret and could not call the token endpoint freely at the time. It returns the access token in a URI fragment after user approval.

The design has weaknesses. Tokens appear in browser history and can be captured by script on the page. There is no reliable way to authenticate the client. Refresh tokens are not issued. RFC 9700 states that the implicit grant SHOULD NOT be used. A modern browser application should use authorization code with PKCE.

Readers may encounter the implicit flow in old documentation. Treat such guidance as outdated. [[19-Legacy-Grant-Types-and-Status]] lists the reasons it was retired.

## Resource owner password credentials grant

The ROPC grant asks the client to collect a username and password. The client sends them to the token endpoint. The authorization server returns a token.

This pattern defeats delegation. The client sees the user's full credential. It also prevents modern authentication methods such as multi-factor authentication from working properly, because the client cannot perform the interactive steps. RFC 9700 states that this grant MUST NOT be used.

Some legacy systems still depend on it. A migration should move those clients to authorization code with PKCE or to the device authorization grant. Until then, the credential should be handled as a high-risk exception with compensating controls.

## Client credentials grant

The client credentials grant has no resource owner. The client authenticates at the token endpoint and receives a token that represents the client itself. The subject of the token is the client, not a person.

This grant is appropriate for background jobs, scheduled tasks, and service-to-service calls. It is not appropriate when acting on behalf of a user. A service that uses client credentials to read a user's private data has no delegation record for that user.

RFC 9700 applies general token requirements here. The token must have a narrow scope and a clear audience. Client authentication should use a strong method. [[16-Client-Credentials-Grant]] covers the flow.

## Extension grants

RFC 6749 allows additional grants. Several extensions are widely used.

The device authorization grant, defined in RFC 8628, supports devices with limited input ability. A television displays a short code and a verification address. The user enters the code on a phone or computer. The device polls the token endpoint until approval. [[17-Device-Authorization-Grant]] explains it.

Token exchange, defined in RFC 8693, lets a service trade one token for another. It is useful when crossing trust boundaries between systems.

The JWT bearer grant lets a client present a signed assertion as authorization. It is defined in an extension specification and requires careful validation of the assertion.

Extensions should be evaluated against RFC 9700 just like base grants. A new grant does not automatically inherit good security properties.

## How the server selects a grant

The authorization server does not accept any grant a client names. It checks the grant against the registration record. A client registered for authorization code only must be rejected when it requests client credentials.

The server also considers the endpoint. Interactive grants use the authorization endpoint to obtain consent, then the token endpoint. Client credentials uses only the token endpoint. Device authorization uses a separate device authorization endpoint and then the token endpoint.

The server considers client type. A public client cannot authenticate reliably at the token endpoint. It must use PKCE with the authorization code grant, or the device authorization grant with appropriate constraints. A confidential client can use stronger authentication methods.

Finally, the server considers policy. Some organizations require step-up authentication for sensitive scopes. Others restrict certain grants to clients in a particular network zone.

## Grant selection guide

| Situation | Appropriate grant | Reason |
|---|---|---|
| Server-side web application with a user | Authorization code with PKCE | Back channel exchange and client authentication |
| Browser single-page application | Authorization code with PKCE | No secret can be kept in the browser |
| Mobile or desktop application | Authorization code with PKCE | Public client with code interception risk |
| Background service with no user | Client credentials | Client acts on its own behalf |
| Television or printer | Device authorization | No keyboard for interactive login |
| Renewing an access token | Refresh token grant | Avoids repeating user interaction |
| Legacy interactive client | Authorization code with PKCE migration | Replaces deprecated grants |

## Current status under RFC 9700

The following rules are normative for modern deployments.

- Authorization servers MUST support PKCE and MUST mitigate PKCE downgrade.
- Public clients MUST use PKCE. PKCE is RECOMMENDED for confidential clients.
- Only S256 may be used. The plain method MUST NOT be used.
- The implicit grant SHOULD NOT be used.
- The resource owner password credentials grant MUST NOT be used.
- Redirect URIs must be matched with exact string comparison.
- Refresh tokens for public clients must be sender-constrained or rotated.

These rules are not suggestions for high-security systems only. They are the baseline. [[30-RFC-9700-OAuth-Security-BCP]] explains the reasoning behind each one.

## Practical example: inspecting a token request

The example below parses a form-encoded token request and reports its grant type. It is a small lab utility written in Python.

```python
import urllib.parse

sample_body = "grant_type=authorization_code&code=synthetic-code&redirect_uri=https%3A%2F%2Fapp.synthetic.example%2Fcb"

params = urllib.parse.parse_qs(sample_body, keep_blank_values=False)
grant = params.get("grant_type", [""])[0]

if grant == "authorization_code":
    print("User-delegated grant; require code, redirect URI, and PKCE verifier")
elif grant == "client_credentials":
    print("Client-only grant; require client authentication")
elif grant == "password":
    print("Deprecated grant; reject under RFC 9700")
elif grant == "refresh_token":
    print("Renewal grant; check rotation or sender constraint")
else:
    print("Unrecognised grant; reject")
```

Purpose: show how an authorization server can branch on the grant type.

Prerequisites: Python 3.

Dependencies: none beyond the Python standard library.

Explanation: `parse_qs` decodes the form body into a dictionary of lists. The first value of `grant_type` selects a branch. Each branch names the checks that apply. The `password` branch is a rejection path, not a supported flow.

Expected output format: one explanatory line. For the sample body, the line describes the authorization code grant.

Error handling: a missing or repeated `grant_type` should produce an `invalid_request` error in a real server. The example defaults to an empty string.

Security considerations: never log the full request body because it may contain a code or a refresh token. Log only the grant type and a request identifier.

Limitations: the example performs classification only. It does not validate any token. It was not executed while writing this note, so no captured output is claimed.

## Security considerations

Grant selection is a security control. A permissive server that accepts every grant type gives an attacker more options. Register only the grants a client needs.

Protect the token endpoint against credential guessing. Apply rate limits and lockouts where appropriate. Use strong client authentication for confidential clients. Never accept a password from a client for the ROPC grant.

Validate every parameter against the registration record. Reject unknown scopes. Reject redirect URIs that do not match exactly. Reject a code presented by a different client.

## Grants and trust boundaries

Each grant crosses a different set of trust boundaries. Mapping them helps explain the checks.

In the authorization code grant, the front channel crosses from the authorization server to the user's browser and back to the client. This boundary is exposed. PKCE and state protect it. The back channel crosses from client to authorization server. This boundary is protected by TLS and client authentication.

In the client credentials grant, there is no browser. The only boundary is the token endpoint. The authorization server must authenticate the client strongly, because the token represents that client alone. A weak secret at this boundary gives an attacker the client's full access.

In the device authorization grant, the user and the device are on different systems. The device polls the token endpoint. The user approves on a separate device. The boundary between polling and approval must be protected by a short device code and a short user code, and the token endpoint must refuse polling until approval occurs.

In the refresh grant, the client presents a long-lived credential to the token endpoint. The boundary is protected by rotation or sender constraining under RFC 9700.

## Grant policy example

A synthetic organization defines the following policy. Server-side web applications may use authorization code with PKCE and may receive refresh tokens. Browser applications may use authorization code with PKCE and receive rotated refresh tokens in a secure cookie, or no refresh token at all. Background services may use client credentials with mutual TLS. No client may use the password grant. Devices without keyboards may use the device authorization grant with a ten-minute code lifetime.

The authorization server enforces this policy from the registration record. It rejects a token request whose grant type is not in the client's allowed list. It rejects a request that uses a grant type incompatible with the client type. It logs each rejection with a request identifier.

Policy enforcement at this layer is cheaper and more reliable than relying on application developers to choose correctly. It also makes audits possible, because the server can report which grant types are in use.

## Historical perspective

The original OAuth 2.0 framework was published in 2012. At that time browser applications had limited options and the implicit grant seemed reasonable. The threat landscape changed. Token interception through browser history, malicious script, and open redirects became better understood. PKCE, originally written for mobile applications, was recognized as useful for all public clients.

The security best current practice was first published as RFC 8252 for native applications and later consolidated. RFC 9700, published in January 2025 as BCP 240, is the current statement. It deprecates the implicit grant and forbids ROPC. It raises PKCE from optional to required for public clients. It also tightens redirect URI matching and refresh token handling.

A reader studying older material must apply this history. A design that was acceptable in 2014 is not automatically acceptable now.

## Choosing grants for synthetic lab scenarios

The following scenarios are useful when practising grant selection in an isolated lab.

A synthetic reporting dashboard runs on a server and displays metrics for a signed-in user. Choose authorization code with PKCE. The client is confidential if it keeps a secret, but PKCE is recommended in any case. Add a refresh token for silent renewal.

A synthetic single-page application runs entirely in the browser. Choose authorization code with PKCE. Treat the client as public. Keep tokens in memory and use a rotated refresh token only if the platform storage is adequate.

A synthetic nightly job exports data to a warehouse. No user is present. Choose client credentials with a narrow scope and mutual TLS authentication. The token subject is the job's service identity.

A synthetic conference-room display has no keyboard. Choose the device authorization grant. The display shows a short user code, and an administrator approves it on a phone.

A synthetic legacy desktop tool currently asks for a username and password. Do not keep the password grant. Plan a migration to authorization code with PKCE using a loopback redirect URI.

## Grant negotiation failures

An authorization server rejects a grant request for several reasons. Understanding them speeds up debugging.

If the client is not registered, the error is `invalid_client`. If the grant type is not in the registration record, the error is `unauthorized_client` or `invalid_grant` depending on the endpoint. If the redirect URI does not match exactly, the authorization endpoint rejects the request before a code is issued. If PKCE fails, the token endpoint returns `invalid_grant`.

A common operational problem is a mismatch between the metadata document and the actual server configuration. A client may read an authorization endpoint from metadata, then find that the endpoint rejects a grant type that metadata advertises. The client should check the `grant_types_supported` field but still handle rejection gracefully.

Another problem is clock skew. Short-lived codes and tokens depend on accurate time. A client whose clock is wrong may refresh too early or treat a valid token as expired. Use network time synchronization in lab and production systems.

## Common mistakes

A common mistake is selecting client credentials for a user-facing application because it is simpler. The resulting token has no user context, so the API cannot apply user-level authorization.

Another mistake is assuming that a refresh token grant means a user is present. It only means a prior grant exists. If the user's consent was revoked, the refresh must fail.

A third mistake is copying an implicit flow example from an old tutorial. The correct pattern for a browser application is authorization code with PKCE.

## Checklist for grant configuration

A configuration review should confirm the following points.

- Each registered client lists only the grants it needs.
- No client is registered for the password grant.
- No client is registered for the implicit response type.
- Public clients are marked public and cannot authenticate with a secret.
- S256 PKCE is enforced for code requests.
- Refresh tokens are rotated or sender-constrained for public clients.
- The token endpoint rejects duplicate grant type parameters.
- Logs record grant type and outcome but never credentials.

If any item fails, the authorization server is issuing tokens under weaker rules than RFC 9700 requires.

## Grant inventory report

An organization should produce a grant inventory at least annually. The report lists each registered client, its allowed grants, its client type, its scope set, and the date of last use. Unused clients are candidates for retirement. A grant type that no client uses should be disabled at the authorization server. This reduces the attack surface and makes the next audit simpler.

## Documenting grant decisions

Each client's grant choice should be documented with a reason. A reviewer can then tell whether a machine client truly has no user or whether a developer chose client credentials to avoid a redirect. A one-line rationale in the registration record saves hours during an audit.

## Grant selection and least privilege

Least privilege applies to grants as well as to scopes. A client that does not need to act for a user should not receive a user-delegated grant. A client that has no keyboard should not be forced into an interactive flow it cannot complete. A client that only needs renewal should not repeat a full authorization request. Matching the grant to the client reduces both risk and operational friction.

## Full comparison of all grants

The following table brings the grant properties together for revision.

| Grant | User consent | Front-channel token | Refresh token | Current status |
|---|---|---|---|---|
| Authorization code with PKCE | Yes | No | Common | Recommended |
| Implicit | Yes | Yes | No | SHOULD NOT be used |
| Password | Yes | No | Possible | MUST NOT be used |
| Client credentials | No | No | Not normal | Recommended for machines |
| Device authorization | Yes on second device | No | Possible | Recommended for limited input |
| Refresh token | Prior consent | No | Rotates | Recommended with constraints |
| Token exchange | Depends | No | Depends | Extension, evaluate carefully |

A student should be able to explain each row without looking. The reasons follow from two questions. Does a user need to approve? Can the client keep a secret? Answer those questions and the grant choice usually follows.

## Summary

A grant is a procedure for obtaining a token. Use authorization code with PKCE when a user is present, client credentials for machine-only work, device authorization for limited-input devices, and refresh tokens for renewal. Do not use the implicit grant or ROPC. Match grants to registered clients and apply RFC 9700 requirements at every step.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8628: OAuth 2.0 Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
