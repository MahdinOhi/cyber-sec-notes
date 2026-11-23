---
title: RSA Encryption
aliases:
  - RSAES-OAEP
  - RSA Encryption Scheme
tags:
  - cryptography
  - asymmetric
  - rsa
  - encryption
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Encryption

> [!info]+ Key idea
>
> RSA encryption applies the public exponent to an encoded message block. Secure deployments use RSAES-OAEP, which adds a random seed and structural checks before the modular exponentiation, so ciphertexts are randomised and resist chosen-ciphertext attacks.

## Two layers: primitive and scheme

RFC 8017 carefully separates a primitive from a scheme. The RSA encryption primitive, called RSAEP, is just mathematics:

$$
\text{RSAEP}((n, e), m) = c = m^e \bmod n,
$$

where $m$ is an integer in the range $0 \le m \le n-1$. If $m$ is outside that range, the primitive reports an error. The primitive provides no security by itself; it is a building block.

A scheme wraps the primitive with encoding and decoding steps that provide security. RFC 8017 defines two encryption schemes:

- RSAES-OAEP, based on Optimal Asymmetric Encryption Padding, required for new applications.
- RSAES-PKCS1-v1_5, retained only for compatibility with existing systems.

The distinction matters because many attacks against "RSA encryption" were actually attacks against the older scheme or against implementations that skipped the encoding checks. See [[RSA-Padding]] and [[RSA-OAEP]].

## The encryption flow

The following diagram shows the full encryption path with quoted labels and no semicolons. The corresponding decryption path appears in [[RSA-Decryption]].

```mermaid
flowchart TD
    M["Plaintext bytes M"] --> LEN{"Message length within OAEP limit?"}
    LEN -->|"no"| ERR["Reject with message too long"]
    LEN -->|"yes"| HASH["Compute label hash lHash"]
    SEED["Fresh random seed of hLen octets"] --> DB["Build data block DB"]
    HASH --> DB
    PS["Zero padding string PS"] --> DB
    M --> DB
    DB --> MASK["Apply MGF1 and XOR operations"]
    SEED --> MASK
    MASK --> EM["Encoded message EM"]
    EM --> OS2IP["Convert octet string to integer m with OS2IP"]
    PUB["Recipient public key n and e"] --> RSAEP["c equals m to the power e mod n"]
    OS2IP --> RSAEP
    RSAEP --> I2OSP["Convert c to k octets with I2OSP"]
    I2OSP --> CIPHER["Ciphertext C of length k octets"]
```

The maximum plaintext length for RSAES-OAEP is

$$
mLen \le k - 2\,hLen - 2,
$$

where $k$ is the length of the modulus in octets and $hLen$ is the hash output length in octets. For a 2048-bit modulus, $k = 256$. With SHA-256, $hLen = 32$, giving a limit of $256 - 64 - 2 = 190$ octets. With SHA-512, $hLen = 64$, giving $256 - 128 - 2 = 126$ octets. This is why RSA is used to encrypt keys rather than data.

## The OAEP encoding structure

The encoded message has a precise structure specified in RFC 8017 section 7.1.1. Let $L$ be an optional label, normally the empty string, and $\text{lHash} = H(L)$. Let $PS$ be $k - mLen - 2hLen - 2$ zero octets. The data block is

$$
DB = \text{lHash} \,\|\, PS \,\|\, \texttt{0x01} \,\|\, M.
$$

Then a random seed of $hLen$ octets is generated and the masks are applied:

$$
\text{dbMask} = \text{MGF}(\text{seed},\, k - hLen - 1),
$$
$$
\text{maskedDB} = DB \oplus \text{dbMask},
$$
$$
\text{seedMask} = \text{MGF}(\text{maskedDB},\, hLen),
$$
$$
\text{maskedSeed} = \text{seed} \oplus \text{seedMask}.
$$

Here $\text{MGF}$ is a mask generation function, in practice MGF1 built from the same hash, and $\oplus$ is bitwise exclusive-or. The final encoded message is

$$
EM = \texttt{0x00} \,\|\, \text{maskedSeed} \,\|\, \text{maskedDB}.
$$

The leading zero octet guarantees $EM < 2^{8(k-1)}$ and therefore $m < n$, since $n$ has $k$ octets and its top octet is at least $0x80$ for a properly sized modulus. Without this guarantee, OS2IP could produce a value larger than the modulus and RSAEP would reject it.

The mask functions hide both the message and the seed. An observer of the ciphertext learns nothing about $M$ without inverting the RSA function, and the structure checked on decryption makes malformed ciphertexts detectable. The double-masking construction is what gives OAEP its chosen-ciphertext resistance.

## Converting bytes to integers and back

RFC 8017 defines two conversion primitives.

OS2IP, octet-string-to-integer, interprets an octet string as a big-endian integer:

$$
x = \sum_{i=1}^{xLen} X_i \cdot 256^{\,xLen-i},
$$

where $X_i$ is the $i$-th octet and $X_1$ is the most significant Octet. I2OSP converts a nonnegative integer $x$ into an $xLen$-octet string in base 256, reporting an error if $x \ge 256^{xLen}$. These primitives are needed because exponentiation operates on integers while messages and ciphertexts are byte strings. See [[RSA-Mathematical-Foundations]] and [[PEM-and-DER]] for related conversion issues.

## Worked encryption example with small numbers (INSECURE)

Using the toy key from [[RSA-Key-Generation]], with $n = 3233$, $e = 17$, and a message representative $m = 65$ (this stands in for an encoded block; a real scheme would apply OAEP first):

$$
c = 65^{17} \bmod 3233 = 2790.
$$

Verification with the private exponent $d = 2753$:

$$
2790^{2753} \bmod 3233 = 65.
$$

To see how exponentiation by squaring produces the result, write $17 = 16 + 1$ in binary as $10001_2$. Then

$$
65^2 \bmod 3233 = 992,
$$
$$
65^4 \bmod 3233 = 992^2 \bmod 3233 = 1232,
$$
$$
65^8 \bmod 3233 = 1232^2 \bmod 3233 = 1547,
$$
$$
65^{16} \bmod 3233 = 1547^2 \bmod 3233 = 789.
$$

Since $17 = 16 + 1$, the final ciphertext is

$$
65^{17} \bmod 3233 = 789 \cdot 65 \bmod 3233 = 2790.
$$

Every value in this chain was verified computationally. The method of repeated squaring is explained in full in [[RSA-Modular-Exponentiation]].

Why this example is insecure: the modulus is 12 bits, the message is not padded, and the encryption is deterministic. Anyone can factor 3233 and decrypt. Real encryption requires OAEP and a modulus of at least 2048 bits.

## Library example: RSAES-OAEP

The following example encrypts a short message with OAEP and shows the critical properties: randomised output, correct block size, and rejection of tampered ciphertexts.

```python
import os
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

oaep = padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(),
    label=None,
)

message = b"session key material"
c1 = public_key.encrypt(message, oaep)
c2 = public_key.encrypt(message, oaep)

print("same length:", len(c1) == len(c2))
print("ciphertext octets:", len(c1))
print("randomised:", c1 != c2)

recovered = private_key.decrypt(c1, oaep)
print("round trip:", recovered == message)

tampered = bytearray(c1)
tampered[-1] ^= 1
try:
    private_key.decrypt(bytes(tampered), oaep)
    print("unexpected success")
except ValueError:
    print("tampered ciphertext rejected")
```

Objective: demonstrate OAEP encryption, randomness, block size, and integrity checking.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: the `padding.OAEP` object binds SHA-256 for both the main hash and MGF1; the label is `None`, which corresponds to the empty label in RFC 8017. `public_key.encrypt` performs the full OAEP encoding, OS2IP, RSAEP, and I2OSP pipeline. `private_key.decrypt` reverses it and performs all structure checks.

Expected output: both ciphertexts are 256 octets for a 2048-bit modulus, they differ because the seed is fresh, the round trip succeeds, and a single-bit modification produces a `ValueError` and the message "tampered ciphertext rejected".

Common errors: using a message longer than 190 octets with these parameters, changing the hash or label between encryption and decryption, and catching decryption failures in a way that leaks which check failed. The last mistake is the root cause of Bleichenbacher-style oracles; see [[Bleichenbacher-Attack]].

Security properties: OAEP provides indistinguishability under adaptive chosen-ciphertext attacks when all failures are handled uniformly. Production limitations: the example does not authenticate the sender, does not validate the recipient public key, and encrypts a short message instead of using a KEM for a symmetric key. See [[Key-Encapsulation]].

## Why textbook RSA encryption is unsafe

Applying $c = m^e \bmod n$ directly to a message has four distinct failures.

- Determinism: the same message always produces the same ciphertext, leaking equality of plaintexts.
- Multiplicativity: ciphertexts can be multiplied to produce a valid ciphertext of the product of messages.
- Small-message exposure: if $m^e < n$, no modular reduction occurs and an ordinary $e$-th root recovers $m$.
- No integrity: modifying a ciphertext produces another valid-looking ciphertext with no detection.

OAEP addresses all four: the seed randomises the output, the structure is not multiplicatively preserved in a useful way, the encoded block occupies nearly the whole modulus so $m^e$ always wraps, and decoding checks reject malformed blocks. See [[RSA-Attacks]] for the corresponding attack descriptions.

## Encryption versus key encapsulation

RSA-OAEP can encrypt any message up to the block limit, which makes it a public-key encryption scheme. RSA-KEM instead encapsulates a full-length random value with raw RSA and derives a symmetric key from it. Both are described in the standards literature, and RFC 8017 notes that KEM-based hybrid schemes have tighter security proofs for concrete parameters.

For new systems that need to protect data, the recommended pattern is a KEM or OAEP-based key transport followed by authenticated symmetric encryption. See [[Key-Encapsulation]] and [[Public-Key-Encryption]].

## Summary

RSA encryption applies RSAEP to an integer derived from an encoded message. Secure use requires OAEP, whose random seed and masked structure give randomised ciphertexts and chosen-ciphertext resistance. The message limit is $k - 2hLen - 2$ octets, so RSA is used for keys and small values. The library example shows 256-octet randomised ciphertexts for a 2048-bit key and rejection of tampering. The next note covers the reverse operation and its CRT acceleration.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [OAEP Reconsidered](https://link.springer.com/content/pdf/10.1007/3-540-44647-8_20.pdf) — Victor Shoup, CRYPTO 2001, Springer, 2001. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 8](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Python cryptography documentation: RSA encryption with OAEP](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/rsa/#encryption) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019, reaffirmed 2026. Accessed 2026-11-24.
