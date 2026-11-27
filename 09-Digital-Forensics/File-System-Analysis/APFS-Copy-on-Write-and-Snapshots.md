---
title: APFS Copy-on-Write and Snapshots
aliases:
  - APFS Copy-on-Write
  - APFS Snapshots
tags:
  - digital-forensics
  - file-system-analysis
  - apfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS ext4 APFS Internals
difficulty: advanced
---

# APFS Copy-on-Write and Snapshots

> [!info]+ Key idea
>
> APFS writes new blocks instead of overwriting old ones, then commits the change through a new checkpoint. A snapshot is a named reference to a file tree at a point in time, so it can preserve files that no longer exist in the live volume.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Do not delete or create snapshots on evidence media. A snapshot operation changes container metadata.

---

## 1. Fundamentals: Write New, Point Later

Copy-on-write (COW) means that a modification does not overwrite the original block. APFS writes the new data to a free block, updates the object map so the object points to the new block, and commits the change in a checkpoint. The old block may remain unchanged. This design improves crash safety and enables snapshots and clones.

A snapshot is a named, read-only view of a volume at a point in time. Apple uses snapshots for Time Machine backups and for system updates. A snapshot shares all unchanged blocks with the live volume. It consumes space only for blocks that differ after the snapshot is taken. Because of this, a snapshot can preserve an old version of a file without copying the whole volume.

For an examiner, snapshots are among the most valuable APFS artifacts. A file deleted from the live volume may still exist in an older snapshot. A modified file may have several versions in different snapshots. The examiner can compare hashes across snapshots to see how content changed.

### 1.1 Terminology

| Term | Meaning |
|---|---|
| Copy-on-write | Writing a new block instead of modifying the old one |
| Object map | Structure that maps object identifiers to physical blocks |
| Snapshot | Named read-only view of a volume at a point in time |
| Snapshot tree | B-tree that stores snapshot metadata |
| Extent | Mapping from file offsets to physical blocks |
| Generation | Version marker for an object |
| Time Machine | Apple backup feature that uses APFS snapshots |

### 1.2 A simple example

A file `draft.txt` occupies blocks 1000 to 1005. A snapshot named `backup-1` is created. The snapshot records the file tree root and the extent map for those blocks. Later, the user edits the file. APFS writes new blocks 2000 to 2005 and updates the live extent map. The snapshot still points to blocks 1000 to 1005. The old content is preserved as long as the snapshot exists.

If the user deletes the file from the live volume, the snapshot still contains it. The examiner can read the file from the snapshot and hash it. That hash can be compared with other copies.

---

## 2. Technical Internals

### 2.1 The copy-on-write write path

```mermaid
flowchart TD
  A["Application writes data"] --> B["Allocate free physical blocks"]
  B --> C["Write new data blocks"]
  C --> D["Write new metadata objects"]
  D --> E["Update object map"]
  E --> F["Write new superblock"]
  F --> G["Switch checkpoint descriptor"]
  G --> H["Old blocks remain until reused"]
  H --> I["Snapshot may reference old blocks"]
```

The diagram shows the write path. New data and metadata are written first. The object map and superblock are updated next. The checkpoint switch makes the change visible. Old blocks remain available until reused or held by a snapshot.

### 2.2 Why old data survives

The storage controller does not immediately erase the old block. The space manager marks it free. Under copy-on-write, a block can be referenced by more than one tree. A snapshot keeps a reference, so the space manager cannot reuse the block. Without a snapshot, the block can be reused quickly.

This is the key difference between an ordinary checkpoint and a snapshot. A checkpoint is an internal state that may be overwritten soon. A snapshot is a persistent named reference that the file system must preserve.

### 2.3 Snapshot metadata

APFS stores snapshots in a snapshot tree inside the volume. A snapshot object records a name, a transaction identifier, and the root object identifier of the file tree at snapshot time. Some versions also store a snapshot extent or metadata that helps locate the tree. The examiner should not assume a fixed structure across macOS versions. A parser must check the volume feature flags.

Snapshots are created without copying file data. The operation writes new tree metadata and commits a checkpoint. This makes snapshot creation fast and cheap. Deleting a snapshot removes the named reference. The blocks it held become free when no other tree references them.

### 2.4 Extents and sharing

An extent maps a range of file bytes to a range of physical blocks. Under copy-on-write, when only part of a file changes, APFS can write just the changed blocks. The unchanged extents remain shared. A snapshot and the live file can therefore point to the same physical blocks.

Sharing has a forensic implication. Two files with identical content may share blocks through cloning rather than through independent copies. A hash match alone does not prove that one file was copied from the other in the ordinary sense. The examiner should inspect extent maps and clone metadata.

### 2.5 Snapshot visibility

Snapshots appear in directory listings under a hidden directory in some macOS configurations. They can be listed with `diskutil apfs listSnapshots` on a live system. A forensic parser reads the snapshot tree directly from a working copy. Live listing is useful for comparison but changes nothing by itself.

Not every volume has snapshots. A volume that never had a Time Machine backup or system update may have none. Absence of snapshots does not imply absence of earlier file versions, because checkpoints may still hold them.

### 2.6 Snapshots and Time Machine

Time Machine uses APFS snapshots on modern macOS. Each backup can reference a snapshot that preserves the state of the Data volume at backup time. An examiner who acquires a backup disk may find many snapshots. These can provide a history of files over weeks or months.

The backup disk itself may use APFS. The examiner should identify the backup volume, parse its container, and enumerate snapshots. Each snapshot should be treated as a separate evidence source with its own name and identifier.

---

## 3. Forensic Analysis of COW and Snapshots

### 3.1 Observable evidence

The examiner observes snapshot names, snapshot transaction identifiers, tree roots, file lists within each snapshot, extent maps, and file hashes across snapshots. Comparing snapshots reveals added, removed, and modified files. These are observations about the working copy.

### 3.2 Artifact creation and storage

Snapshots are created by backup systems, system updates, and administrative commands. Each snapshot writes metadata objects and a new checkpoint. File content is not copied. Modified blocks after the snapshot are written elsewhere. Old blocks survive while a snapshot references them.

### 3.3 Recovery methods

Recovery begins by enumerating snapshots from the volume snapshot tree. The examiner reads the file tree root of each snapshot and lists files with timestamps and hashes. Files missing from the live volume are recovered from the newest snapshot that still contains them. Modified files can be compared across snapshots by hash and timestamp.

When no snapshots exist, the examiner can compare the two container checkpoints. This is a weaker source because older checkpoints are overwritten quickly. The examiner should label the source of each recovered file.

### 3.4 Supported conclusions

A snapshot supports the conclusion that a named view of the volume existed at a transaction point. A file present in a snapshot supports the conclusion that the file existed when the snapshot was created. A hash difference across snapshots supports the conclusion that content changed. A file absent from later snapshots supports the conclusion that it was removed from those views.

### 3.5 Unsupported conclusions

A snapshot does not prove who created it. It does not give a reliable wall-clock time by itself. It does not prove that a file was deleted intentionally. It does not prove that the file content in the snapshot is the original version created by a user. A shared extent does not prove copying by a person.

### 3.6 Alternative explanations

A file missing from a snapshot may have been moved, renamed, or excluded. A changed file may have been modified by an application. A snapshot created during a system update may reflect installation activity rather than user action. A deleted snapshot may have been removed by backup rotation. Each alternative should be assessed.

### 3.7 Reliability and limitations

Snapshot parsing is reliable when the snapshot tree and file tree validate. It is limited by encryption, by snapshot deletion, and by tool support. On solid-state drives, blocks from deleted snapshots may be discarded. An examiner should not assume that all historical versions are available.

### 3.8 Correlation

Correlate snapshot names with backup schedules and system update logs. Correlate file hashes across snapshots with file hashes from the live volume. Correlate snapshot transaction identifiers with other checkpoint XIDs. Report each recovered file with the snapshot that supplied it.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with an APFS reader that can enumerate snapshots, or a macOS lab system with `diskutil`. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Listing snapshots on a lab system

```bash
# Purpose: list APFS snapshots on a lab volume
diskutil apfs listSnapshots /Volumes/Data
```

Expected illustrative output includes snapshot names, transaction identifiers, and creation times as reported by the tool. Interpretation: record each name as an evidence source. Limitation: the command acts on a mounted volume and should not be used on evidence media.

### 4.3 Comparing file hashes across snapshots

```python
# Objective: compare file hashes from two snapshot file lists
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
older = {
    "notes.txt": "aaaa1111",
    "draft.txt": "bbbb2222",
    "deleted.txt": "cccc3333",
}
newer = {
    "notes.txt": "aaaa1111",
    "draft.txt": "dddd4444",
}

unchanged = sorted(k for k in older.keys() & newer.keys()
                   if older[k] == newer[k])
changed = sorted(k for k in older.keys() & newer.keys()
                 if older[k] != newer[k])
removed = sorted(older.keys() - newer.keys())

print("unchanged:", unchanged)
print("changed:", changed)
print("present_only_in_older:", removed)
```

The dictionaries are illustrative and represent parsed snapshot file lists. Interpretation: `notes.txt` is unchanged, `draft.txt` changed, and `deleted.txt` exists only in the older snapshot. Limitation: hashes must come from a validated parser.

### 4.4 Preserving recovered snapshot files

```bash
# Purpose: write recovered files to a separate output directory
mkdir -p /cases/CASE-0001/output/snapshot_backup_1

# Purpose: hash recovered files
sha256sum /cases/CASE-0001/output/snapshot_backup_1/* > /cases/CASE-0001/output/snapshot_backup_1.sha256
```

Recovered files go to a separate directory. The manifest records hashes for verification. Never write recovered files into the evidence directory.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should enumerate every snapshot in every volume and store names, XIDs, tree roots, and file lists in a table keyed by snapshot identifier. File hashes should be stored separately with the snapshot identifier as context. Comparing snapshots automatically reveals added, removed, and changed files.

Automation must label every recovered file with its source snapshot. A file recovered from two snapshots is not two files. Deduplicate by hash but keep both source labels.

### 5.2 Timeline construction

Snapshots give ordered states but not reliable wall-clock time. A timeline builder should use snapshot creation times reported by the system when available, then record them as tool-reported values. XIDs give internal order. File timestamps within a snapshot are the main time source. All times should be normalized to UTC.

### 5.3 Cross-source correlation

Correlate snapshot content with backup catalogs, system update logs, and application data. A file in a snapshot that matches a backup manifest gives stronger evidence. Correlate changed file hashes with user activity recorded in logs. Report both the snapshot source and the correlated source.

### 5.4 Encrypted and damaged volumes

Encrypted volumes may hide snapshot trees. The examiner should record the encryption state and acquire the image before attempting decryption. A damaged snapshot tree may still yield some names. Partial results must be labelled.

### 5.5 Anti-forensic indicators

Indicators include missing snapshots that backup schedules predict, snapshot names that are unusual, snapshot trees with inconsistent XIDs, and blocks that appear reused despite active snapshots. These can also result from backup rotation, storage pressure, or normal maintenance. A baseline is essential.

### 5.6 Research and emerging work

Research focuses on recovering files from deleted snapshots, comparing APFS snapshots with Time Machine catalogs, and validating extent maps across versions. Apple changes snapshot behaviour across macOS releases. Documentation needs regular review. Deterministic parsing should remain the standard. Heuristic methods can assist triage but must not be reported as proof.

---

### Worked Example: Recovering a File From a Snapshot

This example is illustrative and not based on captured evidence. The examiner parses the Data volume and lists three snapshots. The snapshots have names that suggest scheduled backups. The examiner records each name and transaction identifier as an evidence identifier for that source.

The live file tree contains 120 files. The examiner reads the tree root of the oldest snapshot and lists 118 files. Two names appear only in the snapshot. One of them is `draft_v2.docx`. The examiner records this as an observation. The interpretation is that the file existed when that snapshot was created and is absent from the live view now. The examiner does not claim that a person deleted it.

The examiner resolves the file object in the snapshot tree. Its metadata includes size and timestamps. The extent tree maps the content to physical blocks. Because the snapshot holds a reference, those blocks cannot be reused. The examiner reads them from the working copy and writes a recovered file to the output directory. The output is hashed.

The examiner repeats the extraction from a newer snapshot. That snapshot also contains `draft_v2.docx`. The two recovered hashes match. This supports the conclusion that the content was unchanged between the two snapshots. If the hashes differed, the examiner would report two versions and label each with its snapshot.

The examiner then compares the recovered hash with files in the live volume. No live file matches. The examiner also checks the file signature and internal structure where possible. A hash match across snapshots is strong evidence that the same bytes were present at both points. It does not prove who created the file.

Finally, the examiner checks whether the snapshot name appears in a backup schedule or system log. If it does, the snapshot time may be bounded more tightly. If not, the examiner reports only the transaction identifier and the timestamps stored in the file object.

### Sharing, Deduplication, and File Identity

A snapshot and the live volume can point to the same physical blocks. A clone and its source can also share blocks. This sharing means that physical block location is not a unique identity for a file. Two file objects with different names and different object identifiers can have identical content and shared extents.

The examiner should separate three ideas. A file object is a metadata record with an object identifier. A name is a directory entry that points to that object. Content is a set of blocks described by an extent tree. A rename changes the name. A clone creates a new file object that shares content. A snapshot preserves a tree root. None of these operations necessarily duplicates data.

When reporting a recovered file, the examiner should state the object identifier, the name in the source tree, the snapshot or checkpoint identifier, and the content hash. This prevents confusion between a file version and a file object.

### Snapshot Creation and Deletion Limits

Snapshot creation is fast because it writes metadata rather than copying data. It still changes the container. A new checkpoint is committed. An examiner who creates a snapshot on evidence changes the file system. Snapshot deletion removes a named reference. The blocks become free when no tree references them. A deleted snapshot may still leave metadata in an older checkpoint for a short time.

Not every volume has snapshots. A clean installation with no backup events may have none. The absence of snapshots does not mean that no older file versions exist. Checkpoints may hold older states. The examiner should check both sources.

### Verification Checklist for Snapshot Recovery

The examiner should validate six items. First, the snapshot tree must parse with consistent entry counts. Second, the snapshot name and transaction identifier must be recorded. Third, the tree root must resolve through the volume object map from the same checkpoint. Fourth, the file object must have a plausible size and timestamp. Fifth, the extent tree must map to blocks inside the container. Sixth, the recovered content must be hashed and its signature checked.

A recovered file that fails one of these checks should be labelled as uncertain. The examiner should not discard it silently. A partial recovery may still be useful when combined with other evidence.

### Time Statements in Snapshot Reports

A snapshot does not carry a reliable wall-clock time by itself. Some tools report a creation time derived from system metadata. The examiner should record that value as tool-reported. The transaction identifier gives order. File timestamps inside the snapshot give additional time clues. The final report should say that a file was present in a named snapshot with a given identifier, and that the snapshot order is known. It should not say that a person created the file at a precise second.

### Field Reference and Interpretation Limits

The table below lists the values used in copy-on-write and snapshot analysis. Each value is an observation.

| Source | Field | Forensic use | Limit |
|---|---|---|---|
| Volume superblock | Snapshot tree root | Locates snapshot objects | Must resolve with the volume object map |
| Snapshot object | Name | Identifies the source state | Can be changed or deleted |
| Snapshot object | Transaction identifier | Orders snapshots | Not a wall-clock time |
| Snapshot object | Tree root | Locates files in that state | Must be parsed with matching object map |
| File object | Size and timestamps | Describes the file | Depends on the clock |
| Extent tree | Physical block ranges | Locates content | May be shared with other trees |
| Content hash | Digest of recovered bytes | Compares versions | Does not prove authorship |

### Worked Example: Three Versions of One File

The examiner finds a file named `notes.txt` in the live tree and in two snapshots. The live hash is A. The newest snapshot hash is B. The oldest snapshot hash is C. Three different hashes show three different content states. The examiner records each hash with its source identifier.

The examiner compares timestamps. The oldest snapshot file has the earliest modification time. The live file has the latest. This supports an interpretation that the content changed over time. The examiner does not claim that a person edited the file. An application could have written each version.

The examiner checks extent maps. The oldest version and the newest snapshot version share no extents. The newest snapshot version and the live version share some extents. This is consistent with partial copy-on-write. A small edit writes only some blocks. The examiner records the shared ranges and does not infer the size of the edit from them alone.

The examiner then checks whether a named snapshot exists in a backup catalog. A matching name gives a possible creation window. The examiner reports the window as an estimate. The transaction identifiers give order within the volume.

### Copy-on-Write and Deleted Data

Copy-on-write reduces in-place overwrites of metadata. It does not guarantee that deleted data survives. The space manager can reuse old blocks at any time. A snapshot prevents reuse of blocks it references. Without a snapshot, an old block may be reused quickly.

An examiner should not assume that every old version exists. The number of versions depends on snapshots, checkpoints, and allocation activity. A busy volume reuses blocks faster. A solid-state drive with TRIM may discard them sooner.

### Snapshot Deletion

Deleting a snapshot removes a named reference. The blocks it held become free when no other tree references them. The snapshot object may remain in an older checkpoint for a short time. The examiner can look for it there. A report should state that the snapshot was not present in the current state but a matching tree root was found in an older checkpoint.

### Reporting Structure

A snapshot finding should list the snapshot name, identifier, transaction identifier, file name, file object identifier, extent summary, and content hash. It should state the source state for each value. It should then give the interpretation and the alternatives. A statement that a file existed in a snapshot is supported by the tree. A statement that a person created or deleted it requires another source.

### Common Examination Questions

Does copy-on-write mean old data always survives? No. It means the file system writes new blocks instead of overwriting the old ones during an update. The old blocks become free. The space manager can reuse them. A snapshot prevents reuse of the blocks it references. Without a snapshot, survival depends on later allocation activity.

Is a snapshot a full copy? No. It records a tree root. Unchanged blocks stay shared. Only blocks written after the snapshot are unique to the live volume. A snapshot is therefore cheap to create and can be created often.

Can a snapshot be created after a file was deleted? No. A snapshot captures the current state. It cannot recover a file that is already absent. An older snapshot taken before the deletion can contain it. This is why examiners list all snapshots and order them.

Can a deleted snapshot still help? Yes. Its tree root may remain in an older checkpoint for a short time. The examiner can parse that checkpoint with its own object map. The result is derived evidence and must be labelled.

Does a snapshot give an exact creation time? Not reliably. Some tools report a creation time from system metadata. The transaction identifier gives order. The examiner should treat the reported time as tool output and confirm it with external evidence where possible.

Why do two snapshots contain the same hash for a file? Either the file did not change between them or a later change was reversed. The examiner should compare extent maps and timestamps. Identical hashes show identical bytes. They do not show that no event occurred.

What is the difference between a snapshot and a checkpoint? A snapshot is a named persistent reference created by a user, a backup feature, or an update process. A checkpoint is an internal committed container state that is reused automatically. Both allow recovery of prior states. Their lifetimes differ.

### Acquisition Priorities

The examiner should acquire the image before listing snapshots on a live system. Live commands can create checkpoints. The examiner should record the container UUID, volume roles, and snapshot names at acquisition time. The raw bytes of snapshot tree objects should be hashed. A reviewer can then verify that the same objects were parsed.

If the volume is encrypted, the examiner should record the protection state. Snapshot trees may not be readable without keys. A report that says no snapshots exist would be wrong if the trees were encrypted.

### Final Reporting Structure

A snapshot report should contain five parts. First, volume identification with name, role, and object identifier. Second, a snapshot list with names and transaction identifiers. Third, a per-file table with source snapshot, object identifier, extent summary, and content hash. Fourth, interpretation with alternatives and confidence levels. Fifth, limitations that include snapshot deletion, storage media, clock accuracy, and encryption. Every recovered file must carry its source snapshot identifier so a reviewer can trace it.

## References

- [Apple File System Guide](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple Inc. Accessed 2026-11-27.
- [About APFS snapshots](https://support.apple.com/guide/disk-utility/snapshot-apfs-25b8f1493c18/mac) — Apple Inc. Accessed 2026-11-27.
- [libfsapfs](https://github.com/libyal/libfsapfs) — Joachim Metz. Accessed 2026-11-27.
- [APFS file system](https://en.wikipedia.org/wiki/Apple_File_System) — Wikipedia. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
