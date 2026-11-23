---
title: AES CBC with Authentication
aliases:
  - AES-CBC-HMAC
  - Encrypt then MAC with CBC
tags:
  - cryptography
  - symmetric
  - cbc
  - mac
  - aes
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES CBC with Authentication

> [!info]+ Key idea
>
> AES-CBC provides confidentiality but no integrity. An attacker who changes ciphertext bytes can predictably change plaintext bytes, and a receiver that reveals padding errors can be turned into a decryption oracle. The standard fix is to pair CBC with a MAC over the IV and ciphertext, using separate keys and verifying the tag before decrypting. [[AES-GCM-Encryption-and-Decryption]] is usually the simpler modern choice.

## 1. What CBC does and what it does not do

Cipher Block Chaining, or [[CBC]], encrypts each plaintext block by first XORing it with the previous ciphertext block, then applying the block cipher. The first block is XORed with a random initialisation vector, or [[Initialization-Vectors]], that is transmitted with the ciphertext. Because plaintext is XORed with the previous ciphertext, identical plaintext blocks produce different ciphertext blocks, which fixes the pattern leakage of [[ECB]].

Since AES works on 16-byte blocks, a message that is not a multiple of 16 bytes needs padding. [[Padding-Schemes]] describes PKCS#7 padding, which appends between 1 and 16 bytes, each equal to the number of bytes added.

What CBC guarantees is confidentiality against a passive observer who cannot modify messages. It does not guarantee that the ciphertext was produced by the legitimate sender, and it does not detect changes. In cryptographic terms, CBC is a confidentiality-only mode.

> [!warning]+ Encryption is not authentication
>
> A ciphertext being decryptable does not mean it is authentic. Many attacks work by making carefully chosen changes to ciphertext and observing what the receiver does. Without a MAC, the receiver has no way to tell legitimate ciphertext from modified ciphertext.

## 2. Why CBC alone is malleable

Consider a CBC-encrypted message with blocks $C_1, C_2, \ldots$ and plaintext blocks $P_i$. Decryption computes:

$$
P_i = D_K(C_i) \oplus C_{i-1}
$$

with $C_0$ defined as the IV. Now suppose an attacker flips a bit in $C_1$. The block decryption $D_K(C_1)$ changes in an unpredictable way, so $P_1$ becomes garbage. But $C_1$ is also used as the XOR input for $P_2$, so the same flipped bit appears in exactly the same position of $P_2$. The attacker can therefore make a predictable, targeted change to the second plaintext block and later blocks, at the cost of corrupting the first.

This is called malleability. If a protocol has known structure, the attacker can change a recipient account number, an amount, or a status flag without knowing the key. [[Chosen-Ciphertext-Attacks]] covers the broader attack model.

### The padding oracle attack

A more powerful attack arises when the receiver responds differently depending on whether the decrypted plaintext has valid padding. A server might return "bad padding" for one malformed message and "decryption error" for another. That difference is enough for an attacker to recover the plaintext one byte at a time by submitting modified ciphertexts and observing the response.

This is the padding oracle attack introduced by Serge Vaudenay in 2002. It does not break AES. It breaks the protocol mistake of treating padding validity as a public signal. The attack was demonstrated in practice against TLS and against web frameworks such as ASP.NET in the POODLE and Lucky Thirteen era. See [[Padding-Oracle-Vulnerabilities]] and [[Timing-Safe-Comparison-Failures]].

The root problem in both attacks is the same: the receiver acts on unauthenticated data. The fix is to authenticate before acting.

## 3. The encrypt-then-MAC construction

The recommended way to add integrity to CBC is encrypt-then-MAC (EtM).

1. Generate a random IV.
2. Pad and encrypt the plaintext with AES-CBC under an encryption key $K_E$.
3. Compute a MAC over the IV concatenated with the ciphertext, under a separate MAC key $K_M$.
4. Transmit IV, ciphertext, and tag.

The receiver does the reverse:

1. Recompute the MAC over the received IV and ciphertext.
2. Compare it with the received tag in constant time.
3. Only if it matches, decrypt and unpad.

The order is essential. Verifying first means an attacker who modifies ciphertext never reaches the padding check, so no padding oracle exists.

```mermaid
flowchart TD
    P["Plaintext"] --> PAD["Apply PKCS#7 padding"]
    PAD --> CBC["AES-CBC with random IV and encryption key"]
    CBC --> C["Ciphertext"]
    IV["Random IV"] --> CBC
    IV --> CAT["Concatenate IV and ciphertext"]
    C --> CAT
    CAT --> HMAC["HMAC-SHA256 with separate MAC key"]
    HMAC --> T["Authentication tag"]
    C --> OUT["Transmitted IV plus ciphertext plus tag"]
    T --> OUT
    IV --> OUT
```

The MAC must cover the IV. If it does not, an attacker can change the IV and flip chosen bits in the first plaintext block without invalidating the tag. The MAC must also cover the ciphertext, because that is where changes to the data occur.

### Why separate keys

Using the same key for encryption and MAC is risky. The two algorithms may interact in unexpected ways, and a weakness in one could expose the other. The general principle is called key separation and is covered in key-management practice. In practice, derive two independent keys from a master secret with a key derivation function such as HKDF, described in [[HKDF]], or simply generate two random keys.

For AES-CBC with HMAC-SHA256, a common choice is a 16 or 32-byte AES key and a 32-byte HMAC key.

### Why HMAC

[[HMAC]] is a message authentication code built from a hash function. HMAC-SHA256 is widely supported, well analysed, and fast. [[CMAC]] is another option that uses AES itself, and NIST SP 800-38B standardises it. Either is acceptable; HMAC is simpler to wire up with common libraries.

## 4. Library implementation with the cryptography package

This example implements encrypt-then-MAC with AES-CBC and HMAC-SHA256. It was executed successfully on 2026-11-24 with Python 3.13.12 and `cryptography` 50.0.0.

```python
# Requires: pip install cryptography
# Separate keys for encryption and authentication.
import os
from cryptography.hazmat.primitives import hashes, hmac, padding
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.exceptions import InvalidSignature


def encrypt_then_mac(key_enc, key_mac, plaintext):
    iv = os.urandom(16)

    padder = padding.PKCS7(128).padder()
    padded = padder.update(plaintext) + padder.finalize()

    encryptor = Cipher(algorithms.AES(key_enc), modes.CBC(iv)).encryptor()
    ciphertext = encryptor.update(padded) + encryptor.finalize()

    mac = hmac.HMAC(key_mac, hashes.SHA256())
    mac.update(iv + ciphertext)
    tag = mac.finalize()

    return iv + ciphertext + tag


def verify_then_decrypt(key_enc, key_mac, message):
    iv = message[:16]
    tag = message[-32:]
    ciphertext = message[16:-32]

    mac = hmac.HMAC(key_mac, hashes.SHA256())
    mac.update(iv + ciphertext)
    mac.verify(tag)                 # constant-time check, raises on failure

    decryptor = Cipher(algorithms.AES(key_enc), modes.CBC(iv)).decryptor()
    padded = decryptor.update(ciphertext) + decryptor.finalize()

    unpadder = padding.PKCS7(128).unpadder()
    return unpadder.update(padded) + unpadder.finalize()


key_enc = os.urandom(32)   # AES-256
key_mac = os.urandom(32)   # HMAC-SHA256 key
message = b"Transfer approved for account 1234"

blob = encrypt_then_mac(key_enc, key_mac, message)
print("blob length:", len(blob))
assert verify_then_decrypt(key_enc, key_mac, blob) == message

# Tampering with the ciphertext is rejected before any decryption.
tampered = bytearray(blob)
tampered[20] ^= 1
try:
    verify_then_decrypt(key_enc, key_mac, bytes(tampered))
    print("ERROR: tampering was not detected")
except InvalidSignature:
    print("Tampering detected as expected")
```

### Explanation of the code

`encrypt_then_mac` starts with a fresh 16-byte IV from `os.urandom`. PKCS#7 padding with a block size of 128 bits ensures the plaintext is a multiple of 16 bytes. The `Cipher` object combines AES with CBC mode, and the encryptor is stateful: `update` processes the whole padded plaintext, and `finalize` completes the operation.

The HMAC is computed over `iv + ciphertext`. This is the critical detail; authenticating only the ciphertext would leave the IV unprotected. The returned blob concatenates all three components in a fixed order.

`verify_then_decrypt` splits the blob using the known sizes: 16 bytes for the IV and 32 bytes for a SHA-256 HMAC tag. It recomputes the MAC and calls `mac.verify(tag)`, which performs a constant-time comparison and raises `InvalidSignature` on mismatch. Only after that does it decrypt and unpad.

The tampering test flips one ciphertext bit. The MAC no longer matches, and the exception is raised before any padding check occurs. This is what prevents the padding oracle.

> [!note]+ Illustrative values
>
> The key, IV, and output blob are random on each run, so they are not fixed test vectors. The structural checks in the code are reproducible.

## 5. Why verify before decrypt

It is tempting to decrypt first and then check the MAC, but this is a serious mistake. Decryption and unpadding are exactly the operations that leak information through error messages, timing differences, and exceptions. An attacker who can distinguish "bad padding" from "bad MAC" has the oracle needed for the Vaudenay attack.

Verify first gives a strong guarantee: if the tag is wrong, no code path depends on the secret plaintext at all. [[Timing-Safe-Comparison-Failures]] explains why the comparison itself must not short-circuit on the first differing byte. The `mac.verify` method in `cryptography` handles this correctly; do not replace it with a plain `==` on tag bytes.

## 6. Other composition orders

Cryptographers have studied three ways to combine encryption and MAC.

- Encrypt-then-MAC, used above, authenticates the ciphertext. It is generally preferred and is the construction used here.
- MAC-then-encrypt authenticates the plaintext and then encrypts both. TLS before 1.3 used variants of this approach, and several padding oracle attacks exploited it.
- Encrypt-and-MAC computes both from the plaintext and sends both. It can leak information if the MAC is not properly keyed and independent.

The choice of composition is part of the security proof of an AEAD scheme. Do not invent a new one.

## 7. Comparing AES-CBC with HMAC and AES-GCM

| Property | AES-CBC with HMAC | AES-GCM |
|---|---|---|
| Confidentiality | Yes | Yes |
| Integrity | Yes, from HMAC | Yes, from GHASH |
| Padding required | Yes | No |
| Parallelisable encryption | No, CBC is sequential | Yes |
| Parallelisable authentication | HMAC is sequential | GHASH can be pipelined |
| Separate keys needed | Yes, encryption and MAC | Single key |
| Nonce reuse consequence | Keystream reuse and MAC issues | Catastrophic forgery |
| Typical tag size | 32 bytes with SHA-256 | 16 bytes |
| Library support | Manual composition | Single `AESGCM` interface |

For new designs, GCM is usually preferred because it is faster, needs no padding, and is available as a single reviewed primitive. CBC with HMAC remains important for legacy protocols and for environments where GCM is unavailable. If you must use CBC, authenticate it properly.

## 8. How the padding oracle works, step by step

Assume a server decrypts a CBC message and reveals whether the PKCS#7 padding is valid, perhaps through a different error message or a timing difference. The attacker targets the last plaintext block $P_n$.

1. The attacker modifies the final byte of the previous ciphertext block $C_{n-1}$. Because $P_n = D_K(C_n) \oplus C_{n-1}$, this changes exactly one byte of $P_n$, and the change is known.
2. The attacker tries all 256 values of that byte. For one value, the final plaintext byte becomes 0x01, which is valid one-byte padding. The server responds differently.
3. From that value, the attacker computes the original final plaintext byte. With knowledge of one padding byte, the attacker fixes that byte and repeats the process on the second-to-last position, now looking for valid two-byte padding 0x02 0x02.
4. Continuing backwards recovers the whole block. Roughly 256 queries per byte are needed, so a 16-byte block costs about 4096 queries.

The attack does not need the key and does not break AES. It exploits the receiver's willingness to act on unauthenticated data. Authenticating the ciphertext first removes the oracle entirely, because every tampered message fails the tag check before padding is examined. [[Padding-Oracle-Vulnerabilities]] analyses the family of attacks.

Historical examples include POODLE against SSL 3.0, which used weak padding verification, and Lucky Thirteen against TLS, which exploited tiny timing differences in padding checks. Both are consequences of the same design mistake. [[POODLE]] and [[Lucky-Thirteen]] document them.

## 9. IV requirements in CBC

The IV must be unpredictable to an attacker at the time the plaintext is encrypted. If an attacker can guess the IV, they can submit chosen plaintext and check whether their guess produces a desired ciphertext, turning encryption into an oracle. TLS 1.0 famously derived part of its IV from the previous ciphertext block, which was predictable; [[BEAST]] exploited this.

The IV does not need to be secret. It is normally transmitted in cleartext alongside the ciphertext. It does need to be random and unique for each message under the same key. If the same IV and key encrypt two messages with the same first block, the first ciphertext blocks will be identical, revealing equality of plaintexts.

HMAC must cover the IV, as noted in section 3. An attacker who can change the IV can flip chosen bits in the first plaintext block: $P_1 = D_K(C_1) \oplus \texttt{IV}$, so changing IV byte $i$ by $\delta$ changes $P_1$ byte $i$ by $\delta$. If the IV is outside the MAC, this modification goes undetected.

## 10. Common errors

- Using CBC without any MAC.
- Authenticating only the ciphertext and forgetting the IV.
- Using the same key for AES and HMAC.
- Decrypting or unpadding before verifying the tag.
- Comparing tags with `==` instead of a constant-time verify.
- Reusing an IV with CBC. The IV must be unpredictable and fresh for each message.
- Revealing detailed padding or decryption errors to the sender.
- Truncating the HMAC tag without analysing the forgery probability.

## 11. Summary

CBC is malleable: flipping bits in one ciphertext block predictably changes the next plaintext block, and padding-error behaviour can be exploited as an oracle. The fix is encrypt-then-MAC with a random IV, a MAC over IV and ciphertext, separate keys, and constant-time verification before decryption. The Python `cryptography` library supports this composition directly, but modern designs should generally choose an AEAD mode such as AES-GCM.

## References

- National Institute of Standards and Technology. SP 800-38A: Recommendation for Block Cipher Modes of Operation, Cipher Block Chaining Mode. December 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-38B: Recommendation for Block Cipher Modes of Operation, The CMAC Mode for Authentication. May 2005. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38b.pdf. Accessed 2026-11-24.
- Krawczyk, Hugo, Bellare, Mihir, and Canetti, Ran. RFC 2104: HMAC, Keyed-Hashing for Message Authentication. IETF, February 1997. https://www.rfc-editor.org/rfc/rfc2104. Accessed 2026-11-24.
- Vaudenay, Serge. Security Flaws Induced by CBC Padding, Applications to SSL, IPSEC, WTLS. EUROCRYPT 2002. https://www.iacr.org/archive/eurocrypt2002/23320265/23320265.pdf. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation, symmetric encryption and HMAC. Current. https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/ and https://cryptography.io/en/latest/hazmat/primitives/mac/hmac/. Accessed 2026-11-24.
- Bellare, Mihir and Namprempre, Chanathip. Authenticated Encryption, Relations among Notions and Analysis of the Generic Composition Paradigm. ASIACRYPT 2000. Accessed 2026-11-24.
