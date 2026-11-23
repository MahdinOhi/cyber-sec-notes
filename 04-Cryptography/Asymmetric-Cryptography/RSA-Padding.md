---
title: RSA Padding
aliases:
  - RSA Encoding Methods
tags:
  - cryptography
  - asymmetric
  - rsa
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Padding

> [!info]+ Key idea
>
> Padding transforms a message into a full-length encoded block before RSA exponentiation. It supplies the randomness, structure, and integrity checks that raw modular exponentiation lacks, and it is the difference between a mathematical primitive and a secure encryption or signature scheme.

## Why raw RSA needs padding

The RSA primitive $c = m^e \bmod n$ is a permutation on the set of residues modulo $n$. As a mathematical object it is clean. As an encryption scheme it fails for several reasons.

- Determinism: the same message always produces the same ciphertext, so an observer can detect repeated messages.
- Multiplicativity: $(m_1 m_2)^e \equiv m_1^e m_2^e \pmod n$, so an attacker can construct a valid ciphertext of a product without knowing the factors.
- Small-message exposure: if $m$ is small enough that $m^e < n$, no reduction occurs and an ordinary $e$-th root recovers the plaintext.
- Lack of integrity: a modified ciphertext decrypts to some other residue with no indicator of tampering.
- No domain separation: the same primitive is used for encryption and signing, so without distinct encodings the two uses can interfere.

Padding schemes solve these problems by expanding the message into a block that fills nearly the whole modulus, adding randomness where required, and embedding recognisable structure that is checked on the reverse operation. The primitive is then applied to the encoded block. See [[RSA-Mathematical-Foundations]] for the algebraic properties that make padding necessary.

> [!important]+ Primitive versus scheme
>
> RFC 8017 defines primitives such as RSAEP and RSADP separately from schemes such as RSAES-OAEP. A primitive is safe only as a building block inside a specified scheme. Implementing "RSA encryption" by calling a raw exponentiation function is a design error.

## What a good padding scheme provides

A secure RSA padding scheme should deliver the following properties.

- Randomisation: encryption of the same message twice must give different encoded blocks, preventing equality leaks.
- Full-domain coverage: the encoded integer should be uniformly distributed over the residues, so attacks based on small values fail.
- Structural checks: decoding must reject malformed blocks with overwhelming probability, so chosen-ciphertext manipulation is detected.
- Domain separation: the encoding for encryption must differ from the encoding for signing, preventing cross-protocol attacks.
- Security proof: ideally the scheme has a reduction from breaking it to inverting the RSA function, under a stated model.
- Efficiency: encoding and decoding should be cheap relative to the exponentiation.

The two modern schemes in RFC 8017 meet these goals in different ways. OAEP uses a Feistel-like masking construction with a random seed for encryption. PSS uses a salt and a mask generation function for signatures. Both are based on hash functions and a mask generation function, normally MGF1.

## The four RFC 8017 schemes

| Scheme | Purpose | Encoding method | Status |
|---|---|---|---|
| RSAES-OAEP | Encryption | EME-OAEP | Required for new applications |
| RSAES-PKCS1-v1_5 | Encryption | EME-PKCS1-v1_5 | Compatibility only |
| RSASSA-PSS | Signatures | EMSA-PSS | Preferred for new applications |
| RSASSA-PKCS1-v1_5 | Signatures | EMSA-PKCS1-v1_5 | Widely deployed, retained |

RFC 8017 states that RSAES-OAEP is required to be supported for new applications and that RSAES-PKCS1-v1_5 is included only for compatibility. It also discourages using one key pair with more than one scheme, because a weakness in one scheme can compromise the other and because security proofs may not cover combined use.

### PKCS #1 v1.5 encryption padding

The older encryption encoding builds a block of the form

$$
EM = \texttt{0x00} \,\|\, \texttt{0x02} \,\|\, PS \,\|\, \texttt{0x00} \,\|\, M,
$$

where $PS$ is a string of at least eight nonzero random octets. The leading zero ensures $EM < n$, and the `0x02` byte identifies the block type. On decryption the receiver looks for the separating zero octet and recovers the message.

The random padding makes encryption probabilistic and the eight-octet minimum was intended to prevent short-padding guessing. However, the structure is only loosely checked. In 1998 Daniel Bleichenbacher showed that an attacker who can distinguish well-formed from malformed padding can decrypt chosen ciphertexts by querying a decryption oracle about a million times. The attack was repeatedly rediscovered in TLS implementations; the ROBOT attack of 2017 demonstrated that it was still exploitable in the wild. See [[Bleichenbacher-Attack]] and [[ROBOT-Attack]].

For new systems, PKCS #1 v1.5 encryption should not be used. Where legacy compatibility is unavoidable, implementations must use constant-time decoding and produce a single uniform error for every failure.

### OAEP encryption padding

OAEP replaces the simple padding string with a two-layer masking construction. The encoded message is

$$
EM = \texttt{0x00} \,\|\, \text{maskedSeed} \,\|\, \text{maskedDB},
$$

with

$$
DB = \text{lHash} \,\|\, PS \,\|\, \texttt{0x01} \,\|\, M.
$$

The random seed is masked by a mask derived from the data block, and the data block is masked by a mask derived from the seed. Decoding reverses both operations and checks the leading zero, the label hash, and the zero padding string before returning the message. The full construction and its security properties are in [[RSA-OAEP]].

OAEP has a security reduction to the RSA inversion problem in the random oracle model, although RFC 8017 notes that the reduction is not tight for concrete parameters. In practice OAEP with a modern hash and correct error handling is the standard choice for RSA encryption.

### PSS signature padding

Probabilistic Signature Scheme, or PSS, is the signature analogue. It salts the hash of the message, derives a mask from it, and produces an encoded block whose structure is checked on verification. Because the salt is random, signatures are nondeterministic. PSS has a strong security reduction and is preferred for new signature systems. See [[RSA-PSS]] and [[RSA-Digital-Signatures]].

### PKCS #1 v1.5 signature padding

The older signature encoding prepends a fixed prefix to the hash and pads with `0xFF` octets:

$$
EM = \texttt{0x00} \,\|\, \texttt{0x01} \,\|\, \texttt{0xFF}\ldots\texttt{0xFF} \,\|\, \texttt{0x00} \,\|\, T,
$$

where $T$ is the DER encoding of the hash algorithm identifier and the digest. This scheme is deterministic. It remains widely deployed, but lax verifiers have accepted non-canonical encodings, enabling signature forgeries in some implementations. A verifier must reconstruct the exact expected encoding and compare it, not merely search for a hash at the end of the block. See [[RSA-Attacks]].

## Encoding and decoding steps in context

A padded RSA encryption operation has the following full pipeline.

1. Length check: verify that the message fits within $k - 2hLen - 2$ octets for OAEP.
2. Encoding: construct the padded block using the chosen scheme and fresh randomness.
3. Conversion: apply OS2IP to turn the octet string into an integer $m$ with $0 \le m < n$.
4. Primitive: compute $c = m^e \bmod n$.
5. Conversion: apply I2OSP to produce a $k$-octet ciphertext.

Decryption reverses the pipeline and checks the padding structure before releasing the message. Every check must be performed, and all failures must look identical to the caller. See [[RSA-Encryption]] and [[RSA-Decryption]] for the detailed flows.

## MGF1 and hash choices

Both OAEP and PSS use a mask generation function, which produces an arbitrarily long pseudorandom octet string from a short seed. RFC 8017 defines MGF1 based on a hash function:

$$
\text{MGF1}(seed, length) = H(seed \,\|\, \texttt{0x00000000}) \,\|\, H(seed \,\|\, \texttt{0x00000001}) \,\|\, \ldots
$$

where the four-byte counter increments for each block and the result is truncated to the requested length. In practice the same hash is used for the main digest and for MGF1, and the choice is fixed for a given key.

Recommended hashes are SHA-256 and SHA-512 from the SHA-2 family. SHA-1 is deprecated for new signatures because of collision attacks; MD5 is obsolete. See [[SHA-2]], [[SHA-1]], and [[Collision-Attacks]]. The hash choice affects the message capacity of OAEP: a longer hash reduces the maximum plaintext length.

## Padding failures and their consequences

Padding is where most practical RSA vulnerabilities have lived.

- Bleichenbacher's attack exploited an oracle that revealed whether PKCS #1 v1.5 encryption padding was valid.
- ROBOT showed that variants of the same oracle persisted in widely deployed TLS stacks nearly two decades later.
- Lax signature verification accepted malformed PKCS #1 v1.5 blocks, enabling forged signatures in some libraries.
- Using the same key with OAEP and PKCS #1 v1.5 can let an attacker exploit a weakness in one scheme to affect the other; RFC 8017 warns against this.
- Predictable or absent randomness in PSS and OAEP destroys the randomised security properties.

The common theme is that the mathematics remained sound while the encoding layer failed. See [[RSA-Attacks]] and [[RSA-Implementation-Mistakes]].

## Practical guidance

- Use OAEP for encryption and PSS for signatures in new systems.
- Use SHA-256 or a stronger hash for both the main hash and MGF1.
- Keep the scheme parameters fixed for a given key and record them alongside the key.
- Never use one key pair for multiple padding schemes.
- Treat all decoding failures as a single generic failure and keep decoding time uniform.
- Do not implement padding by hand when a maintained library provides it.
- When legacy PKCS #1 v1.5 must be supported, isolate it and apply the hardened decoding procedures from RFC 8017.

A library example of OAEP encryption is in [[RSA-Encryption]] and of PSS signatures in [[RSA-PSS]]. Both show how the scheme parameters are bound to an operation.

## Summary

Padding converts RSA's raw exponentiation into a secure scheme by adding randomness, full-domain coverage, structural checks, and domain separation. RFC 8017 specifies OAEP and PSS for new applications and retains PKCS #1 v1.5 for compatibility. Historical attacks overwhelmingly targeted padding decoding rather than the RSA mathematics, so strict checking and uniform errors are essential. The next notes examine OAEP and PSS in full detail.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1](https://link.springer.com/content/pdf/10.1007/BFb0055716.pdf) — Daniel Bleichenbacher, CRYPTO 1998, Springer, 1998. Accessed 2026-11-24.
- [Optimal Asymmetric Encryption](https://link.springer.com/content/pdf/10.1007/BFb0048926.pdf) — Mihir Bellare and Phillip Rogaway, EUROCRYPT 1994, Springer, 1994. Accessed 2026-11-24.
- [The Exact Security of Digital Signatures: How to Sign with RSA and Rabin](https://link.springer.com/content/pdf/10.1007/3-540-69053-0_33.pdf) — Mihir Bellare and Phillip Rogaway, EUROCRYPT 1996, Springer, 1996. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [Python cryptography documentation: Asymmetric padding](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/padding/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
