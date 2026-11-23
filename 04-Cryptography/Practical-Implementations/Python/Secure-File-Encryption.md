---
title: "Secure File Encryption"
aliases:
  - Python Secure File Encryption Lab
  - Argon2id plus AES-GCM File Format
tags:
  - cryptography
  - python
  - file-encryption
  - aead
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secure File Encryption

> [!info]+ Key idea
>
> Secure file encryption combines a password-based KDF with authenticated encryption: Argon2id turns a password into a key, and AES-GCM protects the content and detects tampering. This lab builds a small file format with a magic header, a random salt, a random nonce, and associated data that binds the header to the ciphertext.

> [!warning+] Dummy password and lab format
>
> The password is the public dummy string `lab-password-only`. The custom file format is educational; real applications should prefer established formats such as age or GPG. Do not use this lab code to protect real files.

## Lab Title

Secure File Encryption — encrypting and decrypting a local file with Argon2id and AES-GCM, with a documented binary layout and tamper detection.

## Objective

By the end of this lab you will be able to:

1. Design a minimal encrypted-file format with version, salt, nonce, and ciphertext.
2. Derive a key from a password with Argon2id.
3. Encrypt file contents with AES-GCM and bind the header as associated data.
4. Decrypt and verify the file, rejecting tampering.
5. Explain why the password must never be stored in the file.
6. State the limitations of the educational format versus a standard tool.

## Difficulty

Intermediate. You need [[Argon2id-Password-Hashing]], [[AES-GCM-Encryption]], and [[Key-Derivation-Functions]].

## Learning Outcomes

After completing this lab you can:

- Describe the byte layout of an encrypted file.
- Explain why the salt and nonce must be random and stored.
- Explain why the header is authenticated as associated data.
- Detect wrong passwords and modified files through tag failure.
- Discuss chunked encryption for large files and its nonce requirements.

## Prerequisites

- [[File-Encryption-Streaming]], [[AEAD]], [[Password-Hashing]], [[HKDF-Key-Derivation]].
- [[AES-GCM-Decryption]], [[Argon2id-Password-Hashing]].
- Python 3.11+ with `cryptography` and `argon2-cffi`.

## Required Software

- Python 3.11+.
- `cryptography` version 42+ and `argon2-cffi` version 23+.
- Terminal and text editor.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "cryptography>=42" "argon2-cffi>=23"
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install "cryptography>=42" "argon2-cffi>=23"
```

## Initial State

A fresh directory with an active environment. No files exist. The script creates a plaintext file, encrypts it, decrypts it, and removes both files at the end.

## Step-by-Step Procedure

1. Confirm the environment and library versions.
2. Create `secure_file_encryption.py` with the code below.
3. Run it and inspect the printed file format.
4. Confirm the decrypted content matches the original.
5. Modify one byte of the encrypted file and confirm decryption fails.
6. Complete verification and cleanup.

## Commands and Code

```python
"""Educational encrypted-file format. Dummy password only."""

import os
import secrets

from argon2.low_level import Type, hash_secret_raw
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

MAGIC = b"LABENC1"
SALT_LEN = 16
NONCE_LEN = 12
HEADER_LEN = len(MAGIC) + SALT_LEN + NONCE_LEN
PASSWORD = b"lab-password-only"  # Public dummy password.


def derive_key(password: bytes, salt: bytes) -> bytes:
    """Derive a 256-bit key with Argon2id and lab-sized parameters."""
    return hash_secret_raw(
        secret=password,
        salt=salt,
        time_cost=2,
        memory_cost=19456,
        parallelism=1,
        hash_len=32,
        type=Type.ID,
    )


def encrypt_file(path: str, plaintext: bytes) -> bytes:
    """Return an encrypted blob using a fresh salt and nonce."""
    salt = secrets.token_bytes(SALT_LEN)
    nonce = secrets.token_bytes(NONCE_LEN)
    header = MAGIC + salt + nonce
    key = derive_key(PASSWORD, salt)
    ciphertext = AESGCM(key).encrypt(nonce, plaintext, header)
    return header + ciphertext


def decrypt_file(blob: bytes) -> bytes:
    """Verify the header and tag, then return plaintext."""
    if len(blob) < HEADER_LEN + 16 or blob[:len(MAGIC)] != MAGIC:
        raise ValueError("not a valid lab encrypted file")
    header = blob[:HEADER_LEN]
    salt = header[len(MAGIC):len(MAGIC) + SALT_LEN]
    nonce = header[-NONCE_LEN:]
    key = derive_key(PASSWORD, salt)
    return AESGCM(key).decrypt(nonce, blob[HEADER_LEN:], header)


def main() -> None:
    plaintext = b"Top secret lab file contents\n"
    path = "lab_secret.enc"
    blob = encrypt_file(path, plaintext)
    with open(path, "wb") as handle:
        handle.write(blob)
    try:
        print("Secure file encryption (educational format)")
        print("  magic:", blob[:len(MAGIC)])
        print("  salt length:", SALT_LEN, "bytes")
        print("  nonce length:", NONCE_LEN, "bytes")
        print("  total file length:", len(blob), "bytes")
        print("  plaintext length:", len(plaintext), "bytes")
        print("  decrypted matches:", decrypt_file(blob) == plaintext)

        tampered = bytearray(blob)
        tampered[-1] ^= 1
        try:
            decrypt_file(bytes(tampered))
            print("  tampering rejected: False")
        except Exception:
            print("  tampering rejected: True")
    finally:
        os.remove(path)


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `MAGIC = b"LABENC1"` identifies the format and version. It is public and authenticated as associated data.
- `derive_key` calls Argon2id with a random 16-byte salt and lab-sized parameters. The salt is stored in the header so the recipient can reproduce the key.
- `encrypt_file` generates a fresh salt and nonce for every file. The password is never stored.
- `AESGCM(key).encrypt(nonce, plaintext, header)` authenticates the header. An attacker who changes the magic, salt, or nonce causes tag failure.
- `decrypt_file` validates length and magic before deriving a key, then decrypts. Any mismatch raises an exception.
- The `path` argument is used to write the file; the function returns the blob so the caller can also inspect it in memory.

Run it:

```bash
python secure_file_encryption.py
```

## Expected Output

Illustrative output from Python 3.13 follows. The salt and nonce are random, so the exact file length is stable but byte values differ.

```text
Secure file encryption (educational format)
  magic: b'LABENC1'
  salt length: 16 bytes
  nonce length: 12 bytes
  total file length: 80 bytes
  plaintext length: 29 bytes
  decrypted matches: True
  tampering rejected: True
```

The file is 7 + 16 + 12 = 35 header bytes plus 29 plaintext bytes plus a 16-byte tag, giving 80 bytes total.

## Technical Explanation

The layout is `magic | salt | nonce | ciphertext | tag`. Magic identifies the format, salt feeds Argon2id, nonce feeds AES-GCM, and the last 16 bytes are the GCM tag. Every field except the password is public.

Using the header as associated data is important. Without it, an attacker could swap the salt or nonce with values of their choosing and attempt to manipulate the decryption. Authentication binds the parameters to the ciphertext.

The password must never be stored in the file. It is supplied out of band, and the salt ensures that identical passwords produce different keys for different files. This prevents precomputed rainbow tables from being reused across files.

For large files, reading everything into memory is impractical. A chunked design splits the plaintext into blocks and encrypts each with a nonce derived from a base nonce plus a chunk counter, while authenticating the chunk index as associated data. Each (key, nonce) pair must remain unique, as discussed in [[File-Encryption-Streaming]] and [[Nonce-Reuse-Symmetric]].

Each header field has a specific job:

| Field | Size | Secret? | Purpose |
|---|---|---|---|
| Magic | 7 bytes | No | Identifies format and version |
| Salt | 16 bytes | No | Makes the password-to-key derivation unique |
| Nonce | 12 bytes | No | Makes AES-GCM encryption unique |
| Ciphertext | Same as plaintext | No | Confidential content, authenticated by the tag |
| Tag | 16 bytes | No | Detects any change to data or header |

The header is authenticated as associated data, so an attacker cannot downgrade the version string, swap the salt, or replay an old nonce without causing verification to fail. What the format does not hide is metadata: file size, format identity, and the fact that encryption was used are all visible. Hiding those properties requires padding and a different design, which is beyond this lab.

A wrong password produces the same tag failure as a modified file. Applications must report both as a generic decryption failure so that an attacker cannot use error messages to test passwords.

## Mathematical Explanation

Let $P$ be the password, $S$ a 16-byte salt, and $N$ a 12-byte nonce.

The key derivation is:

$$K = \text{Argon2id}(P, S, m=19456, t=2, p=1, L=32)$$

Define the variables:

- $m$ is memory in KiB.
- $t$ is the number of passes.
- $p$ is the number of lanes.
- $L$ is the output length in bytes.

Encryption is:

$$C \| T = \text{AES-GCM}_K(N, M, A)$$

where $M$ is the file content and $A = \text{magic} \| S \| N$ is the associated data. Decryption recomputes $T$ from $C$, $A$, $N$, and $K$, and returns $M$ only if the tag matches.

Numerical check from the lab: a 29-byte plaintext produces a 29-byte ciphertext plus a 16-byte tag. Adding the 35-byte header gives the invariant:

$$\text{total} = |\text{magic}| + |S| + |N| + |M| + 16$$

## Security Analysis

The educational format is not a standard. It lacks key commitment, metadata hiding, and a formal security analysis. Real tools such as age or GPG provide audited formats, recipient-based key wrapping, and interoperable implementations.

Argon2id parameters are deliberately small for lab speed. Production settings should be calibrated to the deployment hardware, with the largest memory value that meets latency targets, as discussed in [[Work-Factors]].

The AES-GCM nonce is random 96 bits. Storing it in the file is safe; uniqueness is what matters. With random nonces, the birthday bound limits a single key to roughly $2^{32}$ encryptions before collision risk becomes relevant. Rekey well before that.

Authenticity depends on the password secrecy. Anyone who knows the password can decrypt and re-encrypt a modified file, producing a valid tag. For stronger guarantees, sign the file with [[Ed25519-Signatures]] or use a digital envelope.

## Verification

1. Confirm the header magic is `LABENC1`.
2. Confirm the salt is 16 bytes and the nonce is 12 bytes.
3. Confirm decryption returns the original plaintext exactly.
4. Confirm changing the last byte causes tag failure.
5. Confirm changing a header byte also causes tag failure.
6. Confirm the password does not appear in the encrypted blob.
7. Confirm the script removes `lab_secret.enc` after running.

## Common Errors

- Storing the password in the file or printing it to a log.
- Reusing a salt or nonce across files.
- Forgetting to authenticate the header as associated data.
- Decrypting before verifying the tag.
- Assuming the custom format is suitable for production.

## Troubleshooting

If decryption fails on a fresh file, confirm the header split offsets are correct. If tampering is not detected, confirm the modified byte is within the authenticated region. If memory use is too high, lower the lab `memory_cost` only.

## Cleanup

Remove the environment when finished:

```bash
deactivate
cd ..
rm -rf secure-file-encryption-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force secure-file-encryption-lab`. Confirm no `lab_secret.enc` remains.

## Knowledge Check

1. Draw the byte layout of the encrypted file.
2. Why are salt and nonce stored in the file but the password is not?
3. Why is the header passed as associated data?
4. What changes in a chunked design for large files?
5. Why is the custom format not production-ready?
6. What does a valid tag prove about the file and the password?

## References

- [NIST Special Publication 800-38D](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, 2007, GCM specification. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-24.
- [age encryption format](https://github.com/C2SP/C2SP/blob/main/age.md) — age specification, current. Accessed 2026-11-24.
- [Python cryptography documentation: AESGCM](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — H. Hildener, current. Accessed 2026-11-24.
