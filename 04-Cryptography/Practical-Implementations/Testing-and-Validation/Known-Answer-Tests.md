---
title: Lab - Known-Answer Tests
aliases:
  - KAT Lab
tags:
  - cryptography
  - testing
  - lab
  - vectors
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Known-Answer Tests

> [!info]+ Key idea
>
> A known-answer test feeds fixed inputs to an implementation and compares the output with a fixed expected value. It is the simplest way to detect a broken primitive before any protocol is built on top of it.

## Lab Title

Writing and running a small known-answer test suite for AES-ECB, SHA-256, HMAC-SHA-256, and HKDF using published vectors.

## Objective

Create a test file that checks four implementations against official published answers, run it locally, and deliberately break one implementation to confirm the suite catches the error.

## Difficulty

Beginner.

## Learning Outcomes

After finishing this lab the learner can:

- define a known-answer test and distinguish it from a round-trip test;
- use published FIPS and RFC vectors as expected values;
- write assertions that fail loudly with a useful message;
- run the suite with Python's `unittest` module;
- explain why a KAT cannot prove absence of all bugs;
- add a negative check that confirms the test actually detects a change.

## Prerequisites

- Module 2 notes on [[Advanced-Encryption-Standard]] and Module 4 notes on [[HMAC]] and [[HKDF]].
- Python 3.11+ with `cryptography`.

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `unittest` from the standard library

## Environment Setup

```bash
mkdir -p ~/crypto-lab/kat
cd ~/crypto-lab/kat
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print(cryptography.__version__)"
```

## Initial State

The directory is empty. All expected values used below are published vectors from FIPS 197, FIPS 180-4, RFC 4231, and RFC 5869. They were recomputed locally with `cryptography` 50.0.0 on 2026-11-24 before being written into this lab.

## Step-by-Step Procedure

1. Create a test file containing four KATs.
2. Run the suite and confirm all four pass.
3. Change one expected value to a wrong value and confirm the suite fails.
4. Restore the value and add a check that a wrong key produces a different AES output.
5. Clean up.

## Commands and Code

Save as `test_kat.py`:

```python
import unittest, hashlib
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import hashes, hmac
from cryptography.hazmat.primitives.kdf.hkdf import HKDF

class KnownAnswerTests(unittest.TestCase):

    def test_aes128_fips197(self):
        key = bytes.fromhex("000102030405060708090a0b0c0d0e0f")
        pt = bytes.fromhex("00112233445566778899aabbccddeeff")
        expected = "69c4e0d86a7b0430d8cdb78070b4c55a"
        e = Cipher(algorithms.AES(key), modes.ECB()).encryptor()
        actual = (e.update(pt) + e.finalize()).hex()
        self.assertEqual(actual, expected, "FIPS 197 AES-128 vector failed")

    def test_sha256_abc(self):
        expected = "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"
        actual = hashlib.sha256(b"abc").hexdigest()
        self.assertEqual(actual, expected, "FIPS 180-4 SHA-256 vector failed")

    def test_hmac_sha256_rfc4231(self):
        key = bytes([0x0b]) * 20
        data = b"Hi There"
        expected = "b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7"
        m = hmac.HMAC(key, hashes.SHA256())
        m.update(data)
        self.assertEqual(m.finalize().hex(), expected, "RFC 4231 HMAC vector failed")

    def test_hkdf_rfc5869(self):
        ikm = bytes([0x0b]) * 22
        salt = bytes.fromhex("000102030405060708090a0b0c")
        info = bytes.fromhex("f0f1f2f3f4f5f6f7f8f9")
        expected = "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865"
        actual = HKDF(algorithm=hashes.SHA256(), length=42, salt=salt, info=info).derive(ikm)
        self.assertEqual(actual.hex(), expected, "RFC 5869 HKDF vector failed")

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run it:

```bash
python -m unittest -v test_kat
```

## Expected Output

Illustrative output from a local run:

```text
test_aes128_fips197 (test_kat.KnownAnswerTests.test_aes128_fips197) ... ok
test_hkdf_rfc5869 (test_kat.KnownAnswerTests.test_hkdf_rfc5869) ... ok
test_hmac_sha256_rfc4231 (test_kat.KnownAnswerTests.test_hmac_sha256_rfc4231) ... ok
test_sha256_abc (test_kat.KnownAnswerTests.test_sha256_abc) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.002s

OK
```

After changing one expected value, the output includes:

```text
AssertionError: FIPS 197 AES-128 vector failed
```

## Technical Explanation

A KAT has three parts: a fixed input, a fixed expected output published by a trustworthy source, and a comparison. It tests the implementation of a primitive independently of any protocol. If the AES KAT fails, no amount of protocol-level testing can rescue the system.

The vectors in this lab are from primary standards. FIPS 197 Appendix B gives the AES-128 example with key `000102...0f` and plaintext `001122...ff`, output `69c4e0d86a7b0430d8cdb78070b4c55a`. FIPS 180-4 gives SHA-256 of `abc`. RFC 4231 Test Case 1 gives the HMAC-SHA-256 value for a 20-byte `0x0b` key and message `Hi There`. RFC 5869 Test Case 1 gives the HKDF output for a 22-byte `0x0b` input keying material with the stated salt and info.

A KAT checks one point in the input space. It does not test long inputs, unusual lengths, error paths, or interactions with other code. Those are the jobs of [[Boundary-Tests]], [[Negative-Tests]], and [[Interoperability-Tests]].

## Mathematical Explanation

For AES, the KAT verifies the full substitution-permutation network for one key and one block. The expected value is computed from the standard's S-box, shift rows, mix columns, and add round key operations over ten rounds; see [[AES-Internal-Architecture]].

For HMAC, the KAT verifies both nested hash operations and the ipad and opad construction:

\[
\text{HMAC}_K(m) = H((K \oplus \text{opad}) \| H((K \oplus \text{ipad}) \| m))
\]

For HKDF, the KAT verifies the extract and expand stages. A wrong salt, info string, or output length changes the derived bytes, which is why the test pins all of them.

## Security Analysis

Running KATs is a local, harmless activity. The defensive value is early detection of implementation errors, including wrong byte order, off-by-one errors in padding, incorrect parameter encoding, and accidental use of a deprecated algorithm variant.

A KAT suite must be maintained. When a library is upgraded, re-run the suite. If a vector fails after an upgrade, investigate before changing the expected value; the expected value comes from the standard, not from the implementation.

## Verification

Confirm four things. First, all four tests pass. Second, changing an expected value causes a failure with a clear message. Third, changing the key in the AES test changes the output, proving the test is sensitive to inputs. Fourth, the suite runs in well under a second, so it can be part of every build.

## Common Errors

- `ModuleNotFoundError` for `cryptography`: activate the virtual environment first.
- A hex comparison fails because of uppercase versus lowercase. `hex()` always returns lowercase, so write expected values in lowercase.
- The HKDF test fails because the salt or info bytes were typed with a missing leading zero. Use `bytes.fromhex` with an even number of hex digits.
- A test passes even after the implementation is broken. Confirm that the assertion is actually executed and not inside an uncalled helper.

## Troubleshooting

Print the actual value next to the expected value when a test fails. Use `assertEqual` with a message, as in the examples, so the failure identifies the vector. Confirm the library version, because very old versions may not support the same APIs.

## Cleanup

```bash
rm -f test_kat.py
cd ~
```

## Knowledge Check

1. What are the three parts of a known-answer test?
2. Why should expected values come from a standard rather than from your own implementation?
3. What kinds of bugs does a KAT not catch?
4. Why is `compare_digest` unnecessary for comparing hex strings in a KAT?

Answers: (1) fixed input, published expected output, comparison; (2) otherwise the test merely confirms the implementation agrees with itself; (3) boundary errors, error paths, and integration problems; (4) no secret is involved, so timing carries no information.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [RFC 4231: Identifiers and Test Vectors for HMAC-SHA-224, HMAC-SHA-256, HMAC-SHA-384, and HMAC-SHA-512](https://www.rfc-editor.org/rfc/rfc4231) — IETF, 2005. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html) — Python Software Foundation, current. Accessed 2026-11-24.
