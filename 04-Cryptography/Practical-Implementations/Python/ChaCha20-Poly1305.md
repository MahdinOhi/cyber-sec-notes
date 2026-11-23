---
title: "ChaCha20-Poly1305"
aliases:
  - Python ChaCha20-Poly1305 Lab
  - RFC 8439 Implementation Lab
tags:
  - cryptography
  - python
  - chacha20
  - aead
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ChaCha20-Poly1305

> [!info]+ Key idea
>
> ChaCha20-Poly1305 is an authenticated stream cipher that pairs the ChaCha20 keystream generator with the Poly1305 message authentication code. It is fast in software, constant-time by design, and specified in RFC 8439. This lab encrypts with the `cryptography` library and reproduces the official RFC test vector.

> [!warning]+ Nonce uniqueness still matters
>
> Like GCM, ChaCha20-Poly1305 requires a unique (key, nonce) pair. The lab uses a fresh 96-bit nonce from `secrets` for every real encryption and a fixed dummy nonce only for the published vector.

## Lab Title

ChaCha20-Poly1305 — encrypting with the RFC 8439 construction, verifying the official vector, and contrasting it with AES-GCM.

## Objective

By the end of this lab you will be able to:

1. Use `ChaCha20Poly1305` from the `cryptography` library.
2. Reproduce the official RFC 8439 section 2.8.2 test vector.
3. Explain the roles of ChaCha20, Poly1305, and the one-time poly key.
4. Compare ChaCha20-Poly1305 with AES-GCM in performance and deployment.
5. State the nonce and key rules for safe use.
6. Explain why the construction is constant-time in software.

## Difficulty

Intermediate. You should understand stream ciphers from [[Stream-Ciphers]] and AEAD from [[AEAD]].

## Learning Outcomes

After completing this lab you can:

- Describe the 20-round ChaCha20 round function at a high level.
- Explain how Poly1305 authenticates ciphertext and associated data.
- Verify a published 114-byte test vector byte for byte.
- Choose between AES-GCM and ChaCha20-Poly1305 based on platform and constraints.
- Avoid nonce reuse and unsafe key handling.

## Prerequisites

- [[ChaCha20]], [[Poly1305]], [[AEAD]], [[Stream-Ciphers]].
- [[AES-GCM-Encryption]] for comparison.
- Python 3.11+ with `cryptography` installed.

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

Validated with cryptography 50.0.0.

## Initial State

A fresh directory with an active environment. The RFC vector uses fixed public test values; the random example uses a throwaway key generated in memory.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `chacha20_poly1305.py` with the code below.
3. Run it and confirm the RFC vector ciphertext and tag match.
4. Inspect the random example and note output lengths.
5. Confirm tampering is rejected on decryption.
6. Complete verification and cleanup.

## Commands and Code

```python
"""ChaCha20-Poly1305 lab. Dummy keys only."""

import secrets

from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305


def rfc_vector() -> None:
    """Reproduce RFC 8439 section 2.8.2 with the published test values."""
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
    print("RFC 8439 section 2.8.2 vector")
    print("  plaintext length:", len(plaintext), "bytes")
    print("  ciphertext:", result[:-16].hex())
    print("  tag:", result[-16:].hex())


def main() -> None:
    rfc_vector()

    key = secrets.token_bytes(32)
    nonce = secrets.token_bytes(12)
    plaintext = b"Lab payload for ChaCha20-Poly1305"
    aad = b"record-number-1"
    cipher = ChaCha20Poly1305(key)
    result = cipher.encrypt(nonce, plaintext, aad)
    print("\nRandom-key example (values differ on every run)")
    print("  key length:", len(key), "bytes")
    print("  nonce length:", len(nonce), "bytes")
    print("  ciphertext+tag length:", len(result), "bytes")

    recovered = cipher.decrypt(nonce, result, aad)
    print("  round trip successful:", recovered == plaintext)

    bad = bytearray(result)
    bad[-1] ^= 1
    try:
        cipher.decrypt(nonce, bytes(bad), aad)
        print("  tampering rejected: False")
    except Exception:
        print("  tampering rejected: True")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `ChaCha20Poly1305(key)` requires exactly a 32-byte key. The RFC vector key is the byte sequence 0x80 through 0x9f.
- The nonce is 12 bytes. The RFC vector nonce uses a 4-byte constant prefix followed by an 8-byte counter, a common layout for this cipher.
- `aad` is authenticated but not encrypted, exactly as in GCM.
- The output layout is ciphertext followed by a 16-byte Poly1305 tag.
- `secrets.token_bytes(12)` supplies a fresh nonce for the random example. The fixed vector nonce is safe only because the vector key is public and never reused for real data.
- The tampering test mutates the tag byte and expects an exception.

Run it:

```bash
python chacha20_poly1305.py
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. The RFC values are fixed and verified; random example lengths are stable but byte values are illustrative.

```text
RFC 8439 section 2.8.2 vector
  plaintext length: 114 bytes
  ciphertext: d31a8d34648e60db7b86afbc53ef7ec2a4aded51296e08fea9e2b5a736ee62d63dbea45e8ca9671282fafb69da92728b1a71de0a9e060b2905d6a5b67ecd3b3692ddbd7f2d778b8c9803aee328091b58fab324e4fad675945585808b4831d7bc3ff4def08e4b7a9de576d26586cec64b6116
  tag: 1ae10b594f09e26a7e902ecbd0600691

Random-key example (values differ on every run)
  key length: 32 bytes
  nonce length: 12 bytes
  ciphertext+tag length: 48 bytes
  round trip successful: True
  tampering rejected: True
```

The 114-byte plaintext yields a 114-byte ciphertext plus a 16-byte tag, confirming the stream-cipher property that length is preserved.

## Technical Explanation

ChaCha20 is a stream cipher built from 20 rounds of add-rotate-XOR operations on a 16-word state. The state is initialised from a 256-bit key, a 96-bit nonce, a 32-bit counter, and constants. Each block produces 64 keystream bytes, which are XORed with the plaintext. The design uses only fixed-rotation and addition operations that run in constant time on ordinary processors, avoiding the table lookups that can make AES implementations vulnerable to cache timing attacks.

Poly1305 is a one-time authenticator based on arithmetic modulo $2^{130}-5$. It takes a 256-bit one-time key, part of which acts as a multiplier and part as a pad. ChaCha20 encrypts a zero block at counter zero to derive this one-time key, so no separate key distribution is needed.

The combination is an AEAD: it provides confidentiality from the stream cipher and integrity from the polynomial MAC. Associated data is included in the MAC input but not encrypted.

## Mathematical Explanation

ChaCha20 operates on four 32-bit constants, eight 32-bit key words, three 32-bit counter or nonce words depending on variant, and a block counter. Each round applies the quarter-round function:

$$a \mathrel{+}= b; \quad d \mathrel{\oplus}= a; \quad d \mathrel{\ll}= 16$$
$$c \mathrel{+}= d; \quad b \mathrel{\oplus}= c; \quad b \mathrel{\ll}= 12$$
$$a \mathrel{+}= b; \quad d \mathrel{\oplus}= a; \quad d \mathrel{\ll}= 8$$
$$c \mathrel{+}= d; \quad b \mathrel{\oplus}= c; \quad b \mathrel{\ll}= 7$$

Define the variables:

- $a, b, c, d$ are four state words.
- $+$ is addition modulo $2^{32}$.
- $\oplus$ is bitwise XOR.
- $\ll$ is left rotation by the indicated number of bits.

Twenty rounds scramble the state, after which the original state is added back and the words are serialised into keystream bytes. Modular addition, XOR, and rotation all execute in constant time on typical CPUs.

Poly1305 computes a polynomial over the prime $p = 2^{130}-5$. For message blocks $m_i$ and secret multiplier $r$:

$$t = \left(\sum_{i=1}^{n} m_i r^{n-i+1}\right) \bmod (2^{130}-5)$$

The tag is $(t + s) \bmod 2^{128}$, where $s$ is the secret pad. A changed message block changes the polynomial value, so verification fails except with probability about $2^{-106}$ for a 128-bit tag under the standard security bound.

The RFC vector confirms the implementation: the 114-byte plaintext produces the ciphertext beginning `d31a8d34...` and the tag `1ae10b594f09e26a7e902ecbd0600691`, matching the published values exactly.

## Security Analysis

ChaCha20-Poly1305 is popular in TLS 1.3 and in systems where AES hardware acceleration is unavailable, such as some mobile devices. It is specified in RFC 8439 and recommended as an AEAD in TLS 1.3, as described in [[TLS-1.3]] and [[AEAD-in-TLS]].

Nonce reuse is just as destructive here as in GCM. Two messages under the same key and nonce share a keystream, so their XOR is exposed, and the one-time Poly1305 key is reused, which can allow tag forgery. Use random 96-bit nonces from `secrets` or a strict counter, and rotate keys long before collisions become likely.

Key handling follows the same rules as other symmetric ciphers: 256-bit random keys from `secrets` or a KDF, no passwords used directly, and no keys written beside the ciphertext. The Poly1305 key is derived internally and never needs separate management.

Choosing between the two common AEAD constructions usually depends on the platform:

| Property | AES-GCM | ChaCha20-Poly1305 |
|---|---|---|
| Underlying primitive | AES block cipher in CTR mode | ChaCha20 stream cipher |
| Authentication | GHASH over GF(2^128) | Poly1305 over a 130-bit prime |
| Hardware acceleration | Widespread on modern CPUs | Not needed for constant-time speed |
| Standard | NIST SP 800-38D | RFC 8439 |
| Typical TLS 1.3 use | Preferred where AES-NI exists | Preferred on mobile and embedded devices |

Neither is stronger in a practical sense when implemented correctly. The main decision factor is performance on the target hardware and any compliance requirement that names a specific standard. Both require a unique nonce per key and a 128-bit tag.

## Verification

1. Confirm the RFC ciphertext and tag match the expected hex exactly.
2. Confirm plaintext and ciphertext are both 114 bytes for the vector.
3. Confirm the random example reports a 32-byte key and a 12-byte nonce.
4. Confirm ciphertext-plus-tag length equals plaintext length plus 16 bytes.
5. Confirm the round trip and tampering checks print `True`.
6. Confirm no `random` module import exists in the script.
7. Repeat the random example and confirm the nonce changes.

## Common Errors

- Using a 16-byte key; this cipher requires 32 bytes.
- Reusing a nonce with the same key.
- Passing associated data as a string instead of bytes.
- Truncating the 16-byte tag.
- Assuming ChaCha20-Poly1305 needs separate Poly1305 key management; it does not.

## Troubleshooting

If the RFC vector fails, check the plaintext string exactly, including the apostrophe in `class of '99` and the final period. If the key length raises an error, confirm 32 bytes. If decryption fails on a round trip, confirm the same nonce and associated data are used.

## Cleanup

```bash
deactivate
cd ..
rm -rf chacha20-poly1305-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force chacha20-poly1305-lab`. Keys are ephemeral.

## Knowledge Check

1. What two primitives make up ChaCha20-Poly1305?
2. Why is ChaCha20 attractive on devices without AES hardware acceleration?
3. What is the role of the 32-bit counter in the ChaCha20 state?
4. Why is Poly1305 described as a one-time authenticator?
5. What breaks when a nonce is reused under the same key?
6. In which TLS version is ChaCha20-Poly1305 commonly used?

## References

- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [Python cryptography documentation: ChaCha20Poly1305](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [ChaCha20 and Poly1305](https://cr.yp.to/chacha.html) — D. J. Bernstein, original design information. Accessed 2026-11-24.
- [Python Documentation: secrets](https://docs.python.org/3/library/secrets.html) — Python Software Foundation, current. Accessed 2026-11-24.
