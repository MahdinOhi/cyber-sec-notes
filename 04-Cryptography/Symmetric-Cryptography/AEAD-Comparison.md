---
title: AEAD Comparison
aliases:
  - Authenticated Encryption Algorithm Comparison
  - AEAD Algorithm Comparison
tags:
  - cryptography
  - symmetric
  - aead
  - comparison
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AEAD Comparison

> [!info]+ Key idea
>
> AES-GCM is the fast default with AES hardware, ChaCha20-Poly1305 is the fast default without it, CCM suits constrained devices, and GCM-SIV or SIV protect against nonce mistakes. All provide authenticated encryption, but their nonce rules and performance profiles differ sharply.

## Introduction

[[AEAD]] is an interface, not a single algorithm. A protocol that says "use AEAD" still needs to choose an algorithm. The main candidates in modern systems are AES-GCM ([[GCM]]), AES-CCM ([[CCM]]), ChaCha20-Poly1305 ([[ChaCha20-Poly1305-Implementation]]), AES-GCM-SIV and AES-SIV ([[Misuse-Resistant-Encryption]]). This note compares them across the properties that actually drive decisions.

## Detailed comparison

| Property | AES-GCM | AES-CCM | ChaCha20-Poly1305 | AES-GCM-SIV | AES-SIV |
|---|---|---|---|---|---|
| Specification | NIST SP 800-38D, Nov 2007 | NIST SP 800-38C, May 2007; RFC 3610 | RFC 8439, June 2018, Informational | RFC 8452, April 2019, Informational | RFC 5297, Oct 2008, Informational |
| Construction | CTR plus GHASH | CBC-MAC plus CTR | ChaCha20 plus Poly1305 | POLYVAL plus CTR with derived counter | CMAC-based S2V plus CTR |
| Key size | 128, 192, 256 bits | 128, 192, 256 bits | 256 bits | 128 or 256 bits | 256, 384, 512 bits |
| Nonce | 12 bytes recommended | 12 bytes in RFC 5116 profile | 12 bytes | 12 bytes recommended | Nonce carried as AAD component |
| Tag | 16 bytes | 4 to 16 bytes, even | 16 bytes | 16 bytes | 16-byte synthetic IV |
| AAD | Single byte string | Multiple strings in library API | Single byte string | Single byte string | Vector of strings |
| Parallelizable | Yes, with interleaved GHASH | MAC pass is sequential | Keystream yes, Poly1305 sequential | Partial, two passes | No, two passes |
| Encryption speed | Very fast with AES hardware | Slower, two passes | Very fast in software | About two thirds of GCM | Slower, CMAC-based |
| Decryption speed | Very fast with AES hardware | Slower | Very fast in software | Within about 5 percent of GCM | Slower |
| Max plaintext per nonce | About 64 GiB | $2^{24}-1$ bytes with 12-byte nonce | Just under 256 GiB | Large, depends on reuse rate | Very large, counter space is 128 bits |
| Nonce reuse outcome | Catastrophic forgery and plaintext XOR | Plaintext XOR | Catastrophic forgery and plaintext XOR | Equality leak only | Equality leak only |
| Misuse resistant | No | No | No | Yes | Yes |
| Replay protection | No | No | No | No | No |
| Typical use | TLS 1.3, QUIC, IPsec, storage records | Wi-Fi, Bluetooth LE, IoT | TLS 1.3, QUIC, WireGuard | High-assurance protocols with nonce risk | Key wrapping, deterministic encryption |

## Interpretation of the columns

### Standards status

NIST SP 800-38D and SP 800-38C are NIST Special Publications, final and widely referenced. NIST announced a revision plan for SP 800-38D in March 2024, so check its status before locking a compliance argument. RFC 8439 and RFC 8452 are Informational RFCs from the IRTF; they are stable implementation references but not Internet Standards Track specifications. RFC 5297 is also Informational. Compliance frameworks may treat these differently, so confirm local policy.

### Key and nonce sizes

AES-GCM and AES-CCM support three AES key sizes; the choice affects strength and hardware throughput, not the mode logic. ChaCha20-Poly1305 fixes the key at 256 bits. AES-SIV needs double key material because half is used for S2V and half for CTR. Using a short key with an SIV library is a configuration error, not a compact variant.

Nonce length matters operationally. A 96-bit nonce can be randomly generated with far more messages per key than a 64-bit nonce. CCM's 12-byte profile is efficient but caps payloads at about 16 MiB. The library `AESCCM` accepts nonces of 7 to 13 bytes, which changes the length field and therefore the maximum message size; interoperating peers must agree on the same length.

### Performance

The performance picture has two axes: hardware support and number of passes.

AES-GCM wins on servers and modern phones because AES instructions and carry-less multiplication make both halves fast and parallel. AES-CCM makes two passes and its CBC-MAC pass is sequential, so it is slower; the `cryptography` documentation explicitly describes it as provided for compatibility rather than efficiency. ChaCha20-Poly1305 wins on devices without AES acceleration and has a constant-time software implementation. AES-GCM-SIV and AES-SIV require a derivation pass over the plaintext before encryption, so encryption is slower; decryption of GCM-SIV is close to GCM.

For small messages, setup and tag overhead dominate these differences. Benchmark the actual workload rather than relying on general rankings.

### Nonce-reuse behaviour

This is the most consequential row. With GCM or ChaCha20-Poly1305, a repeated nonce reveals the XOR of two plaintexts and compromises the authenticator, enabling forged tags. With CCM, a repeated nonce reveals plaintext XOR. With GCM-SIV and SIV, the only leakage is whether two messages with the same nonce were identical. RFC 8452 calls this the minimum information a deterministic algorithm can leak.

Misuse resistance is not a licence to reuse nonces. RFC 8452 recommends random nonces and warns against a fixed-nonce policy. It is insurance, not a strategy.

### API details in Python cryptography

- `AESGCM(key).encrypt(nonce, data, aad)` returns ciphertext with the 16-byte tag appended.
- `ChaCha20Poly1305(key).encrypt(...)` also appends the tag.
- `AESGCMSIV(key).encrypt(...)` appends the tag.
- `AESSIV(key).encrypt(data, aad_list)` takes associated data as a list, with the nonce normally included as the final element, and returns the synthetic IV concatenated with the ciphertext.
- `AESCCM(key).encrypt(nonce, data, aad_list)` takes associated data as a list and returns the tag prepended to the ciphertext.

All raise `cryptography.exceptions.InvalidTag` on verification failure. See [[Authentication-Failure-Handling]] for correct handling. The high-level classes use a fixed 16-byte tag except `AESCCM`, whose `tag_length` parameter defaults to 16 but can be shortened; shortening is strongly discouraged.

## Decision guide

1. General server or mobile application with AES hardware: AES-GCM.
2. Software-only or timing-sensitive platform: ChaCha20-Poly1305.
3. Constrained device, small packets, or a protocol that already specifies it: AES-CCM.
4. Many encryptors share a key, state may roll back, or consequences of nonce reuse are unacceptable: AES-GCM-SIV.
5. Deterministic key wrapping or protection against equal-message leakage is acceptable: AES-SIV.
6. Large file streaming: use chunked AEAD as in [[File-Encryption-Streaming]], with the algorithm chosen by the above rules.
7. Full-disk encryption: XTS-AES, which is not an AEAD mode and needs integrity elsewhere ([[XTS]]).

## Common mistakes

- Choosing CCM for a protocol that needs large messages without checking the length bound.
- Assuming AES-GCM and ChaCha20-Poly1305 have identical nonce limits; GCM is capped around 64 GiB per nonce, ChaCha20-Poly1305 near 256 GiB.
- Using a short CCM tag to save four bytes and weakening integrity unnecessarily.
- Assuming misuse-resistant schemes remove the need for nonce management.
- Confusing tag placement between APIs, especially CCM's prepended tag.
- Treating Informational RFCs as NIST-approved FIPS algorithms in a compliance context without checking policy.

## Comparison at a glance

| Priority | Recommended algorithm |
|---|---|
| Speed with AES hardware | AES-GCM |
| Speed without AES hardware | ChaCha20-Poly1305 |
| Small packets and tiny implementations | AES-CCM |
| Nonce reuse tolerance | AES-GCM-SIV or AES-SIV |
| Deterministic key wrapping | AES-SIV |
| Standards-only FIPS environment | AES-GCM or AES-CCM, subject to current NIST status |

## References

- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [NIST SP 800-38C: The CCM Mode for Authentication and Confidentiality](https://doi.org/10.6028/NIST.SP.800-38C) — NIST, May 2007. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — Y. Nir and A. Langley, IRTF, June 2018. Accessed 2026-11-24.
- [RFC 8452: AES-GCM-SIV, Nonce Misuse-Resistant Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc8452) — S. Gueron, A. Langley, Y. Lindell, IRTF, April 2019. Accessed 2026-11-24.
- [RFC 5297: SIV Authenticated Encryption Using AES](https://www.rfc-editor.org/rfc/rfc5297) — D. Harkins, IETF, October 2008. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [Python cryptography, AEAD classes](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
