---
title: Inodes
aliases:
  - Index Nodes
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

# Inodes

> [!info]+ Key idea
>
> An inode is the metadata record that describes a file in many Unix-like file systems. It holds size, times, ownership, and block pointers, but not the file name. Deleted inodes often survive long enough to support recovery.

## Introduction

The term inode stands for index node. An inode is a fixed-size record that stores everything the file system needs to know about a file except its name and its bytes. Names live in directory entries. Bytes live in data blocks. The inode connects them.

Inodes are central to forensic work because they survive deletion. A deleted file's directory entry may be gone while its inode still holds times and block pointers. An examiner can read that inode, extract the blocks, and recover content. The same inode may also reveal when the file changed and how many names once pointed to it.

This note explains inode structure, numbering, block addressing, link counts, and deletion behavior. It compares inodes with NTFS file records and discusses interpretation limits. Related notes are [[Directory-Entries]], [[File-Allocation]], and [[Deleted-Files]].

> [!note]+ Family scope
>
> Inodes are a Unix-like concept. NTFS uses Master File Table records, and FAT uses directory entries. The forensic ideas carry over, but the field layouts do not.

## Fundamentals

Each file in an ext2, ext3, or ext4 file system has one inode. Directories also have inodes. The inode number is an index into an inode table. A directory entry stores that number beside a name.

An inode records the file mode, which includes the file type and permission bits. It records user and group identifiers, the logical size, timestamps, and a link count. It also records where the data blocks are. Flags in the inode control special behavior such as immutability or compression.

The name is deliberately absent. This design allows one file to have several names. Each name is a separate directory entry with the same inode number. This is a hard link. The inode's link count records how many names exist.

When a file is deleted, the link count drops. When it reaches zero, the file system marks the inode and its blocks free. The fields usually remain until the inode is reused. That window is the basis of inode-based recovery.

Inode numbers are reused. After an inode is freed, a later file may take the same number. A report should not treat an inode number as a permanent identity. It identifies a record at a point in time.

Reserve inodes exist for system use. ext4 keeps a group of inodes that only privileged processes can allocate. A full inode table can prevent new files even when data blocks remain free. This condition affects what artifacts can exist on a volume.

## Technical Internals

A traditional ext4 inode is 256 bytes. The exact size is recorded in the superblock and can be larger with certain features. The inode contains a mode field, owner and group identifiers, a size field, access time, change time, modification time, deletion time, group identifier, link count, block count, flags, and block pointers.

Block pointers describe where content lives. Older ext2 and ext3 inodes use 15 pointers. The first twelve point directly to blocks. The thirteenth points to a block of pointers, called single indirect. The fourteenth points to a double indirect block, and the fifteenth to a triple indirect block. This scheme lets a file grow while keeping the inode small.

ext4 introduced extents. An extent records a logical start, a physical start, and a length in blocks. A short file may keep extents inside the inode. Larger files use an extent tree stored in separate blocks. Extents reduce metadata overhead and improve locality. An examiner must know which scheme the inode uses before reading its pointers.

Inline data is another ext4 feature. Very small files can store their bytes inside the inode itself. Recovery then reads content from the inode record rather than from data blocks. A tool that ignores this feature reports an empty result.

The link count has two forms. A normal link count tracks names in directories. A large-file count can overflow the 16-bit field on older systems. ext4 provides a separate 32-bit field for the extra count when needed.

Inode allocation uses bitmaps. Each block group has an inode bitmap with one bit per inode. A set bit means the inode is in use. After deletion, the bit is cleared. The inode table entry itself stays until reused.

Timestamps in an ext4 inode include access, modification, change, and deletion times. The change time records when the inode metadata changed. The deletion time records when the file was deleted, when that field is supported. These fields use Unix epoch seconds with extra bits for nanoseconds in some layouts.

NTFS file records are the closest equivalent. A record is usually 1024 bytes and holds multiple attributes. `$STANDARD_INFORMATION` holds times and flags. `$FILE_NAME` holds names and another set of times. `$DATA` holds content or extent lists. NTFS file records can hold multiple names and multiple data streams, which an inode cannot express directly.

## Forensic Analysis

Inode analysis begins with identification. Read the inode number from a directory entry or from tool output. Confirm the file-system block size and inode size. Then read the record with a parser such as `istat` or `debugfs`.

Times require careful handling. The modification time describes when content last changed according to the host clock. The change time describes when metadata last changed. The access time describes when the file was last read, though many systems no longer update it on every read. The deletion time may be set when the file is deleted. None of these values proves when a person acted.

The link count supports specific inferences. A count of one means one name points to the inode. A count greater than one means multiple names, assuming no overflow. A count of zero after deletion is expected. A count of zero on a live inode suggests inconsistency or a tool-specific state.

Block pointers determine recovery. If the pointers are intact, `icat` can read the content. If they were overwritten, content may still be recoverable by carving. If the file was fragmented, an extent list is more useful than a contiguous assumption. Compare the inode's recorded size with the recovered file size.

Deleted inode analysis has limits. The inode may be partly overwritten. The times may be stale. The data blocks may have been reused. The file name may not be recoverable if the directory entry is gone. State each limitation in the report.

Inode reuse creates ambiguity. A freed inode can be assigned to a new file. The old fields may be partially overwritten, producing a record that mixes two files. A carved content match does not prove that the inode originally belonged to that content.

Correlate inode times with directory and journal evidence. A directory's modification time may bracket a deletion. A journal transaction may record the inode change. Agreement across structures raises confidence. Disagreement requires an explanation such as clock drift or delayed writes.

## Practical Implementation

The following commands are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy.

```bash
# List entries and their inode numbers
fls -r -p case-image.dd > output/inode-list.txt
```

Purpose: map names to inode numbers. Expected output includes a marker, an inode number, and a path. Deleted entries appear with a deletion marker. An empty result means no directory entries were parsed.

```bash
# Read one inode record
istat case-image.dd 2048
```

Purpose: show times, size, ownership, link count, and block pointers. Expected output is a labeled record. Record the raw values before converting times. A parse error suggests an unsupported feature or a wrong inode number.

```bash
# Extract content by inode number
icat case-image.dd 2048 > output/inode-2048.bin
sha256sum output/inode-2048.bin > output/inode-2048.sha256
```

Purpose: write the inode's data blocks to a separate file and hash it. Expected output is a recovered file and a digest. A zero-length result means the pointers were missing or the inode used inline data that the tool did not handle.

A Python helper can convert an ext4 timestamp and display it with an explicit timezone.

```python
# Convert an ext4 seconds field to UTC. NOT_TESTED.
from datetime import datetime, timezone

def format_inode_time(seconds: int, extra_nanos: int = 0) -> str:
    base = datetime.fromtimestamp(seconds, tz=timezone.utc)
    return base.isoformat(timespec="microseconds") if extra_nanos else base.isoformat()

print(format_inode_time(1_700_000_000))
print(format_inode_time(1_700_000_000, 250_000_000))
```

Objective: format an inode time with explicit UTC. Dependencies: Python 3 standard library. Installation: system Python. Structure: a function that accepts seconds and optional nanoseconds. Key detail: timezone.utc makes the assumption visible. Execution: run in a scratch directory. Expected output: two ISO-formatted times. Error handling: out-of-range values raise errors; validate before use. Evidence integrity: no image is touched. Limitations: the function does not correct clock drift and does not apply a local timezone.

## Advanced Perspectives

Bulk inode analysis requires a consistent schema. Record image identifier, inode number, file type, size, all time fields with raw values, link count, owner, flags, extent list, allocation state, and recovery outcome. Add the tool and version that produced each field.

Extents can be validated. An extent that points outside the volume is invalid. An extent whose logical and physical starts disagree with the file's structure suggests damage. A sparse extent gap means holes that read as zeros. Record validation results beside the parsed values.

Inline data changes recovery. Files smaller than about 60 bytes may live inside the inode on ext4 with the appropriate feature. A carving tool that scans only data blocks misses them. An examiner should check inode flags and tool support when a small file is expected.

Copy-on-write file systems do not use inodes in the same way. Btrfs uses b-tree items and extents. APFS uses objects with identifiers. The forensic questions remain similar: where is the content, what are the times, and how many references exist. The field names differ.

Encrypted volumes hide inodes inside the encrypted region. A container header may be visible, but inode tables are not readable until unlock with a known key. The decrypted view is derived evidence. Cross-domain background belongs in `04-Cryptography/`.

Anti-forensic indicators include inode times set to future values, link counts inconsistent with directory entries, and inode tables with unusual zero patterns. Legitimate tools can produce the same patterns. Report indicators with alternative explanations.

Research covers inode recovery from residual table entries, detection of reused inodes through partial field overwrites, and validation of extent parsers against generated images. Any new method should report measured accuracy and false-positive rates.

## Summary

An inode is the metadata record that connects a name to data blocks. It holds times, size, ownership, and location, but not the name. Deleted inodes often survive, which makes them a primary recovery source. Strong analysis records raw fields, states the timezone assumption, checks extent validity, and avoids claims about people or intent.

Continue with [[Directory-Entries]] for the name side of the mapping, [[File-Timestamps]] for time semantics, and [[Deleted-Files]] for the complete deletion and recovery sequence.

## Inode Analysis in Practice

The example below is invented for teaching. It shows how an inode record becomes a recovery result and a set of limits.

An examiner finds a deleted entry with inode number 61120 in a synthetic ext4 image. The superblock reports a block size of 4096 bytes and 256-byte inodes. The examiner records both values. Without them, an extent pointer could be read at the wrong offset.

The examiner reads the inode. The mode field identifies a regular file. Numeric owner and group identifiers are recorded. Logical size is 30000 bytes. Link count is zero. Access, modification, change, and deletion times are recorded in UTC with raw values kept. Flags include extent-based storage. The extent tree lists three runs of blocks.

Content extraction produces a 30000-byte file. Its digest matches a known lab original. The examiner records the inode number beside the output filename so the link is explicit. A second deleted inode has no valid extents. The examiner does not call it empty. The record may have been partly overwritten, or the file may have used inline data that the tool did not parse.

The examiner then checks consistency. The inode's block count implies eight allocated blocks, while the extents list nine. The difference needs an explanation. A sparse hole, a metadata error, or a partially overwritten extent can all produce it. The examiner records the mismatch and avoids a firm conclusion.

Times are handled carefully. The modification time is older than the change time. That pattern can indicate a permission change after the last content write. It can also result from a copy operation. The examiner lists both explanations. No sentence claims that a person acted at either time.

### Inode Reuse

Inode numbers are recycled. After an inode is freed, the file system may assign it to a new file. The new record overwrites some fields and leaves others. The result can look like a file with inconsistent size, times, and pointers.

A report should treat an inode number as a reference to a record at one moment. It is not a permanent file identity. When evidence of reuse exists, state that the fields may describe two different files. Do not extract content and attribute it to the older name without corroboration.

### Inline Data and Small Files

ext4 can store very small files inside the inode. A tool that reads only data blocks reports an empty or missing result. When a small file is expected and recovery fails, check the inode flags and the tool's support for inline data. Record the check even when it produces no content.

This case also affects carving. A file that never occupied a data block leaves no signature in unallocated space. Absence of a carved result is expected. It does not mean the file never existed.

### Comparing with NTFS Records

NTFS file records answer similar questions with different fields. A record holds attributes rather than one fixed block of metadata. Two time sets can disagree. A record can hold several names and several data streams. An inode-based report should not be copied into an NTFS case without changing the field names and the interpretation rules.

Table 2 gives a short comparison.

| Question | ext4 inode | NTFS file record |
|---|---|---|
| Name | In directory entry | In name attribute and index |
| Times | In inode fields | In two attribute sets |
| Location | In extents | In data attribute extents |
| Ownership | Numeric identifiers | Security identifier |
| Multiple names | Hard links | Hard links and streams |

### Record Keeping

A good inode record includes the raw field values, the tool that read them, the source image, and the byte offset of the record if available. It includes the conversion used for each time. It includes the extraction command and the digest of the output file. It includes any mismatch found during validation.

This detail matters because inode analysis is easy to repeat incorrectly. A different tool with a different feature-flag assumption may parse the same record differently. Keeping the raw values lets a reviewer know which interpretation was chosen.

## Questions and Answers

Does an inode contain the file name? No. The name lives in a directory entry that references the inode number. This is why content can be recovered without a name.

What does a link count of zero mean? The inode no longer has a live name. It is typical after deletion. It does not prove that the data blocks are gone.

Can an inode number identify a file permanently? No. Numbers are reused. Treat the number as a reference to a record at one moment.

What are extents? Runs of contiguous blocks described by a logical start, a physical start, and a length. Extents replace older direct and indirect pointers in ext4.

What is inline data? Small file content stored inside the inode itself. A tool that reads only data blocks misses it. Check flags when a small file is expected.

Can inode times prove a person's action? No. They record file-system events measured by a host clock. State the timezone and clock limits.

What if extents point outside the volume? The record is invalid or misparsed. Check the block size and feature flags before treating it as evidence of damage.

How does an inode differ from an NTFS file record? An inode is a fixed record with attributes in fields. An NTFS record holds multiple attributes, two time sets, and possibly several names or streams.

Why keep raw inode values? Parsers differ in feature support. Raw values let another examiner repeat the interpretation with a different tool.

## Practice Scenarios

A learner creates a small file, records its inode number, and deletes it. Reading the inode after deletion shows a zero link count and intact extents. The learner extracts the content and compares the digest with the recorded original. The match confirms that the inode still described the right blocks.

A second learner creates a file smaller than the inline-data threshold on an ext4 image with that feature. She looks for the content in data blocks and finds nothing. Checking the inode flags reveals that bytes are stored inside the record. The exercise shows why tool feature support matters.

A third learner examines a fragmented file with three extents. She validates each extent against the volume size and records them. One extent points beyond the volume. She reports a parse error rather than treating the value as evidence of damage.

A fourth learner compares an ext4 inode with an NTFS file record for a similar file. The field names differ and NTFS has two time sets. The learner writes two separate records instead of forcing one schema onto both file systems.

## References

- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [debugfs manual](https://www.man7.org/linux/man-pages/man8/debugfs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
