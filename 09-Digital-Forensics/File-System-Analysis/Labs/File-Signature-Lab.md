---
title: File Signature Lab
aliases:
  - File Signature and Magic Byte Lab
tags:
  - digital-forensics
  - file-system-analysis
  - file-signatures
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis Labs
difficulty: beginner
---

# File Signature Lab

> [!info]+ Key idea
>
> In this lab you create synthetic files with known magic bytes, identify them with several tools, and carve a file from unallocated space. You will learn that a header identifies a pattern, not necessarily the true file type or intent.

---

## Lab Title

File Signature Identification and Basic Carving on Synthetic Data


## Objective

The objective of this lab is to practice file signature on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner to intermediate. You need basic shell skills. No prior carving experience is required.

## Estimated Completion Time

Two to three hours. Add an hour if you install `binwalk` from source instead of a package.

## Learning Objectives

After completing this lab you can:

1. Create synthetic files with known magic bytes in an isolated directory.
2. Identify file types with `file`, `xxd`, and a Python signature scanner.
3. Explain the difference between an extension, a signature, and validated content.
4. Carve a synthetic file from a raw image using a signature offset.
5. Validate a carved file with a hash and a second identification tool.
6. Describe false positives and spoofed headers.
7. Separate observation, interpretation, and assumption in a finding.
8. Record dataset source, license, tool versions, and limitations.


## Prerequisites

Understanding of files, directories and metadata. Read `[[File-System-Fundamentals]]` before starting.

## Background Scenario

A training organization provides a raw image that contains several small files. One file was deleted. The names have been removed from the directory metadata in the exercise scenario, so the examiner must use content signatures to find and identify files. The data is synthetic and contains no real personal information.

You are asked to identify each file type, recover the deleted file into the output directory, and explain how confident you are in each identification.

## Evidence Description

The evidence is a small raw image containing synthetic data with known headers. The lab creates a PNG header, a PDF header, a ZIP local file header, and a plain text file. One file is then deleted from the file system so that its bytes remain in unallocated space.

Magic bytes are short byte sequences near the start of a file that many tools use to guess the file type. A PNG file begins with an eight-byte signature. A PDF file begins with `%PDF`. A ZIP local file header begins with `PK\x03\x04`. These patterns are useful but not conclusive.

The image is a synthetic teaching artifact. It is not a real case image.

## Evidence Identifiers

| Field | Example value |
|---|---|
| Case identifier | CASE-FSA-2026-006 |
| Evidence identifier | EV-FSA-2026-006-SIG |
| Image file name | signatures.img |
| Original location | `/cases/CASE-FSA-2026-006/original/` |
| Working copy location | `/cases/CASE-FSA-2026-006/working/` |
| Output location | `/cases/CASE-FSA-2026-006/output/` |
| Collector | Learner name or pseudonym |
| Collection date and time | Record local time and UTC |
| Timezone of collector | Record offset from UTC |
| Acquisition method | Locally generated synthetic image |
| Hash algorithm | SHA-256 |
| Hash value | Record after creation |
| Verification status | Record after verification |

## Authorization and Scope

Use only a disposable virtual machine and synthetic files. Do not carve from a real disk or shared storage. Do not write carved output into the original directory.

The scope is signature identification and basic carving. You are not asked to recover fragmented files, analyze compressed archives in depth, or examine malware. All files created in this lab are harmless synthetic byte patterns.

## Required Software

1. Linux virtual machine with at least 1 GB free space.
2. `file` with libmagic data.
3. `xxd` for hexadecimal viewing.
4. Python 3.9 or newer.
5. `binwalk` if available from the distribution repository.
6. `sha256sum` and a text editor.

Record tool versions. If `binwalk` is unavailable, the Python scanner and `xxd` are sufficient.

## Tool Versions

| Tool | Command to check | Example output | Your recorded version |
|---|---|---|---|
| Linux kernel | `uname -r` | 6.1.0 | Record |
| `file` | `file --version` | 5.44 | Record |
| `xxd` | `xxd -v` | 2.11 | Record |
| `binwalk` | `binwalk --version` | 2.3.3 | Record |
| Python | `python3 --version` | 3.11.2 | Record |

## Lab Architecture

```mermaid
flowchart TD
  A["Create synthetic files with known headers"] --> B["Hash each source file"]
  B --> C["Build raw image"]
  C --> D["Delete one file"]
  D --> E["Hash original and copy working image"]
  E --> F["Identify with file and xxd"]
  E --> G["Scan offsets with Python"]
  E --> H["Carve from offset"]
  H --> I["Hash carved file"]
  I --> J["Compare with source hash"]
```

The diagram shows that carved output is verified against a source hash. This turns a pattern match into a testable result.

## Dataset Source

The dataset is a synthetic set of files and a raw image created locally in this lab. The files are generated from small byte strings and short text. No third-party dataset, real personal data, or copyrighted content is used.

Public sample files may be used for extra practice if their licensing permits. Verify terms on official pages. Do not substitute public files for the synthetic ones in the core exercise.

## Dataset Licensing Information

The files and image are original synthetic data generated by the learner. No external data or copyrighted content is included. The learner controls their use. Tool licenses are separate. `file`, `xxd`, `binwalk`, and Python are open-source projects with their own terms. Verify current terms on official project pages.

## Setup Instructions

1. Create case directories and a command log.
2. Create synthetic files with known headers in a lab directory.
3. Hash each source file and record the values.
4. Build a raw image containing the files.
5. Delete one file from the image.
6. Hash the original image and create a working copy.
7. Identify file types with `file` and `xxd`.
8. Scan the image for signatures with Python.
9. Carve the deleted file into the output directory.
10. Compare the carved hash with the source hash.

Validation status for all code is `NOT_TESTED`. Output shown is illustrative and not captured.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Mount evidence images read-only with `norecovery` where the tool supports it.

## Evidence Preservation Instructions

Treat the original image as evidence after creation. Do not modify it. Work only on the verified working copy. Write carved files into the output directory, never into the original directory.

Record the hash of each source file before deletion. Without a source hash you cannot verify that a carved file matches the original bytes.

## Step-by-Step Procedure

1. Record case identifiers and tool versions.
2. Create synthetic files with known magic bytes.
3. Hash each source file.
4. Build the raw image and delete one file.
5. Hash the original image and create a working copy.
6. Use `file` on each source file and record the description.
7. Use `xxd` to view the first 16 bytes of each file.
8. Scan the working image for known signatures with Python.
9. Carve bytes from the matched offset to a chosen length.
10. Hash the carved file and compare with the source hash.
11. Write a finding with observation, interpretation, and assumption columns.

## Commands and Code

Create synthetic files.

```bash
mkdir -p /cases/CASE-FSA-2026-006/{original,working,output,sources}
cd /cases/CASE-FSA-2026-006/sources
printf '\x89PNG\r\n\x1a\nSYNTHETIC-PNG-DATA' > sample.png
printf '%%PDF-1.7\nSYNTHETIC-PDF-DATA' > sample.pdf
printf 'PK\x03\x04SYNTHETIC-ZIP-DATA' > sample.zip
printf 'this is a synthetic plain text file\n' > sample.txt
sha256sum sample.png sample.pdf sample.zip sample.txt > /cases/CASE-FSA-2026-006/output/source_hashes.txt
```

Purpose: create harmless synthetic byte patterns with recognizable headers. `printf` writes the bytes. `sha256sum` records source hashes.

Privileges: normal user. Expected output is a hash list. Errors include shell interpretation of backslashes; use single quotes as shown.

Build the image and delete one file.

```bash
cd /cases/CASE-FSA-2026-006/sources
dd if=/dev/zero of=/cases/CASE-FSA-2026-006/original/signatures.img bs=1M count=8 status=none
dd if=sample.png of=/cases/CASE-FSA-2026-006/original/signatures.img bs=1 seek=4096 conv=notrunc status=none
dd if=sample.pdf of=/cases/CASE-FSA-2026-006/original/signatures.img bs=1 seek=8192 conv=notrunc status=none
dd if=sample.txt of=/cases/CASE-FSA-2026-006/original/signatures.img bs=1 seek=12288 conv=notrunc status=none
rm sample.txt
cd /cases/CASE-FSA-2026-006/original
sha256sum signatures.img | tee /cases/CASE-FSA-2026-006/output/original.sha256
cp signatures.img /cases/CASE-FSA-2026-006/working/signatures_working.img
```

Purpose: place files at fixed byte offsets in a raw image, then delete the source text file. `conv=notrunc` prevents truncation. `seek` sets the byte offset. Expected output is a hash. The deleted text bytes remain at offset 12288.

Identify signatures.

```bash
file /cases/CASE-FSA-2026-006/sources/sample.png /cases/CASE-FSA-2026-006/sources/sample.pdf
xxd -l 16 /cases/CASE-FSA-2026-006/sources/sample.png
xxd -l 16 /cases/CASE-FSA-2026-006/sources/sample.pdf
```

Expected illustrative output shows `PNG image data` and `PDF document`. `xxd` shows the first 16 bytes in hexadecimal. Interpretation: `file` uses libmagic rules. It reports a pattern match, not proof of a valid image.

Python signature scanner and carve.

```python
# Objective: find signature offsets and carve one synthetic file
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import hashlib
from pathlib import Path

BASE = Path("/cases/CASE-FSA-2026-006")
image = (BASE / "working/signatures_working.img").read_bytes()
signatures = {
    b"\x89PNG\r\n\x1a\n": "PNG",
    b"%PDF-": "PDF",
    b"PK\x03\x04": "ZIP",
}

for magic, label in signatures.items():
    positions = []
    start = 0
    while True:
        pos = image.find(magic, start)
        if pos == -1:
            break
        positions.append(pos)
        start = pos + 1
    print(label, "offsets", positions)

start = image.find(b"this is a synthetic plain text file")
if start != -1:
    carved = image[start:start + 36]
    output = BASE / "output/carved_text.bin"
    output.write_bytes(carved)
    print("carved_offset", start, "sha256", hashlib.sha256(carved).hexdigest())
```

The script searches for known magic values and records offsets. It then finds the text pattern, carves 36 bytes, writes the result to the output directory, and prints a hash. Interpretation: compare the carved hash with the source hash recorded earlier. An exact match supports the conclusion that the carved bytes are identical to the source.

Error handling is minimal. A production carver should determine file length from structure rather than a fixed number. Evidence integrity: the script writes only to the output directory.

## Expected Output

The following values are illustrative and were not captured from a real run.

```text
PNG offsets [4096]
PDF offsets [8192]
ZIP offsets []
carved_offset 12288 sha256 <value matching source_hashes.txt>
```

`file` reports `PNG image data` for `sample.png` and `PDF document` for `sample.pdf`. `xxd` shows `89 50 4e 47 0d 0a 1a 0a` for the PNG header and `25 50 44 46` for the PDF header.

## Technical Explanation

Magic bytes are short patterns near the start of a file. Tools such as `file` compare bytes with a rule set and report a likely type. This is a pattern match. It does not validate the internal structure of the file and does not prove that the file is safe or genuine.

Carving uses a signature to find a starting offset, then copies bytes until an end condition. In this lab the end condition is a fixed length chosen to match the synthetic source. Real carving is harder. Many formats have internal length fields, and fragmentation can split a file across non-contiguous areas.

A hash comparison is the validation step. If the carved hash equals the source hash, the bytes are identical. If not, the carve is incomplete or the source changed. A hash does not prove who created the file.

### Extended Notes on Signature Work

A signature is a pattern, not a proof. The PNG signature is eight bytes. The PDF signature is four bytes. The ZIP local header signature is four bytes. A four-byte pattern has a real chance of appearing by accident in a large image. The examiner should treat a single short match as a lead and look for structure after it. A PNG file should contain chunk length fields and a chunk type. A PDF file should contain objects and an end marker. A ZIP file should contain a central directory. None of these structures is present in the synthetic files in this lab. That is why the lab uses a source hash for validation.

The `file` command uses a rule set called libmagic. Rules can be updated. Two versions of `file` may report different descriptions for the same bytes. Record the version and the rule database date where possible. A description such as data or ASCII text is weak. A description that names a specific format with version information is stronger but still a pattern match.

`xxd` shows raw bytes. Use it to confirm the first 16 bytes of a candidate. A byte-for-byte view cannot be mistaken by a rule set. The examiner should compare the `xxd` view with the signature definition. For a PNG file, the expected first eight bytes are `89 50 4e 47 0d 0a 1a 0a`. A mismatch means the candidate is not a PNG header, whatever a tool reports.

Carving needs an end condition. This lab uses a fixed length because the source files are small and known. Real formats carry length fields. A PNG chunk has a length field. A ZIP file has a central directory that records offsets. A carver that reads those fields can follow the structure. A carver that guesses a length will produce truncated or overlong output. The examiner should state the end condition used for every carved file.

A carved hash match is strong evidence of identical bytes. It is not evidence of authorship. The same bytes can be created by many processes. The examiner should combine the hash with path, timestamp, and log evidence before making a claim about a file's origin.

### Source Hash Management

Record source hashes before deletion. Keep the manifest in the output directory. If you recreate the lab, generate a new manifest. Never copy a manifest from an example into a report. A hash from an illustrative example does not describe your data.

If a carved hash does not match any source hash, do not discard the result. The difference may come from an incorrect length, a damaged header, or a file that was partially overwritten. Report the mismatch and try a different end condition on a new working copy. Do not modify the original image to make a carve succeed.

## Evidence Interpretation

| Statement | Category | Basis |
|---|---|---|
| A PNG signature occurs at byte offset 4096 | Observation | Python scanner output |
| `file` reports PNG image data | Observation | Tool output |
| The bytes match a PNG header pattern | Interpretation | Signature definition |
| The file is a valid complete image | Assumption | Not validated |
| Carved hash equals source hash | Observation | Hash comparison |
| The carved bytes are identical to the deleted source | Interpretation | Hash agreement |

Do not report a signature match as proof of file type without structural validation. Do not report intent from a file name or header.

## Alternative Explanations

A signature can be spoofed by placing magic bytes at the start of arbitrary data. A text file may contain the word `PK` by chance. A missing ZIP signature can result from the file being deleted or overwritten. A carved file can be a fragment rather than a whole file. A file reported by `file` may be corrupt or truncated. Each alternative should be considered.

### Reporting Checklist

A signature finding must state four things. First, the byte offset where the pattern was found. Second, the exact pattern bytes. Third, the tool or code that matched the pattern. Fourth, the validation step that confirmed or rejected the identification. An offset without a validation step is a lead, not a finding.

Keep the source hash manifest with the report. The manifest records the hash of each synthetic file before deletion. A carved file is validated by comparing its hash with that manifest. If no source hash exists, the identification rests on structure alone and confidence must be lower.

State the end condition used for each carve. A fixed length is acceptable for this synthetic lab. A real case requires structure-based length. A report that does not state the end condition cannot be reproduced.

List the alternative explanations for each match. A pattern may be a real header, a coincidental byte sequence, a spoofed header, or a fragment of a larger file. A tool description such as PNG image data is a pattern match. It is not a statement that the file opens correctly or that it is safe.

The limitations section must mention that the lab uses unfragmented files and a small signature set. Real carving must handle fragmentation, compression, encryption, and embedded objects. All output shown in this guide is illustrative and was not captured from a real run.

## Validation Procedure

1. Confirm that the original image hash is unchanged after analysis.
2. Confirm that the working copy hash matches the original.
3. Confirm that each source hash recorded before deletion is present in the manifest.
4. Confirm that signature offsets in the image match the offsets written during setup.
5. Confirm that `file` and `xxd` agree on the header bytes.
6. Confirm that the carved hash matches the source hash exactly.
7. Record tool versions and signature definitions used.

A matching hash supports integrity of bytes. It does not prove authenticity.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses unfragmented synthetic files and fixed lengths. Real carving must handle fragmentation, compression, encryption, and embedded files. Signature matches have false positives. The Python scanner checks only three patterns. All output shown is illustrative and labelled `NOT_TESTED`.


## Troubleshooting

If a parser reports an unsupported feature, record the tool version and use a second parser. Missing metadata does not prove the file was never present. Timezone errors often invert event order; normalize to UTC.

## Cleanup Instructions

1. Keep the original image and hash manifest.
2. Archive carved files and scripts under the output directory.
3. Do not write carved files into the original directory.
4. Remove temporary files from the sources directory only if you no longer need them.
5. Record the end time of the lab.
6. Do not delete case records.

## Review Questions

1. What is a magic byte sequence?
2. Why is a signature match not proof of a valid file?
3. How does a hash comparison strengthen a carve result?
4. What is a false positive in signature scanning?
5. Why is fixed-length carving unrealistic for real cases?
6. What alternative explanations exist for a signature at an offset?
7. Why must carved output go to a separate directory?

## References

- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [file(1) manual page](https://man7.org/linux/man-pages/man1/file.1.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
