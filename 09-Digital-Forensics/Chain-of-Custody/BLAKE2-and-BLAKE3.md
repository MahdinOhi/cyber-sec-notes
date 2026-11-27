---
title: BLAKE2 and BLAKE3
aliases:
  - BLAKE2b and BLAKE2s
  - BLAKE3 Hashing
  - Modern Hash Algorithms for Evidence Integrity
tags:
  - digital-forensics
  - chain-of-custody
  - hashing
  - cryptography
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Integrity
difficulty: intermediate
---

# BLAKE2 and BLAKE3

> [!info]+ Key idea
>
> BLAKE2 and BLAKE3 are modern cryptographic hash functions (functions that map data to a fixed-length fingerprint). They give an examiner fast, strong integrity values for evidence, but a matching hash still proves only that bits match, not that the evidence is authentic or was collected correctly.

> [!warning]+ Evidence integrity rule
>
> Preserve original evidence. Compute hashes on a verified working copy or on the source through a read-only path. Record the algorithm name with every value. A hash without a named algorithm cannot be interpreted. See [[Cryptographic-Hashing]] for the general model and [[Hash-Verification]] for the comparison workflow.

---

## 1. Fundamentals: why newer hash designs matter

A cryptographic hash function takes data of any size and produces a fixed-size value called a digest. The same input always gives the same digest. A one-bit change in the input changes about half of the output bits. This behaviour is called the avalanche effect. In forensics the digest is written into a custody record as an integrity baseline. Months later the examiner recomputes it. A match supports that the bytes did not change between the two computations.

The algorithms most examiners meet first are MD5 and SHA-1. Both are now broken for collision resistance. A collision is two different inputs that produce the same digest. MD5 collisions have been demonstrated in practice, and SHA-1 collisions have been demonstrated by research teams. The older hash functions remain in old case files, so an examiner must still read them. New work should not rely on them. SHA-2 (the family that includes SHA-256 and SHA-512) remains sound. SHA-3 is a different design selected by a public competition.

BLAKE2 and BLAKE3 entered this space as faster, modern alternatives. They are not required by every laboratory policy. A laboratory may mandate SHA-256 for court work. The value of knowing BLAKE2 and BLAKE3 is threefold. First, tools already use them, so an examiner will see them in manifests. Second, they are useful for very large evidence sets where speed matters. Third, they offer useful options such as keyed mode and tree hashing that SHA-2 does not offer in a single standard interface.

The lineage is worth understanding. BLAKE was a finalist in the SHA-3 competition. It was not selected, but its design was strong. BLAKE2 improved BLAKE for speed and real-world use. BLAKE3 improves BLAKE2 again with a tree structure and parallel processing. The compression function (the core mixing step) in both BLAKE2 and BLAKE3 is derived from the ChaCha stream cipher. ChaCha is fast in software because it uses simple integer additions, rotations, and exclusive OR operations. These operations are available on almost every processor. That is why these hashes are fast without special hardware.

### 1.1 The two flavours of BLAKE2

BLAKE2 comes in two main versions defined in RFC 7693.

- BLAKE2b is optimised for 64-bit platforms. It produces a digest of any size from 1 to 64 bytes. The default is 64 bytes.
- BLAKE2s is optimised for 8-bit to 32-bit platforms. It produces a digest of any size from 1 to 32 bytes. The default is 32 bytes.

The letter b means "bytes" in the sense of a 64-bit word size. The letter s means "small". Both are cryptographic hashes. Neither is a password hash. A password hash should be slow and memory hard, such as Argon2.

BLAKE2X is an extendable-output variant built on BLAKE2. It produces longer output for applications that need arbitrary-length values. It is less common in forensic manifests than BLAKE2b.

### 1.2 BLAKE3 in one paragraph

BLAKE3 was released in 2020 by the BLAKE3 team. It is one algorithm, not a family of variants. Its default output is 256 bits, or 32 bytes, but it can produce arbitrary-length output. It is a hash, a pseudorandom function (PRF), a message authentication code (MAC), a key derivation function (KDF), and an extendable output function (XOF) in one design. It resists length extension, a weakness of SHA-2 designs such as SHA-256 when used naively. It is fast on large inputs because it is a Merkle tree (a tree of hashes) internally and can use several CPU threads and SIMD lanes at once.

### 1.3 Terminology used in this note

| Term | Meaning |
|---|---|
| Digest | The fixed-size output of a hash function |
| Preimage resistance | Given a digest, it is impractical to find an input that produces it |
| Second preimage resistance | Given one input, it is impractical to find a different input with the same digest |
| Collision resistance | It is impractical to find any two different inputs with the same digest |
| Length extension | An attack where an attacker extends a message and computes the new digest without knowing the original message |
| Keyed hashing | Hashing with a secret key so the output also acts as a message authentication code |
| Tree hashing | Hashing blocks independently and combining them, so parts can be verified separately |
| XOF | Extendable output function, a hash that can emit any number of bytes |

### 1.4 A simple forensic example

An examiner receives a 40 GB forensic image. The laboratory policy asks for SHA-256. The examiner also records BLAKE3 because the case involves many similar images and fast comparison helps. BLAKE3 finishes in a fraction of the time of SHA-256 on that machine. Later the examiner recomputes both values on the stored image. Both match the record. The conclusion is limited: the stored image is byte-identical to the image measured at collection. No statement is made about whether the correct disk was imaged.

---

## 2. Technical internals: how these hashes work

### 2.1 BLAKE2 internal structure

BLAKE2 uses an iterated design. The message is split into blocks. Each block is mixed with an internal state using a compression function derived from ChaCha. The state for BLAKE2b is eight 64-bit words. The state for BLAKE2s is eight 32-bit words. After the last block, part of the state is read out as the digest.

BLAKE2 supports four options that matter to a careful examiner.

- Keyed mode. A secret key up to 64 bytes for BLAKE2b and up to 32 bytes for BLAKE2s produces a digest that doubles as a message authentication code. This can replace HMAC in some protocols. It is not used for ordinary evidence baselines because a shared secret complicates independent verification.
- Salt. A value up to 16 bytes for BLAKE2b and up to 8 bytes for BLAKE2s introduces randomisation at initialisation. A salt is useful in digital signature schemes. It is not a password salt.
- Personalisation. A string up to 16 bytes for BLAKE2b and up to 8 bytes for BLAKE2s separates uses of the same hash in one system. Two different personalisation strings give different digests for the same input. This prevents a digest computed for one purpose from being reused in another.
- Tree parameters. The parameters fanout, depth, leaf size, node offset, node depth, inner size, and last node describe a tree of hash nodes. Sequential mode uses the defaults. Tree mode lets a program hash parts in parallel and verify a part without the whole file.

These parameters are defined in RFC 7693 and exposed in Python's `hashlib` module. A manifest that uses non-default parameters must record them. A BLAKE2b digest with a personalisation string will not match a plain BLAKE2b digest of the same data.

### 2.2 BLAKE3 internal structure

BLAKE3 is a Merkle tree. The input is split into chunks of 1024 bytes. Sixteen chunks form a block of 16 KiB. Each chunk is hashed into a chaining value of eight 32-bit words. Parent nodes combine the chaining values of their children. The root of the tree is the digest. Because the tree is balanced and each node is independent, a program can hash many chunks at the same time. SIMD instructions let one CPU core process several lanes in parallel. Multiple threads let several cores work at once.

BLAKE3 uses a compression function based on BLAKE2s with seven rounds. The tree design also gives two useful properties. Verified streaming means a receiver can verify a chunk as it arrives without waiting for the whole file. Incremental updates mean a new hash can be computed after a change at one point without rehashing everything.

BLAKE3 has three modes.

- `hash` is the ordinary unkeyed mode.
- `keyed_hash` takes a 32-byte key and acts as a MAC.
- `derive_key` takes a context string and key material and produces subkeys. The context string should be globally unique and fixed in the program. It should not be a password. BLAKE3 is deliberately fast, so it is not a password hashing function; use Argon2 for passwords.

The XOF mode allows output of arbitrary length. The Python package exposes this as `digest(length)` and `hexdigest(length)`. The first 32 bytes of an extended output equal the ordinary hash. This property makes XOF useful for generating many values from one digest.

### 2.3 The hashing workflow

The diagram shows the path from evidence bytes to a recorded baseline and a later comparison. The same path works for BLAKE2 and BLAKE3.

```mermaid
flowchart TD
  A["Read evidence bytes in chunks"] --> B["Update hash object with each chunk"]
  B --> C["Apply algorithm options"]
  C --> D["Produce fixed-length digest"]
  D --> E["Encode digest as hexadecimal"]
  E --> F["Record algorithm, options, and value"]
  F --> G["Compare with later recomputation"]
  G --> H{"Values match"}
  H -->|No| I["Investigate mismatch and document"]
  H -->|Yes| J["Record integrity supported"]
```

The important stage is recording the algorithm and its options. A BLAKE2b value with a personalisation string is not comparable to a plain BLAKE2b value. A BLAKE3 XOF of 64 bytes is not the same value as a 32-byte BLAKE3 hash, although its first 32 bytes match. Every stage must be written into the record.

### 2.4 Comparison with older algorithms

| Algorithm | Output size | Standard | Collision status | Speed profile |
|---|---|---|---|---|
| MD5 | 128 bits | RFC 1321 | Broken, practical collisions known | Fast but obsolete |
| SHA-1 | 160 bits | FIPS 180-4 | Broken, collisions demonstrated | Slow by modern standards |
| SHA-256 | 256 bits | FIPS 180-4 | Sound | Moderate, fast with SHA-NI hardware |
| SHA-512 | 512 bits | FIPS 180-4 | Sound | Fast on 64-bit systems |
| BLAKE2b | 1 to 64 bytes, default 64 | RFC 7693 | Sound | Faster than SHA-2 in software |
| BLAKE2s | 1 to 32 bytes, default 32 | RFC 7693 | Sound | Fast on small platforms |
| BLAKE3 | 32 bytes default, arbitrary with XOF | C2SP specification | Sound, length-extension resistant | Very fast, parallel |

An examiner should not treat the speed numbers in a table as a substitute for measurement. Speed depends on the CPU, the Python build, the storage device, and the input size. Record tool versions and hardware when speed matters to a workflow.

---

## 3. Forensic analysis: what these hashes support

### 3.1 Observation

An examiner computes BLAKE2b-512 and BLAKE3 values for a working copy at the start of an examination. At the end the examiner recomputes both values. The observed facts are the two pairs of hexadecimal strings and the time of each computation. The observation also includes the tool names and versions used.

### 3.2 Interpretation

If all values match, the supported conclusion is that the working copy was byte-identical at the two measurement points. The stronger the hash and the longer the digest, the less likely an accidental or deliberate collision. BLAKE2b at 512 bits and BLAKE3 at 256 bits give ample collision resistance for evidence work. A 256-bit output means a brute-force collision search needs about 2 to the power of 128 operations on average. That is beyond any realistic attacker.

If values differ, the supported conclusion is that the bytes differ, or that an error occurred. The examiner must not jump to "evidence was altered". The difference may be a typo in the record, a different algorithm, a different personalisation string, or the wrong file.

### 3.3 Alternative explanations for a mismatch

- The recorded value was copied by hand and one character is wrong.
- The recomputation used a different digest size. BLAKE2 digests of different sizes are different values, and shorter digests are not prefixes of longer ones.
- The recomputation used BLAKE2s where BLAKE2b was recorded.
- A personalisation string or key was used at collection but not at verification.
- The wrong file was opened, or the path pointed to a symlink or a stale copy.
- The file genuinely changed through a write, a sync, or a tool that opened it read-write.

### 3.4 Unsupported conclusions

A matching hash does not prove authenticity. A perfect BLAKE3 hash of the wrong drive is still a hash of the wrong drive. It does not prove that the acquisition captured every readable sector. It does not prove that the collector used a write blocker. It does not prove that file timestamps are accurate. Those claims need separate records and separate evidence.

A hash also does not prove that two files with the same digest have the same meaning. Two different documents can collide in theory, though the chance is negligible with strong hashes. The practical risk in forensics is not collision. It is mislabelling, transcription error, and using the wrong algorithm.

### 3.5 Legacy compatibility

Old case files often contain MD5 and SHA-1 values. An examiner may recompute them to check integrity against the old record. That is acceptable if the record is treated as historical. The examiner should also compute a modern hash and record both. The modern value becomes the baseline for future checks. The old value is kept only for comparison with the old record. Never replace an old value in a record; add the new value beside it with a note.

Some laws and laboratory policies still name MD5 or SHA-1. The examiner follows the policy while noting the weakness. Using two algorithms is a common compromise: one for policy compliance and one for strength.

### 3.6 When to use each algorithm

- Use the algorithm required by local policy for court exhibits. This is often SHA-256.
- Use BLAKE2b when a tool already supports it and speed in software matters. It is a sound replacement for SHA-512 on 64-bit systems.
- Use BLAKE2s on small systems or where a 32-byte digest is enough.
- Use BLAKE3 for very large data sets, parallel hashing, verified streaming, or when a single function must also provide a MAC or KDF.
- Use keyed mode only when independent verification is not needed, because verification then needs the same secret.
- Avoid MD5 and SHA-1 for new baselines. Recompute them only to check old records.
- Use Argon2, not BLAKE3, for password storage.

---

## 4. Practical implementation: Python and command-line examples

The examples below are labelled `NOT_TESTED` because the code was not executed in this writing environment. Output shown is illustrative. Run all commands on a working copy in an authorised laboratory. Do not write derived output into the evidence directory.

### 4.1 Python standard library: BLAKE2b and BLAKE2s

Objective: compute BLAKE2b and BLAKE2s digests of a file without loading the whole file into memory.

Dependencies: Python 3.6 or newer. The `hashlib` module is part of the standard library. No installation is needed. FIPS-restricted builds may block some algorithms; check `hashlib.algorithms_available` first.

Code labelled `NOT_TESTED`:

```python
import hashlib
from pathlib import Path

CHUNK_SIZE = 1024 * 1024

def hash_file(path, constructor, **options):
    digest = constructor(digest_size=options.pop("digest_size", None), **options)
    with Path(path).open("rb") as handle:
        for chunk in iter(lambda: handle.read(CHUNK_SIZE), b""):
            digest.update(chunk)
    return digest.hexdigest()

image = "working-copy.img"

print("blake2b-512:", hash_file(image, hashlib.blake2b, digest_size=64))
print("blake2b-256:", hash_file(image, hashlib.blake2b, digest_size=32))
print("blake2s-256:", hash_file(image, hashlib.blake2s, digest_size=32))
```

Structure and key functions. `hash_file` opens the file in binary read mode. `iter(lambda: handle.read(CHUNK_SIZE), b"")` reads one megabyte at a time until the file ends. `digest.update` keeps the internal state between chunks. The final `hexdigest` produces lowercase hexadecimal text. The `digest_size` argument sets the output length in bytes. Passing 64 to BLAKE2b and 32 to BLAKE2s asks for the default output sizes explicitly, which is good practice in a record.

Expected output (illustrative): three lines, each with an algorithm label and a long hexadecimal string. A BLAKE2b-512 value has 128 hexadecimal characters. A 256-bit value has 64 characters.

Errors and limits. A `ValueError` means an unsupported option or a blocked algorithm. A `FileNotFoundError` means the path is wrong. A `PermissionError` means the account cannot read the working copy. The code does not verify the hash against a record; it only computes it. Verification needs a separate comparison step.

Evidence-integrity implication. Reading in chunks avoids memory exhaustion on large images. Opening read-only avoids writes. The derived digest is analytical output, not original evidence.

### 4.2 Keyed hashing and personalisation

Objective: show how a key and a personalisation string change a BLAKE2 digest.

Code labelled `NOT_TESTED`:

```python
import hashlib
from hmac import compare_digest

SECRET = b"laboratory-demo-key"
COOKIE = b"user=alice"

def sign(data):
    h = hashlib.blake2b(digest_size=16, key=SECRET, person=b"CoC-demo-v1")
    h.update(data)
    return h.digest()

signature = sign(COOKIE)
print(signature.hex())
print(compare_digest(signature, sign(COOKIE)))
print(compare_digest(signature, sign(b"user=bob")))
```

Explanation. The `key` argument turns BLAKE2b into a MAC. The `person` argument separates this use from any other use of BLAKE2b in the same system. `compare_digest` compares values in constant time, which resists timing attacks. The second print is expected to be true and the third false.

Forensic relevance. Keyed hashing is useful for signing internal manifests where the verifier holds the same key. It is not suitable for public evidence records because an independent reviewer cannot recompute the value without the key. For court work, prefer an unkeyed hash plus a signed, separate record.

### 4.3 Tree mode in the standard library

Objective: hash two leaf nodes and combine them into one root, showing the tree idea.

Code labelled `NOT_TESTED`:

```python
from hashlib import blake2b

FANOUT = 2
DEPTH = 2
LEAF_SIZE = 4096
INNER_SIZE = 64
data = bytes(6000)

left = blake2b(data[:LEAF_SIZE], fanout=FANOUT, depth=DEPTH,
               leaf_size=LEAF_SIZE, inner_size=INNER_SIZE,
               node_offset=0, node_depth=0, last_node=False)
right = blake2b(data[LEAF_SIZE:], fanout=FANOUT, depth=DEPTH,
                leaf_size=LEAF_SIZE, inner_size=INNER_SIZE,
                node_offset=1, node_depth=0, last_node=True)
root = blake2b(digest_size=32, fanout=FANOUT, depth=DEPTH,
               leaf_size=LEAF_SIZE, inner_size=INNER_SIZE,
               node_offset=0, node_depth=1, last_node=True)
root.update(left.digest())
root.update(right.digest())
print(root.hexdigest())
```

Explanation. The left and right leaves cover 4096 bytes and the remaining 1904 bytes. `node_offset` numbers the leaves. `node_depth` is zero for leaves and one for the root. `last_node` marks the final node in each position. The printed value is illustrative and depends only on the all-zero input and the fixed parameters.

Limitation. This tree layout is specific to the chosen parameters. A different tool may build a different tree. Always record the parameters. Never compare a tree-mode digest with a sequential digest of the same file.

### 4.4 BLAKE3 through Python and the command line

The Python standard library does not include BLAKE3. Document the dependency explicitly in any procedure.

Installation:

```bash
python -m pip install blake3
```

Purpose: install the official Python bindings, which ship binary wheels for common platforms. If no wheel exists, a Rust toolchain may be required to build from source. Check `python -m pip show blake3` to confirm the installed version.

Code labelled `NOT_TESTED`:

```python
import blake3
from pathlib import Path

image = Path("working-copy.img")

h = blake3.Hasher()
with image.open("rb") as handle:
    for chunk in iter(lambda: handle.read(1024 * 1024), b""):
        h.update(chunk)
print("blake3-256:", h.hexdigest())
print("blake3-512-xof:", h.hexdigest(64))

key = bytes([42]) * 32
print("blake3-keyed:", blake3.keyed_hash(key, image.read_bytes()).hex())
```

Explanation. `Hasher` supports incremental updates. `hexdigest()` gives the default 32-byte value. `hexdigest(64)` uses XOF mode to emit 64 bytes; its first 64 characters equal the default digest. `keyed_hash` needs a 32-byte key. The example reads the whole file for the keyed call, which is fine for a small test file but not for a large image; use an incremental `Hasher` with `new_keyed` for large files.

Expected output (illustrative): a 64-character hex string, a 128-character hex string, and another 64-character hex string.

Command line. The official BLAKE3 project provides `b3sum`. Install it with `cargo install b3sum` if Rust is available, or download a signed release where policy allows. Run `b3sum working-copy.img` to print the default digest. Run `b3sum --keyed <keyfile> working-copy.img` for keyed mode, after checking the current help text because flags may change between versions. Record the `b3sum --version` output in the case notes.

### 4.5 Recording results in a manifest

A manifest should be machine-readable and include the algorithm and every option. A JSON manifest is convenient. Example structure (illustrative, not a captured record):

```json
{
  "evidence_id": "EVD-2026-1127-001",
  "algorithm": "BLAKE3",
  "mode": "hash",
  "output_bytes": 32,
  "value": "0000000000000000000000000000000000000000000000000000000000000000",
  "tool": "b3sum",
  "tool_version": "record-from-b3sum---version",
  "computed_utc": "2026-11-27T00:00:00Z"
}
```

The value above is a placeholder, not a real digest. Never put a placeholder into a real record. Copy values electronically from tool output where possible. If manual copying is unavoidable, have a second person check the characters.

---

## 5. Advanced: automation, correlation, and emerging practice

### 5.1 Automating dual-hash manifests

A laboratory may require SHA-256 for policy and BLAKE3 for speed. A single script can compute both in one pass over the file by updating two hash objects with each chunk. One read of a 40 GB image is faster than two reads. The script should write the manifest to a separate working directory and never into the evidence store. It should also record the script version and the interpreter version.

### 5.2 Cross-source correlation

Hashes allow an examiner to link artefacts across sources without exposing content. A BLAKE3 value computed from a memory dump can be compared with a value from a file carved from disk. A match supports that the carved file contains the same bytes as the memory region. It does not prove which came first. Correlation becomes strong only when combined with timestamps, paths, and process context.

### 5.3 Large-scale processing

For thousands of images, use a manifest database with one row per evidence object per algorithm. Index on evidence identifier and algorithm. Keep raw tool logs next to the database so a reviewer can recompute. BLAKE3's parallel mode helps when many files are hashed at once. Use job control to avoid saturating the storage device, because hashing is I/O bound on spinning disks.

### 5.4 Encrypted and cloud evidence

A hash of an encrypted container is a hash of ciphertext. It supports integrity of the container file but says nothing about the plaintext inside. Recompute after every decryption step and record each derived value as a new object. Cloud providers may present object checksums such as MD5 or CRC variants. These are transport checks, not forensic baselines. Compute an independent hash after download.

### 5.5 Anti-forensic indicators

An attacker who can write to evidence can also recompute a hash after changing a file. A matching hash then hides the change. This is why write blocking and read-only mounts matter. A mismatch between a tool's internal checksum and an independent hash can indicate tampering with the tool or the manifest. Treat such a mismatch as a hypothesis to test, not a conclusion.

### 5.6 Research and standards status

BLAKE2 is standardised in RFC 7693 and is implemented in Python's standard library. BLAKE3 is specified by the Community Cryptography Specification Project and has an official reference implementation in Rust and C. Both are stable algorithms. What changes over time is tool support and benchmark performance. Recheck the official documentation before relying on a new flag or a new binding. The BLAKE3 project explicitly states that BLAKE3 is not a password hashing algorithm; that recommendation is unlikely to change.

### 5.7 Practical decision checklist

1. Identify the algorithm required by laboratory policy.
2. Decide whether a second, faster algorithm adds value.
3. Confirm the tool version and record it.
4. Compute on a read-only path or verified working copy.
5. Record algorithm, mode, options, and output length with the value.
6. Copy values electronically where possible.
7. Recompute at the end of examination and document the comparison.
8. State clearly that the hash supports integrity only.

---

## References

- [BLAKE2 Official Website](https://www.blake2.net/) — Aumasson, Neves, Wilcox-O'Hearn, Winnerlein. Accessed 2026-11-27.
- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code](https://datatracker.ietf.org/doc/html/rfc7693.html) — Internet Engineering Task Force. Accessed 2026-11-27.
- [Python hashlib documentation, BLAKE2 section](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [BLAKE3 official repository and README](https://github.com/BLAKE3-team/BLAKE3) — BLAKE3 Team. Accessed 2026-11-27.
- [BLAKE3 specification, C2SP](https://c2sp.org/BLAKE3) — Community Cryptography Specification Project. Accessed 2026-11-27.
- [BLAKE3 paper](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf) — O'Connor, Neves, Aumasson, Wilcox-O'Hearn. Accessed 2026-11-27.
- [FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
