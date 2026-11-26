---
title: JWT Implementation Mistakes
aliases:
  - JSON Web Token Mistakes
  - JWT Vulnerabilities
tags:
  - web-security
  - authentication
  - tokens
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JWT Implementation Mistakes

> [!info]+ Key idea
>
> A JSON Web Token (JWT) is a signed, self-contained credential. It is safe only when the verifier checks the algorithm, signature, expiry, issuer, and audience on every request. Common mistakes include trusting unverified data, accepting the `none` algorithm, confusing asymmetric and symmetric keys, and storing tokens where scripts can read them.

## 1. Definition and purpose

A JSON Web Token is a compact token format defined by RFC 7519. It carries a header, a payload, and a signature, encoded in base64url and separated by dots. The payload contains claims (statements about the user), such as the subject and expiry. The signature lets a verifier confirm that the token was issued by a trusted party and not changed.

The purpose of a JWT is stateless authentication. A server can verify a token without looking up a session record, which helps when many services need to check identity. That convenience is also the source of many mistakes: a token that cannot be looked up cannot be easily revoked.

> [!note+] Terminology
>
>A claim is a name and value pair in the token payload. The subject (`sub`) identifies the user. The expiry (`exp`) states when the token stops being valid. The audience (`aud`) states who should accept it. The issuer (`iss`) states who created it. JSON Web Signature (JWS) is the signing specification. JSON Web Key Set (JWKS) is a published set of public keys used for verification.

### Structure

A token looks like three base64url strings joined by dots:

```text
header.payload.signature
```

The header declares the algorithm, for example `{"alg":"RS256","typ":"JWT"}`. The payload holds claims. The signature is computed over the encoded header and payload.

## 2. Fundamentals: what verification must prove

Verification must answer five questions.

1. Did a trusted party create this token? This is the signature check.
2. Is the algorithm the one I expect? This prevents algorithm confusion.
3. Is the token still valid? This is the expiry and not-before check.
4. Was this token meant for me? This is the audience check.
5. Did I create it or do I trust its creator? This is the issuer check.

A verifier that skips any question accepts tokens it should reject. Libraries often make it easy to skip checks by default, so the developer must configure them explicitly.

```mermaid
flowchart TD
  A["Receive token"] --> B["Parse header and read alg"]
  B --> C{"alg matches allowlist?"}
  C -->|No| D["Reject"]
  C -->|Yes| E["Verify signature with expected key"]
  E --> F{"Signature valid?"}
  F -->|No| D
  F -->|Yes| G["Check exp and nbf"]
  G --> H{"Time claims valid?"}
  H -->|No| D
  H -->|Yes| I["Check iss and aud"]
  I --> J{"Claims correct?"}
  J -->|No| D
  J -->|Yes| K["Accept token"]
```

The diagram shows the full gate. Every branch must fail closed.

## 3. Technical internals: algorithms and keys

### Symmetric signing: HS256

HS256 uses one secret key to sign and verify. Anyone who holds the secret can create tokens. It is appropriate when one service both issues and verifies tokens.

### Asymmetric signing: RS256 and ES256

RS256 and ES256 use a private key to sign and a public key to verify. The public key can be published safely. This is appropriate when an identity provider issues tokens and many services verify them.

### Algorithm confusion

A classic mistake is to accept whatever algorithm the token header declares. An attacker can change `RS256` to `HS256` and sign the token using the public key as if it were a symmetric secret. If the verifier uses the public key as an HMAC secret, the forged token passes. The fix is to pin the accepted algorithm in code and never let the token choose it.

### The `none` algorithm

The JSON Web Signature specification includes a `none` algorithm for unsigned tokens. A verifier that accepts it will trust a token with no signature at all. Reject `none` explicitly and allow only the algorithms you intend.

### Key discovery

Services that verify tokens from an identity provider fetch public keys from a JSON Web Key Set endpoint. The verifier should match the key identifier (`kid`) in the header to a key in the set, use only keys from that trusted set, and refresh keys on a schedule. Never fetch a key from a URL supplied in the token header.

## 4. Root cause and affected components

The root cause is treating the token payload as trusted before verification, or verifying only part of the token. Decoding is not verifying. A base64url decoder will happily show attacker-controlled claims.

Affected components:

- Token verification middleware: missing signature, algorithm, issuer, or audience checks.
- Key management: hard-coded secrets, leaked private keys, no rotation.
- Token issuance: long lifetimes, missing claims, overly broad scopes.
- Storage: tokens in local storage where scripts can read them.
- Revocation: no mechanism to end a token before expiry.
- Error handling: verbose errors that reveal the expected algorithm or key.

## 5. Common mistakes and their mechanisms

### Trusting unverified claims

An application decodes the token, reads `role: admin`, and grants access without checking the signature. An attacker edits the payload and re-encodes it. The application believes the forged role.

### Skipping expiry

A token with no `exp` claim, or with an expiry far in the future, remains valid indefinitely. Always require `exp` and set a short lifetime, commonly 5 to 15 minutes for access tokens.

### Missing audience check

A token issued for service A is accepted by service B. An attacker who has a legitimate token for one service can use it on another. Check `aud` against your own identifier.

### Missing issuer check

A token from a different issuer with the same key naming is accepted. Check `iss` against the expected identity provider.

### Algorithm confusion and `none`

Described above. Pin the algorithm and reject `none`.

### Token in local storage

A cross-site scripting flaw can read local storage and steal the token. Prefer HttpOnly cookies for browser clients, with cross-site request forgery protection. See [[Session-Hijacking]] and `06-Browser-Security/`.

### No revocation

A stateless token remains valid until expiry. If stolen, the attacker keeps access. Use short lifetimes plus refresh token rotation, or keep a revocation list. See `Authentication-Security/Token-Revocation-and-Rotation.md`.

## 6. Prerequisites and impact

The attacker needs a token to modify or steal. They may obtain one through a cross-site scripting flaw, a log, a referrer header, or an intercepted request. If the verifier trusts unverified claims, the attacker can also create a token from scratch.

Impact is authentication bypass or privilege escalation. A forged token with an administrator role gives full control. A stolen token gives impersonation until it expires.

## 7. Request and response flow

An illustrative request with a bearer token:

```http
GET /api/profile HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer random-looking-token
```

The server extracts the token, verifies it, and only then reads claims. A corrected verification sequence is shown in the diagram above. These examples are illustrative.

## 8. Detection

Testing in an authorized lab:

1. Send a token with a changed payload and no valid signature. It must be rejected.
2. Change the header algorithm to `none` and remove the signature. It must be rejected.
3. Change `RS256` to `HS256` and sign with the public key in a lab simulation. It must be rejected.
4. Use an expired token. It must be rejected.
5. Use a token with the wrong audience and issuer. It must be rejected.
6. Confirm an access token expires within minutes.
7. Confirm a stolen access token is useless after rotation or revocation.

Illustrative verification test in Python:

```python
# Illustrative only. Local lab target.
import jwt
from jwt.exceptions import InvalidTokenError

TOKEN = "lab-token-from-local-login"
try:
    claims = jwt.decode(
        TOKEN,
        PUBLIC_KEY,
        algorithms=["RS256"],          # pinned allowlist
        audience="lab-api",
        issuer="http://127.0.0.1:8080",
    )
    print("accepted")
except InvalidTokenError:
    print("rejected")
```

The `algorithms`, `audience`, and `issuer` arguments are essential. Install PyJWT with `pip install pyjwt` inside the lab. Never paste real tokens into a note.

## 9. Prevention and mitigation

### Prevention

- Use a maintained library. Never implement JWT signing from scratch.
- Pin accepted algorithms in configuration. Reject `none`.
- Verify the signature before reading claims.
- Require `exp`, `iss`, and `aud`, and check them on every request.
- Use short access-token lifetimes and rotating refresh tokens.
- Store tokens in HttpOnly Secure cookies for browser clients, with CSRF protection.
- Keep signing keys in a secret manager and rotate them.
- Fetch verification keys only from a trusted JSON Web Key Set endpoint.
- Log verification failures without printing token contents.

### Mitigation

If a signing key leaks, rotate it immediately, publish the new public key, invalidate all tokens signed with the old key, and force re-login. If tokens are stolen through a script flaw, fix the script injection path and revoke sessions.

## 10. Practical implementation

### Vulnerable Express.js middleware

```javascript
// VULNERABLE - lab demonstration only.
const jwt = require("jsonwebtoken");

function auth(req, res, next) {
  const token = req.headers.authorization.split(" ")[1];
  const payload = JSON.parse(Buffer.from(token.split(".")[1], "base64").toString());
  req.user = payload;                     // decoded but never verified
  next();
}
```

This code decodes the payload and trusts it. An attacker can set any claims.

### Corrected Express.js middleware

```javascript
// CORRECTED - full verification gate.
const jwt = require("jsonwebtoken");

function auth(req, res, next) {
  const header = req.headers.authorization || "";
  const token = header.startsWith("Bearer ") ? header.slice(7) : null;
  if (!token) return res.status(401).send("Missing token");
  try {
    const claims = jwt.verify(token, PUBLIC_KEY, {
      algorithms: ["RS256"],
      audience: "lab-api",
      issuer: "http://127.0.0.1:8080",
    });
    req.user = claims;
    next();
  } catch (err) {
    return res.status(401).send("Invalid token");
  }
}
```

`jwt.verify` checks the signature and time claims. The options pin the algorithm, audience, and issuer. Errors fail closed. Install `jsonwebtoken` with `npm install jsonwebtoken`.

### Vulnerable Django decode

```python
# VULNERABLE - lab demonstration only.
import base64, json

def get_user(request):
    token = request.headers["Authorization"].split()[1]
    payload = token.split(".")[1]
    claims = json.loads(base64.urlsafe_b64decode(payload + "=="))
    return claims["sub"]                 # no signature check
```

### Corrected Django decode

```python
# CORRECTED - PyJWT with explicit options.
import jwt
from django.http import JsonResponse

def get_user(request):
    header = request.headers.get("Authorization", "")
    token = header.split(" ", 1)[1] if header.startswith("Bearer ") else None
    if not token:
        return JsonResponse({"error": "missing"}, status=401)
    try:
        claims = jwt.decode(
            token, PUBLIC_KEY_PEM,
            algorithms=["RS256"],
            audience="lab-api",
            issuer="http://127.0.0.1:8080",
            options={"require": ["exp", "iss", "aud", "sub"]},
        )
    except jwt.InvalidTokenError:
        return JsonResponse({"error": "invalid"}, status=401)
    return JsonResponse({"user": claims["sub"]})
```

The `require` option makes missing claims an error. Keep the public key in configuration, not in source. Use `pyjwt[crypto]` when asymmetric algorithms are needed.

## 11. Advanced considerations

Stateless versus stateful is a design trade-off. Stateless tokens scale well because no session store is needed. Stateful opaque tokens are easy to revoke and inspect. Many systems combine them: a short-lived JWT for access and a server-side refresh token for renewal.

Key rotation needs overlap. Publish both the old and new public keys during a transition so tokens signed with either are accepted. Retire the old key after the maximum token lifetime passes. Track the key identifier in each token.

Nested tokens and confused deputies appear in complex systems. A token issued for a user may be exchanged for a service token. Each exchange must re-check audience and scope. Never pass a user token to a backend service that expects a service token.

> [!important]+ Key takeaway
>
>Decode is not verify. A JWT is trusted only after signature, algorithm, expiry, issuer, and audience checks all pass. Pin the algorithm, use short lifetimes, keep keys safe, and plan for revocation. Use a maintained library and test each check locally.

## 12. Summary

JWT implementation mistakes include trusting unverified claims, accepting the `none` algorithm, algorithm confusion, missing expiry or audience checks, unsafe storage, and no revocation. The root cause is treating a decoded payload as proof. Detect with crafted lab tokens that should fail. Prevent with full verification, pinned algorithms, short lifetimes, secure storage, and key rotation. Test only on local systems.

## Background and evolution

JSON Web Tokens became popular with single-page applications and microservices. They promised stateless authentication: a server could verify a token without a session store. That promise is real but conditional. It holds only if verification is complete and tokens are short-lived.

Early implementations often decoded the token instead of verifying it. A payload is only base64url encoded, so anyone can read and edit it. Applications that trusted the decoded role claim granted administrator access to forged tokens. Libraries made the mistake easy by exposing a decode function with a similar name to verify.

Algorithm confusion was the next wave. A verifier that trusted the header's algorithm could be tricked into treating a public key as a symmetric secret. The `none` algorithm allowed unsigned tokens. Both are now well-known, and maintained libraries reject them by default when configured correctly.

The modern focus is lifecycle. A stateless token cannot be revoked easily, so short access-token lifetimes and rotating refresh tokens are standard. Key rotation with a published key set supports this without long-lived shared secrets.

## Worked example in a local lab

A lab API decodes a token and trusts the `role` claim. A student edits the payload to `admin` and re-encodes it locally. The API grants access. After switching to full verification with a pinned algorithm, the modified token is rejected.

The student then tests expiry, audience, and issuer. Tokens with a past expiry or a different audience are rejected. Finally the student changes the header algorithm and confirms rejection. Each test corresponds to one gate in the verification diagram.

Illustrative decode-versus-verify contrast:

```python
# Illustrative only. Local lab token.
import jwt
unverified = jwt.decode(TOKEN, options={"verify_signature": False})
verified = jwt.decode(TOKEN, PUBLIC_KEY, algorithms=["RS256"],
                      audience="lab-api", issuer="lab")
```

The first line reads claims; it proves nothing. The second line establishes trust. Never use the first result for authorization.

## Key management in practice

An asymmetric key pair separates signing from verification. The private key stays with the issuer. The public key can be published in a JSON Web Key Set. Services fetch that set, match the key identifier in a token, and verify with the correct key.

Rotation works by overlap. Publish the new public key while continuing to accept the old one for a bounded period. Retire the old key after the maximum token lifetime passes. Services cache keys with a bounded lifetime so rotation takes effect promptly.

Never fetch a verification key from a URL embedded in a token. That would let an attacker point the verifier to a key they control. Fetch keys only from a configured trusted endpoint.

## Storage considerations

A token in local storage is readable by any script running on the page. A script injection flaw therefore becomes token theft. An HttpOnly cookie avoids that, but introduces cross-site request forgery concerns that SameSite and tokens address. Reference `06-Browser-Security/` in this vault for browser storage controls.

Short lifetimes limit the damage of theft. An access token valid for ten minutes gives an attacker a small window. A refresh token with rotation lets a legitimate user stay logged in while allowing reuse detection.

## Comparison with opaque tokens

| Property | JWT | Opaque token |
|---|---|---|
| Contents | Self-contained claims | Random reference |
| Verification | Local signature check | Lookup at issuer |
| Revocation | Hard without a list | Easy by deleting the record |
| Size | Larger | Small |
| Best use | Cross-service identity | Single-domain sessions |

The table shows the trade-off. Choose the format that matches the revocation and scale needs of the system.

## Common mistakes and misconceptions

- Calling decode and believing the result is verified.
- Accepting the algorithm declared by the token.
- Allowing the `none` algorithm.
- Skipping expiry, issuer, or audience checks.
- Using a short symmetric secret with an asymmetric algorithm.
- Placing tokens in URLs where logs can capture them.
- Keeping access tokens valid for days.

## Defence in depth checklist

1. Use a maintained JWT library.
2. Pin accepted algorithms and reject `none`.
3. Require expiry, issuer, audience, and subject claims.
4. Verify signature before reading claims.
5. Keep access tokens short-lived and rotate refresh tokens.
6. Store tokens in HttpOnly cookies where practical.
7. Manage keys in a secret store and rotate with overlap.
8. Test modified, expired, and wrong-audience tokens in the lab.

## Deployment and operational notes

Verification options should be defined once and reused. A helper that always pins the algorithm and checks issuer and audience prevents a new endpoint from forgetting a check. Code review cannot catch every omission; a shared function can.

Key rotation needs a documented overlap window. Publish the new public key while accepting the old one for a bounded period, then retire it after the maximum token lifetime. Services should cache keys with a bounded lifetime so rotation takes effect.

Tokens should not appear in URLs or logs. A URL leaks through history and referrer headers. A log may be read by many staff. Keep tokens in Authorization headers or HttpOnly cookies and redact them in logs.

## Trade-offs and residual risk

Stateless tokens scale well but are hard to revoke. Keep access tokens short-lived and use rotating refresh tokens. A revocation list reintroduces state and defeats part of the benefit. Choose the trade-off deliberately.

A decoded payload is readable but not trusted. Developers sometimes confuse the two. Name helpers clearly so decode is never mistaken for verify. Add a test that submits a modified token with no valid signature.

## Review checklist

1. Use a maintained library.
2. Pin algorithms and reject none.
3. Require expiry, issuer, audience, and subject.
4. Verify signature before reading claims.
5. Keep access tokens short-lived.
6. Store tokens in HttpOnly cookies where practical.
7. Manage keys in a secret store with rotation.
8. Test modified, expired, and wrong-audience tokens.

## References

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
- [RFC 7515: JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — IETF. Accessed 2026-11-26.
- [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — IETF. Accessed 2026-11-26.
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [jsonwebtoken npm package](https://www.npmjs.com/package/jsonwebtoken) — npm. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT project. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: JWT attacks](https://portswigger.net/web-security/jwt) — PortSwigger. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
