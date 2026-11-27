---
title: "RFC 9700 — Best Current Practice for OAuth 2.0 Security"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - oauth
  - security
  - bcp
  - authorization
url: https://www.rfc-editor.org/rfc/rfc9700
related_modules:
  - 07-Web-Security
  - 11-Identity-and-Access-Management
---

# RFC 9700 — Best Current Practice for OAuth 2.0 Security

> [!info]+ Key idea
>
> RFC 9700 is BCP 240, the current security best practice for OAuth 2.0. It updates the threat model, adds concrete requirements for redirect flows and token handling, and deprecates the implicit and password grants.

## Verified identification

The metadata below was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 9700 |
| Exact title | Best Current Practice for OAuth 2.0 Security |
| Publication date | January 2025 |
| Authors | T. Lodderstedt, J. Bradley, A. Labunets, D. Fett |
| Standardization status | Best Current Practice (BCP 240) |
| Obsoletes | No obsoletes relationship is listed |
| Updates and extends | Security guidance in RFC 6749, RFC 6750, and RFC 6819 |
| Official text | https://www.rfc-editor.org/rfc/rfc9700 |
| Official info page | https://www.rfc-editor.org/info/rfc9700 |

> [!important]+ Status is Best Current Practice, not a Standards Track RFC
>
> The RFC Editor classifies this document as an Internet Best Current Practice and assigns it BCP 240. It does not carry a Proposed Standard or Internet Standard designation. The style guide lists the common Standards Track categories, but this document's verified status is BCP. Record it accurately rather than forcing it into another category.

## Why this BCP was written

OAuth 2.0 became the standard for API protection and the basis for federated login using OpenID Connect. The document identifies four challenges. Implementations are attacked through known anti-patterns that were discussed in the earlier threat model but still exploited. OAuth is used in higher-security environments such as open banking and eHealth. Deployments are more dynamic than originally assumed, with clients interacting with many authorization servers. Browser behavior around fragments changed, weakening the implicit grant's original security model.

The document explicitly says it does not replace the security advice in RFC 6749, RFC 6750, and RFC 6819. It complements them with updated requirements. It also notes that following the new practices may break interoperability with older ecosystems and recommends upgrading when feasible. OAuth 2.1, still under development at publication time, will incorporate these recommendations.

## Best practices summary

Section 2 is the most actionable part of the RFC.

For redirect-based flows:

- Authorization servers must use exact string matching for redirection URIs, with one exception for variable port numbers in localhost redirection URIs of native applications.
- Clients and authorization servers must not expose open redirectors.
- Clients must prevent cross-site request forgery, abbreviated CSRF. PKCE may provide this protection when the server supports it, and OpenID Connect nonce can serve the same role. Otherwise, one-time CSRF tokens in the state parameter must be used.
- Clients interacting with more than one authorization server must defend against mix-up attacks. The `iss` parameter is the preferred countermeasure.

For the authorization code grant:

- Public clients must use PKCE.
- Confidential clients should use PKCE.
- Authorization servers must support PKCE and enforce the verifier when a challenge was sent.
- Authorization servers must mitigate PKCE downgrade attacks by accepting code_verifier only when code_challenge was present in the authorization request.

For tokens:

- Authorization and resource servers should sender-constrain access tokens, using mutual TLS or Demonstrating Proof of Possession, abbreviated DPoP.
- Refresh tokens for public clients must be sender-constrained or use rotation.
- Access tokens should be audience restricted and limited to the necessary resources and actions.

Other requirements include never using the resource owner password credentials grant, preferring asymmetric client authentication, publishing authorization server metadata, requiring TLS for authorization responses, and not allowing http redirection URIs except for native loopback clients.

## The updated attacker model

Section 3 makes the attacker assumptions explicit.

- A1, web attacker: can operate arbitrary network endpoints, websites, user agents, and OAuth clients, and can lure a user to any URI. Cannot read messages not targeted at them.
- A2, network attacker: additionally controls the network and can eavesdrop, manipulate, spoof, and block messages except where cryptography protects them.
- A3: can read but not modify the authorization response.
- A4: can read but not modify the authorization request.
- A5: can acquire an access token, for example through a compromised resource server.

The last three typically occur together with A1 or A2. The document notes that these attackers can collaborate. This model is more precise than the one in RFC 6819 and reflects real observed attacks.

## Attacks and mitigations

Section 4 describes specific attack classes:

- Insufficient redirection URI validation, including wildcard patterns and subdomain takeover.
- Credential leakage through Referer headers.
- Credential leakage through browser history.
- Mix-up attacks against clients using multiple authorization servers.
- Authorization code injection.
- Access token replay and leakage.
- Cross-site request forgery at the redirection endpoint.
- Open redirectors.
- Token leakage at the client or authorization server.

Countermeasures repeat a few themes: exact matching, one-time credentials, sender constraining, issuer identification, and strict TLS. For example, the Referer countermeasures include avoiding third-party content on the response page, setting a restrictive Referrer-Policy, invalidating state after first use, and using form post response mode.

A notable detail is the fragment reattachment behavior of browsers. If a redirect Location header lacks a fragment, a browser reattaches the original fragment. An open redirector can therefore be abused to deliver an access token to an attacker even with a narrow pattern. Exact matching prevents this.

```mermaid
flowchart TD
  A["Authorization request with redirect URI"] --> B{"Exact string match against registered URI"}
  B -->|No| C["Reject request"]
  B -->|Yes| D["Issue code bound to PKCE challenge"]
  D --> E["Token request includes code_verifier"]
  E --> F{"Challenge matches transformed verifier"}
  F -->|No| G["Return invalid_grant"]
  F -->|Yes| H["Issue sender-constrained access token"]
```

The diagram combines two of the RFC's core defenses. Neither depends on the redirection URI being secret; both depend on strict binding.

## Sender constraining and token rotation

A sender-constrained access token is valid only for the client that possesses a specific secret. Mutual TLS for OAuth 2.0 binds the token to a client certificate. Demonstrating Proof of Possession, abbreviated DPoP, binds the token to a public key and requires the client to sign proof requests. Both approaches make a stolen token much less useful because the attacker lacks the corresponding key or certificate.

Refresh token rotation means issuing a new refresh token on each use and invalidating the old one. Reuse of an old refresh token indicates possible theft, and the authorization server should then revoke the token family. The RFC requires public clients to use either sender constraining or rotation. Confidential clients are already required by RFC 6749 to use refresh tokens only for the client they were issued to.

Audience restriction is the other half of the defense. A token intended for one resource server must be rejected by every other resource server. The `aud` claim from RFC 7519 may carry this information, and clients and authorization servers can use the scope and resource parameters to decide which resource server to address.

## Why the password grant is prohibited

The resource owner password credentials grant exposes the user's credentials directly to the client. Even a benign client increases the number of places where credentials can leak and trains users to enter credentials outside the authorization server. The grant also cannot support two-factor authentication or multi-step authentication, and it cannot bind WebAuthn credentials to a specific web origin.

The RFC therefore states that the grant must not be used. This is one of the clearest changes from the original framework and should be applied during any code review of an OAuth implementation.

## Study path

Read Section 1 for the problem statement, Section 2 for the best practices list, Section 3 for the attacker model, and then Section 4 for the attacks relevant to your work. Keep a mapping from each attack to its countermeasure; the document is organized so that most attacks have a dedicated mitigation subsection. Then revisit [[RFC-6749-OAuth-2]] and note which original recommendations changed.

## Practical guidance for implementers

When reviewing an OAuth implementation in `07-Web-Security/`, check the following in order:

1. Does the authorization server use exact redirection URI matching?
2. Do public clients use PKCE with S256?
3. Does the server reject code_verifier without a prior code_challenge?
4. Is CSRF protection present when PKCE or nonce is not available?
5. Do clients interacting with multiple servers validate the issuer?
6. Are access tokens sender-constrained or at least audience restricted?
7. Are refresh tokens sender-constrained or rotated?
8. Is the password grant disabled entirely?

Each check maps to a requirement in this document. This is a far more reliable review method than asking whether the implementation "follows OAuth."

## Relationship to other RFCs

RFC 9700 updates and extends RFC 6749, RFC 6750, and RFC 6819. It requires PKCE from [[RFC-7636-PKCE]], references JWT-based client authentication and tokens from [[RFC-7519-JWT]], and relies on TLS from [[RFC-9846-TLS-1-3]]. It names RFC 8252 for native applications and RFC 8414 for authorization server metadata. The base framework is [[RFC-6749-OAuth-2]]. Metadata can be reproduced with [[Parse-RFC-Metadata]].

## Why metadata matters for security

The document recommends that authorization servers publish OAuth Authorization Server Metadata as defined in RFC 8414 and that clients use it to configure themselves. Metadata addresses a class of attacks where a client is misconfigured with an attacker's authorization or token endpoint. It also lets libraries enable security features automatically and supports cryptographic key rotation.

The attacker model includes a scenario where an attacker controls the token endpoint because of misconfiguration. That scenario is explicitly excluded from the base attacker list because metadata can prevent it. This is a useful lesson: configuration hygiene is part of the threat model, not an afterthought.

## Credential leakage in practice

The Referer header can carry authorization codes and state from either the client page or the authorization endpoint page to third-party content. The countermeasures are to avoid third-party resources on those pages, set a restrictive Referrer-Policy, invalidate state after first use, invalidate codes after first use, and consider form post response mode. The document also notes that fragments may leak through browser implementation issues even though the specification says otherwise.

Browser history is another leakage channel. A URL containing a code or an access token may be stored and later read by someone with device access. Clients must not pass access tokens in URI query parameters, a practice discouraged by RFC 6750. The authorization code grant and form post response mode avoid this problem.

## Limitations and common misconceptions

- It is a Best Current Practice, not a new OAuth protocol version.
- It does not replace the earlier security documents.
- Following it can break older clients, and the RFC acknowledges that tradeoff.
- OAuth 2.1 was still under development when this document was published.

## Related vault notes

- `07-Web-Security/`: code injection, mix-up, CSRF, and token replay labs.
- `11-Identity-and-Access-Management/`: delegated authorization and identity provider design.
- `15-References-and-Resources/Cheat-Sheets/OAuth2-Cheat-Sheet.md`: practical reference.

This document is the right baseline for any new OAuth review. Record which requirement applies, which attack it prevents, and whether the implementation satisfies it. That structure turns a long BCP into a usable checklist for `07-Web-Security/` work.

A final review exercise is to take one deployed client and list which of the Section 2 requirements it satisfies, which it violates, and which are not applicable. Justify each not-applicable decision in writing. This prevents the checklist from becoming a ritual and connects it to the attacker model in Section 3.

## References

- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — RFC Editor, January 2025. Accessed 2026-11-27.
- [RFC 9700 info page](https://www.rfc-editor.org/info/rfc9700) — RFC Editor, BCP 240 status. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
