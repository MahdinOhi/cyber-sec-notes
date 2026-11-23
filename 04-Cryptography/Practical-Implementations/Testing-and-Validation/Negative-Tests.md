---
title: Lab - Negative Tests
aliases:
  - Negative Cryptographic Testing Lab
tags:
  - cryptography
  - testing
  - lab
  - errors
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Negative Tests

> [!info]+ Key idea
>
> A negative test checks that invalid input is rejected. In cryptography this is not optional: a function that accepts bad keys, bad tags, or malformed ciphertext is a security bug even if all positive tests pass.

## Lab Title

Designing negative tests for wrong keys, wrong nonces, modified tags, truncated ciphertext, invalid lengths, and malformed headers in a local AES-GCM tool.

## Objective

Write a suite whose expected outcome is an exception or a false result for every invalid input, then verify that no test passes by accident because of a poorly written assertion.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- define a negative test and explain its security role;
- enumerate invalid inputs for an AEAD decryption function;
- write assertions that fail when an exception is not raised;
- distinguish an expected exception from an unexpected one;
- explain why fail-open behaviour is dangerous;
- integrate negative tests into an existing round-trip suite.

## Prerequisites

- [[Round-Trip-Tests]] and [[Authentication-Failure-Tests]] in this module.
- Module 6 notes on [[Insecure-Error-Handling]].

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `unittest` from the standard library

## Environment Setup

```bash
mkdir -p ~/crypto-lab/negative
cd ~/crypto-lab/negative
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

## Initial State

The directory is empty. Keys, nonces, and messages are generated locally. Every invalid case is derived from a locally created valid case.

## Step-by-Step Procedure

1. Create a valid AES-GCM ciphertext with a header.
2. Write negative tests for six invalid conditions.
3. Use `assertRaises` so the test fails if no exception occurs.
4. Add a test that checks the error message does not reveal the key or plaintext.
5. Mutate the implementation to fail open and confirm the suite catches it.
6. Clean up.

## Commands and Code

Save as `test_negative.py`:

```python
import unittest, os, struct
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

KEY = AESGCM.generate_key(bit_length=256)
WRONG = AESGCM.generate_key(bit_length=256)
NONCE = os.urandom(12)
WRONG_NONCE = os.urandom(12)
HEADER = struct.pack(">4sI", b"NGM1", 1)
PLAINTEXT = b"local negative test data"

BLOB = AESGCM(KEY).encrypt(NONCE, PLAINTEXT, HEADER)

def decrypt(blob: bytes, key: bytes = KEY, nonce: bytes = NONCE, header: bytes = HEADER):
    if len(nonce) != 12:
        raise ValueError("nonce must be 12 bytes")
    if len(blob) < 16:
        raise ValueError("ciphertext too short")
    return AESGCM(key).decrypt(nonce, blob, header)

class NegativeTests(unittest.TestCase):

    def test_wrong_key(self):
        with self.assertRaises(Exception):
            decrypt(BLOB, key=WRONG)

    def test_wrong_nonce(self):
        with self.assertRaises(Exception):
            decrypt(BLOB, nonce=WRONG_NONCE)

    def test_wrong_header(self):
        with self.assertRaises(Exception):
            decrypt(BLOB, header=HEADER[:-1] + b"\x02")

    def test_modified_tag(self):
        bad = bytearray(BLOB)
        bad[-1] ^= 1
        with self.assertRaises(Exception):
            decrypt(bytes(bad))

    def test_truncated_ciphertext(self):
        with self.assertRaises(ValueError):
            decrypt(BLOB[:8])

    def test_bad_nonce_length(self):
        with self.assertRaises(ValueError):
            decrypt(BLOB, nonce=b"short")

    def test_error_message_has_no_secret(self):
        try:
            decrypt(BLOB, key=WRONG)
            self.fail("wrong key was accepted")
        except Exception as exc:
            text = str(exc).lower()
            self.assertNotIn("key", text)
            self.assertNotIn("plaintext", text)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run it:

```bash
python -m unittest -v test_negative
```

## Expected Output

Illustrative output from a local run:

```text
test_bad_nonce_length ... ok
test_error_message_has_no_secret ... ok
test_modified_tag ... ok
test_truncated_ciphertext ... ok
test_wrong_header ... ok
test_wrong_key ... ok
test_wrong_nonce ... ok

----------------------------------------------------------------------
Ran 7 tests in 0.004s

OK
```

If a test reports "UNEXPECTED SUCCESS" or fails because no exception was raised, that is a real security failure in the code under test.

## Technical Explanation

Positive tests assert that correct input produces correct output. Negative tests assert that incorrect input produces a controlled failure. Both are necessary. A decryption function that returns plaintext regardless of tag validity would pass every round-trip test, yet completely defeat authenticated encryption.

`unittest`'s `assertRaises` context manager makes the expectation explicit and fails the test if no exception is raised. Catching a broad `Exception` is acceptable here for library authentication failures, but production code should catch the specific exception type and map it to a generic error.

The error-message test checks that failures do not leak sensitive context. An exception that prints the expected key, plaintext, or internal state is itself a side channel. See [[Insecure-Error-Handling]] in Module 6.

Negative tests also cover validation at trust boundaries, such as nonce length and minimum ciphertext length. Those checks prevent confusing library errors and make behaviour predictable.

## Mathematical Explanation

For an AEAD cipher, decryption is a function $D_K(n, C, A)$ that is defined only when the tag verifies. The expected behaviour on invalid input is an error, not a value. Formally:

\[
\Pr[D_K(n, C', A) \ne \bot] \le 2^{-t}
\]

where $C'$ is a modified ciphertext, $t$ is the tag length in bits, and $\bot$ denotes rejection. For a 128-bit tag, the probability that a random modification is accepted is negligible. A negative test that flips one bit should therefore always observe rejection.

## Security Analysis

The lab is entirely local. Its defensive purpose is to ensure that invalid data never silently becomes valid plaintext. Fail-open behaviour is dangerous because callers may process the returned bytes as trusted.

Design rules include validating lengths and formats before cryptographic operations, using constant-time tag checks from the library, returning a single generic error for all authentication failures, and logging failures without logging secrets. Never use an exception message as a debugging channel in production.

## Verification

Confirm four results. First, all seven tests pass. Second, removing the tag flips test from the suite makes the suite weaker, proving each negative case matters. Third, changing the decrypt function to return plaintext on tag failure makes at least three tests fail. Fourth, the error-message test does not itself print the secret. That mutation step is the most important verification: a negative test that cannot fail is worthless.

## Common Errors

- A negative test passes because the wrong exception type was raised for the wrong reason, such as a length check instead of a tag failure. Assert the specific exception when possible.
- A modified-tag test accidentally flips a byte of the nonce or header, producing a different failure. Flip the final byte of the blob, which is the tag.
- An error message contains the word "key" as part of a library class name, failing the message test. Adjust the assertion to look for actual values rather than words.
- `assertRaises(Exception)` is too broad and hides a programming error. Narrow it to `InvalidTag` or `ValueError` where the library provides specific types.

## Troubleshooting

Print the exception type and message for each negative case while developing the suite. Confirm the valid BLOB decrypts correctly before adding negative cases, so a failure is not caused by a broken setup.

## Cleanup

```bash
rm -f test_negative.py
cd ~
```

## Knowledge Check

1. What does a negative test assert?
2. Why can a round-trip suite miss a missing authentication check?
3. Why should error messages avoid secrets?
4. How do you verify that a negative test is meaningful?

Answers: (1) that invalid input is rejected in a controlled way; (2) because encryption and decryption can still invert each other without a tag check; (3) messages can be logged or shown to users and become a side channel; (4) deliberately break the implementation and confirm the test fails.

## References

- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [Python unittest assertRaises documentation](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertRaises) — Python Software Foundation, current. Accessed 2026-11-24.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [FIPS 140-3: Security Requirements for Cryptographic Modules](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf) — National Institute of Standards and Technology, March 2019. Accessed 2026-11-24.
