---
title: Lab - Boundary Tests
aliases:
  - Cryptographic Boundary Testing Lab
tags:
  - cryptography
  - testing
  - lab
  - edge-cases
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Boundary Tests

> [!info]+ Key idea
>
> Bugs live at edges. Boundary tests probe zero-length inputs, exact block multiples, one byte over a limit, and maximum allowed values to find errors that ordinary examples miss.

## Lab Title

Testing hash, AEAD, padding, and key-derivation implementations at their length and parameter boundaries using locally generated data.

## Objective

Run a boundary matrix over empty, one-byte, block-aligned, block-plus-one, and large inputs for several primitives, then probe parameter boundaries such as minimum iterations and maximum nonce counters.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- define a boundary test and explain where boundaries arise in cryptography;
- test empty and block-aligned inputs for hashes and AEAD modes;
- identify off-by-one errors in padding and length fields;
- probe KDF parameter boundaries;
- explain why boundary tests complement known-answer tests;
- record boundary coverage in a test plan.

## Prerequisites

- [[Known-Answer-Tests]] and [[Round-Trip-Tests]] in this module.
- Module 2 notes on [[Padding-Schemes]] and Module 4 notes on [[Work-Factors]].

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `hashlib`, `unittest`, `struct`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/boundary
cd ~/crypto-lab/boundary
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

## Initial State

The directory is empty. All data is generated locally. No external service is contacted.

## Step-by-Step Procedure

1. Define a boundary size list covering zero, one, 15, 16, 17, 31, 32, 33, and 4096 bytes.
2. Test SHA-256, AES-GCM, and ChaCha20-Poly1305 at each size.
3. Test PKCS#7 padding at exact multiples and one byte over.
4. Test PBKDF2 with iteration counts 1, 2, and a realistic large value.
5. Test a 32-bit nonce counter near its maximum.
6. Clean up.

## Commands and Code

Save as `test_boundary.py`:

```python
import unittest, os, hashlib, struct
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes

SIZES = [0, 1, 15, 16, 17, 31, 32, 33, 4096]

class BoundaryTests(unittest.TestCase):

    def test_hash_boundaries(self):
        for n in SIZES:
            data = os.urandom(n)
            self.assertEqual(len(hashlib.sha256(data).digest()), 32)
            self.assertEqual(len(hashlib.sha512(data).digest()), 64)

    def test_aes_gcm_boundaries(self):
        aes = AESGCM(AESGCM.generate_key(bit_length=256))
        for n in SIZES:
            pt = os.urandom(n)
            blob = aes.encrypt(os.urandom(12), pt, None)
            self.assertEqual(len(blob), n + 16, f"bad length at size {n}")

    def test_chacha_boundaries(self):
        cc = ChaCha20Poly1305(ChaCha20Poly1305.generate_key())
        for n in SIZES:
            pt = os.urandom(n)
            blob = cc.encrypt(os.urandom(12), pt, None)
            self.assertEqual(len(blob), n + 16, f"bad length at size {n}")

    def test_pkcs7_boundaries(self):
        BLOCK = 16
        def pad(data):
            k = BLOCK - (len(data) % BLOCK)
            return data + bytes([k]) * k
        for n in (0, 1, 15, 16, 17, 32):
            padded = pad(os.urandom(n))
            self.assertEqual(len(padded) % BLOCK, 0)
            self.assertTrue(1 <= padded[-1] <= BLOCK)

    def test_pbkdf2_parameter_boundaries(self):
        for c in (1, 2, 1000):
            dk = PBKDF2HMAC(algorithm=hashes.SHA256(), length=32,
                            salt=b"lab", iterations=c).derive(b"password")
            self.assertEqual(len(dk), 32)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

A nonce counter boundary check near the 32-bit limit:

```python
MAX_COUNTER = (1 << 32) - 1

def nonce_from_counter(prefix: bytes, counter: int) -> bytes:
    if counter > MAX_COUNTER:
        raise ValueError("counter exceeds 32-bit nonce space")
    return prefix + struct.pack(">I", counter)

prefix = os.urandom(8)
print("last valid nonce:", nonce_from_counter(prefix, MAX_COUNTER).hex())
try:
    nonce_from_counter(prefix, MAX_COUNTER + 1)
    print("UNEXPECTED SUCCESS")
except ValueError:
    print("counter overflow rejected")
```

Run the suite:

```bash
python -m unittest -v test_boundary
```

## Expected Output

Illustrative output from a local run:

```text
test_aes_gcm_boundaries ... ok
test_chacha_boundaries ... ok
test_hash_boundaries ... ok
test_pbkdf2_parameter_boundaries ... ok
test_pkcs7_boundaries ... ok

----------------------------------------------------------------------
Ran 5 tests in 0.004s

OK
last valid nonce: 7c1de0a94b2f3f68ffffffff
counter overflow rejected
```

The nonce prefix differs each run; the counter portion `ffffffff` is the meaningful part.

## Technical Explanation

Boundary testing is motivated by the way implementations handle blocks and lengths. Many bugs occur when an input is exactly one block, one byte less than a block, or one byte more. A hash of empty input is valid and has a well-known digest. AEAD encryption of empty plaintext produces only a tag. Padding of an already aligned input adds a whole block, which is a classic off-by-one trap.

KDF iteration counts have boundaries too. An iteration count of one is valid but weak. A count of zero is invalid or undefined and should be rejected. Testing both one and a realistic value ensures the API is used correctly.

A 32-bit counter can represent values up to $2^{32} - 1$. In a hybrid nonce, the counter portion must never wrap, because wrapping would repeat a nonce under the same prefix and key. The check shown above rejects overflow rather than silently truncating.

## Mathematical Explanation

For PKCS#7 padding with block size $b = 16$, the number of padding bytes is:

\[
k = b - (n \bmod b)
\]

When $n \bmod b = 0$, $k = b$, so a full block is added. This is the boundary that naive implementations often get wrong by using $k = b - (n \bmod b)$ without the special case, or by allowing $k = 0$.

For an AEAD tag of $t = 16$ bytes, ciphertext length is always $n + t$. Verifying this identity at each boundary detects accidental extra padding or missing tags.

For a 32-bit counter, the maximum representable value is $2^{32} - 1 = 4294967295$. Attempting to encode $2^{32}$ in four bytes raises a structured error or truncates, depending on the API; explicit validation removes ambiguity.

## Security Analysis

The lab is local and uses only dummy data. Its defensive role is finding correctness bugs that could corrupt data or weaken security. A padding implementation that accepts a zero-length pad can enable a padding oracle; see [[Padding-Oracle-Local-Lab]]. A nonce counter that wraps can repeat nonces; see [[Nonce-Reuse-Demonstration]].

Boundary tests do not prove security. They find a specific class of implementation errors and should be combined with official vectors and negative tests.

## Verification

Confirm four results. First, all five tests pass. Second, the AEAD output length is exactly $n + 16$ at every size. Third, padding always adds between 1 and 16 bytes and produces a multiple of 16. Fourth, the counter overflow is rejected. Add an assertion that the maximum counter nonce is exactly 12 bytes long.

## Common Errors

- A padding implementation adds zero bytes for a 16-byte input. That is wrong; PKCS#7 adds a full block.
- An AEAD output length of $n + 12$ indicates the tag was omitted or truncated.
- An iteration count of zero is accepted silently. Add explicit validation in production code.
- A counter near $2^{32}$ produces a 12-byte nonce with a wrapped counter because `to_bytes` was given too few bytes. Validate the range first.

## Troubleshooting

Print the size and the actual output length in assertion messages. For padding, print the final byte and the padded length. If a boundary test fails for one size only, reproduce that size alone with a fixed input so the result is repeatable.

## Cleanup

```bash
rm -f test_boundary.py
cd ~
```

## Knowledge Check

1. Why are block-aligned inputs important boundaries?
2. What is the correct PKCS#7 padding length for a 16-byte input with 16-byte blocks?
3. What is the output length of AES-GCM for an empty plaintext?
4. Why must a 32-bit nonce counter be checked for overflow?

Answers: (1) they trigger full-block padding and off-by-one errors; (2) 16 bytes; (3) 16 bytes, the tag; (4) wrapping would repeat a nonce under the same key.

## References

- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
