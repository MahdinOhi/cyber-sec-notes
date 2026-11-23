---
title: Lab - Authentication Failure Tests
aliases:
  - Tag Verification Failure Lab
tags:
  - cryptography
  - testing
  - lab
  - authentication
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Authentication Failure Tests

> [!info]+ Key idea
>
> An authentication failure test proves that a modified tag, a wrong key, or a changed associated data value causes rejection before any plaintext is released.

## Lab Title

Testing authentication failure paths for AES-GCM, ChaCha20-Poly1305, and HMAC, including associated-data changes and wrong-algorithm substitution.

## Objective

Create valid authenticated artefacts locally, then mutate each input dimension one at a time and assert that verification fails. Record which mutations are detected and discuss what that says about the construction.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- define what counts as an authentication failure;
- test tag, key, nonce, and associated-data mutations independently;
- explain why associated data must be authenticated;
- distinguish a generic failure from a specific exception;
- explain why verification must happen before plaintext is released;
- document authentication coverage in a test plan.

## Prerequisites

- [[Negative-Tests]] in this module.
- Module 2 notes on [[AEAD]] and Module 4 notes on [[HMAC]].

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `unittest` and `os`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/auth-fail
cd ~/crypto-lab/auth-fail
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

## Initial State

The directory is empty. All keys, nonces, messages, and associated data are locally generated dummy values.

## Step-by-Step Procedure

1. Create valid ciphertexts with AES-GCM and ChaCha20-Poly1305.
2. Mutate the tag, the key, the nonce, the ciphertext, and the associated data one at a time.
3. Assert that each mutation is rejected.
4. Repeat with HMAC over a dummy message.
5. Test a wrong-algorithm substitution where a ChaCha20 key is used with AES-GCM.
6. Clean up.

## Commands and Code

Save as `test_auth_fail.py`:

```python
import unittest, os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305
from cryptography.hazmat.primitives import hashes, hmac

AES_KEY = AESGCM.generate_key(bit_length=256)
CHACHA_KEY = ChaCha20Poly1305.generate_key()
NONCE = os.urandom(12)
AAD = b"lab/authentication/v1"
MSG = b"local authentication failure test message"

AES_BLOB = AESGCM(AES_KEY).encrypt(NONCE, MSG, AAD)
CHACHA_BLOB = ChaCha20Poly1305(CHACHA_KEY).encrypt(NONCE, MSG, AAD)

class AuthenticationFailureTests(unittest.TestCase):

    def expect_reject(self, fn):
        with self.assertRaises(Exception):
            fn()

    def test_aes_tag_mutation(self):
        bad = bytearray(AES_BLOB); bad[-1] ^= 1
        self.expect_reject(lambda: AESGCM(AES_KEY).decrypt(NONCE, bytes(bad), AAD))

    def test_aes_ciphertext_mutation(self):
        bad = bytearray(AES_BLOB); bad[0] ^= 1
        self.expect_reject(lambda: AESGCM(AES_KEY).decrypt(NONCE, bytes(bad), AAD))

    def test_aes_aad_mutation(self):
        bad_aad = AAD[:-1] + b"2"
        self.expect_reject(lambda: AESGCM(AES_KEY).decrypt(NONCE, AES_BLOB, bad_aad))

    def test_aes_wrong_nonce(self):
        self.expect_reject(lambda: AESGCM(AES_KEY).decrypt(os.urandom(12), AES_BLOB, AAD))

    def test_chacha_tag_mutation(self):
        bad = bytearray(CHACHA_BLOB); bad[-8] ^= 1
        self.expect_reject(lambda: ChaCha20Poly1305(CHACHA_KEY).decrypt(NONCE, bytes(bad), AAD))

    def test_chacha_aad_mutation(self):
        self.expect_reject(lambda: ChaCha20Poly1305(CHACHA_KEY).decrypt(
            NONCE, CHACHA_BLOB, b"lab/authentication/v2"))

    def test_wrong_algorithm_key(self):
        self.expect_reject(lambda: AESGCM(CHACHA_KEY).decrypt(NONCE, AES_BLOB, AAD))

    def test_hmac_mutation(self):
        m = hmac.HMAC(AES_KEY, hashes.SHA256()); m.update(MSG)
        tag = m.finalize()
        bad = bytearray(tag); bad[0] ^= 1
        m2 = hmac.HMAC(AES_KEY, hashes.SHA256()); m2.update(MSG)
        self.expect_reject(lambda: m2.verify(bytes(bad)))

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run it:

```bash
python -m unittest -v test_auth_fail
```

## Expected Output

Illustrative output from a local run:

```text
test_aes_aad_mutation ... ok
test_aes_ciphertext_mutation ... ok
test_aes_tag_mutation ... ok
test_aes_wrong_nonce ... ok
test_chacha_aad_mutation ... ok
test_chacha_tag_mutation ... ok
test_hmac_mutation ... ok
test_wrong_algorithm_key ... ok

----------------------------------------------------------------------
Ran 8 tests in 0.004s

OK
```

## Technical Explanation

Authenticated encryption binds four things into one tag: the key, the nonce, the ciphertext, and the associated data. A change to any of them should cause rejection. Testing each dimension separately proves that all four are actually covered.

Associated data is especially important in file and protocol formats. Headers containing version numbers, key identifiers, or routing information are often stored in plaintext because a reader needs them before decryption. If the header is not authenticated, an attacker can change a key identifier or a version and redirect the decryption path. See [[File-Encryption-with-AES-GCM]] for a format that binds its header.

The wrong-algorithm test is a practical guard against key confusion. If two systems accidentally share key bytes but use different algorithms, authentication should fail rather than silently producing garbage. Because AES-GCM keys are 32 bytes here, the ChaCha20 key has the right length but the wrong derived values, so the tag check fails.

Verification must happen before plaintext is released. A library such as `cryptography` enforces this by returning plaintext only from a successful `decrypt` call. Application code that reads ciphertext into a buffer and processes it before checking a separate tag is making a dangerous mistake.

## Mathematical Explanation

For AEAD decryption, the receiver recomputes the tag from the received ciphertext and associated data and compares it with the received tag:

\[
T' = \text{MAC}_K(A, C, n) \quad \text{accept only if} \quad T' = T
\]

Changing any input changes $T'$ with probability $1 - 2^{-t}$ for a $t$-bit tag. For $t = 128$, an accidental match is negligible. For HMAC-SHA-256 the same reasoning applies with a 256-bit tag.

The comparison itself must be constant-time; see [[Timing-Leakage-Lab]]. Library implementations handle this.

## Security Analysis

The lab performs only local mutations of local artefacts. It does not attack any external system. Its defensive value is coverage documentation: a table of which authentication dimensions are tested and which are not.

Failures in this area often come from custom formats where a tag is computed over only part of the message, or where an application checks the tag after acting on the plaintext. Those bugs are invisible to positive tests and are caught only by the kind of mutation tests shown here.

## Verification

Confirm four results. First, all eight tests pass. Second, removing the AAD mutation tests leaves a coverage gap that should be recorded. Third, a decryption function that returns plaintext before checking the tag would cause at least the tag mutation tests to fail if the test asserted on returned values, so add such an assertion in your own suite. Fourth, the wrong-algorithm test fails as expected, proving keys are not interchangeable across algorithms.

## Common Errors

- A tag mutation test flips a byte in the ciphertext instead of the tag. The final 16 bytes of an AES-GCM blob are the tag.
- An AAD change appears to succeed because the wrong AAD was passed in the original encryption too. Print and compare the AAD bytes.
- A HMAC verification test uses a new HMAC object with different parameters. Rebuild the object with the same key and algorithm.
- A wrong-algorithm test uses keys of different lengths, causing a length error rather than an authentication failure. Use two 32-byte keys as above.

## Troubleshooting

For each failing case, print the exception type. An authentication failure should be an `InvalidTag` or HMAC verification error, not a `ValueError` about lengths. If the wrong exception appears, the test may be exercising the wrong code path.

## Cleanup

```bash
rm -f test_auth_fail.py
cd ~
```

## Knowledge Check

1. Which four inputs should an AEAD tag bind?
2. Why is associated data often left unencrypted?
3. Why must verification happen before plaintext is used?
4. What does the wrong-algorithm test demonstrate?

Answers: (1) key, nonce, ciphertext, and associated data; (2) readers need header information before decryption; (3) otherwise an attacker can cause effects based on forged data; (4) key bytes are not interchangeable between algorithms and misuse should fail loudly.

## References

- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — National Institute of Standards and Technology, 2008. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
