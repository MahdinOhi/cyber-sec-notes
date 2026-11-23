---
title: AES GCM Encryption and Decryption
aliases:
  - AES-GCM
  - Galois Counter Mode
tags:
  - cryptography
  - symmetric
  - aead
  - aes
  - gcm
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES GCM Encryption and Decryption

> [!info]+ Key idea
>
> AES-GCM is an authenticated encryption mode. It encrypts data with a counter-style construction and computes a polynomial MAC called GHASH over the ciphertext and optional associated data. A single authentication tag covers both, so any change to the ciphertext or the associated data is detected. NIST Special Publication 800-38D standardises it.

## 1. What GCM provides

[[GCM]], short for Galois Counter Mode, combines confidentiality and integrity in one scheme. This property is called authenticated encryption with associated data, or [[AEAD]]. Three inputs are supplied:

- A secret key, usually 128 or 256 bits.
- A nonce, which must never repeat under the same key. The standard length is 96 bits.
- A plaintext, plus optional associated data that is authenticated but not encrypted.

The output is a ciphertext of the same length as the plaintext and an authentication tag, commonly 16 bytes. The associated data might include packet headers, version numbers, or routing information that must be protected from tampering but must remain visible.

GCM is widely used because it is fast, parallelisable, and standardised. It appears in TLS 1.3, IPsec, SSH variants, and storage systems. [[Authenticated-Encryption]] explains why encryption without authentication is rarely sufficient.

## 2. The two engines inside GCM

GCM combines two independent mechanisms.

- A counter mode variant generates a keystream by encrypting counter blocks with AES. The plaintext is XORed with that keystream.
- GHASH computes a polynomial hash over the associated data and ciphertext using multiplication in $GF(2^{128})$.

The same AES key is used for both. GCM derives a separate hash subkey $H$ by encrypting a block of 128 zero bits:

$$
H = E_K(0^{128})
$$

The tag binds the two engines together: it is the XOR of the GHASH output with the encryption of the initial counter block.

## 3. Galois field arithmetic for GHASH

GHASH works in $GF(2^{128})$. Its elements are 128-bit blocks interpreted as polynomials over $GF(2)$, with bit 0 of the block representing the coefficient of $x^{127}$ and bit 127 representing the constant term. This is a reflected bit order compared with AES's byte-oriented field, and it is a common source of confusion when comparing code.

The reduction polynomial is:

$$
x^{128} + x^7 + x^2 + x + 1
$$

Multiplication of two field elements is polynomial multiplication followed by reduction modulo this polynomial. The operation is linear with respect to XOR, which makes it fast in hardware but also has an important consequence: GHASH is not a collision-resistant hash by itself. Its security comes from the fact that $H$ is secret and from the final XOR with $E_K(J_0)$.

For a sequence of blocks $X_1, X_2, \ldots, X_m$, GHASH is defined recursively with $Y_0 = 0$:

$$
Y_i = (Y_{i-1} \oplus X_i) \cdot H
$$

and the output is $Y_m$. Here multiplication is in $GF(2^{128})$.

> [!important]+ GHASH is a MAC, not a hash function
>
> Do not use GHASH as a general-purpose hash. It has algebraic structure that an attacker could exploit if the hash key were known. In GCM, $H$ is derived from the secret key, and the final masking step hides the result.

## 4. Constructing the initial counter block

The counter block $J_0$ seeds the keystream and the tag mask.

For the standard 96-bit nonce, the construction is simple:

$$
J_0 = \texttt{IV} \;\|\; 0^{31} \|\; 1
$$

That is, the 12-byte nonce is followed by four bytes `00 00 00 01`. For nonces of other lengths, $J_0$ is derived by applying GHASH to the nonce with appropriate length encoding, as specified in Section 5.2.1.2 of NIST SP 800-38D. The 96-bit form is recommended because it is faster and avoids the extra derivation.

Counter blocks are produced by incrementing the last 32 bits of $J_0$ with the `inc32` operation. The upper 96 bits stay fixed. The first encryption counter block is $\texttt{inc32}(J_0)$, not $J_0$ itself. $J_0$ is reserved for masking the tag.

If the counter overflows its 32-bit field, GCM must not be used with that nonce. This limits a single nonce to $2^{32}$ blocks, or about 64 GB of data, and practical guidance recommends much less.

## 5. The encryption process

Given key $K$, nonce $IV$, plaintext $P$, and associated data $A$:

1. Compute $H = E_K(0^{128})$.
2. Compute $J_0$ from the nonce.
3. For each plaintext block $P_i$, compute $C_i = P_i \oplus E_K(\texttt{inc32}^i(J_0))$, where the superscript means applying inc32 $i$ times.
4. Form the GHASH input from the associated data, padded to a 16-byte boundary, the ciphertext, padded to a 16-byte boundary, and a final 16-byte block containing the 64-bit lengths of $A$ and $C$.
5. Compute $S = \texttt{GHASH}(H, \texttt{input})$.
6. Compute the tag $T = \texttt{MSB}_t(S \oplus E_K(J_0))$, where $t$ is the tag length.

The result is the ciphertext concatenated with the tag. Most libraries return them as one byte string.

```mermaid
flowchart TD
    K["Secret key K"] --> H["Derive H by encrypting 16 zero bytes"]
    IV["96-bit nonce"] --> J0["Build J0 as nonce plus 00000001"]
    H --> GH["GHASH over A and C with length block"]
    J0 --> CTR["Counter blocks via inc32"]
    K --> CTR
    CTR --> XOR["XOR counter keystream with plaintext"]
    XOR --> C["Ciphertext blocks"]
    C --> GH
    J0 --> MASK["Encrypt J0 with AES"]
    MASK --> TAG["XOR with GHASH output"]
    GH --> TAG
    TAG --> OUT["Ciphertext plus authentication tag"]
```

The diagram shows why GCM is parallelisable. Each ciphertext block depends only on its own counter block, so multiple blocks can be encrypted simultaneously. GHASH is also a chain of field multiplications that can be pipelined with careful implementation.

### The length block and padding

Associated data and ciphertext are each padded with zeros to a multiple of 16 bytes before GHASH. Padding is not included in the length fields. The final block contains the length of $A$ in bits as a 64-bit big-endian integer, followed by the length of $C$ in bits as another 64-bit integer. Including lengths prevents attacks that exploit ambiguity about where one region ends and the other begins.

### Tag length

NIST SP 800-38D allows several tag lengths, but recommends 128, 120, or 112 bits for new designs. A 16-byte tag is the usual choice. Truncating to 8 bytes doubles the chance of a successful forgery and some protocols restrict it. Python's `AESGCM` always produces a 16-byte tag.

## 6. The decryption process

Decryption reverses the data flow but adds a critical verification step.

1. Compute $H$ and $J_0$ from the key and nonce, exactly as in encryption.
2. Compute the expected tag from the received associated data and ciphertext.
3. Compare the expected tag with the received tag in constant time.
4. If they differ, reject the message and do not release any plaintext.
5. If they match, decrypt the ciphertext by XORing with the counter keystream.

```mermaid
flowchart TD
    IN["Ciphertext plus tag"] --> SPLIT["Split ciphertext from received tag"]
    SPLIT --> GH["Recompute GHASH over A and C"]
    GH --> EXP["Compute expected tag"]
    EXP --> CMP["Constant-time tag comparison"]
    CMP --> BAD["Mismatch: reject and release nothing"]
    CMP --> OK["Match: proceed"]
    OK --> CTR["Regenerate counter keystream"]
    CTR --> P["Recovered plaintext"]
```

The order matters. A decrypt-then-check implementation that returns plaintext before verifying the tag creates an oracle that an attacker can exploit. Always verify first. Libraries such as `cryptography` enforce this ordering and raise an `InvalidTag` exception on failure.

## 7. NIST known-answer tests

The following vectors come from NIST SP 800-38D test case 1 and test case 2. They were verified on 2026-11-24 with Python 3.13.12 and `cryptography` 50.0.0.

Test case 1 has an empty plaintext and empty associated data:

```text
Key:   00000000000000000000000000000000
IV:    000000000000000000000000
AAD:   empty
Plaintext: empty
H:     66e94bd4ef8a2c3b884cfa59ca342b2e
E(K,J0): 58e2fccefa7e3061367f1d57a4e7455a
Ciphertext: empty
Tag:   58e2fccefa7e3061367f1d57a4e7455a
```

Test case 2 uses a single block of zero plaintext with the same key and IV:

```text
Plaintext: 00000000000000000000000000000000
Ciphertext: 0388dace60b6a392f328c2b971b2fe78
Tag:        ab6e47d42cec13bdf53a67b21257bddf
```

Notice that in test case 1, with no plaintext and no AAD, the tag equals $E_K(J_0)$ exactly. That is a direct confirmation of the tag formula.

## 8. Library implementation with the cryptography package

The `AESGCM` class is the recommended interface. It handles key expansion, GHASH, counter management, tag generation, and constant-time verification.

```python
# Requires: pip install cryptography
# This is production-suitable usage when keys and nonces are managed correctly.
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

# A 128-bit key. A 256-bit key is also supported via bit_length=256.
key = AESGCM.generate_key(bit_length=128)

# GCM requires a nonce that never repeats under this key.
# 12 bytes is the recommended length.
nonce = os.urandom(12)

plaintext = b"Payment authorised for account 1234"
associated_data = b"message-version-1"

aesgcm = AESGCM(key)
ciphertext_and_tag = aesgcm.encrypt(nonce, plaintext, associated_data)

# The output is ciphertext followed by a 16-byte tag.
print("ciphertext + tag length:", len(ciphertext_and_tag))
print("ciphertext:", ciphertext_and_tag[:-16].hex())
print("tag:", ciphertext_and_tag[-16:].hex())

# Decryption verifies the tag before returning plaintext.
recovered = aesgcm.decrypt(nonce, ciphertext_and_tag, associated_data)
assert recovered == plaintext

# Tampering with the associated data is detected.
from cryptography.exceptions import InvalidTag

try:
    aesgcm.decrypt(nonce, ciphertext_and_tag, b"message-version-2")
    print("ERROR: tampering was not detected")
except InvalidTag:
    print("Tampering detected as expected")
```

### Explanation of the code

`AESGCM.generate_key` uses a cryptographically secure random source. `os.urandom(12)` generates a 96-bit nonce. For a given key, the same nonce must never be used again, so a random 96-bit nonce is safe for any realistic message count. Deterministic counters are also acceptable if persistence prevents reuse.

`encrypt` returns the ciphertext with the tag appended. There is no need to split them manually for decryption; `decrypt` expects exactly that format. The associated data is authenticated but not included in the output, so the receiver must obtain it by other means.

The final block deliberately supplies the wrong associated data. Because GHASH covers the associated data, the tag check fails and `InvalidTag` is raised. No plaintext is returned. A real application should treat this as a hard error, not fall back to accepting the message.

> [!warning]+ Illustrative output
>
> The printed ciphertext and tag are different on every run because the key and nonce are random. They are not fixed test vectors. Use the NIST vectors in section 7 for verification.

### Verification with the NIST test vector

This second snippet checks the standard test case directly.

```python
# Test-only code: NIST SP 800-38D GCM test case 2.
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = bytes(16)
nonce = bytes(12)
plaintext = bytes(16)
aesgcm = AESGCM(key)
result = aesgcm.encrypt(nonce, plaintext, None)

assert result[:-16].hex() == "0388dace60b6a392f328c2b971b2fe78"
assert result[-16:].hex() == "ab6e47d42cec13bdf53a67b21257bddf"
assert aesgcm.decrypt(nonce, result, None) == plaintext
print("GCM test case 2 verified")
```

Passing `None` as the associated data means no AAD. An empty byte string is also acceptable and produces the same result.

## 9. Nonce reuse and its consequences

Nonce reuse is the single most dangerous mistake in GCM. If the same key and nonce encrypt two different plaintexts, the same counter keystream is used for both. XORing the two ciphertexts cancels the keystream and reveals the XOR of the plaintexts.

Worse, GCM nonce reuse can allow an attacker to recover the authentication subkey $H$ and forge tags for arbitrary messages. The algebraic structure of GHASH makes this practical. This is not a theoretical concern; it is a reason some protocols have moved toward misuse-resistant constructions discussed in [[Misuse-Resistant-Encryption]].

Practical rules:

- Generate a fresh random 96-bit nonce for every encryption under a key.
- If using a counter, persist it durably and never roll back.
- Never derive nonces from plaintext or from publicly predictable values without careful analysis.
- Never reuse a nonce across different messages even if the plaintext is different.

A 96-bit random nonce has a birthday collision probability of about $2^{-32}$ after roughly $2^{48}$ messages, which is negligible for normal systems. See [[Nonces]] and [[Birthday-Bound]].

## 10. Associated data guidance

Associated data should include everything that an attacker might change and that the receiver relies on: protocol version, message type, sequence number, addresses, and length fields that are outside the ciphertext. If a value is not authenticated, an attacker can modify it without detection.

If the AAD itself must be secret, put it in the plaintext instead. If it must be visible but protected from tampering, AAD is the right place.

Both sender and receiver must construct the AAD identically. Differences in encoding, byte order, or field order will cause a tag mismatch. This is a common source of interoperability bugs.

## 11. Nonces that are not 96 bits

The concise formula $J_0 = \texttt{IV} \,\|\, 0^{31} \| 1$ works only when the IV is exactly 96 bits. For other lengths, NIST SP 800-38D Section 5.2.1.2 defines a derivation based on GHASH: the IV is padded with zeros to a multiple of 128 bits, then two 64-bit fields are appended, one of zeros and one containing the IV length in bits. GHASH under the subkey $H$ is applied to that sequence, and the result is $J_0$.

This extra derivation costs an additional hash pass, which is why 96-bit nonces are recommended. The Python `cryptography` library allows other lengths, but the caller must understand the cost and ensure uniqueness. Mixing nonce lengths under one key is a recipe for confusion, so choose one length and keep it fixed for the life of the key.

## 12. Tag strength and GHASH algebra

GHASH is a polynomial evaluation authentication code. If the padded input blocks are $X_1, \ldots, X_m$, the hash value can be written as:

$$
S = X_1 H^m \oplus X_2 H^{m-1} \oplus \cdots \oplus X_m H
$$

An attacker who does not know $H$ cannot easily choose a modified message that produces the same $S$. The final XOR with $E_K(J_0)$ hides $S$ completely, which matters because GHASH on its own is linear.

For a tag of $t$ bits, the probability that a random forged message passes verification is about $2^{-t}$. A 128-bit tag therefore gives a forgery probability around $2^{-128}$, which is negligible. A 32-bit tag would be trivially forgeable, which is why the standard sets minimum lengths for different uses. Some protocols use 96-bit or 64-bit tags for bandwidth reasons, but that is a deliberate trade-off that must be analysed in context.

The security of GHASH also depends on nonce uniqueness. With two messages encrypted under the same nonce, the two tag equations share the same mask $E_K(J_0)$. XORing them cancels the mask and leaves an equation in $H$ that can be solved, after which the attacker can forge tags. This is why nonce reuse in GCM is worse than in a plain stream cipher: it compromises both confidentiality and integrity.

Modern x86 processors provide a carry-less multiplication instruction, often called PCLMULQDQ, which implements the $GF(2^{128})$ multiplication directly. This is one reason GCM is extremely fast in hardware-accelerated environments. Software implementations without that instruction are slower but still competitive because the operations are simple.

## 13. Common errors

- Reusing a nonce under the same key.
- Using a nonce that is not 12 bytes without understanding the alternative J0 derivation.
- Verifying the tag after releasing plaintext.
- Using a short tag for a high-value application.
- Omitting important header fields from the associated data.
- Confusing the ciphertext-plus-tag format with a separate tag returned by the library.
- Assuming GCM hides message length. It does not; the ciphertext has the same length as the plaintext.

## 14. Summary

AES-GCM encrypts with a counter construction derived from $J_0$ and authenticates with GHASH over $GF(2^{128})$. For a 96-bit nonce, $J_0$ is the nonce followed by `00 00 00 01`. The tag is $\texttt{GHASH}(H, A, C)$ XORed with $E_K(J_0)$. Decryption must verify the tag before returning plaintext. The Python `cryptography` library implements all of this safely through `AESGCM`, provided the caller guarantees nonce uniqueness.

## References

- Dworkin, Morris. NIST Special Publication 800-38D: Recommendation for Block Cipher Modes of Operation, Galois Counter Mode and GMAC. November 2007. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf. Accessed 2026-11-24.
- McGrew, David and Viega, John. The Galois/Counter Mode of Operation, GCM. 2004. https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/gcm.pdf. Accessed 2026-11-24.
- Rescorla, Eric. RFC 8446: The Transport Layer Security Protocol Version 1.3. IETF, August 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Harkins, Dan and Carrel, David. RFC 5116: An Interface and Algorithms for Authenticated Encryption. IETF, January 2008. https://www.rfc-editor.org/rfc/rfc5116. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation, AESGCM. Current. https://cryptography.io/en/latest/hazmat/primitives/aead/. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
