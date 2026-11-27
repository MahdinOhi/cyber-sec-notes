---
title: ext4 Inodes and Extents
aliases:
  - ext4 Inode Structure
  - ext4 Extent Trees
tags:
  - digital-forensics
  - file-system-analysis
  - ext4
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS ext4 APFS Internals
difficulty: advanced
---

# ext4 Inodes and Extents

> [!info]+ Key idea
>
> An ext4 inode holds a file's metadata and either block pointers or an extent tree that maps the file's logical blocks to physical blocks. Deleted inodes often keep their timestamps and block maps, so inodes are a primary source of ext4 recovery evidence.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Do not run write-enabled repair tools on evidence. Record inode numbers, block sizes, and timezone handling.

---

## 1. Fundamentals: The Inode as a Metadata Record

An inode (index node) is the ext4 structure that describes a file or directory. It stores the file type and permissions, owner and group identifiers, size, timestamps, link count, flags, and a block map. The file name is not stored in the inode. Names live in directory entries that point to inode numbers. This separation is fundamental. A file can have several names, and a name can be recovered from a directory entry even when the inode is gone.

Inodes are numbered. The number is an index into an inode table inside a block group. Inode 2 is usually the root directory. Inode 11 is usually `lost+found`. The internal journal often uses inode 8 when it is stored inside the file system. The superblock records the first inode number available for user files.

An inode has a fixed size. The original ext2 layout used 128 bytes. Modern ext4 commonly uses 256 bytes. The extra space holds nanosecond timestamp fields, checksums, and extended attributes stored inline. The inode size is recorded in the superblock, so a parser must read it before calculating inode addresses.

Ext4 maps file data with either traditional block pointers or extents. An extent is a range of contiguous physical blocks assigned to a range of logical blocks. Extents replace long lists of individual block pointers and make large files efficient. The extent flag in the inode tells the parser which format is in use.

### 1.1 Terminology

| Term | Meaning |
|---|---|
| Inode | Structure holding metadata and a block map for one object |
| Inode number | Index into the inode table |
| Extent | Contiguous run of physical blocks mapped to logical blocks |
| Extent tree | B-tree structure that indexes extents for large files |
| Direct block pointer | Pointer to a data block stored in the inode |
| Indirect block | Block that holds pointers to other blocks |
| dtime | Deletion time stored in an inode |
| Link count | Number of directory entries that reference the inode |
| Inline data | Small file content stored inside the inode |

### 1.2 A simple example

A 100-byte text file has an inode with a size of 100. With inline data enabled, the 100 bytes may be stored inside the inode itself. With traditional mapping, the inode's first direct pointer points to one data block. With extents, the inode holds a root extent header and one leaf extent that maps logical block 0 to physical block 9200. The directory entry in `/home/user` contains the name and the inode number.

Deleting the file sets the deletion time, reduces the link count to zero, and clears the inode bitmap bit. The block bitmap bits are cleared. The inode fields and extent tree may remain. An examiner can read the inode and recover the name from the directory entry.

---

## 2. Technical Internals: Inode Layout

### 2.1 Core inode fields

The first 128 bytes of an ext4 inode follow a stable layout.

| Offset | Field | Meaning |
|---:|---|---|
| 0x00 | Mode | File type and permissions |
| 0x02 | User identifier | Owner identifier |
| 0x04 | Size low | File size in bytes, lower 32 bits |
| 0x08 | Access time | Unix seconds |
| 0x0C | Change time | Unix seconds, metadata change |
| 0x10 | Modification time | Unix seconds, content change |
| 0x14 | Deletion time | Unix seconds, zero if not deleted |
| 0x18 | Group identifier | Owning group |
| 0x1A | Links count | Number of hard links |
| 0x1C | Blocks count low | Number of 512-byte units used |
| 0x20 | Flags | Feature and state flags |
| 0x28 | Block map | 60 bytes of pointers or extent tree |
| 0x64 | Size high | Upper 32 bits for large files |
| 0x74 | Generation | Inode generation number |

The deletion time is one of the most useful fields in ext4 forensics. Unlike NTFS, ext4 records when the inode was deleted. This is a file system event, not proof of who deleted the file. The value is in Unix epoch seconds.

The links count drops to zero on deletion. A nonzero deletion time with a zero link count is a clear deleted-inode pattern. A deleted inode that has been reused will show new values.

### 2.2 Extended timestamp fields

When 256-byte inodes are used, extra timestamp fields follow the core structure. Each 32-bit extra field contains two high bits for the epoch and 30 bits for nanoseconds. The epoch extends the timestamp range from 1970 to about 2446. The fields include access time extra, creation time extra, change time extra, and modification time extra. The creation time is called `crtime` and is stored only in the extended area.

An examiner should combine the seconds field with the extra field. Tools such as `istat` and `debugfs` may report both. The creation time is especially valuable because ext4 records it directly, while NTFS creation times are more volatile.

### 2.3 Inode flags

Flags record features and state. The extent flag indicates that the block map is an extent tree. The inline data flag indicates that content is inside the inode. The huge file flag changes how the block count is interpreted. Other flags cover immutable, append-only, compressed, encrypted, and indexed directory states. A parser must read flags before interpreting the block map.

### 2.4 Traditional block pointers

Without extents, the 60-byte block map holds 15 pointers of 4 bytes each. The first 12 are direct block pointers. Pointer 13 points to an indirect block that holds more pointers. Pointer 14 points to a double indirect block. Pointer 15 points to a triple indirect block. This scheme supports large files but needs many block reads for random access.

Legacy ext2 and ext3 file systems use this scheme. Some ext4 volumes keep it for small files or for compatibility. An examiner must check the extent flag before trying to decode the block map. Decoding a pointer table as an extent tree produces nonsense.

### 2.5 Extent tree structure

```mermaid
flowchart TD
  INODE["Inode with extent flag"] --> ROOT["Extent tree header"]
  ROOT --> DEPTH{"Depth"}
  DEPTH -->|Zero| LEAF["Leaf extents"]
  DEPTH -->|Greater| INDEX["Index nodes"]
  INDEX --> LEAF2["Leaf extents in child blocks"]
  LEAF --> RUN["Logical block range to physical block range"]
  LEAF2 --> RUN
```

The diagram shows that the inode holds an extent tree header. A shallow tree holds leaf extents directly. A deeper tree holds index nodes that point to leaf blocks. Each leaf extent maps a logical range to a physical range.

### 2.6 Extent header and entries

The extent header is 12 bytes. Its fields are magic `0xF30A`, number of entries, maximum entries, depth, and generation. The inode's 60-byte block map can hold a header plus four 12-byte extents, or a header plus four index entries. When more extents are needed, the tree grows deeper.

A leaf extent has four fields: logical block number, length, physical block high bits, and physical block low bits. The length is limited by the encoding, so very long runs are split. An index node has a logical block number and a pointer to a child block. The parser follows the index whose range contains the desired logical block.

Extent validation is straightforward. The magic must be correct, the entry count must not exceed the maximum, and the leaf ranges should not overlap. A corrupt extent tree can cause a tool to reconstruct wrong content. The examiner should record validation results.

### 2.7 Inline data and fast symlinks

The inline data flag means small file content is stored in the inode's extra area. This is similar in effect to resident data in NTFS. A deleted inode with inline data may contain the full file content. The examiner should not assume that a small file has data blocks.

Fast symbolic links store the target path directly in the block map area when it fits. There are no data blocks. A forensic tool that follows the link should record the target string from the inode.

---

## 3. Forensic Analysis of Inodes and Extents

### 3.1 Observable evidence

The examiner observes inode numbers, modes, sizes, four or five timestamps, user and group identifiers, link counts, flags, generation numbers, block maps, and extent trees. Deleted inodes show a nonzero deletion time and zero links. These are observations about the working copy.

### 3.2 Artifact creation and storage

Inodes are allocated from the inode bitmap in a block group. Directory entries point to them. Writing content updates the modification time and may extend the extent tree. Metadata changes update the change time. Reading may update the access time. Deletion sets the deletion time, clears the link count, and frees blocks. The inode bytes usually remain until reused.

### 3.3 Recovery methods

Recovery begins by enumerating inodes whose bitmap bit is clear but whose fields look valid. A valid candidate has a plausible mode, a nonzero size, and a nonzero deletion time. The examiner extracts the inode, decodes the block map, and reconstructs content. Directory entries are searched for the inode number to recover a name.

Extent decoding starts at the root header. If depth is zero, the entries are leaf extents. If depth is greater than zero, the entries are index nodes. The examiner follows index nodes until reaching leaves. Each leaf gives a physical block range. Content is read from those blocks on the working copy.

### 3.4 Supported conclusions

A deleted inode supports the conclusion that an object with those metadata values existed and was removed. A nonzero deletion time supports the conclusion that ext4 recorded a deletion event at that time. An extent tree supports the conclusion that the file occupied those physical blocks. A matching directory entry supports the conclusion that the object had that name. An inline data value supports the conclusion that content was present in the inode.

### 3.5 Unsupported conclusions

An inode does not prove who deleted a file. It does not prove that the clock was correct. It does not prove that the deletion was intentional. It does not prove that recovered blocks still hold original content. A deletion time does not prove when a user intended to delete the file.

### 3.6 Alternative explanations

A deleted inode with old timestamps can come from normal file churn. A nonzero deletion time with intact content can come from a file that was replaced by a new version. An inode with zero links but no deletion time can come from a failed create. A mismatch between directory name and inode timestamps can come from a rename. Each alternative should be checked.

### 3.7 Reliability and limitations

Deleted inode recovery is reliable when the inode has not been reused and the blocks have not been overwritten. It is limited by inode reuse, by sparse and encrypted files, and by tool support for extended timestamps. On solid-state drives, freed blocks may be discarded quickly.

### 3.8 Correlation

Correlate deleted inodes with directory entries, block bitmap state, journal transactions, and content hashes. A deleted inode plus a matching directory entry plus free blocks gives a strong recovery finding. Correlate the deletion time with system logs and application events. Report timezone and clock assumptions.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with `e2fsprogs` and The Sleuth Kit. Work on a working copy. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Printing an inode with debugfs

```bash
# Purpose: display inode 500 from an ext4 image
debugfs -R 'stat <500>' /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/inode_500.txt
```

The angle brackets tell `debugfs` that the number is an inode number. Expected illustrative output includes mode, owner, size, link count, four times plus creation time, deletion time, flags, and extent list. Interpretation: a nonzero deletion time and zero links indicate a deleted inode. The extent list shows where content lived.

Errors include a wrong inode number and a parser that does not understand the feature flags. Limitation: `debugfs` output format changes between versions.

### 4.3 Using istat

```bash
# Purpose: print metadata and block map for inode 500
istat /cases/CASE-0001/working/ext4.img 500 > /cases/CASE-0001/output/istat_500.txt
```

Expected illustrative output includes timestamps and block numbers. Interpretation: compare with `debugfs`. A disagreement suggests a parser limitation. Limitation: `istat` may not show creation time on some versions.

### 4.4 Parsing an inode and extent tree with Python

```python
# Objective: read core inode fields and a level-zero extent tree
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ext4.img")
BLOCK_SIZE = 4096
INODE_SIZE = 256
INODES_PER_GROUP = 8192
target = 500

group = (target - 1) // INODES_PER_GROUP
index = (target - 1) % INODES_PER_GROUP

# The inode table block for the group comes from the group descriptor.
# Here it is supplied as an illustrative value from dumpe2fs.
inode_table_block = 4
byte_offset = inode_table_block * BLOCK_SIZE + index * INODE_SIZE

with IMAGE.open("rb") as handle:
    handle.seek(byte_offset)
    inode = handle.read(INODE_SIZE)

mode = struct.unpack_from("<H", inode, 0)[0]
size = struct.unpack_from("<I", inode, 4)[0]
atime, ctime, mtime, dtime = struct.unpack_from("<4I", inode, 8)
links = struct.unpack_from("<H", inode, 0x1A)[0]
flags = struct.unpack_from("<I", inode, 0x20)[0]
magic, entries, maximum, depth = struct.unpack_from("<HHHH", inode, 0x28)

print("inode", target, "group", group, "mode", oct(mode))
print("size", size, "links", links, "flags", hex(flags))
print("times", atime, ctime, mtime, "dtime", dtime)
print("extent_magic", hex(magic), "entries", entries, "depth", depth)

if magic == 0xF30A and depth == 0:
    for i in range(entries):
        position = 0x28 + 12 + 12 * i
        logical, length, high, low = struct.unpack_from("<IHHI", inode, position)
        physical = (high << 32) | low
        print("extent", logical, length, physical)
```

The script calculates the inode's byte offset from group and index, then reads core fields. It checks the extent magic and prints leaf extents when depth is zero. Interpretation: a nonzero dtime indicates deletion. Each extent maps a logical block range to a physical block range.

Error handling assumes the inode table block is known from `dumpe2fs`. A production script should read it from the group descriptor. Evidence integrity: the script reads only. Limitation: deeper trees and inline data are not handled.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should enumerate every inode, record core fields in a table, and store extent trees in a separate table. Deleted inodes should be flagged by dtime and link count. Directory entries should be parsed into a name table keyed by inode number. Joining these tables yields recovered names and content maps.

Automation must handle inode size, feature flags, and inode table location from the group descriptors. It should record raw inode hashes for verification.

### 5.2 Timeline construction

Ext4 inodes provide creation, modification, change, access, and deletion times. The deletion time is unique and valuable. A timeline builder should normalize to UTC and keep raw seconds. Deletion events should be correlated with journal transactions and system logs. The examiner should not treat deletion time as proof of user action.

### 5.3 Cross-source correlation

Correlate inode numbers with directory entries, extent leaves with block bitmap state, and content hashes with known files. A deleted inode whose name is found in a directory entry and whose blocks are still free is a strong recovery case. Correlate deletion times with application logs and user activity.

### 5.4 Encrypted and damaged volumes

LUKS encryption hides inodes until the volume is unlocked. Ext4 encryption may encrypt file content while leaving inode metadata readable. A damaged inode table can be partially parsed. The examiner should log bad inodes and continue. Reconstruction from journal data is derived evidence.

### 5.5 Anti-forensic indicators

Indicators include deleted inodes with overwritten timestamps, inode tables with many zeroed entries, deletion times set to round values, and extent trees that point to unusual blocks. These can also result from normal churn, secure deletion tools, or file system repairs. A baseline is required before claiming intent.

### 5.6 Research and emerging work

Research examines inode recovery after reuse, extent tree validation after partial overwrite, and timestamp behaviour with 256-byte inodes. New ext4 features add flags and extra fields. Reference tables need regular review. Deterministic parsing should remain the standard, with heuristics used only for triage.

---

### Worked Example: Decoding an Inode and Its Extent Tree

This example is illustrative. The examiner works on an ext4 image with 4096-byte blocks and 256-byte inodes. The inode table for group 0 starts at block 6. Inode 500 belongs to group 0 because 500 divided by 8192 gives group 0. Its index within the table is 499. Its byte offset is 6 multiplied by 4096 plus 499 multiplied by 256, which is 24,576 plus 127,744, or 152,320.

The examiner reads the inode. The mode field indicates a regular file with permissions 0644. The size field is 1,048,576 bytes. The access, change, modification, and deletion times are read as Unix seconds. The deletion time is nonzero, and the link count is zero. These are observations. The interpretation is that the inode was deleted. The examiner does not claim that a person deleted it.

The flags field has the extent bit set. The block map begins at inode offset 0x28. The extent header magic is `0xF30A`. The entry count is 2, the maximum is 4, and the depth is 0. A depth of zero means that the entries are leaf extents stored directly in the inode.

The first leaf extent has logical block 0, length 32768, physical high 0, and physical low 2000. NTFS-style cluster arithmetic does not apply here. The extent says that logical blocks 0 through 32767 map to physical blocks 2000 through 34767. The second leaf extent has logical block 32768, length 32768, and physical low 50000. Together the two extents cover 65,536 logical blocks, which at 4096 bytes each is 268,435,456 bytes. This is larger than the inode size of 1,048,576 bytes. The examiner concludes that the leaf length values in this example cannot both be correct for that file size and rechecks the decoding. This illustrates why extent validation matters. A parser that prints raw extents without checking them against the inode size can mislead the reader.

In a valid case, the examiner would find that the extent length field uses a smaller count and that the two extents cover exactly 256 logical blocks. The physical blocks would then be read from the working copy. Content would be hashed and compared with a known file where possible.

### Deletion Time and the Limits of Inference

The deletion time is written when the inode is freed. It is a Unix epoch value. The examiner converts it to UTC and records the raw value. A deletion time does not tell who removed the file. It does not tell whether the file was moved to another file system. It does not tell whether the removal was accidental. If the inode has been reused, the old deletion time is gone. A carved inode with a deletion time is useful, but it has no directory name until a directory entry is found.

### Inline Data and Small Files

When the inline data flag is set, the file's content is stored inside the inode. The examiner should not look for data blocks in that case. A deleted inode with inline data may contain the full file content. This is similar in effect to a resident `$DATA` attribute in NTFS. The examiner extracts the bytes from the inode's extended area and hashes them. The result is analytical output and must be labelled as such.

### Fast Symbolic Links

A fast symbolic link stores its target path in the block map area when the path is short. There are no data blocks. The target string is part of the inode. An examiner who follows the link should record the target text and note that the link did not require a data block. A broken link can result from a missing target, from a rename, or from an incomplete image.

### Field Reference and Interpretation Limits

The table below lists inode fields used in forensic work. Each value is an observation from the working copy.

| Field | Forensic use | Limit |
|---|---|---|
| Mode | Distinguishes file, directory, and link | Does not show the file name |
| Size | Sets the expected data length | May be zero for some special files |
| Access time | Last read event | Often delayed or disabled |
| Change time | Last metadata change | Not a user identity |
| Modification time | Last content change | Depends on the clock |
| Deletion time | File system deletion event | Not stored as local time |
| Creation time | Object creation event | Present only with 256-byte inodes |
| Links count | Number of names pointing to inode | Zero after deletion |
| Blocks count | Physical space used | Interpretation changes with huge-file flag |
| Flags | Extent, inline, and encryption state | New flags need current parser support |
| Generation | Inode version | Not a user-visible version |
| Extent tree root | Locates data blocks | Must be validated against size |

A parser should validate the extent magic and entry count. A magic other than `0xF30A` means the block map is not an extent tree. It may be a pointer table from an older format. The examiner should record the flags before decoding.

### Worked Example: A Deleted Inode Without a Name

The examiner finds an inode with a nonzero deletion time and a link count of zero. Its mode indicates a regular file. Its size is 65,536 bytes. The extent tree has one leaf extent that maps 16 logical blocks to physical blocks 8,000 to 8,015. The examiner records these as observations.

The examiner searches directory blocks for the inode number. No active entry is found. A free entry in a directory block contains the name `report.csv` but its inode field is zero. The examiner cannot link the name to the inode from the directory block alone. The journal is checked. A transaction contains a directory block where the entry has inode 500. This restores the link.

The examiner extracts the 16 blocks from the working copy and hashes the result. The output is labelled as derived evidence. The report states that inode 500 was deleted, that a directory remnant suggests the name `report.csv`, and that the journal supports the link. The examiner does not claim that a person deleted the file.

### Extent Validation Rules

The examiner should apply four checks to every extent tree. First, the magic must be `0xF30A`. Second, the entry count must not exceed the maximum. Third, leaf ranges must not overlap. Fourth, the total logical coverage should match the inode size when rounded up to blocks. A failure in any check should be recorded.

Overlapping extents can result from corruption or from a parser that follows the wrong tree. A tree with depth greater than zero requires index nodes. Each index node points to a child block that may itself be an index or a leaf. A parser that treats an index node as a leaf will read wrong physical blocks.

### Block Count and Sparse Files

The blocks count field records 512-byte units. For a sparse file, this number is smaller than the size would suggest because holes consume no blocks. An examiner should not estimate content size from the blocks count. The size field gives logical length. The extent tree gives physical allocation. Sparse files are common in virtual machine disks and databases.

### Reporting Guidance

An inode finding should list the inode number, group, mode, size, timestamps, deletion time, links count, flags, and extent summary. It should name the tool that reported each value. It should then state which conclusions are supported. A statement that a file existed is supported by a valid inode. A statement that a person acted requires another source. The report should end with limitations that include inode reuse, overwritten blocks, and clock accuracy.

## References

- [ext4 Data Structures and Algorithms](https://docs.kernel.org/filesystems/ext4/index.html) — Linux Kernel Documentation. Accessed 2026-11-27.
- [Ext4 Disk Layout](https://ext4.wiki.kernel.org/index.php/Ext4_Disk_Layout) — ext4 Wiki. Accessed 2026-11-27.
- [debugfs manual page](https://man7.org/linux/man-pages/man8/debugfs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [Journaling the Linux ext2fs Filesystem](https://docs.kernel.org/filesystems/ext4/journal.html) — Linux Kernel Documentation. Accessed 2026-11-27.
