---
title: Lab - Round-Trip Tests
aliases:
  - Encryption Decryption Round Trip Lab
tags:
  - cryptography
  - testing
  - lab
  - correctness
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Round-Trip Tests

> [!info]+ Key idea
>
> A round-trip test encrypts something and decrypts it again, then checks that the original bytes came back. It proves correctness, not security, so it must be paired with negative tests.

## Lab Title

Building round-trip tests for AES-GCM, ChaCha20-Poly1305, and a versioned file format, including property-style tests over many random inputs.

## Objective

Write tests that verify decrypt(encrypt(m)) equals m for several primitives and input sizes, then show why a round-trip test alone cannot detect a cipher that ignores its nonce or tag.

## Difficulty

Beginner to intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- define a round-trip test and state what it proves;
- write round-trip tests for multiple AEAD algorithms;
- test a range of input lengths, including empty input;
- use a simple property-style loop with random inputs;
- explain why a round-trip test cannot detect nonce reuse or missing authentication;
- combine round-trip and negative tests into a minimal useful suite.

## Prerequisites

- [[Known-Answer-Tests]] and [[Official-Test-Vectors]] in this module.
- Module 2 notes on [[Authenticated-Encryption]].

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `unittest` and `os` from the standard library

## Environment Setup

```bash
mkdir -p ~/crypto-lab/roundtrip
cd ~/crypto-lab/roundtrip
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('ready')"
```

## Initial State

The directory is empty. Keys and messages are generated locally with `secrets` and `os.urandom`. All values are dummy lab data.

## Step-by-Step Procedure

1. Write round-trip tests for AES-GCM and ChaCha20-Poly1305.
2. Include empty, one-byte, block-aligned, and long inputs.
3. Add a random loop of 200 cases for each algorithm.
4. Add a versioned format test that checks metadata survives the trip.
5. Demonstrate the limitation by introducing a broken cipher that ignores its nonce.
6. Clean up.

## Commands and Code

Save as `test_roundtrip.py`:

```python
import unittest, os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305

class RoundTripTests(unittest.TestCase):

    def setUp(self):
        self.aes = AESGCM(AESGCM.generate_key(bit_length=256))
        self.chacha = ChaCha20Poly1305(ChaCha20Poly1305.generate_key())

    def check(self, aead, nonce_len: int):
        aad = b"lab header"
        for size in (0, 1, 15, 16, 17, 1024, 65537):
            pt = os.urandom(size)
            nonce = os.urandom(nonce_len)
            blob = aead.encrypt(nonce, pt, aad)
            self.assertEqual(aead.decrypt(nonce, blob, aad), pt,
                             f"round trip failed for size {size}")

    def test_aes_gcm(self):
        self.check(self.aes, 12)

    def test_chacha20_poly1305(self):
        self.check(self.chacha, 12)

    def test_random_property(self):
        for _ in range(200):
            pt = os.urandom(os.urandom(1)[0] % 256)
            nonce = os.urandom(12)
            blob = self.aes.encrypt(nonce, pt, None)
            self.assertEqual(self.aes.decrypt(nonce, blob, None), pt)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run it:

```bash
python -m unittest -v test_roundtrip
```

A versioned format test checks that metadata survives the round trip:

```python
import struct

def seal(aead, version: int, pt: bytes):
    nonce = os.urandom(12)
    header = struct.pack(">I", version)
    return header + nonce + aead.encrypt(nonce, pt, header)

def unseal(aead, blob: bytes):
    version = struct.unpack(">I", blob[:4])[0]
    nonce = blob[4:16]
    return version, aead.decrypt(nonce, blob[16:], blob[:4])

blob = seal(self.aes, 3, b"versioned lab data")
version, recovered = unseal(self.aes, blob)
print("version preserved:", version == 3)
print("data preserved:", recovered == b"versioned lab data")
```

## Expected Output

Illustrative output from a local run:

```text
test_aes_gcm (test_roundtrip.test_roundtrip.RoundTripTests.test_aes_gcm) ... ok
test_chacha20_poly1305 (test_roundtrip.test_roundtrip.RoundTripTests.test_chacha20_poly1305) ... ok
test_random_property (test_roundtrip.test_roundtrip.RoundTripTests.test_random_property) ... ok

----------------------------------------------------------------------
Ran 3 tests in 0.031s

OK
version preserved: True
data preserved: True
```

Timing will vary. The important result is that every size and every random case returns the original plaintext.

## Technical Explanation

Encryption and decryption are inverse functions when the correct key, nonce, and associated data are supplied. A round-trip test checks that the implementation preserves this inverse property across its supported input range.

Including several sizes is important. Off-by-one errors often appear at block boundaries, with empty inputs, or when the final partial block is handled. The 65537-byte case exercises multiple blocks and a partial final block.

A property-style loop with random inputs increases coverage cheaply. It is not a formal proof, but it finds many implementation mistakes that a single fixed example misses.

The limitation is fundamental. A cipher that ignores the nonce entirely and uses a fixed keystream would pass every round-trip test, because encryption and decryption still invert each other. A mode with no authentication would also pass. That is why [[Negative-Tests]], [[Nonce-Uniqueness-Tests]], and [[Authentication-Failure-Tests]] are required alongside round-trip tests.

## Mathematical Explanation

For an authenticated cipher the correctness condition is:

\[
D_K(n, E_K(n, P, A), A) = P
\]

for every valid key $K$, nonce $n$, plaintext $P$, and associated data $A$. A round-trip test samples this universal statement. Because the space of inputs is astronomically large, sampling provides evidence but not proof.

For a block-aligned input of $b$ blocks, the implementation must correctly handle every block and the final block's padding or partial length. Boundary sizes of $b = 0, 1, 16, 17$ bytes target the most common error cases.

## Security Analysis

Round-trip tests are local and harmless. Their defensive value is catching correctness bugs that could cause data loss, such as a format that cannot decrypt its own output after an upgrade.

However, passing round-trip tests can create false confidence. Document clearly in your test suite that these tests verify correctness only. Pair them with negative tests that assert rejection of wrong keys, wrong nonces, modified tags, and truncated ciphertexts.

## Verification

Confirm four results. First, all tests pass. Second, an empty plaintext produces a ciphertext of exactly the tag length, which is 16 bytes for both algorithms. Third, a 17-byte plaintext produces a 33-byte ciphertext. Fourth, a deliberately broken implementation that ignores the nonce would still pass the round-trip tests, demonstrating the limitation described above.

## Common Errors

- A failure only for empty plaintext. Some libraries require explicit handling of zero-length input; check the API.
- A failure at 16 or 17 bytes indicates a block-boundary or padding mistake.
- Reusing the same nonce for every case in the property loop is safe here only because a fresh key is created per test case in some setups; in this suite the key is fixed, so the random nonces are essential. Do not change them to a constant.
- Mixing AES-GCM and ChaCha20-Poly1305 nonces or keys causes `InvalidTag`.

## Troubleshooting

Print the size and algorithm name in the assertion message, as shown. If a specific size fails, reproduce it alone with a fixed nonce and inspect the ciphertext length. Confirm the AAD bytes are identical on both sides.

## Cleanup

```bash
rm -f test_roundtrip.py
cd ~
```

## Knowledge Check

1. What does a round-trip test prove?
2. Why include empty and block-boundary sizes?
3. Give an example of an insecure implementation that passes round-trip tests.
4. What test category closes that gap?

Answers: (1) that decryption reverses encryption for the tested inputs; (2) boundary conditions are where off-by-one errors appear; (3) a cipher with a fixed nonce or no authentication; (4) negative tests and authentication-failure tests.

## References

- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
