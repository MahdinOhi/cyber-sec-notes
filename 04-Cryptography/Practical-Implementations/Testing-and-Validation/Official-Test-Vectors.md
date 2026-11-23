---
title: Lab - Official Test Vectors
aliases:
  - CAVP Vector Lab
tags:
  - cryptography
  - testing
  - lab
  - nist
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Official Test Vectors

> [!info]+ Key idea
>
> Official vectors are published by standards bodies and RFC editors. They are the ground truth for cryptographic testing, and learning to read their format is more valuable than memorising a single expected value.

## Lab Title

Locating, interpreting, and running vectors from the NIST Cryptographic Algorithm Validation Program and from IETF RFCs, including a negative check for tampered ciphertext.

## Objective

Use three official vector formats, NIST GCM vectors, RFC 8439 ChaCha20-Poly1305 vectors, and RFC 6070 PBKDF2 vectors, to validate local implementations. Then add a negative test that proves tampering is detected.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- describe what NIST CAVP is and what it validates;
- read the key, IV, plaintext, ciphertext, and tag fields of a test vector file;
- implement vectors from RFC 8439 and RFC 6070;
- distinguish a positive vector from a negative test;
- explain why vectors must be transported with their full parameter set;
- record vector provenance and verification status in a test suite.

## Prerequisites

- [[Known-Answer-Tests]] in this module.
- Module 2 notes on [[GCM]] and Module 4 notes on [[PBKDF2]].

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- A web browser or `curl` for reading the NIST CAVP page; no download is required for this lab

## Environment Setup

```bash
mkdir -p ~/crypto-lab/official-vectors
cd ~/crypto-lab/official-vectors
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

The NIST CAVP programme page is at https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program . Read it to understand how vectors and validation are organised. The vectors used below are embedded in RFCs and were recomputed locally on 2026-11-24 with `cryptography` 50.0.0.

## Initial State

The directory is empty. All keys and data below are published test values or locally generated dummy values. No real secret is used.

## Step-by-Step Procedure

1. Inspect the structure of a CAVP-style GCM vector.
2. Implement the AES-128 GCM vector with zero key, zero IV, and 16 zero plaintext bytes.
3. Implement the AES-256 GCM empty-plaintext vector.
4. Implement RFC 8439 AEAD_CHACHA20_POLY1305 Test Vector 2.
5. Implement RFC 6070 PBKDF2-HMAC-SHA1 Test Case 1.
6. Add a negative test that flips a ciphertext byte and expects rejection.
7. Clean up.

## Commands and Code

CAVP-style GCM vector fields are typically named Key, IV, PT, CT, and Tag. The first vector is:

- Key = 00000000000000000000000000000000
- IV = 000000000000000000000000
- PT = 00000000000000000000000000000000
- CT = 0388dace60b6a392f328c2b971b2fe78
- Tag = ab6e47d42cec13bdf53a67b21257bddf

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = bytes(16)
iv = bytes(12)
pt = bytes(16)
expected_ct = bytes.fromhex("0388dace60b6a392f328c2b971b2fe78")
expected_tag = bytes.fromhex("ab6e47d42cec13bdf53a67b21257bddf")

out = AESGCM(key).encrypt(iv, pt, None)
print("AES-128 GCM ct ok:", out[:-16] == expected_ct)
print("AES-128 GCM tag ok:", out[-16:] == expected_tag)
```

The second vector uses a 256-bit zero key and empty plaintext with empty associated data. Its published tag is `530f8afbc74536b9a963b4f1c4cb738b`.

```python
out2 = AESGCM(bytes(32)).encrypt(bytes(12), b"", None)
print("AES-256 GCM empty tag ok:", out2.hex() == "530f8afbc74536b9a963b4f1c4cb738b")
```

RFC 8439 Section 2.8.2 defines AEAD_CHACHA20_POLY1305 Test Vector 2. The key is `80 81 ... 9f`, the nonce is the 32-bit fixed common part `07000000` followed by `4041424344454647`, and the AAD is `50515253c0c1c2c3c4c5c6c7`. The plaintext is the well-known "Ladies and Gentlemen of the class of '99" text.

```python
from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305

key = bytes(range(0x80, 0xa0))
nonce = bytes.fromhex("070000004041424344454647")
aad = bytes.fromhex("50515253c0c1c2c3c4c5c6c7")
pt = (b"Ladies and Gentlemen of the class of '99: If I could offer you "
      b"only one tip for the future, sunscreen would be it.")
expected_ct = "d31a8d34648e60db7b86afbc53ef7ec2a4aded51296e08fea9e2b5a736ee62d63dbea45e8ca9671282fafb69da92728b1a71de0a9e060b2905d6a5b67ecd3b3692ddbd7f2d778b8c9803aee328091b58fab324e4fad675945585808b4831d7bc3ff4def08e4b7a9de576d26586cec64b6116"
expected_tag = "1ae10b594f09e26a7e902ecbd0600691"

out3 = ChaCha20Poly1305(key).encrypt(nonce, pt, aad)
print("RFC 8439 ct ok:", out3[:-16].hex() == expected_ct)
print("RFC 8439 tag ok:", out3[-16:].hex() == expected_tag)
print("plaintext length:", len(pt))
```

RFC 6070 Test Case 1 uses password `password`, salt `salt`, one iteration, and a 20-byte output:

```python
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes

dk = PBKDF2HMAC(algorithm=hashes.SHA1(), length=20, salt=b"salt", iterations=1).derive(b"password")
print("RFC 6070 PBKDF2 ok:", dk.hex() == "0c60c80f961f0e71f3a9b524af6012062fe037a6")
```

The negative test flips one ciphertext byte and expects rejection:

```python
tampered = bytearray(out3)
tampered[0] ^= 1
try:
    ChaCha20Poly1305(key).decrypt(nonce, bytes(tampered), aad)
    print("NEGATIVE TEST FAILED")
except Exception as exc:
    print("tampered vector rejected:", type(exc).__name__)
```

## Expected Output

Illustrative output from a local run:

```text
AES-128 GCM ct ok: True
AES-128 GCM tag ok: True
AES-256 GCM empty tag ok: True
RFC 8439 ct ok: True
RFC 8439 tag ok: True
plaintext length: 114
RFC 6070 PBKDF2 ok: True
tampered vector rejected: InvalidTag
```

All six positive checks and the negative check should pass. If one fails, print the actual hex value next to the expected value before changing anything.

## Technical Explanation

NIST CAVP is the programme under which cryptographic modules demonstrate conformance to FIPS standards. It covers symmetric encryption, hashes, MACs, key derivation, digital signatures, and random number generation. Vendors submit outputs computed by their modules; NIST verifies them and publishes validation certificates. The vector files used in testing follow a compact text format with named fields.

IETF RFCs often embed test vectors directly in the specification. RFC 8439 Section 2.8.2 gives the full ChaCha20-Poly1305 example, including AAD, key, nonce, ciphertext, and tag. RFC 6070 gives PBKDF2 vectors with explicit password, salt, iteration count, and derived key.

Every vector must be used with its entire parameter set. Truncating a nonce, omitting AAD, or changing the output length produces a different result even though the algorithm is correct. Recording provenance, meaning the standard and section the vector came from, is part of good test hygiene.

## Mathematical Explanation

For the AES-GCM vector, the ciphertext comes from counter mode and the tag from GHASH. The zero key and zero IV are not secure values; they are chosen so the expected outputs are reproducible and easy to compare across implementations.

For ChaCha20-Poly1305, the tag is computed by Poly1305 over a buffer containing the AAD, padding, ciphertext, and two 64-bit length fields:

\[
T = \text{Poly1305}_{\text{otk}}(A \| \text{pad}(A) \| C \| \text{pad}(C) \| \text{len}(A) \| \text{len}(C))
\]

where the one-time key `otk` is generated from the key and nonce using the ChaCha20 block function with counter zero. RFC 8439 Section 2.8 describes this in full.

For PBKDF2, one iteration gives a single HMAC-SHA1 output over the salt concatenated with a block counter, which is why the expected value is easy to reproduce.

## Security Analysis

The lab uses only published test values and local dummy data. The negative test demonstrates a security property: an AEAD tag prevents undetected modification. That is the same property that protects real messages, and it is worth asserting in every test suite.

A suite that contains only positive vectors can pass even if the implementation ignores the tag on decryption. Adding the negative test closes that gap. See [[Authentication-Failure-Tests]] and [[Invalid-Key-and-Ciphertext-Tests]] for more examples.

## Verification

Confirm five items. First, all positive vectors match. Second, the negative test rejects the tampered value. Third, changing the AAD in the ChaCha20 test also causes rejection, proving AAD is bound. Fourth, using a wrong nonce causes rejection. Fifth, the derived PBKDF2 value changes when the iteration count changes. These checks together show that the vectors are being used meaningfully.

## Common Errors

- A CAVP vector's IV is given in hexadecimal with a length that does not match the mode. GCM vectors in this lab use a 96-bit IV; use exactly 12 bytes.
- The RFC 8439 plaintext includes punctuation and an apostrophe. A typo changes the expected ciphertext.
- The ChaCha20 nonce is the fixed common part plus the IV, not the IV alone. Concatenate them in that order.
- A PBKDF2 vector fails because the hash algorithm was SHA-256 instead of SHA-1. Check the RFC.

## Troubleshooting

Print the length and hex of every input before calling the library. Compare the first eight bytes of the actual ciphertext with the expected value. If the tag fails but the ciphertext matches, the AAD is probably wrong.

## Cleanup

```bash
rm -f *
cd ~
```

Run only inside the isolated lab directory.

## Knowledge Check

1. What does NIST CAVP validate?
2. Why are zero keys and IVs used in some official vectors?
3. Why must a vector be used with its full parameter set?
4. What does the negative test add that the positive vectors do not?

Answers: (1) conformance of cryptographic modules to approved algorithms; (2) reproducibility and ease of comparison, not security; (3) changing any parameter changes the expected output; (4) it proves the implementation rejects modified data instead of silently accepting it.

## References

- [NIST Cryptographic Algorithm Validation Program](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program) — National Institute of Standards and Technology, current. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [RFC 6070: PKCS #5: Password-Based Key Derivation Function 2 Test Vectors](https://www.rfc-editor.org/rfc/rfc6070) — IETF, 2006. Accessed 2026-11-24.
- [Python cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
