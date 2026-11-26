---
title: JWT Signing Algorithms
aliases:
  - JWA Algorithms
  - HS256 RS256 ES256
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

# JWT Signing Algorithms

> [!info]+ Key idea
>
> A JWT signature provides integrity. Use a maintained library, fix the allowed algorithms in the verifier, and never let the token tell the server which algorithm to accept.

## 1. Fundamentals

JSON Web Algorithms (JWA), defined in RFC 7518, specifies the algorithms used to sign and encrypt JSON Web Tokens. For signing, the common choices are HMAC with SHA-256 (HS256), RSA with SHA-256 (RS256), and Elliptic Curve Digital Signature Algorithm with SHA-256 (ES256). Each produces a signature that the verifier can check.

HS256 uses a shared secret. The same key signs and verifies. It is simple and fast, but every verifier that can check a token can also create one. This limits its use to cases where all verifiers are trusted.

RS256 uses an RSA key pair. The issuer signs with the private key. Verifiers use the public key, which cannot create signatures. This is the natural choice when many services verify tokens but only one issues them. PS256 is a newer RSA variant with stronger properties.

ES256 uses an elliptic curve key pair. It produces shorter signatures than RSA with comparable security and is efficient on mobile devices. It requires good random number generation during signing.

The `alg` field in the JWT header names the algorithm. This field is part of the untrusted token. A secure verifier does not simply accept it. Instead, the verifier holds a fixed list of allowed algorithms and selects a key from trusted configuration. [[JWT-Verification]] explains the full verification process.

The `none` algorithm is a special value meaning no signature. A token with `alg` set to `none` has an empty third part. A verifier that accepts it trusts unsigned data. RFC 8725 records this as a well-known attack. Secure libraries reject `none` unless it is explicitly configured for a narrow use.

Algorithm choice affects key management. Symmetric keys must be shared securely with every verifier. Asymmetric public keys can be published openly. [[JWKS]] covers distribution of public keys.

A helpful analogy is a seal. A shared secret is like a password that everyone at the desk knows; anyone can press the seal. An asymmetric key is like a seal whose imprint can be recognized by a public guide but cannot be made without the private stamp.

## 2. Architecture and Technical Internals

The signature is computed over the encoded header and payload joined by a dot. For HS256, the formula is:

```text
HMAC-SHA256(key, encoded_header + "." + encoded_payload)
```

The result is base64url-encoded to form the third part. Verification recomputes the same value with the shared secret and compares in constant time.

For RS256, the issuer signs a hash of the signing input with the RSA private key using the Probabilistic Signature Scheme padding defined for JWS. The verifier uses the public key. Correct padding is essential; older PKCS#1 v1.5 padding has known pitfalls, and PSS is preferred where available.

For ES256, the signer uses the P-256 curve and produces a signature made of two fixed-size integers. The verifier checks it against the public key. A flawed random source during signing can leak the private key, so use a library.

Key identifiers support rotation. The header may include `kid`, which the verifier uses to select a key from a local map. The map is configured by the verifier, not supplied by the token. A `kid` that is not in the map causes rejection. Never use `kid` as a file path or URL.

The following diagram shows asymmetric verification.

```mermaid
flowchart TD
  A["JWT from client"] --> B["Read header fields"]
  B --> C{"Algorithm in allowed list"}
  C -->|No| D["Reject token"]
  C -->|Yes| E["Select public key by kid"]
  E --> F["Verify signature"]
  F --> G{"Signature valid"}
  G -->|No| D
  G -->|Yes| H["Validate claims"]
```

The verifier checks the algorithm against a fixed list before doing anything else. It then selects a key from trusted configuration and verifies. Only after a valid signature does it validate claims.

Symmetric and asymmetric verification differ in trust. With HS256, a verifier that holds the secret can forge tokens. With RS256, a verifier holds only the public key. If tokens are verified by many services, asymmetric algorithms reduce the blast radius of a compromised verifier.

Algorithm confusion attacks exploit a verifier that trusts the header. One variant changes an RS256 token to HS256 and signs it with the public key as an HMAC secret. If the verifier uses the public key as an HMAC key because the header says HS256, the forged token passes. Fixing the allowed algorithm per issuer prevents this. RFC 8725 describes the attack.

Key length matters. HS256 should use a secret of at least 32 random bytes. RS256 should use a 2048-bit key or stronger. ES256 uses the P-256 curve. Do not reduce parameters for speed without a documented review.

> [!important]+ Algorithm rule
>
> The verifier decides which algorithms are acceptable. The token does not. Configure a fixed list and reject everything else, including `none`.

## 3. Security Analysis

Algorithm confusion is the most cited JWT flaw. A verifier that reads `alg` from the token and accepts whatever it finds can be tricked. The fix is a fixed allowlist and key selection based on trusted configuration. Add a test that changes the algorithm field and confirms rejection.

The `none` algorithm is a related flaw. A token with no signature should be rejected in normal authentication. A verifier that accepts it trusts the payload entirely. Some libraries require explicit opt-in; confirm the setting.

Weak symmetric secrets allow brute force. An attacker with a token can test candidate secrets offline. Use at least 32 bytes from a secure random source. Store the secret in a secret manager. Rotate it with an overlap window.

Private key exposure in asymmetric designs is severe. Anyone with the signing key can mint tokens for any identity. Store it in a secret manager or hardware module. Restrict which service can access it. Monitor its use.

Public key substitution is possible if the verifier fetches keys from a location named in the token. An attacker can point to their own key set. Fetch keys only from a configured, trusted endpoint and validate the transport. [[JWKS]] covers this.

Signature stripping produces a two-part token with no signature. A strict parser rejects it. A custom parser may accept it as a valid token with an empty signature. Use a library and add a test.

Timing attacks target comparison. Use the library's constant-time verification. Do not compare signature strings with `===`.

Denial of service is possible with expensive verification. RSA operations consume CPU. Rate-limit endpoints that verify tokens, and cap token size. A verifier that checks signatures before rate limiting wastes resources.

The table below compares algorithms.

| Algorithm | Key type | Verifier can forge | Signature size | Guidance |
|---|---|---|---|---|
| HS256 | Shared secret | Yes | 32 bytes | Single trusted verifier |
| RS256 | RSA pair | No | 256 bytes | Multiple verifiers |
| PS256 | RSA pair | No | 256 bytes | Preferred RSA variant |
| ES256 | EC pair | No | 64 bytes | Efficient and compact |
| none | None | Anyone | Empty | Reject |

Detection includes logging the algorithm and key identifier of presented tokens after parsing but before full trust. Alert on unexpected values. These events indicate probing even if the token is rejected.

Impact analysis is severe. A successful algorithm confusion attack lets an attacker forge tokens for any user. The fix is small but easy to omit. Treat algorithm handling as a critical review point.

Limitations matter. A correct algorithm choice does not fix missing claim validation. It does not protect a leaked signing key. It does not stop token theft. Algorithm handling is one part of verification.

## 4. Practical Implementation

Examples use localhost and dummy keys.

### Django

PyJWT supports HS256 and asymmetric algorithms.

```python
# sign.py — local lab example
import jwt
SECRET = "local-lab-32-byte-secret-value-000"
token = jwt.encode({"sub": "demo", "iss": "lab"}, SECRET, algorithm="HS256")
print(token.count("."))
```

This creates an HS256 token with a dummy secret. Dependencies are installed with `pip install pyjwt`. Expected output is 2. A common error is using a short secret. Verify locally with a long random value.

Verification fixes the algorithm:

```python
# verify.py — local lab example
claims = jwt.decode(
    token,
    SECRET,
    algorithms=["HS256"],
    issuer="lab"
)
```

The `algorithms` list prevents confusion. Dependencies are PyJWT. Expected output is the claims object. A common error is omitting the list. Verify locally by changing the header to `none` and confirming rejection.

RS256 signing and verification show asymmetric use:

```python
# rs256.py — local lab example
from cryptography.hazmat.primitives.asymmetric import rsa
private = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public = private.public_key()
token = jwt.encode({"sub": "demo"}, private, algorithm="RS256", headers={"kid": "k1"})
claims = jwt.decode(token, public, algorithms=["RS256"])
```

The private key signs; the public key verifies. Dependencies are PyJWT and `cryptography`. Expected output is a claims object. A common error is using the private key for verification. Verify locally with a generated key pair.

### Express.js

The `jsonwebtoken` package supports the same algorithms.

```javascript
// sign.js — local lab example
const jwt = require("jsonwebtoken");
const SECRET = process.env.TOKEN_SECRET;
const token = jwt.sign({ sub: "demo", iss: "lab" }, SECRET, {
  algorithm: "HS256",
  keyid: "k1"
});
console.log(token.split(".").length);
```

This creates an HS256 token with a key identifier. Dependencies are installed with `npm install jsonwebtoken`. Expected output is 3. A common error is using a weak secret. Verify locally with a dummy value.

Verification fixes the algorithm:

```javascript
// verify.js — local lab example
const claims = jwt.verify(token, SECRET, {
  algorithms: ["HS256"],
  issuer: "lab"
});
```

The algorithm list is fixed. Dependencies are `jsonwebtoken`. Expected output is the claims object. A common error is accepting `none`. Verify locally by modifying the token header and confirming an error.

The vulnerable pattern trusts the header:

```javascript
// VULNERABLE — do not use
const alg = JSON.parse(Buffer.from(token.split(".")[0], "base64url")).alg;
const claims = jwt.verify(token, key, { algorithms: [alg] });
```

This lets an attacker choose the algorithm. The secure verification above replaces it.

## 5. Advanced Topics

Key rotation with asymmetric keys uses a key set. The issuer publishes multiple public keys, each with a `kid`. Tokens carry the identifier of the key that signed them. The verifier selects the matching public key from the trusted set. During rotation, both keys are published. After old tokens expire, remove the old key. [[JWKS]] covers the publication format.

PS256 versus RS256 is a practical choice. PSS padding has stronger security proofs. Support varies across libraries. Use PS256 when both issuer and verifier libraries support it; otherwise RS256 with adequate key length is acceptable. Document the choice.

ES256 key generation relies on high-quality randomness. A weak random source can expose the private key. Generate keys with the platform's secure generator and store them in a managed secret store. Test that verification works with the generated public key.

Symmetric keys in multi-service environments are risky. Every verifier holds a signing key. A compromise of any verifier allows forgery. Prefer asymmetric keys when more than one service verifies tokens.

Key separation matters. Use different keys for access tokens and refresh tokens, and different keys per environment. Reusing a key across environments lets a token from a test system be accepted in production if the verifier is misconfigured.

Compliance frameworks may require approved algorithms and key lengths. HS256 with a strong secret and RS256 with a 2048-bit key are widely accepted. Document the algorithm choice and the key length. A reviewer should be able to confirm compliance from the design record.

Research on JWT algorithms is mature. RFC 7518 defines them and RFC 8725 records pitfalls. Follow these standards rather than vendor blog posts when resolving a question.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify key generation and verification locally. Keys and secrets shown are placeholders for a lab only.

## Design Decisions and Trade-offs

The first decision is symmetric versus asymmetric. HS256 is simple and fast but gives every verifier signing power. RS256 or ES256 keeps signing separate from verification. Choose asymmetric when more than one service verifies tokens.

The second decision is which asymmetric algorithm. RS256 has broad support. PS256 has better properties but uneven support. ES256 is compact and efficient. Check library support across all verifiers before choosing.

The third decision is key length. Longer keys are stronger but slower. A 2048-bit RSA key is a common balance. Do not lower the length for speed without a review. For symmetric keys, use at least 32 random bytes.

The fourth decision is rotation strategy. Publish a new key with a new identifier and keep the old one until tokens expire. A short overlap avoids rejected tokens. A long overlap extends the value of a compromised old key. Document the window.

The fifth decision is key storage. A signing key belongs in a secret manager or hardware module. A public key can be distributed freely, but its source must be trusted. Do not store private keys in source code.

The final decision is verifier configuration. Fix the allowed algorithms in code or configuration that the token cannot influence. Add a test that tries each forbidden algorithm, including `none`, and confirms rejection.

## Practical Rules

- Fix the allowed algorithms in the verifier; never read them from the token as an instruction.
- Reject `none` for authentication tokens.
- Use HS256 only when all verifiers are trusted.
- Prefer asymmetric keys for multi-service verification.
- Use at least 32 random bytes for symmetric secrets.
- Use a 2048-bit or stronger RSA key.
- Select keys by identifier from a trusted local map.
- Separate keys by token type and environment.

A final rule is to test algorithm confusion explicitly. Take a valid token, change its header to a different algorithm, and confirm rejection. This test is small and catches a critical class of flaws.

## Key Management in Practice

Key management is where most real JWT deployments struggle. The algorithm is a small piece of code. The key lifecycle spans creation, storage, distribution, rotation, and retirement. A failure at any stage affects every token.

Creation should use the platform's secure generator. For an RSA key, use a library that generates a pair with adequate length. For an HMAC secret, draw at least 32 bytes from the operating system random source. Never derive a key from a password or a fixed string. A local lab may use a placeholder, but production must not.

Storage depends on the key type. A signing private key belongs in a secret manager or hardware module. Access should be limited to the issuing service. An HMAC secret must be available to every verifier, so its exposure surface is larger. This is one of the strongest arguments for asymmetric keys in distributed systems.

Distribution of public keys is simpler but still needs trust. A verifier should fetch keys only from a configured endpoint over authenticated TLS. [[JWKS]] describes the standard format. If keys are pinned in configuration, the deployment pipeline must update them reliably. A stale key set causes all new tokens to be rejected.

Rotation needs an overlap window. Publish the new key with a new identifier while keeping the old key until all tokens signed with it expire. The overlap should be slightly longer than the maximum token lifetime. Once no outstanding tokens use the old key, retire it. Track this with metrics on the key identifiers seen in valid tokens.

Retirement is often forgotten. An old key that remains in the verifier's set longer than necessary extends the value of a compromise. Schedule retirement as part of the rotation procedure, not as an optional cleanup. Remove the key from the issuer as well so it cannot be used to sign new tokens.

Separation reduces blast radius. Use different keys for access tokens and identifier tokens. Use different keys per environment. A token from a test system should never verify in production. A reviewer can check this by inspecting the key identifiers in each environment.

Incident response needs a plan for key compromise. If a signing key leaks, the issuer must switch keys immediately and verifiers must reject the old one. This logs out all users holding tokens signed with the old key. That is disruptive but necessary. Short token lifetimes reduce the duration of exposure before the switch.

Logging should record the key identifier and algorithm of verified tokens. A sudden appearance of an unknown identifier suggests probing. A sudden change in the distribution of identifiers may indicate an incomplete rotation. Never log the key material itself.

Finally, document the key policy in one place. State the algorithm, key length, rotation interval, overlap window, and storage location. A reviewer can then judge whether the configuration matches the policy. An undocumented key policy tends to drift with each deployment change. Review it at the same time as the token lifetime policy, since the two interact during rotation and a longer lifetime requires a longer overlap window. Add a check to the deployment process that confirms the overlap exceeds the maximum token lifetime, because a shorter window causes a burst of rejected tokens during rotation for every active user at once, which is a visible outage for the whole service.

## Summary

JWT signing algorithms provide integrity. HS256 uses a shared secret; RS256, PS256, and ES256 use key pairs. The verifier must fix the allowed algorithms and reject `none`. Key identifiers support rotation. The next note covers [[JWT-Verification]].

## References

- [RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — IETF, 2015. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
