---
title: RFC 9700 OAuth Security BCP
module: Identity and Access Management
category: OAuth 2.0
difficulty: Advanced
tags:
  - oauth-2.0
  - rfc-9700
  - best-current-practice
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# RFC 9700 OAuth Security BCP

> [!info]+ Key idea
>
> RFC 9700 (BCP 240, January 2025) is the current OAuth 2.0 Security Best Current Practice. It turns years of incident-driven lessons into concrete requirements: exact redirect URI matching, PKCE for all authorization code clients, no implicit grant, no Resource Owner Password Credentials, sender-constrained or rotated refresh tokens, and strict validation of issuer and audience.

## 1. Introduction: why a best current practice is needed

RFC 6749 defined the OAuth 2.0 framework in 2012. It was a specification of the protocol mechanics, not a security deployment guide. It allowed several grant types, left some validation choices to implementers, and was written before the ecosystem understood how OAuth tokens would be attacked at scale.

RFC 6819 later collected threats. RFC 9700, published in January 2025 as Best Current Practice 240, supersedes that earlier threat document and states what implementers must and should do today. It uses normative language such as MUST and SHOULD, so it is more than a set of suggestions. It is the reference that a reviewer should cite when assessing an OAuth deployment.

> [!important]+ Current status
>
> RFC 9700 is the current OAuth security BCP as of 2026-11-27. Treat any design that permits the implicit grant, the Resource Owner Password Credentials grant, wildcard redirect URIs, or public clients without PKCE as behind current guidance.

## 2. Scope and language

The document applies to OAuth 2.0 as defined in RFC 6749 and to related extensions. It addresses clients, authorization servers, and resource servers. It does not redefine OAuth 2.0; it constrains how the protocol should be used.

Normative terms follow RFC 2119 conventions. MUST means a requirement that a conforming implementation cannot ignore. SHOULD means a strong recommendation that may be departed from only for a documented reason. MAY means an optional choice. This note preserves that language when summarising requirements.

## 3. Requirements at a glance

| Area | RFC 9700 position | Detailed note |
|---|---|---|
| Authorization code with PKCE | Default grant for interactive clients | [[15-PKCE]], [[36-Authorization-Code-with-PKCE-Flow]] |
| Implicit grant | SHOULD NOT be used | [[19-Legacy-Grant-Types-and-Status]] |
| Resource Owner Password Credentials | MUST NOT be used | [[19-Legacy-Grant-Types-and-Status]] |
| Redirect URI | Exact string matching required | [[21-Redirect-URI-Validation]] |
| PKCE for public clients | MUST | [[15-PKCE]] |
| PKCE for confidential clients | RECOMMENDED | [[15-PKCE]] |
| PKCE method | S256 required, downgrade mitigated | [[15-PKCE]] |
| Refresh tokens for public clients | Sender-constrained or rotated | [[24-Refresh-Token-Rotation]] |
| State | Required or equivalent binding for redirection flows | [[20-State-Parameter]] |
| Client authentication | Enforce registered method | [[22-Client-Authentication]] |
| Token validation | Check issuer, audience, expiry | [[23-Token-Audience-and-Issuer]] |
| Sender-constrained tokens | Recommended for high-value APIs | [[29-Sender-Constrained-Tokens-DPoP-mTLS]] |

```mermaid
flowchart TD
    A["RFC 9700 BCP 240"] --> B["Grant selection"]
    A --> C["Client controls"]
    A --> D["Server controls"]
    A --> E["Token controls"]
    B --> F["Code with PKCE default"]
    B --> G["Implicit and ROPC prohibited"]
    C --> H["Exact redirect and state"]
    C --> I["Client authentication"]
    D --> J["Issuer identification"]
    D --> K["Single-use codes"]
    E --> L["Issuer audience expiry"]
    E --> M["Rotation or sender constraint"]
```

The diagram groups the requirements by the component that implements them. A learner should read it as a control map rather than a sequence. Every branch must be addressed for a complete deployment.

## 4. Grant type requirements

### 4.1 Authorization code with PKCE

RFC 9700 establishes the authorization code grant with PKCE as the default for interactive clients. The client creates a verifier, derives an S256 challenge, and sends the challenge in the authorization request. The server binds the code to the challenge and requires the verifier at the token endpoint.

Public clients MUST use PKCE. Confidential clients SHOULD use PKCE, because it protects against code injection even when the client can authenticate. Authorization servers MUST support PKCE and MUST mitigate downgrade attacks. In practice this means supporting S256 and rejecting weaker methods for clients capable of S256. See [[15-PKCE]].

### 4.2 Implicit grant

The implicit grant returns an access token directly in the authorization response, usually in the URL fragment. It was designed for browser applications before cross-origin resource sharing and modern browser APIs existed. It exposes tokens in browser history and referrer headers, and it provides no proof that the response reached the intended client.

RFC 9700 states that the implicit grant SHOULD NOT be used. New clients should use the authorization code grant with PKCE. Existing clients should migrate. See [[19-Legacy-Grant-Types-and-Status]].

### 4.3 Resource Owner Password Credentials

The Resource Owner Password Credentials grant (ROPC) asks the user to give their password to the client, which sends it to the authorization server. It defeats the purpose of OAuth, because the client sees the password. It also prevents phishing-resistant multi-factor authentication and makes credential stuffing easier.

RFC 9700 states that ROPC MUST NOT be used. A client that currently uses ROPC should migrate to an interactive grant. An organisation that needs a non-interactive service credential should use the client credentials grant or a workload identity mechanism. See [[19-Legacy-Grant-Types-and-Status]] and [[16-Client-Credentials-Grant]].

### 4.4 Other grants

The client credentials grant is appropriate for machine-to-machine access where no user is present. The device authorization grant is appropriate for input-constrained devices. Refresh tokens extend sessions. Token exchange supports delegation between services. Each has its own security considerations, which are covered in their notes.

## 5. Client requirements

### 5.1 Exact redirect URI matching

The authorization server must require exact string matching of the redirect URI against registered values. The client must not register patterns, and it must send the same value in the authorization and token requests. See [[21-Redirect-URI-Validation]] and [[42-Secure-Redirect-URI-Validation]].

### 5.2 State and request binding

An authorization request that involves a browser redirect must carry state or an equivalent mechanism that binds the response to the transaction. The client generates it, stores it, compares it on the callback, and removes it after use. See [[20-State-Parameter]].

### 5.3 PKCE everywhere possible

Public clients MUST use PKCE. Confidential clients SHOULD use PKCE. The S256 method is the only method that does not expose the verifier in the challenge. Authorization servers must support PKCE and mitigate downgrade. See [[15-PKCE]].

### 5.4 Client authentication

Confidential clients must authenticate at the token endpoint with the method recorded at registration. Public clients must not use a static secret. See [[22-Client-Authentication]].

## 6. Server requirements

### 6.1 Single-use codes

Authorization codes must be short lived and single use. The server binds each code to a client identifier, exact redirect URI, and PKCE challenge. A second presentation is rejected and, where appropriate, invalidates related tokens. See [[26-Authorization-Code-Injection]].

### 6.2 Issuer identification

RFC 9207 defines an `iss` parameter in successful authorization responses. RFC 9700 recommends its use so that clients can detect mix-up attacks. The client checks it against the expected issuer for the transaction. See [[27-Mix-Up-Attacks]].

### 6.3 Token validation support

The authorization server should issue tokens with clear issuer and audience claims and should support introspection for opaque tokens. Metadata (RFC 8414) should advertise endpoints and supported features. See [[09-Authorization-Server-Metadata]].

## 7. Token requirements

### 7.1 Refresh token protection

Refresh tokens issued to public clients must be sender-constrained or rotated. Rotation makes each refresh token single use and detects replay by revoking the family. Sender constraint binds the token to a key or certificate. See [[24-Refresh-Token-Rotation]] and [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

### 7.2 Access token validation

Resource servers must validate the token before granting access. For JWTs this means verifying the signature with an allow-listed algorithm, checking the issuer against trusted metadata, checking that the audience contains this API, and checking expiry with a small leeway. For opaque tokens it means calling introspection and checking `active` and the same claims. See [[39-Access-Token-Validation]] and [[34-Token-Expiration-and-Audience]].

### 7.3 Lifetimes

Access tokens should be short lived. Refresh tokens should have bounded absolute and inactivity lifetimes. Short access token lifetimes reduce the value of theft and make revocation less critical. See [[11-Token-Lifecycle]].

## 8. Security analysis

### 8.1 Assets

The assets are authorization codes, access tokens, refresh tokens, client credentials, private keys, state values, and the user's browser session. Each asset has a different lifetime and a different trust boundary. A code lives for minutes, an access token for minutes to hours, and a refresh token for days.

### 8.2 Trust boundaries

The browser is a boundary that an attacker can influence. The authorization server is trusted. The client callback is a public endpoint. The resource server trusts the authorization server but must not trust a token that fails validation. Client credentials live inside the client boundary; public clients have no such boundary.

### 8.3 Threat categories

Using a STRIDE-like view:

- Spoofing: client impersonation at the token endpoint, issuer confusion, login CSRF.
- Tampering: code injection, parameter manipulation, algorithm confusion.
- Repudiation: weak audit logs that cannot reconstruct a transaction.
- Information disclosure: code or token leakage through referrers, logs, or open redirectors.
- Denial of service: revocation endpoint abuse, replay cache exhaustion.
- Elevation of privilege: token with wrong audience or excessive scope accepted at an API.

RFC 9700 addresses each category with one or more of the controls in this note. No single control covers all categories.

## 9. Migration guidance

### 9.1 Moving off implicit

Replace the implicit flow with authorization code plus PKCE. A browser client can use a maintained library such as `oidc-client-ts` or `openid-client`. The user sees the same sign-in experience. The client no longer receives a token in the URL.

### 9.2 Moving off ROPC

Introduce an interactive authorization flow with PKCE. If a script needs non-interactive access, issue a service credential through the client credentials grant or a platform workload identity. Do not replace ROPC with a stored user password in a configuration file.

### 9.3 Adding PKCE safely

Register the client for S256, add challenge generation to the authorization request, and add verifier transmission to the token request. Test against a server that enforces the challenge before rolling out. Keep the client secret for confidential clients during the transition; do not remove authentication at the same time as adding PKCE.

### 9.4 Hardening redirect URIs

Inventory every registered redirect URI. Remove wildcards and unused entries. Replace each with an exact string. Confirm that the callback path does not redirect. Deploy the client change before removing the old registration, so that users are not locked out.

## 10. Common mistakes and misconceptions

- Treating RFC 9700 as optional advice rather than a best current practice with normative language.
- Citing an OAuth 2.1 draft as the current standard.
- Believing that PKCE removes the need for state.
- Believing that state removes the need for PKCE.
- Keeping implicit or ROPC because "the client is internal".
- Registering wildcard redirect URIs to support local development.
- Assuming a signed JWT is valid without checking issuer, audience, and expiry.
- Using a refresh token without rotation or sender constraint in a public client.

## 11. Summary

RFC 9700 is the current OAuth security baseline. It requires exact redirect URI matching, PKCE with S256, no implicit grant, no ROPC, sender-constrained or rotated refresh tokens for public clients, and strict validation of issuer, audience, and expiry. It recommends state, issuer identification, and sender-constrained tokens. Apply the controls together; each closes a different attack path.

## 12. Historical context and document status

RFC 6749 was published in 2012 as the OAuth 2.0 framework. It solved a real problem: letting an application access a service on behalf of a user without collecting the user's password for that service. It defined roles, endpoints, grant types, and token responses. It did not prescribe a complete security posture, and it allowed patterns that later proved risky.

RFC 6819, published in 2013, was the first OAuth threat model. It catalogued threats such as CSRF, code interception, and token leakage. It was influential but remained a threat document rather than a set of deployment requirements. Over the following decade, researchers and incident responders refined the guidance. PKCE moved from a public-client extension to a baseline control. The implicit grant and ROPC fell out of favour. Issuer identification and sender-constrained tokens were standardised.

RFC 9700, published in January 2025 as BCP 240, consolidates this evolution. It supersedes RFC 6819 and states requirements with normative language. A reviewer in 2026 should cite RFC 9700 as the current baseline and use RFC 6819 only for historical threat background.

> [!warning]+ Do not cite draft OAuth 2.1 as a standard
>
> An OAuth 2.1 specification has been developed as a draft. It is not a final standard and it is not the citation for current requirements. Use RFC 9700 for current security guidance and RFC 6749 plus the relevant extension RFCs for protocol mechanics.

## 13. Mapping requirements to attacks

The table below helps a learner see why each requirement exists. It is an analytical summary; the normative text is in RFC 9700 itself.

| Attack | Requirement that blocks it | Supporting control |
|---|---|---|
| Authorization code interception | PKCE with S256 | Exact redirect URI, TLS |
| Code injection into a session | State and single-use codes | Issuer identification |
| Login CSRF | State bound to browser session | SameSite cookies |
| Client impersonation | Registered client authentication method | Secret or key management |
| Mix-up between providers | `iss` in response, per-provider redirect | Token issuer validation |
| Token replay at another API | Audience restriction | Short access token lifetime |
| Token replay after theft | Sender constraint | Rotation, short lifetime |
| Refresh token theft | Rotation or sender constraint | Family revocation |
| Open redirector abuse | Exact redirect URI matching | Non-forwarding callback path |

No row has a single control that solves every variant. The last column exists because defence in depth is the design principle of the BCP. When a reviewer finds a missing control, the correct question is which attack path opens, not whether another control might compensate.

## 14. Deployment checklist

Use this list before a production release.

1. The authorization server is a maintained product, not bespoke code.
2. Only the authorization code grant with PKCE is enabled for interactive clients.
3. Implicit and ROPC grants are disabled at the server.
4. Every redirect URI is an exact string with an owner and a retirement process.
5. Every interactive request carries single-use random state.
6. Public clients use S256 PKCE with no static secret.
7. Confidential clients use their registered authentication method and ideally PKCE too.
8. Codes are single use and expire within minutes.
9. The authorization server emits `iss` in authorization responses where possible.
10. Resource servers validate signature, issuer, audience, and expiry on every token.
11. Public clients use refresh token rotation or sender-constrained refresh tokens.
12. High-value APIs accept sender-constrained access tokens.
13. Logout revokes refresh tokens at the server.
14. Security events are logged without token values.

A failure on items 3, 6, or 10 should block release. The other items should have documented remediation dates.

## 15. Compliance and audit considerations

An auditor will ask for evidence, not assertions. Useful evidence includes exported server configuration showing disabled grants, a list of registered redirect URIs with owners, a sample authorization request and response with state and `iss`, a token validation configuration with explicit algorithm and audience settings, and lab results showing that a stolen refresh token cannot be reused after rotation.

Retain these artefacts with dates and version numbers. Standards evolve; a control that was acceptable in one year may not be in the next. Record which RFC version the review used. RFC 9700 (BCP 240, January 2025) is the current reference as of 2026-11-27.

Do not treat compliance as a one-time event. Add automated tests for the critical controls so that a future code change cannot silently remove state validation or widen an audience. The labs in this category provide a starting pattern for those tests.

## 16. Relation to OpenID Connect and other standards

OpenID Connect is an identity layer built on OAuth 2.0. It adds an ID token, a `nonce` value, UserInfo, and discovery. The OAuth security controls in RFC 9700 still apply: OpenID Connect uses the authorization code flow with PKCE, exact redirect URI matching, and state. The ID token adds its own validation rules, including signature, issuer, audience, nonce, and authentication time. See the OpenID Connect notes in `11-Identity-and-Access-Management/OpenID-Connect/`.

Resource indicators (RFC 8707) supply the audience that OAuth 2.0 otherwise lacks. Authorization server metadata (RFC 8414) supplies endpoints and capabilities. Issuer identification (RFC 9207) supplies response provenance. DPoP (RFC 9449) and mutual TLS (RFC 8705) supply sender constraint. Token revocation (RFC 7009) and introspection (RFC 7662) supply lifecycle management. RFC 9700 does not replace these documents; it states how they fit together in a secure deployment.

> [!important]+ Reading order for learners
>
> Read the fundamentals and grant-type notes first, then the security notes, then the implementation notes and labs. RFC 9700 is best read as a map after the individual controls are understood. It is dense because it assumes familiarity with the pieces it constrains.

## 17. Common audit findings

Real reviews repeatedly find the same issues. Wildcard redirect URIs remain in staging environments. A browser application holds a client secret in a JavaScript bundle. Refresh tokens never rotate. An API validates a JWT signature but not its audience. A multi-provider client ignores the issuer parameter. A logout clears cookies but never revokes the refresh token. Each finding maps directly to a requirement in this note.

The remediation pattern is consistent. Remove the insecure option from configuration so it cannot be selected by accident. Add an automated test that would fail if the option returned. Record the RFC requirement that drives the change. This converts a one-time fix into a durable control.

## 18. Threat model summary

Spoofing: client impersonation, issuer confusion, and login CSRF are addressed by client authentication, issuer checks, and state. Tampering: code injection and algorithm confusion are addressed by state, PKCE, and explicit algorithm lists. Repudiation: logs with token digests support investigation. Information disclosure: code and token leakage through URLs and logs is addressed by exact redirect matching, Referrer-Policy, and redaction. Denial of service: rate limiting and expiring pending transactions. Elevation of privilege: audience and scope checks.

The BCP is a control set, not a single mechanism. Each row of the mapping table in this note corresponds to at least one requirement.

## 19. Decision record for a deployment

```yaml
grant: authorization_code_with_pkce
implicit: disabled
ropc: disabled
redirect_uri: exact_string_matching
state: required
pkce: S256_public_required_confidential_recommended
refresh_tokens: rotated_or_sender_constrained
access_token_lifetime_seconds: 600
token_validation: issuer_audience_expiry_required
sender_constraint: high_value_apis
```

Explanation: the record makes the deployment reviewable against RFC 9700. Change any value only with documented justification.

## 20. Maintaining compliance

Standards evolve. Record which RFC version a review used. RFC 9700 (BCP 240, January 2025) is the current baseline as of 2026-11-27. Re-run the deployment checklist annually and after major architecture changes. Add automated tests for the critical controls so a future code change cannot silently remove them.

## 21. Practice questions with answers

Question one: a public mobile application stores a client secret in its bundle. What is wrong? Answer: a mobile application cannot keep a secret, so it is a public client. RFC 9700 requires public clients to use PKCE and forbids static secrets. Reclassify the client, remove the secret, and enable S256 PKCE.

Question two: an API validates a JWT signature and expiry but not audience. What attack remains? Answer: cross-API token replay. A token issued for another API is accepted if it shares the issuer. Add an audience check against locally configured identifiers.

Question three: a client uses a refresh token for thirty days with no rotation. What is required? Answer: public clients must use sender-constrained or rotated refresh tokens. Add rotation with family revocation, or DPoP binding where the client supports it.

Question four: a client supports three providers through one callback and ignores the issuer parameter. What attack remains? Answer: mix-up. Use per-issuer callbacks, bind state to the issuer, and check the issuer parameter and token issuer claim.

Question five: a developer proposes implementing a custom authorization server. What should the reviewer say? Answer: use a maintained product. Client authentication, code binding, key management, and replay detection are easy to get wrong and are not places to save time.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9207 — OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 6819 — OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF. Superseded by RFC 9700. Accessed 2026-11-27.
- [RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119) — IETF. Accessed 2026-11-27.
