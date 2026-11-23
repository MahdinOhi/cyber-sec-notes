---
title: File Encryption and Streaming
aliases:
  - Streaming Encryption
  - Chunked AEAD
tags:
  - cryptography
  - symmetric
  - implementation
type: implementation
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# File Encryption and Streaming

> [!info]+ Key idea
>
> Large files are encrypted by splitting them into chunks, each with its own AEAD nonce and authentication tag, with a chunk index in AAD and an explicit end marker. This avoids per-nonce size limits and prevents truncation or chunk reordering from going unnoticed.

## Introduction

AEAD APIs such as `AESGCM` operate on one message at a time and return ciphertext with a tag. That works for tokens and small records, but a multi-gigabyte file cannot be loaded into memory as one Python bytes object. The same problem appears in network streams and database backups.

Streaming encryption solves this by processing fixed-size chunks. Each chunk is an independent AEAD message with its own nonce. The application must supply framing so that:

- every chunk is authenticated;
- the receiver knows the chunk order;
- truncation and chunk deletion are detected;
- no unverified plaintext is released.

These requirements are easy to state and easy to get wrong. This note gives a concrete pattern and explains each part.

## Why not simply encrypt the whole file with one nonce

GCM limits a single IV to about 64 GiB of plaintext ([[GCM]]), and ChaCha20-Poly1305 limits a nonce to just under 256 GiB ([[ChaCha20-Poly1305-Implementation]]). Larger files exceed the security bounds of the construction. Even below those limits, a single huge tag gives poor error locality: any change forces rejection of the entire file, and any partial write makes recovery difficult.

Chunking with independent nonces also allows random access, parallel processing, and early detection of corruption. The cost is a tag per chunk: 16 bytes per 64 KiB chunk is about 0.024 percent overhead.

## Design of a chunked format

A practical file format has three parts.

1. A header containing a magic value and an 8-byte random nonce prefix. The magic value identifies the format version.
2. A sequence of sealed chunks. Chunk $i$ uses nonce `prefix || big_endian(i)` and AAD `magic || b"D" || big_endian(i)`. The `D` byte marks a data chunk.
3. A final empty chunk with AAD `magic || b"E" || big_endian(last_index + 1)`. Its only purpose is to prove that the stream ended where the sender intended.

The end marker prevents truncation attacks. Without it, an attacker could delete the last chunk and the receiver would accept a shorter file as authentic. Including the index in AAD prevents an attacker from swapping or replaying chunks.

The nonce layout uses 8 random bytes plus a 4-byte counter, following the spirit of RFC 5116's recommended format ([[Key-and-Nonce-Generation]]). The counter must stay below $2^{32}$; with 64 KiB chunks that allows about 256 TiB per prefix, far beyond practical needs.

## Python implementation

The following code implements encryption and decryption of a file with AES-GCM chunks. It writes decrypted data to a temporary file and replaces the destination only after every chunk, including the end marker, has verified.

```python
import os
import struct
from pathlib import Path

from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

MAGIC = b"SF1\x00"          # format identifier, version 1
CHUNK = 64 * 1024
COUNTER_LIMIT = 2**32 - 1


def _nonce(prefix: bytes, index: int) -> bytes:
    if index >= COUNTER_LIMIT:
        raise RuntimeError("chunk counter exhausted, use a new key")
    return prefix + struct.pack(">I", index)


def encrypt_file(key: bytes, src: Path, dst: Path) -> None:
    aead = AESGCM(key)
    prefix = os.urandom(8)
    with src.open("rb") as fin, dst.open("wb") as fout:
        fout.write(MAGIC + prefix)
        index = 0
        while True:
            block = fin.read(CHUNK)
            if not block:
                break
            aad = MAGIC + b"D" + struct.pack(">I", index)
            fout.write(aead.encrypt(_nonce(prefix, index), block, aad))
            index += 1
        aad = MAGIC + b"E" + struct.pack(">I", index)
        fout.write(aead.encrypt(_nonce(prefix, index), b"", aad))


def decrypt_file(key: bytes, src: Path, dst: Path) -> None:
    aead = AESGCM(key)
    tmp = dst.with_name(dst.name + ".tmp")
    with src.open("rb") as fin:
        header = fin.read(len(MAGIC) + 8)
        if len(header) != len(MAGIC) + 8 or header[:len(MAGIC)] != MAGIC:
            raise ValueError("unrecognised file header")
        prefix = header[len(MAGIC):]
        index = 0
        try:
            with tmp.open("wb") as fout:
                while True:
                    sealed = fin.read(CHUNK + 16)
                    if not sealed:
                        raise ValueError("missing end marker")
                    if len(sealed) == 16:
                        aad = MAGIC + b"E" + struct.pack(">I", index)
                        aead.decrypt(_nonce(prefix, index), sealed, aad)
                        if fin.read(1):
                            raise ValueError("trailing data after end marker")
                        break
                    aad = MAGIC + b"D" + struct.pack(">I", index)
                    block = aead.decrypt(_nonce(prefix, index), sealed, aad)
                    fout.write(block)
                    index += 1
            os.replace(tmp, dst)
        except BaseException:
            tmp.unlink(missing_ok=True)
            raise
```

Objective: encrypt and decrypt files larger than memory with authenticated chunks. Dependency: `pip install cryptography`. The 12-byte nonce is `prefix || counter`, the AAD binds the format, chunk type, and index, and decryption raises `InvalidTag` on any modification. Expected output: `decrypt_file` reproduces the original bytes. This code was not executed in this environment; test it locally with small and large files, including a truncated file and a file with a modified byte, before using the pattern anywhere important.

## Important implementation details

### Verify before writing

`AESGCM.decrypt()` returns plaintext only after checking the tag, so writing its return value is safe. If a lower-level API is used where `update()` returns plaintext before tag verification, buffer that output until `finalize()` succeeds ([[Authentication-Failure-Handling]]).

### Atomic replacement

Writing to a temporary file and calling `os.replace` prevents a partially decrypted file from appearing at the destination after a failure. The temporary file is deleted on any exception.

### header authentication

The header bytes are not encrypted, but they are included in every chunk's AAD. An attacker who changes the magic value or prefix causes every chunk to fail verification. This is simpler and safer than trying to authenticate the header with a separate tag.

### Chunk size trade-off

Larger chunks reduce the 16-byte-per-chunk overhead and the number of AES setup calls. Smaller chunks reduce latency and the amount of data reprocessed after corruption. 64 KiB is a reasonable general choice.

### Parallelism

Chunks are independent, so encryption and decryption can be distributed across threads or processes. The only shared state is the prefix and the index-to-chunk mapping. Reassembly must still use the index in AAD to detect reordering.

## Alternatives

- Full-disk encryption uses XTS-AES ([[XTS]]), which has no authentication and is not appropriate for file exchange.
- `cryptography.fernet.Fernet` is a high-level recipe using AES-CBC with HMAC. It authenticates the whole message but loads it into memory, so it is not a streaming solution.
- AES-GCM-SIV ([[Misuse-Resistant-Encryption]]) can replace AES-GCM per chunk if nonce uniqueness is uncertain, at the cost of two passes per chunk.
- A dedicated streaming AEAD construction is possible but should come from a standard or a reviewed protocol, not from ad hoc chaining.

## Common mistakes

- Reusing one nonce for every chunk. This is catastrophic for GCM.
- Using a random nonce per chunk without recording it; the receiver cannot reconstruct the nonce.
- Omitting the chunk index from AAD, which allows chunk reordering.
- Omitting an end marker, which allows truncation.
- Writing decrypted bytes directly to the final destination before all tags verify.
- Using a 2-byte or 4-byte random nonce prefix and relying on luck.
- Ignoring per-key limits on the number of encrypted chunks.

## Comparison at a glance

| Design | Authenticated | Streaming | Reorder detection | Truncation detection |
|---|---|---|---|---|
| Single large GCM message | Yes | No | Yes | Yes |
| Chunked AEAD with index in AAD | Yes | Yes | Yes | Yes, with end marker |
| CBC with trailing MAC | Only if encrypt-then-MAC | Yes | Only if index authenticated | Only with explicit length |
| XTS-AES | No | Yes | No | No |

## References

- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://doi.org/10.6028/NIST.SP.800-38D) — NIST, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — D. McGrew, IETF, January 2008. Accessed 2026-11-24.
- [Python cryptography, AEAD classes](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Python os.replace documentation](https://docs.python.org/3/library/os.html#os.replace) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST SP 800-38E: XTS-AES Mode for Confidentiality on Storage Devices](https://doi.org/10.6028/NIST.SP.800-38E) — NIST, January 2010. Accessed 2026-11-24.
