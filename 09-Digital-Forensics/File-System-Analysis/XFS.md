---
title: XFS
aliases:
  - XFS File System
  - XFS Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - linux
  - xfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# XFS

> [!info]+ Key idea
>
> XFS is a 64-bit journaling file system built from repeated allocation groups. Each group has its own free-space and inode B-trees. XFS uses extents and delayed allocation for data placement. Its structures are efficient but require specialized tools and methods for forensic parsing.

XFS began at Silicon Graphics and is now a mainstream Linux file system. It is common on enterprise servers and large storage. Its design reflects a focus on scale. An examiner who meets XFS needs different tools and methods from ext family analysis. This note explains the architecture and the forensic consequences.

Related notes include [[ext2-ext3-ext4]], [[Journaling]], and [[Inodes]].

---

## 1. Fundamentals

### 1.1 Definition

XFS is a journaling file system that divides the volume into allocation groups. Each group manages its own space and inodes. Metadata is organized in B+trees.

The design supports large volumes and parallel operations. Multiple processors can work on different groups at once. That parallelism is a performance feature, not evidence of multiple users.

### 1.2 Purpose

XFS was created for high performance and large scale. It supports very large files and volumes. Extent-based allocation reduces fragmentation. Delayed allocation groups writes into fewer extents.

### 1.3 Historical context

XFS appeared in the 1990s from Silicon Graphics. It was ported to Linux and merged into the mainline kernel. It is now a default choice on several Linux distributions.

The on-disk format is documented in the XFS documentation. Examiners consult the current documentation before writing parsers.

### 1.4 Terminology

An allocation group is a self-contained region with its own structures.

A B+tree is a balanced tree where leaves are linked for range scans.

An extent is a contiguous range of blocks.

An inode is a metadata object for a file or directory.

The log is the metadata journal.

### 1.5 A simple example

Consider a large file written to XFS. The file system delays allocation and then assigns a few large extents. The inode points to those extents. A free-space B-tree records which blocks remain available.

Deleting the file frees its extents. The inode may be marked free. The B-trees are updated. The log records the transaction.

### 1.6 Why XFS matters in forensics

XFS is widespread on Linux servers. It has different artifacts from ext. General ext tools do not parse it. An examiner must use XFS-aware tools and understand allocation groups.

### 1.7 Volume layout

An XFS volume begins with allocation group zero. Its superblock is at the very start of the volume. The magic value identifies XFS and confirms the volume start.

Each allocation group contains a superblock, free-space B+trees, an inode B-tree, and allocation bitmaps. This repetition gives redundancy and supports parallel access.

### 1.8 Identifying XFS in an image

Identification starts with the first four bytes of the volume. XFS uses a documented magic value. An examiner confirms identification with the superblock fields and group layout.

A tool that reports the wrong file system type will apply wrong structures. The examiner verifies the type from multiple fields before parsing inodes.

### 1.9 External logs

XFS can use an external log device. The log may live on a separate disk. An image of the data volume alone then lacks the log.

The examiner records whether the log was internal or external. An external log must be imaged and correlated separately with its own hash. This is an acquisition planning issue.

### 2.17 Sparse files

XFS supports sparse files where logical holes are not backed by allocated blocks. An inode may record a large logical size with few extents. An examiner should not assume that file size equals allocated space.

Sparse files matter in recovery. A carved range may be mostly zeros. That is expected for a sparse file and is not evidence of deliberate erasure.

### 2.18 Real-time devices

Older XFS configurations could use a real-time device for data. This splits metadata and data across devices. An examiner must image both.

Modern configurations rarely use this feature. The superblock records whether it is present. An examiner checks before assuming data lives in the main volume.

### 3.14 Deleted inode recovery

A deleted inode may stay in the inode table until reused. The inode B-tree marks it free. Metadata fields may remain intact.

Recovery starts by locating the inode table block. The examiner reads the raw inode and checks timestamps and extents. A matching directory entry or log record strengthens the finding.

The recovered inode is evidence of an object's earlier state. It does not show who deleted it.

### 5.10 XFS metadumps

The `xfs_metadump` tool creates a metadata-only copy of a volume. It is smaller than a full image. It supports sharing metadata for analysis.

A metadump does not contain file content. An examiner uses it for structural review, not content recovery. The tool version and options belong in the record.

### 5.11 Limitations of metadata-only analysis

A metadata dump shows structure but not data. A finding about names and times is possible. A finding about content is not.

An examiner states which source produced each finding. Mixing a metadump with a full image in one report requires clear labels.

### 5.15 Practical workflow

An examiner often follows a sequence on XFS evidence.

1. Read the primary superblock and confirm the magic value.
2. Record group size, block size, and group count.
3. Compare group superblocks for consistency.
4. Locate inode and free-space trees.
5. Parse inodes and record timestamps by field name.
6. Walk extents and extract content.
7. Parse directories in all three formats.
8. Examine the log and correlate with inodes.
9. Hash every object and write findings with alternatives.

Each step produces a record. The record supports review and repetition.

### 5.16 Limits of structural findings

XFS structures show state, not intent. A deleted inode shows that an object is no longer active. It does not show who removed it. A log transaction shows a metadata operation. It does not identify an actor.

The examiner records structure and stops short of claims about people. Correlation with logs and other sources is required for stronger statements.

---

---

## 2. Technical Internals

### 2.1 The superblock

The XFS superblock records the block size, allocation group size, group count, inode size, log location, and feature flags. It sits at the start of allocation group zero.

Each allocation group has a superblock copy. An examiner compares them to detect damage.

### 2.2 Allocation groups

Allocation groups divide the volume into equal regions. Each group has its own free-space management and inode allocation.

The group structure helps forensic analysis. A damaged group may not affect others. An examiner can analyze groups independently.

### 2.3 Free-space B+trees

XFS uses B+trees to track free space. One tree indexes free extents by block number. Another indexes them by length. These support different allocation strategies.

An examiner reads the trees to determine allocation state. A block marked free may still hold old data.

### 2.4 Inode B+tree

Each group has an inode B-tree that tracks allocated and free inodes. Inode numbers are 64-bit values. They encode the group and offset.

An examiner decodes an inode number to find its group. This helps locate metadata quickly.

### 2.5 Inodes

XFS inodes are typically 512 bytes. They hold mode, ownership, timestamps, size, extent information, and flags.

Small files may store data inline in the inode. Larger files use extents. The extent map may be stored in the inode or in B-tree blocks.

### 2.6 Extents and delayed allocation

XFS records file data as extents. Delayed allocation means the file system waits before deciding where to write. This groups related writes into contiguous extents.

For forensics, extents are useful when they survive. Deletion may free extents without erasing data. An examiner can still carve content. A cleared extent map removes that advantage.

### 2.7 Directories

XFS directories have several formats. A short directory stores entries directly in the inode. A block directory uses single blocks. A node directory uses B+trees.

An examiner handles each format differently. A tool that supports only one format will miss entries. The inode records the format, so the examiner checks it before parsing each directory.

### 2.8 The log

The XFS log records metadata transactions. It supports crash recovery. The log is a circular region with a defined format.

The log wraps. Older transactions are lost. An examiner acquires the image before relying on log content.

### 2.9 Comparison table

The table below compares XFS with ext4.

| Property | ext4 | XFS |
|---|---|---|
| Allocation unit | Block groups | Allocation groups |
| Free-space structure | Bitmaps | B+trees |
| Inode size | Typically 256 bytes | Typically 512 bytes |
| Mapping | Extents | Extents |
| Journal | JBD2 | XFS log |
| Directory format | Linear and htree | Short, block, and node |

### 2.10 Analysis sequence

The diagram shows the parsing order.

```mermaid
flowchart TD
  A["Read superblock at group zero"] --> B["Identify group size and count"]
  B --> C["Locate group structures"]
  C --> D["Parse free-space B-trees"]
  D --> E["Locate inode B-tree"]
  E --> F["Parse inodes and extents"]
  F --> G["Read directory formats"]
  G --> H["Examine log"]
  H --> I["Report with alternatives"]
```

The diagram starts with the superblock. A wrong group size breaks group localization.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the allocation group number, block addresses, inode numbers, raw fields, and tool version.

### 3.2 Interpretation

Interpretation reconstructs objects and allocation. Free extents with intact data suggest deletion or reuse. Log transactions may describe recent changes.

Interpretation must not claim who caused changes. XFS records operations performed by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This inode has these fields and extents.
- These blocks are marked free or used.
- This log transaction exists.
- This directory entry names this inode.

Unsupported conclusions include the following.

- A named person created or deleted the file.
- The recorded time is the exact time of a human action.
- The deletion was intentional.

### 3.4 Artifact creation

Creating a file allocates an inode and extents. Writing may delay allocation. Deleting frees extents and updates B-trees and the log. Renaming changes directory entries without moving the inode.

These operations are routine. They do not identify a person.

### 3.5 Reliability and limitations

Reliability depends on tool support and group integrity. A damaged group may make part of the volume unreadable. Backup superblocks help. An examiner records which groups were readable and which required backup structures.

Delayed allocation means the on-disk layout may not reflect write order. An examiner should not infer sequence from physical position.

### 3.6 Alternative explanations

A free extent with data may come from deletion, from a partially completed write, or from a repair. A log transaction may describe a normal operation. Alternatives belong in the report. An examiner lists at least two for each finding.

### 3.7 Correlation

XFS findings combine with Linux logs and application artifacts. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is applying ext tools to XFS. The second is ignoring allocation groups. The third is treating physical position as write order. The fourth is claiming that a timestamp proves a human action.

### 3.9 Worked scenario

An examiner finds an XFS volume from a Linux server. A deleted inode has intact extents. The free-space B-tree marks those extents as free. The log holds a transaction with a matching inode number.

The examiner records group numbers, block addresses, inode fields, and log details. Content is extracted and hashed.

Interpretation is limited. A file existed and its space was freed. Possible explanations include user deletion, application cleanup, and a rename. The examiner does not say who acted.

---

## 4. Practical Implementation

### 4.1 XFS tools

```bash
# Print XFS superblock information from an image
xfs_db -r -c 'sb 0' -c 'p' working/image.dd
```

Purpose: inspect the superblock. Installation: xfsprogs. Syntax: `xfs_db -r -c COMMAND IMAGE`. `-r` opens read-only. Privileges: none for image input. Expected output: superblock fields. Interpretation: group size and block size guide later steps. Limitation: command syntax is specific to xfs_db.

```bash
# Check an XFS image without modifying it
xfs_repair -n working/image.dd
```

Purpose: report inconsistencies. Installation: xfsprogs. Syntax: `xfs_repair -n IMAGE`. `-n` means no modifications. Privileges: none. Expected output: a report of issues. Interpretation: findings guide further analysis. Limitation: never run without `-n` on evidence.

### 4.2 Python: reading the XFS superblock

```python
#!/usr/bin/env python3
"""Read selected XFS superblock fields."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")

def main():
    with IMAGE.open("rb") as handle:
        sb = handle.read(264)
    magic = sb[:4].decode("ascii", errors="replace")
    block_size = struct.unpack_from("<I", sb, 4)[0]
    data_blocks = struct.unpack_from("<Q", sb, 8)[0]
    ag_blocks = struct.unpack_from("<Q", sb, 24)[0]
    ag_count = struct.unpack_from("<I", sb, 40)[0]
    print(f"magic={magic} block_size={block_size}")
    print(f"data_blocks={data_blocks}")
    print(f"ag_blocks={ag_blocks} ag_count={ag_count}")

if __name__ == "__main__":
    main()
```

Objective: extract superblock values. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 xfs_super.py`. Expected output: labeled values. Interpretation: magic should be XFSB. Code validation: NOT_TESTED.

### 4.3 Python: decoding an inode number

```python
#!/usr/bin/env python3
"""Decode an XFS inode number into group and offset fields."""
def decode(inode_number, ag_inode_bits=25, ag_blocks=1_000_000):
    group = inode_number >> ag_inode_bits
    offset = inode_number & ((1 << ag_inode_bits) - 1)
    return group, offset

def main():
    sample = 33_554_432
    print(decode(sample))

if __name__ == "__main__":
    main()
```

Objective: show inode number decomposition. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 xfs_inode_number.py`. Expected output: group and offset values. Interpretation: bit widths depend on the superblock. Code validation: NOT_TESTED.

### 4.4 Validation

Validate findings with `xfs_db` and a second parser. Record tool versions and image hashes. Never repair evidence images.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline reads superblocks, groups, inodes, and directories across images. It groups objects by hash and records group numbers for every object.

### 5.2 Cross-source correlation

XFS findings combine with Linux logs and process artifacts. Use path text for other domains.

### 5.3 Encrypted evidence

Full disk encryption may hide XFS structures. An examiner needs keys or a mounted volume. See `04-Disk-Forensics/LUKS.md`.

### 5.4 Anti-forensic indicators

Indicators include damaged group superblocks, unusual free-space patterns, and log gaps. These are observations. They do not identify who acted.

### 5.5 Research and validation

XFS format details change with features. A parser must be validated against known samples. Validation belongs in the case record.

### 5.6 Additional limitations

XFS records operations, not people. Timestamps are recorded values. Physical layout does not prove write order. State these limits.

### 5.7 Reporting

A report states superblock values, group numbers, inode fields, extents, log findings, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

The method section records the acquisition method, the image hash, the XFS version, the parser version, and whether the log was internal or external. It states whether any repair was attempted on a working copy. A reader needs this context to judge the findings.

### 5.12 File system feature flags

XFS feature flags indicate which structures are present. A parser that does not understand a flag may misread the volume. An examiner reads flags from the superblock before parsing.

Feature flags also help date a volume. A format created by an older kernel may lack newer features. That is a technical observation about format, not about a person.

### 5.13 Timeline considerations

XFS timestamps are recorded values. They use seconds and nanoseconds based on Unix time. An examiner converts to UTC and records the rule.

Clock drift on a server can shift values. Logs from other systems may use different clocks. Correlation requires a tolerance. See [[Timeline-Reconstruction]].

### 5.14 Cross-volume correlation

A large server may use several XFS volumes. A file on one volume may relate to a log on another. An examiner records volume identifiers, mount points, and acquisition times.

Correlation across volumes depends on consistent naming and time normalization. The examiner states which volumes were available. A missing volume limits what can be concluded.

### 2.11 Allocation group internals

Each allocation group repeats key structures. It has a superblock, free-space block and length B+trees, an inode B-tree, and free-space and inode bitmaps. The superblock in each group records group-specific values.

The repetition is useful during acquisition analysis. If group zero is damaged, another group's superblock can supply global values such as block size. An examiner compares group superblocks before choosing a source for recovery.

Group size is chosen at format time. A small volume may have only one group. A large volume may have many. The group count appears in the primary superblock and is repeated in group copies.

### 2.12 Free-space B+tree details

The free-space B+tree keyed by block number supports allocation that preserves locality. The tree keyed by extent length supports finding space for large writes. Leaves in a B+tree are linked, which supports range scans.

An examiner reads these trees to learn which blocks are free. The trees are metadata and can be damaged. A tool that ignores them may misreport allocation.

A free block may still hold old content. XFS does not erase data on free. The examiner compares tree state with raw bytes.

A B+tree node that is no longer referenced may still contain old keys. Those keys can reveal previously allocated extents. An examiner treats them as stale metadata, not as current allocation.

### 2.13 Inode allocation details

Inode numbers are 64-bit values. Their layout encodes an allocation group number and an offset within that group. The exact bit widths depend on format parameters recorded in the superblock.

The inode B-tree tracks which inode numbers are in use. A deleted inode may be marked free in the tree while its metadata remains in the inode table until reuse.

An examiner uses the inode number to locate the group. This reduces search time on large volumes. The group number also appears in log records, which helps correlation.

### 2.14 Directory format transitions

A small directory starts in short form, with entries stored directly in the inode. When it grows, XFS converts it to a block directory. Larger directories use node form with B+trees.

An examiner must handle all three forms. A tool that only reads short form misses entries in large directories. A tool that assumes node form misreads small ones.

Deleted entries may remain in any form. In node form, stale entries may survive in tree nodes.

### 2.15 Log format considerations

The XFS log is circular. It records metadata transactions with sequence numbers. Recovery replays transactions to bring metadata to a consistent state.

An examiner reads the log to find recent changes. The log does not record file content. It records metadata operations. That distinction limits what a log can prove.

A log that wrapped can no longer show older events. The examiner acquires the image promptly when log evidence matters.

A log record is a metadata operation. It may name an inode without naming the file. The examiner resolves the inode number to a name through directory structures. That resolution may fail if the name was deleted.

### 2.16 Timestamps

XFS stores seconds and nanoseconds for timestamps. The fields are based on Unix time. Conversion requires correct interpretation of the seconds and nanoseconds fields.

Timestamps are recorded values. Clock drift and timezone affect them. They do not prove when a person acted. An examiner records the field name and conversion rule for every reported time.

### 3.10 Reliability of XFS evidence

Reliability depends on three factors. The parser must support the XFS version and features. The group structures must be intact. The log must still hold the events of interest.

A tool that does not support a newer feature may misread structures. An examiner validates tools against known samples and records the result.

### 3.11 Worked scenario with alternatives

Consider a large XFS volume from a server. A file has been deleted. Its inode is marked free in the inode B-tree. The extents are marked free. The data still contains a database table. The log holds a transaction that mentions the inode number.

The examiner records the group number, inode number, extent addresses, and log transaction details. Content is extracted and hashed.

Interpretation is limited. A file existed and its space was freed. Possible explanations include user deletion, application cleanup, a scheduled job, and a file system repair.

The examiner does not conclude that a person deleted the file. Correlation with logs is required.

### 3.12 Physical layout and write order

XFS delayed allocation means the physical placement of extents does not reflect the order in which an application wrote data. An examiner should not use block position as a timeline.

Timeline evidence comes from timestamps and log records. Physical adjacency may show allocation efficiency, not human activity. This is a common error in filesystem interpretation.

### 3.13 Repair effects

Running xfs_repair without the no-modify flag changes the target. It rebuilds structures and may move data. An examiner uses only read-only mode on evidence.

If a repair already ran on the live system before acquisition, the image reflects the repaired state. The report states that fact.

### 4.5 Python: listing group superblocks

```python
#!/usr/bin/env python3
"""Read the magic value at each expected group superblock offset."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")
BLOCK_SIZE = 4096
AG_BLOCKS = 1_000_000
AG_COUNT = 4

def main():
    with IMAGE.open("rb") as handle:
        for group in range(AG_COUNT):
            offset = group * AG_BLOCKS * BLOCK_SIZE
            handle.seek(offset)
            head = handle.read(4)
            print(group, offset, head.decode("ascii", errors="replace"))

if __name__ == "__main__":
    main()
```

Objective: verify group superblock locations. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 xfs_groups.py`. Expected output: group numbers, offsets, and magic strings. Interpretation: values are illustrative. Code validation: NOT_TESTED.

### 4.6 Python: inventory with hashes

```python
#!/usr/bin/env python3
"""Inventory extracted XFS files with size, times, and hash."""
import csv
import hashlib
from pathlib import Path

SOURCE = Path("working/extracted")
OUTPUT = Path("reports/xfs-inventory.csv")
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
                "name": path.name,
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

Objective: build a repeatable inventory. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 xfs_inventory.py`. Expected output: a count and a CSV file. Interpretation: times describe extracted copies. Code validation: NOT_TESTED.

### 5.8 Common errors

A frequent error is applying ext tools to XFS. Another is using block position as write order. A third is running repair without no-modify mode. A fourth is ignoring allocation groups. A fifth is claiming that a log transaction identifies a person.

### 5.9 Reporting detail

A report states superblock values, group numbers, inode numbers, extents, log findings, tools, and alternatives. It states that physical position is not a timeline. It separates observation from interpretation.

---

## Summary

XFS uses allocation groups with free-space and inode B+trees. It stores data in extents and journals metadata. Parse the superblock first, then groups, inodes, and directories. Never repair evidence images. State limits on timestamps, write order, and intent. Group structure and log content must be read with the correct version in mind.

---

## References

- [XFS Documentation](https://www.kernel.org/doc/html/latest/filesystems/xfs/index.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [XFS Wiki](https://xfs.wiki.kernel.org/) — XFS community. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
