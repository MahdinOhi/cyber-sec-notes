---
title: File System Journaling
aliases:
  - Journaling File Systems
  - Forensic Analysis of Journals
tags:
  - digital-forensics
  - file-system-analysis
  - journaling
  - ntfs
  - ext4
type: concept
status: reviewed
category: File-System Analysis
difficulty: Advanced
created: 2026-11-27
updated: 2026-11-27
---

# File System Journaling

> [!info]+ Key idea
>
> A journal is a dedicated on-disk log of intended file system changes. The file system writes the intention before it changes the main structures. An investigator can read the journal to find recent operations that the main metadata no longer shows.

> [!warning]+ Evidence boundary
>
> Analyze a verified working copy. Never mount a forensic image read-write. Journal records can be overwritten quickly. Absence of a record does not prove that an operation never occurred.

---

## 1. Fundamentals

### 1.1 Definition

A journaling file system records changes in a special area before it applies them to the main file system structures. The journal is also called a log or a transaction log. The record lets the file system finish or undo an operation after an unexpected shutdown.

A journal serves two purposes. First, it protects consistency. Second, it leaves a short history of recent changes. Both purposes matter in forensics.

### 1.2 Why journals exist

A file system update often touches several structures. Creating a file may change a directory entry, an inode, a bitmap, and a data block. A crash between these steps can leave the file system inconsistent. A journal records the whole set of changes as one transaction. The file system marks the transaction complete only after all steps finish.

### 1.3 Where journals appear

Most modern file systems use a journal or an equivalent mechanism.

| File system | Journal mechanism |
|---|---|
| ext3, ext4 | Journal inode, `JBD2` transactions |
| NTFS | `$LogFile` with log records and restart areas |
| ReFS | Transactional log structures |
| XFS | Journal log in the log area |
| Btrfs | Copy-on-write with transaction roots |
| APFS | Checkpoint descriptors and copy-on-write, not a classic journal |
| HFS+ | Optional journal |

This note focuses on ext4 and NTFS because investigators meet them often. `[[LogFile-and-USNJrnl]]` covers the NTFS log records in more detail. `[[ext4-Directory-Entries-and-Journaling]]` covers the ext4 transaction mechanism.

---

## 2. Core Theory

### 2.1 Transaction model

A journal works in steps:

1. The file system builds a transaction. The transaction contains the blocks it intends to change.
2. It writes the transaction to the journal.
3. It writes a commit record. The commit record marks the transaction complete.
4. It writes the changed blocks to their final locations. This step is called checkpointing.
5. It frees the journal space for reuse.

If a crash happens before the commit record, the file system discards the transaction. If a crash happens after the commit record, the file system replays the transaction. Both paths leave the file system consistent.

### 2.2 Physical journal and logical journal

A physical journal stores full data blocks. It can replay exact bytes. A logical journal stores metadata operations or higher-level records. It uses less space and writes faster. ext4 supports several journal modes. NTFS uses a logical redo and undo log in `$LogFile`.

### 2.3 Journal capacity

Journals have fixed size. ext4 creates a journal sized from the file system. NTFS creates `$LogFile` during formatting. When the journal fills, the oldest transactions are overwritten. A busy system may keep only seconds or minutes of history. Investigators must acquire evidence quickly.

> [!note]+ Forensic consequence
>
> A journal is a short-term artifact. It can show the last operations before acquisition. It cannot show the full history of a disk. Combine it with `[[LogFile-and-USNJrnl]]`, `[[NTFS-Timestamps]]`, and external logs.

---

## 3. Technical Internals

### 3.1 ext4 journal structures

ext4 uses the Journaling Block Device version 2, often written JBD2. The journal lives in a dedicated inode. The superblock records the journal inode number.

A JBD2 transaction has a header, data blocks, and a commit block. The header contains a sequence number and a transaction type. The commit block contains a checksum. The file system writes blocks in this order to preserve consistency.

```mermaid
flowchart TD
  A["Application writes file"] --> B["JBD2 starts transaction"]
  B --> C["Write metadata blocks to journal"]
  C --> D["Write commit block with checksum"]
  D --> E["Checkpoint blocks to final location"]
  E --> F["Reuse journal space"]
```

The diagram shows the ext4 transaction path. A crash before step D leaves an uncommitted transaction. A crash after step D lets the file system replay the transaction.

An investigator can locate the journal inode with debugfs. The command below reads only.

```bash
# Read-only inspection of an ext4 image
# Replace /lab/evidence.img with your verified working copy
debugfs -R 'stat <8>' /lab/evidence.img
```

`stat` prints inode metadata. The journal inode is commonly inode 8 on ext4 filesystems created by mke2fs, but the superblock is authoritative. Read `s_journal_inum` from the superblock rather than assuming a number.

### 3.2 NTFS journal structures

NTFS stores its journal in the `$LogFile` metadata file. `$LogFile` contains two restart areas and a log area. Each log record has a header with a log sequence number, often shortened to LSN. The record describes a redo action and an undo action.

The NTFS log records low-level metadata updates. An investigator can find transactions that changed MFT records, index entries, or bitmaps. `[[MFT-Records]]` explains the records that these transactions modify.

```mermaid
flowchart TD
  A["NTFS operation"] --> B["Build log record with redo and undo"]
  B --> C["Write record into $LogFile log area"]
  C --> D["Flush log to disk"]
  D --> E["Apply change to MFT or index"]
  E --> F["Write restart area update"]
```

The diagram shows the NTFS log path. A record must reach disk before the associated metadata change. This rule is called write-ahead logging.

### 3.3 Journal versus USN Journal

NTFS has two different logs. `$LogFile` records low-level metadata transactions for recovery. `$UsnJrnl` records higher-level change reasons for applications. The USN journal is the richer forensic source for file creation, deletion, and rename events. `$LogFile` is more useful for recovering partial metadata changes. Do not confuse the two.

### 3.4 APFS and copy-on-write

APFS does not use a classic journal. It writes new blocks to free space and moves a checkpoint pointer when a transaction is consistent. Old blocks remain until the system reuses them. This is copy-on-write. Snapshots preserve point-in-time views. `[[APFS-Checkpoints]]` explains this mechanism.

---

## 4. Practical Implementation

### 4.1 Read-only inspection workflow

Use a verified working copy. Record its hash before analysis. Mount it read-only when mounting is required.

```bash
# Verify the working copy before analysis
sha256sum /lab/working-copy.img

# Mount read-only; create the mount point first
sudo mkdir -p /lab/mnt
sudo mount -o ro,norecovery /lab/working-copy.img /lab/mnt
```

`ro` prevents writes. `norecovery` stops the kernel from replaying the journal and modifying the image. Omit `norecovery` only when the lab image is a disposable copy and replay is part of the exercise. Record the choice in the evidence log.

A common error is mounting without `ro`. The kernel may replay the journal and change the image. That change breaks the hash. If it happens, document it and return to the verified source image.

### 4.2 Locating ext4 journal evidence

The following Python script reads the superblock of an ext4 image and reports the journal inode number. It uses only standard-library calls and opens the image read-only.

```python
import struct
from pathlib import Path

def read_ext4_journal_inode(image: Path) -> int:
    """Return s_journal_inum from an ext4 superblock."""
    with image.open("rb") as fh:
        fh.seek(1024)  # superblock starts 1024 bytes into the device
        sb = fh.read(1024)
    if len(sb) != 1024:
        raise ValueError("short superblock read")
    magic = struct.unpack_from("<H", sb, 0x38)[0]
    if magic != 0xEF53:
        raise ValueError(f"not an ext superblock: magic={magic:#x}")
    journal_inum = struct.unpack_from("<I", sb, 0xFC)[0]
    return journal_inum

if __name__ == "__main__":
    img = Path("/lab/working-copy.img")
    print("journal inode:", read_ext4_journal_inode(img))
```

The function opens the image in binary read mode. It seeks to byte 1024, where the superblock starts. It checks the magic value `0xEF53`. It reads a 32-bit unsigned integer at offset `0xFC`. That field is `s_journal_inum`.

Expected output is a decimal inode number. A value of zero means the file system has no journal. The output is illustrative. Offsets match the ext4 superblock layout. Verify the layout against the current kernel documentation before case use.

### 4.3 Extracting journal strings

A quick triage step searches printable strings in the journal area. It does not parse transactions. It only finds candidate text.

```bash
strings -a -t d /lab/working-copy.img | grep -i 'deleted\|tmp\|passwd' | head -40
```

`strings` prints printable sequences. `-a` scans the whole file. `-t d` prints decimal offsets. `grep` narrows results. This step produces leads only. Confirm every lead with structured parsing.

### 4.4 Parsing NTFS log records

Parsing `$LogFile` requires a library that understands NTFS restart areas and LSNs. Do not hand-roll offsets from memory. Use a maintained forensic library and record its version. A typical workflow is:

1. Acquire `$LogFile` from the working copy with a tool such as The Sleuth Kit or FTK Imager.
2. Verify the extracted file hash.
3. Parse records with a documented library.
4. Export records to a separate working directory.
5. Correlate LSNs with MFT record changes.

```bash
# List NTFS metadata files, including $LogFile
fls -r -p /lab/working-copy.img | grep -i 'logfile'

# Copy $LogFile to the working directory using its inode
icat /lab/working-copy.img 2 > /lab/analysis/logfile.bin
```

The inode for `$LogFile` is commonly 2 on NTFS, but confirm it from `$MFT`. Write output to `/lab/analysis/`, not to the evidence image.

> [!important]+ Interpretation rule
>
> A journal record shows that the file system processed an operation. It does not identify the person who caused it. It does not prove intent. Correlate with user sessions, process logs, and other artifacts before drawing conclusions.

---

## 5. Advanced Topics

### 5.1 Timeline correlation

Journal records add events to a timeline. Use `[[Timeline-Reconstruction]]` as the base method. Normalize all timestamps to UTC. Record the original timezone and any clock drift. Sort events by timestamp and by LSN or transaction sequence.

LSNs give order even when clocks are wrong. A transaction sequence is a logical counter. Use it to test whether a timestamp sequence is plausible.

### 5.2 Deletion evidence

A journal may show a delete operation after the MFT entry was reused. This happens because the journal keeps a short record of the change. `[[Deleted-MFT-Records]]` explains the MFT side. `[[Deleted-Files]]` explains general deletion behavior.

An investigator can observe a delete record. The investigator cannot conclude that a specific user deleted the file. A process, a sync operation, or a system service could have caused it.

### 5.3 Anti-forensic considerations

An attacker may clear or disable journals. On NTFS, disabling auditing does not clear `$LogFile`. Tools that modify metadata still leave records unless the attacker uses raw disk writes. Raw writes can bypass the file system but may leave other traces. Do not provide or repeat instructions for destroying evidence. Study indicators instead. Unexpected gaps, truncated logs, and mismatched sequence numbers are forensic signals.

### 5.4 Limitations

- Journals are short and overwritten quickly.
- Journal records describe metadata, not always file content.
- Replay during mounting can change the image.
- Decoding requires version-aware tools.
- Missing records do not prove missing activity.
- Directory timestamps can be less precise than file timestamps.
- Timezone mistakes can invert an event order.

### 5.5 Validation procedure

Record these items for every journal analysis:

1. Evidence identifier and image hash.
2. Mount options, especially `ro` and `norecovery`.
3. Tool name, version, and command line.
4. Journal location and size.
5. Number of records parsed and number skipped.
6. Hash of every exported artifact.
7. Timezone and clock-source notes.
8. Alternative explanations for key events.

---

## 6. Common Mistakes

- Mounting the evidence image read-write and replaying the journal.
- Assuming the journal contains the full file history.
- Confusing NTFS `$LogFile` with `$UsnJrnl`.
- Treating a journal record as proof of a person's action.
- Ignoring timezone and clock drift.
- Using a hardcoded inode instead of reading the superblock.
- Reporting a string match as a parsed journal event.

---

## 7. Review Questions

1. Why does a journal record intentions before changes?
2. What happens when a crash occurs before the commit record?
3. Why is `norecovery` important when mounting an evidence image?
4. How do `$LogFile` and `$UsnJrnl` differ?
5. Why can an LSN be more reliable than a timestamp for event order?
6. What alternative explanations exist for a delete record?

---

## References

- [ext4 Filesystem Documentation](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux Kernel Organization. Current. Accessed 2026-11-27.
- [JBD2 Journaling Block Device](https://www.kernel.org/doc/html/latest/filesystems/ext4/journal.html) — Linux Kernel Organization. Current. Accessed 2026-11-27.
- [NTFS Technical Reference](https://learn.microsoft.com/en-us/windows/win32/fileio/ntfs-technical-reference) — Microsoft. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — Brian Carrier and The Sleuth Kit contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [APFS Reference](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple. Accessed 2026-11-27.
