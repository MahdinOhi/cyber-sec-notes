---
title: CCM Mode
aliases:
  - Counter with CBC-MAC
  - CCM
tags:
  - cryptography
  - symmetric
  - block-cipher-mode
  - aead
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# CCM Mode

> [!info]+ Key idea
>
> CCM authenticates with CBC-MAC and then encrypts with CTR in a single keyed construction. It is compact and well suited to small packets, but it makes two passes over the data and its nonce reuse is less catastrophic than GCM's yet still unacceptable.

## Introduction

Counter with CBC-MAC, written CCM, is an AEAD mode defined in NIST SP 800-38C. The final version of that publication dates from May 2007; an earlier May 2004 version was withdrawn. CCM is also specified in RFC 3610 from September 2003 and registered as AEAD_AES_128_CCM and AEAD_AES_256_CCM in RFC 5116 from January 2008.

CCM was designed for environments where a compact implementation matters. It uses only the forward block cipher function, which reduces code size, and it needs no separate MAC key. It became widely deployed in wireless and constrained protocols: IEEE 802.11i CCMP for Wi-Fi, Bluetooth Low Energy, IEEE 802.15.4, and some IPsec profiles. On modern general-purpose CPUs, AES-GCM ([[GCM]]) is usually faster, so CCM is now a specialised choice rather than a default.

## How CCM works

CCM performs two passes over the payload:

1. Authentication pass. A CBC-MAC is computed over a formatted block that encodes the associated data length, the associated data, the payload, and zero padding. The result is a tag $T$ of $M$ bytes, where $M$ is even and usually 4, 8, 12, or 16.
2. Confidentiality pass. The payload and the tag are encrypted with CTR mode using counter blocks derived from the nonce. The ciphertext is the encrypted payload followed by the encrypted tag.

The formatting of the first CBC-MAC block is what makes CCM safe as a general AEAD scheme. It includes the length of the associated data, so two different splits of data between AAD and payload cannot collide. This is the unambiguous-encoding requirement that RFC 5116 section 3.3 describes.

### Parameters

CCM has three linked parameters:

- $L$, the length in bytes of the message-length field, from 2 to 8.
- $M$, the tag length in bytes, from 4 to 16 and even.
- $n$, the nonce length in bytes, where $n = 15 - L$.

For the common $L = 3$ case, the nonce is 12 bytes and the maximum payload is $2^{24} - 1$ bytes, or about 16 MiB. RFC 5116 uses exactly this combination with a 16-byte tag, which gives a 12-byte nonce and a maximum plaintext of $2^{24} - 1$ octets.

The first counter block is built as:

$$A_i = \text{flags} \,\|\, N \,\|\, [i]_{8L}$$

where `flags` encodes $L$ and $M$, $N$ is the nonce, and the last field is a big-endian counter of $L$ bytes. The CTR counter starts at 1, because counter 0 is used to encrypt the CBC-MAC result into the tag.

### Equations

Let the CBC-MAC over the formatted input be $T_{\text{mac}}$. The payload encryption is standard CTR:

$$C_i = P_i \oplus E_K(A_i) \quad \text{for } i = 1, \ldots, m$$

The transmitted tag is:

$$T = T_{\text{mac}} \oplus E_K(A_0)$$

Decryption recomputes the CBC-MAC over the received plaintext, reconstructs the expected tag from $A_0$, compares in constant time, and only then releases the plaintext.

## Required inputs and parameters

CCM encryption needs:

- A secret key $K$, normally 128 or 256 bits.
- A nonce of exactly $15 - L$ bytes, with a 12-byte nonce being the common case.
- The plaintext, bounded by $2^{8L} - 1$ bytes.
- Associated data of arbitrary length, bounded by the standard's maximum.
- A chosen tag length $M$.

The nonce must be unique for every message encrypted under a given key. There is no IV separate from the nonce; the nonce plays both roles.

## Parallelization and error propagation

CCM is less parallelizable than GCM. The CBC-MAC pass is sequential because each block depends on the previous MAC state. The CTR pass can be parallelized, but it cannot begin until the MAC pass has finished, because the tag is part of the encrypted output. Implementations can overlap some work but cannot match GCM's fully parallel pipeline.

Error propagation follows the CTR pattern. Flipping a ciphertext bit flips the corresponding plaintext bit, and the tag check then fails. Changes to AAD also cause tag failure. A correct implementation releases no plaintext unless the tag verifies.

## Authentication properties

CCM is a full AEAD mode. It authenticates the payload and the associated data with an $M$-byte tag. With $M = 16$, forgery probability is negligible. Short tags reduce both bandwidth and security: an $M = 4$ tag gives a 32-bit tag and is only suitable for very constrained protocols with strict message limits.

The mode is not misuse-resistant. RFC 5116 section 5.3.1 states that nonce reuse undermines the security of the messages involved and specifically reveals the XOR of the two plaintexts, just as with plain CTR. Unlike GCM, CCM does not expose a simple algebraic route to recovering a global hash key, because CBC-MAC is not a linear polynomial hash in the same sense. Nevertheless, reuse is a serious failure and must be prevented.

## Security limitations

- Two passes over the payload make it slower than GCM on powerful CPUs.
- Strict message-length bound tied to $L$; the common 12-byte nonce limits payloads to about 16 MiB.
- No inherent replay protection.
- Nonce reuse leaks plaintext XOR and must be avoided.
- Short tags materially weaken integrity.
- The CBC-MAC construction is sensitive to parameter formatting; implementations should not attempt a custom variant.

## Common mistakes

- Using CCM for very large files. The message-length field will overflow; chunk the file with an AEAD design such as the one in [[File-Encryption-Streaming]].
- Confusing the nonce length with 12 bytes when a different $L$ was chosen.
- Using odd tag lengths or tag lengths outside 4 to 16 bytes.
- Constructing AAD without including lengths of variable fields, which can create ambiguity.
- Assuming CCM's smaller nonce-reuse consequence makes reuse acceptable. It does not.
- Using CBC-MAC directly outside CCM; raw CBC-MAC is insecure for variable-length messages.

## Recommended use cases

CCM is a good fit when:

- the implementation must be small, for example in a microcontroller or an FPGA;
- only the forward AES function is available;
- packets are short, well below 16 MiB;
- the protocol already specifies CCM, as in some Wi-Fi, Bluetooth, and IEEE 802.15.4 profiles.

For general-purpose applications with AES hardware, prefer AES-GCM. Where software-only performance is the priority, compare ChaCha20-Poly1305 ([[ChaCha20-Poly1305-Implementation]]).

## Comparison at a glance

| Property | CCM behaviour |
|---|---|
| Type | AEAD, CBC-MAC plus CTR |
| Standard | NIST SP 800-38C, May 2007; RFC 3610; RFC 5116 |
| Nonce | 12 bytes for the usual parameter set |
| Tag | 4 to 16 bytes, even values only |
| Padding | Internal formatting, no caller padding |
| Parallelizable | CTR part yes, MAC part no |
| Nonce reuse | Plaintext XOR leakage, full security loss for those messages |
| Typical use | Wi-Fi, Bluetooth LE, constrained devices |

## References

- [NIST SP 800-38C: Recommendation for Block Cipher Modes of Operation, the CCM Mode for Authentication and Confidentiality](https://doi.org/10.6028/NIST.SP.800-38C) — NIST, Morris Dworkin, May 2007. Accessed 2026-11-24.
- [RFC 3610: Counter with CBC-MAC (CCM)](https://www.rfc-editor.org/rfc/rfc3610) — D. Whiting, R. Housley, N. Ferguson, IETF, September 2003. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008, sections 5.3 and 5.3.1. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [Python cryptography, AEAD classes](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
