---
title: ext2 ext3 ext4
aliases:
  - Extended File System
  - ext4 Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - linux
  - ext4
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# ext2, ext3, and ext4

> [!info]+ Key idea
>
> The ext family divides a volume into block groups with bitmaps, inode tables, and data block areas. ext3 adds a journal for metadata consistency. ext4 adds extents, nanosecond times, and directory indexing. Deletion clears link counts and may zero extent trees, which changes the recovery strategy.

The extended file systems are the main Linux file systems. ext2 is still seen on small partitions and boot areas. ext3 and ext4 are widespread on Linux systems. This note explains the architecture and the forensic artifacts. Deeper details appear in [[ext4-Superblocks-and-Block-Groups]], [[ext4-Inodes-and-Extents]], and [[ext4-Directory-Entries-and-Journaling]].

Related fundamentals include [[Inodes]], [[Journaling]], and [[File-Timestamps]].

---

## 1. Fundamentals

### 1.1 Definition

The ext family stores files through inodes and block maps. An inode holds metadata and pointers to the data blocks that hold content. Directory entries map names to inode numbers within the volume.

The volume is divided into block groups. Each group has its own bitmaps and inode table. This design keeps related structures close together.

### 1.2 Variants

ext2 has no journal at all.

ext3 adds a journal for metadata consistency.

ext4 adds extents, larger inode structures, directory indexing, and nanosecond timestamp precision.

An examiner identifies the variant from the superblock feature flags.

### 1.3 Historical context

ext2 appeared in the early 1990s. ext3 appeared in 2001 as a journaled extension. ext4 appeared in 2008 to support larger volumes and better performance.

The family is backward compatible in many ways. An ext4 driver can often mount ext2 and ext3 volumes. Forensic tools must still interpret the correct feature set. A wrong interpretation changes inode layout and timestamp fields.

### 1.4 Terminology

A block is the unit of allocation. Common sizes are 1024, 2048, and 4096 bytes.

A block group is a repeating unit with bitmaps, an inode table, and data blocks.

An inode is a metadata record for one object.

A directory entry maps a name to an inode number.

An extent is a contiguous range of blocks recorded as a start and length.

A journal records metadata transactions.

### 1.5 A simple example

Consider a small text file on ext4. Its inode records size, times, ownership, and an extent tree. The extent tree points to one or more contiguous block ranges. The directory entry in a parent directory holds the name and inode number.

Deleting the file sets a deletion time, reduces the link count to zero, and frees blocks in the bitmap. The inode may remain until reused. The extent tree may be cleared.

### 1.6 Why ext matters in forensics

ext file systems dominate Linux systems. They are common in servers, desktops, embedded devices, and Android partitions. An examiner must understand inodes, block groups, and journals to interpret evidence.

### 1.7 Volume layout

An ext volume begins with a boot area. The superblock sits at offset 1024 from the volume start. It holds the magic value, block size, block counts, inode counts, feature flags, and journal information.

Block groups follow. Each group has a group descriptor, block bitmap, inode bitmap, inode table, and data blocks.

Backup superblocks appear at the start of some groups. They allow recovery from primary superblock damage. An examiner records which copy was used.

### 1.8 Boot area and partition considerations

The first kilobyte of an ext volume is reserved for boot code. An examiner reads the superblock at offset 1024 rather than at zero. A tool that looks at offset zero will not find it.

This detail matters when a volume starts inside a partition. The partition offset must be added to every file system offset. An examiner records the partition table and the volume start together.

### 1.9 Mount state and evidence

Mount options affect which metadata changes. A file system mounted with no access time updates will not record reads. A file system mounted read-only will change nothing.

An examiner records acquisition method and mount state. Live acquisition may change access metadata. Image-based acquisition avoids that risk.

### 2.17 Orphan list

Ext4 maintains an orphan list for inodes that are being deleted. It helps the file system finish cleanup after a crash. An inode on the orphan list may hold partial deletion state.

An examiner who finds an orphan inode should record it. The state may explain why an inode has a zero link count but intact pointers. It is a file system artifact, not a statement about a person.

### 3.13 File system checks

A file system check may rebuild structures and move files to `lost+found` for review. It may clear inconsistent metadata. An image taken after a check reflects the repaired state.

An examiner records whether checks ran. If recovery actions occurred on a working copy, those actions are documented. Original evidence is never repaired.

### 4.8 Python: scanning directory blocks for deleted entries

```python
#!/usr/bin/env python3
"""Report directory entries whose inode number is zero."""
import struct
from pathlib import Path

BLOCK = Path("working/dir-block.bin")

def main():
    data = BLOCK.read_bytes()
    offset = 0
    while offset + 8 <= len(data):
        inode, length, name_len = struct.unpack_from("<IHH", data, offset)
        if length == 0:
            break
        if inode == 0:
            name = data[offset + 8:offset + 8 + name_len]
            print(name.decode("utf-8", errors="replace"))
        offset += length

if __name__ == "__main__":
    main()
```

Objective: find entries with a cleared inode number. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 deleted_dirent.py`. Expected output: names shown as illustrative text. Interpretation: a zero inode number often indicates deletion, but other causes are possible. Code validation: NOT_TESTED.

---

---

## 2. Technical Internals

### 2.1 The superblock

The superblock is the control structure. It records the total block and inode counts, free counts, block size, blocks per group, inodes per group, feature flags, and the journal inode number.

Feature flags tell the examiner which variant and features are present. A flag for extents indicates ext4. A flag for a journal indicates ext3 or ext4.

### 2.2 Block groups and descriptors

Block groups repeat across the volume. The group descriptor table holds the locations of bitmaps and inode tables for each group.

An examiner reads descriptors to locate structures. A wrong block size shifts every offset and produces invalid results. Backup superblocks and descriptors help validate.

### 2.3 Inodes

An ext2 or ext3 inode is 128 bytes. An ext4 inode is typically 256 bytes. The inode holds mode, ownership, size, timestamps, link count, block count, and block pointers.

Ext4 adds creation time and nanosecond timestamp fields in the extra space. These fields require interpretation with the correct inode size.

### 2.4 Block pointers

ext2 and ext3 use direct and indirect block pointers. Twelve direct pointers address the first blocks. Single, double, and triple indirect pointers address larger files.

ext4 replaces this scheme with an extent tree for most files. The tree holds headers, index nodes, and extent leaves. Each extent records a logical start, a length, and a physical start.

### 2.5 Implications of extents

Extents improve performance and change forensics. A contiguous file needs only a few extent records. A carved file from an extent-based system may be easier to reconstruct when extents survive.

On deletion, ext4 may clear the extent tree. That makes recovery harder than on ext2, where indirect pointers often survive. An examiner records the variant before choosing a recovery method.

### 2.6 Directory entries

An ext2 directory entry holds an inode number, entry length, name length, file type, and name. Entries are packed into blocks.

ext4 adds directory indexing through hashed B-trees called htree. The index speeds lookup. Deleted entries may remain in blocks or in hash node slack.

### 2.7 Timestamps

ext stores modification, access, and change times. ext4 adds creation time. Nanosecond fields extend precision.

Change time records metadata changes. It is not creation time. Creation time is available on ext4 when the inode extra fields are present.

Clock drift and timezone affect interpretation. See [[File-Timestamps]].

A journal transaction is a record of a metadata change. It does not establish the time a person acted. An examiner correlates journal events with logs before making a statement about sequence.

### 2.8 The journal

ext3 and ext4 use the journaling block device (JBD2). The journal records metadata transactions. It helps restore consistency after a crash.

The journal wraps. Older transactions are overwritten. An examiner acquires the image before relying on journal content. A busy system may retain only a short window.

### 2.9 Comparison table

The table below compares the three variants.

| Property | ext2 | ext3 | ext4 |
|---|---|---|---|
| Journal | No | Yes | Yes |
| Inode size | 128 bytes | 128 bytes | Typically 256 bytes |
| Block mapping | Indirect pointers | Indirect pointers | Extents |
| Timestamps | Seconds | Seconds | Nanoseconds plus creation |
| Directory index | Linear | Linear | Optional htree |

### 2.10 Analysis sequence

The diagram shows the parsing order.

```mermaid
flowchart TD
  A["Read superblock at offset 1024"] --> B["Check feature flags"]
  B --> C["Read group descriptors"]
  C --> D["Locate inode tables"]
  D --> E["Parse inodes and times"]
  E --> F["Parse extents or indirect pointers"]
  F --> G["Read directory entries"]
  G --> H["Examine journal"]
  H --> I["Report with alternatives"]
```

The diagram starts with the superblock. Feature flags decide how every later structure is interpreted.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the superblock values, feature flags, inode number, raw fields, block addresses, and offsets. Tool and version belong in the record.

### 3.2 Interpretation

Interpretation reconstructs objects and changes. A link count of zero with a deletion time suggests deletion. Surviving indirect pointers suggest ext2 or ext3 content. A cleared extent tree suggests ext4 deletion.

Interpretation must not claim who caused changes. Inodes are written by file system code.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This inode has these times, size, and link count.
- This directory entry names this inode.
- The extent tree points to these blocks.
- A journal transaction exists at this offset.

Unsupported conclusions include the following.

- A named person deleted the file.
- The recorded time is the exact time of a human action.
- The deletion was intentional.

### 3.4 Artifact creation

Creating a file allocates an inode, writes directory entries, sets bitmap bits, and records data block locations. Writing updates modification time and block pointers. Deleting sets deletion time, clears the link count, and frees blocks.

These operations are routine. They do not identify a person.

### 3.5 Reliability and limitations

Reliability depends on inode reuse and extent clearing. A reused inode holds a new object. A cleared extent tree removes the map to data.

The journal helps but wraps quickly. Access time updates may be disabled by mount options. Creation time is absent on older variants. Creation time is absent on older variants.

### 3.6 Alternative explanations

A zero link count may come from deletion or from an incomplete write. A missing extent tree may come from deletion or from metadata damage. A timestamp mismatch may come from clock drift or timezone error.

### 3.7 Correlation

ext findings combine with logs, memory artifacts, and application data. Use path text for other domains. Linux logs in `08-Log-Analysis/` are especially useful.

### 3.8 Common mistakes

The first mistake is treating change time as creation time. The second is assuming extents survive deletion. The third is ignoring feature flags. The fourth is missing backup superblocks. The fifth is claiming that an inode proves a person's action.

### 3.9 Worked scenario

An examiner finds an inode with link count zero and a deletion time. The file system is ext4. The extent tree is cleared. The inode still holds size and timestamps.

The examiner records the inode number, raw fields, and directory entry remnants. Journal transactions are examined for matching events.

Interpretation is limited. A file existed and is no longer linked. The data may be harder to recover because the extent tree is gone. Possible explanations include user deletion, application cleanup, and a rename that recreated the file.

The examiner does not say who deleted the file or when a person acted.

---

## 4. Practical Implementation

### 4.1 Superblock inspection

```bash
# Show superblock details from an image with The Sleuth Kit
fsstat -o 2048 working/image.dd
```

Purpose: read superblock and feature flags. Installation: The Sleuth Kit. Syntax: `fsstat -o OFFSET IMAGE`. Privileges: none. Expected output: file system type, block size, and counts. Interpretation: feature flags identify the variant. Limitation: a damaged primary superblock may require a backup.

### 4.2 Debugfs

```bash
# Open an image read-only with debugfs and show an inode
debugfs -R 'stat <42>' working/image.dd
```

Purpose: inspect inode fields. Installation: e2fsprogs. Syntax: `debugfs -R COMMAND IMAGE`. Privileges: none when opening an image. Expected output: times, size, blocks, and extents. Interpretation: values are recorded by the file system. Limitation: use read-only mode on evidence copies.

### 4.3 Python: reading the superblock

```python
#!/usr/bin/env python3
"""Read selected ext superblock fields."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(1024)
        sb = handle.read(1024)
    inodes = struct.unpack_from("<I", sb, 0)[0]
    blocks = struct.unpack_from("<I", sb, 4)[0]
    log_block_size = struct.unpack_from("<I", sb, 24)[0]
    blocks_per_group = struct.unpack_from("<I", sb, 32)[0]
    magic = struct.unpack_from("<H", sb, 56)[0]
    print(f"inodes={inodes} blocks={blocks}")
    print(f"block_size={1024 << log_block_size}")
    print(f"blocks_per_group={blocks_per_group}")
    print(f"magic={magic:#x}")

if __name__ == "__main__":
    main()
```

Objective: extract key superblock values. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 ext_super.py`. Expected output: labeled values. Interpretation: magic value 0xEF53 indicates an ext file system. Code validation: NOT_TESTED.

### 4.4 Python: decoding ext timestamps

```python
#!/usr/bin/env python3
"""Decode an ext timestamp with optional nanoseconds."""
import datetime as dt

def decode(seconds, nanos=0):
    base = dt.datetime.fromtimestamp(seconds, tz=dt.timezone.utc)
    return base + dt.timedelta(microseconds=nanos // 1000)

def main():
    sample = decode(1_700_000_000, 123_456_789)
    print(sample.isoformat(timespec="microseconds"))

if __name__ == "__main__":
    main()
```

Objective: show timestamp precision handling. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 ext_time.py`. Expected output: an ISO string shown as illustrative. Interpretation: nanoseconds are reported as microseconds because Python datetime resolution is microsecond. Code validation: NOT_TESTED.

### 4.5 Python: directory entry scan

```python
#!/usr/bin/env python3
"""Scan an ext directory block for entries."""
import struct
from pathlib import Path

BLOCK = Path("working/dir-block.bin")

def main():
    data = BLOCK.read_bytes()
    offset = 0
    while offset + 8 <= len(data):
        inode, length, name_len = struct.unpack_from("<IHH", data, offset)
        if length == 0:
            break
        name = data[offset + 8:offset + 8 + name_len]
        print(inode, name.decode("utf-8", errors="replace"))
        offset += length

if __name__ == "__main__":
    main()
```

Objective: list names in a directory block. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 ext_dirent.py`. Interpretation: inode zero may indicate a deleted entry. Code validation: NOT_TESTED.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline parses superblocks, group descriptors, inodes, and directory entries across images. It records inode numbers and feature flags. Journal transactions are parsed separately.

### 5.2 Cross-source correlation

ext findings combine with Linux logs and process artifacts. Use path text for other domains.

### 5.3 Encrypted evidence

Full disk encryption can hide ext structures. An examiner needs keys or a mounted volume. See `04-Disk-Forensics/LUKS.md`.

### 5.4 Anti-forensic indicators

Indicators include cleared extent trees, zeroed inodes, uniform timestamps, and missing journal content. These are observations. They do not identify who acted.

### 5.5 Research and validation

Feature flags change. A parser must support the flags present in the image. Validation with known samples belongs in the case record.

### 5.6 Additional limitations

ext records operations, not people. Timestamps are recorded values. An examiner states limits and alternatives.

### 5.7 Reporting

A report states superblock values, feature flags, inode numbers, raw fields, block addresses, journal findings, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

The method section names the acquisition method, the image hash, the parser version, and whether any working-copy repair was performed. It states which backup superblock was used if the primary was damaged. This context supports review.

### 5.10 Understanding ext timestamps

Ext stores three common times plus creation on ext4. Modification time records content writes. Change time records metadata changes. Access time records reads when updates are enabled. Creation time records when the inode was created where supported.

An examiner reports each field by name. Writing all four as one generic time creates confusion. Timezone conversion applies to all of them. Clock drift affects all of them.

A timestamp is a stored value. It does not show who wrote the file. See [[Timestamp-Analysis-Lab]] for practice with these fields.

### 5.11 Recovery strategy by variant

Recovery strategy follows the variant. On ext2, indirect pointers often survive deletion. On ext3, the journal may hold older metadata. On ext4, extent trees may be cleared but journal transactions and backups may help.

An examiner chooses the method after identifying the variant. A method that works on ext2 may fail on ext4. The report states which method was used and why.

### 2.11 Group descriptor contents

Each group descriptor records the block number of the block bitmap, the inode bitmap, and the inode table. It also records free block and free inode counts and the number of used directories.

An examiner uses descriptors to navigate the volume. The counts are hints. The authoritative state comes from the bitmaps.

A damaged descriptor can misdirect a parser. Backup descriptors in other groups can help recover. An examiner compares descriptors across groups before trusting one.

A group descriptor table that points outside the volume is a clear sign of damage. The examiner stops and uses a backup rather than forcing a parse. Forcing a parse produces results that look valid but are wrong.

### 2.12 Inode fields in detail

An inode records the file mode, user identifier, group identifier, size, access time, modification time, change time, deletion time, link count, block count, and flags.

The block count is measured in 512-byte sectors even when the file system block size is larger. An examiner converts carefully to avoid size errors.

Ext4 inodes add creation time, nanosecond timestamp extensions, and extent tree fields. The inode size from the superblock determines where those fields appear. A parser that assumes 128 bytes misses them. The correct inode size is therefore a prerequisite for timestamp analysis.

### 2.13 Extent tree structure

An extent tree begins with a header in the inode. The header records depth and a count of entries. When the file is small, the header holds extents directly.

When the file is large, the header points to index nodes. Index nodes point to leaf nodes. Leaf nodes hold extent records with logical start, length, and physical start.

An examiner walks the tree from the root. A damaged node breaks the chain. The file may still be partially recoverable through the remaining extents.

### 2.14 Indirect pointers in ext2 and ext3

Older variants use a fixed set of pointers. Twelve direct pointers address the first blocks. A single indirect pointer addresses a block of pointers. Double and triple indirect pointers add two and three levels.

Recovery is often easier on these variants. Pointer blocks may survive deletion even when the inode is marked deleted. An examiner reads them before resorting to carving. An examiner reads the pointer blocks directly.

### 2.15 Directory entry details

An ext directory entry has a fixed header followed by a name. The header holds the inode number, total entry length, name length, and file type.

When a file is deleted, the inode number is set to zero in many implementations. The name and entry length may remain. The entry length lets a parser skip to the next entry.

Ext4 hash trees place entries in a different order. An examiner parses both linear entries and hash nodes.

### 2.16 Lost and found

The `lost+found` directory holds files recovered by file system checks. Files placed there have generated names. Their original names may be lost.

An examiner treats these files as recovered content. Their presence suggests a prior inconsistency, repair, or crash recovery. That is an observation about file system state, not about a person.

### 3.10 Reliability of deletion evidence

Deletion evidence varies by variant. On ext2, indirect pointers often survive. On ext4, extent trees may be cleared. The difference changes how much content can be recovered.

A link count of zero means no live names point to the inode. It does not mean the data is gone. The inode may still hold pointers and the blocks may still hold content.

### 3.11 Worked scenario with alternatives

Consider an ext4 image with an inode whose link count is zero. The deletion time is recorded. The extent tree header has a count of zero. The directory entry still holds the name with inode number zero.

The examiner records the inode number, raw fields, entry bytes, and journal state. No direct block map is available.

Interpretation is limited. A file with that name existed and is no longer linked. Recovery may require carving by size and content. Possible explanations include user deletion, application cleanup, and a rename that left a stale entry.

The examiner does not say who deleted the file or when a person acted.

### 3.12 Journal interpretation

The ext journal records transactions with sequence numbers. A transaction may contain blocks that were changed. An examiner can sometimes recover older metadata from journal blocks.

The journal wraps. Older transactions are lost. A busy system may retain only minutes of history.

A journal transaction is a record of a file system operation. It does not by itself identify the person or process that requested it.

### 4.6 Python: checking feature flags

```python
#!/usr/bin/env python3
"""Read ext4 feature flags from a superblock."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(1024)
        sb = handle.read(1024)
    compatible = struct.unpack_from("<I", sb, 92)[0]
    incompatible = struct.unpack_from("<I", sb, 96)[0]
    read_only = struct.unpack_from("<I", sb, 100)[0]
    print(f"compatible={compatible:#x}")
    print(f"incompatible={incompatible:#x}")
    print(f"read_only={read_only:#x}")

if __name__ == "__main__":
    main()
```

Objective: inspect feature flags. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 ext_flags.py`. Expected output: flag values in hex. Interpretation: flags determine which fields are present. Code validation: NOT_TESTED.

### 4.7 Python: scanning inode bitmaps

```python
#!/usr/bin/env python3
"""Count used inodes from an inode bitmap."""
from pathlib import Path

BITMAP = Path("working/inode-bitmap.bin")

def main():
    data = BITMAP.read_bytes()
    used = sum(bin(byte).count("1") for byte in data)
    print(f"used_inodes={used}")

if __name__ == "__main__":
    main()
```

Objective: read allocation state from a bitmap. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 inode_bitmap.py`. Expected output: a count. Interpretation: the bitmap reflects current allocation, not recent history. Code validation: NOT_TESTED.

### 5.8 Common errors

A frequent error is treating change time as creation time. Another is ignoring feature flags. A third is assuming extents survive deletion. A fourth is reading a 128-byte inode layout on ext4. A fifth is claiming that an inode proves a person's action.

### 5.9 Reporting detail

A report states superblock values, feature flags, inode numbers, raw fields, block addresses, journal findings, tools, and alternatives. It states which variant was present. It separates observation from interpretation.

---

## Summary

The ext family uses block groups, inodes, and bitmaps. ext3 adds a journal. ext4 adds extents and nanosecond times. Feature flags decide how structures are read. Deletion may clear extents, so recovery differs by variant. State limits on timestamps and intent. The variant determines which structures survive and what can be recovered.

---

## References

- [ext4 Documentation](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — The Linux Kernel Organization. Accessed 2026-11-27.
- [ext2/3/4 Wiki](https://www.kernel.org/doc/html/latest/filesystems/ext4/overview.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [e2fsprogs Documentation](https://www.kernel.org/pub/linux/kernel/people/tytso/e2fsprogs/) — Theodore Ts'o. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
