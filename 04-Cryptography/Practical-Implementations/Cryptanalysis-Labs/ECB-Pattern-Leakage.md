---
title: Lab - ECB Pattern Leakage
aliases:
  - ECB Penguin Style Lab
tags:
  - cryptography
  - cryptanalysis
  - lab
  - modes
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - ECB Pattern Leakage

> [!info]+ Key idea
>
> ECB encrypts identical plaintext blocks to identical ciphertext blocks. That single fact leaks structure, and this lab makes the leakage visible using locally generated images and text only.

## Lab Title

Demonstrating pattern leakage in Electronic Codebook mode by comparing ciphertext block equality, visualising a locally generated bitmap, and contrasting with AES-GCM.

## Objective

Encrypt the same locally created data with AES-ECB and AES-GCM, show that ECB reveals repeated blocks while GCM does not, and complete a defensive mitigation exercise.

## Difficulty

Beginner to intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- explain why ECB is deterministic per block;
- identify repeated plaintext blocks by inspecting ciphertext blocks;
- describe the classic "ECB penguin" effect without using any external image;
- explain why IV-based modes hide equality of blocks;
- explain why ECB provides no integrity;
- state the defensive rule that ECB must not be used for messages longer than one block.

## Prerequisites

- Module 2 notes on [[ECB]], [[Block-Ciphers]], and [[Authenticated-Encryption]].
- Python 3.11+ with `cryptography` and optionally `Pillow`.

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- Optional: `Pillow` for visualisation; the lab also provides a text-only method

## Environment Setup

```bash
mkdir -p ~/crypto-lab/ecb
cd ~/crypto-lab/ecb
source ~/crypto-lab/file-gcm/.venv/bin/activate
pip install 'Pillow>=10'
python -c "from PIL import Image; print('pillow ready')"
```

## Initial State

The directory is empty. All images and data are generated locally by the script. No download from any external site is needed.

## Step-by-Step Procedure

1. Generate a simple bitmap with repeated regions using only local code.
2. Encrypt its raw bytes with AES-ECB and with AES-GCM.
3. Count how many ciphertext blocks are identical in each mode.
4. Save the ECB ciphertext as an image and compare visually with the original.
5. Demonstrate that ECB is malleable by swapping two ciphertext blocks.
6. Complete the mitigation exercise and clean up.

## Commands and Code

Generate the image and encrypt both ways:

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from PIL import Image, ImageDraw
import os

key = os.urandom(32)
W = H = 128
img = Image.new("RGB", (W, H), color="white")
draw = ImageDraw.Draw(img)
draw.rectangle((20, 20, 108, 108), fill="black")
draw.rectangle((50, 50, 78, 78), fill="white")
img.save("original.png")
raw = img.tobytes()
print("raw bytes:", len(raw))

# ECB has no IV, so identical plaintext blocks give identical ciphertext blocks.
enc_ecb = Cipher(algorithms.AES(key), modes.ECB()).encryptor()
ct_ecb = enc_ecb.update(raw) + enc_ecb.finalize()

nonce = os.urandom(12)
ct_gcm = AESGCM(key).encrypt(nonce, raw, None)[:-16]
```

The image is a black square with a white centre on a white background. Large uniform regions guarantee many identical 16-byte blocks.

Count block duplicates:

```python
def duplicate_count(blob: bytes) -> int:
    blocks = [blob[i:i+16] for i in range(0, len(blob), 16)]
    return len(blocks) - len(set(blocks))

print("ECB duplicate blocks:", duplicate_count(ct_ecb))
print("GCM duplicate blocks:", duplicate_count(ct_gcm))
```

Save the ciphertext as an image to see the structure:

```python
Image.frombytes("RGB", (W, H), ct_ecb).save("ecb.png")
Image.frombytes("RGB", (W, H), ct_gcm[:len(raw)]).save("gcm.png")
```

The ECB version shows the outline of the original shapes because equal blocks encrypt equally. The GCM version looks like noise.

The malleability demonstration swaps two ciphertext blocks:

```python
blocks = [ct_ecb[i:i+16] for i in range(0, len(ct_ecb), 16)]
blocks[0], blocks[483] = blocks[483], blocks[0]
tampered = b"".join(blocks)
dec = Cipher(algorithms.AES(key), modes.ECB()).decryptor()
plain_tampered = dec.update(tampered) + dec.finalize()
print("ECB tamper changed bytes:", sum(a != b for a, b in zip(plain_tampered, raw)))
```

No exception is raised and no tag is checked, because ECB has no integrity mechanism at all. An attacker who knows the block layout can edit the image in controlled ways.

## Expected Output

Illustrative output from a local run:

```text
raw bytes: 49152
ECB duplicate blocks: 3066
GCM duplicate blocks: 0
ECB tamper changed bytes: 8
```

The exact duplicate count depends on the image and key but will be large for ECB and zero for GCM with overwhelming probability. The tamper count is 8 because the two chosen blocks share twelve identical plaintext bytes and differ in four.

Opening `original.png`, `ecb.png`, and `gcm.png` side by side shows the visual difference. If you cannot open images, the duplicate counts alone prove the point.

## Technical Explanation

AES is a block cipher: it maps a 16-byte plaintext block to a 16-byte ciphertext block under the key. ECB applies that mapping independently to every block. Since the mapping is deterministic, equal plaintext blocks always produce equal ciphertext blocks. An observer learns which parts of the plaintext are repeated without knowing the key.

Modes such as CBC, CTR, and GCM introduce an IV or nonce so that the encryption of a block depends on its position or on previous blocks. In CTR and GCM, the keystream is generated from a nonce and a counter, so the same plaintext block at different positions is XORed with different keystream blocks.

ECB also offers no integrity. Because blocks are independent, an attacker can reorder, delete, or duplicate blocks without affecting any other block. Authenticated modes detect such changes with a tag.

## Mathematical Explanation

For ECB:

\[
C_i = \text{AES}_K(P_i)
\]

If $P_i = P_j$ then $C_i = C_j$ for any $i \ne j$. This equality is observable without the key.

For CTR mode:

\[
C_i = P_i \oplus \text{AES}_K(\text{nonce} \| i)
\]

Even if $P_i = P_j$, the inputs to AES differ because the counter $i$ differs, so the keystream blocks differ and the ciphertext blocks are unrelated. The probability of an accidental match is about $2^{-128}$ per pair.

For GCM the confidentiality part is CTR, and a GHASH tag over the ciphertext and associated data provides integrity; see [[GCM]].

## Security Analysis

This lab uses only locally generated images and a random local key. It attacks nothing external. The defensive conclusion is absolute: ECB must not be used for any message longer than one block. Even for a single block, ECB provides no integrity, so an authenticated mode is still preferable.

If you need to encrypt structured data such as images or databases, use AES-GCM or ChaCha20-Poly1305 with a unique nonce per message. If the data is huge, use chunked AEAD as in [[Streaming-File-Encryption]]. See [[Authenticated-Encryption]] for the general rule.

## Verification

Confirm three results. First, the ECB duplicate count is much larger than the GCM duplicate count. Second, the ECB image visibly preserves shapes while the GCM image does not. Third, swapping ECB blocks changes only the swapped blocks and does not raise any error. These observations together prove both leakage and malleability.

## Common Errors

- The ECB ciphertext length is not a multiple of 16 bytes. The image raw bytes are 49152, which is divisible by 16, so this should not occur; check the image dimensions if it does.
- `ValueError: Data must be padded to 16 byte boundary` from the ECB encryptor. Your input length is not a multiple of 16; use a padded or block-aligned input.
- The GCM image appears to have a few duplicate blocks due to slicing. Compare only the first `len(raw)` bytes and expect zero duplicates.
- A Pillow error about mode mismatch. Use `Image.frombytes("RGB", ...)` with exactly three times the pixel count in bytes.

## Troubleshooting

Print the length of `raw` and confirm it equals `W * H * 3`. If duplicate counts are unexpectedly low, check that the image really has large uniform areas by printing a few pixel values.

## Cleanup

```bash
rm -f original.png ecb.png gcm.png
cd ~
```

## Knowledge Check

1. Why do identical plaintext blocks produce identical ciphertext blocks in ECB?
2. What does the duplicate-block count measure?
3. Why does CTR-style encryption hide repeated blocks?
4. What second flaw does ECB have besides pattern leakage?

Answers: (1) the block cipher mapping is deterministic and applied independently; (2) how many ciphertext blocks repeat, which reveals plaintext repetition; (3) each block is XORed with a keystream block that depends on the counter; (4) it provides no integrity, so blocks can be reordered or modified without detection.

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Python cryptography modes documentation](https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
