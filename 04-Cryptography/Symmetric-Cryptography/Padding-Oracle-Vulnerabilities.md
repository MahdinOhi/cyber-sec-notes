---
title: Padding Oracle Vulnerabilities
aliases:
  - Padding Oracle Attack
  - CBC Padding Oracle
tags:
  - cryptography
  - symmetric
  - attack
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Padding Oracle Vulnerabilities

> [!info]+ Key idea
>
> A padding oracle is any observable difference between valid and invalid padding after decryption. In CBC mode this lets an attacker recover plaintext byte by byte without the key, and sometimes forge ciphertext, unless authentication is checked before any padding-dependent work.

## Introduction

A padding oracle attack is not a weakness in AES or in CBC's mathematics. It is an implementation and protocol flaw: the receiver answers, either explicitly or through timing, whether the decrypted plaintext has valid padding. That one-bit answer is enough to decrypt chosen ciphertexts.

The attack was introduced by Serge Vaudenay at EUROCRYPT 2002 and refined against real protocols by Moller, Canvel, and others. It affected SSL/TLS, IPsec, and many application protocols. TLS 1.2 (RFC 5246) added explicit implementation notes about constant-time padding handling, and TLS 1.3 (RFC 8446) removed CBC cipher suites entirely, leaving only AEAD modes. Understanding the mechanism remains essential because CBC is still present in legacy systems and because the same class of error appears whenever an error channel leaks information about verified cryptographic state.

## Background: CBC padding

[[CBC]] encrypts whole blocks. When the last plaintext block is short, a padding scheme adds bytes. PKCS#7 padding adds $k$ bytes each with value $k$, where $k$ is between 1 and the block size. For a 16-byte AES block, a plaintext ending three bytes before a boundary gets `03 03 03`; if the plaintext is already block aligned, a full block of `10` bytes is added.

After decryption, the receiver inspects the final block. If the last byte is $k$, the previous $k$ bytes must all equal $k$. If they do not, padding is invalid. A typical unpadding function signals an error.

## The oracle

An oracle exists whenever the attacker can distinguish two cases after sending a modified ciphertext:

- padding is valid, so processing continues, often to a MAC check;
- padding is invalid, so processing stops with a different error, alert, response length, or timing.

The difference need not be an explicit message. RFC 5246 section 6.2.3.2 notes that Canvel et al. demonstrated a timing attack based on the time required to compute the MAC. The RFC requires implementations to make processing time essentially the same whether padding is correct, and recommends computing the MAC even when padding is wrong, then rejecting the record.

```mermaid
flowchart TD
    A["Attacker modifies previous ciphertext block"] --> B["Send crafted record to server"]
    B --> C{"What does the server do next"}
    C -->|"padding valid, MAC checked"| D["Response or timing differs"]
    C -->|"padding invalid"| E["Different response or timing"]
    D --> F["Oracle bit learned for this guess"]
    E --> G["Try another byte value"]
    F --> G
    G --> B
```

The diagram captures the feedback loop. The attacker does not need to see decrypted data; the branch taken by the server is enough.

## Recovering one plaintext byte

Focus on the last block. Let $C_{m-1}$ be the second-to-last ciphertext block and $C_m$ the last. CBC decryption gives:

$$P_m = D_K(C_m) \oplus C_{m-1}$$

The intermediate value $I_m = D_K(C_m)$ is fixed and unknown. By changing $C_{m-1}$, the attacker changes $P_m$ in a controlled way while $I_m$ stays the same.

Suppose the attacker wants the last byte of $P_m$, written $p$. They choose a modified previous block $C'_{m-1}$ whose last byte is $g \oplus 1$, where $g$ is a guess for $p$. The last plaintext byte becomes:

$$p' = I_m[\text{last}] \oplus (g \oplus 1) = p \oplus g \oplus 1$$

Padding is valid with probability 1 for a one-byte pad when $p' = 0x01$. That happens exactly when $g = p$. So when the oracle reports valid padding for a guess $g$, the attacker learns $p = g$.

At most 256 requests recover the final byte. To get the second-to-last byte, the attacker fixes the last byte so that it produces a valid two-byte pad `02 02`, then varies the byte before it. The same process continues across the whole block, requiring at most $256 \times 16 = 4096$ chosen ciphertexts per block.

## From decryption to forgery

Once the attacker knows the intermediate values $I_i = D_K(C_i)$ for chosen blocks, they can construct ciphertext that decrypts to chosen plaintext. Pick a desired plaintext block $P^*$, then set:

$$C^*_{i-1} = I_i \oplus P^*$$

The final block still needs valid padding and a valid MAC. Against encrypt-then-MAC the attacker cannot compute the MAC without its key, so forgery is blocked. Against MAC-then-encrypt, the attacker can sometimes use the oracle to build a valid record byte by byte, which is why that composition is dangerous. This distinction is one of the main reasons encrypt-then-MAC is the recommended manual composition ([[Authenticated-Encryption]]).

## Real-world incidents

- Vaudenay's original work attacked CBC with padding checks in SSL, IPsec, and WTLS.
- POODLE (2014) exploited SSLv3's weak padding rules to decrypt cookies.
- Lucky 13 (2013) used timing differences in TLS CBC record processing to recover plaintext.
- BEAST (2011) exploited predictable IVs in TLS 1.0 CBC, a related but distinct chaining issue.

The pattern is the same each time: the legitimate receiver leaked a small amount of information about secret-dependent processing, and chosen ciphertext amplified it into plaintext recovery.

## Mitigations

1. Use AEAD. AES-GCM ([[GCM]]) and ChaCha20-Poly1305 need no padding and authenticate before releasing plaintext. This removes the entire attack surface.
2. If CBC must be used, apply encrypt-then-MAC with independent keys, and verify the MAC before unpadding or decrypting.
3. Make errors uniform. Return the same alert and the same response length for padding errors, MAC errors, and length errors. RFC 5246 uses `bad_record_mac` for all decryption failures.
4. Make timing uniform. RFC 5246 requires that processing time be essentially the same whether padding is correct. Compute the MAC even when padding is invalid, using a dummy padding length if necessary.
5. Use constant-time comparison for tags and MACs, for example `hmac.compare_digest`.
6. Never return partially decrypted plaintext on failure.
7. Rate-limit or log repeated decryption failures, which may indicate an active oracle probe.

## Demonstrating safe verification in Python

This local example shows the correct ordering and constant-time comparison. It uses [[CBC]] with HMAC purely for illustration; use AEAD in real systems.

```python
import hashlib
import hmac
import os

from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

K_ENC = os.urandom(32)
K_MAC = os.urandom(32)


def unpack(sealed):
    body, tag = sealed[:-32], sealed[-32:]
    expected = hmac.new(K_MAC, body, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):
        raise ValueError("bad_record_mac")   # same error as any other failure
    iv, ct = body[:16], body[16:]
    dec = Cipher(algorithms.AES(K_ENC), modes.CBC(iv)).decryptor()
    padded = dec.update(ct) + dec.finalize()
    return padded[:-padded[-1]]              # unpad only after verification
```

The key points are the order of operations and the single generic exception. Any attempt to report "bad padding" separately from "bad MAC" recreates the oracle. The code was not executed here; test the round trip locally.

## Common mistakes

- Distinguishing padding errors from MAC errors in logs, alerts, HTTP status codes, or exception messages.
- Returning early from a padding check before computing the MAC.
- Using a variable-time string comparison for tags.
- Assuming encryption alone hides padding structure. The attacker sends chosen ciphertexts, so no plaintext knowledge is required initially.
- Believing a padding oracle requires an online service. Offline APIs that reveal error classes can be equally vulnerable.
- Using CBC with MAC-then-encrypt in a new design.

## Recommended use cases for this knowledge

Study padding oracles to:

- audit legacy CBC implementations for error-channel differences;
- justify migrating to AEAD;
- design uniform failure handling ([[Authentication-Failure-Handling]]);
- recognise related chosen-ciphertext patterns in other protocols.

## Comparison at a glance

| Defence | Stops padding oracle |
|---|---|
| AES-GCM or ChaCha20-Poly1305 | Yes, no padding exists |
| Encrypt-then-MAC with verify first | Yes, if errors are uniform |
| MAC-then-encrypt | No, classic exposure |
| Constant-time padding check alone | Not sufficient, error channel still leaks |
| Generic error messages | Helps, but timing must also be uniform |

## References

- [Security Flaws Induced by CBC Padding, Applications to SSL, IPSEC, WTLS](https://doi.org/10.1007/3-540-46035-7_35) — S. Vaudenay, EUROCRYPT 2002, LNCS 2332, pp. 534-546. Accessed 2026-11-24.
- [RFC 5246: The Transport Layer Security Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, August 2008, section 6.2.3.2 and bad_record_mac definition. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://doi.org/10.6028/NIST.SP.800-38A) — NIST, December 2001. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
