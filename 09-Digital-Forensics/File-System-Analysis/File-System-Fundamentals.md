---
title: File System Fundamentals
aliases:
  - File System Concepts
tags:
  - digital-forensics
  - file-system-analysis
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: file-system-analysis
---

# File System Fundamentals

> [!info]+ Key idea
>
> A file system is a persistent data structure that maps human-readable names to blocks on storage. It also records space management, time, and access rules, which makes it one of the richest evidence sources in a case.

## Introduction

A storage device presents a long sequence of addressable blocks. An operating system needs more structure than that. It needs named files, directories, free-space records, and rules about who may read or change data. The file system provides all of these.

This note explains the common principles shared by most file systems. It does not dive into one family. Specific designs such as FAT, NTFS, ext4, and APFS are covered later in this module. The goal here is to understand the problems every file system must solve and the traces those solutions leave.

> [!warning]+ Work on copies
>
> Never examine an original evidence disk by mounting it read-write. A mount can update metadata. Use a verified working copy and a parser that reads the image directly whenever possible.

## Fundamentals

A file system performs five core jobs. It names data so users can find it. It allocates space so data has somewhere to go. It tracks metadata so the system knows size, time, and ownership. It enforces access rules. It recovers from errors so a crash does not destroy the whole volume.

A volume is a formatted region that holds one file system. A disk may hold several volumes through partitions. A partition is a contiguous range of blocks described by a partition table. The file system lives inside the partition. This layering matters because a partition table and a file system are separate structures with separate artifacts.

A block or cluster is the smallest unit the file system allocates. File systems do not hand out single bytes. A one-byte file still occupies at least one block. The block size is recorded in the volume header. Common sizes are 512 bytes, 1 KiB, 2 KiB, and 4 KiB. The choice affects both performance and the amount of unused space.

A file is a sequence of bytes with a name and metadata. The bytes may be stored in one block or spread across many. A directory is a structure that maps names to files and other directories. In most designs the directory does not hold file content. It holds references to the records that describe content.

Metadata is data about data. It includes the name, size, times, permissions, owner, and the list of blocks that hold content. Different file systems store metadata in different records. Unix-like systems often use inodes. NTFS uses file records in the Master File Table. FAT stores directory entries with attributes and a starting cluster.

Free space is tracked with bitmaps, tables, or extent trees. A bitmap has one bit per block. A table links clusters in a chain. An extent records a contiguous run of blocks. When a file is deleted, the file system marks its blocks free. The bytes often remain until reused.

## Technical Internals

Most file systems begin with a superblock or volume header at a known offset. The superblock contains the file-system identifier, block size, total block count, free block count, and feature flags. It also records the location of other key structures. If the superblock is damaged, some file systems keep backup copies at fixed locations.

The virtual file system (VFS) layer is an operating system abstraction. It presents a common interface to applications while each concrete file system implements the details. Applications call open, read, and write without knowing whether the underlying volume is ext4 or NTFS. For an examiner, VFS is not an on-disk structure. It is a runtime layer, so it does not persist in an image.

Allocation strategies differ. FAT uses a File Allocation Table with one entry per cluster. A file is a chain of entries that ends with an end-of-chain marker. ext4 uses bitmaps for free blocks and extents to describe runs of blocks. NTFS uses extent lists stored as attributes in file records. Btrfs and APFS use copy-on-write and allocate new blocks instead of overwriting old ones.

Metadata records have fixed or variable layouts. An ext4 inode is usually 256 bytes and holds times, size, ownership, and block pointers. An NTFS file record is usually 1024 bytes and holds attributes such as `$STANDARD_INFORMATION`, `$FILE_NAME`, and `$DATA`. A FAT directory entry is 32 bytes and holds a short name, attributes, starting cluster, and size.

Journalling is a reliability mechanism. Before changing core metadata, the file system writes a transaction to a log. It then applies the change and marks the transaction committed. A crash leaves a journal that describes what was in progress. On mount, the file system replays or discards the transaction. ext4 and NTFS both journal metadata, though NTFS calls its log the `$LogFile`.

Some file systems journal data as well as metadata. Others journal only metadata. This choice affects forensic recovery because a data journal may hold recent file content. The journal is a finite ring buffer, so older transactions are overwritten.

Copy-on-write changes allocation. When a block would be overwritten, the file system writes the new version elsewhere and updates a pointer. The old block becomes free only after no snapshot references it. This design improves crash safety and enables snapshots. It also changes where examiners look for old content.

Timestamps are stored as numeric fields. Unix-like systems commonly store seconds since the Unix epoch, a reference time of 1 January 1970 Coordinated Universal Time. NTFS stores 100-nanosecond intervals since 1 January 1601 Coordinated Universal Time. Windows file times are often called FILETIME. Interpretation requires conversion and an explicit timezone assumption.

## Forensic Analysis

Identification comes first. An examiner reads the superblock or volume header to determine the file-system type, version, block size, and feature flags. A parser that assumes the wrong block size reads wrong offsets and reports nonsense. Recording these parameters is a required step in every report.

Enumeration follows. The examiner lists live and deleted entries by parsing metadata directly. This differs from asking an operating system to list a mounted volume. A mount may hide deleted entries, update access times, or replay a journal and change structures. Direct parsing avoids those effects.

Artifact locations depend on the design. Table 1 summarizes where common artifacts live.

| Artifact | Typical location | Typical forensic value |
|---|---|---|
| Volume label and UUID | Superblock or volume header | Correlation, not identity |
| File name | Directory entry or file record | Path reconstruction |
| File size and times | Inode or file record | Event sequencing with limits |
| Content location | Block pointers, extents, cluster chains | Content recovery |
| Free-space state | Bitmap or allocation table | Recovery opportunity |
| Recent changes | Journal or log | Residual evidence of activity |
| Deleted remnants | Unallocated space and slack | Recovery of old content |

Recovery method follows artifact type. Metadata-based recovery works when records survive. It restores names and paths. Carving works on raw bytes when metadata is gone. It restores content but loses names and may produce false positives. The two methods complement each other. A strong examination uses both and records which produced each result.

Interpretation must separate layers. A directory entry proves that a name existed in a directory at some point. It does not prove when a person created it. An inode time records a file-system event relative to a system clock. It does not prove human action. A carved file proves that bytes matching a format existed somewhere on the media. It does not prove who put them there.

Reliability differs. Allocation status is precise about the present. Timestamps are numeric but ambiguous in meaning. Journals are bounded and may have been overwritten. Free-space content is volatile and may have been reused. A report should state which observation is strong and which is weak.

Correlation across sources is the main way to raise confidence. A file change recorded in a journal can be compared with an application log and a network event. If all three agree on sequence, the explanation is stronger. If they disagree, the examiner must list the possible causes: clock drift, timezone error, delayed write, or independent activity.

## Practical Implementation

The following commands are illustrative and have not been executed for this document. Validation status: NOT_TESTED. They assume a Linux host with The Sleuth Kit installed and a working copy named `case-image.dd`.

```bash
# Identify volume and file-system parameters
fsstat case-image.dd | head -n 50
```

Purpose: show file-system type, block size, and metadata layout. Expected output is a structured summary. A parse error usually means an unsupported file-system feature or a wrong image path. Record the block size before any recovery command.

```bash
# List live and deleted files with paths
fls -r -p case-image.dd > file-list.txt
fls -r -d -p case-image.dd > deleted-list.txt
```

Purpose: enumerate files. The first command lists live entries with paths. The second lists deleted entries. Expected output is one line per entry. An empty deleted list is a valid result and must not be reported as missing evidence without further checks.

```bash
# Read one metadata record
istat case-image.dd 2048
```

Purpose: display an inode's times, size, ownership, and block pointers. Expected output is a labeled record. Compare the reported size with the extracted file size to detect partial recovery.

A Python helper can convert common timestamp forms into a single display format.

```python
# Convert Unix seconds and Windows FILETIME to UTC. NOT_TESTED.
from datetime import datetime, timezone

def unix_to_utc(seconds: int) -> str:
    return datetime.fromtimestamp(seconds, tz=timezone.utc).isoformat()

def filetime_to_utc(value: int) -> str:
    if value == 0:
        return "unset"
    seconds = value / 10_000_000 - 11_644_473_600
    return datetime.fromtimestamp(seconds, tz=timezone.utc).isoformat()

print(unix_to_utc(1_700_000_000))
print(filetime_to_utc(133_500_000_000_000_000))
```

Objective: normalize two timestamp encodings. Dependencies: Python 3 standard library. Installation: system Python. Structure: two conversion functions and sample calls. Key detail: the constant 11644473600 is the number of seconds between the Windows epoch of 1601 and the Unix epoch of 1970. Execution: run in a scratch directory. Expected output: two ISO-formatted UTC times. Error handling: zero is treated as unset because many systems use zero to mean no value. Evidence integrity: the script does not touch any image. Limitations: it does not apply a local timezone and does not correct clock drift.

## Advanced Perspectives

Large environments produce many volumes with different file systems. A consistent inventory format helps. Record for each volume the image name, partition offset, file-system type, version, block size, feature flags, label, UUID, and hash. Store the inventory as structured data so automated tools can consume it.

Automation introduces risk. A script that loops over images must stop on parse errors rather than skip them silently. Each image should produce a status record with success or failure and the tool version used. Reviewers should be able to reconstruct exactly what the script did.

Snapshots and copy-on-write systems require different questions. A snapshot may preserve a view that no longer appears in the live tree. An examiner must ask which snapshot a file came from and whether the same content exists in several snapshots. Deduplication can make one stored block serve many logical files, which complicates size and attribution.

Anti-forensic behavior appears at the file-system layer. Timestamp forgery, deliberate wiping of slack space, and creation of many carved false positives are examples. Each has legitimate explanations too. Report indicators with a list of plausible causes and avoid a conclusion about intent without corroboration.

Encrypted file systems hide the structures discussed here. The container header may remain visible, but file names, allocation records, and journals are inside the encrypted region. Cross-domain background belongs in `04-Cryptography/`. The forensic conclusion must stop where the key is missing.

Emerging research focuses on fragment reassembly, per-file-system artifact catalogs, and validation of parsers against generated ground truth. A parser change can alter output for the same image, so regression testing matters. Any new technique should report measured error rates before it supports a finding.

## Summary

Every file system solves the same problems: naming, allocation, metadata, access control, and recovery. The solutions differ, but the forensic principles do not. Identify the structures, work on a copy, enumerate live and deleted entries, recover with a documented method, and keep observation separate from interpretation.

Continue with [[Files-and-Directories]] for naming structures, [[File-Allocation]] for space management, [[Metadata-File-System]] for record layouts, and [[File-Timestamps]] for time semantics.

## Comparing Designs in Practice

Choosing the right questions depends on the file-system family. Table 2 gives a compact guide. It is a starting point, not a substitute for reading the volume parameters.

| Question | FAT | NTFS | ext4 | APFS |
|---|---|---|---|---|
| Where is the name | Directory entry | Index entry and file record | Directory entry | Object map |
| Where is the time | Directory entry | Two attribute sets | Inode | Object properties |
| Where are the blocks | Cluster chain | Extent list | Extent tree | Extent map |
| What tracks free space | Allocation table | Bitmap | Bitmaps | Free-space objects |
| What records recent changes | Nothing standard | LogFile and UsnJrnl | Journal | Checkpoints |

The table explains why one workflow does not fit all cases. On FAT, a deleted entry may still carry a starting cluster and a size. Recovery is often straightforward when the cluster chain survives. On NTFS, an examiner should look at two time sets and at the update sequence number journal. On ext4, the inode and the journal are the main sources. On APFS, the snapshot in use must be identified before any statement about a live file.

### Identifying Before Interpreting

Identification is a discipline. An examiner who skips it can produce confident nonsense. A parser told the wrong block size reads names at wrong offsets and reports gaps that do not exist. A parser that ignores a feature flag may skip a directory index and report that a directory is empty.

Record the following before any artifact work. The file-system name and version. The block size. The volume size. The feature flags. The label and identifier. The tool and version that reported each value. If two tools disagree, record both and investigate rather than choosing the convenient one.

A synthetic validation image is useful here. Build a small image with known files, delete one, and run the same tools used in the case. If the tools recover the known file with the expected name and size, the workflow is credible for that file system. If they fail, the case result needs a caveat. Validation does not prove correctness for every image, but it reveals configuration errors.

### How Change Propagates

Every file-system operation touches several structures. Creating a file adds a directory entry, allocates blocks, updates a bitmap, and writes metadata times. Renaming a file changes directory entries and may update name attributes. Deleting a file changes the directory, the metadata record, and the allocation state. Writing content changes data blocks and times.

This propagation explains why single artifacts are weak and combinations are strong. A directory time alone cannot tell which file changed. A journal record alone cannot show the resulting live state. Together with a recovered entry and an inode, they form a sequence that can be checked.

Propagation also explains inconsistencies. A crash between two steps leaves a structure that does not match the others. A file system may replay a journal on mount and change what a later tool sees. That is why direct parsing of an image is preferred over mounting it.

### Scale and Reproducibility

A case with one image allows careful manual work. A case with hundreds of volumes needs automation. Automation must be reproducible. Log each command with its arguments and tool version. Store one status record per image. Stop on parse errors instead of skipping them. A skipped image can hold the key artifact, and a silent skip is worse than a visible failure.

Reproducibility also helps the reviewer. A reviewer should be able to take the case record, rebuild the working copies from the images, and obtain the same listing. If that is impossible, the record is incomplete. The goal is not to impress a reader with tool output. The goal is to let another examiner check the work.

## Questions and Answers

Why must block size be identified first? Every offset and extent is measured in blocks. A wrong block size shifts all later reads and produces false gaps. Record it before any artifact work.

Is a partition the same as a file system? No. A partition is a range of blocks described by a partition table. A file system is a structure formatted inside that range. They produce separate artifacts.

What is slack space? It is the unused part of the final block of a file. It can hold bytes from an earlier file. Report its contents as residue with unknown provenance.

Why do copy-on-write systems complicate recovery? They write new blocks instead of overwriting old ones, and snapshots may reference older versions. An examiner must name the view being parsed.

Does a volume label identify a disk? No. It is a human-chosen string that can be duplicated. Use it as a lead, not as proof of identity.

What is a journal? A log of intended metadata changes. It can preserve evidence of a recent change after the live structure has moved on. It is bounded and may have wrapped.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [APFS reference](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple. Accessed 2026-11-27.
- [SWGDE Best Practices for Forensic Imaging](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
