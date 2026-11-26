---
title: Public Key Credentials
aliases:
  - Asymmetric Credentials
  - Public Key Authentication
tags:
  - web-security
  - authentication
  - cryptography
  - webauthn
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Public Key Credentials

> [!info]+ Key idea
>
> A public key credential uses an asymmetric key pair for authentication. The verifier stores the public key, and the user holds the private key. This removes the shared secret that passwords depend on and is the foundation of WebAuthn and passkeys.

## 1. Fundamentals

### 1.1 Definition

A public key credential is a credential based on asymmetric cryptography. The user or authenticator holds a private key. The service stores the corresponding public key. To authenticate, the user signs a challenge with the private key, and the service verifies the signature with the public key.

The term appears in WebAuthn, where a public key credential is the object created during registration and used during authentication. More broadly, any system that authenticates by proving possession of a private key uses this idea. SSH keys and client certificates are older examples.

### 1.2 Why it is better than a shared secret

A password is a shared secret. Both the user and the server know it, and anyone who learns it can reuse it. A public key credential is not shared. The server never sees the private key. A breach of the server database exposes public keys, which cannot be used to sign. This changes the security properties fundamentally.

The following table summarizes the difference.

| Property | Password credential | Public key credential |
|---|---|---|
| Secret known to verifier | Yes | No |
| Replayable | Yes | No, when bound to a challenge |
| Phishing resistant by design | No | Yes, with origin binding |
| Offline attack after server breach | Possible | Not applicable |
| Unique per site by default | Often no | Yes |

### 1.3 Simple example

A service generates a random challenge and sends it to a user's authenticator. The authenticator signs the challenge with a private key that never leaves the device. The service verifies the signature with the public key it stored during registration. A captured signature cannot be reused because the next login uses a new challenge.

### 1.4 Terminology

- Key pair: a private key and its matching public key.
- Signature: a value produced by signing data with a private key.
- Verification: checking a signature with the public key.
- Credential identifier: an opaque value that lets the service find the right public key.
- COSE key: a CBOR encoded public key used in WebAuthn.
- Challenge: a random value that makes each authentication unique.

### 1.5 Historical background

Public key cryptography was proposed in the 1970s. Systems such as Pretty Good Privacy (PGP) and Transport Layer Security (TLS) used it for encryption and server authentication. Client certificates demonstrated public key authentication but were difficult for ordinary users. WebAuthn and FIDO2 made the same idea practical for web logins by letting authenticators manage keys automatically.

## 2. Architecture and Technical Internals

### 2.1 Components

```mermaid
flowchart LR
  A["Authenticator Holds Private Key"] -->|"Signs challenge"| B["Client Browser"]
  B -->|"Sends assertion"| C["Verifying Service"]
  C -->|"Looks up stored public key"| D["Credential Store"]
  D -->|"Returns public key"| C
  C -->|"Verifies signature"| E["Authentication Decision"]
```

The private key never crosses the network. The verifier needs only a public key and a challenge it generated itself.

### 2.2 Key generation

During registration, the authenticator generates a key pair. Common algorithms include Elliptic Curve Digital Signature Algorithm (ECDSA) with the P-256 curve, RSA with a 2048-bit modulus, and EdDSA with Ed25519. WebAuthn identifies algorithms with numeric COSE values. Algorithm `-7` means ECDSA with SHA-256 on P-256, which is widely supported.

The private key should be generated inside secure hardware where possible. A hardware security module, trusted platform module, or secure element protects it from extraction. Software authenticators store keys in the operating system keychain, which is weaker but still better than a password.

### 2.3 The credential record

```json
{
  "credential_id": "EXAMPLE-CREDENTIAL-ID",
  "public_key": {
    "kty": "EC",
    "crv": "P-256",
    "x": "EXAMPLE-X",
    "y": "EXAMPLE-Y"
  },
  "algorithm": -7,
  "sign_count": 0
}
```

Explanation: the record stores the credential identifier, the public key coordinates, the algorithm, and the signature counter. Expected behavior is that an assertion verifies with this key. A common error is to store the private key on the server, which would recreate a shared secret.

### 2.4 Signature verification inputs

A signature is computed over two values. The first is the authenticator data, which includes the relying party hash, flags, and counter. The second is a hash of the client data, which includes the challenge and origin. The verifier reconstructs both and checks the signature.

This construction binds the signature to the context. A signature from another site has a different relying party hash and fails. A signature from an old challenge has a different client data hash and fails.

### 2.5 Signature counters

Many authenticators keep a counter that increments with each signature. The verifier stores the last seen value. If a new assertion has a lower value, the credential may have been cloned. This signal is useful for device-bound keys but unreliable for synced passkeys. Use it as a hint and log it rather than denying access automatically.

## 3. Security Analysis

### 3.1 No shared secret

The strongest property is the absence of a shared secret. An attacker who compromises the verifier cannot authenticate as a user. This eliminates entire classes of attacks based on password database theft.

### 3.2 Replay prevention

A public key signature by itself does not prove freshness. An attacker could record a valid signature and replay it. Freshness comes from the challenge, which the verifier generates randomly and consumes once. See [[Challenge-Response-Authentication]].

### 3.3 Phishing resistance

A public key credential is bound to a relying party identifier when WebAuthn is used. The browser refuses to use it on another origin. A plain SSH key does not have this property, because an SSH client can be tricked into connecting to a malicious server. Origin binding is what makes WebAuthn credentials phishing resistant. See [[Origin-Binding-and-Phishing-Resistance]].

### 3.4 Key protection

Security depends on protecting the private key. Hardware-backed keys resist extraction. Software keys depend on operating system protections. An attacker with full control of an unlocked device can often use the key, even if they cannot copy it.

### 3.5 Algorithm weakness

An old algorithm such as SHA-1 or a small RSA key weakens the credential. A verifier should restrict allowed algorithms. WebAuthn lets the relying party state acceptable algorithms in creation options.

### 3.6 Detection

Log verification failures, challenge mismatches, key identifier lookups that fail, and counter regressions. Alert on repeated failures for one credential. Avoid logging signatures or key material.

## 4. Practical Implementation

### 4.1 Generating an ECDSA key pair locally

```python
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives import serialization

private_key = ec.generate_private_key(ec.SECP256R1())
public_key = private_key.public_key()
public_bytes = public_key.public_bytes(
    encoding=serialization.Encoding.X962,
    format=serialization.PublicFormat.UncompressedPoint,
)
```

Explanation: the code generates a private key on the P-256 curve and exports the public point. The dependency is the `cryptography` package. Expected output is a bytes object with the public key. A common error is to export the private key by mistake. This example is for a local lab; real WebAuthn keys are generated by authenticators.

### 4.2 Signing and verifying a challenge

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec

challenge = b"local-demo-challenge"
signature = private_key.sign(challenge, ec.ECDSA(hashes.SHA256()))
public_key.verify(signature, challenge, ec.ECDSA(hashes.SHA256()))
```

Explanation: the code signs a challenge and verifies the signature. A failed verification raises an exception. Expected behavior is successful verification for the matching key and failure for any other key. A common error is to verify against a different challenge than the one signed.

### 4.3 Vulnerable and corrected verification

Here is a vulnerable pattern.

```python
# Vulnerable: any signature from an allowed algorithm is accepted.
def vulnerable_verify(public_key, signature, data):
    return True
```

Here is the corrected pattern.

```python
# Corrected: restrict the algorithm and verify the exact challenge.
def safe_verify(public_key, signature, challenge, allowed_curve=ec.SECP256R1):
    if not isinstance(public_key.curve, type(allowed_curve())):
        return False
    try:
        public_key.verify(signature, challenge, ec.ECDSA(hashes.SHA256()))
        return True
    except Exception:
        return False
```

The vulnerable function accepts everything. The corrected function checks the curve and verifies the signature over the exact challenge. In WebAuthn, the signed data also includes authenticator data and client data hash.

### 4.4 Lab verification checklist

1. Generate a key pair and confirm the public key can verify a signature.
2. Confirm a signature over a different challenge fails.
3. Confirm a signature from another key fails.
4. Confirm the credential record contains no private material.
5. Confirm an unsupported algorithm is rejected.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 COSE key representation

WebAuthn encodes public keys in COSE format, a compact CBOR structure. A library decodes the COSE key into a verifier object. A reader should not parse COSE manually unless studying the format, because subtle encoding errors can break verification.

### 5.2 Hardware protection levels

Authenticators range from software keys in a browser to hardware security modules with tamper resistance. Higher protection costs more and reduces convenience. A risk assessment should decide which level is required for each application.

### 5.3 Key rotation

A public key credential can be rotated by registering a new credential and removing the old one. Rotation is simpler than password rotation because there is no shared secret to distribute. Applications should support several active credentials per user to make rotation smooth.

### 5.4 Standards direction

WebAuthn Level 2 defines public key credentials for the web. RFC 7517 defines JSON Web Keys, which serve a similar role for token signing. The two formats are different; do not confuse a WebAuthn credential with a signing key in a JWKS.

## 6. Worked Examples and Deeper Analysis

### 6.1 A complete local verification

Imagine a service with a stored public key. It generates the challenge `local-demo-challenge`. The client signs a structure containing the challenge and origin. The service reconstructs the signed bytes and verifies. If the challenge were changed by one character, verification would fail. This illustrates why freshness and integrity come from the same signature.

### 6.2 Comparison with digital certificates

A digital certificate binds a public key to an identity through a certificate authority. A WebAuthn credential binds a public key to a user account through the relying party's own database. Both use public key cryptography, but the trust model differs. A certificate relies on a chain of authorities; a passkey relies on the relying party's registration process.

### 6.3 Case study: static challenge

A service uses the same challenge for every login. An attacker records one signed assertion and replays it later. Verification succeeds because the signature matches. The fix is a fresh random challenge per ceremony and single-use storage. This case shows that public key cryptography alone does not stop replay.

### 6.4 Case study: private key in the database

A developer stores both keys on the server for convenience. A database breach exposes the private keys, and attackers can sign any challenge. The fix is to generate keys in the authenticator and store only the public part on the server. This mistake defeats the main benefit of the design.

### 6.5 Testing locally

1. Generate a key pair with the Python example.
2. Sign and verify a challenge.
3. Verify that a changed challenge fails.
4. Verify that a different public key fails.
5. Confirm the credential record contains only public values.
6. Confirm an unsupported algorithm is rejected by policy.

Record observed behavior only. Mark untested steps.

### 6.6 Common errors

- Using a static challenge. Fix: generate a fresh one.
- Storing the private key. Fix: keep it in the authenticator.
- Accepting any algorithm. Fix: restrict to approved algorithms.
- Treating a counter regression as proof of attack for synced keys. Fix: use as a signal.
- Confusing WebAuthn credentials with JWT signing keys. Fix: keep the formats separate.

## 7. Design Review Checklist

1. Confirm private keys are generated and held by authenticators.
2. Confirm only public keys are stored on the server.
3. Confirm challenges are random and single use.
4. Confirm allowed algorithms are restricted.
5. Confirm signature inputs include context, not only the challenge.
6. Confirm counter handling accounts for synced credentials.
7. Confirm credential identifiers are opaque and random.
8. Confirm logs never contain private material.
9. Confirm verification uses a maintained library.
10. Test negative cases in a local lab.

## 8. Final Notes

Public key credentials replace a shared secret with a proof of possession. Their strength depends on protecting the private key and binding signatures to fresh context. When those conditions hold, they resist phishing, replay, and server breach better than any password system.

## 9. Extended Discussion

### 9.1 What the signature actually covers

A common misconception is that the signature covers only the challenge. In WebAuthn, it covers authenticator data and a hash of client data. Authenticator data contains the relying party hash and flags. Client data contains the challenge and origin. This structure means one signature proves both key possession and the context of the request. A verifier that reconstructs the wrong bytes will fail verification, which is why libraries are recommended.

### 9.2 Key storage on different platforms

Platform authenticators use secure hardware such as a trusted platform module or a secure enclave. Roaming authenticators use a dedicated secure element. Software authenticators rely on operating system keychains. Each option has a different cost and threat model. An application can express a preference but should avoid excluding users unnecessarily.

### 9.3 Public keys and privacy

A public key is not secret, but it can be used as a correlator if the same key appears at many services. WebAuthn creates a different key pair for each relying party, so no cross-site correlation is possible through the key. This is a privacy benefit that passwords do not provide when users reuse them.

### 9.4 Relationship to encryption keys

The same key pair should not be used for both signing and encryption. WebAuthn credentials are signing keys. A different key pair in a JWKS signs tokens. Separating keys by purpose limits the damage if one is misused. See [[JWKS]].

### 9.5 Learning path

A student should first implement a simple sign and verify example, then add a random challenge, then add context fields, and finally use a WebAuthn library. Each step introduces one property and makes the next easier to understand.

## 10. Deep Dive

### 10.1 Asymmetric cryptography in one paragraph

An asymmetric key pair has two related keys. Data signed with the private key can be verified with the public key, but the public key cannot be used to produce the signature. This one-way relationship is what makes the private key a secret that never needs to be shared. The relying party can store the public key openly. Authentication becomes a verification problem rather than a secret comparison problem.

### 10.2 COSE key structure

WebAuthn encodes credential public keys in COSE format. A COSE key is a CBOR map with fields for key type, algorithm, curve, and coordinates. A library decodes it into a verifier object. A student should inspect a decoded key once to see that it is just a structured representation of the public point. Manual parsing is error prone and should be avoided in production.

### 10.3 Key protection levels

Keys may live in secure hardware, an operating system keychain, or software. Hardware-backed keys resist extraction even from a compromised host to a degree. Software keys depend on host security. A relying party generally cannot verify the storage level unless it uses attestation, and even then the claim comes from the device.

### 10.4 Signature algorithms

ECDSA with P-256 and SHA-256 is the most common WebAuthn algorithm. RSA with a 2048-bit key and SHA-256 is also supported. EdDSA with Ed25519 appears in newer implementations. Each algorithm has a numeric identifier. A relying party should restrict the set it accepts and reject unknown values.

### 10.5 Credential identifiers

The credential identifier is an opaque byte sequence. It should be random and unique. A relying party uses it as a database key. It should not contain user data because it is visible to browsers and scripts. Treat it like a session identifier: random, opaque, and revocable.

### 10.6 Key rotation

Rotating a credential means registering a new one and removing the old record. This is simpler than rotating a password because there is no shared secret to distribute. Users should be allowed several active credentials so rotation does not cause lockout. A stale credential that is never removed remains a valid login path.

### 10.7 Comparison with client certificates

Client certificates also use public key authentication. They require a certificate authority and a chain of trust. WebAuthn credentials are registered directly with the relying party and need no external authority. This makes them easier to deploy and gives each site control over its own credentials.

### 10.8 Testing locally

Generate a key pair, sign a challenge, and verify. Change the challenge and confirm failure. Change the key and confirm failure. Confirm the stored record has no private value. Confirm a disallowed algorithm is rejected. These tests cover the core properties.

A useful review question for learners is this: if the server database is leaked, what can the attacker do? For public key credentials the answer is nothing useful, which is the core security gain.

## Summary

A public key credential authenticates by proving possession of a private key. The verifier stores only the public key. Security depends on protecting the private key, using fresh challenges, binding signatures to context, and restricting algorithms.

## References

- [Web Authentication Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, April 2021. Accessed 2026-11-26.
- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517) — IETF, May 2015. Accessed 2026-11-26.
- [FIDO2: WebAuthn and CTAP](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
