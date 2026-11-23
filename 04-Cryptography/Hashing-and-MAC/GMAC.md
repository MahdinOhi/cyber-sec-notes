---
title: GMAC
aliases:
  - Galois Message Authentication Code
  - GHASH
tags:
  - cryptography
  - mac
  - aes
  - gcm
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# GMAC

> [!info]+ Key idea
>
> GMAC is the authentication component of AES-GCM. It evaluates a polynomial hash over the ciphertext and associated data in the finite field with $2^{128}$ elements, then masks the result with an AES encryption of a nonce-derived value. Its speed comes from parallel field arithmetic, and its great danger is nonce reuse.

GMAC stands for Galois Message Authentication Code. It was designed by David McGrew and John Viega and standardised in NIST Special Publication 800-38D in 2007 as the authentication mode paired with the Galois/Counter Mode (GCM) of encryption. When a protocol uses AES-GCM, it is GMAC that produces the 128-bit authentication tag. GMAC can also be used on its own when confidentiality is not required, which is why it has a separate name and its own security considerations.

The mode is popular because its core operation, GHASH, is a polynomial evaluation that can be pipelined and parallelised very efficiently in both hardware and software. CPUs with the AES-NI and PCLMULQDQ instructions can compute AES-GCM at several gigabytes per second. This is why GCM dominates modern TLS, IPsec, and storage encryption. The cost of that speed is strict requirements on nonce handling and key separation, which are covered below.

## The finite field behind GHASH

GHASH operates in the finite field $\mathbb{F}_{2^{128}}$, the same field used by AES-CMAC's subkey derivation. A field element is represented as 128 bits, equivalently as a polynomial of degree at most 127 with coefficients in $\mathbb{F}_{2}$ (the field with two elements, 0 and 1). Addition in this field is bitwise XOR. Multiplication is polynomial multiplication modulo the irreducible polynomial:

$$
f(x) = x^{128} + x^{7} + x^{2} + x + 1
$$

An element $X$ can be written as:

$$
X = \sum_{i=0}^{127} x_i x^{i}, \quad x_i \in \{0,1\}
$$

where $x_i$ is bit $i$ of the 128-bit representation. The reduction polynomial matters because it keeps products inside the field. Implementations often store bits in reversed order, a convention called "reflected" or "bit-reversed" representation, which is why GMAC code is easy to get subtly wrong. [[Finite-Fields]] provides the algebraic background, and [[Polynomials-over-Finite-Fields]] explains reduction in detail.

The authentication key is:

$$
H = E_K(0^{128})
$$

where $E_K$ is block encryption under the AES key $K$ and $0^{128}$ is 128 zero bits. An attacker who learns $H$ can forge tags, so $H$ must remain secret. This is the central consequence of nonce reuse in GCM.

## GHASH

GHASH takes the authentication key $H$, a bit string $X$ whose length is a multiple of 128 bits, and computes:

$$
\operatorname{GHASH}_H(X) = Y_m
$$

with the recurrence:

$$
Y_i = (Y_{i-1} \oplus X_i) \cdot H \quad \text{for } i = 1,\ldots,m
$$

where $Y_0 = 0^{128}$, $X_i$ is the $i$-th 128-bit block of $X$, $\oplus$ is bitwise XOR, and $\cdot$ is multiplication in $\mathbb{F}_{2^{128}}$. Equivalently, if $X_1,\ldots,X_m$ are the blocks, the result is the Horner-style polynomial evaluation:

$$
\operatorname{GHASH}_H(X) = (((X_1 \cdot H) \oplus X_2)\cdot H \oplus \cdots \oplus X_m)\cdot H
$$

The Horner form is why GHASH is fast: it requires one field multiplication and one XOR per block, with no data-dependent branches.

## Computing the tag

GMAC authenticates both confidential data (the ciphertext $C$) and associated data $A$ that is sent in cleartext but must be protected from modification, such as packet headers. Let $\operatorname{len}(A)$ and $\operatorname{len}(C)$ be the bit lengths encoded as 64-bit big-endian integers.

The input to GHASH is formed as:

$$
X = A \parallel 0^{\,v} \parallel C \parallel 0^{\,u} \parallel \operatorname{LE}_{64}(|A|) \parallel \operatorname{LE}_{64}(|C|)
$$

Here $|A|$ and $|C|$ are byte lengths, $\operatorname{LE}_{64}$ denotes little-endian 64-bit encoding in the GCM specification, and $0^v$ and $0^u$ are zero bits that pad $A$ and $C$ up to multiples of 128 bits. The last block always contains the two length fields, which prevents attacks that exploit ambiguity in where $A$ ends and $C$ begins.

The final tag is:

$$
T = \operatorname{GHASH}_H(X) \oplus E_K(J_0)
$$

where $J_0$ is a 128-bit value derived from the initialisation vector. For the standard 96-bit IV:

$$
J_0 = IV \parallel 0^{31} \parallel 1
$$

For other IV lengths, $J_0 = \operatorname{GHASH}_H(IV \parallel 0^{v} \parallel \operatorname{LE}_{64}(|IV|))$. The term $E_K(J_0)$ acts as a one-time mask that hides the polynomial hash, and the reuse of a $(K,IV)$ pair makes this mask repeat, which is catastrophic.

```mermaid
flowchart TD
    KEY["AES key K"] --> HKEY["H equals AES encryption of 128 zero bits"]
    IV["Nonce IV"] --> J0["Derive J0 from IV and constant 1"]
    KEY --> EKJ0["Compute AES encryption of J0"]
    J0 --> EKJ0
    AD["Associated data A"] --> FMT["Format A and C with padding and length block"]
    CT["Ciphertext C"] --> FMT
    HKEY --> GHASH["GHASH polynomial evaluation in GF 2 to the 128"]
    FMT --> GHASH
    GHASH --> XOR["XOR GHASH output with AES encryption of J0"]
    EKJ0 --> XOR
    XOR --> TAG["128 bit GMAC tag"]
```

The diagram shows why GMAC needs both the key and the nonce. The key produces the polynomial multiplier $H$ and the mask $E_K(J_0)$. The nonce determines $J_0$, which makes the mask unique per message when nonces are unique.

## The nonce reuse disaster

If the same $(K,IV)$ pair is used twice, the mask $E_K(J_0)$ is identical for both messages. An attacker who obtains two tags $T_1$ and $T_2$ can XOR them:

$$
T_1 \oplus T_2 = \operatorname{GHASH}_H(X_1) \oplus \operatorname{GHASH}_H(X_2)
$$

The mask cancels. The resulting equation is a polynomial in the unknown $H$, and solving it recovers $H$ with a small number of such pairs. Once $H$ is known, the attacker can compute $\operatorname{GHASH}_H$ for arbitrary ciphertext and associated data and forge valid tags for any chosen message, without ever learning $K$. In the encryption setting this also breaks confidentiality, because GCM's counter mode keystream can be recovered through chosen-plaintext queries.

This is not a theoretical concern. Real incidents involving GCM nonce reuse have led to full compromise of the affected keys. The rule is absolute: never reuse a nonce with GCM or GMAC under the same key. Use a random 96-bit nonce from a cryptographically secure generator, or a carefully managed counter, and switch keys well before the counter could wrap. [[Nonce-Reuse-Symmetric]] develops the general problem.

Many implementations detect repeated nonces and refuse to encrypt, but GMAC used as a standalone MAC may not have that protection. [[AEAD]] warns against composing encryption and authentication manually for exactly this reason.

## Implementation in Python

Python's `cryptography` package provides AESGCM, which computes the GMAC tag as part of encryption.

```python
# Objective: produce an AES-GCM ciphertext plus its GMAC tag.
# Dependencies: pip install cryptography, Python 3.11+
# Use a fresh 96-bit nonce for every encryption under the same key.

import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=256)   # 32-byte key from a CSPRNG
nonce = os.urandom(12)                       # 96-bit nonce, never repeated
aesgcm = AESGCM(key)

associated = b"packet-header-v1"
plaintext = b"balance: 100"

sealed = aesgcm.encrypt(nonce, plaintext, associated)
# sealed = ciphertext concatenated with the 16-byte GMAC tag

recovered = aesgcm.decrypt(nonce, sealed, associated)
print(recovered)                             # b'balance: 100'
```

The `.encrypt()` method returns the ciphertext followed by the 16-byte tag. The `.decrypt()` method recomputes GMAC internally and raises `InvalidTag` if verification fails; no plaintext is returned in that case. The `associated` parameter is authenticated but not encrypted, which is exactly the associated data $A$ in the GHASH formula.

Common errors include reusing the nonce, using a nonce of the wrong length (the 96-bit length is preferred and fastest), changing the associated data between encryption and decryption, and treating GCM as a MAC-only primitive while ignoring the confidentiality portion. The library raises an exception on tag failure; catching that exception and continuing as if nothing happened is a protocol error.

The `cryptography` package does not expose a standalone GMAC object in all versions. For standalone authentication, HMAC-SHA-256 or AES-CMAC are simpler choices. When using AES-GCM as AEAD, the tag is GMAC by construction.

## Security properties and parameters

A correct GMAC implementation with a 128-bit tag gives forgery resistance of about $2^{128}$ operations when nonces are unique. Keys should be 128 or 256 bits. The 96-bit nonce is recommended because it avoids the extra GHASH computation needed for other lengths. With 96-bit random nonces, the probability of collision reaches about $2^{-32}$ after roughly $2^{32}$ messages, so systems with very high message counts should use deterministic counter-based nonces with strict state management.

Tag truncation is allowed down to 96 bits in many protocols, and TLS 1.3 uses 128-bit tags. Short tags weaken forgery resistance linearly in the number of bits removed. Do not go below 96 bits without a specific, analysed protocol requirement.

GMAC provides integrity and data-origin authentication, not non-repudiation, for the same shared-key reason as all MACs. It provides no replay protection on its own; nonces and transcript state must be checked by the protocol. It also depends on the underlying block cipher remaining secure.

## Comparison with related MACs

| Property | GMAC | AES-CMAC | HMAC-SHA-256 | Poly1305 |
|---|---|---|---|---|
| Mathematical base | $\mathbb{F}_{2^{128}}$ polynomial | AES chaining | Hash compression | Modulo $2^{130}-5$ |
| Parallelisable | Yes | No, sequential | Partly | Yes |
| Nonce required | Yes | No | No | Yes, one-time key |
| Part of AEAD | Yes, in GCM | No | No | Yes, in ChaCha20-Poly1305 |
| Hardware speed | Very high with AES-NI | High with AES-NI | Moderate | Software oriented |

The choice between GCM and ChaCha20-Poly1305 often comes down to hardware: AES-GCM is fastest where AES acceleration exists, while ChaCha20-Poly1305 is faster and more constant-time on devices without it. [[Poly1305]] covers the alternative.

## Summary

GMAC is the GHASH-based authenticator defined in NIST SP 800-38D. It evaluates a polynomial over $\mathbb{F}_{2^{128}}$ on associated data, ciphertext, and length fields, then XORs the result with an AES encryption of the nonce-derived value $J_0$. It is extremely fast and parallelisable and is the authentication half of AES-GCM. Its absolute constraint is nonce uniqueness: reuse cancels the mask and allows an attacker to recover the authentication key $H$ and forge tags. Use the `cryptography` package's AESGCM interface, never reuse a nonce, and verify tags with the library's exception mechanism rather than custom comparisons.

## Field arithmetic by example

The multiplication in GHASH is polynomial multiplication modulo $f(x)=x^{128}+x^{7}+x^{2}+x+1$. To see what that means, consider a tiny analogue in $\mathbb{F}_{2^{4}}$ with reduction polynomial $x^{4}+x+1$. Representing field elements as 4-bit strings, the element `0010` is $x$ and `0011` is $x+1$. Their product is:

$$
x(x+1) = x^{2}+x
$$

which is already degree 2, so no reduction is needed and the result is `0110`. Multiplying `1000` (which is $x^{3}$) by `0010` (which is $x$) gives $x^{4}$, which must be reduced. Since $x^{4}=x+1$ in this field, the result is `0011`. In implementations this reduction is a shift followed by a conditional XOR with the low bits of the reduction polynomial, exactly the operation seen in [[CMAC]] subkey derivation.

GHASH uses the same idea with 128-bit blocks. A field multiplication is implemented with carry-less multiplication followed by reduction, which modern CPUs perform with a single instruction. This is why GMAC is so fast: each 16-byte block needs one XOR and one field multiplication.

The bit ordering used by GCM is reflected, meaning bit 0 of the byte string corresponds to the coefficient of $x^{0}$. This convention is a frequent source of implementation errors. Always validate against the published vectors rather than reasoning about byte order from first principles.

## Counter block and tag computation details

For a 96-bit IV, $J_0 = IV \parallel \texttt{00000001}$, where the final 32 bits are the integer 1 in big-endian form. The counter blocks used by GCM's encryption are $J_0+1, J_0+2, \ldots$, where the addition increments the rightmost 32 bits. The tag mask is $E_K(J_0)$, which is also the encryption of the initial counter block. This reuse is safe only because the counter blocks start at $J_0+1$, so the mask value is never used as a keystream block.

When the IV is not 96 bits, $J_0$ is computed by GHASH over the IV and its length. This costs an extra GHASH call per message, so 96-bit nonces are both simpler and faster. Standards and libraries strongly prefer 96 bits.

The GHASH input always ends with a block containing the 64-bit bit length of $A$ followed by the 64-bit bit length of $C$. Encoding bit lengths rather than byte lengths removes ambiguity between fields. Padding zeros are inserted after $A$ and after $C$ so that each aligns to a 16-byte boundary.

## Test vector

NIST SP 800-38D and the GCM specification provide vectors. For an all-zero 128-bit key, an all-zero 96-bit IV, and an empty plaintext with no associated data, the ciphertext is empty and the 128-bit tag is:

```text
58e2fccefa7e3061367f1d57a4e7455a
```

This value was verified with Python's `cryptography` AESGCM implementation and is quoted from the standard. Use the full vector set for conformance testing, including cases with associated data and with non-96-bit IVs.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

result = AESGCM(bytes(16)).encrypt(bytes(12), b"", None)
assert result.hex() == "58e2fccefa7e3061367f1d57a4e7455a"
```

A conforming implementation passes this assertion. Note that an empty associated-data value can be passed as `None` or `b""` in this API.

## IV requirements in practice

NIST SP 800-38D requires that the total number of invocations with a given key not exceed $2^{39}-1$ and gives detailed rules for deterministic and random IV construction. For random 96-bit IVs, the collision probability remains acceptable only while the number of messages is far below $2^{48}$. Systems with very high message volumes should use a deterministic counter-based IV with persistent state, or rekey frequently.

Reusing an IV with the same key is not a minor violation. Because $E_K(J_0)$ is the tag mask, two messages with the same $J_0$ produce tags whose XOR equals the XOR of their GHASH outputs. That equation can be solved for $H$, after which tags can be forged for arbitrary ciphertext and associated data. The authentication key $H=E_K(0)$ is recovered without ever recovering $K$.

This failure mode is why [[AEAD]] interfaces insist on a nonce per encryption and why some libraries refuse to encrypt with a nonce they have seen before. Application code that retries a failed send must use the original nonce only with the original plaintext, or generate a new nonce and re-encrypt from scratch.

## Performance and comparison

GMAC's polynomial evaluation is parallelisable across blocks, unlike the sequential CBC chain of [[CMAC]]. On CPUs with AES-NI and PCLMULQDQ, AES-GCM reaches several gigabytes per second. On devices without those instructions, GCM is much slower and [[Poly1305]] paired with ChaCha20 is usually preferable.

The tag is 128 bits by default in TLS 1.3 and most protocols. SP 800-38D allows truncated tags of 96, 104, 112, 120, or 128 bits. Truncation reduces forgery resistance and must be accounted for in the protocol's security analysis. Do not choose a shorter tag merely to save a few bytes.

GMAC provides no key distribution mechanism and no public verifiability. If many parties must verify a tag without being able to forge one, use a digital signature; see [[MAC-vs-Digital-Signature]].

## References

- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, November 2007. Accessed 2026-11-24.
- [The Galois/Counter Mode of Operation, Version 2.0](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/GCMexample.pdf) — D. McGrew, J. Viega, NIST, 2005. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, August 2018. Accessed 2026-11-24.
- [Python `cryptography` AEAD documentation](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
