---
title: "Hashing Collected Files"
aliases:
  - Hashing Collected Files
  - File Hashes in OSINT
tags:
  - osint
  - reporting
  - evidence
  - cryptography
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Hashing Collected Files

> [!info]+ Key idea
>
> A cryptographic hash turns a file into a short fixed value. Record that value when you collect a file and compare it later to prove the file has not changed. A hash proves integrity, not truth.

This note explains how hashing supports open-source evidence handling. It builds on [[Evidence-Records]] and connects to [[Screenshots-OSINT]]. Chain of custody practice is described with path text `09-Digital-Forensics/`. Examples use locally created synthetic files and no network access.

Hashing is one of the cheapest quality controls in OSINT. A few lines of code produce a value that makes silent edits visible.

## Fundamentals

### What a hash is

A hash is a short fixed-length value computed from data. The same data always gives the same value. A change to any part of the data gives a different value. A hash function is deterministic, which means repeatable.

A useful hash function also has two practical properties. It is hard to find a different input that gives the same value, and it is hard to work backwards from the value to the input. These are called collision resistance and preimage resistance. SHA-256 is a widely used choice and is available in most systems.

### Why OSINT needs hashes

An evidence file can change by accident. A text editor may add a newline. A sync service may recompress an image. A colleague may open and resave a document. Without a recorded hash, nobody can tell.

With a recorded hash, a reviewer computes the value again and compares. A match supports the claim that the file is unchanged. A mismatch is a warning that must be investigated. See [[Evidence-Records]].

### What a hash does not prove

A hash proves integrity of the copy you hold. It does not prove that the original source was honest. It does not prove that the file was captured at the time you claim. It does not prove who created the content. Those needs are met by source records, timestamps, and chain of custody, not by the hash alone.

A common beginner error is to write "verified by hash" as if the hash proved the claim. Write "file unchanged since collection" instead. The second statement is precise.

### A small example

You save a public response to a text file. You compute its SHA-256 value and write it into the evidence record. A week later you recompute the value. It matches, so the file has not changed. The claim in the report still depends on the source record and the corroboration, not on the match.

## Technical Internals

### How SHA-256 works at a high level

SHA-256 processes data in fixed blocks. It starts with an internal state and mixes each block into that state through a series of rounds. The result is a 256-bit value, usually printed as 64 hexadecimal characters. The details of the rounds are not needed for OSINT reporting, but two facts matter.

First, the function is one-way in practice. You cannot reconstruct the file from the value. Second, a small change in the input produces a completely different value. This is called the avalanche effect.

### File hashing versus text hashing

Hashing a file means hashing its raw bytes. Hashing text means hashing a string. If you read a text file and hash the string, line ending conversion can change the bytes and therefore the value. Always hash the original bytes when the file is the evidence.

If you need a stable value for a structured record, serialise it in a stable way first. Sorting keys and using a fixed encoding makes the bytes predictable. See [[Source-Documentation-Reporting]] for an example record.

### Encoding and hex output

A hash is binary data. Reports use hexadecimal text because it is readable. Hex uses 16 symbols, so each byte becomes two characters. A SHA-256 value is 64 hex characters. Record the algorithm name beside the value, so a reader knows how to reproduce it.

### Digest manifests

A manifest is a list of file names and digests, often stored as CSV or JSON. It lets you verify a whole folder in one pass. Keep the manifest beside the evidence files and hash the manifest itself if you want to detect changes to the list. See [[Evidence-Records]] for the register that points to the manifest.

### The hashing flow

```mermaid
flowchart TD
  A["Collect file"] --> B["Keep original read-only"]
  B --> C["Read raw bytes"]
  C --> D["Compute SHA-256"]
  D --> E["Write digest into evidence record"]
  E --> F["Store file and manifest"]
  F --> G["Recompute at review time"]
  G --> H{"Match"}
  H -->|Yes| I["Integrity supported"]
  H -->|No| J["Investigate and note incident"]
```

The last branch matters. A mismatch is not something to fix quietly. Investigate it and write a note. Silently replacing the digest destroys the evidence of a change.

## Verification and Analysis

### Verifying a file

To verify a file, compute the digest again and compare it to the recorded value. Use the same algorithm. A match supports integrity. A mismatch means one of three things: the file changed, the recorded value was wrong, or the wrong file was selected. Investigate all three.

Record the result of verification with a UTC time. This creates a small history of integrity checks. If a file later changes, you can see when it was last intact.

### Choosing an algorithm

Use SHA-256 unless a specific system requires another algorithm. MD5 and SHA-1 are older and have known collision weaknesses. They are still seen in legacy systems, but they should not be the first choice for new evidence records. If you inherit a record with an old algorithm, keep the old value and add a SHA-256 value rather than deleting it.

### Hashes in corroboration

A hash can show that two files are identical. If two people saved the same page and their digests match, they hold the same bytes. That is useful for chain of custody. It is not corroboration of the claim, because identical copies share one origin. See [[Corroboration-Reporting]].

A hash can also show that two files differ. That may mean the pages changed, or that the captures used different tools. Record the reason when you know it.

### Classifying hash statements

"These two files have the same SHA-256 value" is an observed fact. "The file has not changed since collection" is a corroborated conclusion from two hash computations. "The source is trustworthy" is not supported by a hash at all. "The file was not edited by anyone" is an unverified assumption unless you controlled access. Keep these apart in the report. See [[Findings-Writing]] and [[Analytical-Assessments]].

## Practical Implementation

### Hash one file

Objective: compute a SHA-256 value for a local file.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from pathlib import Path
import hashlib

path = Path.home() / "osint-lab" / "evidence" / "sample.txt"
path.parent.mkdir(parents=True, exist_ok=True)
path.write_text("synthetic evidence content\n", encoding="utf-8")

h = hashlib.sha256()
with path.open("rb") as handle:
    for chunk in iter(lambda: handle.read(65536), b""):
        h.update(chunk)
print(path.name, h.hexdigest())
```

Key functions: `hashlib.sha256` creates a hash object, `update` feeds bytes into it, and `hexdigest` returns the hex text. The file is opened in binary mode so no encoding conversion happens. The chunk loop handles large files without loading them all into memory.

Input: a synthetic local file created by the example. Output: a file name and a 64-character digest. Code validation for this example is NOT_TESTED in this environment. Do not copy the printed value into a report, because the value depends on the exact bytes on your machine.

Common errors: opening the file in text mode, which can change line endings, and hashing a path string instead of file contents. Limit: this code does not check who created the file.

### Build a manifest for a folder

```python
import csv
from io import StringIO

folder = Path.home() / "osint-lab" / "evidence" / "theharvester"
rows = []
for file_path in sorted(folder.glob("*.json")):
    h = hashlib.sha256(file_path.read_bytes()).hexdigest()
    rows.append([file_path.name, h])

buffer = StringIO()
writer = csv.writer(buffer)
writer.writerow(["file_name", "sha256"])
writer.writerows(rows)
print(buffer.getvalue())
```

`glob` selects JSON files, `sorted` makes the order stable, and `read_bytes` keeps the bytes exact. This version reads whole files, so use it only for small files. For large files, use the chunk loop from the first example.

### Verify a manifest later

```python
expected = dict(rows)
for file_path in sorted(folder.glob("*.json")):
    current = hashlib.sha256(file_path.read_bytes()).hexdigest()
    status = "OK" if expected.get(file_path.name) == current else "MISMATCH"
    print(status, file_path.name)
```

A MISMATCH should be recorded as an incident note. Do not overwrite the manifest to make the mismatch disappear.

### Command-line equivalents

For a quick check outside Python, use a system tool.

```bash
sha256sum evidence/sample.txt
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\evidence\sample.txt
```

Both print a digest. Record the tool name and version in the evidence note when you rely on a command-line result. Label any example output as illustrative if you show it in a report.

## Advanced Practice

### HMAC and keyed hashing

An HMAC, or keyed-hash message authentication code, uses a secret key together with a hash. It proves both integrity and that someone holding the key produced the value. This is stronger than a plain hash when evidence moves between people. The key must be protected and kept separate from the research account. See path text `09-Digital-Forensics/` for forensic-grade handling and `04-Cryptography/` for the underlying ideas, using path text rather than wiki links.

### Digital signatures

A digital signature combines a hash with public-key cryptography. It proves who signed a manifest and that the manifest has not changed. It does not prove that the underlying collected content was true. Use signatures when a report must be transferred across organisations and the recipient needs to verify origin.

### Merkle trees

A Merkle tree combines many digests into one root value. Changing any file changes the root. This is useful for large evidence sets where you want a single value to publish. The idea is mostly used in larger systems, but it is worth knowing when you see it in tool documentation.

### Automation limits

Automated hashing is reliable, but automation around it can fail. A script may hash a derived copy by mistake. A sync tool may change file names. A manifest may be written before a file finishes saving. Verify that the file count matches the folder and record the time of hashing. See [[Evidence-Records]].

### Operational security and privacy

Evidence files may contain personal data. Hashes do not hide that data, and a hash of a small file can sometimes be guessed if the content is predictable. Store files with restricted access and delete on schedule. Do not publish hashes of files that contain private information. See [[Metadata-Leakage-OSINT]] and [[Data-Retention-OSINT]].

### Enterprise self-audit

An organisation can hash its own public artefacts on a schedule. A changed digest shows that a file was modified. This is a simple monitoring practice. Keep the manifest under the retention rule and restrict who can change it. See [[Investigator-OPSEC]].

### A worked integrity check for a small evidence set

A concrete check shows where hashes help and where they do not. The lab folder contains three files. The first is a saved DNS response in text form. The second is a screenshot in PNG form. The third is a JSON export from a tool. The analyst hashes all three at collection time and writes the values into the evidence register along with the file names, sizes, and UTC times.

A week later the analyst prepares the report. They recompute the digests. The DNS response matches. The screenshot matches. The JSON export does not match. The analyst stops and investigates instead of updating the record. The file was resaved by an editor that changed a trailing newline. The content meaning is the same, but the bytes differ. The analyst restores the original from the restricted archive, verifies the digest, and writes an incident note. See [[Evidence-Records]].

The incident note matters. It records that a file changed after collection, what caused the change, and how it was restored. A reviewer can see that the report used the original bytes. Without the note, a mismatch would either be hidden or would cast doubt on the whole evidence set. See [[Limitations-Reporting]].

The analyst then checks the report file itself. They hash the saved markdown and record the value with the version number. When the report is regenerated from the register, the digest changes. The log shows two versions and the reason for the change. That history is useful because a reviewer may have read version one. See [[Report-Writing]].

A second worked case involves two people. One collects a page and saves a PDF. Another collects the same page and saves a PDF with a different tool. The digests differ. The analyst does not treat the difference as a conflict between sources. It is a difference in derived files from the same origin. They keep both files, label them with the tool used, and cite the underlying page as the source. See [[Screenshots-OSINT]] and [[Source-Documentation-Reporting]].

A third case involves a manifest. The folder grows to twenty files. The analyst writes a CSV manifest with file names and digests, then hashes the manifest itself. A later check recomputes everything and compares. A mismatch in the manifest hash means the list changed, which could hide a swapped file. The analyst keeps the old manifest as a revision instead of overwriting it. See [[Investigation-Planning-Reporting]].

These cases lead to a rule. A hash answers the question "are these bytes the same as before?" It does not answer "is this content correct?" or "who wrote it?" or "when was it captured?" Those questions need source records, timestamps, and access control. Keep the questions separate in the report. A sentence such as "integrity verified by SHA-256, source reliability moderate" shows the distinction clearly. See [[Source-Reliability-Reporting]].

### Choosing what to hash

Hash everything that a finding depends on. Hash the original file, not only the parsed table. Hash the export before you edit it. Hash the final report. Do not hash a derived copy and label it as the original. If a file is too large for a quick check, read it in chunks, which keeps memory use low. Record the algorithm beside every value so a future reader can reproduce the computation. If you inherit an older MD5 value, keep it and add a SHA-256 value next to it rather than deleting the old one. The Python hashlib documentation is listed in the references.

### Final review of digests

Before publication, recompute every digest that a finding depends on. A match supports integrity. A mismatch is an incident note with a cause and a resolution. Do not replace a recorded value silently. Keep the old value and add the new one with a dated note. See [[Evidence-Records]].

Then check that the right files were hashed. The original should be hashed, not only the parsed table. The export should be hashed before editing. The final report should be hashed after saving. The algorithm name should appear beside every value. An inherited old value should be kept and supplemented, not deleted.

Finally, state the limit in the report. A hash proves that bytes have not changed. It does not prove that the source was honest, that the file was captured when claimed, or who created it. Those needs are met by source records, timestamps, and access control. See [[Source-Reliability-Reporting]] and [[Report-Writing]].

## Common Mistakes

- Hashing a derived copy instead of the original.
- Opening a file in text mode before hashing it.
- Saying a hash proves a source is truthful.
- Silently replacing a digest after a mismatch.
- Forgetting to record the algorithm name.
- Using an old algorithm such as MD5 for new records.
- Publishing digests of files that contain personal data.

## Key Takeaways

1. A hash proves that a file has not changed, not that its content is true.
2. Use SHA-256 and record the algorithm beside the value.
3. Hash raw bytes, not a text-converted string.
4. Keep a manifest and verify it on a schedule.
5. Investigate a mismatch and record an incident note instead of updating the digest quietly.

## References

- [FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/publications/detail/fips/180/4/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — csv](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [GitHub documentation — Git hashing internals](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) — Git project. Accessed 2026-11-27.
