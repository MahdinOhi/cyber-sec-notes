---
title: OAuth and SSO Distinction
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - oauth-2.0
  - authentication
  - authorization
  - openid-connect
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749 OAuth 2.0 Authorization Framework
  - OpenID Connect Core 1.0
  - RFC 9700 OAuth Security Best Current Practice
---

# OAuth and SSO Distinction

> [!info]+ Key idea
>
> OAuth 2.0 is an authorization framework. It lets an application obtain limited access to a resource. It does not tell the application who the user is. SSO that needs identity uses OpenID Connect or SAML on top of, or beside, OAuth 2.0.

## Why this note exists

Few topics in identity cause as much confusion as the relationship between OAuth 2.0 and SSO. People say "login with OAuth" when they mean OpenID Connect. Documentation describes OAuth 2.0 as an authentication protocol when it is not. This note corrects that confusion carefully.

> [!important]+ Never describe OAuth 2.0 alone as authentication
>
> OAuth 2.0 is an authorization framework defined in RFC 6749. It answers "what may this application do on behalf of a user?" It does not define how the application learns who the user is. OpenID Connect adds that. See [[13-OIDC-for-SSO]].

## What OAuth 2.0 does

OAuth 2.0 defines a framework for third-party applications to obtain limited access to HTTP resources. It introduces four roles.

- The resource owner is usually the user who can grant access.
- The client is the application that wants access.
- The authorization server issues access tokens after the owner grants access.
- The resource server hosts the protected data and accepts access tokens.

The client asks for access with a scope. The authorization server obtains the owner's permission and issues an access token. The client presents the token to the resource server. The resource server checks it and serves the request.

That is delegated authorization. It solves a specific problem. A user can let a printing service read their photos without giving that service their password.

## What OAuth 2.0 does not do

OAuth 2.0 deliberately leaves authentication out of scope. RFC 6749 states that the framework is not an authentication protocol.

A client that receives an access token knows that some party authorized access to a resource. It does not know the identity of the user. It does not know when authentication happened. It does not know which method was used.

An access token may be opaque. An opaque token carries no readable identity information. A client in possession of one cannot learn a subject identifier from it.

Even when a token is a JWT, decoding it does not provide identity in a secure sense. The token may be intended for a resource server, not for the client. The client may not be the audience. Treating an access token as proof of identity is a design error.

## How OpenID Connect fills the gap

OpenID Connect 1.0 is an identity layer on top of OAuth 2.0. It adds three things.

1. The `openid` scope. It requests an authentication event.
2. The ID token. It is a signed JWT that proves authentication and carries claims such as issuer, subject, audience, and authentication time.
3. The UserInfo endpoint. It returns profile claims.

With OpenID Connect, the client receives both an ID token and possibly an access token. The ID token proves who the user is. The access token authorizes API calls. The two must not be confused.

| Artifact | Purpose | Audience | Used by |
|---|---|---|---|
| ID token | Proves authentication | The client | The client validates it |
| Access token | Authorizes API access | The resource server | The resource server validates it |
| Refresh token | Obtains a new access token | The authorization server | The client uses it at the token endpoint |

A client should never use an access token as proof of login. A resource server should never use an ID token to authorize an API call.

## Comparison table

| Question | OAuth 2.0 | OpenID Connect | SAML 2.0 |
|---|---|---|---|
| What is it? | Authorization framework | Identity layer on OAuth 2.0 | Assertion and SSO standard |
| Does it authenticate the user? | No | Yes | Yes |
| Main artifact | Access token | ID token plus access token | Signed XML assertion |
| Protocol family | IETF RFC 6749 | OpenID Foundation | OASIS |
| Typical use | API delegation | Web and mobile login | Enterprise federation |
| Can it provide SSO alone? | No | Yes | Yes |

The short answer is that OAuth 2.0 alone cannot provide SSO. SSO requires an authentication decision. OpenID Connect or SAML supplies it.

## Why the confusion persists

Several reasons explain the mix-up.

The authorization code flow is shared. OpenID Connect reuses it. A developer who implements the flow may think the whole system is OAuth.

Many providers use OAuth 2.0 endpoints for login. The endpoints are the same. The `openid` scope and the ID token make the difference.

Popular documentation uses loose language. A button that says "Sign in with OAuth" is usually OpenID Connect underneath.

The terms are related. OpenID Connect specifies its interactions using OAuth 2.0 messages. It is fair to say that OpenID Connect builds on OAuth 2.0. It is not fair to say that OAuth 2.0 is authentication.

## Architectural relationship

The diagram below shows how the pieces fit. OAuth 2.0 provides the transport and token machinery. OpenID Connect adds identity on top. Applications use the ID token for login and the access token for APIs.

```mermaid
flowchart TD
  O["OAuth 2.0 framework RFC 6749"] -->|"authorization code flow"| T["Token endpoint machinery"]
  T -->|"access token"| API["API authorization"]
  OIDC["OpenID Connect identity layer"] -->|"uses"| T
  OIDC -->|"ID token"| LOGIN["User authentication for client"]
  SAML["SAML 2.0"] -->|"signed assertion"| LOGIN
  LOGIN -->|"creates"| SESS["Application session"]
```

SAML is a separate standard. It does not build on OAuth 2.0. All three can support SSO when used correctly, but only OpenID Connect and SAML supply identity.

## Security consequences of the confusion

Treating OAuth 2.0 as authentication leads to concrete problems.

A client may call a UserInfo-like endpoint with an access token and trust the response. If the token's audience is the resource server rather than the client, a malicious resource server can return false identity data.

A client may decode a JWT access token and read a subject claim. If it does not validate issuer and audience, an attacker can supply a token from a different context.

A client may treat any successful authorization as a login. An authorization code can be issued for a delegation that has no authentication event tied to it.

A client may skip the nonce check because it thinks the code is enough. The nonce binds an ID token to one request.

Current OAuth security guidance in RFC 9700 strengthens the framework. It says the implicit grant should not be used and the Resource Owner Password Credentials grant must not be used. It requires exact redirect URI string matching. It says public clients must use PKCE and authorization servers must support it and mitigate downgrade. These rules protect authorization. They do not turn OAuth 2.0 into authentication.

## Practical example: choosing the right token

The following Python function illustrates the decision a client should make. It assumes both tokens were already validated by a maintained library.

```python
def describe_tokens(tokens: dict) -> None:
    if "id_token" in tokens:
        claims = tokens["id_token"]
        print("Authenticated subject:", claims["sub"])
    else:
        print("No ID token: authentication not proven")
    if "access_token" in tokens:
        print("Access token available for API calls")
    else:
        print("No access token for API calls")

sample = {
    "id_token": {"sub": "synthetic-user-07"},
    "access_token": "synthetic-access-token-reference",
}
describe_tokens(sample)
```

Purpose: the function shows that identity comes from the ID token, not the access token. Prerequisites: Python 3. Dependencies: none. No real token is shown.

Expected output is three lines naming the subject, confirming the access token, and noting both are present. If the ID token is removed, the output says authentication is not proven. Security considerations: the example does not validate tokens. Limitations: it does not check audience or issuer.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common phrases and what they mean

A table of phrases helps a reader interpret documentation.

| Phrase heard | Likely meaning | Correct interpretation |
|---|---|---|
| OAuth login | OpenID Connect login | Authentication comes from the ID token |
| OAuth token | Access token or ID token | Ask which one and what its audience is |
| OAuth SSO | OpenID Connect or SAML SSO | OAuth 2.0 alone is not sufficient |
| Bearer token login | Often insecure token-as-session pattern | Validate and bind tokens before use |
| Social login | OpenID Connect with a consumer provider | Identity proof from the provider |

A reader who hears these phrases should ask one question. Where is the authentication proof, and who validates it?

## The four roles in detail

Understanding the roles makes the distinction clear.

The resource owner is the entity that can grant access to a protected resource. In most consumer cases it is a person. In enterprise cases it may be an organisation represented by a user.

The client is the application requesting access. It may be a server-side web application, a single-page application, a mobile app, or a command-line tool. The client may be confidential, meaning it can keep a secret, or public, meaning it cannot.

The authorization server is the service that issues tokens after the owner grants access. It may also authenticate the user. In OpenID Connect this same server is called the OpenID Provider when it issues identity claims.

The resource server hosts the protected data. It accepts and validates access tokens. It may be a separate API or part of the same service as the authorization server.

A login flow involves only some of these roles. OpenID Connect adds the relying party and the OpenID Provider. The relying party is the client that wants identity. The OpenID Provider is the authorization server that issues the ID token.

## Scope and consent

Scope is a string that names a permission. OAuth 2.0 uses scopes to limit what a token can do. A client requests scopes. The authorization server may ask the user to consent.

Consent is about authorization, not authentication. A user approving a scope is allowing access. That approval does not say the user has just authenticated. A consent screen may appear even when the user has a long-standing session at the provider.

OpenID Connect uses the special `openid` scope to request authentication. Other scopes such as `profile` and `email` request claims. A client should request only the scopes it needs. See [[13-OIDC-for-SSO]].

## Access token audiences

An access token is issued for a resource server. Its audience identifies that server. A client should not try to read identity from it.

A resource server must validate the token. It checks the signature, issuer, audience, expiry, and scopes. An opaque token is validated by calling the authorization server's introspection endpoint. A JWT token can be validated locally with published keys.

An ID token has a different audience. It is issued for the client. The client validates it. The resource server should not rely on it for API authorization.

## Real-world scenario: the photo printer

A user has photos at a storage service. They ask a printing service to print them. The printing service redirects the user to the storage service. The user authenticates at the storage service and approves a scope that allows reading photos. The storage service issues an access token to the printing service.

The printing service can now read photos. It still does not know who the user is unless the storage service also provides an ID token through OpenID Connect.

If the printing service treats the access token as identity, it may grant access to the wrong account. If a malicious resource server returns false profile data from a custom endpoint, the printing service may trust a lie. The ID token, validated correctly, prevents this.

## Security consequences revisited

A client that uses an access token for login often skips audience checks. An attacker can present a token intended for a different resource. The client sees a valid signature and accepts it. This is a confused deputy problem.

A client that stores an access token in a browser cookie may expose it to scripts. The token can then be used to call APIs. A session cookie is a safer pattern.

A client that assumes the authorization code proves authentication ignores the nonce. A replayed ID token may then be accepted.

The fix is discipline. Use the ID token for identity. Validate it fully. Keep the access token for the API it was issued for. Keep tokens server side.

## Detailed STRIDE review

Spoofing: an attacker uses a stolen access token to call an API. Sender-constrained tokens and short lifetimes reduce this.

Tampering: an attacker changes a token claim. Signature validation detects it.

Repudiation: an authorization decision cannot be traced. Log issuer, client, scopes, and result.

Information disclosure: a client treats an access token as identity and sends it to a profile endpoint that leaks it. Keep tokens in the right store.

Denial of service: a token endpoint is flooded. Use rate limits.

Elevation of privilege: a token for one audience is accepted by another service. Validate audience strictly.

Residual risk includes a compromised authorization server. No client-side check detects a valid token issued by a hostile server.

## Current security guidance in brief

RFC 9700 is the current OAuth Security Best Current Practice. Its rules matter when OAuth 2.0 is used with OpenID Connect.

- The implicit grant should not be used.
- The Resource Owner Password Credentials grant must not be used.
- Redirect URIs must match exactly as strings.
- Public clients must use PKCE.
- PKCE is recommended for confidential clients.
- Refresh tokens for public clients must be sender-constrained or rotated.
- Authorization servers must support PKCE and mitigate downgrade.
- The S256 method is the only PKCE method that does not expose the verifier.

These rules make the shared machinery safer. They do not make OAuth 2.0 an authentication protocol.

## Grant types and authentication

The authorization code grant is the common base. OpenID Connect uses it with the `openid` scope and adds an ID token.

The client credentials grant is for machine-to-machine access. There is no user. It cannot provide SSO.

The device authorization grant is for devices with limited input. A user authorizes on another device. OpenID Connect can be used with it when identity is needed.

The implicit grant and the Resource Owner Password Credentials grant should not be used in new systems. Current guidance is explicit. See the OAuth 2.0 category of this domain.

## Key takeaways

Four rules prevent most errors. OAuth 2.0 authorizes; it does not authenticate. The ID token proves identity; the access token authorizes APIs. Only a validated ID token or a validated SAML assertion should create a login session. Current guidance says which grants and token patterns are safe.

## Why precision matters in documentation

A note that calls OAuth 2.0 an authentication protocol teaches the wrong model. A developer who believes it may build a login system from access tokens. A reviewer who believes it may approve an insecure design. Precise language is a security control in documentation.

Use these sentences. OAuth 2.0 is an authorization framework. OpenID Connect is an identity layer on OAuth 2.0. SAML is an assertion standard that supports SSO. An ID token proves authentication; an access token authorizes API access.

Avoid these sentences. OAuth 2.0 authenticates the user. The access token identifies the user. Decoding the JWT logs the user in. Each is wrong.

## Cross-domain links

The OAuth 2.0 category of this domain covers the framework in depth. The OpenID Connect category covers ID token validation. The SAML category covers assertions. The Authorization category covers access control after identity is known. This note deliberately does not repeat those explanations.

## Final test

Ask three questions of any design that claims SSO. Where does authentication happen? What artifact proves it? Who validates that artifact? If the answer names only an OAuth 2.0 access token, the design is incomplete. If it names a validated ID token or SAML assertion, it has the identity half.

## Closing perspective

The distinction is small in words and large in consequences. Authorization and authentication are different questions. A secure SSO system answers both, with the right artifact for each.

## Extended discussion

This section covers roles, scopes, tokens, and current guidance.

### The four roles in practice

The resource owner grants access. The client requests it. The authorization server issues tokens. The resource server accepts them. A login uses only some of these roles. OpenID Connect adds the relying party and the OpenID Provider.

### Scope and consent

Scope names a permission. Consent is about authorization, not authentication. An approval does not say the user just authenticated. OpenID Connect uses the special openid scope to request authentication.

### Token audiences

An access token is issued for a resource server. An ID token is issued for the client. A client must not read identity from an access token. A resource server must not authorize with an ID token.

### Current guidance

RFC 9700 says the implicit grant should not be used and the Resource Owner Password Credentials grant must not be used. It requires exact redirect matching. Public clients must use PKCE. Authorization servers must support PKCE and mitigate downgrade.

### Documentation precision

Use precise sentences. OAuth 2.0 is an authorization framework. OpenID Connect is an identity layer. SAML is an assertion standard. An ID token proves authentication; an access token authorizes API access.

## Additional depth

The theme of the OAuth and authentication distinction benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

### Principles

Start with the trust boundary. Every SSO design has a central authority and several relying parties. The authority authenticates. The relying parties validate proof. The boundary between them is where security lives.

Validate everything. A signature confirms integrity but not intent. The issuer must be expected. The audience must match. The time window must be current. The request binding must be present. Each check narrows what the system accepts.

Keep sessions separate. The central session and each application session are different records with different lifetimes. Ending one does not end the others. Logout and revocation must reach every layer.

Use least privilege. Trust one issuer per application. Request only needed scopes. Release only needed attributes. Remove stale federation links and retired clients.

### Common failure patterns

Configuration errors cause most incidents. A wildcard redirect address, a wrong issuer, a missing nonce check, or a stale certificate produces either an outage or a vulnerability. A change process with review prevents many of these.

Time errors are frequent. Clock drift invalidates proof. A small bounded leeway helps but cannot hide large drift. Synchronise clocks across all participants.

Revocation is often incomplete. Disabling an account stops new logins but not existing sessions. A complete response ends sessions, revokes tokens, signals applications, and rotates keys when needed.

### Operational practice

Maintain an inventory. Record the issuer, client identifiers, redirect addresses, key sources, and logout endpoints for every application. A missing entry becomes an incident.

Export logs. An attacker who controls one component should not erase evidence. Join records with a correlation identifier. Filter tokens and secrets.

Test regularly. Exercise login, silent login, logout, revocation, and key rotation in a lab. Negative tests matter more than positive ones because they prove the boundaries work.

### Security analysis using STRIDE

Spoofing is addressed by signatures, issuer checks, and protected cookies. Tampering is addressed by signatures and exact matching. Repudiation is addressed by complete logs. Information disclosure is addressed by attribute minimisation and log filtering. Denial of service is addressed by rate limits and redundant instances. Elevation of privilege is addressed by audience checks and tenant filters.

Residual risk remains. A compromised central authority can issue valid proof. Short sessions and step-up authentication limit the damage. No protocol removes the need to protect the authority.

### Practical verification

A lab should confirm the following behaviours.

1. A valid authentication creates exactly one central session and one session per application.
2. A second application signs in silently.
3. Invalid proof is rejected and creates no session.
4. A changed issuer, audience, or request binding is rejected.
5. Logout reaches every session when configured.
6. A disabled account loses new access and its sessions end.
7. Logs contain the correlation identifier and no secrets.

Each result should be recorded. A failed check is a finding to resolve.

### Advanced considerations

At scale, automation matters. Provisioning creates accounts. Reconciliation finds orphans. Key rotation runs on a schedule. Analytics detect unusual patterns. A manual process does not scale and drifts over time.

In a Zero Trust design, SSO supplies identity and authentication context. A policy engine combines that with device and network signals. SSO is one input, not the whole decision.

Migration is gradual. Applications move one at a time. A broker can translate protocols. A recorded owner and a rollback path keep the migration safe.

### Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

OAuth 2.0 is delegated authorization, never authentication on its own. OpenID Connect adds an ID token so a client learns who the user is. SAML supplies identity through signed assertions. SSO requires one of those identity layers and never OAuth 2.0 alone.

## References

- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) - IETF. October 2012. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [Bearer Token Usage, RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) - IETF. October 2012. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) - IETF. May 2015. Accessed 2026-11-27.
- [Microsoft Learn: Authentication vs authorization](https://learn.microsoft.com/azure/active-directory/develop/authentication-vs-authorization) - Microsoft. Accessed 2026-11-27.
