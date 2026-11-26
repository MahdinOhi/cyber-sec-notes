---
title: JWT Claims
aliases:
  - JWT Registered Claims
  - Token Claims
tags:
  - web-security
  - authentication
  - tokens
  - jwt
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JWT Claims

> [!info]+ Key idea
>
> Claims are the statements carried in a JWT payload. A verifier must check every claim it relies on, especially issuer, audience, expiry, and subject.

## 1. Fundamentals

A claim is a statement about a token or its subject, encoded as a name-value pair in the JWT payload. Claims answer questions such as who issued the token, who it identifies, when it expires, and what it is intended for. [[JWT-Structure]] describes where claims sit in the token.

RFC 7519 defines several registered claims with standard names and meanings. The most common are `iss` (issuer), `sub` (subject), `aud` (audience), `exp` (expiration time), `nbf` (not before), `iat` (issued at), and `jti` (JWT identifier). Registered claims are not mandatory, but a verifier should require the ones it needs.

Public claims are names registered in the IANA JSON Web Token Claims registry to avoid collisions. Private claims are names chosen by an application for its own use. A private claim such as `tenant_id` is valid, but its meaning must be documented and enforced consistently. Two services that interpret the same claim differently create security gaps.

Claims are encoded, not encrypted. Anyone who holds the token can read them. A payload must never contain passwords, secrets, or sensitive personal data. [[JWT-Structure]] explains this property.

A claim is only useful if a verifier checks it. A token may contain an `aud` claim naming a service, but if the service never compares that value, the claim provides no protection. Each claim that affects a decision needs an owner and a validation rule.

The subject claim identifies the principal. In an access token, `sub` usually holds a user identifier. The verifier should use it to load current account state rather than treating it as a complete identity record. A user may have been disabled since the token was issued.

Time claims control lifetime. `exp` sets the moment after which the token is invalid. `nbf` sets the moment before which it is invalid. `iat` records when the token was created and is informational unless a policy uses it. Numeric values are seconds since the Unix epoch.

The audience claim limits where a token can be used. A token issued for one API must not be accepted by another. The verifier compares `aud` with its own identifier. [[JWT-Verification]] describes the process.

A helpful analogy is a form with checkboxes. Each box is a claim. A form with boxes filled in is not useful unless the clerk reads the boxes. Security comes from checking, not from writing.

## 2. Architecture and Technical Internals

The registered claims have specific validation rules. The table below summarizes them.

| Claim | Name | Type | Validation |
|---|---|---|---|
| `iss` | Issuer | String | Exact match with trusted issuer |
| `sub` | Subject | String | Used to load account state |
| `aud` | Audience | String or array | Must include this verifier |
| `exp` | Expiration | Number | Current time must be before it |
| `nbf` | Not before | Number | Current time must be at or after it |
| `iat` | Issued at | Number | Informational or policy |
| `jti` | JWT identifier | String | Used for revocation or replay checks |

Issuer and audience are strings that must match exactly. A case difference or a trailing slash changes the value. Define them in configuration and use the same values in issuer and verifier. A generic issuer value such as `issuer` is unsafe because it may collide with another system.

Audience can be a string or an array. A verifier must check that its identifier is one of the values. Use the library's audience option, which handles both forms. A custom check that compares the whole value to a string will fail when an array is used.

Time claims require a tolerance. A small tolerance, such as 60 seconds, absorbs clock differences between servers. A large tolerance weakens expiry. Use synchronized time and keep the tolerance small. [[JWT-Verification]] covers clock skew.

The `jti` claim gives a token a unique identifier. It supports deny lists and replay detection. A verifier can store the hash of a `jti` for the token's lifetime. When a revoked token is presented, the identifier matches and the token is rejected. The list can be pruned after expiry.

Private claims should follow a naming convention to avoid collisions. A prefix based on the application or organization is common. Document each private claim with its type, meaning, and validation rule. A claim without a documented rule tends to be ignored.

Claims that carry authorization hints need special care. A `role` claim may become stale if the user's role changes. Prefer loading authorization data from the authoritative source on sensitive actions. If a role claim is used, invalidate tokens on role change. [[JWT-Verification]] discusses current state checks.

The following diagram shows how claims flow into decisions.

```mermaid
flowchart TD
  A["Verified token"] --> B["Extract issuer and audience"]
  B --> C["Check time claims"]
  C --> D["Read subject"]
  D --> E["Load current account state"]
  E --> F["Apply authorization from source"]
  A --> G["Read private claims"]
  G --> F
```

The verified claims feed both identity and authorization steps. Current account state overrides stale hints. Private claims inform the decision but do not replace authoritative checks.

> [!important+] Claims are assertions, not facts
>
> A claim is a statement made by the issuer. Treat it as trusted only after signature verification and as current only if the issuer's process keeps it current. Load live state when it matters.

## 3. Security Analysis

Missing claim checks are the primary flaw. A verifier that checks only expiry may accept a token from another issuer. A verifier that ignores audience may accept a token intended for another service. Use a checklist and a rejection test suite. [[JWT-Verification]] describes the suite.

Type confusion affects claims with multiple allowed forms. An `aud` value that is an array must be checked as a set. A `role` value that is a string in one token and a list in another must be handled consistently. Validate types and reject unexpected forms.

Stale authorization claims lead to privilege errors. A user whose role was removed may still present a token with the old role. If the verifier trusts the claim, access continues. Load current state or invalidate tokens on role change.

Claim collisions occur when two systems use the same private name with different meanings. A prefix reduces the risk. Document the namespace so a new service does not reuse a name.

Sensitive data in claims leaks to anyone who holds the token. Do not include email addresses, phone numbers, or internal identifiers unless necessary. Use an opaque subject and load details from a database. [[Opaque-Tokens-and-Introspection]] covers the alternative when confidentiality matters.

Long-lived tokens make stale claims more likely. Short lifetimes reduce the window. Combine short access tokens with refresh for renewal. [[Access-and-Refresh-Tokens]] explains the pattern.

Denial of service is possible with tokens containing huge claim sets. Cap token size and the number of claims the verifier processes. Reject tokens that exceed the limit.

The table below maps claim flaws to controls.

| Flaw | Root cause | Control |
|---|---|---|
| Wrong issuer accepted | No issuer check | Exact match with configured value |
| Cross-service use | No audience check | Require this verifier in aud |
| Stale token | No expiry check | Require exp and validate time |
| Stale role | Trusting claim | Load current state |
| Data exposure | Sensitive claim | Use opaque subject |
| Collision | Unnamespaced private claim | Prefix and documentation |

Detection includes logging issuer, audience, and subject after verification. Alert on unexpected values. Never log the raw token or sensitive claim values.

Impact analysis is clear. A missing audience check can let a token from one service authenticate to another. A trusted stale role can grant privileges that were revoked. These are common real-world failures.

Limitations matter. Claims improve portability but add validation work. A long claim list increases token size and exposure. Use only the claims a verifier needs.

## 4. Practical Implementation

Examples use localhost and dummy values.

### Django

PyJWT checks claims through decode options:

```python
# claims.py — local lab example
import jwt

SECRET = "local-lab-secret-32-bytes-00000"

def issue():
    return jwt.encode(
        {
            "iss": "lab-issuer",
            "sub": "demo-user-1",
            "aud": "lab-api",
            "iat": 1764000000,
            "exp": 1764000900,
            "jti": "demo-jti-0001",
            "https://example.test/tenant": "tenant-a"
        },
        SECRET,
        algorithm="HS256"
    )

def verify(token):
    return jwt.decode(
        token,
        SECRET,
        algorithms=["HS256"],
        issuer="lab-issuer",
        audience="lab-api"
    )
```

`issue` creates a token with registered and private claims. `verify` checks signature, issuer, audience, and expiry. Dependencies are PyJWT. Expected output is a claims dictionary. A common error is ignoring the private claim in verification. Verify locally by changing the tenant value and applying an application check.

Application-level claim validation adds the missing check:

```python
# local lab example
def require_tenant(claims, expected):
    key = "https://example.test/tenant"
    if claims.get(key) != expected:
        raise PermissionError("tenant mismatch")
```

This function enforces the private claim. Dependencies are none. Expected behavior is an error for a mismatched tenant. A common error is checking the claim but using it against the wrong resource. Verify locally with two dummy tenants.

### Express.js

`jsonwebtoken` checks registered claims:

```javascript
// claims.js — local lab example
const jwt = require("jsonwebtoken");
const SECRET = process.env.TOKEN_SECRET;

const token = jwt.sign({
  iss: "lab-issuer",
  sub: "demo-user-1",
  aud: "lab-api",
  jti: "demo-jti-0001",
  "https://example.test/tenant": "tenant-a"
}, SECRET, { algorithm: "HS256", expiresIn: "10m" });

const claims = jwt.verify(token, SECRET, {
  algorithms: ["HS256"],
  issuer: "lab-issuer",
  audience: "lab-api"
});
```

The options check issuer, audience, and expiry. Dependencies are `jsonwebtoken`. Expected output is the claims object. A common error is omitting the audience option. Verify locally with a token for a different audience.

Tenant enforcement is application code:

```javascript
// tenant.js — local lab example
function requireTenant(claims, resourceTenant) {
  if (claims["https://example.test/tenant"] !== resourceTenant) {
    throw new Error("tenant mismatch");
  }
}
```

This function compares the token claim with the resource. Dependencies are none. Expected behavior is an error on mismatch. A common error is comparing against a client-supplied tenant value instead of the resource's owner. Verify locally with two dummy resources.

The vulnerable pattern ignores claims:

```javascript
// VULNERABLE — do not use
const claims = jwt.decode(token);
if (claims.sub) allowAccess();
```

`decode` does not verify. The secure flow above replaces it.

## 5. Advanced Topics

Deny lists using `jti` give stateless tokens a revocation path. Store a hash of the identifier for revoked tokens until expiry. Check it during verification. Prune the list regularly. The extra lookup is the cost of revocation.

Token version claims provide bulk revocation. Store a version on the user and include it in the token. Verification compares the two. Incrementing the version revokes all tokens. This is simpler than a deny list but requires a user lookup.

Claim namespaces prevent collisions. Use a URL-like prefix for private claims, as in the examples. This is a convention from the JWT specification and reduces the chance that two systems assign different meanings to the same name.

Authorization hints versus authoritative state is a design decision. Access tokens are often used to avoid database lookups. A role claim enables that but becomes stale. A good compromise is to keep broad hints in the token and load fine-grained permissions from the source for sensitive actions.

Claim encryption is possible with JWE but uncommon. If a claim contains sensitive data that must be hidden from the client, use an opaque token instead. [[Opaque-Tokens-and-Introspection]] covers that design.

Compliance frameworks may require specific claims. Map each requirement to a claim and a validation rule. Show evidence from the rejection test suite. A claim in documentation without a check is not implemented.

Research on claims is stable. RFC 7519 defines the registered set and RFC 8725 records best practices. Follow these sources when resolving a naming or validation question.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify claim validation locally with modified tokens. Secrets shown are placeholders for a lab only.

## Design Decisions and Trade-offs

The first decision is which registered claims to require. Require issuer, audience, subject, and expiry for authentication tokens. Add not-before and identifier when the design needs them. A claim that is not required should not influence decisions.

The second decision is subject format. A simple identifier is compact but requires a lookup. A structured subject can carry more information but couples systems. Prefer an opaque identifier and load details from the user system.

The third decision is private claims. Use them sparingly and with namespaced names. Document the type and validation rule for each. A private claim that nobody validates is dead weight and a source of confusion.

The fourth decision is authorization data. A role claim avoids lookups but becomes stale. Loading current state is safer but costs latency. Use short token lifetimes and load state for sensitive actions.

The fifth decision is revocation support. A `jti` claim enables precise deny lists. A version claim enables bulk revocation. Neither is free. Choose the mechanism that matches the response requirement.

The final decision is payload size. More claims increase size and exposure. Keep the set minimal. Measure the token length and leave headroom for future claims.

## Practical Rules

- Require issuer, audience, subject, and expiry claims.
- Check claim types explicitly.
- Use namespaced names for private claims.
- Never place secrets or sensitive personal data in claims.
- Use an opaque subject and load current state.
- Treat authorization claims as hints, not authority for sensitive actions.
- Use `jti` for deny lists when precise revocation is needed.
- Keep the claim set small and documented.

A final rule is to include each required claim in the rejection suite. Create tokens missing the claim and tokens with the wrong value. Confirm rejection. This turns the claim policy into executable evidence.

## Claim Policy in Practice

A written claim policy is a small document with a large payoff. List every claim the issuer produces, its type, whether it is required, and which verifier checks it. Add the rule that the verifier applies. A table with these columns gives reviewers a single place to look. When a new service begins accepting tokens, it can read the table and confirm it enforces the same rules.

Start with the registered claims. Define the exact issuer string and the exact audience value. Record the token lifetime and the clock tolerance. If not-before is used, state that too. These values are often copied between services by hand, which creates drift. Keeping them in one document and one configuration source reduces the risk.

Add private claims one at a time. For each, ask whether the verifier really needs it and whether it can become stale. A tenant identifier is useful if the verifier checks it against the resource being accessed. A role is risky if permissions change often. An email address is usually unnecessary because the subject can be used for a lookup.

Define the behavior when a claim is absent. Some services treat a missing optional claim as a denial; others ignore it. If two services differ, a token accepted by one may be rejected by another. Write the rule explicitly. Use the library's required-claims option where available so the behavior is enforced by code.

Type handling deserves a paragraph in the policy. State that `aud` may be a string or array and that the verifier accepts both. State that numeric time claims must be integers. State that private string claims must not be coerced. A verifier that silently converts types can accept a value the issuer never intended.

Logging should be part of the policy. Record issuer, audience, subject, and key identifier after verification. Do not record private claims that contain personal data. Do not record the token. A consistent log format across services makes correlation possible during an incident.

Review the policy when the organization adds a new application. A new audience value must be registered. A new private claim must be named and documented. A new verifier must be added to the review list. This keeps the token boundary coherent as the system grows.

Finally, treat the policy as part of the threat model. Ask what an attacker could do if a claim were unchecked or stale. The answer usually involves cross-service use, cross-tenant access, or continued privileges after a role change. These are the checks that matter most. Add a short review date to the policy so it is revisited rather than left to become stale. A claim policy that is a year old may no longer match the issuer or the verifiers. Schedule the review alongside the token lifetime and key rotation reviews, since all three are part of the same token design and change together more often than teams expect. Record who owns each document so a reviewer knows whom to ask when the policy and the code disagree. An unowned policy is treated as optional, and optional security documents tend to be ignored when a release is urgent and a decision must be made quickly without time for a discussion with someone who knows the original reasoning behind a particular claim or lifetime choice in the design.

## Summary

Claims are statements in a JWT payload. Registered claims cover issuer, subject, audience, and time. Private claims need namespacing and documentation. Every claim that affects a decision must be validated, and current state should override stale hints. The next note covers [[Token-Revocation-and-Rotation]].

## References

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [IANA JSON Web Token Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml) — IANA. Accessed 2026-11-26.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
