---
title: RSA Decryption
aliases:
  - RSADP
  - RSA Decryption Primitive
tags:
  - cryptography
  - asymmetric
  - rsa
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Decryption

> [!info]+ Key idea
>
> RSA decryption recovers a message representative with $m = c^d \bmod n$, usually accelerated with the Chinese Remainder Theorem, and then reverses the padding checks. Correct decryption requires constant-time behaviour and uniform error handling as much as correct arithmetic.

## The decryption primitive

RFC 8017 defines the RSA decryption primitive RSADP. Its input is a private key, either as the pair $(n, d)$ or as the CRT quintuple $(p, q, d_P, d_Q, q_{Inv})$, and a ciphertext representative $c$ with $0 \le c \le n-1$. Its output is the message representative

$$
m = c^d \bmod n.
$$

If $c$ is outside the valid range, the primitive reports "ciphertext representative out of range". The primitive is the mathematical inverse of RSAEP and provides no security on its own. The security comes from the scheme built around it, which decodes the recovered block and checks its structure.

When the CRT form of the key is used, RFC 8017 specifies the following computation:

$$
m_1 = c^{d_P} \bmod p, \qquad m_2 = c^{d_Q} \bmod q,
$$
$$
h = (m_1 - m_2)\, q_{Inv} \bmod p,
$$
$$
m = m_2 + q\, h.
$$

The parameters satisfy $d_P = d \bmod (p-1)$, $d_Q = d \bmod (q-1)$, and $q \cdot q_{Inv} \equiv 1 \pmod p$. The recombination reconstructs the unique value modulo $n$ with the given residues. See [[RSA-Key-Generation]] and [[Chinese-Remainder-Theorem]].

## The decryption flow

The diagram shows the complete path from ciphertext bytes to recovered message, with quoted labels and no semicolons.

```mermaid
flowchart TD
    CIPHER["Ciphertext C of k octets"] --> LEN{"Ciphertext length equals k?"}
    LEN -->|"no"| ERR["Return generic decryption error"]
    LEN -->|"yes"| OS2IP["Convert C to integer c with OS2IP"]
    OS2IP --> RANGE{"c less than n?"}
    RANGE -->|"no"| ERR
    RANGE -->|"yes"| M1["m1 equals c to the power dP mod p"]
    RANGE -->|"yes"| M2["m2 equals c to the power dQ mod q"]
    M1 --> H["h equals m1 minus m2 times qInv mod p"]
    M2 --> H
    H --> RECOMB["m equals m2 plus q times h"]
    RECOMB --> I2OSP["Convert m to k octets with I2OSP"]
    I2OSP --> UNMASK["Reverse OAEP masking with MGF1"]
    UNMASK --> CHECKS{"Leading zero, lHash and PS valid?"}
    CHECKS -->|"no"| ERR
    CHECKS -->|"yes"| MSG["Recovered plaintext M"]
```

Every failure path leads to the same generic error. This is a deliberate design choice with security consequences discussed below.

## Step by step: RSAES-OAEP decryption

RFC 8017 section 7.1.2 defines the full operation.

1. Length checking. If the label is too long, the ciphertext is not exactly $k$ octets, or $k < 2hLen + 2$, the operation reports a generic decryption error.
2. RSA decryption. Convert the ciphertext with OS2IP, apply RSADP, and reject if the ciphertext representative was out of range. Convert the result back to a $k$-octet encoded message with I2OSP.
3. EME-OAEP decoding. Compute $\text{lHash} = H(L)$. Split the encoded message into the leading zero octet, $\text{maskedSeed}$, and $\text{maskedDB}$. Recover the seed with

$$
\text{seedMask} = \text{MGF}(\text{maskedDB},\, hLen), \qquad \text{seed} = \text{maskedSeed} \oplus \text{seedMask},
$$

then recover the data block with

$$
\text{dbMask} = \text{MGF}(\text{seed},\, k - hLen - 1), \qquad DB = \text{maskedDB} \oplus \text{dbMask}.
$$

4. Structural checks. Verify that the leading octet is zero, that the first $hLen$ octets of $DB$ equal $\text{lHash}$, and that after the hash there is a string of zero octets followed by the single octet `0x01`. Reject otherwise.
5. Output the message $M$ that follows the `0x01` octet.

The checks in step 4 are what detect modified ciphertexts. Because an attacker cannot manipulate the masked block without knowing the seed, a changed ciphertext almost certainly produces a structure that fails validation.

> [!important]+ One error message for all failures
>
> RFC 8017 specifies that all decoding failures produce the same "decryption error". Implementations that reveal whether the failure was in the leading octet, the label hash, or the padding string create an oracle. The Bleichenbacher attack against PKCS #1 v1.5 and the ROBOT attack against real deployments exploited exactly this kind of leakage. See [[Bleichenbacher-Attack]] and [[ROBOT-Attack]].

## Worked decryption example with small numbers (INSECURE)

Using the toy key $n = 3233$, $d = 2753$, and the ciphertext $c = 2790$ from [[RSA-Encryption]]:

$$
m = 2790^{2753} \bmod 3233 = 65.
$$

CRT decryption with $p = 61$, $q = 53$, $d_P = 53$, $d_Q = 49$, and $q_{Inv} = 38$ gives the same result:

$$
m_1 = 2790^{53} \bmod 61 = 4,
$$
$$
m_2 = 2790^{49} \bmod 53 = 12,
$$
$$
h = (4 - 12) \cdot 38 \bmod 61 = (-8 \cdot 38) \bmod 61 = 1,
$$
$$
m = 12 + 53 \cdot 1 = 65.
$$

Check the value of $h$: $-8 \cdot 38 = -304$, and $-304 + 5 \cdot 61 = 1$, so $h = 1$. All these values were verified computationally.

Why this example is insecure: the modulus is tiny, no padding is used, and there is no structure to check. A real decryption operation must perform all OAEP decoding checks and must do so without leaking which check failed.

## Library example: OAEP decryption and uniform errors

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

def decrypt_uniformly(ciphertext):
    try:
        return private_key.decrypt(ciphertext, oaep)
    except ValueError:
        return None

plain = b"short demonstration"
ciphertext = public_key.encrypt(plain, oaep)
print("successful decrypt:", decrypt_uniformly(ciphertext) == plain)

for position in (0, 17, len(ciphertext) - 1):
    bad = bytearray(ciphertext)
    bad[position] ^= 1
    print("modified octet", position, "rejected:", decrypt_uniformly(bytes(bad)) is None)
```

Objective: show that decryption succeeds for a valid ciphertext and that any modification is rejected through a single uniform failure path.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: the wrapper `decrypt_uniformly` converts the library's `ValueError` into a single `None` result, so callers cannot distinguish failure locations. Modifying an octet at the start, in the middle, and at the end produces different kinds of malformed blocks but the same external result.

Expected output: the first line reports a successful decrypt, and each modified ciphertext is reported as rejected.

Common errors: catching only some exception types, logging detailed internal error codes, and modifying the ciphertext in place without keeping a copy of the original. In a production service, decryption failures should be logged for diagnostics but reported to the caller as one generic failure.

Security properties: uniform failure reporting removes the most obvious oracle. Production limitations: true constant-time behaviour also depends on the library implementation and on not branching differently in surrounding code. The example does not authenticate the sender and does not validate the key.

## Side-channel considerations

Even when error messages are uniform, decryption can leak information through timing and behaviour.

- Error-based leakage: returning different errors or different HTTP status codes for malformed blocks is the classic oracle and is the most dangerous mistake.
- Timing leakage: if the code returns early when the leading octet is wrong, an attacker can measure the response time and learn whether that check passed. RFC 8017 and hardened libraries decode the entire block before reporting failure.
- CRT fault attacks: if an attacker can induce a fault during one of the two CRT exponentiations, the resulting incorrect signature or plaintext can reveal the factors. The standard defence is to verify the result by re-encrypting it or by checking it modulo the small primes. See [[Fault-Injection]].
- Bleichenbacher-style oracles in TLS: historical TLS implementations leaked whether PKCS #1 v1.5 padding was valid, enabling decryption of chosen ciphertexts over many queries. See [[ROBOT-Attack]].

Libraries such as OpenSSL and `cryptography` implement hardened decoding paths. The main responsibility of an application is to avoid adding its own leakage around them. See [[RSA-Implementation-Mistakes]].

## Decryption in hybrid systems

In a hybrid system, RSA decryption recovers a wrapped session key or an encapsulated secret. The recovered value is then fed into a KDF and used with an AEAD cipher. If the AEAD authentication fails, the session is rejected. This two-layer design means that a failure in one layer does not silently produce wrong plaintext.

The RSA layer should still use OAEP or a standard KEM; using raw RSA because "the AEAD will catch errors" is not safe, because an oracle can exist at the RSA layer regardless of the later check. See [[Key-Encapsulation]] and [[Authenticated-Encryption]].

## Common mistakes

- Using the private exponent only and discarding CRT parameters, making decryption much slower.
- Reporting different errors for different padding checks.
- Returning early from decoding before all checks are complete.
- Accepting ciphertexts of variable length instead of requiring exactly $k$ octets.
- Decrypting with a key whose public half does not match, without validating the pair.
- Using PKCS #1 v1.5 encryption for new systems.

## Summary

RSA decryption applies $m = c^d \bmod n$ or the faster CRT procedure, then reverses OAEP masking and checks the encoded structure. All failures must produce the same error to avoid an oracle, and decoding should run in a way that does not reveal which check failed. The toy example confirms the arithmetic; the library example shows uniform error handling in practice. The next note explains the fast exponentiation algorithms that make these operations practical at real key sizes.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1](https://link.springer.com/content/pdf/10.1007/BFb0055716.pdf) — Daniel Bleichenbacher, CRYPTO 1998, Springer, 1998. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 14](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Python cryptography documentation: RSA decryption](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/rsa/#decryption) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019, reaffirmed 2026. Accessed 2026-11-24.
