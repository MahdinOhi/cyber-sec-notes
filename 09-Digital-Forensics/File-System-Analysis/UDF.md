---
title: UDF
aliases:
  - Universal Disk Format
  - UDF Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - optical-media
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# UDF

> [!info]+ Key idea
>
> UDF is the file system used on DVD, Blu-ray, and packet-written discs. It uses descriptors and anchor pointers rather than a single fixed descriptor. Packet writing can leave earlier versions of files in previous sessions. A UDF image must be parsed across all sessions.

Universal Disk Format is common on modern optical media. An examiner who only parses ISO 9660 will miss UDF content. The two formats can even appear on the same disc. Identification must come from descriptors, not assumptions. This note explains descriptors, file entries, and the forensic value of packet writing.

Related notes include [[ISO-9660]] and [[File-Signatures]].

---

## 1. Fundamentals

### 1.1 Definition

UDF is a file system standard published by the Optical Storage Technology Association (OSTA). It defines descriptors, partitions, and file entries for optical media.

The standard has several revisions. An examiner records the revision because structures differ. A wrong assumption about revision changes field offsets and structure sizes.

### 1.2 Purpose

UDF was designed to replace ISO 9660 limitations. It supports large files, long names, and rewritable media.

Packet writing allows files to be added incrementally. That behavior is forensically valuable because earlier versions may remain. A single disc can hold a history of changes across many sessions.

### 1.3 Historical context

UDF 1.02 appeared in the 1990s. Revisions 1.50, 2.00, 2.50, and 2.60 added features such as metadata partitions and improved random writing.

An examiner records the revision from descriptors before parsing.

### 1.4 Terminology

A descriptor is a 2048-byte structure that records volume information.

An anchor volume descriptor pointer (AVDP) points to the main descriptors.

A partition is an area of the volume with its own space.

A logical volume is made of one or more partitions.

A file entry describes a file or directory.

An allocation descriptor points to the extents holding content.

### 1.5 A simple example

Consider a file written to a packet-written disc. The file entry records size and timestamps. Allocation descriptors point to extents.

A later session may write a new version of the file. The old extents may remain in the earlier session. An examiner can recover both versions.

### 1.6 Why UDF matters in forensics

DVD and Blu-ray discs use UDF. Packet-written CD-RW and DVD-RW media can hold prior versions. An examiner checks all sessions and revisions.

### 1.7 Disc layout

UDF uses 2048-byte logical sectors. Descriptors begin at sector 16. Anchor pointers appear at several fixed locations, including sectors 256 and 512 and near the end of the volume.

This redundancy allows recovery when one anchor is damaged.

### 1.8 Identifying UDF in an image

Identification starts with the volume structure descriptor at sector 16. The identifier and version confirm the format.

An examiner checks anchors before parsing descriptors. A valid anchor confirms the descriptor chain. A missing anchor does not prove the format is absent.

### 1.9 Media types

UDF appears on DVD, Blu-ray, and rewritable optical media. It also appears on some disk images that emulate optical discs for virtual machines.

An examiner identifies the media type before choosing tools. A hard disk image with a UDF volume may use a different partition layout. The volume start matters.

### 1.10 Revisions in practice

UDF 1.02 is common on early DVD media. UDF 2.00 and later support metadata partitions and improved writing.

An examiner records the revision. Tool support varies.

### 2.21 Closing and sequential writing

A disc may be closed so no more sessions can be added. An open disc may still accept writes.

An examiner checks whether the disc was closed. An open disc may hold a final session that was never finalized. The state is recorded.

### 2.22 VAT details

A virtual allocation table maps logical sectors to physical sectors. It is stored at the end of the volume on some media.

An examiner reads the VAT before interpreting extents. A stale VAT may describe an older state. The examiner records which VAT was used.

### 3.14 Earlier session discovery

An examiner checks the descriptor chain in each session. An earlier session may hold a different file set descriptor.

A file reachable in an earlier session may contain content no longer present elsewhere. It is a state, not a claim about a person. The session name belongs in the finding.

### 3.15 Timecode interpretation

UDF timestamps carry a timezone offset. An examiner decodes it and records the resulting UTC value.

If the offset is unusual, the examiner reports the raw value and the decoded value. A claim about human event time is not supported by either.

### 5.9 Acquisition planning

An optical disc is imaged with a write-protected drive where possible. The image includes all sessions.

The examiner records the drive, tool, version, and image hash. Read errors belong in the acquisition record with their sector numbers.

### 5.10 Limits of state evidence

UDF shows file states at points in time. It does not show people. A version is a state, not an action by a person.

An examiner reports states and alternatives. Correlation is needed for claims about people.

### 5.15 Descriptor disagreement

Two descriptor sets may disagree. Causes include damage, an interrupted write, and different session states.

An examiner records both sets with their sector locations. A silent choice of one set weakens the report.

### 5.16 Practical reporting example

A finding might state that a file entry at a given sector in a named session points to a listed extent. The hash of that extent is recorded with the sector location. A second entry under the same path in an earlier session has a different hash.

The observation is the pair of entries. The interpretation is that two versions exist. Alternatives include an ordinary edit and a backup operation. The report does not name a person.

### 5.17 Final checklist

Before reporting, an examiner checks the following.

- Is the revision recorded?
- Were all anchor locations checked?
- Were all sessions parsed?
- Were timestamps decoded with timezone noted?
- Was every extracted extent hashed?
- Are alternatives listed?

A negative answer means the report needs more work before it is released.

---

---

## 2. Technical Internals

### 2.1 Volume structure descriptors

Descriptors begin at sector 16. Each has an identifier and version. A volume structure descriptor identifies the volume as UDF.

An examiner reads descriptors in sequence. A missing or unknown descriptor type is recorded. Raw bytes are preserved for later review.

### 2.2 Anchor volume descriptor pointers

An AVDP points to the partition and logical volume descriptors. Copies appear at documented sector locations.

An examiner compares AVDP copies. A disagreement may indicate damage or different session states. The newest valid pointer is usually current. An older pointer can lead to an earlier session.

### 2.3 Partition descriptors

A partition descriptor records the partition number, start location, and length.

An examiner reads partitions before resolving file extents. A logical volume may span several partitions. Each partition has its own recorded start and length.

### 2.4 Logical volume descriptor

The logical volume descriptor records partition maps and the location of the file set descriptor.

An examiner follows it to the file set. A wrong map produces invalid offsets and misleading results.

### 2.5 File set descriptor

The file set descriptor points to the root directory file entry. It also records logical volume identifiers.

An examiner starts at the root entry to walk the directory tree. Every visited entry gets a recorded location.

### 2.6 File entries and allocation descriptors

A file entry records file identifiers, timestamps, size, and allocation descriptors. Allocation descriptors point to extents holding content.

An examiner reads the entry and then the extents. A short allocation descriptor may store inline data.

### 2.7 Timestamps

UDF timestamps are 12-byte structures. They record a type, a timezone offset, and date and time fields.

An examiner decodes the timezone offset. The value is recorded by software and does not prove a human event time.

### 2.8 Packet writing and versions

Packet writing appends new sessions. A new file version may be written to a new extent while the old version remains.

An examiner parses all sessions. Earlier versions can be recovered from old file entries.

### 2.9 Virtual allocation table

Some UDF variants use a virtual allocation table (VAT). It maps logical blocks to physical locations and supports rewriting on media that cannot overwrite in place.

An examiner reads the VAT before interpreting extents. A stale VAT points to older data.

### 2.10 Comparison table

The table below compares UDF and ISO 9660.

| Property | ISO 9660 | UDF |
|---|---|---|
| Descriptors | Start at block 16 | Start at block 16 with AVDP copies |
| Names | Restricted, extensions needed | Long names natively |
| Writing | Typically mastered once | Packet writing supported |
| Prior versions | Multisession only | Packet sessions commonly preserve versions |
| Revisions | Stable standard | Several revisions |

### 2.11 Analysis sequence

The diagram shows the parsing order.

```mermaid
flowchart TD
  A["Read volume descriptors at block 16"] --> B["Locate AVDP copies"]
  B --> C["Read partition descriptors"]
  C --> D["Read logical volume descriptor"]
  D --> E["Find file set descriptor"]
  E --> F["Parse root file entry"]
  F --> G["Walk directories and extents"]
  G --> H["Check earlier sessions"]
  H --> I["Hash and report with limits"]
```

The diagram starts with descriptors and anchors. Earlier sessions are checked last but are often the most valuable.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records descriptor types, sector numbers, partition identifiers, file entry locations, extent addresses, and timestamps.

### 3.2 Interpretation

Interpretation reconstructs the directory tree and versions. Multiple file entries for one path may represent revisions.

Interpretation must not claim who wrote a file. Descriptors and entries are produced by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This descriptor has this identifier and revision.
- This file entry points to these extents.
- These two entries describe the same path with different content.
- These timestamps are recorded.

Unsupported conclusions include the following.

- A named person wrote or changed the file.
- The recorded time is the exact time of a human action.
- An earlier version was deliberately preserved.

### 3.4 Artifact creation

Descriptors are written when a disc is formatted. File entries and extents are written when files are added. Packet writing appends sessions rather than overwriting.

### 3.5 Reliability and limitations

Reliability depends on complete imaging and revision support. A parser that reads only the last session misses versions.

Media damage can affect anchors. Redundant copies help.

### 3.6 Alternative explanations

Earlier versions have alternatives. They may come from packet writing, from a backup tool, or from repeated mastering. An examiner lists them.

### 3.7 Correlation

UDF findings combine with hash manifests and case records. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is parsing only one session. The second is ignoring AVDP copies. The third is assuming timestamps are human event times. The fourth is treating a VAT as content.

### 3.9 Worked scenario

An examiner finds a packet-written disc with two versions of a document. The current file entry points to a recent extent. An earlier session holds a different entry for the same path. Both entries are preserved in the image.

The examiner records descriptor values, session boundaries, entry locations, timestamps, and hashes.

Interpretation is limited. Two versions exist. Possible explanations include an ordinary edit and a rewrite by a backup tool. The examiner does not say who changed the document.

---

## 4. Practical Implementation

### 4.1 Command-line inspection

```bash
# Show UDF information from an image using udfinfo
udfinfo working/disc.img
```

Purpose: display volume descriptors and revision. Installation: udftools. Syntax: `udfinfo IMAGE`. Privileges: none. Expected output: descriptor fields. Interpretation: revision guides parsing. Limitation: tool availability varies.

### 4.2 Python: reading a volume descriptor

```python
#!/usr/bin/env python3
"""Read a UDF volume descriptor header."""
from pathlib import Path

IMAGE = Path("working/disc.img")
BLOCK = 2048

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(16 * BLOCK)
        descriptor = handle.read(BLOCK)
    identifier = descriptor[1:6].decode("ascii", errors="replace")
    version = descriptor[6]
    print(f"identifier={identifier} version={version}")

if __name__ == "__main__":
    main()
```

Objective: inspect the descriptor identifier. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 udf_descriptor.py`. Expected output: identifier and version. Interpretation: the identifier should match the documented value. Code validation: NOT_TESTED.

### 4.3 Python: scanning anchor pointers

```python
#!/usr/bin/env python3
"""Check documented sectors for AVDP signatures."""
from pathlib import Path

IMAGE = Path("working/disc.img")
BLOCK = 2048
SECTORS = [256, 512]

def main():
    with IMAGE.open("rb") as handle:
        for sector in SECTORS:
            handle.seek(sector * BLOCK)
            head = handle.read(8)
            print(sector, head[:4].decode("ascii", errors="replace"))

if __name__ == "__main__":
    main()
```

Objective: locate anchor pointers. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 udf_anchors.py`. Expected output: sector numbers and signatures. Interpretation: a missing anchor may be damaged. Code validation: NOT_TESTED.

### 4.4 Validation

Validate findings with a second tool. Record tool versions and image hashes. Confirm that all sessions were included.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline reads descriptors and file entries across images. It hashes content and flags paths with multiple versions.

### 5.2 Cross-source correlation

UDF findings combine with hash manifests and case documentation. Use path text for other domains.

### 5.3 Anti-forensic indicators

Indicators include many file versions, missing earlier sessions, and descriptors that disagree. These are observations. They do not identify who acted.

### 5.4 Research and validation

UDF revisions differ. A parser must be validated against samples from each revision used in a case. Validation results belong in the case record.

### 5.5 Additional limitations

UDF records structure, not people. Timestamps are recorded values. State these limits.

### 5.6 Reporting

A report states descriptor values, revision, anchors, session boundaries, entry locations, timestamps, hashes, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

The method section records the imaging tool, drive, image hash, parser version, and the number of sessions examined. A reader needs this context to judge completeness.

### 5.11 Practical workflow

An examiner often follows a sequence on UDF evidence.

1. Read the volume structure descriptor and note the revision.
2. Check all anchor pointer locations.
3. Read partition and logical volume descriptors.
4. Follow the file set descriptor to the root entry.
5. Parse directories and file entries.
6. Resolve allocation descriptors and extract content.
7. Check earlier sessions for prior versions.
8. Hash each version and record its session.
9. Write findings with alternatives.

Each step produces a record that another examiner can repeat.

### 5.12 Session comparison

Two sessions may describe the same path with different file entries. An examiner compares timestamps, sizes, and hashes.

A difference shows change. It does not show who made the change. The report names each session and records both hashes.

### 5.13 Metadata partition value

The metadata partition may hold older file entries after updates. An examiner parses it before concluding that no earlier version exists in the image.

A recovered entry from the metadata partition is a lead. Its source belongs in the notes.

### 5.14 Limits of version interpretation

A version shows a state of a file. It does not show why the state changed. A backup tool, an editor, and a user action can produce similar patterns.

An examiner reports versions and lists alternatives. Correlation with other sources is required.

### 2.12 Descriptor sequence details

Descriptors begin at sector 16 and continue until a terminating descriptor. Types include a volume structure descriptor, partition descriptors, and a logical volume descriptor.

An examiner reads the sequence and records each type. An unknown type is reported with its raw bytes rather than skipped.

### 2.13 Anchor locations

Anchor pointers appear at sector 256, sector 512, and near the end of the volume. Their placement gives redundancy.

An examiner checks each location. A valid pointer that differs from another may reflect an older session.

### 2.14 Partition maps

The logical volume descriptor holds partition maps. A map may describe one partition or several.

An examiner resolves maps before reading file entries. A missing partition makes some extents unreadable.

### 2.15 File entry types

A file entry may be a standard file entry or an extended file entry. The extended form carries more attributes and allocation descriptors.

An examiner checks which form is present. A parser that reads only the standard form misses extended data.

### 2.16 Allocation descriptor forms

Allocation descriptors may be short or long. A short descriptor can hold data inline for very small files.

An examiner reads inline data directly from the file entry. A long descriptor points to extents.

A file may have several allocation descriptors. An examiner reads all of them to assemble content. A missing descriptor produces a partial file.

### 2.23 Directory extent parsing

A directory extent holds identifier records. Each record gives a name and a file entry location.

An examiner parses records in order. A record with a deleted marker may still hold a name. That name is a lead.

### 2.24 Extended attributes

UDF supports extended attributes through special file entries. They may hold application metadata.

An examiner reads these entries when present. Values are raw bytes and need documented decoding. Guessing a layout is not acceptable.

### 2.25 Integrity and checksums

Some UDF revisions include checksums for descriptors. An examiner checks them where supported. A checksum detects change but does not authenticate data.

A mismatch suggests damage or change. It does not identify a person or prove intent.

### 3.16 Media damage

Optical media can develop scratches and read errors. An examiner records errors during imaging and repeats reads where appropriate.

A damaged anchor may be recovered from another location. A damaged file entry may require carving. Carving loses names and timestamps.

### 3.17 Cross-checking versions

An examiner compares versions by path, size, timestamp, and hash. A version with the same name but different content is a change.

The comparison is an observation. A claim about who made the change requires other evidence.

### 2.17 File identifier records

Directory extents hold file identifier records. Each record has an identifier, a file entry location, and length information.

An examiner parses records to build the directory tree. Deleted records may remain in a directory extent.

### 2.18 Timestamp structure

A UDF timestamp records a type, a timezone offset, and date and time fields. The timezone offset is stored with an encoding.

An examiner decodes the offset before reporting the time. A raw value without decoding is misleading. The decoded value is still a recorded value.

### 2.19 Metadata partition

Later UDF revisions support a metadata partition. It holds file entries and other metadata separately from data.

An examiner locates the metadata partition before parsing file entries. Missing it produces an empty file tree.

### 2.20 Transaction descriptors

A metadata partition may use transaction descriptors for safe updates. An examiner reads them to find the current metadata state. Older transactions may still be present.

Older states may remain. Those states can hold file entries for earlier versions.

### 3.10 Reliability of session evidence

Session evidence is strong when the image includes all recorded areas. A packet-written disc may hold many sessions.

An examiner records the exact number of sessions found. A tool that reads only the latest session misses earlier versions. The session count belongs in the method record.

### 3.11 Worked scenario with alternatives

Consider a rewritable disc with a document. The current file entry points to one extent. An older session holds a different version under the same path.

The examiner records descriptor values, partition maps, session boundaries, file entry locations, timestamps, and hashes for both versions.

Interpretation is limited. Two versions exist. Possible explanations include an ordinary edit, a backup operation, and a tool that rewrote the file.

The examiner does not say who changed it. The timestamps are reported as recorded values.

### 3.12 Deleted file entries

A deleted file entry may remain in a metadata partition or directory extent. An examiner searches for entries no longer referenced by the live tree.

A residual entry is a lead. It does not prove who removed the file. The entry location belongs in the notes.

### 3.13 Revision identification

The UDF revision affects structures. An examiner reads it from descriptors before choosing a parser.

A parser built for one revision may miss structures in another. The exact revision belongs in the method record with the parser version.

### 4.6 Python: scanning session boundaries

This script reads sector headers at candidate boundaries and reports descriptors it finds.

```python
#!/usr/bin/env python3
"""Scan candidate sectors for UDF descriptor identifiers."""
from pathlib import Path

IMAGE = Path("working/disc.img")
BLOCK = 2048
SECTORS = [16, 256, 512, 1024]

def main():
    with IMAGE.open("rb") as handle:
        for sector in SECTORS:
            handle.seek(sector * BLOCK)
            head = handle.read(8)
            identifier = head[1:6].decode("ascii", errors="replace")
            if identifier.isprintable():
                print(sector, identifier, head[6])

if __name__ == "__main__":
    main()
```

Objective: locate descriptor candidates. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 udf_scan.py`. Expected output: sector and identifier rows. Interpretation: a valid identifier confirms a descriptor. Code validation: NOT_TESTED.

### 4.7 Python: inventory with versions

```python
#!/usr/bin/env python3
"""Inventory extracted UDF session files with hashes."""
import csv
import hashlib
from pathlib import Path

SOURCE = Path("working/sessions")
OUTPUT = Path("reports/udf-inventory.csv")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    rows = []
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            stat = path.stat()
            rows.append({
                "path": str(path.relative_to(SOURCE)),
                "size": stat.st_size,
                "mtime": int(stat.st_mtime),
                "sha256": sha256_file(path),
            })
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0]))
        writer.writeheader()
        writer.writerows(rows)
    print(f"Wrote {len(rows)} rows")

if __name__ == "__main__":
    main()
```

Objective: build a repeatable inventory across sessions. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 udf_inventory.py`. Expected output: a count and a CSV file. Interpretation: the path includes the session folder. Code validation: NOT_TESTED.

### 4.5 Python: hashing extracted versions

```python
#!/usr/bin/env python3
"""Group extracted UDF files by SHA-256 to find versions."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/sessions")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    groups = defaultdict(list)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            groups[sha256_file(path)].append(str(path))
    for digest, paths in groups.items():
        if len(paths) > 1:
            print(digest, len(paths))

if __name__ == "__main__":
    main()
```

Objective: group identical content across sessions. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 udf_versions.py`. Expected output: hash and count lines. Interpretation: grouping is a lead. Code validation: NOT_TESTED.

### 5.7 Common errors

A frequent error is reading only the last session. Another is ignoring the metadata partition. A third is treating a timestamp as a human event time.

### 5.8 Reporting detail

A report states descriptor values, revision, anchors, partitions, session boundaries, entry locations, timestamps with timezone notes, hashes, tools, and alternatives. It states that versions show states, not people.

---

## Summary

UDF uses descriptors and anchor pointers to organize optical media. Packet writing can leave earlier versions of files. Parse all descriptors, anchors, and sessions. Hash every version and state limits on timestamps and intent. A version is evidence of an earlier state and nothing more.

---

## References

- [OSTA UDF specification](https://www.osta.org/technology/udf_about.htm) — Optical Storage Technology Association. Accessed 2026-11-27.
- [UDF file system documentation](https://www.kernel.org/doc/html/latest/filesystems/udf.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
