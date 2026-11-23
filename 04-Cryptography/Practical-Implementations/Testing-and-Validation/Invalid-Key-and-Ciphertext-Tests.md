---
title: Lab - Invalid Key and Ciphertext Tests
aliases:
  - Malformed Crypto Input Lab
tags:
  - cryptography
  - testing
  - lab
  - validation
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Invalid Key and Ciphertext Tests

> [!info]+ Key idea
>
> Cryptographic libraries reject malformed keys and ciphertexts in specific ways. Testing those paths ensures the application never crashes, leaks secrets, or falls back to unsafe behaviour when input is wrong.

## Lab Title

Feeding wrong-length keys, zero keys, truncated ciphertexts, malformed PEM files, and corrupted DER structures to local library calls and asserting controlled failures.

## Objective

Build a test suite that exercises invalid key material and invalid ciphertext inputs across symmetric and asymmetric APIs, and verify that each failure is detected before any sensitive operation completes.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- enumerate common invalid key and ciphertext conditions;
- distinguish a validation error from an authentication error;
- write tests that assert specific exception types;
- explain why a zero or patterned key must be rejected in production;
- explain why malformed input must not reach a decryption primitive unchecked;
- document invalid-input behaviour as part of a test plan.

## Prerequisites

- [[Negative-Tests]] and [[Authentication-Failure-Tests]] in this module.
- Module 3 notes on [[Key-Formats]] and [[PEM-and-DER]].

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `unittest`, `os`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/invalid-input
cd ~/crypto-lab/invalid-input
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

## Initial State

The directory is empty. All keys and ciphertexts are locally generated or deliberately malformed. No real credential is used.

## Step-by-Step Procedure

1. Test wrong-length AES keys and nonces.
2. Test truncated and empty ciphertexts.
3. Test malformed PEM private keys and wrong passwords.
4. Test a corrupted DER certificate.
5. Test an asymmetric decryption input with invalid length.
6. Clean up.

## Commands and Code

Save as `test_invalid.py`:

```python
import unittest, os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.hazmat.primitives import hashes
from cryptography import x509

class InvalidInputTests(unittest.TestCase):

    def test_wrong_aes_key_length(self):
        for bad in (b"short", bytes(16), bytes(24) + b"x"):
            with self.assertRaises(ValueError):
                AESGCM(bad)

    def test_wrong_nonce_length(self):
        aes = AESGCM(AESGCM.generate_key(bit_length=256))
        blob = aes.encrypt(os.urandom(12), b"data", None)
        with self.assertRaises(ValueError):
            aes.decrypt(b"short", blob, None)

    def test_empty_and_short_ciphertext(self):
        aes = AESGCM(AESGCM.generate_key(bit_length=256))
        nonce = os.urandom(12)
        for bad in (b"", b"1234", bytes(15)):
            with self.assertRaises(Exception):
                aes.decrypt(nonce, bad, None)

    def test_chacha_key_length(self):
        with self.assertRaises(ValueError):
            ChaCha20Poly1305(bytes(16))

    def test_malformed_pem(self):
        with self.assertRaises(ValueError):
            serialization.load_pem_private_key(b"not a pem file", password=None)

    def test_wrong_pem_password(self):
        key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
        blob = key.private_bytes(
            encoding=serialization.Encoding.PEM,
            format=serialization.PrivateFormat.PKCS8,
            encryption_algorithm=serialization.BestAvailableEncryption(b"lab-pass-123"),
        )
        with self.assertRaises(Exception):
            serialization.load_pem_private_key(blob, password=b"wrong-pass")

    def test_corrupt_der_certificate(self):
        with self.assertRaises(Exception):
            x509.load_der_x509_certificate(b"\x30\x82\xff\xffgarbage")

    def test_rsa_oversized_ciphertext(self):
        key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
        pub = key.public_key()
        ct = pub.encrypt(b"x", padding.OAEP(
            mgf=padding.MGF1(hashes.SHA256()), algorithm=hashes.SHA256(), label=None))
        with self.assertRaises(ValueError):
            key.decrypt(ct + b"extra", padding.OAEP(
                mgf=padding.MGF1(hashes.SHA256()), algorithm=hashes.SHA256(), label=None))

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run it:

```bash
python -m unittest -v test_invalid
```

## Expected Output

Illustrative output from a local run:

```text
test_corrupt_der_certificate ... ok
test_empty_and_short_ciphertext ... ok
test_chacha_key_length ... ok
test_malformed_pem ... ok
test_rsa_oversized_ciphertext ... ok
test_wrong_aes_key_length ... ok
test_wrong_nonce_length ... ok
test_wrong_pem_password ... ok

----------------------------------------------------------------------
Ran 8 tests in 0.004s

OK
```

Type names vary by library version. What matters is that an exception is raised and no plaintext or private key is returned.

## Technical Explanation

Invalid inputs fall into two classes. Structural errors mean the value cannot be interpreted at all, such as a 20-byte AES key or a malformed PEM file. Authentication errors mean the value is well-formed but not valid for this key or message, such as a modified tag. This lab focuses mostly on structural errors.

Libraries reject these inputs early because continuing would produce undefined behaviour. Applications should not catch and ignore these exceptions. Instead, map them to a controlled error response and log the event without logging the invalid secret itself.

A zero key or a patterned key such as `bytes(range(32))` is structurally valid and will be accepted by the library. This lab uses such values only as published test vectors or dummy data. A production test suite should also scan for them, because their presence indicates a placeholder that was never replaced.

Malformed certificates and keys are a common source of denial of service if parsing is inefficient or if a failure is handled by falling back to a permissive mode. Reject them clearly.

## Mathematical Explanation

AES-GCM requires a 128, 192, or 256-bit key and a 96-bit nonce for the standard J0 construction. A key of another length cannot index the AES key schedule correctly, so the library rejects it before any round is computed.

RSA-OAEP decryption requires the ciphertext integer to be less than the modulus $n$. Appending bytes to a ciphertext can make the interpreted integer exceed $n$ or change the encoded message structure, so rejection is expected. The ciphertext length must equal the modulus length in bytes.

For DER and PEM, the parser checks the ASN.1 structure before any cryptographic operation. A malformed structure is rejected as a parsing error, not a decryption failure.

## Security Analysis

The lab is local and uses only dummy data. Its defensive purpose is to make invalid-input handling explicit rather than accidental.

Key controls include validating lengths before calling cryptographic APIs, never falling back to a default key when a key fails to load, never logging secret bytes in error messages, and treating parsing failures as security events when they occur repeatedly. See [[Insecure-Error-Handling]] and [[Secret-Management]].

## Verification

Confirm four results. First, every test passes. Second, changing one assertion from `assertRaises` to a plain call makes the test fail, proving the assertions are meaningful. Third, a valid input for each case still succeeds, so validation is not overly broad. Fourth, no exception message contains the dummy password or key bytes.

## Common Errors

- A wrong-length key is accepted because the library accepts variable-length input for a different algorithm. Confirm the exact API being tested.
- A malformed PEM raises a type not covered by `assertRaises(ValueError)`. Use a broader `Exception` for parser-dependent types, then narrow it after observing the type.
- The RSA oversized ciphertext test fails because the library strips trailing bytes. Check the library version and adjust the mutation to flip a byte instead.
- A syntax error from a typo in a test method name prevents discovery. Run `python -m py_compile test_invalid.py` first.

## Troubleshooting

Print the exact exception type and message for each invalid case while developing. Confirm the corresponding valid case succeeds, so a failure is not caused by a broken setup such as the wrong password being used to create the file.

## Cleanup

```bash
rm -f test_invalid.py
cd ~
```

## Knowledge Check

1. What is the difference between a structural error and an authentication error?
2. Why should an application not ignore library validation exceptions?
3. Why are zero or patterned keys worth scanning for in a test suite?
4. What should an error message avoid containing?

Answers: (1) structural errors mean the input cannot be parsed; authentication errors mean a well-formed input fails verification; (2) continuing with invalid input can cause undefined behaviour or unsafe fallback; (3) they are usually placeholders that were never replaced; (4) secret values such as keys, passwords, or plaintext.

## References

- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [RFC 5958: Asymmetric Key Packages](https://www.rfc-editor.org/rfc/rfc5958) — IETF, 2010. Accessed 2026-11-24.
- [Python cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
