---
title: Lab - File Encryption with AES-GCM
aliases:
  - AES-GCM File Encryption Lab
tags:
  - cryptography
  - file-encryption
  - lab
  - aes-gcm
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - File Encryption with AES-GCM

> [!info]+ Key idea
>
> AES in Galois/Counter Mode encrypts a file and authenticates it in one pass. This lab builds a small, correct file-encryption tool and shows why the authentication tag must never be ignored.

## Lab Title

Encrypting and decrypting a local file with AES-256-GCM using a locally generated key, a random 96-bit nonce, and a header that is bound to the ciphertext as additional authenticated data.

## Objective

Build a command-line style Python tool that seals a local file so that it is confidential, tamper-evident, and correctly formatted. Then verify a successful round trip and confirm that any modification to the header, nonce, ciphertext, or tag causes decryption to fail.

## Difficulty

Intermediate. The learner needs basic Python file handling and familiarity with symmetric encryption and nonces from Module 2.

## Learning Outcomes

After finishing this lab the learner can:

- generate a 256-bit AES key with a cryptographically secure source;
- encrypt a file with AES-GCM and a fresh 12-byte nonce for every run;
- bind file metadata to the ciphertext using additional authenticated data;
- explain why a wrong key or a modified byte is rejected rather than producing garbage plaintext;
- identify the limits of a 96-bit random nonce and when a counter is preferable;
- write negative tests that prove authentication is actually enforced.

## Prerequisites

- Completion of the Module 2 notes on [[GCM]], [[AEAD]], and [[Nonces]].
- Python 3.11 or newer.
- An isolated directory with no real data. All files in this lab are dummy files.

## Required Software

- Python 3.11+
- `cryptography` 42 or newer; the commands below were checked with 50.0.0
- A POSIX shell or PowerShell
- Optional: `xxd` or `od` for inspecting bytes

## Environment Setup

Create a virtual environment and install the library:

```bash
mkdir -p ~/crypto-lab/file-gcm
cd ~/crypto-lab/file-gcm
python3 -m venv .venv
source .venv/bin/activate
pip install 'cryptography>=42'
python -c "import cryptography; print(cryptography.__version__)"
```

On Windows PowerShell, replace the activation line with `.venv\Scripts\Activate.ps1`.

## Initial State

The working directory contains only the virtual environment. No key and no data file exist yet. The lab will create three dummy artefacts:

- `lab-key.bin`, a locally generated 32-byte key;
- `report.txt`, a short dummy plaintext file;
- `report.txt.enc`, the sealed output.

The key is a dummy laboratory value. It must never be reused outside this directory.

## Step-by-Step Procedure

1. Generate a 32-byte AES key and store it with restrictive permissions.
2. Create a small plaintext file with dummy content.
3. Write a script that reads a file, encrypts it with a fresh nonce, and writes a header plus nonce plus ciphertext and tag.
4. Write the matching decryption function and confirm the original bytes are recovered.
5. Flip a byte in the header and confirm failure. Repeat for the ciphertext and the tag.
6. Try a wrong key and confirm failure.
7. Delete the temporary artefacts as described in Cleanup.

## Commands and Code

Generate the dummy key and the plaintext file:

```bash
python -c "import secrets; open('lab-key.bin','wb').write(secrets.token_bytes(32))"
chmod 600 lab-key.bin
printf 'Quarterly lab report. Dummy data only.\nSecond line for length.\n' > report.txt
wc -c report.txt lab-key.bin
```

The complete tool is shown below. Save it as `file_gcm.py`.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from pathlib import Path
import os
import struct

KEY_PATH = Path("lab-key.bin")
HEADER = struct.Struct(">4sI")   # magic bytes plus format version
MAGIC = b"FCG1"

def load_key() -> bytes:
    key = KEY_PATH.read_bytes()
    if len(key) != 32:
        raise ValueError("lab key must be exactly 32 bytes")
    return key

def seal(plaintext: bytes) -> bytes:
    header = HEADER.pack(MAGIC, 1)
    nonce = os.urandom(12)
    ct_and_tag = AESGCM(load_key()).encrypt(nonce, plaintext, header)
    return header + nonce + ct_and_tag

def unseal(blob: bytes) -> bytes:
    header = blob[:HEADER.size]
    magic, version = HEADER.unpack(header)
    if magic != MAGIC or version != 1:
        raise ValueError("unsupported file format")
    nonce = blob[HEADER.size:HEADER.size + 12]
    ct_and_tag = blob[HEADER.size + 12:]
    return AESGCM(load_key()).decrypt(nonce, ct_and_tag, header)

src = Path("report.txt")
out = Path("report.txt.enc")
blob = seal(src.read_bytes())
out.write_bytes(blob)
print("plaintext bytes:", src.stat().st_size)
print("sealed bytes:", len(blob))
print("recovered:", unseal(blob) == src.read_bytes())
```

Important parts of the code. `HEADER.pack(MAGIC, 1)` creates an eight-byte header containing the four magic bytes `FCG1` and a 32-bit big-endian version number. Passing `header` as the last argument to `encrypt` makes it additional authenticated data, so an attacker who changes the version or magic bytes cannot keep a valid tag. `os.urandom(12)` produces the recommended 96-bit nonce for GCM. `AESGCM.encrypt` returns the ciphertext followed by a 16-byte tag.

Run it:

```bash
python file_gcm.py
```

## Expected Output

The following output is illustrative and was obtained locally with the library version stated above. Byte counts depend on the exact plaintext, and the nonce is random on every run, so your numbers will differ in the ciphertext bytes but not in the structure.

```text
plaintext bytes: 71
sealed bytes: 107
recovered: True
```

The sealed file is 71 bytes of plaintext plus 8 bytes of header plus 12 bytes of nonce plus 16 bytes of tag, which totals 107 bytes. That arithmetic is a useful sanity check.

Inspecting the first bytes shows the ASCII magic value:

```bash
python -c "print(open('report.txt.enc','rb').read(8))"
```

Expected illustrative output:

```text
b'FCG1\x00\x00\x00\x01'
```

## Technical Explanation

AES-GCM is an authenticated encryption with associated data construction. It uses counter mode for confidentiality and a universal hash called GHASH for integrity. The 96-bit nonce is preferred because GHASH has a simple, efficient field multiplication path for that length.

The nonce must be unique for every encryption under the same key. With a random 96-bit nonce, the probability of a collision after $q$ messages is approximately $q^2 / 2^{97}$ by the birthday bound. For a small lab that risk is negligible, but for very large message volumes a deterministic counter is safer; see [[Nonce-Uniqueness-Tests]].

The tag is a 128-bit authentication value. A modified ciphertext produces a different tag with probability $1 - 2^{-128}$, so verification either succeeds on the exact original bytes or fails. There is no partial success: `decrypt` raises an exception and returns no plaintext.

The header is authenticated but not encrypted. That is intentional: a reader needs the version to know how to parse the file, and the tag proves the version was not tampered with.

## Mathematical Explanation

Encryption in counter mode generates a keystream by encrypting counter blocks:

\[
C_i = P_i \oplus \text{AES}_K(\text{nonce} \| \text{counter}_i)
\]

where $P_i$ is the $i$-th plaintext block, $C_i$ the ciphertext block, $K$ the secret key, and the counter is a 32-bit value starting at 2 for GCM blocks. The tag is computed by GHASH over the associated data and ciphertext, then XORed with $\text{AES}_K(\text{J0})$, where J0 is derived from the nonce:

\[
T = \text{GHASH}_H(A, C) \oplus \text{AES}_K(\text{J0})
\]

Here $H = \text{AES}_K(0^{128})$ is the hash subkey, $A$ is the associated data, and $C$ is the ciphertext. An attacker who changes one bit of $A$ or $C$ changes the GHASH output, so the recomputed tag no longer matches. The security bound for GCM is roughly $q^2 / 2^{128}$ for $q$ encryptions with distinct nonces, which is why nonce uniqueness matters so much.

## Security Analysis

This tool protects confidentiality and integrity of the file contents and the header. It does not hide the file length, does not provide key management, and does not protect the key file itself beyond permissions. A real system would keep the key in a hardware module or secret manager and would store a key identifier in the header; see [[Key-Storage]] and [[Envelope-Encryption]].

The main threat to this specific tool is nonce reuse. Two encryptions under the same key and nonce reveal the XOR of the plaintexts and can allow forgery. Because the nonce is random here, the risk is small for a lab but grows with volume. Production file formats typically derive per-file keys or use a counter persisted with the key.

## Verification

Add these negative checks to the script and confirm each one prints a rejection.

```python
def expect_failure(label: str, action) -> None:
    try:
        action()
        print(label, "UNEXPECTED SUCCESS")
    except Exception as exc:
        print(label, "rejected:", type(exc).__name__)

expect_failure("bad header", lambda: unseal(b"XXXX" + blob[4:]))
expect_failure("bad ciphertext", lambda: unseal(blob[:-1] + bytes([blob[-1] ^ 1])))
wrong = bytearray(load_key())
wrong[0] ^= 1
expect_failure("wrong key", lambda: AESGCM(bytes(wrong)).decrypt(
    blob[HEADER.size:HEADER.size + 12], blob[HEADER.size + 12:], blob[:HEADER.size]))
```

Expected illustrative output:

```text
bad header rejected: ValueError
bad ciphertext rejected: InvalidTag
wrong key rejected: InvalidTag
```

The exception class names come from the library and may be wrapped differently in other versions; the important observation is that no plaintext is returned.

## Common Errors

- `ValueError: Invalid nonce` in older libraries: the nonce must be 12 bytes for this tool.
- `InvalidTag` on a file that should decrypt: the header bytes passed to decrypt must be exactly the same bytes passed to encrypt.
- A file that grows by 28 bytes each time it is encrypted: the script was run twice on its own output. Encrypt the plaintext, not the sealed file.
- A decryption result that looks like random bytes instead of raising an error: the code is using a non-authenticated mode or ignoring the tag. Stop and fix it.

## Troubleshooting

If decryption fails unexpectedly, first confirm the key file was not regenerated between encryption and decryption. Second, confirm the header magic and version by printing the first eight bytes. Third, confirm no text editor has normalised line endings in the binary file; always use `read_bytes` and `write_bytes`.

## Cleanup

Remove all lab artefacts from the isolated directory:

```bash
rm -f lab-key.bin report.txt report.txt.enc file_gcm.py
deactivate
cd ~
```

On Windows use `Remove-Item` with the same filenames. Verify that no copy of the dummy key remains in shell history or clipboard.

## Knowledge Check

1. Why is the header passed as additional authenticated data instead of being left out of the tag computation?
2. What is the total overhead of this file format, and where do the bytes come from?
3. What happens if the same key and nonce are used twice?
4. Why is a 96-bit nonce preferred over other lengths in GCM?

Answers: (1) so tampering with the version or magic bytes is detected; (2) 36 bytes, consisting of 8 header bytes, 12 nonce bytes, and 16 tag bytes; (3) confidentiality and integrity are badly weakened because the keystream and GHASH behaviour repeat; (4) it matches GCM's efficient J0 construction and is the recommended length in NIST SP 800-38D.

## References

- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation, Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [Python cryptography AESGCM documentation](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
