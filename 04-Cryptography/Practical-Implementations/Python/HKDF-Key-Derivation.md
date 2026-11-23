---
title: "HKDF Key Derivation"
aliases:
  - Python HKDF Lab
  - RFC 5869 Extract and Expand Lab
tags:
  - cryptography
  - python
  - kdf
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# HKDF Key Derivation

> [!info]+ Key idea
>
> HKDF turns a source of keying material, such as a Diffie-Hellman shared secret, into one or more cryptographically strong keys. It works in two steps: extract concentrates the entropy into a pseudorandom key, and expand stretches that key into labelled outputs. This lab reproduces the official RFC 5869 test vector and derives separate keys with different labels.

> [!warning+] Dummy input only
>
> The input keying material in the vector is a public test value. Never derive real keys from a password with HKDF; use [[Argon2id-Password-Hashing]] for passwords and reserve HKDF for high-entropy secrets.

## Lab Title

HKDF Key Derivation — implementing extract-and-expand with the `cryptography` library, verifying RFC 5869, and separating keys with the info parameter.

## Objective

By the end of this lab you will be able to:

1. Use `HKDF` from `cryptography.hazmat.primitives.kdf.hkdf`.
2. Reproduce RFC 5869 Test Case 1 exactly.
3. Explain the extract and expand stages and the role of salt and info.
4. Derive multiple independent keys from one shared secret.
5. State the maximum output length and why it exists.
6. Explain where HKDF appears in TLS 1.3 and secure messaging.

## Difficulty

Intermediate. You need HMAC from [[HMAC-Generation-and-Verification]] and the theory in [[HKDF]].

## Learning Outcomes

After completing this lab you can:

- Write the extract and expand formulas and define every term.
- Explain why a salt is recommended even when it is not secret.
- Use the info parameter for domain separation between derived keys.
- Choose an appropriate hash function and output length.
- Avoid common HKDF mistakes such as deriving a password hash with it.

## Prerequisites

- [[HKDF]], [[Key-Derivation-Functions]], [[HMAC]], [[HMAC-Generation-and-Verification]].
- [[Diffie-Hellman-Key-Exchange]] for the main use case.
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

A fresh directory with an active environment. No files are created. The RFC vector supplies fixed public values for input keying material, salt, and info.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `hkdf_key_derivation.py` with the code below.
3. Run it and confirm the RFC 5869 output matches.
4. Inspect the two labelled keys and confirm they differ.
5. Confirm regenerating the same key with the same inputs is deterministic.
6. Complete verification and cleanup.

## Commands and Code

```python
"""HKDF key derivation lab. RFC 5869 vector and dummy secrets only."""

from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDF


def derive(ikm: bytes, salt: bytes | None, info: bytes, length: int) -> bytes:
    """Derive length bytes from input keying material with HKDF-SHA256."""
    if length > 255 * 32:
        raise ValueError("HKDF-SHA256 output cannot exceed 255*32 bytes")
    return HKDF(
        algorithm=hashes.SHA256(),
        length=length,
        salt=salt,
        info=info,
    ).derive(ikm)


def rfc_vector() -> None:
    """Reproduce RFC 5869 Test Case 1 with SHA-256."""
    ikm = bytes.fromhex("0b" * 22)
    salt = bytes.fromhex("000102030405060708090a0b0c")
    info = bytes.fromhex("f0f1f2f3f4f5f6f7f8f9")
    expected = (
        "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5b"
        "f34007208d5b887185865"
    )
    output = derive(ikm, salt, info, 42)
    print("RFC 5869 Test Case 1 (HKDF-SHA256)")
    print("  output:", output.hex())
    print("  matches published value:", output.hex() == expected)


def main() -> None:
    rfc_vector()

    # Simulated high-entropy input, such as a finished ECDH exchange.
    shared_secret = bytes(range(32))
    client_key = derive(shared_secret, None, b"lab client key v1", 32)
    server_key = derive(shared_secret, None, b"lab server key v1", 32)
    print("\nLabel-based key separation")
    print("  client key:", client_key.hex())
    print("  server key:", server_key.hex())
    print("  keys differ:", client_key != server_key)

    repeat = derive(shared_secret, None, b"lab client key v1", 32)
    print("  deterministic for same inputs:", repeat == client_key)

    print("\nParameter notes")
    print("  salt: None is treated as a zero-filled string of hash length")
    print("  maximum HKDF-SHA256 output: 255*32 = 8160 bytes")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `HKDF(algorithm=hashes.SHA256(), length=length, salt=salt, info=info).derive(ikm)` is the complete API. The `derive` call performs extract and expand internally.
- `salt=None` is valid. The library uses a string of zeros of the hash length, as specified in RFC 5869. A random salt is still recommended when available, because it makes the extract stage more robust against weak input keying material.
- `info` is public contextual data. Using different labels such as `client key` and `server key` produces independent keys from the same shared secret, a technique called domain separation.
- The output-length check enforces the RFC limit of 255 times the hash output length. Asking for more would repeat counter values and weaken the construction.
- `shared_secret = bytes(range(32))` is a dummy high-entropy-looking value used only to demonstrate the API; it is public and provides no security.

Run it:

```bash
python hkdf_key_derivation.py
```

## Expected Output

Illustrative output from Python 3.13 with cryptography 50.0.0 follows. The RFC output is fixed; derived keys depend only on the dummy inputs shown.

```text
RFC 5869 Test Case 1 (HKDF-SHA256)
  output: 3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865
  matches published value: True

Label-based key separation
  client key: 8178e48bb57c7f673eb023e0483a073976adddf009b0ca1467e978f6545bd8f8
  server key: 78657e570d8847ac5e99270bd24df073e03ccfd12801a00fe86335e788e9a7b9
  keys differ: True
  deterministic for same inputs: True

Parameter notes
  salt: None is treated as a zero-filled string of hash length
  maximum HKDF-SHA256 output: 255*32 = 8160 bytes
```

The RFC output matches exactly. The labelled keys are deterministic for the fixed dummy inputs shown in the script, so your run will reproduce the same bytes.

## Technical Explanation

HKDF is designed for inputs that are strong but not uniformly distributed, such as a Diffie-Hellman shared secret. The extract stage uses HMAC with the salt as key and compresses the input into a fixed-length pseudorandom key. The expand stage uses HMAC with that pseudorandom key and a counter to produce the requested output.

The two stages solve different problems. Extract handles inputs that may have uneven entropy distribution. Expand generates as many independent-looking keys as needed from one pseudorandom key. This separation gives HKDF a clean security analysis and makes it suitable for protocols.

The info parameter binds derived keys to a context. In TLS 1.3, different labels are used for handshake keys, application keys, and finished-message keys, as described in [[HKDF-in-TLS]] and [[TLS-1.3]]. Without such separation, the same secret could be reused for incompatible purposes.

HKDF is not a password hashing function. It is fast by design, so guessing passwords from its output is cheap. Use Argon2id for anything derived from human-memorable secrets.

## Mathematical Explanation

HKDF is defined as two functions, Extract and Expand.

Extract, using HMAC with hash output length $L$:

$$\text{PRK} = \text{HMAC}(salt, \text{IKM})$$

Expand, for output blocks $T_i$:

$$T_1 = \text{HMAC}(\text{PRK}, info \| \texttt{0x01})$$
$$T_i = \text{HMAC}(\text{PRK}, T_{i-1} \| info \| i), \quad i = 2,\ldots,N$$

Define the variables:

- $\text{IKM}$ is the input keying material.
- $salt$ is a non-secret random value used as the HMAC key in extract.
- $\text{PRK}$ is the pseudorandom key produced by extract.
- $info$ is public context that separates different uses.
- $i$ is a one-byte block counter.

The final output is the first $L_{\text{out}}$ bytes of $T_1 \| T_2 \| \cdots \| T_N$, with $N = \lceil L_{\text{out}}/L \rceil \le 255$.

Numerical check from RFC 5869 Test Case 1: with a 22-byte IKM of `0b`, a 13-byte salt `000102...0c`, a 10-byte info `f0f1...f9`, and requested length 42, HKDF-SHA256 produces:

$$\texttt{3cb25f25faacd57a...34007208d5b887185865}$$

which matches the lab output exactly. This confirms correct hash selection, parameter ordering, and output length.

## Security Analysis

The security of HKDF depends on the entropy of the input keying material. Extract cannot create entropy; it can only concentrate what exists. A password with 20 bits of entropy yields at most about 20 bits of security no matter how many output bytes are requested.

A salt should be random and unique when available. In protocols where the salt is fixed or absent, HKDF remains secure under its proof but loses some robustness against poorly distributed inputs.

The info string must be unambiguous. Concatenating labels without length prefixes can create collisions such as `("A","BC")` and `("AB","C")`. Use fixed, distinct strings as in the lab.

Derived keys should be used for one purpose only. Deriving an encryption key and a MAC key with different labels prevents a weakness in one construction from compromising the other.

The parameters have distinct roles that are easy to confuse:

| Parameter | Secret? | Purpose |
|---|---|---|
| IKM | Yes | Source entropy, such as an ECDH shared secret |
| salt | No | Makes extract robust to uneven input distribution |
| info | No | Binds the output to a specific context or label |
| length | No | Selects how many bytes expand produces |

A common protocol pattern is to derive a traffic secret for each direction and then derive further keys for encryption and authentication from those secrets. The label strings must be fixed in the specification and different for every purpose, because they are the only thing preventing cross-protocol key reuse.

HKDF is also used outside TLS. Secure messaging applications derive chain and message keys with related constructions, and post-quantum key establishment schemes use KDFs to combine shared secrets. The same rules apply everywhere: high-entropy input, explicit labels, and no use as a password hash.

## Verification

1. Confirm the RFC 5869 output matches the published hex exactly.
2. Confirm the output length is 42 bytes.
3. Confirm the two labelled keys differ.
4. Confirm the same inputs always produce the same output.
5. Confirm requesting 8161 bytes raises `ValueError`.
6. Confirm changing the info label changes the derived key.
7. Confirm no `random` module is imported anywhere.

## Common Errors

- Using HKDF to hash a password; use Argon2id instead.
- Reusing the same info label for different purposes.
- Requesting more than 255 hash-lengths of output.
- Assuming the salt must be secret; it is not.
- Passing strings instead of bytes for IKM, salt, or info.

## Troubleshooting

If the RFC vector fails, check the salt and info hex strings carefully and confirm SHA-256 is selected. If two labelled keys are identical, confirm the labels differ exactly. If a length error appears, confirm the requested length is within the limit.

## Cleanup

```bash
deactivate
cd ..
rm -rf hkdf-key-derivation-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force hkdf-key-derivation-lab`. No persistent keys were created.

## Knowledge Check

1. Write the Extract and Expand formulas and define each variable.
2. Why is HKDF a two-stage construction?
3. Is the salt secret? Explain.
4. What role does info play in key separation?
5. Why is HKDF inappropriate for passwords?
6. Where does TLS 1.3 use HKDF?

## References

- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [Python cryptography documentation: HKDF](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/#hkdf) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [NIST Special Publication 800-108 Rev. 1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-108r1.pdf) — NIST, 2022, KDF guidance. Accessed 2026-11-24.
- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104) — IETF, 1997. Accessed 2026-11-24.
