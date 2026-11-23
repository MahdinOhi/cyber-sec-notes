---
title: Elliptic Curve Digital Signature Algorithm
aliases:
  - ECDSA
  - EC digital signature
tags:
  - cryptography
  - ecc
  - signatures
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Elliptic Curve Digital Signature Algorithm

> [!info]+ Key idea
>
> ECDSA is the elliptic-curve version of the Digital Signature Algorithm. It produces compact signatures using a private scalar and a fresh random nonce, but reusing that nonce with two messages reveals the private key, so correct nonce handling is essential.

## Introduction

The Elliptic Curve Digital Signature Algorithm (ECDSA) is the most widely deployed elliptic-curve signature scheme. It is specified in FIPS 186-5 and in SEC 1, and it is used in TLS certificates, Bitcoin and Ethereum transactions, code signing, and many other systems. ECDSA is the elliptic-curve analogue of DSA, replacing the finite-field discrete logarithm group with an elliptic-curve group.

This note explains key generation, signing, and verification, derives the verification equation, works through a complete numerical example on the small curve used throughout this module, and studies the critical nonce requirements. It also compares ECDSA with EdDSA in [[EdDSA]] and [[Ed25519]].

> [!warning]+ Nonce safety
>
> ECDSA requires a fresh, unpredictable nonce for every signature. Reusing a nonce, or using a predictable one, can reveal the private key. This has caused real-world losses, including stolen cryptocurrency. Never implement ECDSA with a weak random generator.

## Parameters and keys

ECDSA uses the domain parameters $(p, a, b, G, n, h)$ described in [[Curve-Parameters]]:

- $p$, $a$, $b$ define the curve $y^2 \equiv x^3 + ax + b \pmod p$;
- $G$ is the base point of prime order $n$;
- $h$ is the cofactor.

A private key is an integer $d$ chosen uniformly at random with

$$1 \le d < n.$$

The public key is the point

$$Q = dG.$$

Deriving $Q$ from $d$ is easy by scalar multiplication ([[Scalar-Multiplication]]); finding $d$ from $Q$ is the ECDLP ([[ECDLP]]).

Variables used throughout:

- $d$ is the private key scalar;
- $Q$ is the public key point;
- $z$ is the integer derived from the hash of the message;
- $k$ is the per-signature nonce, a fresh secret integer with $1 \le k < n$;
- $r$ and $s$ are the two components of the signature;
- $H(m)$ is the cryptographic hash of message $m$.

## Message hashing

ECDSA signs a hash of the message, not the message itself. Let

$$z = \text{int}(H(m))$$

be the integer obtained from the hash output, possibly truncated to the bit length of $n$. Using a cryptographic hash such as SHA-256 ensures that a signature on one message cannot be reused for another and that the signer commits to the entire message. The hash function must be collision-resistant; see `04-Cryptography/Hashing-and-MAC/SHA-2.md`.

## Signing algorithm

To sign a message $m$:

1. Compute $z = \text{int}(H(m))$.
2. Choose a fresh random nonce $k$ with $1 \le k < n$, using a cryptographically secure random generator.
3. Compute the point $(x_1, y_1) = kG$.
4. Compute

$$r = x_1 \bmod n.$$

If $r = 0$, choose a new $k$ and retry.

5. Compute

$$s = k^{-1}(z + r\,d) \bmod n,$$

where $k^{-1}$ is the modular inverse of $k$ modulo $n$. If $s = 0$, choose a new $k$ and retry.

6. The signature is the pair $(r, s)$.

Each signature is typically encoded as 64 bytes for a 256-bit curve, with $r$ and $s$ each padded to 32 bytes.

## Verification algorithm

To verify a signature $(r, s)$ on message $m$ under public key $Q$:

1. Check that $1 \le r < n$ and $1 \le s < n$; reject otherwise.
2. Compute $z = \text{int}(H(m))$.
3. Compute

$$w = s^{-1} \bmod n.$$

4. Compute

$$u_1 = z\,w \bmod n, \qquad u_2 = r\,w \bmod n.$$

5. Compute the point

$$(x_1, y_1) = u_1 G + u_2 Q.$$

If the result is the point at infinity, reject.

6. Accept the signature if

$$x_1 \bmod n = r.$$

Variables: $w$, $u_1$, and $u_2$ are intermediate scalars; $(x_1, y_1)$ is a curve point; the equality checks that the point derived from the public key and the signature has the same $x$-coordinate recorded in $r$.

### Why verification works

Substitute the signing equation $s = k^{-1}(z + rd) \bmod n$:

$$w = s^{-1} = k(z + rd)^{-1} \bmod n.$$

Then

$$u_1 G + u_2 Q = z w G + r w (dG) = w(z + rd)G = k G.$$

So the computed point equals $kG$, whose $x$-coordinate is exactly $r$. The equality in step 6 therefore holds for a genuine signature and fails for a forged one, assuming the ECDLP is hard.

## Worked numerical example

We use the educational curve from [[Introduction-to-ECC]]:

$$y^2 \equiv x^3 + 2x + 2 \pmod{17},$$

with $p = 17$, $a = 2$, $b = 2$, group order $N = 19$, base point $G = (5, 1)$, and $n = 19$ (prime). This curve has only 19 points and offers no security; it is used only to make the arithmetic checkable.

Let the private key be $d = 7$. The public key is

$$Q = 7G = (0, 6),$$

from [[Scalar-Multiplication]].

Suppose the message hash gives the integer $z = 12$ (a toy value).

Signing:

Step 1: choose nonce $k = 3$. In a real signature this must be fresh and random.

Step 2: compute $kG = 3G = (10, 6)$, from [[Scalar-Multiplication]].

Step 3: $r = x_1 \bmod n = 10 \bmod 19 = 10$.

Step 4: compute $s = k^{-1}(z + rd) \bmod n$. First, $z + rd = 12 + 10 \cdot 7 = 12 + 70 = 82$, and $82 \bmod 19 = 6$. The inverse of 3 modulo 19 is 13 (since $3 \cdot 13 = 39 \equiv 1 \pmod{19}$). Therefore

$$s = 13 \cdot 6 = 78 \equiv 2 \pmod{19}.$$

The signature is $(r, s) = (10, 2)$.

Verification:

Step 1: check $1 \le r, s < 19$, satisfied.

Step 2: $z = 12$.

Step 3: $w = s^{-1} \bmod n = 2^{-1} \bmod 19 = 10$ (since $2 \cdot 10 = 20 \equiv 1$).

Step 4: $u_1 = z w \bmod n = 12 \cdot 10 = 120 \equiv 6 \pmod{19}$ (since $19 \cdot 6 = 114$). $u_2 = r w \bmod n = 10 \cdot 10 = 100 \equiv 5 \pmod{19}$ (since $19 \cdot 5 = 95$).

Step 5: compute $(x_1, y_1) = u_1 G + u_2 Q = 6(5,1) + 5(0,6)$. Using the group law, $6G = (16, 13)$ and $5(0,6) = (10, 11)$. Adding these gives $(x_1, y_1) = (10, 6)$. The full computation was verified with a small Python script during preparation of this note.

Step 6: $x_1 \bmod n = 10 \bmod 19 = 10 = r$. The signature verifies.

> [!warning]+ Toy values only
>
> This curve has 19 points and a 7-bit private key. Real ECDSA uses a 256-bit curve such as P-256 and a 256-bit hash. The example shows the algorithm, not a secure configuration.

## The nonce problem

The security of ECDSA depends critically on $k$.

If a nonce is reused for two different messages with hashes $z_1$ and $z_2$, the two signing equations are

$$s_1 = k^{-1}(z_1 + rd), \qquad s_2 = k^{-1}(z_2 + rd).$$

Subtracting gives $s_1 - s_2 = k^{-1}(z_1 - z_2)$, so

$$k = (z_1 - z_2)(s_1 - s_2)^{-1} \bmod n.$$

Once $k$ is known, the private key follows from $d = (s_1 k - z_1) r^{-1} \bmod n$. This is a complete key recovery from two signatures that reused a nonce. It has happened in practice, notably in some PlayStation signing keys and in poorly implemented cryptocurrency wallets.

If a nonce is predictable, for example generated from a weak random source, an attacker who guesses part of $k$ can use lattice attacks (hidden number problem) to recover the key from a collection of signatures.

Mitigations:

- Generate $k$ with a cryptographically secure random generator for each signature.
- Or derive $k$ deterministically from the private key and message hash, as in RFC 6979. This removes randomness failure as a risk while preserving security under the assumption that SHA-256 behaves like a random function.
- Use EdDSA ([[EdDSA]]) instead, which derives nonces deterministically by design.

RFC 6979 specifies deterministic ECDSA and is recommended when a random generator cannot be trusted.

## Other implementation pitfalls

Beyond nonces, ECDSA implementations must:

- Validate public keys, checking they lie on the curve and have the correct order, to prevent invalid-curve and small-subgroup attacks; see [[ECC-Security-Considerations]].
- Reject $r = 0$ or $s = 0$ during signing and verification.
- Use constant-time arithmetic so the private key and nonce are not leaked through timing or power consumption.
- Bind signatures to the correct context, for example by hashing a domain-separated message, to prevent cross-protocol attacks.
- Avoid signature malleability: in Bitcoin, the fact that $(r, s)$ and $(r, n - s)$ are both valid was exploited before segregated witness enforced low-$s$ values.

## Python implementation

The following example uses the `cryptography` library with P-256. Dependencies: Python 3.11 or newer and `pip install cryptography`.

```python
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives import hashes

private = ec.generate_private_key(ec.SECP256R1())
message = b"example message"

signature = private.sign(message, ec.ECDSA(hashes.SHA256()))
print("signature length (bytes):", len(signature))

private.public_key().verify(signature, message, ec.ECDSA(hashes.SHA256()))
print("verification: OK")
```

Objective and structure: `generate_private_key` creates a random scalar on P-256, `sign` produces a DER-encoded ECDSA signature using SHA-256, and `verify` raises on failure. Expected output is a signature of roughly 70 to 72 bytes in DER encoding (the raw $r$ and $s$ are 32 bytes each) and `verification: OK`. To test, verify against a modified message and confirm failure. Common errors include using a different hash in signing and verification, and forgetting that DER encoding is variable length. Production limitations: this uses the library's nonce handling; a hand-rolled implementation must handle nonces as described above.

## ECDSA versus EdDSA

| Property | ECDSA | EdDSA (Ed25519) |
|---|---|---|
| Nonce | Fresh random required | Deterministic from key and message |
| Failure mode | Nonce reuse leaks key | No randomness failure |
| Standard | FIPS 186-5, SEC 1 | RFC 8032, FIPS 186-5 |
| Typical curve | P-256 | edwards25519 |
| Signature size | 64 bytes raw | 64 bytes |

EdDSA is generally preferred for new systems; see [[EdDSA]] and [[Ed25519]].

## Deterministic ECDSA with RFC 6979

RFC 6979 defines a way to compute ECDSA nonces deterministically from the private key and the message hash. The idea is to derive $k$ from $H(d \parallel z)$ using HMAC with a deterministic construction, so that the same key and message always produce the same nonce. Because the derivation depends on the secret $d$, an observer cannot predict $k$.

The construction uses a process based on HMAC-SHA256 (or the hash associated with the curve) over the private key and the message hash, with a counter to handle the rare case where a candidate nonce is invalid. It produces a nonce uniformly in the valid range, preserving the security of ECDSA while removing the need for a random generator during signing.

The benefits mirror those of EdDSA: nonce reuse through random-generator failure becomes impossible, and signatures become reproducible for testing. The drawback is the same as for EdDSA: a fault during deterministic signing may leak the key if the same nonce is used in a faulty and a correct signature.

Many modern libraries use RFC 6979 by default or offer it as an option. Applications that must generate their own nonces should prefer it over ad hoc randomness.

## ECDSA in Bitcoin and Ethereum

Bitcoin uses ECDSA on the curve secp256k1 with SHA-256. The public key is derived from the private scalar, and the address is a hash of the public key. Signatures authorize the spending of coins, so nonce safety is critical.

Early Bitcoin implementations had vulnerabilities related to signature malleability. Because ECDSA accepts both $(r, s)$ and $(r, n - s)$ as valid signatures for the same message, a third party could change a transaction's signature without invalidating it, changing the transaction identifier. This was exploited in some incidents and was addressed by BIP 62 and segregated witness, which require low-$s$ signatures and move the signature outside the transaction identifier.

Poor random number generation in some wallet implementations has led to nonce reuse and stolen funds. These incidents are a practical demonstration of the theory: two signatures with the same $k$ reveal the private key through the algebra shown above.

Ethereum also uses ECDSA on secp256k1, with a modified message hashing scheme. Signature recovery is used to derive the sender's address directly from a signature, which avoids including the public key in the transaction.

## Signature encoding

ECDSA signatures can be encoded in several ways. DER encoding, common in X.509 and TLS, is variable length because integers are encoded with a leading zero byte when their high bit is set. This produces signatures of roughly 70 to 72 bytes for P-256.

Many blockchain systems use a fixed 64-byte encoding consisting of the 32-byte $r$ and 32-byte $s$ values padded with leading zeros. Some also include a recovery identifier, which allows the public key to be recovered from the signature and message, producing a 65-byte format.

Parsing must be strict. Accepting non-canonical encodings enables malleability and can cause different systems to compute different transaction or message identifiers. Verification should also enforce that $r$ and $s$ are in the range $[1, n-1]$.

## Signature verification pitfalls

Verification code is often more security-critical than signing code, because it processes untrusted input. A verifier should perform the following checks in order.

First, decode the signature and public key strictly. Reject invalid point encodings, points not on the curve, and the point at infinity. Reject $r$ and $s$ outside $[1, n-1]$.

Second, compute the hash of the message with the correct algorithm and truncation. Using a different hash or truncating differently from the signer causes verification to fail, but in a protocol with multiple supported hashes an attacker may try to exploit ambiguity. Domain separation with a fixed label helps.

Third, compute the verification equation using a constant-time implementation where the public key is secret. In most applications the public key is public, but in some protocols verification keys are sensitive.

Fourth, avoid accepting both $(r, s)$ and $(r, n - s)$ if the protocol requires a canonical form. Enforcing low-$s$ prevents malleability.

A subtle issue is that an attacker can sometimes craft a signature that is valid under multiple public keys if the verification equation is not properly constrained. Including the public key in the message hash or using a context string prevents this.

## ECDSA in certificates and TLS

ECDSA is one of the main signature algorithms in X.509 certificates and TLS. A certificate authority signs a certificate with its private key, and a relying party verifies the signature with the CA's public key. The certificate binds a subject name to a public key, which may itself be an ECDSA key.

In TLS 1.3, the server signs the transcript with the private key corresponding to the certificate's public key. The signature algorithm is negotiated, and ECDSA with P-256 and SHA-256 is common. The signature covers the key share, so a successful verification proves that the certificate holder participated in this specific handshake. This is the authentication layer that makes the ephemeral ECDH secure against substitution; see [[Authenticated-Key-Exchange]].

Certificate chains add complexity: each signature in the chain must be verified, the validity dates checked, revocation status considered where available, and the leaf certificate matched to the expected hostname. Failures in these checks are a common cause of real-world vulnerabilities, independent of ECDSA itself.

## ECDSA key formats

ECDSA private keys are scalars encoded as fixed-length byte strings. Public keys may be uncompressed, giving 65 bytes for P-256 as the concatenation of a format byte and the $x$ and $y$ coordinates, or compressed, giving 33 bytes with only $x$ and a sign bit for $y$.

Most libraries default to uncompressed encoding for interoperability, but compressed form saves space in bandwidth-constrained settings. Decompression requires computing a modular square root and checking the sign bit.

Keys are often stored in PEM format, using either SEC 1 or PKCS#8 structures. See [[PEM-and-DER]] and [[Key-Formats]].

## References

- [FIPS 186-5: Digital Signature Standard (DSS)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, February 2023. Accessed 2026-11-24.
- [SEC 1: Elliptic Curve Cryptography, Version 2.0](https://www.secg.org/sec1-v2.pdf) — Certicom Research, May 2009. Accessed 2026-11-24.
- [RFC 6979: Deterministic Usage of the Digital Signature Algorithm (DSA) and Elliptic Curve Digital Signature Algorithm (ECDSA)](https://www.rfc-editor.org/rfc/rfc6979) — IETF, August 2013. Accessed 2026-11-24.
- [Guide to Elliptic Curve Cryptography](https://doi.org/10.1007/b97644) — Darrel Hankerson, Alfred Menezes, Scott Vanstone, Springer, 2004. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
- [Python cryptography documentation: Elliptic Curve Signatures](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/ec/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
