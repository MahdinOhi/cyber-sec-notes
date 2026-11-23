---
title: "Cryptographic Test Vectors"
aliases:
  - Python Cryptographic Test Vectors Lab
  - Known Answer Tests for Python Cryptography
tags:
  - cryptography
  - python
  - testing
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Test Vectors

> [!info]+ Key idea
>
> A test vector is a published input and expected output that proves an implementation matches a standard. This lab runs known-answer tests for SHA-256, SHA-3, HMAC, HKDF, AES-GCM, ChaCha20-Poly1305, Ed25519, and X25519, then adds negative tests so a broken library method cannot pass by always returning the same value.

> [!warning+] Public test keys only
>
> Every key, seed, and secret in this lab is a published test value from a standard or RFC. They are intentionally public and must never be used to protect real data.

## Lab Title

Cryptographic Test Vectors — building a known-answer test suite from official standards and adding negative tests for tamper detection.

## Objective

By the end of this lab you will be able to:

1. Explain what a known-answer test is and why cryptographic code needs one.
2. Run official vectors for hash, MAC, KDF, AEAD, signature, and key-exchange primitives.
3. Report results in a clear PASS or FAIL form.
4. Add negative tests that verify rejection of altered inputs.
5. Distinguish vector correctness from security properties.
6. Integrate the checks into a repeatable test script.

## Difficulty

Intermediate. You should have completed the primitive labs in this module.

## Learning Outcomes

After completing this lab you can:

- Cite the standard behind each vector used.
- Organise tests so a failure identifies the failing primitive.
- Explain why self-generated expected values are worthless as vectors.
- Detect common bugs such as wrong parameter order or truncated tags.
- Extend the suite with new vectors when adding a primitive.

## Prerequisites

- All primitive labs in this module, especially [[SHA-256-Hashing]], [[HMAC-Generation-and-Verification]], [[AES-GCM-Encryption]], and [[Ed25519-Signatures]].
- the Module 7 testing category in the learning plan.
- Python 3.11+ with `cryptography` installed.

## Required Software

- Python 3.11+.
- `cryptography` version 42 or newer.
- Terminal and text editor. No third-party test framework is required.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "cryptography>=42"
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install "cryptography>=42"
```

Validated with cryptography 50.0.0.

## Initial State

A fresh directory with an active environment. No files exist. The script holds all vectors as constants and writes nothing to disk.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `cryptographic_test_vectors.py` with the code below.
3. Run it and confirm every test reports PASS.
4. Deliberately corrupt one expected value and confirm the harness reports FAIL.
5. Restore the value and add one new vector from a standard.
6. Complete verification and cleanup.

## Commands and Code

```python
"""Known-answer tests from official standards. Public test values only."""

import hashlib
import hmac as hmac_module

from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ed25519, x25519
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305
from cryptography.hazmat.primitives.kdf.hkdf import HKDF

results: list[tuple[str, bool]] = []


def check(name: str, condition: bool) -> None:
    """Record and print one test result."""
    results.append((name, condition))
    print(f"{name}: {'PASS' if condition else 'FAIL'}")


def test_hashes() -> None:
    check(
        "FIPS 180-4 SHA-256(abc)",
        hashlib.sha256(b"abc").hexdigest()
        == "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad",
    )
    check(
        "FIPS 202 SHA3-256(abc)",
        hashlib.sha3_256(b"abc").hexdigest()
        == "3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532",
    )


def test_hmac() -> None:
    key = bytes.fromhex("0b" * 20)
    tag = hmac_module.new(key, b"Hi There", hashlib.sha256).hexdigest()
    check(
        "RFC 4231 HMAC-SHA256 case 1",
        tag == "b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7",
    )


def test_hkdf() -> None:
    ikm = bytes.fromhex("0b" * 22)
    salt = bytes.fromhex("000102030405060708090a0b0c")
    info = bytes.fromhex("f0f1f2f3f4f5f6f7f8f9")
    okm = HKDF(algorithm=hashes.SHA256(), length=42, salt=salt, info=info).derive(ikm)
    check(
        "RFC 5869 HKDF-SHA256 case 1",
        okm.hex()
        == "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5b"
        "f34007208d5b887185865",
    )


def test_aes_gcm() -> None:
    key = bytes.fromhex("feffe9928665731c6d6a8f9467308308")
    nonce = bytes.fromhex("cafebabefacedbaddecaf888")
    plaintext = bytes.fromhex(
        "d9313225f88406e5a55909c5aff5269a86a7a9531534f7da2e4c303d8a318a72"
        "1c3c0c95956809532fcf0e2449a6b525b16aedf5aa0de657ba637b39"
    )
    aad = bytes.fromhex("feedfacedeadbeeffeedfacedeadbeefabaddad2")
    result = AESGCM(key).encrypt(nonce, plaintext, aad)
    check(
        "NIST AES-256-GCM ciphertext",
        result[:-16].hex()
        == "42831ec2217774244b7221b784d0d49ce3aa212f2c02a4e035c17e2329aca1"
        "2e21d514b25466931c7d8f6a5aac84aa051ba30b396a0aac973d58e091",
    )
    check("NIST AES-256-GCM tag", result[-16:].hex() == "5bc94fbc3221a5db94fae95ae7121a47")
    check(
        "AES-GCM negative test rejects tampering",
        rejects(lambda: AESGCM(key).decrypt(nonce, result[:-1] + bytes([result[-1] ^ 1]), aad)),
    )


def test_chacha20_poly1305() -> None:
    key = bytes.fromhex(
        "808182838485868788898a8b8c8d8e8f"
        "909192939495969798999a9b9c9d9e9f"
    )
    nonce = bytes.fromhex("070000004041424344454647")
    aad = bytes.fromhex("50515253c0c1c2c3c4c5c6c7")
    plaintext = (
        b"Ladies and Gentlemen of the class of '99: If I could offer you "
        b"only one tip for the future, sunscreen would be it."
    )
    result = ChaCha20Poly1305(key).encrypt(nonce, plaintext, aad)
    check(
        "RFC 8439 ChaCha20-Poly1305 tag",
        result[-16:].hex() == "1ae10b594f09e26a7e902ecbd0600691",
    )


def test_ed25519() -> None:
    seed = bytes.fromhex(
        "9d61b19deffd5a60ba844af492ec2cc4"
        "4449c5697b326919703bac031cae7f60"
    )
    key = ed25519.Ed25519PrivateKey.from_private_bytes(seed)
    public = key.public_key().public_bytes(
        encoding=serialization.Encoding.Raw, format=serialization.PublicFormat.Raw
    )
    signature = key.sign(b"")
    check(
        "RFC 8032 Ed25519 public key",
        public.hex() == "d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a",
    )
    check(
        "RFC 8032 Ed25519 signature",
        signature.hex()
        == "e5564300c360ac729086e2cc806e828a84877f1eb8e5d974d873e0652249015"
        "55fb8821590a33bacc61e39701cf9b46bd25bf5f0595bbe24655141438e7a100b",
    )


def test_x25519() -> None:
    alice_seed = bytes.fromhex(
        "77076d0a7318a57d3c16c17251b26645"
        "df4c2f87ebc0992ab177fba51db92c2a"
    )
    bob_seed = bytes.fromhex(
        "5dab087e624a8a4b79e17f8b83800ee6"
        "6f3bb1292618b6fd1c2f8b27ff88e0eb"
    )
    alice = x25519.X25519PrivateKey.from_private_bytes(alice_seed)
    bob = x25519.X25519PrivateKey.from_private_bytes(bob_seed)
    shared = alice.exchange(bob.public_key())
    check(
        "RFC 7748 X25519 shared secret",
        shared.hex()
        == "4a5d9d5ba4ce2de1728e3bf480350f25e07e21c947d19e3376f09b3c1e161742",
    )


def rejects(function) -> bool:
    """Return True when the call raises an exception, as a negative test expects."""
    try:
        function()
    except Exception:
        return True
    return False


def main() -> None:
    print("Cryptographic known-answer tests (public test values only)")
    test_hashes()
    test_hmac()
    test_hkdf()
    test_aes_gcm()
    test_chacha20_poly1305()
    test_ed25519()
    test_x25519()
    passed = sum(1 for _, ok in results if ok)
    print(f"\nSummary: {passed}/{len(results)} passed")
    if passed != len(results):
        raise SystemExit("one or more cryptographic test vectors failed")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `check` records each result and prints PASS or FAIL immediately, so a failure points to the exact primitive.
- `test_hashes` uses two official vectors from FIPS 180-4 and FIPS 202.
- `test_hmac` uses RFC 4231 case 1, which has a 20-byte key of `0b`.
- `test_hkdf` uses RFC 5869 case 1, including the exact salt and info hex.
- `test_aes_gcm` checks both ciphertext and tag, plus a negative test that flips a tag bit and expects decryption to fail.
- `test_chacha20_poly1305` checks the RFC 8439 tag. The ciphertext is checked in [[ChaCha20-Poly1305]].
- `test_ed25519` checks the RFC 8032 public key and signature for the empty message.
- `test_x25519` checks the RFC 7748 shared secret.
- `rejects` is a small helper for negative tests. A function that never raises causes a FAIL.
- `main` exits with an error if any test fails, making the script usable in a build pipeline.

Run it:

```bash
python cryptographic_test_vectors.py
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. Every line is a real, verified result.

```text
Cryptographic known-answer tests (public test values only)
FIPS 180-4 SHA-256(abc): PASS
FIPS 202 SHA3-256(abc): PASS
RFC 4231 HMAC-SHA256 case 1: PASS
RFC 5869 HKDF-SHA256 case 1: PASS
NIST AES-256-GCM ciphertext: PASS
NIST AES-256-GCM tag: PASS
AES-GCM negative test rejects tampering: PASS
RFC 8439 ChaCha20-Poly1305 tag: PASS
RFC 8032 Ed25519 public key: PASS
RFC 8032 Ed25519 signature: PASS
RFC 7748 X25519 shared secret: PASS

Summary: 11/11 passed
```

## Technical Explanation

Known-answer tests compare an implementation's output with a value computed independently and published in a standard. They catch the most dangerous class of implementation bugs: wrong parameter order, wrong hash selection, incorrect endianness, truncated tags, and misplaced salts. A bug that passes vectors is not thereby secure, but one that fails them is certainly wrong.

Vectors must come from primary sources. Copying an expected value from a blog that copied another blog propagates errors. The vectors used here come from NIST FIPS documents and IETF RFCs, which are cited in the references.

Negative tests are equally important. An implementation that always returns a fixed tag could pass a single positive vector, but it would fail a tamper test. Testing rejection of malformed inputs verifies the security behaviour, not just the arithmetic.

In a real project, this script would live in a continuous integration pipeline and run on every commit and on every supported platform. Platform differences in byte ordering and compiler behaviour have caused real cryptographic bugs that vectors can reveal.

## Mathematical Explanation

A test vector defines a function input and its exact expected output. For a hash, $H(M) = h$; for a MAC, $\text{MAC}_K(M) = t$; for a KDF, $\text{HKDF}(\text{IKM}, salt, info, L) = z$; for an AEAD, $\text{Enc}_K(N, M, A) = C \| T$.

Define the variables:

- $M$ is the message or plaintext.
- $K$ is a public test key.
- $N$ is a test nonce.
- $A$ is associated data.
- $h, t, z, C, T$ are expected outputs.

The test harness computes each left-hand side and asserts byte-for-byte equality with the published right-hand side. Because cryptographic outputs are high-entropy byte strings, equality is a stringent check; a single wrong bit fails the test.

The negative AEAD test computes a modified tag $T' = T \oplus 1$ and asserts that decryption raises. The probability that a valid tag equals $T'$ by chance is about $2^{-128}$ for a 128-bit tag, so rejection is effectively guaranteed for a correct implementation.

## Security Analysis

Passing vectors does not prove that code is secure. It does not test side-channel resistance, key management, nonce uniqueness, error handling, or protocol composition. Those require code review, timing analysis, fuzzing, and protocol testing.

Published test keys are public by definition. A library that special-cases vectors to pass tests would be an act of fraud, but a careless developer might copy vector keys into example applications. Keep test constants in test files only.

Coverage matters. A suite that tests only hashes would not catch a broken AEAD implementation. The lab covers one primitive from each major family, which is a sensible minimum before adding more.

Fuzzing complements vectors. Random malformed inputs can reveal parser crashes and assertion failures that fixed vectors never exercise. The negative tests here are a small, deliberate first step in that direction.

## Verification

1. Confirm all 11 tests report PASS.
2. Confirm the summary reports `11/11 passed`.
3. Change one expected hex character and confirm the harness reports FAIL and exits with an error.
4. Confirm the tamper test flips a bit rather than merely shortening the input.
5. Confirm every vector cites a standard or RFC in its test name.
6. Confirm all keys and seeds are published test values, not generated secrets.
7. Confirm the script writes no files.

## Common Errors

- Copying expected values from unreliable secondary sources.
- Comparing hexadecimal strings of different letter case without normalising.
- Concatenating ciphertext and tag in the wrong order.
- Omitting negative tests, allowing a constant-output implementation to pass.
- Using production keys in a test suite.

## Troubleshooting

If a vector fails, print the computed value in hex and compare it byte by byte with the expected value. A completely different result usually means a wrong algorithm or parameter; a difference in the last few bytes often means a tag ordering or length problem. If the negative test fails, confirm the modification actually changes a byte.

## Cleanup

```bash
deactivate
cd ..
rm -rf cryptographic-test-vectors-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force cryptographic-test-vectors-lab`. No files or secrets were created.

## Knowledge Check

1. What is a known-answer test?
2. Why must vectors come from primary sources?
3. What classes of implementation bugs do vectors catch?
4. Why are negative tests necessary in addition to positive ones?
5. What security properties are not established by passing vectors?
6. How would you add a new vector for a primitive not covered here?

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 4231: HMAC Test Vectors](https://www.rfc-editor.org/rfc/rfc4231) — IETF, 2005. Accessed 2026-11-24.
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [RFC 8439: ChaCha20 and Poly1305](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [RFC 8032: EdDSA](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
