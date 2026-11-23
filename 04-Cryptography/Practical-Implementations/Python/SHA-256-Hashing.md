---
title: "SHA-256 Hashing"
aliases:
  - Python SHA-256 Lab
  - hashlib SHA-256 Implementation
tags:
  - cryptography
  - python
  - hashing
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SHA-256 Hashing

> [!info]+ Key idea
>
> SHA-256 maps an input of any length to a fixed 256-bit digest. It is deterministic, fast, one-way, and collision-resistant, which makes it a building block for signatures, HMAC, and integrity checks. This lab uses `hashlib`, checks FIPS 180-4 test vectors, and hashes files without loading them entirely into memory.

> [!warning]+ A hash is not a signature
>
> A bare SHA-256 digest proves nothing about who created it. An attacker who can change the data can also change its hash. Authentication requires HMAC or a digital signature, covered in [[HMAC]] and [[Ed25519-Signatures]].

## Lab Title

SHA-256 Hashing — computing digests with `hashlib`, verifying official vectors, and streaming large files safely.

## Objective

By the end of this lab you will be able to:

1. Compute SHA-256 digests of strings and files.
2. Verify the FIPS 180-4 «abc» and empty-string vectors.
3. Explain the properties of a cryptographic hash function.
4. Hash large files incrementally with `update`.
5. Use `hmac.compare_digest` when comparing digests.
6. State what SHA-256 does and does not provide.

## Difficulty

Beginner. You need basic Python strings, bytes, and file handling.

## Learning Outcomes

After completing this lab you can:

- Convert between text, bytes, and hexadecimal digests.
- Describe preimage, second-preimage, and collision resistance.
- Explain why the avalanche effect matters.
- Hash a file of arbitrary size with bounded memory.
- Explain the length-extension issue and why HMAC avoids it.

## Prerequisites

- [[SHA-2]], [[SHA-2-Variants]], [[Hash-Properties]], [[Avalanche-Effect]].
- [[Preimage-Resistance]], [[Collision-Resistance]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

`hashlib` and `hmac` are in the standard library, so no `pip install` is needed.

## Initial State

A fresh directory with an active environment. The script creates a small temporary file, hashes it two ways, and deletes it at the end.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `sha256_hashing.py` with the code below.
3. Run it and confirm both FIPS vectors match.
4. Inspect the avalanche demonstration.
5. Confirm the streaming hash equals the one-shot hash of the same file.
6. Complete verification and cleanup.

## Commands and Code

```python
"""SHA-256 hashing lab using the Python standard library."""

import hashlib
import hmac
import os


def sha256_hex(data: bytes) -> str:
    """Return the SHA-256 digest of data as lowercase hexadecimal."""
    return hashlib.sha256(data).hexdigest()


def sha256_stream(path: str, chunk_size: int = 65536) -> str:
    """Hash a file in chunks so memory use stays bounded."""
    digest = hashlib.sha256()
    with open(path, "rb") as handle:
        while chunk := handle.read(chunk_size):
            digest.update(chunk)
    return digest.hexdigest()


def check_vectors() -> None:
    """Verify two official FIPS 180-4 test vectors."""
    cases = [
        (b"", "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"),
        (b"abc", "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"),
    ]
    print("FIPS 180-4 SHA-256 vectors")
    for data, expected in cases:
        actual = sha256_hex(data)
        print(f"  input {data!r}: {actual}")
        print(f"  matches published value: {actual == expected}")


def main() -> None:
    check_vectors()

    first = b"Lab data block A"
    second = b"Lab data block B"
    print("\nAvalanche demonstration")
    print("  hash A:", sha256_hex(first))
    print("  hash B:", sha256_hex(second))
    print("  digests differ:", sha256_hex(first) != sha256_hex(second))

    path = "lab_data.bin"
    with open(path, "wb") as handle:
        handle.write(first * 1000)
    try:
        one_shot = sha256_hex(first * 1000)
        streamed = sha256_stream(path)
        print("\nFile hashing")
        print("  file size:", os.path.getsize(path), "bytes")
        print("  one-shot equals streamed:", one_shot == streamed)

        stored = streamed
        checked = hmac.compare_digest(stored, streamed)
        print("  constant-time comparison:", checked)
    finally:
        os.remove(path)


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `hashlib.sha256(data)` creates a hash object and feeds it data in one call. `hexdigest` returns the 64-character hexadecimal representation of the 32-byte digest.
- `sha256_stream` opens the file in binary mode and calls `update` on 64 KiB chunks. The walrus operator `chunk := handle.read(chunk_size)` reads until an empty chunk signals end of file.
- `check_vectors` uses the two shortest official vectors. Both are public test values.
- The avalanche demonstration hashes two similar inputs; the resulting digests are unrelated-looking, illustrating the property described in [[Avalanche-Effect]].
- `hmac.compare_digest` compares digests in constant time. For a plain integrity check this is good practice, but it does not authenticate the source; use HMAC for that.
- The `finally` block removes the temporary file even if an error occurs.

Run it:

```bash
python sha256_hashing.py
```

## Expected Output

Illustrative output from Python 3.13 follows. The vector values are fixed and verified.

```text
FIPS 180-4 SHA-256 vectors
  input b'': e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
  matches published value: True
  input b'abc': ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
  matches published value: True

Avalanche demonstration
  hash A: c1816ed2d5fd92888ef308e04aaa3590ab614ef6565eecc638e459fd0d8d7430
  hash B: 08542babd756e3c8bc4f1b59491330855ce07da017a8ff6b72c4ca666aa900e5
  digests differ: True

File hashing
  file size: 16000 bytes
  one-shot equals streamed: True
  constant-time comparison: True
```

All digest values above were recorded from a real run on Python 3.13. The FIPS vector digests are fixed by the standard; the avalanche digests depend on the exact input bytes shown in the code.

## Technical Explanation

SHA-256 processes messages in 512-bit blocks after padding. It maintains eight 32-bit state words initialised to constants derived from the square roots of the first eight primes. Each block passes through 64 rounds using rotations, shifts, XOR, and additions, following the Merkle-Damgard construction described in [[Merkle-Damgard-Construction]].

The output is always 32 bytes. The digest of the empty string is therefore not empty; it is a fixed value that appears in many protocols as a default or placeholder.

Hashing is not encryption. It is one-way: there is no inverse operation that recovers the input from the digest. Because the input space is unbounded and the output space has $2^{256}$ values, collisions must exist, but finding one by brute force requires about $2^{128}$ operations by the birthday bound, as explained in [[Birthday-Attacks-Hash]].

SHA-256 suffers from length extension: given a digest and its length but not the secret prefix, an attacker can compute the digest of a longer message. This is why HMAC, which uses a nested construction, is used for authentication instead of a plain `hash(key + message)` call.

## Mathematical Explanation

Let $M$ be the message and $H$ the SHA-256 compression function. After padding $M$ into $n$ blocks $M_1,\ldots,M_n$, the chaining values are:

$$h_0 = IV, \qquad h_i = H(h_{i-1}, M_i)$$

The final digest is $h_n$ serialised as eight 32-bit words. Define the variables:

- $IV$ is the fixed initial value of eight 32-bit words.
- $h_i$ is the chaining value after block $i$.
- $H$ is the compression function with 64 rounds.

Security properties, defined in [[Hash-Properties]]:

- Preimage resistance: given $y$, it is infeasible to find $M$ with $H(M)=y$. Cost about $2^{256}$.
- Second-preimage resistance: given $M_1$, it is infeasible to find $M_2 \neq M_1$ with $H(M_2)=H(M_1)$. Cost about $2^{256}$.
- Collision resistance: it is infeasible to find any distinct $M_1,M_2$ with equal digests. Cost about $2^{128}$ by the birthday bound.

Numerical check from the lab: $H(\text{"abc"}) = \texttt{ba7816bf...f20015ad}$, matching the FIPS 180-4 published value byte for byte. The empty-string digest $\texttt{e3b0c442...52b855}$ is also an official vector. These checks confirm that `hashlib` is using the standard algorithm.

## Security Analysis

SHA-256 is currently secure for all three properties above. It is approved by NIST in FIPS 180-4 and is used in TLS, code signing, blockchain systems, and HMAC. SHA-1 and MD5 are deprecated because practical collisions exist; see [[SHA-1]] and [[MD5]].

The main implementation risks are not the algorithm. Comparing digests with `==` can leak timing information in some contexts, so `hmac.compare_digest` is preferred. Storing unsalted SHA-256 digests of passwords is unacceptable because fast hashing enables brute-force attacks; use [[Argon2id-Password-Hashing]] instead.

Hashing a file does not prove the file is correct unless the digest came from a trusted source. That problem is addressed by digital signatures in [[Ed25519-Signatures]] or keyed MACs in [[HMAC-Generation-and-Verification]].

The SHA-2 family offers several output sizes, each with a different security level:

| Variant | Output size | Collision strength | Typical use |
|---|---|---|---|
| SHA-224 | 28 bytes | 112 bits | Constrained environments |
| SHA-256 | 32 bytes | 128 bits | General purpose, HMAC, signatures |
| SHA-384 | 48 bytes | 192 bits | TLS transcript hashes |
| SHA-512 | 64 bytes | 256 bits | High-security applications |
| SHA-512/256 | 32 bytes | 128 bits | 32-bit-friendly truncated variant |

SHA-256 and SHA-512 use different internal word sizes, 32 bits and 64 bits respectively, which is why SHA-512 is often faster on 64-bit processors. The truncated variants use different initial values from the untruncated ones, preventing a simple length-extension relationship between them.

When a hash is used for a keyed purpose, prefer HMAC over a hand-built construction, and prefer Argon2id when the input is a password. Those choices are explained in [[HMAC]] and [[Argon2id-Password-Hashing]]. A digest also cannot tell you when it was produced, so integrity systems pair it with a trusted timestamp or a monotonically increasing version number.

## Verification

1. Confirm both FIPS 180-4 vectors print `True`.
2. Confirm the digest length is 64 hexadecimal characters.
3. Confirm the one-shot and streamed file hashes are equal.
4. Confirm the temporary file is removed after the run.
5. Hash the same input twice and confirm identical digests.
6. Change one byte of the input and confirm the whole digest changes.
7. Confirm `hashlib.sha256(b"abc").digest()` returns 32 bytes.

## Common Errors

- Hashing a string directly without encoding it to bytes; `hashlib` requires bytes-like input.
- Comparing hexadecimal digests with `==` in security-sensitive code.
- Assuming the digest encrypts the input; hashing is irreversible.
- Loading an entire large file into memory instead of streaming it.
- Using SHA-256 directly for password storage.

## Troubleshooting

If a `TypeError` mentions strings, encode the input with `.encode("utf-8")`. If file hashing fails, confirm the file is opened in binary mode. If the streamed hash differs, check that the same bytes are written in the one-shot case.

## Cleanup

```bash
deactivate
cd ..
rm -rf sha256-hashing-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force sha256-hashing-lab`. The script removes `lab_data.bin` itself.

## Knowledge Check

1. What is the output size of SHA-256?
2. State the three standard hash security properties and their approximate brute-force costs.
3. Why does the empty input still produce a digest?
4. What does the avalanche effect mean in the lab output?
5. Why must passwords not be stored as plain SHA-256 digests?
6. What is a length-extension attack and how does HMAC avoid it?

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [Python Documentation: hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python Documentation: hmac.compare_digest](https://docs.python.org/3/library/hmac.html#hmac.compare_digest) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST Special Publication 800-107 Rev. 1](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-107r1.pdf) — NIST, 2012, hash security guidance. Accessed 2026-11-24.
- [Merkle-Damgård construction](https://en.wikipedia.org/wiki/Merkle%E2%80%93Damg%C3%A5rd_construction) — Wikipedia contributors, general reference. Accessed 2026-11-24.
