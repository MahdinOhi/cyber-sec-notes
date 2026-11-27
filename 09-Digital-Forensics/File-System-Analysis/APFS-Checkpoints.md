---
title: APFS Checkpoints
aliases:
  - APFS Checkpoint Descriptors
  - APFS Transaction Identifiers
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

# APFS Checkpoints

> [!info]+ Key idea
>
> An APFS checkpoint is a committed, consistent state of the container. APFS keeps two checkpoint descriptor areas and alternates between them, so an older valid state may remain on disk and give an examiner a view of files before a change.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Mounting or repairing an image can create new checkpoints and overwrite older states.

---

## 1. Fundamentals: A Committed State

A checkpoint in APFS is a set of structures that together describe a valid container state. It includes a container superblock, an object map, and the space manager state. APFS writes changes using copy-on-write. It writes new objects to free blocks, updates the object map, and only then switches to a new checkpoint. The switch is an atomic operation because the container alternates between two descriptor areas near the start of the container.

Transaction identifiers (XIDs) order checkpoints. A higher XID means a newer state. When the container opens, it reads both descriptors and selects the valid one with the higher XID. If a crash occurs during a write, the other descriptor still points to the previous valid state. This is how APFS avoids a metadata repair step after power loss.

For forensics, checkpoints are valuable because they are snapshots of metadata at commit points. An older checkpoint may show a file that was later deleted, a name before a rename, or a volume before removal. The older state is not a backup in the user sense. It is a leftover committed state that survives until the container reuses those blocks.

### 1.1 Terminology

| Term | Meaning |
|---|---|
| Checkpoint | Committed consistent container state |
| Descriptor area | Area near the start of the container that holds a checkpoint pointer |
| XID | Transaction identifier that orders checkpoints |
| Checkpoint data area | Area that holds the superblock, object map, and other checkpoint objects |
| Atomic commit | Change that becomes visible all at once |
| Copy-on-write | Writing a new version instead of overwriting the old one |
| Generation | Value that distinguishes versions of an object |

### 1.2 A simple example

A user deletes a file at 14:00. APFS writes new directory and extent objects, updates the volume object map, writes a new container superblock, and switches the active descriptor to the new checkpoint with XID 1200. The previous checkpoint with XID 1199 still exists in the other descriptor area. Its object map still points to the directory tree that contains the file. An examiner with a working copy can parse XID 1199 and recover the file name and metadata, even though the live volume no longer lists it.

The block content of the file may also survive because copy-on-write did not overwrite it. Whether it survives depends on later allocations.

---

## 2. Technical Internals

### 2.1 Two descriptor areas

The container reserves two checkpoint descriptor areas at the start of the container. Each area holds a descriptor that points to a superblock and an object map in the checkpoint data area. APFS writes to the area that is not currently active. After the new objects are written, it updates the inactive descriptor. The active descriptor then changes.

This alternation means that each area holds a different generation of the container. The examiner should read both. The one with the higher valid XID is current. The other is the previous committed state.

```mermaid
flowchart TD
  A["Start container"] --> B["Read descriptor area 0"]
  A --> C["Read descriptor area 1"]
  B --> D["Compare transaction identifiers"]
  C --> D
  D --> E["Choose highest valid XID"]
  E --> F["Resolve object map"]
  F --> G["Read volume superblocks"]
  B --> H["Older checkpoint for recovery"]
  C --> H
```

The diagram shows how a parser reads both descriptors, compares XIDs, and chooses the current state. The other descriptor remains available as an older checkpoint.

### 2.2 Checkpoint data area

The checkpoint data area holds the objects referenced by descriptors. These include container superblock copies, object maps, and space manager structures. Because each checkpoint points to its own object map, two checkpoints can resolve the same OID to different physical blocks. This is the mechanism that preserves older object versions.

An examiner should treat an older object map as a separate namespace. An OID value is meaningful only within one checkpoint. Mixing object maps from two checkpoints produces incorrect results.

### 2.3 Transaction identifiers

Every checkpoint has an XID. XIDs increase monotonically. They give a reliable internal order. XIDs do not encode wall-clock time. A checkpoint with XID 1200 occurred after XID 1199, but the time between them could be seconds or weeks. The examiner must use other sources for time.

XID gaps can indicate checkpoints that were overwritten or a container that was created from a clone. A jump in XID should be reported as an observation with alternative explanations.

### 2.4 Atomicity and crash behaviour

APFS orders writes carefully. It writes new data blocks first, then new metadata objects, then the object map, then the superblock, and finally the descriptor. If a crash happens before the descriptor update, the old checkpoint remains active. If a crash happens after the descriptor update, the new checkpoint is active and complete.

A forensic image of a crashed system may contain a partially written checkpoint. The parser should validate descriptor contents and fall back to the other descriptor. A partially written state is not a valid checkpoint and should not be reported as one.

### 2.5 Checkpoint lifetime

Checkpoint areas are reused. As the container commits new states, older descriptors and object maps are overwritten. On a busy system, an older checkpoint may survive only minutes. On a quiet system, it may survive for days. Solid-state drives with TRIM may discard the physical pages faster.

The examiner should acquire the image before doing any live analysis. Live commands can create new checkpoints and reduce the number of older states available.

### 2.6 Relationship to snapshots and clones

A snapshot is a named, persistent reference to a volume tree at a point in time. A checkpoint is an unnamed container state created automatically by normal operation. Snapshots persist by design. Checkpoints persist only until overwritten. Both use copy-on-write and both allow recovery of prior file versions, but they differ in lifetime and intent. The examiner should not call a checkpoint a snapshot.

---

## 3. Forensic Analysis of Checkpoints

### 3.1 Observable evidence

The examiner observes two descriptor areas, their XIDs, the superblock references, object map roots, and the objects reachable from each checkpoint. Comparing two states reveals added, removed, and changed objects. These comparisons are observations about the working copy.

### 3.2 Artifact creation and storage

Checkpoints are created by container commits. Commits occur when volumes change, when snapshots are created, and during space management. Each checkpoint writes new metadata objects. Older checkpoint objects remain until reused. The container superblock records the locations of descriptor and data areas.

### 3.3 Recovery methods

Recovery begins by locating the container superblock and the two descriptors. The examiner validates each descriptor and records its XID. The current state is parsed first. Then the older state is parsed with its own object map. The examiner compares volume trees, volume superblocks, and file trees.

A practical recovery technique is to list file OIDs and names in both states. Names present only in the older state are deletion candidates. Names with different timestamps indicate a change between checkpoints. Extents present only in the older state point to blocks that may still hold old content.

### 3.4 Supported conclusions

A valid older checkpoint supports the conclusion that the container had a committed state with those objects before the current state. A name in an older tree supports the conclusion that the name existed at that checkpoint. A different extent map supports the conclusion that the file's blocks changed between checkpoints. An XID order supports the conclusion that one state preceded the other.

### 3.5 Unsupported conclusions

A checkpoint does not prove who made a change. It does not prove the wall-clock time of the change. It does not prove that an older file was intentionally deleted. It does not prove that blocks referenced by an older extent still hold original content. It does not prove that an older checkpoint is complete.

### 3.6 Alternative explanations

A file missing from the current tree can result from deletion, a move to another volume, a rename, or a snapshot that captured an intermediate state. A changed extent map can result from defragmentation, rewriting, or copy-on-write maintenance. An XID gap can result from checkpoint reuse. Each alternative should be checked.

### 3.7 Reliability and limitations

Checkpoint parsing is reliable when descriptors and object maps validate. It is limited by reuse, by encryption, and by tool support. An examiner should not assume that two checkpoints are separated by a known time. On solid-state drives, older states may be absent.

### 3.8 Correlation

Correlate checkpoint findings with snapshots, volume timestamps, file timestamps, and system logs. A file found in an older checkpoint and in a snapshot is strong evidence that it existed at both points. Correlate XID order with log event order where possible. Report the time source for each comparison.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with libfsapfs-based tools or an APFS reader that can select checkpoints. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Listing container information

```bash
# Purpose: display container and checkpoint information on a lab image
apfsutil info /cases/CASE-0001/working/apfs.img > /cases/CASE-0001/output/apfs_info.txt
```

Tool names vary by distribution. Expected illustrative output includes block size, container UUID, checkpoint XIDs, and volume names. Interpretation: record both XIDs. If only one is shown, the tool may be hiding older states. Limitation: tool availability depends on the distribution.

### 4.3 Comparing states with Python

```python
# Objective: compare two lists of file names from two checkpoints
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
current = {"report.txt", "notes.txt", "image.png"}
older = {"report.txt", "notes.txt", "deleted.txt", "image.png"}

added = sorted(older - current)
removed = sorted(current - older)

print("present_only_in_older:", added)
print("present_only_in_current:", removed)
```

The example uses two illustrative sets of names. In a real examination the sets come from parsing two checkpoint trees. Interpretation: names present only in the older checkpoint are deletion candidates. Names present only in the current checkpoint were added after the older state. Error handling is not needed for the example. Evidence integrity: this is pure set arithmetic on derived lists.

### 4.4 Preserving checkpoint evidence

```bash
# Purpose: record hashes of derived checkpoint objects
sha256sum /cases/CASE-0001/output/checkpoint_1199/*.bin > /cases/CASE-0001/output/checkpoint_1199.sha256
```

The command hashes extracted objects. Interpretation: the manifest supports verification that derived objects were not changed. Limitation: hashing derived objects does not prove that extraction was correct.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should parse both checkpoints for each image and store object maps, volume trees, and file lists in separate tables keyed by XID. Comparing tables reveals changes. Hashing each object supports verification. A reviewer should be able to select a checkpoint by XID and inspect its tree.

Automation must not mix object maps across checkpoints. Each parse should use the object map from the same checkpoint as the superblock.

### 5.2 Timeline construction

Checkpoints provide order, not absolute time. A timeline builder should place checkpoint-derived events as a sequence between timestamped events from logs and file metadata. The examiner should label these as ordered but not precisely timed. Correlation with a known timestamped event in both states can bound the time range.

### 5.3 Cross-source correlation

Correlate checkpoint changes with snapshots, USN-like logs if present on the system, and application logs. On macOS, Unified Logs may record file operations with timestamps. A file that appears in a log and in an older checkpoint gives stronger evidence.

### 5.4 Encrypted and damaged volumes

Encrypted volumes may prevent reading volume trees even when checkpoint descriptors are visible. The examiner should record the encryption state. A damaged descriptor can be ignored in favor of the other. If both descriptors are damaged, object scanning may recover metadata, but results are derived and must be labelled.

### 5.5 Anti-forensic indicators

Indicators include rapidly changing checkpoint XIDs with few user files, missing older checkpoints, checkpoint data areas that are zeroed, and volume trees that change without matching events. These can also result from normal maintenance, TRIM, or a short checkpoint lifetime. A baseline is needed.

### 5.6 Research and emerging work

Research focuses on recovering older checkpoints from solid-state drives, validating checkpoint sequences, and correlating XIDs with wall-clock time. APFS changes across macOS versions, so documentation needs regular review. Deterministic parsing should remain the standard, with heuristics used only for triage.

---

### Worked Example: Comparing Two Checkpoints

This example is illustrative and not based on captured evidence. The examiner reads two checkpoint descriptors. Descriptor A reports transaction identifier 1199. Descriptor B reports transaction identifier 1200. Both validate. The examiner treats B as the current state and A as the previous committed state.

Using B's object map, the examiner resolves the Data volume superblock and its file tree. The file tree contains 42 entries at the root. Using A's object map, the examiner resolves the same volume object identifier. The superblock at A has a different modification time and the file tree has 40 entries. The examiner lists the names in both sets. Two names occur only in A. One name occurs only in B.

The examiner records these as observations. The interpretation is that two files were removed from the volume view and one was added between the two checkpoints. The examiner does not claim to know who made the changes or when in wall-clock time they occurred. The transaction identifiers give order only.

Next, the examiner compares extent maps for a file that exists in both states. In A, the file occupies physical blocks 4000 to 4007. In B, it occupies blocks 4100 to 4107. The interpretation is that the file was rewritten. The old blocks may still hold the previous content. The examiner reads them from the working copy and hashes the result. The hash is compared with the current file content. The two hashes differ. This supports the rewrite interpretation.

The examiner then checks the snapshot tree. A named snapshot points to a tree root that matches the file set in A. This is important. The snapshot preserves the older state deliberately. The older checkpoint may be overwritten soon, but the snapshot will remain until deleted. The examiner reports the snapshot as a stronger source for the older file versions.

The final note records each observation with its checkpoint identifier. It states that checkpoint order is reliable and absolute time is not. It lists alternative explanations for each change: a normal rewrite, an application update, a move between volumes, or a backup operation.

### What a Checkpoint Is Not

A checkpoint is not a backup. It is an internal committed state that the container reuses. An examiner may find only one valid checkpoint on a busy system. A checkpoint is also not a snapshot. A snapshot is a named reference created by a user or a system feature. It persists. A checkpoint exists because of the normal commit path.

A checkpoint is not a log in the NTFS sense. It does not record a list of operations. It records a state. The examiner compares two states to infer changes. There is no entry that says delete or rename. This distinction shapes the language of the report. The examiner says that a name is absent from one state and present in another. The examiner does not say that a delete event was recorded.

### Checkpoint Lifetime and Storage Media

Checkpoint descriptor areas are reused. As the container commits new states, older descriptors and object maps are overwritten. On a spinning disk, old objects may remain as free blocks for a while. On a solid-state drive, the TRIM command and garbage collection can erase them quickly. The number of available checkpoints depends on workload and storage technology.

A forensic image taken from a live system may already have lost older checkpoints. A live query can create new checkpoints. The examiner should acquire the image before running analysis commands on the source. If live analysis is required, the examiner should record the commands and their effect on the container state.

### Validation Checklist for Checkpoint Parsing

The examiner should validate five items before using a checkpoint. First, the descriptor must contain a valid superblock reference. Second, the object map root must resolve to a readable B-tree node. Third, volume superblocks must have a recognized magic and plausible feature flags. Fourth, tree nodes must have consistent entry counts. Fifth, the transaction identifier must be recorded and compared with the other descriptor.

A failure in any item should be reported. A parser that silently falls back to another structure can hide the failure. The examiner should keep raw hashes of each descriptor area so a reviewer can verify that the same bytes were parsed.

### Correlating Checkpoint Order With Other Evidence

Checkpoint order can be compared with volume modification times and file timestamps. If a file's metadata time falls between two checkpoint times, the file may have changed in that interval. However, checkpoint times are not stored as wall-clock values. The interval must be bounded by timestamped events from other sources such as system logs. The examiner should describe the bounds rather than a precise time range.

### Field Reference and Interpretation Limits

The table below lists the values an examiner uses in checkpoint analysis. Each value is an observation.

| Value | Forensic use | Limit |
|---|---|---|
| Descriptor position | Identifies the two checkpoint areas | Both may be valid |
| Transaction identifier | Orders checkpoints | Not a wall-clock time |
| Superblock reference | Locates a committed superblock | Must resolve through the matching map |
| Object map root | Locates objects for that state | Cannot be mixed with another checkpoint |
| Checksum or validation result | Detects damaged descriptors | Failure does not prove tampering |
| Container UUID | Links the container to configuration | Stable across checkpoints |
| Volume list | Shows volumes in that state | A volume may appear in one state only |
| Tree roots | Locates files in that state | Must be read with the matching object map |

### Worked Example: A Volume That Appears in One Checkpoint

The examiner parses the current checkpoint with transaction identifier 1500. The volume list contains three volumes. The older checkpoint with transaction identifier 1490 contains only two. The examiner reads the superblock of the missing volume in the current checkpoint. It has a format time that falls after the older checkpoint's volume modification times.

Interpretation: the volume was added after the older checkpoint. The examiner does not claim that a person added it. A system update or an application could have created it. The examiner checks system logs for a volume creation event. A matching log entry supports the interpretation. Without it, the report says that the volume appears in one state and not the other.

The examiner then checks whether the older checkpoint is valid. Its checksum passes and its object map resolves. If the older checkpoint failed validation, the absence of the volume would be unreliable. The examiner would report that the comparison could not be made.

### Checkpoint Versus Snapshot in Practice

A snapshot is a named object inside a volume. It persists until deleted. A checkpoint is a container-level state that is reused. An examiner can list snapshots from a volume tree. An examiner can only compare the two available checkpoints. There is no list of past checkpoints because they are overwritten.

A file found in a snapshot is available as long as the snapshot exists. A file found only in an older checkpoint may disappear after the next commit. The examiner should acquire the image before further analysis. A live command can create a new checkpoint and overwrite the older one.

### Validation Before Comparison

The examiner should validate both descriptors before comparing states. A descriptor with a failed checksum should not be used. If both fail, checkpoint comparison is not possible. The examiner should then rely on snapshots or on file system carving.

The examiner should also confirm that the two checkpoints belong to the same container. The container UUID should match. A different UUID suggests that the images came from different containers. A comparison across containers would be meaningless.

### Reporting Structure

A checkpoint finding should list both transaction identifiers, the validation result for each, and the differences observed between states. It should state that order is known and absolute time is not. It should give the source checkpoint for each recovered file name. It should list alternative explanations: normal copy-on-write, a move, an application update, or an interrupted operation.

### Common Examination Questions

Which checkpoint should be treated as current? The valid descriptor with the higher transaction identifier. The examiner must validate both descriptors first. A descriptor with a failed checksum is not reliable even if its identifier is higher.

Can both descriptors be valid? Yes. That is the normal case. One is newer and one is older. The examiner should parse both. The older one is a source of prior state. It is not an error condition.

Can there be more than two checkpoints? The container keeps two descriptor areas. Older checkpoint data blocks may remain as free space, but they are not referenced by a valid descriptor. An examiner can search for old superblock magic values in free space. Any result from such a search is a candidate and must be labelled as derived evidence.

Does a lower transaction identifier give a time? No. It gives order only. A checkpoint with identifier 1200 may have been committed seconds or days after identifier 1199. The examiner needs timestamped events from other sources to bound the time.

Can a checkpoint recover a deleted file? Sometimes. If the older checkpoint still references the file tree that contains the name and extents, the file can be read from those blocks. The blocks must still hold the content. A snapshot is a more durable source because the file system keeps its references.

Why can a file be present in a snapshot but absent from both checkpoints? A snapshot is a persistent named object. It can hold a tree root that is not the root of either current checkpoint. The container keeps the blocks because the snapshot references them. This is normal.

What if both descriptors fail validation? Checkpoint comparison is not possible. The examiner should use snapshots, file carving, and other artifacts. The failure should be recorded as a limitation.

### Acquisition Priorities

The first priority is to acquire the image before running live analysis. A live query can create a checkpoint and overwrite the older one. The second priority is to record the container UUID and both transaction identifiers at acquisition time. The third priority is to preserve the raw bytes of both descriptor areas. A hash of each area lets a reviewer verify that the same bytes were parsed.

If the container is encrypted, the examiner should record the protection state before attempting decryption. Decryption should happen on a working copy. A failed decryption attempt on original media can change state.

### Final Reporting Structure

A checkpoint report should contain five parts. First, container identification with UUID and block size. Second, descriptor validation results with both transaction identifiers. Third, a comparison of volume lists and file trees with the source labelled for each difference. Fourth, a list of supported conclusions and alternative explanations. Fifth, limitations that include checkpoint lifetime, storage media, clock accuracy, and encryption state. This structure keeps the analysis reviewable and prevents an order statement from being read as a time statement.

## References

- [Apple File System Guide](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple Inc. Accessed 2026-11-27.
- [libfsapfs](https://github.com/libyal/libfsapfs) — Joachim Metz. Accessed 2026-11-27.
- [APFS file system](https://en.wikipedia.org/wiki/Apple_File_System) — Wikipedia. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
