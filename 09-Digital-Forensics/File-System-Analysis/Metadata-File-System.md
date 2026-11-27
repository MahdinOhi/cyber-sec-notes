---
title: File System Metadata
aliases:
  - Metadata in File Systems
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

# File System Metadata

> [!info]+ Key idea
>
> File system metadata is the record of a file's existence. It holds names, times, size, ownership, permissions, and location. Those fields often survive after content is deleted, which makes metadata a primary forensic source.

## Introduction

Every file system separates content from description. The bytes of a document are content. The name of the document, its size, its times, and the location of its blocks are metadata. An examiner can often reconstruct what happened to a file even when its content is gone, because metadata persists in structures the operating system does not erase immediately.

This note explains the categories of metadata, where they are stored in common file systems, and how to interpret them. Related notes cover specific fields in more depth: [[Inodes]], [[Directory-Entries]], [[File-Timestamps]], [[File-Permissions-FS]], and [[File-Attributes]].

> [!warning]+ Metadata is mutable
>
> A metadata value records a state at a moment, not a permanent fact. Tools, copies, and clocks can change it. Always separate the observed value from the event you infer from it.

## Fundamentals

Metadata answers five questions about a file. What is it called? How large is it? When did its fields change? Who owns it and who may use it? Where are its bytes?

Metadata exists at three scopes. File-level metadata describes one file. Directory-level metadata describes a directory and its entries. Volume-level metadata describes the formatted region, such as its label, identifier, block size, and feature flags.

Some metadata is visible through ordinary tools. A file browser shows names, sizes, and modified times. Other metadata is hidden. Allocation state, link counts, deleted entry remnants, and journal records require direct parsing of the image.

Deletion affects metadata in different ways. A directory entry may be removed while an inode remains. An inode may be marked free while its time fields stay. A journal may keep a record of a change that the live tree no longer shows. Recovery exploits these gaps.

Metadata can be copied. When a file is copied, the new file often gets new times. When a file is moved within a volume, its name entry may change while other fields stay. When a file is moved between volumes, more fields change. Understanding these patterns prevents wrong conclusions about activity.

## Technical Internals

Unix-like file systems store most file metadata in an inode. An ext4 inode holds the file mode, owner and group identifiers, size, several timestamps, link count, block or extent pointers, and flags. The inode does not hold the file name. Names live in directory entries that reference the inode number.

NTFS stores metadata as attributes inside file records in the Master File Table. The `$STANDARD_INFORMATION` attribute holds times, flags, ownership, and security identifiers. The `$FILE_NAME` attribute holds one name, a namespace, and a second set of times. The `$DATA` attribute holds content or a reference to it. A single file record can hold several attributes of the same type.

FAT stores metadata inside directory entries. A short entry holds the name, attributes, starting cluster, and size. There is no separate inode. Long names use additional entries. Time fields have coarse resolution compared with NTFS or ext4.

APFS stores metadata in objects within a container. Files and directories are objects with properties such as creation time, modification time, and identifier. Snapshots preserve object versions. The same logical file can have different metadata in different snapshots.

Volume-level metadata lives in a superblock, volume header, or equivalent structure. It includes the file-system type, version, block size, feature flags, label, and identifier. Some systems store a creation or last-modification time for the volume itself.

Table 1 compares where core metadata lives.

| Metadata field | ext4 | NTFS | FAT |
|---|---|---|---|
| Name | Directory entry | `$FILE_NAME` attribute and index | Directory entry |
| Size | Inode | `$STANDARD_INFORMATION` and `$DATA` | Directory entry |
| Times | Inode | Two attribute sets | Directory entry |
| Ownership | Inode | Security descriptor | Not present |
| Permissions | Inode mode bits | Security descriptor | Attribute flags |
| Location | Inode extents | `$DATA` extent list | Starting cluster and FAT chain |
| Deletion state | Link count and bitmaps | File record flags and bitmap | Leading byte of entry |

Timestamps use different encodings. Unix-like systems store seconds or nanoseconds since the Unix epoch. NTFS stores 100-nanosecond intervals since 1601. FAT stores date and time fields with limited resolution. Conversion must account for timezone and for the possibility that the host clock was wrong.

Security metadata also varies. Unix-like systems use mode bits and owner identifiers. NTFS uses access control lists in security descriptors. FAT has only simple attribute flags such as read-only, hidden, system, and archive. Forensic interpretation of permissions depends on the platform. See [[File-Permissions-FS]] and [[File-Attributes]].

Journals store metadata changes as transactions. A journal record can show that an inode's size changed or that a directory entry was added. The record may outlive the live structure it describes. Journal analysis requires matching transaction identifiers to structures, which is covered in [[Journaling]].

## Forensic Analysis

Start with provenance. Record which tool produced each metadata value and from which structure. A time from a directory index and a time from a file record are different observations even when they show the same number. Label the source.

Look for internal disagreement. NTFS `$STANDARD_INFORMATION` and `$FILE_NAME` times can differ. A large difference may indicate a rename, a copy, or timestamp manipulation. It can also result from normal cross-volume moves or from tools that set times deliberately. List explanations before choosing one.

Compare metadata with allocation state. A live file with a link count of zero is inconsistent. A deleted entry pointing to an inode that is still allocated suggests a recent deletion. A file whose size exceeds its allocated blocks suggests sparse storage or an incomplete write. Each inconsistency is a clue, not a conclusion.

Track directory-level metadata. Directory time fields change when entries are added or removed. A directory modified time can bracket a file deletion even when the file's own times were changed. Parent directory records are therefore part of deletion analysis.

Use metadata to scope recovery. An inode with intact extent pointers is a good recovery candidate. An inode whose pointers were overwritten may still be recoverable by carving. A file with a small size and one block leaves little residue. A file that grew and shrank may leave old versions in unallocated space.

Correlate across sources. Metadata times can be compared with application logs, journal records, and network events. Agreement raises confidence in a sequence. Disagreement may reflect clock drift, timezone conversion, or delayed writes. State the assumption used for each conversion.

Respect limits. Metadata does not prove who performed an action. It does not prove intent. It does not prove that a time value equals real-world time. A file with no suspicious metadata may still be relevant. A file with suspicious metadata may be entirely ordinary.

## Practical Implementation

The commands below are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy.

```bash
# Read file-system parameters before interpreting metadata
fsstat case-image.dd | head -n 45
```

Purpose: identify type, block size, and feature flags. Expected output is a structured summary. Without this step, later offsets and field meanings may be wrong.

```bash
# Show inode metadata for a file of interest
istat case-image.dd 2048
```

Purpose: display size, times, ownership, link count, and block pointers. Expected output is a labeled record. Record the values exactly before converting times.

```bash
# Fluent metadata query for NTFS-style images
fls -r -p case-image.dd > output/paths.txt
```

Purpose: list paths for correlation with metadata records. Expected output is a text listing. The marker at the start of each line indicates file type and deletion state.

A Python helper can compare two time fields and report the difference.

```python
# Compare two metadata time fields. NOT_TESTED.
from datetime import datetime, timezone

def to_utc(seconds: int) -> datetime:
    return datetime.fromtimestamp(seconds, tz=timezone.utc)

standard_time = 1_700_000_000
file_name_time = 1_700_003_600
delta = to_utc(file_name_time) - to_utc(standard_time)

print("difference seconds:", int(delta.total_seconds()))
print("difference hours:", delta.total_seconds() / 3600)
```

Objective: quantify disagreement between two time fields. Dependencies: Python 3 standard library. Installation: system Python. Structure: a conversion function and a subtraction. Key detail: both inputs must use the same epoch and unit before comparison. Execution: run in a scratch directory. Expected output: two difference lines. Error handling: invalid inputs raise errors; validate ranges first. Evidence integrity: no image is touched. Limitations: the script does not correct clock drift or timezone and does not interpret why the fields differ.

## Advanced Perspectives

Metadata normalization at scale requires a common schema. Store for each file the source image, inode or record number, path or partial path, name source, all time fields with their structure and raw value, size, owner, permissions, allocation state, and recovery method. A schema prevents a later analyst from mixing unlike fields.

Application metadata adds another layer. Documents, archives, and databases store their own timestamps inside content. Those values may differ from file-system times. A document creation time, for example, can be older than the file-system creation time when the file was copied. Compare the two and explain the difference rather than choosing one.

Cloud sync clients create metadata artifacts. Placeholder files may carry file-system times that describe the sync event, while the document's internal times describe authorship. Correlate with client configuration and network records before attributing activity.

Encrypted containers hide file-level metadata. Only container-level fields such as version, cipher, and key slots are visible before unlock. After unlock with a known key, the decrypted view has its own metadata, which is derived evidence and must be labeled. Cross-domain background belongs in `04-Cryptography/`.

Anti-forensic indicators include time fields set to impossible values, mismatched duplicate times, and metadata that contradicts journal records. These patterns also arise from legitimate tools such as backup software and migration utilities. Report a pattern with alternative explanations, not a conclusion about intent.

Research focuses on metadata carvings that rebuild file records from residual bytes, on detecting timestamp manipulation through internal inconsistency, and on validating parsers against generated images with known values. A new parser must be tested for both correct fields and silent omissions.

## Summary

Metadata is the record of a file's existence. It lives in inodes, file records, directory entries, volume headers, and journals. It survives deletion in ways content often does not. Good analysis records the source of every value, compares fields for disagreement, and stops short of claims about people or intent.

Continue with [[File-Timestamps]] for time semantics, [[File-Permissions-FS]] for access control, [[File-Attributes]] for flag fields, and [[Deleted-Files]] for the deletion sequence.

## Metadata in a Worked Examination

A worked sequence shows how metadata fields become a report. The facts below are invented.

The examiner starts with a synthetic ext4 image. Identification confirms block size 4096 and a known inode size. The examiner records those values because every later field depends on them. The image is a working copy, and its hash matches the image hash recorded at acquisition.

Enumeration produces a file list with inode numbers. One entry is marked deleted and carries inode number 61120. The examiner reads the inode and records the raw fields. Logical size is 6144 bytes. Link count is zero. The modification time, change time, and deletion time are each recorded in UTC with the raw value beside the converted value. The block pointers list two extents.

The examiner extracts the content by inode number. The recovered file is 6144 bytes, which matches the logical size. Its digest is recorded. The directory entry residue supplies a name. The parent directory is located and its own entry is live, so a full path is reconstructed. The examiner labels the name source as deleted directory entry, not live entry.

Next the examiner looks for disagreement. The deletion time is later than the change time by several minutes. The directory modification time falls close to the deletion time. The journal contains a transaction that is consistent with a directory change. Three sources now support a sequence, but none identifies a person.

The examiner checks ownership and permissions. The numeric user identifier is recorded first. A name is resolved from a local account database and labeled as a resolution, not as a raw field. The mode shows that the owner could write the file. The examiner states that this shows opportunity, not action.

The report has three sections. Observations list raw values and source structures. Interpretations list supported statements, such as a file that was deleted after a metadata change. Limitations list what is unknown, including who acted, whether the clock was accurate, and whether an older version of the file exists in unallocated space.

### Metadata Gaps

Gaps are common. An inode may be reused, leaving mixed fields. A directory entry may be overwritten so that only part of the name remains. A journal may have wrapped and lost the relevant transaction. A time field may be zero because the file system did not support it. Each gap should be recorded rather than filled.

A zero time is a special case. Some systems write zero to mean unset. Others write zero for a valid reference time. The examiner must know the file system rule before interpreting it. Reporting zero as a real event is a common error.

A mismatch between size fields is another case. The logical size in an inode may exceed the allocated blocks for a sparse file. A carved file may be longer than the recorded size because the carver included slack. Record both values and explain the difference.

### Metadata Sources Compared

Different structures carry different confidence. A live directory entry is strong evidence of a current name. A deleted entry is strong evidence of a former name but weak evidence of timing. A journal record is strong evidence that a transaction was written but weak evidence that the change persisted. A carved header is strong evidence of a format signature but weak evidence of a complete file.

Table 2 summarizes this grading.

| Source | Strong for | Weak for |
|---|---|---|
| Live directory entry | Current name and reference | Past versions |
| Deleted directory entry | Former name bytes | Exact event time |
| Inode or file record | Size, times, location | Human action |
| Journal transaction | Sequence of writes | Final state |
| Volume header | Type and parameters | File-level facts |
| Carved header | Format presence | Name and provenance |

### Reproducing the Work

Reproducibility requires that another examiner can repeat each step. Keep the tool name, version, command, image path, and output path in the record. Keep raw output files, not only summaries. If a value was converted from one time base to another, keep both the raw and converted forms. If a name was resolved from an account database, name the database and its source.

A case record that meets these standards is slow to write and fast to review. A case record that omits them is quick to write and impossible to check. The extra effort is part of the forensic work, not paperwork around it.

## Questions and Answers

What metadata survives deletion? Often inode or file record fields, directory name residue, allocation state, and journal records. Which fields survive depends on later activity and on the file system.

Why are two time sets useful in NTFS? They come from different attributes and can disagree. A difference can indicate a copy, a rename, or a tool that set times. Record both instead of choosing one.

Can metadata prove ownership? No. It records numeric identifiers and stored names. Names can be resolved from a database that may have changed. Report the raw values first.

What does a zero time field mean? It may mean unset, or it may be a valid reference value. The rule depends on the file system. Check before interpreting it as an event.

Why keep raw values beside conversions? A reviewer may use a different timezone or a newer parser. Raw values let the conversion be repeated without returning to the image.

How reliable is a carved file? It is a candidate until structurally validated. A header match proves a signature. It does not prove a complete file or a name.

What is application metadata? Time and author fields stored inside document content. These can differ from file-system times. Compare them and explain the difference.

Should metadata be reported as a conclusion? No. It is an observation. Interpretations and limits belong in separate statements beside it.

## Practice Scenarios

A learner records metadata for a synthetic file before deleting it. After deletion, she reads the inode again and compares fields. Size and times remain. Link count is zero. Block pointers still resolve. The exercise shows which fields survive and which change.

A second learner examines an NTFS file with two time sets. The standard times show a recent change. The name times show an older creation. Rather than choosing one, the learner writes both into a table and lists copy and rename as explanations. The report remains useful even though no single cause is proven.

A third learner finds an inode whose fields describe two different files. The name residue belongs to one file and the block pointers to another. The learner reports inode reuse and does not extract content under the old name.

A fourth learner validates a tool on a generated image with known metadata. The tool reads every field correctly except one feature-dependent time. The learner records that gap and adds a caveat to later reports produced with the same tool version.

## References

- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [Autopsy digital forensics platform](https://www.autopsy.com/) — Basis Technology. Accessed 2026-11-27.
