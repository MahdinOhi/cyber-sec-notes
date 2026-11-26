---
title: JWT Verification
aliases:
  - Verifying JSON Web Tokens
  - JWT Validation Steps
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

# JWT Verification

> [!info]+ Key idea
>
> Verifying a JWT means checking the signature and then validating every claim the verifier relies on. A valid signature alone does not make a token acceptable.

## 1. Fundamentals

JWT verification is the process of deciding whether a presented token should be trusted. It has two phases. The first checks integrity: was the token signed by the expected issuer with an approved algorithm? The second checks meaning: is the token expired, intended for this service, issued by a trusted party, and valid for the requested action?

Skipping either phase is a security flaw. A token with a valid signature may be expired. A token with correct claims may be forged. Both checks are required, and they must be performed in a sensible order. Verifying the signature first means the verifier does not act on untrusted claims.

The process begins with parsing. The token must have three parts, use valid base64url encoding, and contain valid JSON in the header and payload. A malformed token is rejected. Application code should use a library for parsing rather than splitting strings by hand. [[JWT-Structure]] describes the format.

Next comes algorithm selection. The verifier reads the header only to choose among algorithms it already allows. It must reject algorithms outside that list, including `none`. [[JWT-Signing-Algorithms]] explains why this step is critical.

Then the signature is verified with the appropriate key. For an asymmetric algorithm, the verifier uses a public key selected from trusted configuration. For a symmetric algorithm, it uses the shared secret. A failed signature ends the process immediately.

Only after a valid signature does the verifier evaluate claims. Expiry, not-before time, issuer, audience, and subject are common checks. Additional application claims, such as a tenant identifier or a token version, may also be required. Each claim that influences a decision must be validated.

The output of verification is either a trusted claims object or a rejection. The application then uses the claims for authorization. Authorization is a separate step: a verified token may still lack permission for the requested resource.

A helpful analogy is checking a passport. The officer first confirms the document is genuine, then reads the details and checks whether the visa is valid and intended for this country. A genuine passport with an expired visa is still refused.

## 2. Architecture and Technical Internals

The following diagram shows the verification sequence.

```mermaid
flowchart TD
  A["Presented token"] --> B["Parse structure"]
  B --> C{"Three valid parts"}
  C -->|No| D["Reject"]
  C -->|Yes| E{"Algorithm in allowlist"}
  E -->|No| D
  E -->|Yes| F["Select key from trusted config"]
  F --> G["Verify signature"]
  G --> H{"Signature valid"}
  H -->|No| D
  H -->|Yes| I["Validate time claims"]
  I --> J["Validate issuer and audience"]
  J --> K["Validate application claims"]
  K --> L["Trusted claims object"]
```

Each step can reject the token. The order ensures that no untrusted value influences a decision before integrity is established.

Time claims need careful handling. `exp` is the expiry time: the token is invalid at and after this time. `nbf` is the not-before time: the token is invalid before this time. `iat` is the issued-at time, which is informational unless a policy uses it. All are numeric timestamps, usually seconds since the Unix epoch. A small clock skew tolerance, such as one minute, avoids rejecting valid tokens because of minor server differences. A large tolerance effectively extends the token lifetime.

Issuer and audience checks prevent cross-context use. `iss` must exactly match the expected issuer string. `aud` must include this verifier. A token issued for another service must be rejected even if the signature is valid. [[JWT-Claims]] explains these claims in detail.

Subject identification comes from `sub`. The verifier should treat it as an identifier to look up in the user system, not as proof of current state. A user may have been disabled since the token was issued. Load current account state when the action is sensitive.

Application claims may include a token version or a tenant identifier. A version claim checked against the user record supports bulk revocation. A tenant claim must match the resource being accessed, or cross-tenant data leakage becomes possible.

Libraries provide most of this logic. PyJWT's `decode` and `jsonwebtoken`'s `verify` accept options for algorithms, issuer, audience, and leeway. Use these options rather than checking claims manually after the call. Manual checks are easy to omit.

Key selection is a frequent source of bugs. A `kid` in the header selects a key from a local map. If the key is not found, reject. Never fetch a key from a URL supplied by the token. [[JWKS]] covers trusted key distribution.

Error handling should be uniform. A client should receive a generic 401 response. Do not reveal whether the signature, expiry, or audience failed. Log the reason internally with a hash of the token. [[JWT-Mistakes]] covers common error-handling flaws.

> [!important]+ Verify, then validate
>
> Verification establishes integrity. Validation establishes meaning. A token can pass one and fail the other. Perform both on every request that uses a token.

## 3. Security Analysis

Skipped checks are the main threat. A verifier that checks only the signature accepts expired tokens. A verifier that checks only claims accepts forged tokens. A checklist of required validations prevents omissions. Treat the list as part of the design and test each item.

Algorithm confusion targets the algorithm step. A verifier that reads `alg` from the token and accepts it can be tricked into using the wrong key type. Fix the allowlist. Test by altering the algorithm field on a valid token.

Claim type confusion occurs when a verifier accepts a claim in an unexpected form. An `aud` claim may be a string or an array. A `scope` claim may be a string or a list. Validate types explicitly and reject unexpected forms. Do not coerce.

Clock skew causes intermittent failures. If verifiers disagree on time, a token may be rejected too early or accepted too late. Use synchronized time and a small tolerance. A tolerance of hours is a design flaw because it extends the effective lifetime.

Key substitution attacks use a header field that points to an attacker-controlled key. Fetch keys only from a trusted configured source. Treat `kid` as a lookup key into a local map, not as data.

Revocation gaps arise when a valid token is accepted after logout. Verification cannot solve this alone. Use short lifetimes, a deny list, or a token version claim checked against current state. [[Token-Revocation-and-Rotation]] covers the options.

Denial of service is possible with malformed tokens that consume parsing time. Cap token size and rate-limit the endpoint. Verify before performing expensive application work.

The table below lists required checks.

| Check | Purpose | Failure impact |
|---|---|---|
| Structure parse | Avoid parser confusion | Unpredictable behavior |
| Algorithm allowlist | Prevent confusion | Forged tokens |
| Signature | Establish integrity | Forged tokens |
| Expiry | Limit lifetime | Stale tokens accepted |
| Issuer | Trust source | Tokens from wrong issuer |
| Audience | Correct destination | Cross-service use |
| Application claims | Enforce policy | Authorization bypass |

Detection includes logging claim metadata after verification. Alert on tokens with unexpected issuer or audience values, which suggest probing. Alert on a high rate of rejected tokens from one source.

Impact analysis is severe. A single skipped check can allow full impersonation. JWT verification code is small but security-critical. Review it carefully and test it thoroughly.

Limitations matter. Verification does not make authorization correct. It does not protect a stolen token. It does not fix a compromised signing key. It is one part of a token design.

## 4. Practical Implementation

Examples use localhost and dummy keys.

### Django

PyJWT verification with explicit options:

```python
# verify.py — local lab example
import jwt

SECRET = "local-lab-secret-value-32-bytes-000"

def verify_access(token):
    return jwt.decode(
        token,
        SECRET,
        algorithms=["HS256"],
        issuer="lab-issuer",
        audience="lab-api",
        leeway=60
    )
```

This function verifies the signature and the named claims with a one-minute tolerance. Dependencies are installed with `pip install pyjwt`. Expected input is a signed token. Expected output is a claims dictionary. A common error is omitting the algorithm list. Verify locally with a token that is expired and confirm rejection.

Django REST Framework can call this from a custom authentication class:

```python
# authentication.py — local lab example
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

class LabTokenAuth(BaseAuthentication):
    def authenticate(self, request):
        header = request.headers.get("Authorization", "")
        if not header.startswith("Bearer "):
            return None
        token = header.split(" ", 1)[1]
        try:
            claims = verify_access(token)
        except jwt.PyJWTError:
            raise AuthenticationFailed("Invalid token")
        user = load_local_user(claims["sub"])
        if user is None or not user.active:
            raise AuthenticationFailed("Invalid token")
        return (user, token)
```

The class verifies the token and then loads current user state, which catches disabled accounts. Dependencies are Django REST Framework. Expected behavior is authenticated requests with a valid token. A common error is trusting `sub` without loading the account. Verify locally with a disabled dummy user.

### Express.js

`jsonwebtoken` verification with options:

```javascript
// verify.js — local lab example
const jwt = require("jsonwebtoken");

function verifyAccess(token) {
  return jwt.verify(token, process.env.TOKEN_SECRET, {
    algorithms: ["HS256"],
    issuer: "lab-issuer",
    audience: "lab-api",
    clockTolerance: 60
  });
}
```

The options fix the algorithm and check claims. Dependencies are installed with `npm install jsonwebtoken`. Expected output is the claims object. A common error is accepting multiple algorithms without need. Verify locally with an altered token.

Middleware integrates verification with current state:

```javascript
// auth.js — local lab example
function requireToken(req, res, next) {
  const header = req.headers.authorization || "";
  if (!header.startsWith("Bearer ")) {
    return res.status(401).json({ detail: "Unauthorized" });
  }
  try {
    const claims = verifyAccess(header.slice(7).trim());
    const user = findLocalUser(claims.sub);
    if (!user || !user.active) throw new Error("inactive");
    req.user = user;
    return next();
  } catch (err) {
    return res.status(401).json({ detail: "Unauthorized" });
  }
}
```

The middleware verifies and then checks current account state. Dependencies are `jsonwebtoken` and the application data layer. Expected output is either a 401 or an authenticated request. A common error is returning a detailed error that reveals which check failed. Verify locally with a dummy token and a disabled account.

The vulnerable pattern validates nothing:

```javascript
// VULNERABLE — do not use
const claims = JSON.parse(Buffer.from(token.split(".")[1], "base64url").toString());
req.user = claims;
```

Anyone can forge such claims. The secure verification above replaces it.

## 5. Advanced Topics

Deny lists add revocation to stateless tokens. The verifier checks a hashed token identifier against a list of revoked values. The list is pruned as tokens expire. This adds a lookup but gives immediate revocation. Use a fast store and keep the list small by relying on short lifetimes.

Token version claims provide bulk revocation. The user record holds a version number. The token carries the version at issuance. Verification compares the two. Incrementing the version revokes all tokens. This adds a user lookup, but many applications already load the user.

Nested verification is used in federation. An identifier token may contain a signed assertion from another issuer. The verifier must validate both layers. [[ID-Tokens]] covers this in the OpenID Connect context.

Key selection at scale uses a published key set. The verifier caches the set and refreshes it periodically. A key identifier in the token selects an entry. [[JWKS]] describes the format and rotation.

Audience arrays require careful comparison. A token may list several audiences. The verifier must check that its own identifier is among them. An exact string comparison against the whole array will fail incorrectly, while a loose match may accept the wrong value. Use the library's audience option.

Compliance frameworks may require specific claims and lifetimes. Document the required set and show tests that reject tokens missing them. A claim that is checked in one service but not another creates an inconsistent security posture.

Research on JWT verification is mature. RFC 8725 consolidates the known pitfalls. Follow it rather than assembling advice from tutorials. The list of checks in this note reflects that guidance.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify claim checks with locally created tokens. Secrets shown are placeholders for a lab only.

## Design Decisions and Trade-offs

The first decision is which claims are mandatory. At minimum, check signature, expiry, issuer, and audience. Add subject for identity and any application claim that affects decisions. A claim that is not checked should not be used.

The second decision is clock tolerance. A small tolerance absorbs server clock differences. A large tolerance weakens expiry. Use one minute unless the infrastructure requires more, and fix the clocks.

The third decision is revocation. Short lifetimes are simplest. A deny list adds a lookup. A version claim adds a user lookup. Choose based on how quickly access must be cut off. Hybrid designs are common.

The fourth decision is key selection. A local map is fast and predictable. A cached published set supports rotation across services. A token-supplied URL is unsafe. Use the first two only.

The fifth decision is error detail. A generic client response prevents probing. Detailed internal logs help responders. Keep the two separate and never leak the internal reason to the client.

The final decision is library use. A maintained library implements many subtle checks. Custom parsing is a common source of critical flaws. Write a custom verifier only if no library supports the required configuration, and review it carefully.

## Practical Rules

- Verify the signature before using any claim.
- Fix the algorithm allowlist in the verifier.
- Select keys from trusted configuration.
- Check expiry, issuer, and audience on every request.
- Validate claim types explicitly.
- Use a small clock tolerance and synchronized time.
- Load current account state for sensitive actions.
- Log claim metadata and a token hash, never the token.

A final rule is to build a rejection test suite. Create tokens that are expired, issued by the wrong issuer, intended for another audience, signed with the wrong algorithm, and missing required claims. Confirm each is rejected. A suite like this catches regressions when the verifier changes.

## Building and Maintaining the Rejection Suite

A rejection suite is the most practical artifact a team can produce for token security. It turns an abstract list of checks into executable evidence. Build it early and keep it with the authentication code. Every time the issuer or verifier changes, run it.

Start with a valid token as the baseline. Confirm it verifies and produces the expected claims. Then create one variation for each check. An expired token uses a past `exp`. A not-yet-valid token uses a future `nbf`. A wrong-issuer token uses a different `iss`. A wrong-audience token names another service. A missing-claim token omits `sub` or another required field. Each variation must be rejected.

Add signature variations. Sign one token with the wrong key. Change one character in the payload while keeping the signature. Change the algorithm field to `none` and remove the signature. Change it to an algorithm that is not in the allowlist. All must be rejected. These tests catch the classic confusion attacks.

Add structural variations. Provide a two-part token with no signature. Provide invalid base64url. Provide a payload that is not JSON. Provide a header with an unknown key identifier. A strict parser rejects each. A custom parser often fails one of these tests.

Add application variations. If the verifier requires a tenant claim, create a token with a mismatched tenant. If it checks a token version, create a token with an old version. If it loads current user state, create a token for a disabled account. These tests verify the parts that libraries do not handle.

Keep the suite fast. Token signing and verification are cheap operations. A suite with a few dozen cases runs in seconds. Because it is fast, developers will run it. A slow test suite tends to be skipped, which defeats its purpose.

Use fixed dummy keys for tests and label them clearly. Never reuse production keys in tests. Generate keys in the test setup or keep a fixture that is obviously a test value. Add a check that the test secret differs from the production secret.

Record the expected error class for each case. The verifier should raise a specific exception internally, even though the client receives a generic response. Testing the internal class confirms that the correct check fired. A token rejected for the wrong reason may indicate a masked bug.

Finally, review the suite when new claims are added. A new claim that affects authorization needs a test that rejects a token missing it. This habit keeps the suite aligned with the code and prevents a new check from being forgotten. Run the suite in continuous integration so a change that removes a check fails the build rather than reaching a review unnoticed. Include the suite in the handover checklist for a new service that starts accepting the same tokens, because each verifier must enforce the same checks. A service that skips the audience check weakens every other service that depends on token boundaries, so treat consistency as part of verification quality and review all verifiers together when the issuer changes its claim set, since a partial rollout creates inconsistent behavior for the same token across services at the same time, which users experience as random logouts and which responders struggle to diagnose during a live incident.

## Summary

JWT verification has two phases: integrity and meaning. Check structure, algorithm, and signature first; then validate expiry, issuer, audience, and application claims. Use a maintained library and a rejection test suite. The next note covers [[JWT-Claims]].

## References

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — IETF, 2015. Accessed 2026-11-26.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
