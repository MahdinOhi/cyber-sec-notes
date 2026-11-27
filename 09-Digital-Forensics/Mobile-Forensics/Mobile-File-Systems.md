---
title: Mobile File Systems
aliases:
  - Smartphone File Systems
  - Android and iOS File Systems
tags:
  - digital-forensics
  - mobile-forensics
  - file-systems
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Mobile File Systems

> [!info]+ Key idea
>
> Mobile devices use several file systems at once: ext4 or F2FS for Android user data, APFS for iOS, read-only system images, and FAT or exFAT for removable cards. Each file system defines how files, names, permissions, and timestamps are stored, and therefore what an examiner can recover.

A phone may contain four or more file systems at the same time. The user data partition may use ext4 or F2FS. The system partition may use a read-only image format. Removable cards may use FAT32 or exFAT. iOS devices use APFS with separate system and data volumes. Each file system has its own metadata, timestamps, and deletion behavior. An examiner who ignores those differences will misread paths and timestamps.

This note gives a comparative view. Deep structures for ext4, NTFS, and APFS belong to `05-File-System-Analysis/` in other domains of the vault. Here the focus is on what a mobile examiner must know to collect and interpret artifacts. Related notes in this domain include [[Mobile-Storage]] and [[Android-Partitions]]. Do not repeat the deeper domain explanations here. Use this note to decide which file system you are looking at and what its metadata means, then follow the cross-domain path when you need byte-level structures.

## Fundamentals

### Definition and Purpose

A file system is the method an operating system uses to organize data into files and directories on storage. It defines names, metadata, allocation, and the rules for creating and deleting files. The file system sits above the block device and below the applications.

Mobile file systems have three jobs. They store user and application data, protect system code from change, and support fast startup and updates. Different file systems are chosen for different jobs. Writable user data needs journals and flexible metadata. System code benefits from read-only images and verified hashes.

### Why File System Knowledge Matters

Consider a simple question: when was a file created? The answer depends on the file system. ext4 stores creation time in an extended field when the inode format supports it. APFS stores several time values per file. FAT stores creation, modification, and access times with limited resolution. A tool that reports one "created" column for all three may combine different meanings.

Another example is deletion. When a file is deleted on ext4, the inode and directory entry are marked in a specific way. When a file is deleted on APFS, metadata objects change. A carving tool that understands one format may not understand the other. The examiner records the file system before interpreting the result.

### Historical Background

Early phones used simple vendor file systems that exposed little structure. Acquisition tools read predefined records through a cable interface. The examiner did not usually see a mounted file system. As smartphones adopted general-purpose operating systems, standard file systems appeared. Android inherited ext4 from Linux. iOS adopted HFS variants and later APFS.

The move to standard file systems improved forensics because tools could parse known structures. It also added complexity, because each file system has its own metadata semantics. A modern examination may use several parsers on one device. Understanding the underlying format lets the examiner decide which parser result is trustworthy.

SP 800-101 Revision 1, published in May 2014, describes mobile file systems at a general level. It remains the published NIST guide, but it predates wide adoption of current APFS and dynamic partition layouts. Current vendor documentation and validated tool behavior must supplement it.

### Key Terms

- Inode is a metadata record that describes a file on ext4 and related file systems.
- Superblock is the structure that describes a file system's layout.
- Journal is a log of file system transactions used to recover from interruption.
- Extent is a contiguous range of blocks assigned to a file.
- Directory entry is a record that maps a name to a file identifier.
- Container is an APFS storage pool that holds one or more volumes.
- Snapshot is a read-only view of a file system at a point in time.
- Case sensitivity determines whether names that differ only in letter case are distinct.
- Mount point is the directory where a file system appears in the directory tree.
- Overlay is a layering method that combines a read-only lower layer with a writable upper layer.

### File Systems by Platform

| Platform or area | Common file system | Writable | Forensic note |
|---|---|---|---|
| Android user data | ext4 or F2FS | Yes | Main source of app and media artifacts |
| Android system partitions | ext4 image, EROFS, or squashfs | No or rarely | Shows installed system components |
| Android removable card | FAT32 or exFAT | Yes | Standard imaging with write blocker possible |
| iOS user data | APFS | Yes | Per-file encryption through Data Protection |
| iOS system volume | APFS sealed volume | No | Verified at boot |
| Linux memory-backed areas | tmpfs | Volatile | Lost at power off |

## Technical Internals

### ext4 on Android

ext4 is a journaling file system widely used on Android user data partitions. It organizes storage into block groups. Each block group has an inode table, a block bitmap, and an inode bitmap. A superblock describes the whole file system.

Key structures for forensics include the following.

- Inodes hold file size, ownership, permissions, and timestamps.
- Directory entries map names to inode numbers.
- Extents map logical file offsets to physical blocks.
- The journal records metadata transactions before they are committed.
- Extended attributes store additional metadata, including encryption policy information in some configurations.

When a file is deleted, the directory entry is removed and the inode is marked as free. Data blocks may remain until reused. The journal may retain a record of the operation. On flash storage, TRIM may clear the blocks soon after deletion.

Timestamps in ext4 include modification, access, and change times. An additional field can hold creation time, often called birth time or crtime. Not all builds populate it. An examiner must confirm that a value exists before reporting it.

### ext4 Deletion Semantics

Understanding deletion helps interpret a negative result. When the operating system deletes a file, it removes the directory entry that maps the name to an inode. It marks the inode as free in the inode bitmap and the data blocks as free in the block bitmap. The inode content and the data bytes may remain until new data reuses them.

The journal can complicate this picture. Journaling records metadata changes before committing them to the main structures. A journal replay can restore an older state or complete a partial one. The examiner should not treat a journal transaction as a direct record of user action. It is a file system operation.

A directory entry that no longer exists can sometimes be reconstructed from journal data or from a directory block that has not been reused. Recovery is uncertain on flash storage because TRIM may clear blocks shortly after deletion. The examiner records whether a recovered name came from an allocated structure or from residual data.

### F2FS on Android

F2FS, the Flash-Friendly File System, was designed for flash storage. It uses log-structured writes and segments. It groups data by temperature, which means frequently changing data and rarely changing data are placed in different areas. This reduces garbage collection overhead.

Forensic consequences differ from ext4. A log-structured layout writes new versions of data rather than overwriting in place. Older copies may persist in segments. At the same time, F2FS cleaning can remove them quickly. A parser must understand F2FS structures to interpret free space. A tool that only supports ext4 may skip these partitions entirely.

### EROFS and Read-Only System Images

EROFS is a read-only file system used for some Android system partitions. It compresses data and verifies content efficiently. Other devices use compressed read-only images of other formats.

Read-only system partitions matter because they hold the code that ran on the device. An examiner can list installed libraries, frameworks, and vendor applications from them. The absence of write access means timestamps in these partitions often reflect build or update packaging rather than user activity.

### APFS on iOS

APFS organizes storage into containers and volumes. A container shares free space among its volumes. Objects are identified by object identifiers and stored in blocks with checksums. Metadata is copy-on-write, which means updates create new objects rather than changing old ones in place.

Important APFS concepts for examiners include the following.

- Volumes hold distinct namespaces, such as the system volume and the data volume.
- Snapshots capture a read-only view of a volume at a point in time.
- Clones allow a file to share blocks with another file until one changes.
- Encryption is per-file through Data Protection, with keys wrapped by class keys.
- Sealing verifies the system volume against a signed manifest.

A deleted file on APFS may leave metadata objects that reference old data. Carving without understanding APFS object structures can produce misleading results. Tools that understand APFS can recover more structure but still cannot decrypt files without keys.

### APFS Checkpoints and Snapshots

APFS uses checkpoints to keep the file system consistent. A checkpoint is a point where a set of objects forms a complete view. The container superblock points to recent checkpoints. Older checkpoints may remain for a period. An examiner can sometimes observe more than one consistent view of the same volume.

Snapshots are named read-only views. They can be created for backups, updates, or user features. A snapshot preserves the state of files at the time it was made. It does not necessarily preserve deleted data. A file deleted after a snapshot remains visible in that snapshot, which can be useful for establishing that the file existed at an earlier time.

Clones are another APFS feature. A cloned file shares blocks with its source until one of them changes. Two files with identical content may therefore share storage. An examiner must not assume that two matching files are independent copies. Their metadata and creation records must be examined separately.

### FAT32 and exFAT on Removable Cards

Removable storage often uses FAT32 or exFAT. These file systems are simple and widely supported. Directory entries hold names, sizes, timestamps, and starting cluster numbers. Deleted entries are marked with a special first byte, and the file data often remains.

FAT and exFAT timestamps have limited resolution. Creation times in particular may be stored with a ten-millisecond unit and a timezone offset. An examiner records the offset. A mismatch between a camera file timestamp and a phone clock may reflect timezone handling rather than an error.

A deleted FAT directory entry keeps most of its fields, including the starting cluster and size. This makes recovery more straightforward than on ext4 or APFS, as long as the data clusters have not been reused. The examiner still verifies the file by its internal structure. A directory entry is a claim made by the file system, not proof that the bytes are intact.

### Overlay and Layered Views

Android uses overlay filesystems in several places. A read-only lower layer holds system files, and a writable upper layer holds changes. The mounted view shows the combination. An acquisition that reads the mounted view sees one result. An acquisition that reads the underlying partitions sees another.

The examiner records which view was collected. A file that appears in the mounted system directory may not exist in the lower image. It may be an upper-layer change or a bind-mounted path.

### Permissions and Ownership

Both platforms use Unix-style ownership and permissions at some level. Android assigns a UID to each application. iOS enforces sandbox policy through mandatory access control. File mode bits and extended attributes restrict access.

An examiner with a file set may see files that the running system could not read. That does not mean the application could access them. Permissions describe the recorded policy, not necessarily the effective access at runtime. Sandbox rules and entitlements add another layer.

### Case Sensitivity and Path Ambiguity

File systems differ in how they treat letter case. ext4 and APFS can be case sensitive or case insensitive depending on configuration. FAT and exFAT are case insensitive but preserve case in directory entries. This difference matters when an examiner searches for a path.

On a case-sensitive volume, `Photo.jpg` and `photo.jpg` are two files. On a case-insensitive volume they may be the same file. A search that is case sensitive may miss a file on one volume and find two on another. The examiner runs searches with documented case handling and records the rule.

APFS supports case-insensitive volumes by default on iOS user data. A path reported by a tool may therefore not match the exact case of the on-disk name. The examiner treats the reported path as a representation and relies on the object identifier when available.

### Mount Namespaces and Bind Mounts

Android uses mount namespaces to give processes different views of the file system. A path visible to one process may be hidden from another. Bind mounts can present the same underlying directory at more than one path. Emulated external storage is a common example, where `/sdcard` and `/storage/emulated/0` refer to the same content.

An acquisition that walks paths from the root directory may record duplicate files under different paths. The examiner identifies duplicate content by hash and records the paths separately. A duplicate path is not evidence of duplication by a user.

### Timestamps Across File Systems

A single extraction can contain several timestamp meanings.

- Modified time records when file content changed.
- Access time records when the file was read, subject to mount options.
- Change time records when metadata changed.
- Birth or creation time records when the file was created, if supported.
- APFS added times may record when a file was added to a directory.
- Backup manifests carry their own collection times.

Access times are unreliable. Many devices mount partitions with options that disable or delay access time updates. A file that appears never read may have been opened many times.

## Forensic Analysis

### Observable Evidence

File system evidence includes names, directory structure, file sizes, timestamps, permissions, ownership, allocation status, and journal entries. Each field is an observation with a limited meaning.

A directory name can show that an application created a folder. It does not show why. A size can show how much data a file holds. It does not show when the content was written. A permission mode can show the recorded access rule. It does not show who used the file.

### Artifact Location by File System

Application artifacts usually live in writable user data areas. Android application databases appear under `/data/user/<id>/<package>/databases`. iOS application data appears inside container directories resolved through a manifest. Shared media may appear in a media store database on Android or a photo library database on iOS.

System artifacts live in read-only areas or protected system data directories. Logs, configuration, and installed application metadata appear there. A logical acquisition may not include them. A backup may include a subset. A file system extraction may include more if the device is unlocked.

### Interpretation and Alternatives

File system timestamps do not prove human action. A modification time can change during a sync, an index rebuild, or an application update. A creation time can reflect a restore from backup. A directory can be created by a system service rather than a user.

The examiner states alternatives explicitly. For a file with a birth time inside a reported interval, the alternatives include original creation, restore, copy from another device, and clock error. The examiner does not select one without corroboration.

### Reliability and Correlation

Structural metadata written by the file system is more reliable than file content that a user can edit. A birth time from a populated ext4 inode is stronger than a timestamp typed into a note. A journal transaction is stronger than a cache thumbnail name.

Correlation across file systems increases confidence. A media file on a removable card can be compared with a thumbnail database in user data. An application database in an iOS container can be compared with a backup manifest entry. Each source remains separately documented.

## Practical Implementation

### Lab Environment

Use a synthetic file inventory created from a test device or emulator. The following examples read text exports and do not contact a device.

### Example: Normalizing a Synthetic File Inventory

```python
import json
from pathlib import Path

source = Path.home() / "mobile-lab" / "filesystems" / "inventory.json"
target = Path.home() / "mobile-lab" / "filesystems" / "normalized.jsonl"

records = json.loads(source.read_text(encoding="utf-8"))
with target.open("w", encoding="utf-8") as out:
    for item in records:
        normalized = {
            "path": item.get("path", ""),
            "size": item.get("size", 0),
            "mtime": item.get("mtime", None),
            "fs_type": item.get("fs_type", "unknown"),
        }
        out.write(json.dumps(normalized, sort_keys=True) + "\n")

print(f"Normalized {len(records)} records")
```

Purpose: the script converts a synthetic inventory into JSON Lines for later timeline work. Dependencies are the Python standard library. Installation: none. Expected output is a count line and a new file in the derived folder. Interpretation: each output line is derived data. It must not replace the original inventory. Errors: malformed JSON raises an exception and stops the run. Limitations: the script does not convert timestamps or validate paths.

Validation status: NOT_TESTED.

### Example: Counting Records by File System

```bash
#!/usr/bin/env bash
# Reads the derived JSON Lines file created above.
set -euo pipefail

src="$HOME/mobile-lab/filesystems/normalized.jsonl"
grep -o '"fs_type": "[^"]*"' "$src" | sort | uniq -c | sort -nr
```

Purpose: the command counts records by file system type. Syntax: `grep -o` extracts each matching field, `sort` and `uniq -c` count them, and the final sort orders by count. Privileges: none. Expected output is a list of counts and file system names. Interpretation: the counts describe the inventory, not the device as a whole. Errors: an empty file produces no output. Limitations: the command assumes a specific JSON spacing and is not a robust parser.

Validation status: NOT_TESTED.

### A Timestamp Discrepancy Example

Consider a synthetic case with three records for one photograph. The file system reports a creation time of 10:00, the media database reports 10:05, and a cloud sync record reports 10:10. A hasty conclusion would be that someone changed the file between those times. The careful explanation is different.

The file system creation time may have been copied from a source file. The media database time may record when the media indexer saw the file. The cloud sync time may record when the upload completed. All three are observations. None establishes when a person took the photograph. The examiner writes three separate lines in the report and notes that the differences are consistent with normal indexing and sync.

If the device clock was wrong, all three values may be shifted. If the photograph was restored from a backup, all three may reflect the restore. The examiner lists these alternatives and does not claim a conclusion without independent evidence.

### Tool Selection and Validation

Choose a parser that supports the exact file system and OS version. A tool that reports success on ext4 may silently skip F2FS. A tool that parses APFS metadata may still fail to decrypt files. Validation uses a synthetic image with known files, names, and timestamps. The tool should reproduce those values. If it does not, the result on evidence is unreliable.

Record the tool name, version, input type, and options. A change in any of them can change the output. Keep the original extraction untouched and run every tool against a working copy.

### Practical Notes on the Examples

The inventory file used in the Python example must be created from an authorized extraction or from synthetic data. Never point the script at a live evidence folder that must remain unchanged. The output file is analytical output and belongs in the derived folder. If the input is large, the script loads it entirely into memory, which may be a problem on a small laboratory workstation. A streaming parser would be needed for a very large inventory, but that adds complexity that most training cases do not require.

The Bash command uses text matching rather than a JSON parser. That is acceptable for a controlled lab file with known formatting. It is not acceptable for casework, where field order and spacing may vary. A casework script should use a real JSON library and validate each record. State this limitation in the lab notes so that a student does not carry the shortcut into practice.

## Advanced Topics and Limitations

### Cross-File-System Timelines

A timeline that mixes ext4, APFS, and FAT timestamps must label each source. Convert each value to UTC with a documented rule. Keep the original value alongside the converted value. A timeline is analytical output and must be stored in the derived folder with its own hash.

### Encrypted File Systems

Encryption changes what the file system view reveals. File names may be protected on some configurations, while directory structure remains. On iOS, the file name and metadata may be available before first unlock while file contents remain protected. An examiner can see that a file exists without being able to read it. This distinction belongs in the report.

### Anti-Forensic Indicators

Unusual file system patterns include many empty directories, timestamps clustered at a single second, and file names that mimic system files. Each pattern has benign explanations such as application updates or sync operations. Report observations and alternatives.

### Limits to State

- The collection method did not include every volume or partition on the device.
- The file system type determined which metadata and timestamps were present.
- A logical acquisition may not include system or hidden partitions.
- Access times may be disabled or delayed by mount options.
- Deleted file recovery depends on TRIM, garbage collection, and file system behavior.
- The examples are synthetic and were not executed for this note.
- Copy-on-write and snapshots can produce multiple valid views of the same data.
- Encryption may hide file contents even when names and metadata are visible.

### Quick Review

Ask three questions of every path. Which file system owns it? Which timestamps does that file system provide? Which acquisition method collected it? A path without those three answers is only a label.

### One More Distinction

A file system timestamp and an application timestamp are different fields. A file may be modified by a copy operation while its application record stays unchanged. Report both when both exist.

## Summary

A file path is a label, not a fact about history. The same bytes may appear under several paths because of bind mounts, snapshots, clones, or backups. The examiner uses hashes and object identifiers to recognise sameness, and keeps every path as a separate observation. This discipline prevents the common error of counting duplicate paths as separate user actions.

Mobile devices use multiple file systems, each with its own metadata rules. ext4 and F2FS serve Android user data, APFS serves iOS, and FAT or exFAT serve removable media. An examiner records the file system, interprets timestamps by its rules, and avoids claiming that metadata proves human action. Every negative result must be qualified by the collection method, because an unsupported file system can look identical to an empty one. The next note moves to the partitions that hold these file systems.

## References

- [Android Open Source Project](https://source.android.com/) — Google. Accessed 2026-11-27.
- [Apple File System Reference](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. August 2026 edition. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [F2FS documentation](https://www.kernel.org/doc/html/latest/filesystems/f2fs.html) — Linux Kernel Organization. Accessed 2026-11-27.
- [ext4 documentation](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux Kernel Organization. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
