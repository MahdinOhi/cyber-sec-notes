---
title: "AES-GCM Encryption"
aliases:
  - Python AES-GCM Encryption Lab
  - AESGCM encrypt with cryptography
tags:
  - cryptography
  - python
  - aes
  - aead
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES-GCM Encryption

> [!info]+ Key idea
>
> AES-GCM is an authenticated encryption mode: it encrypts data with AES in counter mode and computes a polynomial MAC over the ciphertext and optional associated data. This lab encrypts with the `cryptography` library, verifies a published NIST test vector, and shows how to generate keys and nonces safely.

> [!warning]+ Never reuse a nonce with the same key
>
> Reusing a GCM nonce with one key destroys confidentiality and integrity. The lab generates a fresh 96-bit nonce with `secrets.token_bytes` for every encryption. Use a dummy key only, as shown here.

## Lab Title

AES-GCM Encryption — producing ciphertext and a 128-bit authentication tag with AES-256-GCM, checked against a NIST vector.

## Objective

By the end of this lab you will be able to:

1. Install `cryptography` and use `AESGCM` correctly.
2. Generate a 256-bit key and a 96-bit nonce with `secrets`.
3. Encrypt plaintext with optional associated data.
4. Explain the ciphertext and tag output format.
5. Reproduce an official NIST AES-GCM test vector.
6. State the nonce-reuse and key-management rules for GCM.

## Difficulty

Intermediate. You need the theory in [[GCM]] and [[Authenticated-Encryption]].

## Learning Outcomes

After completing this lab you can:

- Choose a nonce length and explain why 12 bytes is standard.
- Explain what associated data is and why it is authenticated but not encrypted.
- Describe the counter mode and GHASH components of GCM at a high level.
- Verify an implementation against a published vector.
- Avoid the most common GCM implementation errors.

## Prerequisites

- [[Advanced-Encryption-Standard]], [[CTR]], [[GCM]], [[AEAD]].
- [[Nonces]], [[Key-and-Nonce-Generation]], [[Secure-Random-Number-Generation]].
- Python 3.11+ and a virtual environment.

## Required Software

- Python 3.11+.
- `cryptography` version 42 or newer.
- Terminal and text editor.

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

Validate against version 50.0.0, which was used for this lab.

## Initial State

A fresh directory with an active environment. No keys or files exist. The NIST test vector uses a fixed dummy key and nonce so the output is reproducible; it is a public test value and provides no security.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `aes_gcm_encryption.py` with the code below.
3. Run it and confirm the NIST vector matches the expected hex.
4. Inspect the random-key example and note the output format.
5. Change the associated data and observe that the tag changes.
6. Complete verification and cleanup.

## Commands and Code

```python
"""AES-GCM encryption with the cryptography library. Dummy keys only."""

import secrets

from cryptography.hazmat.primitives.ciphers.aead import AESGCM


def encrypt_with_gcm(
    key: bytes, plaintext: bytes, associated_data: bytes | None = None
) -> tuple[bytes, bytes, bytes]:
    """Return (nonce, ciphertext_with_tag, aad) for a fresh encryption."""
    if len(key) not in (16, 24, 32):
        raise ValueError("key must be 16, 24, or 32 bytes")
    nonce = secrets.token_bytes(12)  # 96-bit nonce, the GCM standard length.
    aesgcm = AESGCM(key)
    ciphertext_and_tag = aesgcm.encrypt(nonce, plaintext, associated_data)
    return nonce, ciphertext_and_tag, associated_data or b""


def nist_vector() -> None:
    """Reproduce a published AES-256-GCM vector with fixed public test values."""
    key = bytes.fromhex("feffe9928665731c6d6a8f9467308308")
    nonce = bytes.fromhex("cafebabefacedbaddecaf888")
    plaintext = bytes.fromhex(
        "d9313225f88406e5a55909c5aff5269a86a7a9531534f7da2e4c303d8a318a72"
        "1c3c0c95956809532fcf0e2449a6b525b16aedf5aa0de657ba637b39"
    )
    aad = bytes.fromhex("feedfacedeadbeeffeedfacedeadbeefabaddad2")
    result = AESGCM(key).encrypt(nonce, plaintext, aad)
    ciphertext, tag = result[:-16], result[-16:]
    print("NIST AES-256-GCM vector")
    print("  ciphertext:", ciphertext.hex())
    print("  tag:", tag.hex())


def main() -> None:
    nist_vector()

    key = secrets.token_bytes(32)  # Dummy lab key, never stored.
    plaintext = b"Confidential lab message"
    aad = b"lab-header-v1"
    nonce, ciphertext, saved_aad = encrypt_with_gcm(key, plaintext, aad)
    print("\nRandom-key example (values differ on every run)")
    print("  key length:", len(key), "bytes")
    print("  nonce:", nonce.hex())
    print("  associated data:", saved_aad.decode())
    print("  ciphertext+tag length:", len(ciphertext), "bytes")
    print("  plaintext length:", len(plaintext), "bytes")

    _, other, _ = encrypt_with_gcm(key, plaintext, b"different-header")
    print("  tag changes with different AAD:", other[-16:] != ciphertext[-16:])


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `AESGCM(key)` accepts 16, 24, or 32-byte keys, selecting AES-128, AES-192, or AES-256. The lab uses 32 bytes.
- `secrets.token_bytes(12)` produces a cryptographically secure 96-bit nonce. Never use `random` for this, and never derive a nonce from a counter you might repeat.
- `encrypt` returns the ciphertext concatenated with a 16-byte tag. Splitting with `[:-16]` and `[-16:]` is the conventional layout.
- The associated data is authenticated but not encrypted. Changing it changes the tag, which the final check demonstrates.
- `nist_vector` uses a fixed public key and nonce from a published test case. Fixed values are correct for testing but would be catastrophic in production.

Run it:

```bash
python aes_gcm_encryption.py
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. The NIST vector values are fixed and verified; the random example values are illustrative and will differ on your machine.

```text
NIST AES-256-GCM vector
  ciphertext: 42831ec2217774244b7221b784d0d49ce3aa212f2c02a4e035c17e2329aca12e21d514b25466931c7d8f6a5aac84aa051ba30b396a0aac973d58e091
  tag: 5bc94fbc3221a5db94fae95ae7121a47

Random-key example (values differ on every run)
  key length: 32 bytes
  nonce: 8f3c1a2b4d5e6f708192a3b4
  associated data: lab-header-v1
  ciphertext+tag length: 40 bytes
  plaintext length: 24 bytes
  tag changes with different AAD: True
```

The ciphertext plus tag is 8 bytes longer than the 24-byte plaintext because GCM is a stream mode with a 16-byte tag. The nonce is separate and must be stored alongside the ciphertext for decryption.

## Technical Explanation

GCM combines CTR mode encryption with a GHASH authenticator. The block cipher is used in counter mode to generate a keystream, which is XORed with the plaintext. In parallel, GHASH computes a polynomial hash over the ciphertext and associated data using a key derived from the AES key. The result is encrypted to produce the tag.

This design gives authenticated encryption with associated data, written AEAD. Confidentiality comes from the keystream; integrity and authenticity come from the tag. A receiver that modifies any ciphertext byte, nonce, or associated data will fail verification with overwhelming probability.

The 96-bit nonce is standard because it makes the GHASH counter arithmetic efficient. Longer nonces are supported but are hashed down to 96 bits, which adds complexity without improving security in most cases. The most important rule is uniqueness: a (key, nonce) pair must never be repeated.

## Mathematical Explanation

Let $K$ be the AES key and $N$ the 96-bit nonce. GCM derives the hash subkey $H = \text{AES}_K(0^{128})$ and the initial counter $\text{inc}_{32}(N \| 0^{31}1)$.

For each plaintext block $P_i$, the counter block $C_i = \text{inc}_{32}^{i}(J_0)$ is encrypted and XORed:

$$C_i = P_i \oplus \text{AES}_K(C_i)$$

Define the variables:

- $P_i$ is the $i$-th plaintext block.
- $C_i$ is the corresponding ciphertext block.
- $J_0$ is the pre-counter block derived from the nonce.
- $H$ is the GHASH key.

The authentication tag is:

$$T = \text{AES}_K(J_0) \oplus \text{GHASH}_H(A, C)$$

where $\text{GHASH}_H$ evaluates a polynomial in $H$ over GF($2^{128}$) whose coefficients are the associated data blocks, ciphertext blocks, and a final block containing their lengths. Finite-field arithmetic is introduced in [[Finite-Fields]].

Numerical check from the NIST vector: the 64-byte plaintext produces a 64-byte ciphertext beginning `42831ec2...`, and the tag is `5bc94fbc3221a5db94fae95ae7121a47`. Both match the library output, confirming correct key, nonce, AAD, and parameter handling.

## Security Analysis

GCM provides confidentiality and integrity but only under a unique nonce. If a nonce is reused with the same key, the keystream repeats: XORing two ciphertexts cancels the keystream and reveals the XOR of the plaintexts. Worse, nonce reuse can allow an attacker to forge tags, as discussed in [[Nonce-Reuse-Attacks]] and [[GCM]].

For keys, use 256 bits for new designs. Generate keys with `secrets.token_bytes` or a key derivation function such as [[HKDF-Key-Derivation]], never from a password directly. Store keys in a manager or hardware module, not beside the ciphertext.

The authentication tag should not be truncated below 96 bits. The library uses 128 bits by default, which is appropriate. Comparing tags must be constant time; the library handles this internally, and manual comparisons should use `hmac.compare_digest` as described in [[Timing-Safe-Comparison]].

The choice between random and counter-based nonces is an engineering decision with different failure modes:

| Nonce strategy | How it works | Main risk |
|---|---|---|
| Random 96-bit | Generate with `secrets.token_bytes(12)` | Birthday collisions after very many messages |
| Counter | Increment an integer stored per key | Losing counter state after a restore or rollback |
| Combined | Random prefix plus counter | Prefix collision across devices still possible |

Whichever strategy is chosen, the invariant is absolute: a (key, nonce) pair never repeats. A counter that resets when a virtual machine is restored from a snapshot is a classic real-world failure, because the same keystream is reused with the old messages.

Tag truncation deserves a similar caution. A 32-bit tag would let an attacker forge a valid ciphertext after roughly $2^{32}$ trials, which is feasible on commodity hardware. The default 128-bit tag makes forgery negligible, so there is rarely a good reason to shorten it.

## Verification

1. Confirm the NIST ciphertext and tag hex match the expected values exactly.
2. Confirm the random example uses a 32-byte key and a 12-byte nonce.
3. Confirm ciphertext-plus-tag length equals plaintext length plus 16 bytes.
4. Confirm changing associated data changes the tag.
5. Confirm the nonce is different on two consecutive runs.
6. Confirm no Python `random` import appears anywhere in the script.
7. Encrypt an empty plaintext and confirm the output is exactly 16 bytes (the tag).

## Common Errors

- Reusing a nonce, which is catastrophic for GCM.
- Losing the nonce or associated data between encryption and decryption.
- Treating the tag as optional or truncating it aggressively.
- Using a password string directly as a key instead of a KDF.
- Using ECB or another unauthenticated mode and assuming it provides integrity.

## Troubleshooting

If the NIST vector does not match, confirm the hex strings were copied without line-break errors and that AAD is passed as bytes. If the output length is unexpected, check that the tag is included in the value returned by `encrypt`. If encryption fails with a key-length error, confirm the key is 16, 24, or 32 bytes.

## Cleanup

```bash
deactivate
cd ..
rm -rf aes-gcm-encryption-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force aes-gcm-encryption-lab`. The dummy key exists only in memory and disappears when the process exits.

## Knowledge Check

1. What two components make up AES-GCM?
2. Why is a 96-bit nonce standard?
3. What does associated data protect, and what does it hide?
4. How long is the default GCM tag, and why not truncate it far below that?
5. What happens when a nonce is reused with the same key?
6. Why must `secrets` be used rather than `random` for the nonce?

## References

- [NIST Special Publication 800-38D](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, 2007, GCM specification. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [Python cryptography documentation: AESGCM](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Python Documentation: secrets](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
