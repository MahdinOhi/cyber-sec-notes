---
title: JWS and JWE
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - jose
  - jws
  - jwe
  - cryptography
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7515
  - https://www.rfc-editor.org/rfc/rfc7516
  - https://www.rfc-editor.org/rfc/rfc7518
---

# JWS and JWE

> [!info]+ Key idea
>
> JWS adds a digital signature to a token so a receiver can detect changes and identify the issuer. JWE encrypts a token so only the intended receiver can read it. OpenID Connect ID tokens are normally signed with JWS, while JWE appears in encrypted ID tokens, request objects, and nested tokens.

## Introduction

A JWT is only a container. The security properties come from the JOSE operation applied to that container. JSON Web Signature (JWS) and JSON Web Encryption (JWE) are the two operations defined by the IETF. They solve different problems, and confusing them causes real design errors.

JWS answers the question: did this token come from the claimed issuer, and was it changed on the way? It provides integrity and issuer authentication through a digital signature or a keyed message authentication code. It does not hide the contents. Anyone who holds a signed JWT can read every claim.

JWE answers the question: who can read this token? It provides confidentiality by encrypting the content. Most JWE forms also provide integrity, because modern authenticated encryption detects tampering. JWE does not by itself identify a human user; it protects data in transit between parties.

An OpenID Connect ID token is defined as a JWT. OpenID Connect Core 1.0 allows the ID token to be signed, or signed and then encrypted. In practice nearly all providers deliver a signed ID token. This note explains both mechanisms because a relying party must be prepared to handle what discovery says the provider uses, and because request objects and logout tokens use them too.

## What Each Operation Guarantees

The following table summarises the properties of each operation. Read it as a checklist when designing a token flow.

| Property | JWS | JWE |
|---|---|---|
| Confidentiality of claims | No | Yes |
| Detection of modification | Yes | Yes with authenticated encryption |
| Identification of the signer | Yes | Only indirectly, through key possession |
| Readable by the receiver without a key | Yes | No |
| Typical use in OIDC | ID tokens, logout tokens, assertions | Encrypted ID tokens, request objects, nested tokens |

A subtle point is that JWS does not stop an attacker from reading the token. That is acceptable for ID tokens because their claims are not secrets. It is not acceptable for a token that carries sensitive personal data. If such data is needed, keep it in the UserInfo response obtained over a protected API call, or encrypt the token.

## JSON Web Signature in Detail

### The Signing Input

A JWS signature is computed over a precise byte string called the signing input. For the compact serialization the signing input is:

```text
BASE64URL(UTF8(header JSON)) + "." + BASE64URL(UTF8(payload JSON))
```

The important detail is that the signature covers the encoded strings, not the original JSON objects. Two JSON objects with the same members in a different order produce different encoded strings and therefore different signatures. Libraries handle this correctly; hand-built implementations often do not.

The verification process reverses the steps. The receiver splits the token, decodes the header to learn the algorithm and key identifier, obtains the key from a trusted source, recomputes the signature over the same signing input, and compares the result using a constant-time comparison. A mismatch means the token changed or the wrong key was used.

### JWS Algorithms

RFC 7518 defines the algorithm identifiers used in the `alg` header. The following table groups the ones encountered in OpenID Connect.

| Identifier | Family | Key type | Notes |
|---|---|---|---|
| `HS256` | HMAC with SHA-256 | Shared secret | Uses the client secret as the key in OIDC; symmetric |
| `RS256` | RSASSA-PKCS1-v1_5 with SHA-256 | RSA | Widely used; common default for providers |
| `PS256` | RSASSA-PSS with SHA-256 | RSA | Randomised padding; preferred for new designs |
| `ES256` | ECDSA with P-256 and SHA-256 | Elliptic curve | Short signatures; efficient |
| `EdDSA` | Edwards-curve signatures | Ed25519 or Ed448 | Modern option; support varies by provider |
| `none` | No signature | None | Must always be rejected |

HMAC-based algorithms use the same secret for signing and verification. That means the relying party holds a key that can also create tokens. For public clients, which cannot keep a secret, HMAC is unsuitable. RSA and elliptic curve algorithms are asymmetric: the provider signs with a private key and everybody verifies with a public key. Asymmetric signing is the normal choice for OpenID Connect.

The `none` algorithm exists in JOSE for special cases where integrity is provided by another layer. In a web login it offers no protection. A maintained library rejects it by default when the caller supplies an explicit algorithm allow-list. [[29-Signature-and-Algorithm-Confusion]] explains the attack that exploits a missing allow-list.

### A JWS Diagram

The diagram below shows the signing and verification paths side by side.

```mermaid
flowchart TD
  H["Protected header"] --> E1["Base64url encode"]
  P["Claims payload"] --> E2["Base64url encode"]
  E1 --> I["Signing input with dot separator"]
  E2 --> I
  SK["Issuer private key"] --> G["Compute signature"]
  I --> G
  G --> T["Compact JWS of three parts"]
  T --> R["Receiver splits token"]
  R --> V["Verify signature with trusted public key"]
  PK["Provider JWK Set"] --> V
  V --> OK["Signature valid then check claims"]
```

The provider's private key never leaves the provider. The public key comes from the JWK Set advertised in discovery. If the receiver uses a key from any other source, the verification proves nothing about the issuer.

## JSON Web Encryption in Detail

### The Five Parts

A JWE in compact serialization has five dot-separated parts:

```text
<protected header>.<encrypted key>.<initialization vector>.<ciphertext>.<authentication tag>
```

All five are base64url encoded. Each part has a specific job.

The protected header is a JSON object containing at least the `alg` parameter, which describes how the content encryption key is protected, and the `enc` parameter, which describes the content encryption algorithm. Because it is protected, the header is included in the integrity check.

The encrypted key is the content encryption key wrapped or encrypted for the intended recipient. When the key management algorithm is `dir`, the content encryption key is a shared secret and this part is empty.

The initialization vector is a random value used by the content encryption algorithm. It must be unique for every encryption under the same key. Reusing it with AES-GCM destroys confidentiality.

The ciphertext is the encrypted payload. The authentication tag is the output of the authenticated encryption mode and lets the receiver detect modification.

### How Encryption Works

JWE uses a two-step design. First the issuer generates a random content encryption key (CEK) and a random initialization vector. It encrypts the plaintext claims with an authenticated mode such as AES-256-GCM, producing ciphertext and a tag. Then it protects the CEK for the recipient, using either key agreement, key wrapping, or a direct shared key. The recipient reverses the process: recover the CEK, decrypt the ciphertext, and verify the tag.

This design lets one message be encrypted for several recipients. The general JSON serialization can carry one wrapped CEK per recipient while encrypting the payload once. The compact serialization carries one recipient only, which is why it is common in web tokens.

### JWE Algorithms

The `alg` header of a JWE names the key management algorithm. Common values include `dir` for a directly shared symmetric key, `RSA-OAEP` for RSA wrapping, `A256KW` for AES key wrapping, and `ECDH-ES` for elliptic curve key agreement. The `enc` header names the content encryption algorithm. Common values are `A128GCM`, `A256GCM`, and `A256CBC-HS512`. AES-GCM is an authenticated encryption mode (a mode that provides both secrecy and tamper detection), so it supplies both ciphertext and a tag in one operation.

Use AES-GCM based values for new designs. Avoid older CBC based modes unless interoperability requires them, and then only with a library that implements the full authenticated construction.

### A JWE Diagram

The diagram below shows how the five parts are produced.

```mermaid
flowchart TD
  P["Plaintext claims"] --> E["Generate random CEK and IV"]
  T["Recipient public key"] --> W["Wrap the CEK"]
  E --> A["AES-GCM encrypt plaintext"]
  W --> C["Build five-part compact JWE"]
  A --> C
  C --> R["Recipient unwraps CEK"]
  R --> D["Decrypt and verify tag"]
```

The CEK is random for every token. Even if two tokens carry identical claims, their ciphertexts differ because the keys and initialization vectors differ. If you observe identical ciphertexts for different tokens, suspect a broken implementation.

## Nested JWT

A nested JWT is a token that is signed and then encrypted, or encrypted and then signed. OpenID Connect Core 1.0 describes the signed-then-encrypted form for ID tokens. The inner JWT is a JWS whose payload is the claims set. The outer JWE encrypts the entire inner JWT as its plaintext. The `cty` header of the outer JWE is set to `JWT` to tell the receiver that the plaintext is itself a JWT.

The order matters. Signing first and encrypting second means the recipient can verify the signature after decryption and be confident that the claims came from the signer. Encrypting first and signing second means an observer can see the signature but not the claims. Most OpenID Connect deployments skip nesting entirely and send a signed-only ID token over TLS.

Nesting increases token size and implementation complexity. Use it only when the claims need confidentiality and the specification or deployment profile requires it. Always perform decryption before signature verification when the token is signed-then-encrypted, because the signed bytes are inside the encrypted envelope.

## Choosing Algorithms Safely

Algorithm choice is a security decision, not a formatting detail. The following rules are widely accepted and are reflected in RFC 9700 and in the guidance of maintained libraries.

- Configure an explicit allow-list of algorithms in the application. For a typical relying party this is a single value such as `RS256` or `PS256`.
- Never derive the allow-list from the `alg` header of the token. The header is untrusted input until verification succeeds.
- Reject `none` in every web context.
- Prefer asymmetric signing so the verifier cannot mint tokens.
- Use separate keys for signing and encryption. A JWK Set may contain both, distinguished by the `use` member.
- Reject tokens with unexpected critical header parameters, reported by your library as unhandled `crit` values.
- Treat embedded key material in headers as hostile. Fetch keys only from the fixed `jwks_uri` obtained from discovery.

[[30-Key-Substitution]] gives a detailed account of what happens when these rules are broken.

## Practical Examples

### Python: Verifying a Signed ID Token

Purpose: verify the signature and basic claims of a synthetic ID token. Prerequisites: Python 3.9 or later and a local test provider that publishes RS256 signed tokens. Dependencies: `PyJWT` and `requests`. Installation: `python -m pip install PyJWT requests`. The issuer address and client identifier come from environment variables, so no secret or endpoint is hardcoded.

```python
import os
import jwt
import requests

issuer = os.environ["OIDC_ISSUER"]
client_id = os.environ["OIDC_CLIENT_ID"]
token = os.environ["OIDC_ID_TOKEN"]

metadata = requests.get(
    issuer.rstrip("/") + "/.well-known/openid-configuration", timeout=10
).json()
jwks = requests.get(metadata["jwks_uri"], timeout=10).json()

signing_keys = [
    key for key in jwks["keys"]
    if key.get("use") == "sig" and key.get("alg") == "RS256"
]
key = jwt.algorithms.RSAAlgorithm.from_jwk(signing_keys[0])

claims = jwt.decode(
    token,
    key,
    algorithms=["RS256"],
    issuer=issuer,
    audience=client_id,
    options={"require": ["iss", "sub", "aud", "exp", "iat"]},
)
print(claims["sub"])
```

The code fetches discovery metadata, then the JWK Set, filters to signing keys, converts the first JWK into a key object, and verifies the token. The `algorithms` allow-list pins the algorithm. The `issuer` and `audience` arguments enforce those claims. Expected output format: the synthetic subject value on one line.

Error handling: a network failure raises a `requests` exception; an expired token raises `ExpiredSignatureError`; an audience mismatch raises `InvalidAudienceError`. In production, cache the JWK Set and refresh it when a token presents an unknown `kid`, as described in [[26-Key-Rotation]]. Security considerations: the issuer value must be the exact value from your provider configuration, never a value read from the token. Limitations: this snippet does not check the nonce, and it selects the first key instead of matching the `kid`. Use [[36-ID-Token-Validation-Code]] for a complete implementation. Testing: run it against a local Keycloak realm with a synthetic user and confirm that a token from a second realm is rejected because the issuer differs.

### Node.js: Encrypting and Decrypting a JWE

Purpose: show the mechanics of JWE encryption and decryption with a symmetric key. Prerequisites: Node.js 18 or later and npm. Dependency: the maintained `jose` library. Installation: `npm install jose`. The key is supplied through an environment variable as base64url text.

```javascript
import {
  CompactEncrypt,
  compactDecrypt,
  base64url,
} from "jose";

const secret = base64url.decode(process.env.OIDC_LAB_KEY);
const payload = new TextEncoder().encode(
  JSON.stringify({ sub: "alice-test", note: "synthetic" })
);

const jwe = await new CompactEncrypt(payload)
  .setProtectedHeader({ alg: "dir", enc: "A256GCM" })
  .encrypt(secret);
console.log(jwe.split(".").length);

const { plaintext, protectedHeader } = await compactDecrypt(jwe, secret);
console.log(protectedHeader.enc);
console.log(new TextDecoder().decode(plaintext));
```

`CompactEncrypt` performs key management and content encryption. The `alg` value `dir` means the supplied secret is used directly as the content encryption key, so that key must be exactly 32 bytes for `A256GCM`. `compactDecrypt` reverses the operation and returns both the protected header and the plaintext. Expected output format: the number `5`, then `A256GCM`, then the JSON text.

Error handling: a wrong key or a modified ciphertext causes `compactDecrypt` to throw, because the authentication tag fails. A key of the wrong length also throws. Security considerations: `dir` requires the same secret on both sides and offers no sender authentication beyond possession of that secret; use asymmetric wrapping when the receiver must not be able to create tokens. Limitations: this is a lab demonstration, not an OpenID Connect flow. Testing: change one character in the token and confirm decryption fails.

## Signature Verification Internals

To understand why the allow-list matters, it helps to know what the signature algorithms actually do. None of the details below require you to implement cryptography; a maintained library does the work. They explain what the library is checking on your behalf.

RSASSA-PKCS1-v1_5, identified as `RS256`, uses a deterministic padding scheme. The signer formats the hash of the signing input into a fixed structure, performs a private-key operation, and produces a signature the same length as the RSA modulus. Verification reverses the operation and compares the recovered structure with the expected one. The scheme has been used for decades and remains widely deployed.

RSASSA-PSS, identified as `PS256`, adds randomness to the padding. Each signature over the same input differs. Verification recovers and checks the randomised structure. Because the construction has a stronger security proof, new deployments often prefer PSS when the provider supports it.

ECDSA, identified as `ES256`, uses elliptic curve mathematics. Signatures are much shorter than RSA signatures for a comparable security level, which matters when tokens travel in URLs. Verification requires the curve named in the key, normally P-256 for `ES256`. A common implementation error is feeding a raw signature into the wrong curve routine, which a maintained library prevents.

EdDSA uses Edwards curves such as Ed25519. It offers short signatures and fast verification. Support in identity providers varies, so check the provider metadata before choosing it.

All these algorithms depend on the verifier using the correct key. A signature made with one key cannot be verified with another. The provider publishes its public keys in a JWK Set, and the `kid` header value tells the verifier which one to try. Verification still performs the full mathematical check; matching a `kid` only selects a candidate.

## Key Separation and Lifecycle

Signing keys and encryption keys serve different purposes and should be managed separately. A provider may publish several JWKs in one set. The `use` member distinguishes them: `sig` for signature and `enc` for encryption. The `alg` member narrows the intended algorithm further. A relying party should filter keys by both members before attempting verification.

Key rotation works by publishing a new key alongside the old one. The provider signs new tokens with the new key and keeps the old key available until every token signed with it has expired. Relying parties refresh their cached copy of the JWK Set when they encounter an unknown `kid`. [[26-Key-Rotation]] describes the procedure in full.

The private half of a signing key must remain inside the provider's protected boundary. If a private key leaks, an attacker can mint valid ID tokens for every client that trusts the issuer. For that reason, production systems store signing keys in a hardware security module or a managed key service and restrict signing operations to a narrow interface. Never copy a real private key into a note, a configuration file in a repository, or a container image.

## Encrypted Tokens and Request Objects

OpenID Connect publishes lists of supported algorithms in discovery metadata. The member `id_token_signing_alg_values_supported` lists signing algorithms for ID tokens. Separate members list algorithms for request objects and for UserInfo responses. A relying party reads these lists to learn what the provider offers, but it still configures its own allow-list. Metadata describes the provider; it does not replace the application's security policy.

A request object is a JWT that carries the authorization request parameters in a signed or signed-and-encrypted form. It is used when the request must be protected from alteration by the browser. A signed request object proves which client created the request. An encrypted request object also hides parameters from the browser. Request objects are common in financial and government profiles, and they rely on the same JWS and JWE building blocks.

An encrypted ID token follows the same pattern. The provider signs the claims, encrypts the JWS, and sends the resulting nested JWT. The relying party decrypts first, then verifies the inner signature, then checks the claims. If your library supports only signed tokens and the provider advertises encryption as required, you must add a library that supports JWE or change the provider configuration. Do not attempt to decrypt by hand.

## Diagnosing Encryption Failures

Encryption failures are usually easier to diagnose than signature failures because authenticated encryption reports a clear error. The following table lists common causes.

| Symptom | Likely cause |
|---|---|
| Decryption throws immediately | Wrong key, key of wrong length, or modified ciphertext |
| Header reports an unknown `enc` value | The library does not support the advertised content encryption algorithm |
| `alg` is `dir` but the key part is not empty | The token is malformed or uses a different key management mode |
| Identical ciphertext for two tokens | Broken randomness in the initialization vector; stop using the implementation |
| Plaintext is not valid JSON or JWT | The token is not the type your code expected |

A safe debugging rule is to log only the protected header, never the key or the plaintext, when diagnosing these errors. Logging plaintext claims can leak personal data into log files, and logging keys creates a much worse problem.

## Common Mistakes

The first mistake is treating JWS as confidentiality. It is not. The second is reusing one key for signing and encryption, which can create cross-protocol weaknesses. The third is accepting the algorithm named in the header without an allow-list. The fourth is using a symmetrical key with a public client that cannot keep it secret.

A fifth mistake appears in multi-tenant systems: using one JWK Set for several logical issuers. If the issuer claim is not checked exactly, a token issued for one tenant can be accepted by another. [[28-Issuer-and-Audience-Validation]] explains why the issuer string must match character for character.

A sixth mistake is treating a successful decryption as proof of identity. Encryption shows that a party with the key produced the message. In a shared-key deployment that could be any party that holds the same key. Identity comes from a verified signature together with the issuer and audience checks, not from the ability to decrypt.

These mistakes share one root cause. Developers focus on the format of the token and forget the context in which it arrived. The context includes the expected issuer, the expected audience, the nonce sent earlier in the browser session, and the time of the authentication event. A token that is cryptographically perfect is still the wrong token if it was issued for a different application.

## Summary

JWS signs a token and detects modification. JWE encrypts a token and protects confidentiality. A compact JWS has three parts, while a compact JWE has five. OpenID Connect normally uses a signed ID token, with encryption available for profiles that need it. Algorithms must be pinned by the verifier, never chosen by the token. Keys must come from the provider's published JWK Set, and signing keys must be kept separate from encryption keys.

## References

- [RFC 7515: JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — IETF. Accessed 2026-11-27.
- [RFC 7516: JSON Web Encryption (JWE)](https://www.rfc-editor.org/rfc/rfc7516) — IETF. Accessed 2026-11-27.
- [RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
