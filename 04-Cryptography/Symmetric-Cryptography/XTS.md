---
title: XTS Mode
aliases:
  - XTS-AES
  - XEX-based tweaked-codebook mode with ciphertext stealing
tags:
  - cryptography
  - symmetric
  - block-cipher-mode
  - storage
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# XTS Mode

> [!info]+ Key idea
>
> XTS-AES encrypts disk sectors with a tweak derived from the sector address, so identical plaintext at different addresses does not produce identical ciphertext. It is confidentiality only, has no authentication, and must never be used as a general-purpose file or network encryption mode.

## Introduction

XTS is a mode designed for one specific job: encrypting data on block-oriented storage devices. It is standardised as IEEE Std 1619-2007 and approved for use in cryptographic modules by NIST SP 800-38E, published in January 2010, subject to one additional requirement that limits the size of each encrypted data unit. As of 2026-11-24 the 2010 publication is still the final text; NIST opened a public draft revision, SP 800-38Er1, in September 2026, so the status should be rechecked before a new deployment.

The storage problem is different from the network problem. A disk must support random access to a 512-byte or 4096-byte sector, and an attacker can observe the same plaintext written at different times and addresses. [[ECB]] fails because it repeats patterns. [[CBC]] fails because changing one ciphertext block scrambles the rest of the sector and because predictable IVs create watermarks. [[CTR]] fails because keystream reuse on a disk is easy to trigger. XTS solves these problems with a tweakable block cipher construction.

## How XTS works

XTS is built from XEX (XOR-encrypt-XOR) with ciphertext stealing. It uses two independent AES keys, $K_1$ for data and $K_2$ for the tweak. The key material is therefore twice the normal AES key length. For AES-128 data encryption the XTS key is 256 bits; for AES-256 it is 512 bits. AES-192 is not supported by the `cryptography` library's XTS implementation.

For a data unit with tweak value $t$, the first tweak block is:

$$T = E_{K_2}(t)$$

where $t$ is typically the sector number encoded as a 16-byte little-endian value. For block index $j$ inside the data unit, the block-specific tweak is:

$$T_j = T \cdot \alpha^{j}$$

with multiplication in $\mathrm{GF}(2^{128})$ by the primitive element $\alpha$, corresponding to a left shift with reduction. The data block is then encrypted as:

$$C_j = E_{K_1}(P_j \oplus T_j) \oplus T_j$$

Decryption is:

$$P_j = D_{K_1}(C_j \oplus T_j) \oplus T_j$$

The same tweak is applied before and after the block cipher, which turns AES into a tweakable block cipher. Because $T_j$ changes with the block position, two equal plaintext blocks at different offsets inside a sector encrypt differently, even though the underlying cipher is ECB-like.

### Ciphertext stealing

Storage sectors are often not an exact multiple of 16 bytes. A 520-byte sector, for example, leaves 8 bytes in the final partial block. XTS handles this with ciphertext stealing: the last full block is encrypted in a modified way so that the final short block becomes a full ciphertext block when stored, and the previous block's stored ciphertext is shortened. The result is that ciphertext length equals plaintext length, with no padding overhead. The `cryptography` library documents that XTS requires no padding.

## Required inputs and parameters

XTS needs:

- A double-length key: 256 bits for XTS-AES-128 or 512 bits for XTS-AES-256.
- A 16-byte tweak, typically derived from the logical block address or sector number.
- Data organised into fixed-size units, usually sectors.

NIST SP 800-38E limits each data unit to $2^{20}$ AES blocks. With 16-byte blocks that is 16 MiB per unit, far larger than a normal disk sector, so ordinary sector encryption is well within the bound.

The pair (tweak, key) must not be reused for different plaintext at the same block position. In disk terms, do not encrypt two different versions of the same sector with the same tweak and key; in practice the encryptor derives the tweak from the address and keeps the key stable, so rewriting a sector does replace the content at the same address. The library documentation notes that reuse is less catastrophic than in CTR mode, but it still leaks equality of plaintext blocks at matching positions.

## Parallelization and error propagation

XTS is fully parallelizable. Every block's tweak is derived from the data-unit tweak and its index, and every data block is encrypted independently. Random reads and writes touch only the required blocks, which is exactly what storage needs.

Error propagation is limited to one 16-byte block, or two blocks when ciphertext stealing is involved for the tail of a unit. A bit flip in stored ciphertext randomises the corresponding plaintext block but does not corrupt the rest of the sector. This is better than CBC for storage and is one reason XTS was chosen.

## Authentication properties

XTS provides no authentication whatsoever. NIST SP 800-38E states explicitly that the mode does not provide authentication of the data or its source. An attacker who can modify ciphertext can influence plaintext in a localized way. The mode offers more resistance to unauthorised manipulation than other approved confidentiality-only modes, as the NIST abstract notes, but it is still malleable.

This matters because disk encryption often protects data at rest against theft of a powered-off device, not against an attacker who can repeatedly modify ciphertext and observe the decrypted result. If an attacker can boot a system with a modified disk, chosen-ciphertext techniques become possible. Full-disk encryption therefore needs secure boot, authenticated metadata, and filesystem-level integrity if tampering is in scope.

## Security limitations

- Confidentiality only, no integrity or authentication.
- Requires two keys and a carefully derived tweak.
- Unsuitable for variable-length messages, network packets, or general files.
- Reveals data-unit boundaries and exact lengths.
- Reusing a tweak at the same block position with different plaintext leaks equality.
- Does not prevent replay of an older ciphertext for a given sector unless the storage system handles it.
- Small malleability window still permits targeted modification of 16-byte regions.

## Common mistakes

- Using XTS to encrypt files before sending them. It has no tag, so the receiver cannot detect changes. Use AES-GCM or ChaCha20-Poly1305.
- Using a single 128-bit key. XTS needs a double-length key; a 128-bit value is a configuration error.
- Using a random tweak per write instead of deriving it from the address. The tweak must identify the data unit.
- Assuming XTS authenticates the sector because the ciphertext looks random.
- Treating a tweak as a secret. It is derived from public addressing information; the keys are the secret.
- Using the mode on a data unit larger than $2^{20}$ blocks.
- Assuming the 2026 revision draft is a final standard.

## Recommended use cases

XTS is appropriate only for encryption of data at rest on sector-addressable storage:

- full-disk encryption;
- partition or volume encryption;
- encrypted virtual disk images.

It is not appropriate for file exchange, messaging, database fields, or network protocols. For those, use an AEAD mode ([[AEAD]]) with nonce management ([[Key-and-Nonce-Generation]]).

## Comparison at a glance

| Property | XTS behaviour |
|---|---|
| Type | Tweakable confidentiality-only mode |
| Standard | IEEE 1619-2007, NIST SP 800-38E, January 2010 |
| Key material | 256 or 512 bits, split into two AES keys |
| Tweak | 16 bytes, usually sector address |
| Padding | None, ciphertext stealing |
| Parallelizable | Yes |
| Error propagation | One block, two with ciphertext stealing |
| Authentication | None |
| Recommended for new systems | Yes, for disk encryption only |

## References

- [NIST SP 800-38E: Recommendation for Block Cipher Modes of Operation, the XTS-AES Mode for Confidentiality on Storage Devices](https://doi.org/10.6028/NIST.SP.800-38E) — NIST, Morris Dworkin, January 2010. Accessed 2026-11-24. A revision draft, SP 800-38Er1, was announced in September 2026 and is not a final standard.
- [IEEE Std 1619-2007, Standard for Cryptographic Protection of Data on Block-Oriented Storage Devices](https://standards.ieee.org/ieee/1619/4205/) — IEEE, December 2007. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation, Methods and Techniques](https://doi.org/10.6028/NIST.SP.800-38A) — NIST, December 2001. Accessed 2026-11-24.
- [Python cryptography, symmetric encryption modes, XTS](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
