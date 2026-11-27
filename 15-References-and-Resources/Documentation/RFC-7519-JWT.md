---
title: "RFC 7519 — JSON Web Token (JWT)"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - jwt
  - jose
  - tokens
  - proposed-standard
url: https://www.rfc-editor.org/rfc/rfc7519
related_modules:
  - 07-Web-Security
  - 11-Identity-and-Access-Management
---

# RFC 7519 — JSON Web Token (JWT)

> [!info]+ Key idea
>
> RFC 7519 defines JWT, a compact, URL-safe format for representing claims as a JSON object inside a JWS or JWE structure. The claims can be signed or MAC-protected, encrypted, or both.

## Verified identification

Metadata was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 7519 |
| Exact title | JSON Web Token (JWT) |
| Publication date | May 2015 |
| Authors | M. Jones, J. Bradley, N. Sakimura |
| Standardization status | Proposed Standard |
| Obsoletes | No obsoletes relationship is listed |
| Updated by | RFC 7797, RFC 8725 |
| Official text | https://www.rfc-editor.org/rfc/rfc7519 |
| Official info page | https://www.rfc-editor.org/info/rfc7519 |

> [!note]+ The companion JOSE documents
>
> JWT depends on JSON Web Signature, JSON Web Encryption, and JSON Web Algorithms, all defined in separate RFCs. This document defines the claims set and how it is carried. Claim validation guidance was strengthened later in RFC 8725.

## Why JWT exists

Space-constrained environments such as HTTP Authorization fields and URI query parameters need a compact way to carry assertions. SAML assertions are XML based and comparatively large. JWT encodes a JSON object using base64url and places it in a JWS or JWE structure.

The document suggests pronouncing JWT like the English word "jot." A JWT is always represented using JWS Compact Serialization or JWE Compact Serialization. That means a signed JWT has three parts separated by periods: encoded header, encoded payload, and encoded signature.

The claims are the statements being carried. A claim is a name and value pair. The set of claims is called the JWT Claims Set. Applications decide which claims are required; the specification does not mandate any particular claim.

## Registered claims

RFC 7519 registers seven claim names. None are mandatory to use or implement.

| Claim | Name | Meaning |
|---|---|---|
| iss | Issuer | Principal that issued the JWT. |
| sub | Subject | Principal that is the subject of the JWT. |
| aud | Audience | Recipients the JWT is intended for. |
| exp | Expiration Time | Time on or after which the JWT must not be accepted. |
| nbf | Not Before | Time before which the JWT must not be accepted. |
| iat | Issued At | Time at which the JWT was issued. |
| jti | JWT ID | Unique identifier that can prevent replay. |

Time values use NumericDate, defined as the number of seconds from 1970-01-01T00:00:00Z UTC, ignoring leap seconds. Implementers may allow small leeway for clock skew, usually no more than a few minutes. The audience claim must be checked: if a principal processing the JWT does not identify itself in the aud claim, the JWT must be rejected.

Public claim names should be registered or use a collision-resistant name such as a domain name or object identifier. Private claim names are agreed between producer and consumer and are subject to collisions.

## Structure

A JWT has a JOSE Header describing the cryptographic operations, a payload containing the claims, and a signature or encryption value.

```text
base64url(UTF8(JOSE Header))
.
base64url(UTF8(JWT Claims Set))
.
base64url(JWS Signature)
```

The header parameters `typ` and `cty` are defined here. `typ` declares the media type of the complete JWT, and the recommended value is uppercase JWT. `cty` is used for nested tokens and must be JWT when nesting is employed.

The example header in the RFC declares HMAC SHA-256:

```json
{
  "typ": "JWT",
  "alg": "HS256"
}
```

An unsecured JWT uses the algorithm `none` with an empty signature string. The document defines this for cases where integrity is provided by an enclosing structure. An application that accepts `none` without such an enclosing structure has a critical vulnerability.

## Creating and validating

Creation steps are straightforward. Create the claims set, encode it as UTF-8, create the JOSE header, then apply JWS or JWE rules. If nesting is needed, use the result as the new payload and set `cty` to JWT.

Validation is where mistakes happen. The RFC lists ten steps, including verifying that at least one period exists, decoding the header strictly without whitespace or line breaks, checking that the JSON is valid, checking that all header parameters are understood, determining JWS or JWE, validating the cryptographic structure, handling nesting, decoding the claims, and checking the JSON claims set.

The document ends the validation section with an important rule: even if a JWT validates cryptographically, the application should reject it unless the algorithms used are acceptable in that context. This is the basis of algorithm confusion defenses.

```mermaid
flowchart TD
  A["Receive JWT string"] --> B["Split into three parts on periods"]
  B --> C["Base64url decode header and claims"]
  C --> D["Check algorithm against application allowlist"]
  D -->|Rejected| E["Reject token"]
  D -->|Accepted| F["Verify signature or decrypt"]
  F -->|Failure| E
  F -->|Success| G["Check iss, aud, exp, nbf"]
  G -->|Failure| E
  G -->|Success| H["Accept claims"]
```

The diagram adds the application allowlist as an explicit step. That step follows from the RFC text, even though the text places it after the numbered steps.

## Implementation requirements

Of the signature and MAC algorithms in JWA, HMAC SHA-256 and `none` must be implemented by conforming JWT implementations. RS256 and ES256 are recommended. encrypted JWTs are optional, and if implemented, a listed set of algorithms must be supported. Nested JWTs are optional.

These requirements are from 2015. Current guidance in `07-Web-Security/` should be used for algorithm selection in real systems. In particular, modern implementations generally restrict algorithms explicitly rather than accepting whatever a token declares.

## Security considerations

RFC 7519 states that a JWT's contents cannot be relied upon in a trust decision unless they have been cryptographically secured and bound to the required context. The keys used must be verifiably under the control of the issuer.

For nested tokens, the recommended order is to sign first and then encrypt, so the signature is hidden and signature stripping attacks are prevented. Privacy-sensitive claims should be encrypted or transmitted only over authenticated encrypted transport such as TLS. Omitting sensitive claims is the simplest privacy control.

RFC 8725 updates this document with guidance on algorithm confusion, weak keys, and claim validation. Always read it alongside this note before designing a token system.

## Claim namespaces and registries

RFC 7519 establishes the IANA JSON Web Token Claims registry for registered claim names. Values are registered on a Specification Required basis after review on a mailing list, with designated experts checking for duplicate functionality and clarity. The recommendation is to keep registered names short, preferably no more than eight characters, because compactness is a core goal.

Public claim names must either be registered or contain a collision-resistant name such as a domain name, object identifier, or UUID. Private claim names are negotiated between producer and consumer and carry a collision risk. An application that defines a private claim should document it carefully and avoid names that other systems might also use.

The document also registers the `application/jwt` media type and the `urn:ietf:params:oauth:token-type:jwt` URN. It registers iss, sub, and aud as header parameter names for use when claims are replicated unencrypted in an encrypted JWT. A recipient of such replicated claims should verify that their values match the encrypted claims.

## Validation details that cause incidents

The aud claim can be a single string or an array. A principal processing a JWT must identify itself with a value in aud when the claim is present, and must reject the token otherwise. A common error is to treat aud as informational only.

The exp and nbf claims use NumericDate values. Small leeway for clock skew is permitted but should be limited to a few minutes. The jti claim can prevent replay if the application stores used identifiers. The iss claim must be checked against an expected issuer; accepting any issuer lets an attacker mint tokens with their own key.

RFC 8725 adds explicit guidance on these checks because real deployments have repeatedly failed them. A token that is cryptographically valid can still be unusable if the issuer, audience, or algorithm is wrong.

## Study path

Read Section 3 for the structure, Section 4 for claims, Section 7 for creation and validation, and Section 11 for security. Then read RFC 8725 for current validation guidance. A useful exercise is to decode the example token in Appendix A.1 and identify each part, then deliberately alter one byte and observe validation failure in a local test harness.

## Practical observation

```bash
# Decode a token locally without validating it (lab use only)
python3 -c 'import sys,base64,json; p=sys.argv[1].split(".")[1]; p+="="*(-len(p)%4); print(json.dumps(json.loads(base64.urlsafe_b64decode(p)), indent=2))' eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJsYWIifQ.sig
```

Decoding is not validation. Never trust decoded claims. Use a maintained library with an explicit algorithm allowlist and full claim checks in any real application.

## Relationship to other RFCs

RFC 7519 is updated by RFC 7797 and RFC 8725. It relies on JWS, JWE, and JWA, and it registers the `application/jwt` media type and the `urn:ietf:params:oauth:token-type:jwt` URN. It is used by [[RFC-7636-PKCE]] deployments indirectly through OAuth and by OpenID Connect. Compare [[RFC-9700-OAuth-Security]] for token replay defenses. Metadata can be reproduced with [[Parse-RFC-Metadata]].

## Relationship to other assertion formats

Appendix B compares JWTs with SAML assertions, and Appendix C compares them with Simple Web Tokens. SAML assertions are XML based and are commonly used in enterprise federation. JWTs are compact and fit naturally into HTTP headers. The comparison is useful when deciding which format a new system should use, but it does not make one inherently more secure than the other.

OpenID Connect uses an ID Token that is a JWT. That means the identity claims in an OpenID Connect login are subject to the same validation rules described here, plus OpenID Connect specific checks such as nonce verification. Students moving from `11-Identity-and-Access-Management/` into web security should carry the claim validation habits with them.

## Privacy considerations

A JWT may contain privacy-sensitive information. RFC 7519 requires measures to prevent disclosure to unintended parties. The options are to encrypt the JWT and authenticate the recipient, to transmit an unencrypted JWT only over a protocol that provides encryption and endpoint authentication, or to omit sensitive claims entirely.

The simplest option is often the best. A token used for authorization rarely needs to carry a full profile. Putting email addresses, roles, and internal identifiers in a JWT that travels to many services increases exposure and makes revocation harder. Cookie-based sessions keep the data on the server, while self-contained tokens move the data to every consumer. That tradeoff belongs in session design within `07-Web-Security/`.

## Limitations and common misconceptions

- JWT is a format, not a protocol, and not an authentication mechanism by itself.
- Base64url encoding is not encryption. Anyone can read the claims.
- The `none` algorithm is legal in the specification but dangerous in most deployments.
- It is a Proposed Standard.

## Related vault notes

- `07-Web-Security/`: token storage, algorithm confusion, and client-side attacks.
- `11-Identity-and-Access-Management/`: claims, issuers, and session design.
- `15-References-and-Resources/Cheat-Sheets/JWT-Validation-Cheat-Sheet.md`: validation checklist.

Keep decoding and validating separate in every exercise. A decoded token is only evidence of what the sender claimed. Validation is what turns a string into an authenticated set of claims, and the two operations must never be conflated in code or in notes.

For a final exercise, take a locally issued token and list every claim, its expected value, and the check that validates it. That table becomes a reusable review artifact and mirrors the claim registry established by this RFC.

## References

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — RFC Editor, May 2015. Accessed 2026-11-27.
- [RFC 7519 info page](https://www.rfc-editor.org/info/rfc7519) — RFC Editor, status and update information. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
