---
title: Cryptographic Hashing
aliases:
  - Cryptographic Hash Functions
  - SHA-256 Hashing
tags:
  - digital-forensics
  - chain-of-custody
  - hashing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Cryptographic Hashing

> [!info]+ Key idea
>
> A cryptographic hash function turns data of any size into a fixed-length number. In forensics, that number is recorded as an integrity baseline and compared later. A matching hash supports integrity, but it does not prove authenticity or correct collection.

## 1. Fundamentals: what a hash function is

A cryptographic hash function (a mathematical procedure that maps data to a fixed-size value) takes an input, called a message, and produces an output called a hash value, digest, or checksum. The same input always produces the same output. A small change to the input produces a very different output. This behaviour is called the avalanche effect.

Three properties matter in forensics. Preimage resistance means that given a hash value, it is impractical to find an input that produces it. Second preimage resistance means that given one input, it is impractical to find a different input with the same hash. Collision resistance means it is impractical to find any two different inputs with the same hash. These properties make a hash a useful fingerprint for data.

A beginner example: an examiner computes the SHA-256 hash of a text file. The result is a 64-character hexadecimal (base-16) string. Adding a single space to the file changes most characters of the hash. The examiner writes the original hash in the collection record. Months later, a reviewer recomputes the hash. A match supports that the file is unchanged.

Hashing is not encryption. Encryption transforms data so that it can be restored with a key. Hashing is one-way: there is no key to reverse the process. A hash is used for comparison, not for hiding content.

### Common algorithms

| Algorithm | Output length | Standard | Forensic use |
|---|---|---|---|
| MD5 | 128 bits | RFC 1321 | Historical; avoid for new records |
| SHA-1 | 160 bits | NIST FIPS 180-4 | Deprecated for new records |
| SHA-256 | 256 bits | NIST FIPS 180-4 | Widely used baseline |
| SHA-512 | 512 bits | NIST FIPS 180-4 | Used where longer output is required |
| SHA-3 | Variable | NIST FIPS 202 | Alternative family |

MD5 and SHA-1 appear in older case files. They should be treated as historical. New work should use SHA-256 or another algorithm required by local policy. Record the algorithm with every value; a hash without a named algorithm cannot be interpreted.

## 2. Technical internals: how hashing works

A hash function processes input in fixed-size blocks. SHA-256 (Secure Hash Algorithm with 256-bit output) pads the message so its length fits the block structure, then processes each block through a compression function. The function maintains an internal state of eight 32-bit words. After the last block, the state becomes the 256-bit digest. The design makes it impractical to work backwards from the digest to the message.

The diagram shows the flow from data to recorded baseline. Each stage is simple but the order matters.

```mermaid
flowchart TD
  A["Read file as bytes"] --> B["Pad data to block size"]
  B --> C["Process blocks through compression"]
  C --> D["Produce fixed-length digest"]
  D --> E["Encode as hexadecimal text"]
  E --> F["Record algorithm and value"]
  F --> G["Compare with later computation"]
```

The final comparison is the forensic use. Without a recorded baseline, a computed hash has nothing to compare against. Without a named algorithm, the comparison is ambiguous.

### Hexadecimal representation

A SHA-256 digest is 256 bits, or 32 bytes. Text records usually show it as 64 hexadecimal characters. Each pair of characters represents one byte. A lowercase or uppercase form is equally valid, but a comparison should use one consistent form. A missing character or a transposed pair changes the text and will fail verification.

### Chunked reading

Large forensic images may be tens of gigabytes. A program should not load the whole file into memory. Instead, it reads fixed-size chunks and updates a hash object with each chunk. The hash object keeps the internal state between chunks. The final digest is the same as if the whole file had been processed at once. This is the approach used in the Python example below.

## 3. Forensic analysis: what a hash supports

A hash comparison answers one question: are these two data sets identical at the byte level at the moment they were hashed? A match supports integrity of the bits between the two computations. A mismatch means the data differ, or that an error occurred in the process.

A matching hash does not prove authenticity. A perfect hash of the wrong drive is still a hash of the wrong drive. It does not prove correct collection. It does not prove that the acquisition captured every readable sector. It does not prove that the file timestamps are accurate. These claims need other evidence.

Alternative explanations for a mismatch should be listed. The file may have changed. The wrong file may have been hashed. The algorithm may differ between records. The recorded baseline may contain a typo. The examiner should recompute with the recorded algorithm, check the file path, and inspect the record before concluding that evidence changed.

### Worked scenario: a one-character difference

A collection record shows a SHA-256 value ending in `...9f`. The analyst's recomputation ends in `...af`. The analyst does not report altered evidence. The analyst checks the record and finds that the digit was copied by hand from a tool window and misread. The tool log contains the correct value ending in `...af`. The analyst writes a note with both values and the source used to resolve the difference.

The examiner then confirms that the tool log value matches the recomputation. The conclusion is limited: the stored image matches the tool log. The record had a transcription error. No statement is made about the item before collection.

The lesson is to avoid manual copying when possible. Save tool output to a file and copy the value electronically. Where manual copying is unavoidable, have a second person check the characters.

## 4. Practical implementation: hashing a file in Python

The example below computes the SHA-256 hash of a file using Python's standard `hashlib` module. It reads in chunks so that large images are handled safely.

Objective: compute and print a hash value suitable for a custody record.

Dependencies: Python 3. The `hashlib` module is part of the standard library. No installation is needed.

```python
import hashlib
import sys

CHUNK_SIZE = 1024 * 1024

def sha256_file(path, chunk_size=CHUNK_SIZE):
    digest = hashlib.sha256()
    with open(path, "rb") as handle:
        while True:
            chunk = handle.read(chunk_size)
            if not chunk:
                break
            digest.update(chunk)
    return digest.hexdigest()

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print(f"Usage: {sys.argv[0]} FILE")
        raise SystemExit(2)
    print("SHA-256", sha256_file(sys.argv[1]))
```

Code structure: `sha256_file` opens the file in binary mode (`rb`) so that no text conversion changes the bytes. `hashlib.sha256()` creates a hash object. The loop reads one megabyte at a time and calls `update`. An empty chunk ends the loop. `hexdigest()` returns the 64-character hexadecimal string. The main block requires exactly one argument and prints the algorithm label with the value.

Execution: save as `hash_file.py` and run `python hash_file.py EV-0001.bin`. Expected output is a line beginning `SHA-256` followed by 64 hexadecimal characters. Interpretation: record this value in the evidence record with the file name and the time.

Error handling: a missing file raises `FileNotFoundError`. A directory passed as the argument raises `IsADirectoryError`. The script does not catch these so the operator sees the failure. Limitation: the script hashes a regular file, not a live device. It does not use a write blocker. It does not prove that the file came from a stated source. Validation status: NOT_TESTED.

Evidence integrity implication: the script is read-only. Run it on the original image or on a verified copy and record which one was hashed. Never write the output into the file being hashed. Store the output separately in the case file.

## 5. Advanced practice: hashing at scale

Large cases use manifests that list every file and hash. A script walks a directory tree and writes a CSV or JSON manifest. Verification recomputes the values and compares. See [[Chain-of-Custody-Documentation]] for a complete example.

Hardware acceleration can speed up hashing on large storage. Some storage devices and file systems support integrity features that store checksums. These are useful for storage health but do not replace a forensic hash recorded in the case file. The record must name the algorithm and the value.

Digital signatures combine hashing with public-key cryptography (a method using a private key to sign and a public key to verify). A signed record can show that the record itself was not changed after signing. It does not make the underlying evidence authentic. See RFC 3161 for time stamps from a trusted source.

Encrypted evidence is hashed in its encrypted form. The reviewer can later show that the encrypted image is unchanged. Nothing can be said about the plaintext without a key. Research topics include post-quantum hash algorithms and migration plans. Follow current standards rather than older practice.

## Further depth: using hashes correctly in reports

Write the algorithm in every statement. "SHA-256 value" is clear; "hash" alone is not. Include the file name or identifier and the time of computation. A reader should know exactly what was hashed.

Describe the direction of the comparison. Say that the recomputed value matched the recorded baseline. Do not say that the baseline was derived from the recomputation. The baseline came from collection; the recomputation came later.

Use cautious language. A match "supports" integrity. It does not "prove" authenticity. Avoid absolute claims. A report that overstates a hash invites challenge.

Record failures. If a hash could not be computed because a file was unreadable, write that observation. Do not skip the file and imply complete coverage. Unreadable areas may be bad sectors, access restrictions, or encryption.

Keep the algorithm current. Older case files may use MD5. When re-verifying such a file, compute both the old and a new algorithm. Record both. The old value allows comparison with the historical record; the new value provides stronger future evidence.

## How hash functions process data

A hash function is deterministic: the same bytes always produce the same output. It is also compact: a very large input produces a short output. These two properties make hashing useful for records, but they also mean that information is lost. Many possible inputs map to the same short output in principle. The security of the function rests on making it impractical to find two inputs that collide.

SHA-256 processes data in 512-bit blocks. Before processing begins, the message is padded. A single `1` bit is appended, then enough `0` bits to bring the length to a multiple of 512 minus 64 bits. The original length is written in the final 64 bits. This padding makes the length part of the input, so two messages that differ only in length cannot produce the same internal processing path.

The compression function runs for 64 rounds. Each round uses a different constant and mixes the eight working variables with a message schedule derived from the block. After all blocks are processed, the eight variables are concatenated to form the 256-bit digest. A reader does not need to implement this to use hashing correctly. The important point is that every input bit influences the output, which is why a small edit changes the digest widely.

SHA-3 uses a different internal design called a sponge construction. It absorbs input into a state and then squeezes out the output. Because the design differs from SHA-2, it provides an alternative if a weakness is found in one family. NIST FIPS 202 defines it. Forensic practice should follow local policy on which algorithm to use, and record the choice.

## Worked case: verifying an older MD5 record

A case file from an earlier decade records an MD5 hash for a disk image. A reviewer wants to confirm that the stored image is unchanged. Modern policy requires SHA-256. The reviewer computes both values with a trusted tool.

The MD5 value matches the historical record. The SHA-256 value is computed and written as a new, additional baseline with the current date. The reviewer does not replace the old value. The report states that the historical MD5 value matched and that a SHA-256 baseline has now been added for future checks. The claim is limited: the image is unchanged since the old MD5 was recorded, as far as MD5 can support that statement.

A second reviewer asks whether the match proves that the image is authentic. The answer is no. The match supports integrity of the bits. Authenticity depends on the source records from the earlier case. Correct collection depends on the collection record from that case. Neither is supplied by a hash.

The reviewer also checks the scope of the old record. The MD5 value may have been computed over the whole image or over a single exported file. The old record says only "hash of drive". Because the scope is unclear, the reviewer writes that limitation. A future reader should not assume coverage that was never recorded.

## Review checklist for hash records

Use the following questions when you read a hash record in a case file. Each question points to a practical check.

1. Is the algorithm named? A bare string of hexadecimal characters cannot be interpreted. The algorithm determines the expected length and the meaning of the value. Record SHA-256, SHA-512, or the approved algorithm in local policy next to the value every time.
2. Is the scope stated? A hash of a whole image is different from a hash of one exported file. The record must say what was hashed. Without that statement, a later reader may assume broader coverage than the evidence supports.
3. Is the source of the baseline clear? The baseline should come from the collection or acquisition record, not from a note written later. State where it was recorded and by whom.
4. Was the value copied electronically? Manual copying introduces character errors. Save tool output to a file and copy from that file. If manual copying was unavoidable, have a second person check the characters.
5. Is the case convention consistent? Hexadecimal values may be uppercase or lowercase. Choose one form for comparisons and normalize both values to it. Strip outer whitespace but never edit characters inside the value.
6. Was the tool trusted and named? Record the tool name and version. A hash computed by an unknown script is weaker than one computed by a documented tool. The tool does not need to be commercial; it needs to be identified and understood.
7. Were large files read in chunks? A program that loads a large image into memory may fail. Chunked reading produces the same digest and handles large files safely. The Python example in this note shows the pattern.
8. Was a failure recorded? If a file could not be read, say so. Do not skip it and imply full coverage. An unreadable area may be a bad sector, an access restriction, or encryption.
9. Does the report avoid overclaiming? A match supports integrity. It does not prove authenticity or correct collection. Check that the report uses this language.
10. Is there a plan for old algorithms? Older files may use MD5 or SHA-1. Compute a modern value as an additional baseline when the file is next verified, but keep the old value for continuity.

These checks are simple, but they prevent most hash-related errors in custody records. A record that passes them allows a reviewer to rely on the number for the claim it can support.

## Review questions

1. Why must the algorithm name be recorded with every hash value?
2. What is the difference between preimage resistance and collision resistance?
3. Why does a working copy need its own hash baseline?
4. How does chunked reading help with large forensic images?
5. Write a one-sentence statement that reports a matching hash without overclaiming.

A useful answer to the last question is: "The SHA-256 value computed from the stored image matched the baseline recorded at collection." That statement supports integrity. It does not claim authenticity or correct collection.

Every hash value in a case file should be traceable to a tool, a time, and a named algorithm. A value without those fields is a number without a claim. Treat it as incomplete until the fields are supplied from the source record.

## Common misconceptions

| Misconception | Correction |
|---|---|
| Hashing is encryption | Hashing is one-way; encryption can be reversed with a key. |
| A hash proves authenticity | It compares bits; source checks establish authenticity. |
| A hash can be reversed to recover data | Preimage resistance makes that impractical. |
| Any hash algorithm is acceptable | Use the algorithm required by policy and record its name. |
| A hash covers timestamps | A hash covers bytes; timestamp meaning is separate. |

## Summary

A cryptographic hash maps data to a fixed-length value. Use SHA-256 or another approved algorithm and record the name with every value. Read large files in chunks. Compare a later value with the recorded baseline. A matching hash supports integrity after hashing. It does not prove authenticity or correct collection. Write careful statements and record every failure or limitation. A hash is a number that supports one narrow claim; custody records supply the rest of the story.

## References

- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST FIPS 202: SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-107 Rev. 1: Recommendation for Applications Using Approved Hash Algorithms](https://csrc.nist.gov/pubs/sp/800/107/r1/final) — NIST. February 2012. Accessed 2026-11-27.
- [RFC 6234: US Secure Hash Algorithms](https://www.rfc-editor.org/rfc/rfc6234) — Internet Engineering Task Force. May 2011. Accessed 2026-11-27.
- [Python documentation: hashlib — Secure hashes and message digests](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
