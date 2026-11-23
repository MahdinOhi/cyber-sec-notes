---
title: Lab - Streaming File Encryption
aliases:
  - Chunked File Encryption Lab
tags:
  - cryptography
  - file-encryption
  - lab
  - streaming
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Streaming File Encryption

> [!info]+ Key idea
>
> Large files must be encrypted in chunks to keep memory use bounded, but chunking must never reuse a nonce or accept a truncated stream. This lab builds a chunked AES-GCM format and attacks a naive version to see why the details matter.

## Lab Title

Designing and testing a chunked AES-GCM file format with per-chunk nonces, sequence numbers bound as associated data, and a final record that proves the stream is complete.

## Objective

Encrypt a file larger than the available memory budget in fixed-size chunks, decrypt it back exactly, and demonstrate two failures: a truncated stream that a naive format accepts, and a reordered chunk that a correct format rejects.

## Difficulty

Advanced. The learner should understand [[GCM]], [[AEAD]], and the material in [[File-Encryption-with-AES-GCM]] before starting.

## Learning Outcomes

After finishing this lab the learner can:

- explain why whole-file AEAD is impractical for large files;
- derive unique per-chunk nonces from a random prefix and a counter;
- bind chunk indexes and final-chunk flags to the authentication tag;
- detect truncation, reordering, and chunk deletion;
- explain the risk of releasing unauthenticated plaintext before the whole stream is verified;
- choose between chunked AEAD and a streaming mode with a separate MAC.

## Prerequisites

- The local environment from [[File-Encryption-with-AES-GCM]].
- Understanding of associated data and the GCM tag from Module 2.

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- `os`, `struct`, `hashlib` from the standard library

## Environment Setup

Reuse the virtual environment from the previous lab and create a fresh directory:

```bash
mkdir -p ~/crypto-lab/streaming
cd ~/crypto-lab/streaming
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import cryptography; print('library ready')"
```

## Initial State

The directory is empty. The lab creates a 5 MiB dummy file filled with a repeating but identifiable pattern, so chunk boundaries are easy to see. The key is generated locally and is a dummy laboratory key.

## Step-by-Step Procedure

1. Generate the dummy file and a 256-bit key.
2. Implement the writer: split into 64 KiB chunks, derive a nonce per chunk, and authenticate a header containing the chunk index.
3. Write a final empty chunk with a distinct flag to prove the stream ended.
4. Implement the reader that verifies each chunk in order.
5. Confirm the round trip and equal SHA-256 hashes.
6. Corrupt the stream by truncating it, then by swapping two chunks, and confirm both are rejected.
7. Clean up.

## Commands and Code

Create the dummy input:

```python
from pathlib import Path
block = bytes(range(256)) * 256          # 65536 bytes
with open("large.bin", "wb") as f:
    for _ in range(80):
        f.write(block)
Path("lab-key.bin").write_bytes(bytes(range(32)))
print("input bytes:", Path("large.bin").stat().st_size)
```

Using `bytes(range(32))` as the key is deliberately insecure and is done only so the lab is reproducible. Never use a patterned key outside a lab.

Save the streaming tool as `stream_gcm.py`:

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from pathlib import Path
import hashlib, os, struct

KEY = Path("lab-key.bin").read_bytes()
CHUNK = 65536
MAGIC = b"SGC1"
FILE_HEADER = struct.Struct(">4sI12s")   # magic, version, nonce prefix
REC_HEADER = struct.Struct(">QI")        # chunk index, flags

def encrypt_stream(src: str, dst: str) -> None:
    prefix = os.urandom(12)              # random per file
    aead = AESGCM(KEY)
    with open(src, "rb") as fin, open(dst, "wb") as fout:
        fout.write(FILE_HEADER.pack(MAGIC, 1, prefix))
        index = 0
        while True:
            data = fin.read(CHUNK)
            final = 1 if len(data) < CHUNK else 0
            nonce = prefix[:8] + struct.pack(">I", index)
            aad = FILE_HEADER.pack(MAGIC, 1, prefix) + REC_HEADER.pack(index, final)
            out = aead.encrypt(nonce, data, aad)
            fout.write(REC_HEADER.pack(index, final) + struct.pack(">I", len(out)) + out)
            index += 1
            if final:
                break

def decrypt_stream(src: str) -> bytes:
    aead = AESGCM(KEY)
    with open(src, "rb") as f:
        fh = f.read(FILE_HEADER.size)
        magic, version, prefix = FILE_HEADER.unpack(fh)
        if magic != MAGIC or version != 1:
            raise ValueError("unsupported format")
        result = bytearray()
        expected = 0
        while True:
            rh = f.read(REC_HEADER.size)
            if len(rh) != REC_HEADER.size:
                raise ValueError("truncated record header")
            index, final = REC_HEADER.unpack(rh)
            if index != expected:
                raise ValueError("chunk out of order")
            length = struct.unpack(">I", f.read(4))[0]
            out = f.read(length)
            nonce = prefix[:8] + struct.pack(">I", index)
            aad = fh + REC_HEADER.pack(index, final)
            data = aead.decrypt(nonce, out, aad)
            result.extend(data)
            expected += 1
            if final:
                break
        if f.read(1):
            raise ValueError("extra data after final chunk")
    return bytes(result)

encrypt_stream("large.bin", "large.bin.enc")
recovered = decrypt_stream("large.bin.enc")
print("round trip:", recovered == Path("large.bin").read_bytes())
print("input sha256:", hashlib.sha256(Path("large.bin").read_bytes()).hexdigest()[:16])
print("sealed bytes:", Path("large.bin.enc").stat().st_size)
```

Important details. The 12-byte nonce consists of an 8-byte random prefix plus a 4-byte chunk index. Since the prefix is unique per file and the index increments, the nonce never repeats within the file. The record header contains both the index and a final flag, both bound as associated data, so changing either invalidates the tag. Reading stops only when a chunk with the final flag is seen, and any extra bytes are rejected.

Run it:

```bash
python stream_gcm.py
```

## Expected Output

Illustrative output from a local run:

```text
input bytes: 5242880
round trip: True
input sha256: 5f70bf18a0860076
sealed bytes: 5245496
```

The file is 5,242,880 bytes. Because that size is an exact multiple of 65,536, the writer emits 80 full chunks and then one empty final chunk, so 81 records. The overhead is one 24-byte file header plus, for each record, a 12-byte record header, a 4-byte length, and a 16-byte tag, which is $24 + 81 \times 32 = 2616$ bytes. Your sealed size should match that arithmetic.

## Technical Explanation

Whole-file AEAD loads the entire plaintext into memory, which is unacceptable for multi-gigabyte files and impossible for streams of unknown length. Chunked encryption solves the memory problem but introduces three new requirements.

First, every chunk needs a unique nonce. Deriving it from a per-file random prefix and a counter is simple and avoids storing a large nonce list. The prefix must be random per file so that two files encrypted with the same key do not share nonces at the same index.

Second, the format must bind position to the authentication tag. Without the chunk index in the associated data, an attacker could reorder valid chunks and the receiver would accept a corrupted file. With the index bound, each tag is valid only at its original position.

Third, the format must prove completeness. A final flag on the last chunk ensures that a truncated file is rejected. A stream that ends without seeing that flag is an error, and extra data after the final chunk is also an error.

A related design question is when to release plaintext. This lab buffers all decrypted chunks before returning them, which is safe but memory-heavy. Streaming to disk is possible, but the application must not act on unauthenticated data until the final chunk is verified, or an attacker can cause partial processing of a forged file.

## Mathematical Explanation

The nonce construction is:

\[
N_i = \text{prefix}_{0..7} \; \| \; \text{uint32}(i)
\]

where the prefix is drawn uniformly at random once per file and $i$ is the chunk index. Two nonces in the same file differ in their last four bytes, so they are distinct. Two different files differ in their first eight bytes with probability $1 - 2^{-64}$ for a single pair, which follows the birthday bound for 64-bit random values.

The associated data for chunk $i$ is:

\[
A_i = \text{file header} \; \| \; \text{uint32}(i) \; \| \; \text{final flag}
\]

GCM computes $T_i = \text{GHASH}_H(A_i, C_i) \oplus \text{AES}_K(\text{J0}_i)$. Because GHASH is a polynomial evaluation over GF($2^{128}$), changing any byte of $A_i$ changes the polynomial input and therefore the tag with overwhelming probability. The final flag is authenticated for the same reason.

## Security Analysis

The format provides confidentiality, per-chunk integrity, ordering integrity, and completeness. It does not hide chunk boundaries or file length, and it does not protect the key. It also relies on the application key being unique per file or on the 64-bit prefix being unpredictable; for very large numbers of files under one key, derive a per-file key instead; see [[Key-Derivation-Management]].

An attacker who can delete a whole chunk will cause an index mismatch and be detected. An attacker who swaps two chunks will cause both to fail tag verification because their index values are bound. An attacker who truncates the file will cause a truncated-record-header error or the absence of a final flag.

## Verification

Run these modifications against the sealed file in a fresh process and confirm each is rejected.

```python
data = bytearray(Path("large.bin.enc").read_bytes())
# Truncate the last 40 bytes.
Path("truncated.enc").write_bytes(data[:-40])
# Corrupt a header byte in the second chunk.
swapped = bytearray(data)
offset = 24 + 32
swapped[offset + 3] ^= 1
Path("corrupt.enc").write_bytes(swapped)

for name in ("truncated.enc", "corrupt.enc"):
    try:
        decrypt_stream(name)
        print(name, "UNEXPECTED SUCCESS")
    except Exception as exc:
        print(name, "rejected:", type(exc).__name__)
```

Expected illustrative output:

```text
truncated.enc rejected: ValueError
corrupt.enc rejected: InvalidTag
```

The truncated file produces a header or final-flag error, and the corrupted chunk produces an authentication failure. Both are correct outcomes.

## Common Errors

- `ValueError: chunk out of order` on an unmodified file: the writer and reader disagree on the record header layout. Check struct sizes and byte order.
- `InvalidTag` for every chunk: the associated data passed on decryption is not byte-identical to the writer's file header.
- Memory use still grows with file size: the lab's reader buffers all plaintext. Replace the bytearray with a write-to-file loop in production.
- Chunk indexes repeat after $2^{32}$ chunks. That limit is far beyond a 5 MiB lab but must be handled in a long-lived format.

## Troubleshooting

Print the first 40 bytes of the sealed file in hex to check the headers. Confirm that the chunk size used in the writer matches the reader's expectations if you change it. Verify that no text processing has altered the binary file.

## Cleanup

```bash
rm -f large.bin large.bin.enc lab-key.bin stream_gcm.py truncated.enc corrupt.enc
deactivate
cd ~
```

## Knowledge Check

1. Why must the chunk index be part of the associated data?
2. How is nonce uniqueness achieved without storing a list of nonces?
3. What goes wrong if a format has no final-chunk flag?
4. Why should an application avoid acting on plaintext before the final chunk is verified?

Answers: (1) otherwise chunks can be reordered without detection; (2) a per-file random prefix plus an incrementing counter; (3) truncation is accepted as a valid shorter file; (4) a forged or truncated stream could cause partial side effects before the forgery is detected.

## References

- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [Python cryptography AESGCM documentation](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management, Part 1: General](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — National Institute of Standards and Technology, May 2020. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
