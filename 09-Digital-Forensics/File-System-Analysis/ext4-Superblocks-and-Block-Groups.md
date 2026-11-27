---
title: ext4 Superblocks and Block Groups
aliases:
  - ext4 Superblock
  - ext4 Block Groups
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

# ext4 Superblocks and Block Groups

> [!info]+ Key idea
>
> The ext4 superblock describes the whole file system, and block groups divide the volume into repeatable units with their own bitmaps and inode tables. Reading these structures tells an examiner the block size, feature set, layout, and allocation state of a Linux evidence image.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Never run `e2fsck` with write options on evidence. A repair changes metadata and destroys the state under examination.

---

## 1. Fundamentals: The Map of an ext4 Volume

The Fourth Extended File System (ext4) organizes a partition into a superblock, a group descriptor table, and a series of block groups. The superblock is the master description. It records the number of blocks, the number of inodes, the block size, the feature flags, the journal location, and the state of the volume. The group descriptor table tells the file system where each block group begins and where its bitmaps and inode table live.

A block group is a repeating unit. It contains copies of critical structures, a block bitmap, an inode bitmap, an inode table, and data blocks. Group 0 holds the primary superblock. Backup superblocks appear in selected later groups. This repetition makes ext4 resilient. If the primary superblock is damaged, an administrator can restore from a backup. For an examiner, backups are a second source of truth.

The volume is measured in blocks. The block size is usually 4096 bytes, but it can be 1024, 2048, or 4096 bytes for standard ext4. The superblock stores the block size indirectly as a power of two offset from 1024. Every offset in the file system is a block number, so the block size must be known before anything else can be read.

The broader ext family is covered in [[ext2-ext3-ext4]]. This note focuses on the superblock and block group layer.

### 1.1 Why block groups exist

Early Unix file systems placed all inodes at the front and all bitmaps in one area. This caused long seeks between metadata and data. Block groups spread metadata across the disk so that an inode and its data blocks are usually close. This improves performance on spinning disks. It also creates a regular structure that examiners can navigate.

Block groups also allow the file system to scale. As the volume grows, more groups are added. Each group manages its own free blocks and inodes. The superblock keeps global counters, and each group descriptor keeps local counters.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| Block | Smallest allocation unit, commonly 4096 bytes |
| Superblock | Master structure describing the file system |
| Block group | Repeating unit with bitmaps, inode table, and data blocks |
| Group descriptor | Structure that locates a group's bitmaps and inode table |
| Block bitmap | One bit per block, set when the block is allocated |
| Inode bitmap | One bit per inode, set when the inode is allocated |
| Inode table | Array of inode structures in each group |
| UUID | Universally unique identifier assigned at format time |
| Feature flag | Bit that enables a compatible, incompatible, or read-only feature |

### 1.3 A simple example

A 40 gigabyte ext4 volume is formatted with 4096-byte blocks. The superblock at byte offset 1024 says the block size is 4096 and there are 10,240,000 blocks. It says each group holds 32,768 blocks and 8,192 inodes. The examiner can calculate that about 313 block groups exist. Group descriptor 0 points to block bitmap block 2, inode bitmap block 3, and inode table starting at block 4. Group 1 begins at block 32768 and has its own bitmaps and inode table.

---

## 2. Technical Internals

### 2.1 Overall architecture

```mermaid
flowchart TD
  START["Byte offset 0"] --> BOOT["Boot area 1024 bytes"]
  BOOT --> SB["Primary superblock at byte 1024"]
  SB --> GDT["Group descriptor table"]
  GDT --> G0["Block group 0"]
  GDT --> G1["Block group 1"]
  GDT --> GN["Block group N"]
  G0 --> SBCOPY["Superblock copy"]
  G0 --> BB["Block bitmap"]
  G0 --> IB["Inode bitmap"]
  G0 --> IT["Inode table"]
  G0 --> DATA["Data blocks"]
  G1 --> BB1["Block bitmap"]
  G1 --> IB1["Inode bitmap"]
  G1 --> IT1["Inode table"]
```

The diagram shows the boot area, primary superblock, and group descriptor table followed by block groups. Each group has its own bitmaps, inode table, and data blocks. Some groups also hold a backup superblock and descriptor copies.

### 2.2 The superblock

The superblock begins at byte offset 1024 from the start of the file system. It is 1024 bytes in the classic layout. The first field is the total inode count. The magic number `0xEF53` appears at offset 0x38 inside the superblock. This magic is the fastest way to confirm ext4.

Key fields include:

| Field | Purpose |
|---|---|
| Inode count | Total number of inodes in the file system |
| Block count low and high | Total number of blocks |
| Free blocks count | Blocks available at last write |
| Free inodes count | Inodes available at last write |
| First data block | Usually 0 for 4K blocks, 1 for 1K blocks |
| Log block size | Block size equals 1024 shifted left by this value |
| Blocks per group | Number of blocks in each group |
| Inodes per group | Number of inodes in each group |
| Last mount time | Time of last mount, stored as Unix seconds |
| Last write time | Time of last write, stored as Unix seconds |
| Mount count | Number of mounts since last check |
| Maximum mount count | Threshold for a forced check |
| Magic | `0xEF53` |
| State | Clean or error state |
| Errors | Behaviour on error |
| Revision level | Dynamic or original revision |
| Feature compatibility flags | Compatible, incompatible, and read-only features |
| UUID | File system identifier |
| Volume name | Label |
| Last mounted path | Path of last mount point |
| Journal inode | Inode number of the internal journal |
| Journal device | Device number for an external journal |
| Description size | Size of a group descriptor |
| MKFS time | Creation time of the file system |

The three feature flag sets matter. Compatible features can be ignored safely by older drivers. Incompatible features require a newer driver to read the file system. Read-only compatible features allow reading but not writing. An examiner should record all three sets because they determine which tools can parse the image and which metadata fields exist.

The last mounted path is a useful artifact. It shows where the file system was mounted, which can link an external drive to a system. The UUID can link the file system to configuration files that reference it.

### 2.3 Backup superblocks

By default, ext4 writes backup superblocks when the `sparse_super` feature is enabled. Backups appear in block group 1 and in groups whose number is a power of 3, 5, or 7. Group 0 holds the primary. Each backup area contains a superblock copy and copies of the group descriptors. The `sparse_super2` feature changes this pattern to a small fixed number of backups at the end of the file system.

The examiner should not assume a backup exists in every group. A tool such as `dumpe2fs` lists backup locations. When the primary superblock is damaged, a backup can be used for analysis, but any reconstruction is derived evidence.

### 2.4 Group descriptors

The group descriptor table follows the superblock. Each descriptor is 32 bytes in the classic layout and 64 bytes when the `64bit` feature is enabled. The descriptor includes the block number of the block bitmap, the block number of the inode bitmap, the starting block of the inode table, free block and inode counts, used directory count, flags, and checksums. For 64-bit file systems, high halves of these fields appear in the second half of the descriptor.

A parser must read the descriptor size from the superblock before walking the table. A parser that assumes 32 bytes will misread a 64-bit file system. This is a common source of wrong bitmap addresses.

### 2.5 Group contents and flexible block groups

Each group normally contains a block bitmap, an inode bitmap, an inode table, and data blocks. The bitmaps are one block each. The inode table occupies a number of blocks determined by inodes per group and inode size. The remaining blocks hold file data and directories.

The `flex_bg` feature changes the placement. It groups the bitmaps and inode tables of several groups into the first group of a flexible group set. This improves allocation locality for large files. An examiner using a parser that ignores `flex_bg` may look for bitmaps in the wrong group. The feature flag must be checked before calculating addresses.

### 2.6 Bitmaps

The block bitmap has one bit per block in the group. A set bit means the block is allocated. The inode bitmap has one bit per inode. A set bit means the inode is in use. Bits are stored least significant bit first within each byte. Unused bits at the end of the last byte should be set to one.

Deleted files clear bits. File content is not erased. A deleted file's blocks may still hold old data until reused. An inode whose bit is clear can still contain valid fields until overwritten. This parallels NTFS record reuse but uses a different structure.

### 2.7 Timestamps in the superblock

The superblock stores a last mount time, last write time, and file system creation time in some feature configurations. These are Unix epoch seconds, not Windows FILETIME values. An examiner must convert to UTC and document timezone handling. The last mount time can help link a device to a system event. The creation time can help determine whether a file system was reformatted.

---

## 3. Forensic Analysis of Superblocks and Groups

### 3.1 Observable evidence

The examiner observes the file system size, block size, inode count, feature flags, UUID, label, last mount path, mount count, last mount and write times, group count, and the location of bitmaps and inode tables. These observations describe the file system at acquisition.

### 3.2 Artifact creation and storage

The superblock is written at format time and updated on mount and unmount events. Group descriptors change when allocation state changes. Bitmaps change whenever blocks or inodes are allocated or freed. Backups are written at format time and may be updated on resizing. Journal transactions record changes to these structures before they are applied.

### 3.3 Recovery methods

Recovery starts by locating a valid superblock. The examiner searches at byte offset 1024 and at calculated backup offsets for the magic `0xEF53`. From a valid superblock the examiner reads block size, blocks per group, and descriptor size. From the descriptors the examiner locates bitmaps and inode tables.

If the primary superblock is damaged, a backup can supply the layout. If descriptors are damaged, they can be rebuilt from a backup group. Any rebuilt structure is derived evidence. The examiner should preserve the raw image and record the reconstruction steps.

### 3.4 Supported conclusions

A valid superblock supports the conclusion that an ext file system existed with the recorded parameters. A clean state flag supports the conclusion that the file system was unmounted cleanly at last write. A last mount path supports the conclusion that the file system was mounted at that path. A UUID match with a configuration file supports the conclusion that the file system was known to that system. A set bitmap bit supports the conclusion that NTFS-style allocation state marked the block as used at acquisition.

### 3.5 Unsupported conclusions

The superblock does not prove who mounted the file system. It does not prove that the clock was correct. A clean flag does not prove that no incident occurred. A last mount path does not prove the current physical location of the device. A free block does not prove that it contains no old data.

### 3.6 Alternative explanations

A dirty state can result from a crash or from an improper removal. A changed UUID can result from a reformat or from a cloning tool. A missing backup superblock can result from a different feature set or from damage. A discrepancy between mount count and event logs can result from clock changes or from mounts that were not logged.

### 3.7 Reliability and limitations

The superblock is reliable when the magic and checksums validate. Modern ext4 uses metadata checksums that can detect corruption. Limitations include aggressive features such as `flex_bg` and `64bit`, which require a current parser. On solid-state drives, discarded blocks may be erased quickly. On encrypted volumes, the file system structures may not be visible without keys.

### 3.8 Correlation

Correlate the UUID with `/etc/fstab`, mount logs, and device identifiers. Correlate the last mount path with shell history and audit logs. Correlate last write time with system events. Correlate bitmap state with inode allocation and deleted file recovery. Correlate feature flags with the kernel version recorded on the system.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with `e2fsprogs` and The Sleuth Kit installed. Work on a verified working copy. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Printing the superblock with dumpe2fs

```bash
# Purpose: display superblock and group descriptor information
dumpe2fs -h /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/dumpe2fs_header.txt
```

The `-h` flag prints only the header. Expected illustrative output includes volume name, last mounted path, UUID, creation time, last mount time, block size, feature flags, group count, blocks per group, and inodes per group. Interpretation: record the feature flags first because they determine how other tools parse the image.

Errors include an unrecognized feature flag from a newer kernel. Limitation: `dumpe2fs -h` does not list free blocks in each group. Use the full output for that.

### 4.3 Listing group descriptors and backups

```bash
# Purpose: list group descriptors including backup superblock locations
dumpe2fs /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/dumpe2fs_full.txt

# Purpose: print file system summary with The Sleuth Kit
fsstat /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/fsstat_ext4.txt
```

Expected illustrative output shows each group with its block bitmap, inode bitmap, inode table, and free counts. Lines marked with a superblock indicate backups. Interpretation: compare the two tools. A disagreement in block size or group count suggests one tool misread a feature flag.

### 4.4 Parsing the superblock with Python

```python
# Objective: read core superblock fields from an ext4 image
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
import uuid
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ext4.img")

with IMAGE.open("rb") as handle:
    handle.seek(1024)
    sb = handle.read(1024)

inodes_count = struct.unpack_from("<I", sb, 0)[0]
blocks_lo = struct.unpack_from("<I", sb, 4)[0]
free_blocks_lo = struct.unpack_from("<I", sb, 12)[0]
log_block_size = struct.unpack_from("<I", sb, 24)[0]
blocks_per_group = struct.unpack_from("<I", sb, 32)[0]
inodes_per_group = struct.unpack_from("<I", sb, 40)[0]
magic = struct.unpack_from("<H", sb, 0x38)[0]
state = struct.unpack_from("<H", sb, 0x3A)[0]
descriptor_size = struct.unpack_from("<H", sb, 0xFE)[0]
fs_uuid = uuid.UUID(bytes_le=sb[0x68:0x78])

block_size = 1024 << log_block_size
print("magic:", hex(magic))
print("block_size:", block_size)
print("blocks_lo:", blocks_lo, "inodes:", inodes_count)
print("blocks_per_group:", blocks_per_group)
print("inodes_per_group:", inodes_per_group)
print("state:", state)
print("descriptor_size:", descriptor_size)
print("uuid:", fs_uuid)
```

The script seeks to byte 1024 and reads 1024 bytes. It unpacks fields at documented offsets. Magic must be `0xEF53`. Block size is 1024 shifted left by the log value. Interpretation: a descriptor size of 64 indicates the 64-bit feature. The UUID can be compared with configuration files.

Error handling is minimal. A production script should validate the magic before unpacking. Evidence integrity: the image is read only. Limitation: the script ignores high 32-bit fields used for very large volumes.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

An enterprise workflow should parse superblocks and descriptors from every image into a normalized table with UUID, label, block size, feature flags, creation time, last mount time, last mount path, and backup locations. A hash of the raw superblock allows verification. Comparing UUIDs across images can reveal clones or repeated deployments.

Automation must detect feature flags before parsing other structures. A parser that ignores `flex_bg`, `64bit`, or `metadata_csum` will produce wrong addresses. The tool version should be recorded with the results.

### 5.2 Timeline construction

Superblock timestamps give the file system lifecycle: creation, last mount, and last write. These are coarse but useful. They should be combined with inode timestamps, journal records, and system logs. A last write time that matches a log event supports a hypothesis about when the volume was active. The examiner should convert all values to UTC and document the source timezone.

### 5.3 Cross-source correlation

Correlate the UUID with `/etc/fstab`, bootloader configuration, and device listings. Correlate the last mount path with shell history and audit records. Correlate free block and inode counts with the number of deleted files recovered. Correlate state flags with unclean shutdown events in system logs.

### 5.4 Encrypted and damaged volumes

Linux Unified Key Setup (LUKS) encryption hides the ext4 structures until the volume is unlocked. The examiner should acquire the encrypted container and hash it before attempting decryption. A damaged primary superblock can be handled with a backup. A damaged descriptor table can be reconstructed, but reconstruction is derived evidence and must be labelled.

### 5.5 Anti-forensic indicators

An attacker may alter the label, rewrite the superblock timestamps, or corrupt backup superblocks. Indicators include a creation time later than file times, a last mount path that does not match other evidence, missing backup superblocks, and state flags that disagree with logs. These can also result from legitimate cloning or resizing. A baseline is needed before claiming manipulation.

### 5.6 Research and emerging work

Research examines superblock forensics on encrypted volumes, feature flag changes across ext4 versions, and validation of backup superblocks after resize. New kernel features add new flags, so reference tables need regular review. Deterministic parsing should remain the standard. Statistical methods can assist triage but must not be reported as proof.

---

### Worked Example: Calculating Group Layout by Hand

This example is illustrative. A superblock reports a 4096-byte block size, 8192 blocks per group, 2048 inodes per group, and a descriptor size of 32 bytes. The group descriptor table begins in block 2. The volume has 16,384 blocks. The number of groups is the total block count divided by blocks per group, which gives 2. Group 0 covers blocks 0 to 8191. Group 1 covers blocks 8192 to 16383.

The examiner reads descriptor 0 from block 2. It reports a block bitmap at block 4, an inode bitmap at block 5, and an inode table starting at block 6. The inode table needs 2048 inodes multiplied by 256 bytes, which is 524,288 bytes, or 128 blocks. The inode table therefore ends at block 133. Blocks 134 to 8191 are data blocks.

The examiner reads descriptor 1 from block 2 plus 32 bytes. It reports a block bitmap at block 8196 and an inode bitmap at block 8197. The inode table starts at block 8198 and ends at block 8325. The examiner also finds a backup superblock in group 1 because the `sparse_super` feature writes a backup in group 1. The backup occupies block 8192.

The examiner checks the primary superblock's feature flags. The `flex_bg` feature is not enabled, so bitmaps and inode tables are in their expected groups. If `flex_bg` were enabled, the bitmaps and inode tables of several groups would be packed together, and the examiner would have to read the flexible group size to find them.

The examiner converts the last mount time from Unix seconds to UTC. The value is 1,768,459,200 seconds. The conversion gives 15 January 2026 at 10:00 UTC. The examiner records the raw seconds and the conversion method. The report states that the time is a file system field and does not prove when a person mounted the device.

### Checksums and Damage Detection

Modern ext4 uses metadata checksums. The group descriptor contains a checksum of its own fields. The superblock contains a checksum of its structure. A parser that validates checksums can tell whether a structure is intact. A checksum failure is an observation. It does not prove tampering. A crash, a bad sector, or a parser that misreads a feature flag can also produce a failure.

When the primary superblock fails validation, the examiner should look for a backup. A backup can be located by searching for the magic `0xEF53` at byte 1024 of candidate blocks. The `dumpe2fs` tool lists backup locations directly. A backup written at format time may be older than the primary. Differences between them should be recorded as observations with alternative explanations.

### Feature Flags as a Prerequisite

The examiner should read feature flags before any other structural calculation. Compatible features can be ignored by older tools. Incompatible features require a newer tool. Read-only compatible features allow reading but not writing. A tool that does not understand an incompatible feature may refuse to parse the image. A tool that silently ignores it may produce wrong addresses. The examiner should record the tool version alongside the feature flags so another reviewer can reproduce the result.

### Field Reference and Interpretation Limits

The table below lists the superblock fields used most often in examination. Each value is an observation. The conclusions drawn from it are interpretations.

| Field | Forensic use | Main limitation |
|---|---|---|
| Magic 0xEF53 | Confirms an ext family file system | Does not distinguish ext2, ext3, and ext4 alone |
| Block size | Converts block numbers to byte offsets | Wrong value breaks all later reads |
| Block count | Checks image completeness | Truncated images disagree |
| Free block count | Shows state at last write | Not a current value after acquisition |
| Inode count | Sizes the inode tables | May include reserved inodes |
| Inodes per group | Locates inodes by number | Requires correct inode size |
| Feature flags | Determines parser behaviour | New flags may be unsupported |
| Last mount path | Links volume to a system | May be stale after a move |
| Last mount time | Gives a file system event time | Depends on the system clock |
| UUID | Links volume to configuration | Changes on reformat |
| Journal inode | Locates internal journal | External journals use a UUID instead |

The examiner should not use the free block count to estimate recoverable data. It records a state at a past write. Blocks freed after that write are not counted. Blocks reused after deletion are counted as allocated. The bitmap is the current source for allocation state.

### Worked Example: Comparing Primary and Backup Superblocks

The examiner reads the primary superblock at byte 1024. The magic is valid. The last mount path is `/mnt/data`. The mount count is 42. The examiner then reads a backup superblock in group 1. Its last mount path is `/mnt/data`, its mount count is 40, and its last write time is earlier. The examiner records the differences as observations.

Interpretation: the primary superblock was updated twice after the backup was last written. This is normal. The backup is written at format time and may not be updated on every mount. A difference in mount count does not prove tampering. A difference in the UUID would be more significant because the UUID should not change during normal use.

The examiner also compares feature flags. They match. This supports the conclusion that both copies describe the same file system format. If the flags differed, one copy would likely be from a different file system or from a reformat that reused the same area.

### Journal Location and Its Effect

The superblock records the journal inode or an external journal UUID. An internal journal is a regular file inside the file system. Its blocks appear in the block bitmap as allocated. An examiner who counts allocated blocks without accounting for the journal will overestimate user data.

An external journal lives on another device. If the examiner acquires only the file system device, the journal is missing. Journal evidence is then unavailable. The acquisition scope should include all devices referenced by the file system. The examiner should record the external journal UUID and whether it was acquired.

### Practical Checklist

Record the byte offset of the superblock. Confirm the magic. Record block size and counts. Record feature flags before any address calculation. List backup superblock groups. Record the last mount path and UUID. Compare with a second tool. State which copy supplied each value. Note that timestamps depend on the clock. This checklist produces a short, reviewable section in the final report.

## References

- [ext4 Data Structures and Algorithms](https://docs.kernel.org/filesystems/ext4/index.html) — Linux Kernel Documentation. Accessed 2026-11-27.
- [Ext4 Disk Layout](https://ext4.wiki.kernel.org/index.php/Ext4_Disk_Layout) — ext4 Wiki. Accessed 2026-11-27.
- [dumpe2fs manual page](https://man7.org/linux/man-pages/man8/dumpe2fs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [debugfs manual page](https://man7.org/linux/man-pages/man8/debugfs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
