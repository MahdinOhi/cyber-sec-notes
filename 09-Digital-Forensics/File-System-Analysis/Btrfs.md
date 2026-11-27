---
title: Btrfs
aliases:
  - B-tree File System
  - Btrfs Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - linux
  - btrfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# Btrfs

> [!info]+ Key idea
>
> Btrfs is a copy-on-write file system built from checksummed B-trees. Subvolumes and snapshots preserve older versions. An examiner can find prior content in snapshots. The same design makes live metadata change often and complicates interpretation.

Btrfs, pronounced butter file system, is a Linux file system focused on fault tolerance and flexible storage. Its design emphasizes data integrity and flexible storage management. It supports snapshots, RAID, compression, and online repair. These features create distinctive artifacts for an examiner. This note explains its architecture and the forensic consequences.

Related notes include [[ext2-ext3-ext4]], [[Journaling]], and [[Filesystem-Recovery]].

---

## 1. Fundamentals

### 1.1 Definition

Btrfs is a copy-on-write file system that stores metadata and data in B-trees. Every metadata block has a checksum. Updates write new blocks and then switch pointers, so older versions may remain.

The file system manages multiple devices and supports subvolumes that behave like independent file trees.

### 1.2 Purpose

Btrfs was designed for reliability and flexibility. It detects corruption through checksums. It supports snapshots without copying data. It can pool devices with RAID-like behavior.

For forensics, the key features are snapshots, checksums, and retained older roots.

### 1.3 Historical context

Btrfs development began at Oracle and was contributed to Linux around 2009. It is now used by several distributions. The on-disk format continues to evolve.

An examiner records the format version and feature flags before parsing. A parser that ignores them may read fields incorrectly.

### 1.4 Terminology

A B-tree is a balanced tree structure used for all metadata.

Copy-on-write means updates go to new blocks rather than overwriting old ones.

A subvolume is an independent file tree inside the file system.

A snapshot is a subvolume that shares data with another at creation time.

A chunk maps logical addresses to physical devices.

### 1.5 A simple example

Consider a file modified on Btrfs. The file system writes new data blocks and a new metadata block. The tree root then points to the new blocks. The old blocks may remain until reclaimed.

If a snapshot existed before the change, the old version stays reachable through the snapshot. An examiner can recover the earlier content.

### 1.6 Why Btrfs matters in forensics

Btrfs preserves older data better than many file systems. Snapshots can contain prior versions of files. The examiner must understand subvolumes and snapshots to find them.

### 1.7 Volume layout

A Btrfs volume begins with a superblock at a fixed offset. It holds a magic value, generation numbers, and the addresses of core trees.

Trees include the chunk tree, root tree, extent tree, device tree, checksum tree, and file system tree. Each tree has a root block recorded in a parent structure.

### 1.8 Identifying Btrfs in an image

Identification starts with the superblock magic value at the documented offset. An examiner confirms identification with generation numbers and tree roots.

A wrong offset produces garbage. The examiner checks the documented offset before reading fields. Verification avoids false identification.

### 1.9 Why snapshots matter

Snapshots are the most forensically valuable Btrfs feature. They can hold older versions of files that were later changed or deleted. An examiner enumerates snapshots early in every examination.

A snapshot is not a backup by itself. It shares data through copy-on-write. Both the live subvolume and the snapshot are part of the same file system and share the same storage pool.

### 2.17 Tree node structure

A B-tree node holds keys and items. Keys identify objects and offsets. Items hold values such as file names or extent records.

An examiner parses nodes to reconstruct directories and file metadata. A node with stale items may hold deleted entries. Those entries are leads, not proof of who removed them.

### 2.18 Transaction commits

A transaction groups changes. When it commits, the file system writes new blocks and updates the superblock generation. A consistent state exists only after commit.

An examiner uses generation numbers to identify committed states. An interrupted transaction may leave inconsistent metadata. The examiner records the generation of each state.

### 3.14 Compression effects

Btrfs can compress file data. A compressed extent holds fewer physical bytes than the logical file size suggests. An examiner should not assume that allocated space equals file size.

Carving compressed data is harder because signatures may not be visible. Metadata is needed to locate and decompress it before analysis.

### 3.15 Deduplication effects

Btrfs supports deduplication that makes different files share extents. Two files with different names may have identical content backed by the same blocks.

An examiner uses extent back references to detect sharing. A matching hash supports the relationship. It does not prove one file was copied from the other or which came first.

### 5.10 Acquisition planning

Multi-device Btrfs requires imaging every device. Each image gets its own hash and record. The chunk tree is read from the combined set.

A single device from a RAID set may hold partial data. Attempting to parse it alone produces incomplete or wrong results. The report states how many devices were imaged.

### 5.11 Limits of version interpretation

A snapshot shows a state at creation time. It does not show who created it or when a person acted. It does not show why. A file difference between two snapshots shows change, not authorship.

An examiner reports the versions and lists alternatives. Correlation with logs is needed for statements about people.

---

---

## 2. Technical Internals

### 2.1 The superblock

The Btrfs superblock sits at a fixed offset near the start of the volume. It holds the magic value, generation, root addresses, device identifiers, and feature flags.

Multiple superblock copies exist across devices. An examiner compares them to detect damage. The copy with a valid high generation usually reflects the latest commit.

### 2.2 Core trees

The chunk tree maps logical addresses to physical devices and stripes. The root tree records subvolume roots. The extent tree tracks allocated extents. The checksum tree holds checksums for data and metadata. The file system tree holds files and directories.

An examiner navigates from the superblock to these trees. A damaged tree root limits analysis.

### 2.3 Copy-on-write behavior

Btrfs never overwrites metadata in place. An update writes new blocks and updates a parent pointer. The transaction completes when the superblock points to the new root.

Generation numbers record the transaction. An examiner uses them to order versions.

### 2.4 Subvolumes and snapshots

A subvolume is a tree with its own root and identifier. A snapshot is a subvolume created from another subvolume. At creation, both point to the same data blocks. Later changes diverge through copy-on-write.

An examiner enumerates all subvolumes early. A file may have an older version in a snapshot that is not mounted by default.

### 2.5 Checksums

Btrfs checksums metadata and optionally data. The checksum tree holds values keyed by logical address for each covered block. A mismatch indicates corruption or change.

A checksum is not authentication. It does not identify who changed data or when.

An examiner records the algorithm and the result for each relevant block. A match means consistency with a stored value. A mismatch means disagreement. Neither statement answers who acted.

### 2.6 RAID and multiple devices

Btrfs can span devices with RAID-like profiles. Metadata and data may be duplicated or striped. A single device image may not contain a complete file system or a recoverable set of extents.

An examiner images all devices and records the chunk tree layout.

### 2.7 Timestamps

Btrfs stores seconds and nanoseconds. Timestamps are recorded values affected by clock drift and timezone. They do not prove when a person acted. An examiner records the field and conversion rule.

### 2.8 Comparison table

The table below compares Btrfs with ext4.

| Property | ext4 | Btrfs |
|---|---|---|
| Design | Block groups with bitmaps | Copy-on-write B-trees |
| Snapshots | No native snapshots | Native subvolumes and snapshots |
| Checksums | Limited metadata checksums | Metadata and optional data checksums |
| Repair | fsck repairs in place | check is read-only by default |
| Multi-device | No native RAID | Native multi-device support |

### 2.9 Analysis sequence

The diagram shows the parsing order.

```mermaid
flowchart TD
  A["Read superblock"] --> B["Locate core trees"]
  B --> C["Read chunk tree"]
  C --> D["Enumerate subvolumes"]
  D --> E["Parse file system trees"]
  E --> F["Check extent and checksum trees"]
  F --> G["Extract snapshot versions"]
  G --> H["Hash and report with alternatives"]
```

The diagram starts with the superblock. The chunk tree is needed before data can be located on multiple devices.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the superblock generation, tree addresses, subvolume identifiers, extent addresses, checksum results, and tool version.

### 3.2 Interpretation

Interpretation reconstructs versions and changes. A file in a snapshot may be an older version. A generation number may order states.

Interpretation must not claim who caused changes. Btrfs records operations performed by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This subvolume contains this file.
- The checksum for this block matches or does not match.
- These two files share extents.
- These generation numbers have this order.

Unsupported conclusions include the following.

- A named person created the snapshot.
- The recorded time is the exact time of a human action.
- The change was intentional.

### 3.4 Artifact creation

Creating a file writes new blocks and updates trees. Modifying writes new blocks again. Snapshots create a new root that points to existing blocks. Deletion removes references without necessarily erasing data.

These operations are routine. They do not identify a person.

### 3.5 Reliability and limitations

Reliability depends on tool support and device completeness. Btrfs format changes over time. A parser must support the features in use.

Copy-on-write means old blocks survive. That helps recovery but complicates interpretation. Two copies of a file may be versions, not separate objects.

### 3.6 Alternative explanations

Shared extents have alternatives. They may come from a snapshot, a reflink copy, or identical content. A checksum mismatch may come from hardware error or change. Alternatives belong in the report.

### 3.7 Correlation

Btrfs findings combine with Linux logs and application artifacts. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is ignoring snapshots. The second is treating old blocks as current files. The third is imaging one device of a pool. The fourth is claiming that a checksum identifies an actor.

### 3.9 Worked scenario

An examiner finds a Btrfs volume with two subvolumes. A configuration file differs between them. The extents of the old version remain.

The examiner records subvolume identifiers, generation numbers, file paths, hashes, and checksum results.

Interpretation is limited. Two versions of a file exist. Possible explanations include a snapshot, a reflink copy, and independent files with similar content. The examiner does not say who created either version.

---

## 4. Practical Implementation

### 4.1 Btrfs tools

```bash
# List subvolumes read-only from an image
btrfs subvolume list working/mounted-copy
```

Purpose: enumerate subvolumes. Installation: btrfs-progs. Syntax: `btrfs subvolume list PATH`. Privileges: usually root to mount. Expected output: identifiers and paths. Interpretation: each subvolume may hold different versions. Limitation: use a working copy.

```bash
# Check a Btrfs image without modifying it
btrfs check --readonly working/image.dd
```

Purpose: report inconsistencies. Installation: btrfs-progs. Syntax: `btrfs check --readonly IMAGE`. Privileges: none. Expected output: a consistency report. Interpretation: findings guide further analysis. Limitation: never repair evidence.

### 4.2 Python: reading the superblock

```python
#!/usr/bin/env python3
"""Read selected Btrfs superblock fields."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")
OFFSET = 0x40

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(OFFSET)
        sb = handle.read(256)
    magic = sb[64:72]
    generation = struct.unpack_from("<Q", sb, 0x20)[0]
    print(f"magic={magic.decode('ascii', errors='replace')}")
    print(f"generation={generation}")

if __name__ == "__main__":
    main()
```

Objective: inspect the superblock. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 btrfs_super.py`. Expected output: magic and generation. Interpretation: offsets must match the format version. Code validation: NOT_TESTED.

### 4.3 Python: grouping shared content

```python
#!/usr/bin/env python3
"""Group extracted Btrfs files by SHA-256."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/extracted")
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

Objective: find identical content across subvolumes. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 btrfs_versions.py`. Expected output: hash and count lines. Interpretation: identical hashes do not prove which version is older. Code validation: NOT_TESTED.

### 4.4 Validation

Validate findings with a second parser. Record tool versions and image hashes. Image all devices before interpreting chunks.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline reads superblocks, enumerates subvolumes, and hashes files across snapshots. It records generation numbers and subvolume identifiers.

### 5.2 Cross-source correlation

Btrfs findings combine with Linux logs and process artifacts. Use path text for other domains.

### 5.3 Encrypted evidence

Full disk encryption may hide Btrfs structures. An examiner needs keys. See `04-Disk-Forensics/LUKS.md`.

### 5.4 Anti-forensic indicators

Indicators include many snapshots, unusual generation gaps, and checksum mismatches. These are observations. They do not identify who acted.

### 5.5 Research and validation

Btrfs format evolves. A parser must be validated against known samples. Validation belongs in the case record.

### 5.6 Additional limitations

Btrfs records operations, not people. Timestamps are recorded values. Old blocks may be versions, not current files. State these limits.

### 5.7 Reporting

A report states superblock values, subvolume identifiers, generation numbers, checksums, hashes, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

The method section records the acquisition method, image hashes for all devices, the Btrfs format version, and the parser version. It states whether any mount occurred and in what mode. This context supports review.

### 5.12 Practical workflow

An examiner often follows a sequence on Btrfs evidence.

1. Read the superblock and confirm the magic value.
2. Record generation numbers and feature flags.
3. Read the chunk tree and identify devices.
4. Enumerate subvolumes and snapshots.
5. Parse file system trees and record timestamps by field name.
6. Check extent relationships and checksums.
7. Extract candidate versions and hash them.
8. Correlate with logs and other sources.
9. Write findings with alternatives.

Each step produces a record that another examiner can repeat.

### 5.13 Timestamps and generations

Btrfs timestamps are recorded values with nanosecond fields. Generation numbers are structural counters. They are different kinds of evidence.

A generation orders file system states. A timestamp records what a clock reported. An examiner reports both by name and does not merge them into one claim. Each has its own limits. Clock drift affects timestamps but not generations.

### 5.14 Limits of structural evidence

Btrfs metadata shows states and relationships. It does not show people. A snapshot has a creator process, but the file system does not record a human identity.

The examiner states this limit. A report that lists versions and generations is strong. A report that claims authorship from those structures alone is not defensible.

### 2.10 Superblock generation numbers

The superblock records a generation number. It increases with each transaction. Tree roots also carry generation numbers.

An examiner uses generations to order states. A higher generation usually means a later state. That is a structural ordering, not proof of a human event time.

When several superblock copies disagree, the highest valid generation often identifies the most recent committed state. An examiner records the disagreement rather than silently choosing one.

### 2.11 Chunk tree mapping

The chunk tree maps logical addresses to physical devices. A logical address may map to a single device, a mirrored pair, or a striped set.

An examiner reads this tree before locating data. On a multi-device volume, a logical extent may span disks. The tree also records the redundancy profile. A single disk image may contain only fragments.

The chunk tree also records profiles such as single, duplicate, and RAID variants. The profile describes redundancy, not user intent.

### 2.12 Extent tree and back references

The extent tree records allocated extents. It also holds back references that identify which tree and object use an extent.

Back references help an examiner understand sharing. If two files reference the same extent, one may be a snapshot version or a reflink copy.

A damaged back reference limits the conclusion. The examiner states what the metadata supports.

Back references are structural records. They show which object owns an extent in the current tree state. They do not show when an object used it.

### 2.13 Checksum tree detail

The checksum tree stores values keyed by logical address. Each entry covers one block. The algorithm is recorded in the superblock.

A matching checksum means the data is consistent with the stored value. It does not prove the data is original. A mismatch means the data and value disagree. Causes include hardware faults and change.

### 2.14 Subvolume identifiers

Each subvolume has an identifier and a root tree. The root tree holds the files and directories of that subvolume.

An examiner enumerates subvolumes before parsing files. A file path is meaningful only within a subvolume. Two paths in different subvolumes may hold different versions of the same document. The examiner records the subvolume with every path.

### 2.15 Snapshot mechanics

Creating a snapshot writes a new root tree that points to existing extents. No data is copied at that moment. Later changes use copy-on-write for the changed blocks.

An examiner can compare snapshots to find versions. Files with the same name but different content may represent changes over time.

A snapshot is a structural object. Its existence does not show who created it, when a person acted, or why it was made.

### 2.16 Reflink copies

Btrfs supports reflink copies that share extents like snapshots but create ordinary files. Two files may look independent while sharing blocks.

An examiner detects sharing through extent back references. A matching hash alone is not enough to prove a reflink relationship. The same bytes can arise in other ways.

### 3.10 Reliability of version evidence

Version evidence is strong when metadata is intact. Generation numbers order states. Extent back references show sharing. Snapshot roots show preserved versions.

Reliability falls when devices are missing or trees are damaged. An examiner states which devices were imaged and which trees were readable.

### 3.11 Worked scenario with alternatives

Consider a Btrfs volume with two subvolumes. A spreadsheet exists in both. The versions differ. The files share some extents and differ in others. Generation numbers show one subvolume was created after the other.

The examiner records subvolume identifiers, generation numbers, extent addresses, hashes, and checksum results.

Interpretation is limited. Two versions of a document exist. Possible explanations include a snapshot, a reflink copy, and two independently created files with similar content.

The examiner does not say who edited the document or when a person acted. Correlation with logs is required.

### 3.12 Deleted data in copy-on-write

Deletion in Btrfs removes references. Blocks may remain until reclaimed. A deleted file may still exist in an older snapshot.

An examiner checks snapshots before carving. A file reachable through a snapshot is stronger evidence than a carved fragment because names and metadata survive with the content.

### 3.13 Mount state and changes

Mounting Btrfs read-write can change metadata. Background tasks may write trees. An examiner mounts working copies read-only where possible.

Live acquisition records the mount state. Image-based acquisition avoids changes to evidence.

### 3.16 Scrubbing and repair effects

Btrfs scrub reads data and metadata and checks checksums. It can repair from redundant copies. An examiner records whether scrubbing ran before acquisition.

A scrub may change physical blocks and update checksums. An image taken afterward reflects the scrubbed state. That is normal maintenance, not evidence of a person's action.

### 3.17 Free space and residue

Freed extents may hold old data until reused. On spinning disks, residue can persist. On solid-state drives, TRIM may erase it quickly.

An examiner records media type as a limitation. A free extent is a place to search, not proof of empty space.

### 4.7 Python: hashing checksum-style inventories

This script groups files by hash to support version comparison across snapshots.

```python
#!/usr/bin/env python3
"""Group extracted files by SHA-256 for Btrfs version review."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/extracted")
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

Objective: group identical content across versions. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 btrfs_hash_groups.py`. Expected output: hash and count lines. Interpretation: grouping is a lead. Code validation: NOT_TESTED.

### 4.5 Python: listing subvolume directories

This script walks a prepared directory of subvolumes and lists files with hashes.

```python
#!/usr/bin/env python3
"""Inventory files across Btrfs subvolume directories."""
import csv
import hashlib
from pathlib import Path

SOURCE = Path("working/subvolumes")
OUTPUT = Path("reports/btrfs-inventory.csv")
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

Objective: create an inventory across subvolumes. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 btrfs_inventory.py`. Expected output: a count and a CSV file. Interpretation: paths include subvolume names. Code validation: NOT_TESTED.

### 4.6 Python: comparing versions

```python
#!/usr/bin/env python3
"""Find files with the same name but different hashes across subvolumes."""
from collections import defaultdict
import hashlib
from pathlib import Path

SOURCE = Path("working/subvolumes")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    by_name = defaultdict(list)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            by_name[path.name].append((str(path), sha256_file(path)))
    for name, entries in by_name.items():
        hashes = {value for _, value in entries}
        if len(hashes) > 1:
            print(name, len(entries))

if __name__ == "__main__":
    main()
```

Objective: find name matches with different content. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 btrfs_compare.py`. Expected output: names with version counts. Interpretation: different hashes mean different bytes. Code validation: NOT_TESTED.

### 5.8 Common errors

A frequent error is ignoring subvolumes. Another is treating shared extents as proof of a snapshot. A third is imaging one device of a multi-device volume. A fourth is using a checksum as authentication.

### 5.9 Reporting detail

A report states superblock values, generation numbers, subvolume identifiers, extent relationships, checksums, hashes, tools, and alternatives. It states that a generation orders states but does not identify a person.

---

## Summary

Btrfs uses copy-on-write checksummed B-trees. Subvolumes and snapshots preserve older versions. Parse the superblock and core trees first. Image all devices. State limits on timestamps and intent. Snapshots and generations describe states, not the people who caused them.

---

## References

- [Btrfs Documentation](https://btrfs.readthedocs.io/) — Btrfs community. Accessed 2026-11-27.
- [Linux kernel Btrfs documentation](https://www.kernel.org/doc/html/latest/filesystems/btrfs.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
