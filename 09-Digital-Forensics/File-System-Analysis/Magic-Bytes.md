---
title: Magic Bytes
aliases:
  - Magic Numbers
  - Magic Byte Detection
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

# Magic Bytes

> [!info]+ Key idea
>
> Magic bytes are the leading bytes of a file that encode its format. A detector compares those bytes with a rule set to name the format. The result describes the byte pattern at that offset. It does not prove the file is complete, valid, or connected to a person.

File identification starts with bytes. Before an examiner can read a document, they must know what kind of object they have. Magic bytes provide the first answer. This note explains the concept, the detection mechanism, the rule systems, and the limits. It complements [[File-Signatures]], which covers the broader idea of headers, footers, and carving.

---

## 1. Fundamentals

### 1.1 Definition

Magic bytes are a short sequence of bytes at a known position in a file that identifies its format. The position is usually the start of the file. The sequence is defined by the format specification. A detector reads those bytes and matches them against rules.

The term magic refers to the way the bytes reveal identity without external labels. A file name is a label. Magic bytes are part of the content itself.

### 1.2 Origin of the term

The idea comes from early computing. Unix systems needed a way to tell executable programs from data files. The kernel and tools examined leading bytes. The `file` command formalized the idea with a database of rules. The library behind it is called libmagic.

The approach predates modern file managers. It remains useful because it is fast, local, and based on content. No central registry is required to identify a common format. That independence is valuable in forensics, where evidence may be examined offline and years after it was created.

### 1.3 Why magic bytes exist

Formats need a way to signal their structure. A program opening an unknown file must decide how to parse it. A leading marker gives a quick answer. Without it, the program would have to guess by trying many parsers.

Magic bytes also help humans. A hex dump that begins with a recognizable marker tells an examiner where to start. That is why magic bytes matter in forensics.

### 1.4 A basic example

A Portable Network Graphics image begins with eight bytes. In hexadecimal they are `89 50 4E 47 0D 0A 1A 0A`. The middle four bytes spell PNG in ASCII. A detector that sees this exact sequence at offset zero can label the file as PNG with high confidence in a single pass.

A Windows executable begins with the two ASCII letters `MZ`. A JPEG image begins with `FF D8 FF`. These markers are short but distinctive enough for a first pass.

### 1.5 Relationship to signatures and extensions

File signature is the broader term. It includes headers, footers, and internal markers. Magic bytes are usually the leading part of a signature. An examiner may use both terms for the same bytes.

An extension is a name suffix such as `.docx`. It is metadata supplied by a user or tool. Magic bytes are content. When they disagree, the bytes are usually more reliable for format identification. Neither tells anything about who created the file.

### 1.6 Reading byte values

Examiners read magic bytes in hexadecimal. Hexadecimal uses base 16 and writes each byte as two digits. A byte value of 137 in decimal becomes `89` in hexadecimal. The ASCII column of a hex dump shows printable characters. That is why `%PDF` and `PK` are easy to spot.

Some magic values include non-printable bytes. The PNG header contains `0D 0A 1A 0A`, which are control characters. A detector must compare exact byte values, not visible text.

### 1.7 A worked identification

Consider a file called `photo.dat`. The examiner reads the first sixteen bytes. The values are `89 50 4E 47 0D 0A 1A 0A 00 00 00 0D 49 48 44 52`. The first eight match the PNG magic value. The next four bytes are a length field of thirteen. The following four bytes spell `IHDR`, the name of the PNG image header chunk.

The examiner records three observations. The leading bytes match a documented magic value. The length field is consistent with an image header chunk. The chunk name is `IHDR`, which must be the first chunk in a PNG file. Together these observations strongly support the PNG interpretation.

The examiner does not stop there. A magic value can be copied. The examiner attempts to decode the image. If decoding succeeds, the finding is stronger. If decoding fails, the examiner records a header-only match and states that the file may be truncated or constructed.

This example shows the proper sequence. Magic bytes give a lead. Structural checks confirm it. Neither step says who created the file.

### 1.8 Why the leading bytes are not enough

A header is small. Anyone can write it into a file. An examiner therefore treats a magic match as a hypothesis. The hypothesis is tested by parsing the rest of the object. A complete parse raises confidence. A failed parse lowers it.

The same logic applies to extensions. An extension is easier to change than a header. When name and bytes disagree, the bytes deserve more weight for format identification. But neither source reveals intent.

---

## 2. Technical Internals

### 2.1 Offset and length

Every magic rule has an offset and a length. The offset says where to look. The length says how many bytes to compare. A rule at offset zero checks the start of the file. A rule at a larger offset checks deeper content.

Offsets matter for container formats. Some formats store their identity a few bytes in, after a leader or a count field. A detector that checks only offset zero will miss them.

### 2.2 Byte order

Byte order, also called endianness, describes how multi-byte numbers are stored. Little-endian systems store the least significant byte first. Big-endian systems store the most significant byte first.

A magic rule that interprets a number must know the byte order. A rule that compares raw bytes does not. Most magic detection compares raw byte sequences, so byte order matters less for the marker itself. It matters for fields that follow the marker, such as version numbers or sizes.

### 2.3 The libmagic rule system

libmagic stores rules in a compiled database. Each rule describes a test. A test can check a byte string at an offset, a numeric value, a text encoding, or the file size. Rules can be nested so that a match at one offset triggers more tests at others.

The `file` command loads this database and applies the rules. It returns a description. The description can include a MIME type when requested. MIME stands for Multipurpose Internet Mail Extensions. It is a standard way to label content types.

### 2.4 Masks and wildcards

Some formats allow variation in the magic bytes. A rule can use a mask to ignore certain bit positions. A mask is a byte pattern that says which bits must match. This lets one rule cover several versions of a format.

Wildcards let a rule skip bytes. A rule might require one string at offset zero and another at offset 128 regardless of the bytes between. This is useful for formats with a fixed header and a fixed trailer.

### 2.5 Text and binary magic

Not all formats begin with binary markers. Text formats begin with readable characters. An HTML file may begin with `<!DOCTYPE html>`. A script may begin with a hash-bang line such as `#!/bin/sh`.

Text rules are harder because whitespace and encoding vary. A file may use UTF-8, UTF-16, or a legacy encoding. A detector must try several encodings. A text match is weaker than a fixed binary match because many files can start with similar text.

### 2.6 MIME types

A MIME type is a label such as `image/png` or `application/pdf`. Tools use MIME types to exchange format information. The `file` command can print a MIME type with the `--mime-type` option.

A MIME type is a classification, not a full description. It says nothing about internal consistency. Two files with the same MIME type can differ greatly in content. A tool may also return a generic label such as `application/octet-stream` when no rule matches. That label means unknown to the detector. It is not a statement that the file contains random data.

### 2.7 Common magic values

The table below lists a few values for learning. Verify each value against the current specification before using it in a tool.

| Format | Magic bytes at offset 0 | Length | Strength |
|---|---|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` | 8 | Strong |
| JPEG | `FF D8 FF` | 3 | Moderate |
| PDF | `25 50 44 46 2D` | 5 | Strong |
| GIF87a | `47 49 46 38 37 61` | 6 | Strong |
| GIF89a | `47 49 46 38 39 61` | 6 | Strong |
| ELF | `7F 45 4C 46` | 4 | Strong |
| ZIP local header | `50 4B 03 04` | 4 | Weak alone |
| Ogg | `4F 67 67 53` | 4 | Strong |

A detector must order rules from specific to general. A weak rule placed first can shadow a strong rule.

### 2.8 Detection pipeline

The diagram below shows how a detector turns bytes into a label.

```mermaid
flowchart TD
  A["Open file in binary mode"] --> B["Read leading bytes at rule offsets"]
  B --> C["Apply ordered magic rules"]
  C --> D{"Rule matches"}
  D -->|No| E["Return unknown or data"]
  D -->|Yes| F["Apply nested checks"]
  F --> G{"Nested checks pass"}
  G -->|No| E["Return unknown or data"]
  G -->|Yes| H["Return format and optional MIME type"]
```

The diagram shows why a single match is not enough. Nested checks confirm the first result. Without them, a detector reports many false positives.

### 2.9 Rule ordering and shadowing

Rule order changes results. A detector that checks a two-byte value before a four-byte value may classify a file too broadly. The broad rule stops the search, so the precise rule is never reached. This problem is called shadowing.

Good rule sets put the longest and most specific rules first. They also use nested checks to refine a match. An examiner should understand this when interpreting tool output. Two tools with different rule order can return different labels for the same bytes.

### 2.10 Fixed offsets versus scanning

Some detectors check only fixed offsets. Others scan the whole file. Fixed-offset detection is fast and precise but misses embedded objects. Scanning finds embedded objects but produces more false positives.

A forensic examiner often runs both. Fixed-offset detection identifies the main object. Scanning reveals embedded archives, images, or compressed streams. Each result is recorded with its offset so that the two passes can be compared.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation with magic bytes is precise. It includes the image identifier, the file or offset, the exact bytes, and the detector result. An example observation is: at image offset 4096 the bytes `89 50 4E 47 0D 0A 1A 0A` appear and the detector labels the range PNG.

The examiner keeps the raw bytes in the notes. Another examiner can then repeat the comparison without the same tool.

### 3.2 Interpretation

Interpretation says what the bytes suggest. The range probably contains a PNG image. If the extension differs, the examiner records a mismatch. If the bytes appear inside another file, the examiner considers an embedded object.

Interpretation must stay away from authorship. Magic bytes do not identify a creator, a user, or a time of human action.

### 3.3 Supported and unsupported conclusions

Supported conclusions stay with the data.

- The bytes at this offset match a documented magic value.
- The detector returned this label with this rule set version.
- The label agrees or disagrees with the extension.
- A nested parse succeeded or failed.

Unsupported conclusions go further.

- A person renamed the file to conceal it.
- The file was created at the timestamp found nearby.
- The file is harmless or malicious.

### 3.4 False positives and false negatives

A false positive occurs when bytes match a rule by chance or appear inside another object. Short rules produce more false positives. The ZIP local header is a common example because the same marker appears in many places.

A false negative occurs when a real file is not detected. Causes include a damaged first sector, a non-standard version, an unusual encoding, or a rule set that lacks the format. An examiner never treats a negative result as proof that the format is absent.

### 3.5 Reliability

Reliability grows with the length of the magic value, the precision of the offset, and the depth of nested checks. An eight-byte value at offset zero with a full parse is strong. A two-byte value with no further check is weak.

Tool and database versions also affect reliability. Two versions of libmagic may return different labels for the same bytes. Recording versions makes results comparable.

### 3.6 Alternative explanations

A magic byte match has alternatives. The bytes may come from a complete file. They may come from a fragment. They may be embedded inside a container. They may be a header copied into unrelated data.

A mismatch with the extension also has alternatives. A user may have renamed the file. An application may have reused the extension. A recovery tool may have assigned a default name. The examiner records these possibilities.

### 3.7 Correlation

Magic byte results combine well with other sources. A carved document can be correlated with a recovered e-mail. A detected executable can be correlated with a process artifact in `06-Memory-Forensics/`. A detected packet payload can be correlated with `07-Network-Forensics/`. Use path text for those domains.

### 3.8 Common mistakes

The first mistake is treating a magic match as a full validation. The second is ignoring the offset. The third is using a short rule without a second check. The fourth is forgetting to record the rule set version. The fifth is concluding intent from a format label. Each mistake weakens a report.

### 3.9 Recording results

A repeatable record contains the image identifier, the file path or byte offset, the exact leading bytes in hexadecimal, the detector name and version, the rule set or database version, the returned label, the nested validation result, and the alternatives considered. This record turns a tool output into a finding that another examiner can reproduce.

### 3.10 Distinguishing observation from interpretation

A clean report separates three statements. Observation: the bytes at offset 8192 are `89 50 4E 47 0D 0A 1A 0A`. Interpretation: those bytes match the PNG format marker. Assumption: the file was intended to be an image. The assumption is not evidence. It is recorded only so that readers can see where reasoning stops and guessing begins.

---

## 4. Practical Implementation

### 4.1 Displaying bytes

The `od` command displays bytes in several formats.

```bash
# Show the first 32 bytes as hexadecimal bytes
od -An -tx1 -N32 candidate.bin
```

Purpose: inspect leading bytes without interpreting them. Installation: `od` is part of coreutils on Linux systems. Syntax: `od -An -tx1 -N32 FILE`. `-An` removes address output, `-tx1` prints hexadecimal bytes, `-N32` limits the read. Privileges: none. Expected output: a row of hexadecimal byte pairs. Interpretation: compare the first values with a known magic value. Errors mean the file is missing. Limitation: `od` does not identify formats.

### 4.2 Using the file command

```bash
# Identify format and print MIME type
file --mime-type candidate.bin
```

Purpose: apply libmagic rules and print a MIME label. Installation: the `file` package. Syntax: `file --mime-type FILE`. Privileges: none. Expected output: a MIME type such as `image/png`. Interpretation: the label depends on the database version. Record that version. Limitation: container formats may be reported only at the outer layer.

### 4.3 Python: magic-byte detection

This script uses a small ordered table and reads only the leading bytes.

```python
#!/usr/bin/env python3
"""Identify formats by comparing leading bytes with an ordered table."""
from pathlib import Path

TABLE = [
    (b"\x89PNG\r\n\x1a\n", "image/png"),
    (b"\xff\xd8\xff", "image/jpeg"),
    (b"%PDF-", "application/pdf"),
    (b"GIF87a", "image/gif"),
    (b"GIF89a", "image/gif"),
    (b"\x7fELF", "application/x-executable"),
    (b"PK\x03\x04", "application/zip"),
]
SOURCE = Path("working/recovered")

def identify(path):
    with path.open("rb") as handle:
        head = handle.read(16)
    for value, mime in TABLE:
        if head.startswith(value):
            return mime
    return "application/octet-stream"

def main():
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            print(f"{identify(path):32} {path.relative_to(SOURCE)}")

if __name__ == "__main__":
    main()
```

Objective: classify files by leading bytes. Dependencies: Python 3 standard library. Installation: none. Structure: `TABLE` is ordered from specific to general. `identify` reads 16 bytes and uses `startswith`. Execution: `python3 identify_magic.py`. Expected output: MIME-like labels and paths, shown as illustrative text. Interpretation: `application/octet-stream` means no rule matched. It does not mean the file has no format. Error handling: unreadable files raise an exception. Limitation: the table is small and educational. Use a maintained database for casework. Code validation: NOT_TESTED.

### 4.4 Python: using a maintained library

The `python-magic` package exposes libmagic to Python. It needs the libmagic library installed on the system.

```python
#!/usr/bin/env python3
"""Use libmagic through python-magic for format identification."""
from pathlib import Path
import magic

SOURCE = Path("working/recovered")

def main():
    detector = magic.Magic(mime=True)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            print(detector.from_file(str(path)), path.name)

if __name__ == "__main__":
    main()
```

Objective: identify formats with a maintained rule set. Dependencies: Python 3 and `python-magic`, which requires libmagic. Installation: install the system libmagic package, then `pip install python-magic`. On Windows, a compatible libmagic build is required. Syntax: `magic.Magic(mime=True)` creates a MIME detector. Privileges: none for read-only files. Expected output: MIME labels and file names. Interpretation: the result reflects the installed database version. Record it. Errors usually mean libmagic is missing. Limitation: the package name differs across platforms. Code validation: NOT_TESTED.

### 4.5 Python: hashing identified objects

Hashing supports later verification. This example computes a SHA-256 value while identifying files.

```python
#!/usr/bin/env python3
"""Compute SHA-256 for each identified file."""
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
            print(sha256_file(path), identify_label(path))

def identify_label(path):
    with path.open("rb") as handle:
        head = handle.read(8)
    return "png" if head.startswith(b"\x89PNG") else "other"

if __name__ == "__main__":
    main()
```

Objective: pair a hash with a simple format label. Dependencies: Python 3 standard library. Installation: none. Structure: chunked hashing avoids loading large files. `identify_label` is deliberately minimal. Execution: `python3 hash_magic.py`. Expected output: hash and label pairs. Interpretation: identical hashes mean identical bytes. Limitation: the label is illustrative and not a full identification. Code validation: NOT_TESTED.

### 4.6 Python: directory inventory with type labels

An examiner often needs a full inventory of identified files. This script walks a directory, reads leading bytes, labels each file, and writes a CSV report.

```python
#!/usr/bin/env python3
"""Create a directory inventory with magic-byte labels and sizes."""
import csv
from pathlib import Path

SOURCE = Path("working/recovered")
OUTPUT = Path("reports/inventory.csv")
TABLE = [
    (b"\x89PNG", "png"),
    (b"\xff\xd8\xff", "jpeg"),
    (b"%PDF-", "pdf"),
    (b"PK\x03\x04", "zip"),
]

def label(path):
    with path.open("rb") as handle:
        head = handle.read(8)
    for value, name in TABLE:
        if head.startswith(value):
            return name
    return "unknown"

def main():
    rows = []
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            rows.append({
                "path": str(path.relative_to(SOURCE)),
                "size": path.stat().st_size,
                "type": label(path),
            })
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=["path", "size", "type"])
        writer.writeheader()
        writer.writerows(rows)
    print(f"Wrote {len(rows)} rows")

if __name__ == "__main__":
    main()
```

Objective: produce an inventory that combines name, size, and content label. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 inventory_types.py`. Expected output: a count and a CSV file. Interpretation: the type column reflects only the small table. Error handling: unreadable files stop the run. Limitation: no timestamps are recorded here; see [[Metadata-Extraction]]. Code validation: NOT_TESTED.

### 4.7 Working safely

All commands read files. Output goes to a separate working directory. Never let an identification tool write into the evidence directory. Record tool and database versions before analysis begins.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

Case images can contain millions of files. A pipeline identifies each file, hashes it, filters known operating system content, and flags mismatches. The pipeline stores the rule set version with each result. Flagged items go to human review. Automation reduces effort but does not remove the need for interpretation.

A pipeline must also record failures. Files that cannot be read, files that exceed a size limit, and files that return unknown all need a log entry. Silent failures create gaps that are hard to detect later. The log becomes part of the case record and supports reproducibility.

### 5.2 Writing custom rules

A lab may need a rule for a format that the database misses. A custom rule specifies the offset, the byte pattern, and any nested tests. The rule should be tested on known-good samples and on unrelated data to measure false positives. Custom rules are part of the case record.

### 5.3 Encrypted and compressed content

Encrypted bytes do not carry usable magic values. A detector returns unknown or data. Compressed streams may keep a header, but the inner content is hidden until decompression. Recursive identification unpacks containers layer by layer. Each layer is recorded separately.

### 5.4 Anti-forensic indicators

An examiner may find a valid header attached to an invalid body. That pattern suggests an attempt to confuse identification. Other indicators include repeated renaming to a common extension, padding before the real header, and many files with the same weak magic value. These are observations. They do not prove who acted.

### 5.5 Research and validation

Format specifications and rule databases change. An examiner checks the current documentation before relying on a new rule. Tool validation means testing with known samples and documenting the result. Validation belongs in the case record.

### 5.6 Validation before reporting

A magic byte result is validated in four ways. First, the examiner checks the byte values by hand in a hex dump. Second, the examiner confirms the offset. Third, the examiner parses the internal structure of the object. Fourth, the examiner repeats the identification with a second tool or an updated database. Agreement across these checks raises confidence. Disagreement is recorded and explained.

### 5.7 Reporting

A report states the exact bytes, the offset, the detector and database version, the label, the validation result, and the alternatives. It separates observation from interpretation. It never claims that magic bytes prove authorship or a time of human action. A format label is a statement about bytes. It is not a statement about a person.

---

## Summary

Magic bytes are leading byte patterns that identify file formats. libmagic and the `file` command apply rule sets to those bytes. Offsets, byte order, and rule order all matter. A match is a classification, not a validation of the whole file. False positives and false negatives are common. Examiners record bytes, offsets, tool versions, alternatives, and hashes. They do not use a format label to make claims about people.

Format identification is only the first step. Once an object is identified, an examiner collects its metadata and then decides whether it is relevant to the case. The following notes in this section cover metadata, timelines, and the special structures that file systems create.

---

## References

- [file(1) and libmagic documentation](https://www.darwinsys.com/file/) — File project. Accessed 2026-11-27.
- [PRONOM Technical Registry](https://www.nationalarchives.gov.uk/pronom/) — The National Archives. Accessed 2026-11-27.
- [IANA Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml) — Internet Assigned Numbers Authority. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST National Software Reference Library](https://www.nsrl.nist.gov/) — NIST. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
