---
title: File Signatures
aliases:
  - File Signature Analysis
  - Header and Footer Identification
tags:
  - digital-forensics
  - file-system-analysis
  - file-identification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: intermediate
---

# File Signatures

> [!info]+ Key idea
>
> A file signature is a byte pattern near the start or end of a file that identifies its format. Signatures let an examiner identify content by its bytes instead of trusting its name. A signature match suggests a format. It does not prove the file is valid, complete, or harmless.

File names are weak evidence. Any user or tool can rename a file in a fraction of a second. An examiner needs a reliable way to ask what the bytes actually are. File signatures answer that question directly and repeatably. This note explains how signatures work, where they are stored, how they are used in carving and validation, and where they fail.

The topic connects to [[Magic-Bytes]], [[Filesystem-Recovery]], and [[File-Attributes]]. Carving details also appear in `04-Disk-Forensics/File-Carving.md`.

---

## 1. Fundamentals

### 1.1 Definition

A file signature is a short, fixed sequence of bytes that is characteristic of a file format. The signature usually appears at the beginning of the file. That beginning is called the header. Some formats also place a characteristic sequence at the end. That ending is called the footer or trailer.

A signature is often called a magic number when it is used for format detection. The two terms overlap. This note uses file signature for the broader idea and magic bytes for the specific leading bytes. The dedicated note [[Magic-Bytes]] covers the detection mechanism in detail.

The idea is old. Early Unix tools used leading bytes to distinguish executable formats long before graphical file managers existed. The approach survived because it is simple and reliable when the pattern is well chosen. Modern tools apply the same idea with much larger rule sets.

### 1.2 Why signatures matter

Operating systems display names and extensions. Those labels are metadata supplied by whoever named the file. Content is different. Content has structure defined by a format specification. A signature reflects that structure.

Consider a file named `invoice.pdf`. The name suggests a portable document format file. An examiner reads the first bytes. If they begin with `%PDF-`, the content follows the PDF convention. If they begin with `MZ`, the content is a Windows executable that was renamed. The signature reveals a mismatch. That mismatch may be important.

### 1.3 Simple examples

Common signatures are short and memorable.

A portable document format file begins with the ASCII bytes `%PDF-`. A PNG image begins with an eight-byte sequence that includes the letters PNG. A JPEG image begins with a two-byte marker `0xFF 0xD8`. A ZIP archive begins with `PK`. A Windows executable begins with `MZ`, a two-byte sequence named after an early developer.

These examples are safe to memorize because they are defined by public specifications. The exact byte values must always be checked against a current specification before use in a tool.

### 1.4 Header, footer, and internal markers

Not all formats put their identity at byte zero. Some put it a few bytes in. Others rely on internal markers.

A GIF image begins with `GIF87a` or `GIF89a`. A Portable Network Graphics file begins with a fixed eight-byte sequence and then contains chunks, each with a type field. A JPEG file uses markers such as `0xFF 0xD8` at the start and `0xFF 0xD9` at the end. A ZIP archive can have its central directory at the end, so end-of-file scanning is useful.

Internal markers help validate a match. A single header byte can appear by chance. A header plus a consistent internal structure is stronger evidence.

### 1.5 Signature and extension

A signature and an extension can agree or disagree.

When they agree, the examiner has modest support for the format. When they disagree, the examiner has a finding that needs explanation. Common explanations include a deliberate rename, a template that changed format, a partially written file, or a tool that reused an extension incorrectly. None of these explanations proves intent by a person.

An examiner never concludes that a rename was malicious from the mismatch alone. Alternative explanations must be stated.

### 1.6 A worked scenario

Consider a file named `report.txt` found in a user profile. The extension suggests plain text. The first bytes are `PK\x03\x04`. That sequence is the local file header of a ZIP archive. The examiner now has a mismatch to investigate.

The examiner records the observation. The name ends in `.txt`. The leading bytes match the ZIP signature. The examiner then checks the end of the file for a central directory record. A valid central directory supports the ZIP interpretation.

The examiner lists alternative explanations. The file may be a legitimate archive that was misnamed by a download tool. It may be an archive created by an application that uses a temporary `.txt` name. It may be a deliberately renamed archive. It may be a fragment of a larger archive.

The examiner does not conclude that a person hid the file. The evidence supports a format mismatch. Intent remains unknown. This distinction is the core of forensic reporting.

### 1.7 Why the distinction matters

A format mismatch can be important without being incriminating. Investigators use it to prioritize review. A renamed archive may contain documents relevant to a case. A renamed executable may indicate software installation. The finding guides the next step. It is not the final conclusion.

Examiners also use signatures to filter. Large evidence sets contain many operating system files. Recognizing their signatures lets the examiner set them aside and focus on user content. Filtering must be recorded so that nothing is silently discarded.

---

## 2. Technical Internals

### 2.1 Byte order and offsets

Signature bytes have a defined order. Some formats store bytes in little-endian order, meaning the least significant byte comes first. Others store big-endian order. A detector must compare raw bytes, not interpreted integers, unless the specification says otherwise.

Offset matters. A signature at offset zero is easy. A signature at offset 512 or at the end of a sector requires the detector to seek. Some container formats store a signature in a superblock at a fixed offset. ISO 9660 volume descriptors, for example, appear at sector 16 of the disc.

### 2.2 Signature databases

Tools do not hard-code one signature. They use databases.

libmagic is the library behind the `file` command. It reads a compiled magic database and applies rules that can check bytes at many offsets. The database includes tests for size, byte order, and text encoding.

PRONOM is a registry of file formats maintained by The National Archives. It assigns identifiers to formats and records technical details. It is useful for preservation and for long-term format identification.

The NIST National Software Reference Library (NSRL) focuses on known software files rather than formats. It helps examiners recognize common operating system and application files so they can be filtered from review.

An examiner records which database and version produced an identification. Databases change. A format identified today may be classified differently after an update.

### 2.3 Fixed, variable, and weak signatures

Signatures differ in strength.

A fixed signature has an exact byte sequence at an exact offset. A PNG header is a good example. A false match is unlikely.

A variable signature allows several alternatives. GIF has two version strings. A detector must accept both.

A weak signature is short or common. The two-byte ZIP marker can appear inside other data. A weak signature needs supporting checks such as a valid central directory.

### 2.4 Containers and compound formats

Many modern files are containers. A container holds other streams. A Microsoft Office Open XML document is a ZIP archive with a defined internal layout. An ODF document is also a ZIP archive. A signature check returns ZIP for both. Only internal inspection reveals the real document type.

This layering matters in forensics. A carved ZIP may be valid but its internal parts may be incomplete. A container cannot be assumed to be intact from its outer signature alone.

### 2.5 Common signatures at a glance

The table below lists a few well-known signatures. Verify every value against the current specification before building a detector.

| Format | Leading bytes | Typical offset | Notes |
|---|---|---|---|
| PDF | `%PDF-` | 0 | Version follows the marker |
| PNG | `89 50 4E 47 0D 0A 1A 0A` | 0 | Fixed eight-byte header |
| JPEG | `FF D8 FF` | 0 | Footer `FF D9` is useful |
| GIF | `GIF87a` or `GIF89a` | 0 | Two accepted versions |
| ZIP | `50 4B 03 04` | 0 or variable | Weak alone; check central directory |
| Windows executable | `4D 5A` | 0 | Also used by DOS programs |
| Ogg container | `OggS` | 0 | Holds Vorbis and other streams |
| ELF executable | `7F 45 4C 46` | 0 | Followed by class and endian fields |

The table is a learning aid, not a complete database. A production tool needs hundreds of rules and careful ordering.

### 2.5 Effects of compression and encryption

Compression changes bytes. A compressed stream may still keep a header if the format includes one. A raw deflate stream has no signature at all. A detector may report unknown data.

Encryption usually removes recognizable structure. Encrypted content looks random because a cipher aims for that property. A signature detector will not identify it. This is a limitation, not a failure of the tool.

Some formats encrypt only part of the content. A document may keep a readable header while its body is encrypted. The detector then identifies the container, not the readable content.

### 2.6 How carving uses signatures

Carving scans a raw image for headers and footers. When it finds a header, it starts collecting bytes. It stops at a footer, a size limit, or an invalid structure. The result is written as a candidate file.

Carving loses names, paths, and timestamps. It recovers content only. The result must be validated before it is treated as evidence. A carved file that decodes cleanly is stronger than one that does not.

The process is shown below.

```mermaid
flowchart TD
  A["Read raw image bytes"] --> B["Scan for known header"]
  B --> C{"Header found"}
  C -->|No| A["Read raw image bytes"]
  C -->|Yes| D["Locate footer or size limit"]
  D --> E["Extract candidate range"]
  E --> F["Validate internal structure"]
  F --> G{"Structure valid"}
  G -->|No| H["Record as fragment"]
  G -->|Yes| I["Hash and inventory candidate"]
```

The diagram shows that extraction is only one step. Validation separates a plausible candidate from a fragment. Recording fragments is important because a fragment can still contain useful text or embedded metadata.

---

## 3. Forensic Analysis

### 3.1 Observation

An examiner observes bytes at a location. A typical observation is: at byte offset 1,024 of the image, the first eight bytes match the PNG header. This statement is factual. It can be repeated.

The examiner also records the file name, if one exists, and the extension. The comparison between name and bytes is a separate observation.

### 3.2 Interpretation

Interpretation adds meaning. The bytes suggest that a PNG image was stored at that location. The extension mismatch suggests that the name does not describe the content.

Interpretation must not leap to authorship. A renamed file does not show who renamed it. A suspicious format does not show who created it.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- The bytes at this offset match the documented signature for a named format.
- The extension does not match the identified format.
- The carved range contains internal structures consistent with the format.
- The hash of the carved range is this value.

Unsupported conclusions include the following.

- A person deliberately renamed the file to hide it.
- The file was created at the time shown in its metadata.
- The file is malicious.

The last point matters. A Windows executable is not malicious because it has an `MZ` header. It is a program. Maliciousness requires behavior analysis in another domain.

### 3.4 False positives and false negatives

A false positive occurs when a signature matches by chance or because the bytes appear inside another file. A short signature is more likely to produce false positives. Validation reduces them.

A false negative occurs when a real file is not detected. This happens with truncated headers, unusual encodings, encrypted content, or formats missing from the database. An examiner should never treat a failed detection as proof that a format is absent.

### 3.5 Reliability factors

Reliability depends on signature length, offset precision, database quality, and internal validation. A long signature at a fixed offset with a full internal parse is strong. A two-byte signature with no further checks is weak.

File size also matters. A small file may not contain enough structure to validate. A large fragmented file may be carved into several pieces.

### 3.6 Alternative explanations

A name and byte mismatch has several explanations. The file may have been renamed by a user. It may be a temporary file produced by an application. It may be a template that changed format during an update. It may be a recovery artifact with a damaged header.

A signature match also has alternatives. The bytes may be a fragment of a larger file. They may be embedded inside a document. They may have been copied from another source. Always list at least two plausible explanations in a report.

### 3.7 Correlation

Signature results gain value when combined with other evidence. A carved configuration file can be correlated with a log entry. A carved executable can be correlated with a process artifact in `06-Memory-Forensics/`. A carved document can be correlated with a recovered e-mail in another module.

Use path text for other domains. Keep the technical explanation of signatures here.

### 3.8 Common mistakes and misconceptions

Several mistakes recur in casework.

The first mistake is treating an extension as evidence of content. Extensions are labels and can be changed in a second.

The second mistake is treating a signature as proof of validity. A header can be copied into an incomplete or corrupted file. Validation of the whole structure is still required.

The third mistake is treating a failed detection as proof of absence. Detection depends on the database, the offset, and the condition of the bytes.

The fourth mistake is assuming that carving restores the original file. It restores a byte range. Names, paths, and timestamps are lost.

The fifth mistake is overstating intent. A mismatch between name and bytes does not show that a person acted deliberately. Software and templates produce mismatches routinely.

### 3.9 Recording results

A consistent record helps review. For each identification, record the image identifier, the exact offset, the observed bytes, the tool name and version, the database version, the resulting label, the validation method, and the alternative explanations. This record converts a tool output into a repeatable finding.

---

## 4. Practical Implementation

### 4.1 Reading the first bytes

The `xxd` command shows bytes and their ASCII interpretation.

```bash
# Show the first 64 bytes of a file in hexadecimal and ASCII
xxd -l 64 candidate.bin
```

Purpose: display raw bytes for visual inspection. Installation: `xxd` ships with Vim on most Linux distributions. Syntax: `xxd -l LENGTH FILE`. `-l` limits output. Privileges: none. Expected output: rows with an offset, hexadecimal bytes, and an ASCII column. Interpretation: the first row reveals the header. Errors usually mean the file is missing or unreadable. Limitation: `xxd` does not interpret formats; it only displays bytes.

The `file` command applies libmagic rules.

```bash
# Identify file type using the libmagic database
file candidate.bin
```

Purpose: produce a format description from byte rules. Installation: the `file` package. Syntax: `file FILE`. Options: `-b` gives a brief description, `-k` keeps going after the first match. Expected output: a text description such as a format name and version. Interpretation: the result is database-dependent. Record the libmagic database version. Limitation: container formats may be reported at the outer layer only.

### 4.2 Python: magic-byte detection

The script below compares leading bytes against a small signature table. It reads only the first bytes of each file and never modifies input.

```python
#!/usr/bin/env python3
"""Detect file format from leading bytes using a small signature table."""
from pathlib import Path

SIGNATURES = [
    (b"%PDF-", "PDF document"),
    (b"\x89PNG\r\n\x1a\n", "PNG image"),
    (b"\xff\xd8\xff", "JPEG image"),
    (b"PK\x03\x04", "ZIP archive"),
    (b"MZ", "Windows executable or DOS executable"),
    (b"GIF87a", "GIF image version 87a"),
    (b"GIF89a", "GIF image version 89a"),
]
SOURCE = Path("working/recovered")

def detect(path):
    with path.open("rb") as handle:
        head = handle.read(16)
    for signature, label in SIGNATURES:
        if head.startswith(signature):
            return label
    return "unknown"

def main():
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            print(f"{detect(path):36} {path.relative_to(SOURCE)}")

if __name__ == "__main__":
    main()
```

Objective: label files by their leading bytes. Dependencies: Python 3 standard library. Installation: none. Structure: `SIGNATURES` is an ordered list of byte patterns and labels. `detect` reads 16 bytes and uses `startswith`. Order matters because shorter signatures can match longer ones. Execution: `python3 detect_signatures.py`. Expected output: one line per file with a label and path, shown here as illustrative text. Interpretation: unknown means the table has no matching rule, not that the file has no format. Error handling: unreadable files raise exceptions. Limitation: the table is deliberately small and will miss many formats. Use a maintained database in real work. Code validation: NOT_TESTED.

### 4.3 Python: hashing identified files

Hashing supports integrity and duplicate detection. This example hashes identified files in chunks.

```python
#!/usr/bin/env python3
"""Hash files in chunks after format identification."""
import hashlib
from pathlib import Path

SOURCE = Path("working/recovered")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            print(sha256_file(path), path.name)

if __name__ == "__main__":
    main()
```

Objective: compute a SHA-256 value for each recovered file. Dependencies: Python 3 standard library. Installation: none. Structure: `sha256_file` reads fixed-size blocks and updates the digest. Execution: `python3 hash_identified.py`. Expected output: hash and name pairs. Interpretation: identical hashes mean identical bytes, not shared origin. Error handling: unreadable files stop the run. Limitation: MD5 and SHA-1 are weaker; SHA-256 is used here. Code validation: NOT_TESTED.

### 4.4 Using signature databases safely

When using `file`, `binwalk`, or similar tools, record the tool version and database version. Run them on working copies. Treat their output as a lead, not a conclusion. Validate positive matches with a second method such as a format parser or manual byte inspection.

### 4.5 Scanning for embedded signatures

The `binwalk` tool scans a file for known signatures and can identify embedded objects and compressed streams.

```bash
# List signatures found inside a candidate file
binwalk candidate.bin
```

Purpose: find embedded file systems, archives, and compressed streams inside a file. Installation: install from the official repository and record the version. Syntax: `binwalk FILE`. Options: `-e` extracts discovered objects, `-B` uses short signatures. Privileges: none for read-only scanning. Expected output: a table of offsets and descriptions. Interpretation: each hit is a lead. Embedded objects may be truncated. Limitation: automated extraction writes files, so run it on a working copy only. A read-only listing is safer for initial analysis.

### 4.6 Common errors

A wrong offset in carving produces leading garbage. A footer from a different file produces an oversized candidate. A database that is too old misses new formats. Encrypted content is reported as data. Each error has a documented response in a case notes file.

### 4.7 Validation checklist

Before accepting an identification, an examiner asks the following questions.

- Did I record the exact offset and the exact bytes?
- Did I record the tool and database version?
- Does the internal structure support the label?
- Could the bytes be an embedded fragment of a larger file?
- Did I compare the identification with the file name and extension?
- Did I record at least two alternative explanations?
- Did I hash the object before and after validation?

A negative answer means the finding is not ready for a report.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

Large case sets need automated identification. A pipeline can hash every file, identify formats, filter known operating system files through NSRL, and flag mismatches between extension and content. The flagged set is then reviewed by a human. Automation reduces workload but must preserve provenance for each decision.

### 5.2 Machine-assisted classification

Some research uses statistical classification on byte patterns. These systems can group similar files when signatures are absent. They are aids, not proof. Their output must be described as a classification with a confidence measure and a list of alternatives.

### 5.3 Compound and embedded evidence

A signature match on an outer container does not reveal embedded objects. Examiners recursively unpack containers, hash inner objects, and repeat identification. Each layer gets its own record. Recursive work must be bounded to avoid resource exhaustion from nested archives.

### 5.4 Anti-forensic indicators

An examiner may see signatures deliberately altered. Common indicators include a valid header with an invalid body, a header from one format attached to content from another, padded files with leading junk, or many files renamed to a common extension. These are observations. They do not prove who made the changes.

### 5.5 Research and standards

Format specifications change. Vendors publish updated documentation. Preservation communities maintain registries. An examiner should consult the current specification before writing a detector for a new format. Reference URLs must be checked at the time of writing.

An examiner should also test a detector against known-good samples before using it on case evidence. A sample set can be built from files generated in a lab. The test confirms that the byte pattern and offset are correct. It also reveals cases where the pattern appears in unrelated data. Documenting this test is part of tool validation.

### 5.6 Format identification in the investigation lifecycle

Signature analysis appears in several phases of an investigation. During identification, it helps an examiner decide which evidence sources deserve attention. During examination, it converts raw byte ranges into named objects that can be inventoried. During analysis, it supports or contradicts hypotheses about what a file is. During reporting, it provides a factual basis for describing content.

Each phase has a different output. Identification produces a priority list. Examination produces an inventory. Analysis produces findings with alternatives. Reporting produces a clear statement with limits. Confusing these phases leads to reports that treat a tool label as a conclusion.

### 5.7 Reporting

A report on file signatures states the byte pattern, the offset, the tool and database version, the comparison with the extension, and the validation steps. It separates what was observed from what is inferred. It gives alternatives and avoids claims about people.

---

## Summary

File signatures identify format by bytes rather than by name. A header, footer, or internal marker provides the pattern. Databases such as libmagic and PRONOM supply rules. Carving uses signatures to recover content without metadata. Validation is essential because false positives and truncated files are common. A signature match supports a format conclusion, not a claim about authorship or intent.

The next note, [[Magic-Bytes]], explains the detection mechanism in more detail. It covers byte order, offsets, and the rule language used by libmagic. Together the two notes give both the concept and the implementation.

---

## References

- [libmagic and the file command](https://www.darwinsys.com/file/) — File project documentation. Accessed 2026-11-27.
- [PRONOM Technical Registry](https://www.nationalarchives.gov.uk/pronom/) — The National Archives. Accessed 2026-11-27.
- [NIST National Software Reference Library](https://www.nsrl.nist.gov/) — NIST. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
