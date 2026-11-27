---
title: HFS Plus
aliases:
  - HFS+
  - Mac OS Extended
tags:
  - digital-forensics
  - file-system-analysis
  - macos
  - hfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# HFS Plus

> [!info]+ Key idea
>
> HFS Plus stores metadata in B-tree files, including a catalog that maps names to records. It records forks, Finder information, and timestamps based on a 1904 epoch. Timestamp interpretation requires care because the stored values do not carry a timezone.

HFS Plus, also called Mac OS Extended, was the main Apple file system before APFS and remains common on legacy media. It still appears on older disks, images, and external media. An examiner who understands its B-trees can recover rich metadata. This note explains the architecture and the forensic consequences.

Related notes include [[APFS]], [[Directory-Entries]], and [[File-Timestamps]].

---

## 1. Fundamentals

### 1.1 Definition

HFS Plus is a B-tree based file system. It stores file and folder records in a catalog file. It stores additional extent records in an extents overflow file and attributes in an attributes file.

A file has a data fork and may have a resource fork. Finder information records type codes and creator codes.

### 1.2 Purpose

HFS Plus replaced the original Hierarchical File System. It supported larger volumes, Unicode names, and better allocation. Journaled HFS Plus added crash recovery.

### 1.3 Historical context

HFS Plus appeared with Mac OS 8.1 in 1998. It served as Apple's default file system until APFS arrived in 2017. A case-sensitive variant called HFSX exists.

An examiner identifies the variant from the volume header signature.

### 1.4 Terminology

A fork is a data stream attached to a file. The data fork holds normal content. The resource fork holds structured resources.

The catalog file is a B-tree holding file and folder records.

The extents overflow file is a B-tree holding additional extent records.

An allocation block is the unit of allocation.

A node is a fixed-size unit in a B-tree file.

### 1.5 A simple example

Consider a document on an HFS Plus volume. The catalog holds a file record with the name, size, timestamps, and first extents. Finder information holds a type code.

The data fork holds the document. A resource fork may hold a preview. If the file needs more than eight extents, the rest are in the extents overflow file. This split is a defining feature of the file system.

Deleting the file removes the catalog record. The data blocks may remain until reused. A residual copy of the record may still exist in catalog node slack.

### 1.10 Journaled variant

Journaled HFS Plus adds a journal to the base file system. The journal records metadata transactions before they are committed.

An examiner identifies the variant from the volume header. A journal provides additional context but wraps quickly on a busy volume. It does not record file content.

### 1.6 Why HFS Plus matters in forensics

Many older Mac systems and external disks use HFS Plus. It preserves Finder metadata that can show how files were presented to users. Its catalog survives in residual nodes.

### 1.7 Volume layout

An HFS Plus volume has reserved space at the start. The volume header sits at offset 1024. It holds a signature, block size, allocation counts, and locations of special files.

Special files include the allocation file, extents overflow file, catalog file, attributes file, and startup file.

### 1.8 Identifying HFS Plus

Identification starts with the signature at offset 1024. The signature distinguishes standard HFS Plus from HFSX. An examiner confirms with the volume header fields.

A tool that mounts the volume may change metadata. Image-level parsing avoids that risk.

A disk image may contain several partitions. The examiner identifies the HFS Plus partition before reading the header at offset 1024. That offset is relative to the volume start.

### 1.9 Partition offsets

An HFS Plus volume usually starts inside a partition. The partition offset must be added to every volume offset. An examiner records the partition table and the volume start.

A wrong offset produces invalid header values. The examiner validates the signature before parsing.

### 2.19 Header validity

The volume header contains a checksum-like field. An examiner checks it when supported by the tool. A mismatch suggests damage or an inconsistent write.

Backup header information may help recovery. The examiner records which header was used.

### 2.20 Catalog node slack

Space at the end of a catalog node may hold residual records. A record that was removed may still be present there.

An examiner inspects node slack when a name is missing from the live catalog. A residual record is a lead. It does not prove who removed the entry.

### 2.21 File identifiers

Each file and folder has a catalog identifier. An examiner uses the identifier to join records across B-trees. A thread record maps an identifier to a path.

Identifiers may be reused after deletion. A stale record with a reused identifier can mislead. The examiner checks timestamps and other fields.

### 3.14 Deleted file recovery

Recovery starts with a deleted catalog record. The examiner reads its extents and allocation state. If the blocks are still available, content may be extracted.

A record without extents may require carving. Carving loses the name and timestamps. A recovered record with extents is stronger.

### 3.15 Finder metadata value

Finder information can show how a file was presented on a desktop. It may reveal a custom icon or a label.

That metadata is supplied by software and users. It does not prove who set it. An examiner reports the field and its source.

### 5.10 Conversion to APFS

Many Mac systems migrated from HFS Plus to APFS. An old image may contain both. An examiner identifies each volume before analysis. A volume may also hold a HFS Plus container nested inside an APFS volume.

Migration may preserve names and content but change metadata. Timestamps and identifiers may differ. The report states which file system produced each finding.

### 5.11 Limits of B-tree evidence

A B-tree shows current and residual records. It does not show the sequence of changes unless a journal exists. A residual record shows a past state, not who caused it.

The examiner reports the structure and stops short of claims about people. Correlation with logs is required.

## 2. Technical Internals

### 2.1 The volume header

The volume header begins with a signature. Common signatures indicate standard HFS Plus and the case-sensitive HFSX variant. The header records the allocation block size, total blocks, free blocks, and the locations of special files.

An examiner reads the header first. A wrong block size shifts all later offsets and corrupts the parse.

### 2.2 Allocation file

The allocation file is a bitmap. Each bit represents an allocation block. A set bit means the block is in use.

Deleting a file clears bits while data may remain. An examiner compares bitmap state with actual content.

### 2.3 Catalog file

The catalog file is a B-tree with 512-byte nodes. It holds folder records, file records, and thread records.

A folder record describes a directory. A file record holds metadata and up to eight extents. A thread record links a name to a folder or file identifier.

An examiner parses the catalog to enumerate files and folders. Deleted records may remain in nodes.

### 2.4 Extents overflow file

A file needing more than eight extents stores the rest in this B-tree. Entries are keyed by fork type and file identifier.

An examiner must check this file for large or fragmented files. Ignoring it produces incomplete content. A small file may still have overflow extents after heavy fragmentation.

### 2.5 Attributes file

The attributes file stores named attributes and ACLs. It is a B-tree like the catalog.

An examiner reads it for extended metadata. Some attributes record origin information. Values are raw bytes and need documented decoding.

### 2.6 Forks and Finder information

A file has a data fork and a resource fork. Finder information includes type and creator codes and flags.

Type and creator codes are four-character identifiers. They describe the application and document type. They are metadata supplied by software, not proof of origin by a person.

### 2.7 Timestamps

HFS Plus timestamps count seconds since 1904-01-01. The stored value does not carry a timezone. Many interpretations treat the value as local time.

Mac systems historically stored time in local form. An examiner records the timezone assumption. Clock drift also applies.

### 2.8 Journaling

Journaled HFS Plus records metadata transactions. The journal helps recovery after a crash. It wraps and may lose older events.

### 2.9 Comparison table

The table below summarizes HFS Plus artifacts.

| Artifact | Structure | Survives deletion | Main value |
|---|---|---|---|
| Volume header | Fixed offset 1024 | Until overwrite | Layout and signatures |
| Catalog file | B-tree nodes | Often | Names and metadata |
| Extents overflow | B-tree nodes | Often | Additional extents |
| Allocation file | Bitmap | Updated on delete | Allocation state |
| Attributes file | B-tree nodes | Often | Named attributes |

### 2.10 Analysis sequence

The diagram shows the parsing order.

```mermaid
flowchart TD
  A["Read volume header at offset 1024"] --> B["Identify variant and block size"]
  B --> C["Locate special files"]
  C --> D["Parse catalog B-tree"]
  D --> E["Parse extents overflow"]
  E --> F["Read allocation bitmap"]
  F --> G["Extract forks and hash"]
  G --> H["Interpret times with timezone limits"]
  H --> I["Report with alternatives"]
```

The diagram starts with the volume header. The block size and special file locations guide every later step.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the volume header values, node numbers, record identifiers, raw timestamps, and hashes. Tool and version belong in the record. Exact node numbers matter because nodes are small and reused often.

### 3.2 Interpretation

Interpretation reconstructs files and folders from catalog records. Residual records may show deleted names. Extents may show content.

Interpretation must not claim who created or deleted a file. Records are written by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This catalog record has this name and identifier.
- These extents point to these blocks.
- These timestamps are recorded.
- This attribute has this value.

Unsupported conclusions include the following.

- A named person created the file.
- The recorded time is the exact time of a human action.
- The file type code shows intent.

### 3.4 Artifact creation

Creating a file writes catalog records and allocation bits. Writing may add extents. Deleting removes records and clears bits. Residual node bytes may remain.

These operations are routine. They do not identify a person.

### 3.5 Reliability and limitations

Reliability depends on intact B-tree nodes and correct time interpretation. A node may be partially overwritten. Timestamps lack timezone information.

Access time behavior varies. An examiner records the platform and mount state for every observation involving time.

### 3.6 Alternative explanations

A residual catalog record may come from deletion or from a node split. A timestamp mismatch may come from clock drift or timezone error. A type code may come from the application or from a template.

### 3.7 Correlation

HFS Plus findings combine with macOS logs and application artifacts. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is ignoring the extents overflow file. The second is assuming timestamps are UTC. The third is treating type codes as identity. The fourth is missing residual catalog records.

### 3.9 Worked scenario

An examiner finds an HFS Plus volume from an older Mac. A catalog node holds a deleted file record with a name and metadata. The first eight extents are in the record. Additional extents are in the overflow file.

The examiner records node numbers, identifiers, extents, timestamps, and hashes.

Interpretation is limited. A file with that name existed. Its content may be recoverable. The examiner does not say who deleted it. Timestamps are reported with a timezone caveat.

---

## 4. Practical Implementation

### 4.1 Command-line tools

```bash
# List HFS Plus files including deleted entries from an image
fls -r -d -o 2048 working/image.dd
```

Purpose: enumerate catalog entries. Installation: The Sleuth Kit. Syntax: `fls -r -d -o OFFSET IMAGE`. Privileges: none. Expected output: names with addresses. Interpretation: deleted entries are leads. Limitation: support depends on tool version.

### 4.2 Python: reading the volume header

```python
#!/usr/bin/env python3
"""Read selected HFS Plus volume header fields."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(1024)
        header = handle.read(512)
    signature = header[:2].decode("ascii", errors="replace")
    block_size = struct.unpack_from(">I", header, 40)[0]
    total_blocks = struct.unpack_from(">I", header, 44)[0]
    print(f"signature={signature}")
    print(f"block_size={block_size}")
    print(f"total_blocks={total_blocks}")

if __name__ == "__main__":
    main()
```

Objective: inspect the volume header. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hfs_header.py`. Expected output: labeled values. Interpretation: HFS Plus fields are big-endian. Code validation: NOT_TESTED.

### 4.3 Python: decoding the 1904 timestamp

```python
#!/usr/bin/env python3
"""Decode an HFS Plus timestamp from the 1904 epoch."""
import datetime as dt

EPOCH = dt.datetime(1904, 1, 1, tzinfo=dt.timezone.utc)

def decode(value):
    return EPOCH + dt.timedelta(seconds=value)

def main():
    sample = 3_600_000_000
    print(decode(sample).isoformat())

if __name__ == "__main__":
    main()
```

Objective: convert a recorded timestamp. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hfs_time.py`. Expected output: an ISO string shown as illustrative. Interpretation: the value has no timezone in the format. Code validation: NOT_TESTED.

### 4.4 Validation

Validate findings with a second parser. Record tool versions and image hashes. Confirm that extents overflow was parsed.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline reads volume headers, parses catalogs, and extracts forks across images. It hashes content and records node numbers.

### 5.2 Cross-source correlation

HFS Plus findings combine with macOS logs and application artifacts. Use path text for other domains.

### 5.3 Encrypted evidence

FileVault may hide HFS Plus structures. An examiner needs keys. See `04-Disk-Forensics/Full-Disk-Encryption.md`.

### 5.4 Anti-forensic indicators

Indicators include cleared catalog records, unusual type codes, and timestamp clustering. These are observations. They do not identify who acted.

### 5.5 Research and validation

HFS Plus is well documented. Tool support still varies. Validation with known samples belongs in the case record.

### 5.6 Additional limitations

HFS Plus records operations, not people. Timestamps lack timezone information. State these limits.

### 5.7 Reporting

A report states header values, node numbers, record identifiers, extents, timestamps with timezone caveats, hashes, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

### 2.11 B-tree node structure

Each B-tree file is divided into fixed-size nodes, usually 512 bytes. A node has a header, a map of free space, and records. The header identifies the node type and level.

Leaf nodes hold actual records. Internal nodes hold keys and child pointers. The header node describes the tree. An examiner reads it first to learn node size and record layout.

An examiner parses nodes to enumerate records. A node that was freed may still hold old records. Those records are residual evidence.

### 2.12 Catalog record types

A folder record holds the name, identifier, creation time, modification time, and other folder metadata. A file record holds the same plus size and extents. A thread record maps an identifier back to a name and parent.

An examiner joins file records to thread records to reconstruct full paths. A file record without a thread may still be recoverable through a residual entry. An examiner records the identifier even when the path is unknown.

### 2.13 Extents in detail

A file record holds up to eight extents directly. Each extent records a starting allocation block and a block count. Larger or fragmented files use the extents overflow file.

An examiner checks both locations. A file that appears small may still have overflow extents.

Deleted files may leave extent records intact. That supports recovery when the catalog record survives.

### 2.14 Allocation block sizing

Allocation block size is recorded in the volume header. It is typically a multiple of 512 bytes. A larger block size wastes more space in slack but reduces metadata.

An examiner computes block offsets from the start of the volume plus the partition offset recorded in the partition table. A wrong offset shifts all reads.

Slack at the end of a final block may hold old data. That is a residue source. Its contents are unconstrained by the current file.

### 2.15 Resource forks

The resource fork holds structured resources such as icons and interface elements. It is separate from the data fork but shares the file record.

An examiner extracts both forks. A resource fork may hold information not visible in the data fork. Each fork gets its own hash in the report.

Some copy methods drop resource forks. The examiner records the acquisition and extraction method.

### 2.16 Finder information

Finder information holds type and creator codes, flags, and location. A type code describes the document type. A creator code identifies the application.

These codes are metadata supplied by software. They do not prove who created a file or when. An examiner records them as observations and lists alternatives.

### 2.17 Unicode names

HFS Plus stores names in Unicode. Names are normalized for comparison. An examiner decodes names with the correct encoding and preserves the raw bytes.

A tool that mishandles normalization may report a different string. Raw bytes are preserved so decoding can be repeated later with a corrected method.

### 2.18 Case sensitivity

Standard HFS Plus is case-insensitive. HFSX is case-sensitive. The volume header signature identifies the variant. Two volumes with the same names may behave differently.

An examiner records the variant first. Name comparisons and searches behave quite differently between them.

### 3.10 Reliability of catalog evidence

Catalog evidence is strong when nodes are intact. A file record provides name, identifier, times, and extents. A thread record provides the path.

Reliability falls when nodes are overwritten. Residual records are leads, not complete objects.

### 3.11 Worked scenario with alternatives

Consider an HFS Plus volume from an old external disk. A catalog node contains a deleted file record. The name and first extents are intact. The allocation bitmap marks the blocks as free. The data still holds a document.

The examiner records the node number, record identifier, extents, timestamps, and hash.

Interpretation is limited. A file with that name existed. Its content may be recoverable. Possible explanations include user deletion, application cleanup, and a rename that left a residual record.

The examiner does not say who deleted the file. Timestamps are reported with a timezone caveat.

### 3.12 Journal interpretation

Journaled HFS Plus records metadata transactions. A journal entry may describe a change to the catalog.

The journal wraps. An examiner acquires the image before relying on it. A journal entry is a record of an operation, not proof of a person.

### 3.16 Allocation consistency

The allocation bitmap shows which blocks are in use. A file record may point to a block marked free after deletion. That mismatch is expected.

A block marked used with no file record may indicate a hidden or lost object. It may also indicate stale metadata. An examiner carves the block and validates any recovered content.

### 3.17 Name comparison

A deleted name in node slack can be compared with the live catalog. A name that exists only in slack may represent a deleted file.

The examiner avoids claiming intent. Software removes files routinely. A residual name is a lead for further analysis. It is not a statement about intent.

### 3.13 Time interpretation details

HFS Plus stores seconds since 1904. The value does not carry a timezone. Apple systems historically used local time.

An examiner records the assumed timezone and the resulting uncertainty. If the timezone is unknown, the value stays labeled as recorded local time. A silent conversion creates a systematic error.

Clock drift affects these values as any system clock. Cross-device correlation needs a tolerance.

### 4.5 Python: catalog record inventory

This script reads a prepared text export of catalog records and lists names with identifiers.

```python
#!/usr/bin/env python3
"""List catalog records from a prepared HFS Plus export."""
from pathlib import Path

EXPORT = Path("reports/catalog-export.txt")

def main():
    for number, line in enumerate(EXPORT.read_text(
            encoding="utf-8", errors="replace").splitlines(), 1):
        if "\t" in line:
            name, ident = line.split("\t", 1)
            print(f"{number}\t{name}\t{ident}")

if __name__ == "__main__":
    main()
```

Objective: organize catalog records for review. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hfs_catalog.py`. Expected output: numbered records. Interpretation: the export format depends on the tool. Code validation: NOT_TESTED.

### 5.8 Common errors

A frequent error is ignoring the extents overflow file. Another is treating 1904 times as UTC. A third is assuming case-insensitivity on HFSX. A fourth is treating type codes as identity.

### 5.9 Reporting detail

A report states header values, node numbers, record identifiers, extents, forks, timestamps with timezone caveats, hashes, tools, and alternatives. It states that codes and times do not identify a person.

### 5.12 B-tree slack as evidence

Node slack is one of the most useful HFS Plus artifacts. When a record is removed, the key and data may stay in the node until new records overwrite that space. An examiner searches slack for names and identifiers that no longer appear in the live catalog.

A record in slack is weaker than a live record. It may be incomplete. It may refer to an identifier that has been reused. The examiner validates the name against other artifacts before reporting it as a finding.

A residual record should be reported with its node number and byte offset. That detail lets a reviewer locate the same bytes.

### 5.13 Practical workflow

An examiner often follows a sequence on HFS Plus evidence.

1. Read the volume header and confirm the signature.
2. Record allocation block size and special file locations.
3. Parse the catalog B-tree and enumerate live records.
4. Search node slack for residual names.
5. Parse the extents overflow file for large files.
6. Read the allocation bitmap and compare with content.
7. Extract data and resource forks and hash them.
8. Interpret timestamps with an explicit timezone caveat.
9. Correlate with logs and write findings with alternatives.

Each step produces a record that another examiner can repeat.

### 5.14 Fork handling in practice

A copy tool may preserve only the data fork. The resource fork can be lost. An examiner records which extraction method was used.

When a resource fork is important, the examiner uses a method that preserves both forks. The result is hashed and documented separately from the data fork.

### 5.15 Volume header fields

The volume header also records the number of files and folders, the free block count, and the location of the journal. These values describe current state.

An examiner compares them with parsed counts. A mismatch may indicate damage or an incomplete parse. The mismatch is a finding, not an error to hide.

### 5.16 Limits of structural evidence

HFS Plus structures show object state. They do not show people. A catalog record shows a name and times. It does not show who created the file.

The examiner reports structure and interpretation separately. Correlation with logs and other sources is needed before making a statement about a person.

---

## Summary

HFS Plus stores metadata in B-tree files. The catalog maps names to records. Extents overflow holds additional extents. Timestamps use a 1904 epoch without a timezone. Parse the header, then catalogs, overflow, and allocation. State limits on time and intent.

---

## References

- [Apple HFS Plus documentation](https://developer.apple.com/library/archive/documentation/Darwin/Reference/ManPages/man5/hfs.5.html) — Apple. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [HFS Plus specification](https://developer.apple.com/library/archive/technotes/tn/tn1150.html) — Apple. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
