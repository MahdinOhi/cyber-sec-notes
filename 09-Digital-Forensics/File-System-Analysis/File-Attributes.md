---
title: File Attributes
aliases:
  - File System Flag Fields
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

# File Attributes

> [!info]+ Key idea
>
> Attributes are bit flags stored in file metadata. They control visibility, writing, archiving, compression, and special handling. A flag can explain tool behavior, but it does not prove intent or a person's action.

## Introduction

A file attribute is a single bit or field in a metadata record that changes how the file system or an application treats a file. Attributes are not permissions. Permissions decide who may act. Attributes decide how an object behaves.

Common examples include hidden, system, read-only, and archive. Other flags mark compression, encryption, sparse storage, immutability, or append-only behavior. Some flags are set automatically by the operating system. Others are set by applications or administrators.

This note explains attribute fields in FAT, NTFS, and ext4. It describes how to interpret them and where interpretation can go wrong. Related notes are [[File-Permissions-FS]], [[Metadata-File-System]], and [[File-Allocation]].

> [!note]+ Terminology
>
> A flag is a bit with a specific meaning. Setting a flag does not create content. It changes the rules applied to existing content.

## Fundamentals

FAT stores attributes in one byte of each short directory entry. The classic bits mark read-only, hidden, system, volume label, directory, and archive. A file can have several bits set at once. The archive bit is commonly cleared by backup software after a file is archived.

NTFS stores attributes in file record flags and in the `$STANDARD_INFORMATION` attribute. Flags include read-only, hidden, system, archive, temporary, and offline. Additional states such as compressed and sparse are recorded in attribute headers. Encrypted files carry an encryption flag.

ext4 stores flags in the inode. Common flags include immutable, append-only, no-dump, no-atime, compressed, and extent-based storage. Immutable prevents modification even by privileged users until the flag is removed. Append-only allows writes only at the end of the file.

Some flags are visible to ordinary tools. A hidden file may not appear in a default directory listing. A system flag may affect boot behavior. Other flags are invisible unless a low-level parser reads the raw fields.

Attributes have forensic value in three ways. They can explain why a file was not seen by a user. They can explain why a write failed or succeeded. They can indicate that a tool changed the file's handling. Each use supports a narrow statement, not a narrative.

## Technical Internals

The FAT attribute byte uses bit positions from 0 to 5 for classic flags. Bit 0 marks read-only. Bit 1 marks hidden. Bit 2 marks system. Bit 3 marks volume label. Bit 4 marks directory. Bit 5 marks archive. Long file name entries use a different attribute value to identify themselves. A deleted short entry has a special first-byte marker rather than an attribute change.

NTFS file record flags are stored in the file record header. A hidden or system flag there affects visibility. `$STANDARD_INFORMATION` carries additional flags. Attribute headers in `$DATA` can mark a stream as compressed or sparse. A compressed attribute stores data in compressed units. A sparse attribute records allocated and initialized sizes separately from the logical size.

NTFS encryption uses the Encrypting File System flag. The content is encrypted by the operating system. An examiner can see the flag without a key, but cannot read the plaintext. A recovery agent key may exist in an enterprise setting. That is an operational question, not a forensic inference.

ext4 inode flags are stored in a 32-bit field. The immutable flag prevents writes, deletes, renames, and link changes. The append-only flag permits only writes to the end. The no-atime flag suppresses access-time updates. The no-dump flag tells backup tools to skip the file. The extent flag indicates extent-based block mapping.

Extended attributes are separate from these flags. They are name-value pairs stored in extra blocks and referenced by the inode. They can hold access control lists, security labels, and application metadata. A parser that reads only the flag field misses them.

Flags interact with tools. A read-only flag may cause an editor to refuse a write. A hidden flag may hide a file from a default listing. A no-atime flag may preserve an old access time. An examiner must know these effects before interpreting a gap in tool output.

## Forensic Analysis

Record raw flag values with the tool that produced them. A bit value is an observation. A statement about what a user saw or did is an interpretation that requires more evidence.

Use flags to explain absence. A hidden file may be missing from a default listing but still exist. A system flag may suppress display. An offline flag in NTFS may point to data stored elsewhere, such as in a cloud tier. Absence from one tool's output is not absence from the volume.

Use flags to explain write behavior. An immutable ext4 file could not be changed without removing the flag. An append-only file could receive new content but not overwrite old content. A read-only FAT file may still be deleted by an operating system that ignores the flag. Rules vary by platform, so state the platform assumption.

Be careful with flags that look suspicious. A hidden system file in a root directory can be part of a normal installation. An encrypted flag can be ordinary protection. An immutable flag can be a hardening measure. List legitimate explanations before suggesting manipulation.

Attributes can change. Backup software clears archive bits. Security tools set hidden or system flags on quarantine files. Installation scripts set special bits. A flag observed now may not reflect the state at the time of an earlier event. Use metadata times as a weak bracket only.

Correlate with content and context. A hidden file with executable content in an unexpected directory deserves review. A hidden file that is part of a known application package does not. The same flag has different meaning in different contexts.

## Practical Implementation

The commands below are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy for image analysis, and local synthetic files for practice.

```bash
# Show raw file attributes on a local synthetic file
lsattr synthetic-file.txt
```

Purpose: display ext4 attribute flags on a lab host file. Expected output is a string of flag letters and the filename. A minus sign marks an unset flag. Use this to practice flag reading before parsing an image.

```bash
# Show DOS-style attributes on a local synthetic file
attrib synthetic-file.txt
```

Purpose: display Windows-style attribute letters where the command is available. Expected output is letters such as R, H, S, or A. This command applies to a lab host, not to evidence media.

```bash
# Read inode flags from an image record
istat case-image.dd 2048
```

Purpose: show metadata including flags for one inode. Expected output is a labeled record. Record the raw flag value before translating it into a description.

A Python helper can decode FAT attribute bits.

```python
# Decode a FAT attribute byte. NOT_TESTED.
def decode_fat_attributes(value: int) -> list[str]:
    names = {
        0x01: "read-only",
        0x02: "hidden",
        0x04: "system",
        0x08: "volume-label",
        0x10: "directory",
        0x20: "archive",
    }
    return [name for bit, name in names.items() if value & bit]

print(decode_fat_attributes(0x21))
print(decode_fat_attributes(0x06))
```

Objective: translate a raw attribute byte into named flags. Dependencies: Python 3 standard library. Installation: system Python. Structure: a dictionary of bit masks and a list comprehension. Key detail: multiple bits can be set at once. Execution: run in a scratch directory. Expected output: two lists of flag names. Error handling: unknown bits are ignored; add a check if strict validation is needed. Evidence integrity: no image is touched. Limitations: the function does not handle long-name entries or deleted-entry markers.

## Advanced Perspectives

Bulk analysis should store attributes in a normalized form. Record the raw value, the decoded names, the source structure, and the tool version. A flag name without its raw value prevents later review.

Attribute changes create timeline events. An archive bit cleared by backup software, an immutable flag set after installation, and an encryption flag added during a policy rollout all mark changes. These events can be compared with logs. Neither the flag nor the log proves a person's action.

Cloud tiers complicate offline flags. A file marked offline may have content held by a sync client rather than in the local data blocks. The file-system metadata then describes a placeholder. Correlate with client configuration before reporting the file as absent locally.

Encrypted file systems hide attributes inside the encrypted region. Container-level metadata remains visible. After unlock with a known key, attributes are part of the decrypted view and must be labeled as derived evidence. Cross-domain background belongs in `04-Cryptography/`.

Anti-forensic indicators include hidden flags on unexpected executables, immutable flags on logs, and flags that contradict application behavior. Legitimate hardening produces similar patterns. Report indicators with alternatives.

Research focuses on correlating flag changes with journal transactions, on detecting flag-based deception in directory trees, and on validating decoders across file-system versions. New methods require measured accuracy against generated datasets.

## Summary

Attributes are flag fields that change file behavior. FAT uses an attribute byte. NTFS uses file record flags and attribute headers. ext4 uses inode flags. Record raw values, decode them with a stated tool, and use them to explain observation gaps or write behavior. Do not treat a flag as proof of intent.

Continue with [[File-Permissions-FS]] for access rules, [[Metadata-File-System]] for record layouts, and [[File-Timestamps]] for the fields that bracket changes.

## Worked Attribute Example

The example below is invented for teaching. It shows how a flag becomes a careful statement.

An examiner has a synthetic FAT image. A directory entry has attribute byte 0x21. Decoding gives two bits. Bit 0 marks the file read-only. Bit 5 marks the archive state. The examiner records the raw byte and the decoded names. She does not describe the file as protected, because FAT read-only flags are easy to ignore.

A second entry has attribute byte 0x06. Decoding gives hidden and system. The examiner records both. She notes that a default listing may not show this file. When she compares the tool listing with a raw directory scan, the raw scan finds the name. That observation explains the gap between the two listings.

A third entry has the volume-label bit set. The examiner does not treat it as a file. She records it as a label entry and excludes it from file counts.

On an ext4 volume in the same case, one inode has the immutable flag set. The examiner records the raw flag value and the tool that decoded it. She states that modifying that file would require removing the flag first. She does not conclude that someone tried to protect the file. Hardening scripts and package managers set such flags.

Another ext4 inode has the no-atime flag. Its access time is old. The examiner notes that the flag suppresses access-time updates. The old value therefore cannot be used as evidence that the file was never read. This is a case where a flag changes the meaning of another artifact.

### How Flags Mislead

Flags mislead when examiners treat them as intent. A hidden flag may come from an application that hides its configuration. A system flag may be set by an installer. An archive bit is routinely cleared by backup software. An immutable flag may be part of a security baseline.

Flags also mislead through tool behavior. A listing tool with default settings omits hidden entries. A search tool may skip files marked offline. A parser that does not understand an ext4 feature flag may report wrong values. Record the tool settings beside the flag value.

### Attribute Changes as Events

A flag change is a metadata event. The metadata change time in an inode or a file record may move when a flag is set. A journal transaction may record the change. Correlate these sources before reporting a sequence. Neither source identifies the actor.

A report can say that a flag was observed at examination time. It cannot say when the flag was set unless a change record supports that. It cannot say who set it without a log or other evidence.

### Cloud Tiers and Offline Flags

NTFS offline flags sometimes indicate that content is held by a sync client rather than stored locally. A file with this flag may appear in the directory tree but hold a placeholder. The examiner should check sync configuration and application records. Reporting the file as locally stored content would be wrong.

The same issue appears with sparse files. A sparse file reports a large logical size but holds few blocks. Flags and size fields together reveal the condition. Hash the logical view if a digest is needed, and state that holes read as zeros.

### Checklist

Record the raw flag value first. Record the tool and version that decoded it. Record the source structure. State the platform rule that gives the flag meaning. Explain any gap in tool output that the flag may cause. List at least one legitimate cause before suggesting manipulation. Correlate with time fields and journals before reporting a change sequence.

## Questions and Answers

What is the difference between an attribute and a permission? An attribute changes how an object behaves, such as hiding it or marking it read-only. A permission decides which identity may perform an operation. They are stored in different fields and answer different questions.

Can a hidden file still be recovered? Yes. The hidden flag affects display in many tools. A direct parser or a raw scan reads the entry regardless. Record the flag so the gap between listings is explained.

Does a read-only flag prevent deletion? Not reliably. Some operating systems ignore the flag or override it with higher privilege. Report the flag as a stored value, not as a guarantee about what happened.

What does an archive bit mean? It is a backup marker. Backup software often clears it after archiving. A cleared bit is common and does not indicate an attempt to conceal anything.

Why does no-atime matter? It suppresses access-time updates. An old access time on such a file is not evidence that the file was never read. Check the flag before interpreting the time.

What does the immutable flag allow? On ext4 it blocks writes, deletes, renames, and link changes until the flag is removed. It is often used for hardening. Check software context before treating it as suspicious.

Can an encrypted flag be read without a key? Yes. The flag is metadata outside the protected content. An examiner can report that encryption is present but cannot read the plaintext without a valid key.

What is an offline flag? It can indicate that content is held by a sync client or remote tier rather than in local blocks. Check sync configuration before describing the file as locally stored.

How should a flag change be reported? Describe the observed value and its source. Use time fields and journals to support a sequence if they agree. Do not name an actor without corroboration.

Why keep the raw flag value? Tool decoders differ and file systems add features. A raw value lets a reviewer decode it again with a different tool. A decoded label alone does not.

## Practice Scenarios

A learner sets the hidden attribute on a synthetic FAT file. A default listing omits it. A raw directory scan finds the name at a known byte offset. The learner records the attribute byte and explains the gap between the two tools. The exercise shows that absence from one listing is not absence from the volume.

A second learner sets the immutable flag on an ext4 file and tries to modify it. The write fails. She removes the flag on a disposable copy and the write succeeds. The report states that the flag blocked modification until it was removed. It does not say who removed it or why it was set.

A third learner examines a file with a no-atime flag and an old access time. She resists the conclusion that the file was never read. The flag suppresses updates, so the time cannot answer that question. She records the flag next to the time field so the limitation travels with the value.

A fourth learner finds an NTFS file with an offline flag. A local listing shows the name but the content is not in the local blocks. She checks the sync client configuration and finds a cloud placeholder. The report describes a placeholder, not a locally stored document.

A fifth learner compares two tool decoders for the same raw flag value. One reports three flags and the other reports two because it lacks support for a newer feature. The learner keeps the raw value in the record and names both tools. A reviewer can then decide which decoding to trust.

A sixth learner looks for anti-forensic meaning in a hidden system file. The path matches a standard application installation. The learner records the flags and notes the ordinary explanation before any discussion of concealment.

A final rule covers evidence integrity. Setting attributes changes metadata, so it must never happen on an evidence image. All flag-setting practice belongs on disposable synthetic files. When a flag is observed in a case, record it as found. Any later experiment that sets the same flag on a copy is a separate analytical step with its own record and its own limitations.

Record the decoding tool beside the raw value in every case note. It is the smallest detail that keeps a flag observation repeatable.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [FAT file system specification](https://learn.microsoft.com/en-us/windows/win32/fileio/exfat-specification) — Microsoft. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
