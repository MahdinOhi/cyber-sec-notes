---
title: Nonce Reuse in Symmetric Encryption
aliases:
  - Nonce Reuse
  - Two-Time Pad
  - IV Reuse
tags:
  - cryptography
  - symmetric
  - attack
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Nonce Reuse in Symmetric Encryption

> [!info]+ Key idea
>
> In CTR-based AEAD modes, reusing a nonce under the same key repeats the keystream and can expose the GHASH key, enabling forgery. In other modes the damage differs, but no symmetric mode benefits from nonce reuse.

## Introduction

A nonce is a number used once. In symmetric encryption it is a public value that makes each encryption invocation different even when the key stays the same. It is not a secret, and it is not necessarily random; the only universal rule is uniqueness for a given key. [[Nonces]] in Module 1 introduces the general idea, and [[Key-and-Nonce-Generation]] explains how to produce nonces safely. This note focuses on what breaks when uniqueness fails.

The consequences are not uniform. AES-GCM fails catastrophically. CTR fails catastrophically for confidentiality. CBC fails more mildly but still leaks information. XTS leaks equality at matching block positions. Understanding the differences helps explain why modern designs concentrate on AEAD and misuse resistance.

## The common mechanism: keystream reuse

CTR, GCM, CCM, ChaCha20-Poly1305, and OFB all generate a keystream and XOR it with plaintext. If the same key and nonce produce the same keystream for two messages, then:

$$C^{(1)}_i \oplus C^{(2)}_i = (P^{(1)}_i \oplus O_i) \oplus (P^{(2)}_i \oplus O_i) = P^{(1)}_i \oplus P^{(2)}_i$$

The keystream cancels exactly. An attacker who knows one plaintext recovers the other. Even without known plaintext, natural language and file formats are redundant enough that the XOR of two messages can be separated with statistical methods or crib dragging.

This is the two-time pad. A one-time pad is perfectly secure only when the key stream is never reused; symmetric ciphers that emulate a one-time pad inherit that constraint.

## Consequences by scheme

### AES-GCM

GCM has two independent failures under nonce reuse.

Confidentiality: the CTR keystream repeats, so the XOR of the two plaintexts is exposed.

Integrity: the GHASH subkey $H = E_K(0^{128})$ and the tag mask $E_K(J_0)$ can be recovered from two distinct ciphertext-tag pairs under the same nonce. For one-block messages with empty AAD, the algebra is:

$$H = (T_1 \oplus T_2) \cdot (C_1 \oplus C_2)^{-1}$$

$$E_K(J_0) = T_1 \oplus C_1 \cdot H$$

With $H$ and $E_K(J_0)$ known, an attacker computes a valid tag for any chosen ciphertext. Forgery becomes certain rather than probabilistic. RFC 5116 section 5.1.1 states this explicitly: nonce reuse undermines confidentiality and undermines all authenticity and integrity protection provided by that key. See [[GCM]] for the full derivation.

### ChaCha20-Poly1305

The same nonce produces the same ChaCha20 keystream and the same one-time Poly1305 key. RFC 8439 section 4 states the consequences: the XOR of the plaintexts is revealed, and because the one-time authenticator key repeats, the integrity guarantee is destroyed. An attacker can derive information about the Poly1305 key from two tags and forge messages. See [[ChaCha20-Poly1305-Implementation]].

### CTR and OFB

Pure confidentiality failure through keystream reuse. There is no tag to forge, but the two-time-pad leak is complete. [[CTR]] contains a local Python demonstration of the XOR cancellation.

### CBC

CBC does not use a keystream. With a repeated or predictable IV, two messages whose first plaintext blocks are equal produce equal first ciphertext blocks, revealing equality and common prefixes. NIST SP 800-38A requires an unpredictable IV for CBC precisely to prevent chosen-plaintext distinction attacks. The damage is smaller than GCM's but still violates semantic security.

### CFB

CFB uses the previous ciphertext as feedback, so the first block depends on the IV. A repeated IV leaks equality of first blocks in the same way as CBC. Later blocks usually differ because the ciphertext feedback differs.

### CCM

RFC 5116 section 5.3.1 states that nonce reuse reveals the XOR of the two plaintexts. CCM uses CBC-MAC rather than a polynomial hash, so the direct GHASH-style key recovery of GCM does not apply, but the security of the affected messages is still lost.

### XTS

XTS uses a tweak derived from the storage address, not a nonce in the usual sense. Reusing the same tweak at the same block position with different plaintext leaks equality of those plaintext blocks. The `cryptography` documentation notes that tweak reuse is less catastrophic than CTR nonce reuse, but it should still be avoided.

## Why random nonces have limits

If nonces are chosen uniformly at random from an $r$-bit space, the probability of at least one collision among $q$ messages is approximately:

$$P_{\text{collision}} \approx 1 - e^{-q(q-1)/2^{r+1}} \approx \frac{q^2}{2^{r+1}}$$

For a 96-bit nonce, a 50 percent collision probability occurs around $2^{48}$ messages. Many protocols adopt a much smaller operational bound, such as $2^{32}$ messages per key, so the probability stays negligible and the security proof remains valid. For a 64-bit nonce, the same 50 percent point arrives near $2^{32}$ messages, which is uncomfortably small for a busy server.

The practical rule is: use 96-bit or larger random nonces and enforce a per-key message count, or use a deterministic construction that makes collisions impossible until the counter space is exhausted.

## Safe nonce strategies

RFC 5116 section 3.2 recommends a 12-byte nonce made of a fixed field followed by a 4-byte counter:

| Field | Size | Purpose |
|---|---|---|
| Fixed | 8 bytes | Identifies the encryption device or key context |
| Counter | 4 bytes | Increments once per message |

Each device sharing a key receives a distinct fixed field. The counter starts at zero or one and increments. Because a key may persist across reboots, RFC 5116 recommends checkpointing the counter in non-volatile memory, possibly storing values several steps ahead so a crash cannot roll back the state.

Other good practices:

- Derive a fresh key for each device or session instead of sharing one key across many encryptors. This turns a nonce-coordination problem into a key-management problem, which is often easier with a KDF ([[Key-and-Nonce-Generation]]).
- Never derive the nonce from the plaintext in a nonce-based scheme such as GCM; use a misuse-resistant scheme if deterministic encryption is the goal.
- Treat virtual machine snapshots, container restarts, and database restores as nonce-reset events. RFC 5116 notes that VM rollback can cause nonce reuse.
- Include a sequence number in AAD so the receiver can detect replays and out-of-order delivery. A nonce is not a replay defence by itself.

## A local illustration of plaintext XOR leakage

This lab-style snippet uses an illustrative all-zero key. It shows only the algebra, not an attack on any real system.

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

key = bytes(16)                        # illustrative only
ctr_block = b"\x00" * 12 + b"\x00\x00\x00\x01"

def ctr_encrypt(pt):
    c = Cipher(algorithms.AES(key), modes.CTR(ctr_block)).encryptor()
    return c.update(pt) + c.finalize()

m1 = b"transfer to Alice"
m2 = b"transfer to Mallory"
c1, c2 = ctr_encrypt(m1), ctr_encrypt(m2)
xor_ct = bytes(a ^ b for a, b in zip(c1, c2))
xor_pt = bytes(a ^ b for a, b in zip(m1, m2))
assert xor_ct == xor_pt
```

Knowing `m1` lets an attacker compute `m2 = xor_ct XOR m1`. The same principle applies to GCM, just with a tag attached.

## Detection and mitigation

Detection of nonce reuse in a single deployment is possible if nonces are logged or if a deterministic counter state is maintained. Guidelines:

- Maintain a monotonically increasing counter and persist it before use where possible.
- Log nonce prefixes and alert on duplicates.
- Use distinct keys per device or per session to shrink the blast radius.
- Prefer AEAD algorithms with large nonces.
- If uniqueness cannot be assured, switch to a misuse-resistant scheme ([[Misuse-Resistant-Encryption]]).
- Rotate keys when a nonce-reuse incident is discovered, because GCM tags under the affected key can no longer be trusted.

## Common mistakes

- Generating a nonce once at process start and reusing it for all messages.
- Using `random` instead of `secrets` for nonce bytes.
- Truncating a 128-bit random value to 32 or 48 bits to save space.
- Assuming the receiver's tag check will detect nonce reuse. Two honestly encrypted messages with a reused nonce still have valid tags.
- Reporting a nonce-reuse bug without rotating the affected key.
- Treating the nonce as a secret and therefore never persisting counter state.

## Comparison at a glance

| Mode | Reuse consequence | Severity |
|---|---|---|
| ECB | Not nonce-based, but deterministic block equality | Severe pattern leak |
| CBC | Equal first blocks, common prefixes | Moderate |
| CFB | Equal first blocks | Moderate |
| OFB | Keystream reuse, plaintext XOR | Severe |
| CTR | Keystream reuse, plaintext XOR | Severe |
| GCM | Plaintext XOR plus GHASH forgery | Catastrophic |
| CCM | Plaintext XOR | Severe |
| ChaCha20-Poly1305 | Plaintext XOR plus Poly1305 compromise | Catastrophic |
| XTS | Equality leak at same tweak and position | Localised |

## References

- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008, sections 3.1, 3.2, 5.1.1 and 5.3.1. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://doi.org/10.6028/NIST.SP.800-38A) — NIST, December 2001. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — Y. Nir and A. Langley, IETF, June 2018. Accessed 2026-11-24.
- [RFC 8452: AES-GCM-SIV, Nonce Misuse-Resistant Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc8452) — S. Gueron, A. Langley, Y. Lindell, IRTF, April 2019. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
