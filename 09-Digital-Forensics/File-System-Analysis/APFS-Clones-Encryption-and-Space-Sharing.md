---
title: APFS Clones, Encryption, and Space Sharing
aliases:
  - APFS File Clones
  - APFS Encryption Internals
  - APFS Shared Space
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

# APFS Clones, Encryption, and Space Sharing

> [!info]+ Key idea
>
> APFS file clones share blocks until one copy changes, encryption applies keys at the volume level, and all volumes share one pool of free space. These three features change how an examiner interprets file identity, access requirements, and capacity.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Do not attempt to unlock encrypted evidence on original media. Record key sources and protection state.

---

## 1. Fundamentals: Three Related Features

APFS file clones are separate directory entries that initially share the same data blocks. When one clone is modified, APFS writes the changed blocks elsewhere. The other clone keeps the original blocks. Clones are created with `cp -c` on macOS and by some applications that need fast copies.

APFS encryption protects volume data with keys. Each encrypted volume has key material stored in a keybag. User passwords, recovery keys, or institutional keys unlock the keybag. FileVault uses APFS encryption on macOS startup volumes. A sealed system volume uses a hash tree for integrity, which is separate from encryption but related to trust.

Space sharing means that volumes inside one container draw from a common pool. There are no fixed partition boundaries. Quotas and reserves can be configured, but they are limits rather than sizes. A snapshot or clone consumes space only for unique blocks.

These features matter together. A clone may appear twice in a volume with no duplicated content. An encrypted volume may be listed but not readable. A volume may grow because other volumes freed blocks. An examiner who ignores these effects can misread file counts, content availability, and capacity.

The general APFS note is [[APFS]], and snapshots are covered in [[APFS-Copy-on-Write-and-Snapshots]]. This note focuses on clones, encryption keys, and shared space.

### 1.1 Terminology

| Term | Meaning |
|---|---|
| Clone | Separate file entry that initially shares data blocks with another file |
| Keybag | Structure that stores wrapped encryption keys for a volume |
| Wrapped key | Key encrypted under another key |
| Personal key | Key derived from a user password |
| Recovery key | Key held by the user or institution for recovery |
| Sealed system volume | Read-only system volume verified by a hash tree |
| Quota | Maximum space a volume may use |
| Reserve | Space guaranteed to a volume |
| Space manager | Container structure that tracks free and used blocks |

### 1.2 A simple example

A user clones a 2 gigabyte video with `cp -c`. The directory shows two files. The container uses almost no extra space because both files point to the same extents. The user edits one clone. APFS writes only the changed blocks and updates that clone's extent map. The other clone still points to the original blocks.

Later, the user enables FileVault. The volume keybag holds a volume key wrapped by a key derived from the user password. An examiner with an image but no password can see container structure but may not read file content. The Data volume has a quota of 200 gigabytes, but the container pool is 500 gigabytes. If another volume is deleted, the Data volume can grow into the freed space.

---

## 2. Technical Internals

### 2.1 File clones

A clone is created by writing new metadata that references the same extents as the source file. The file tree contains two file objects with different OIDs and names. Their extent maps point to the same physical blocks. APFS records clone relationships so the file system can manage space correctly.

When one clone is modified, copy-on-write writes new blocks for that clone. The extent map of the modified clone diverges. The unmodified clone keeps the original extents. This means that two files with identical hashes may share all blocks, share some blocks, or have no shared blocks after both are modified.

For forensics, clones create a trap. A hash match between two files does not prove that one was copied by a user in the conventional way. It may be the result of a clone operation. The examiner should inspect extent maps and clone metadata before interpreting similarity.

### 2.2 Encryption architecture

```mermaid
flowchart TD
  USER["User password or recovery key"] --> WRAP["Key derivation"]
  WRAP --> KEYBAG["Volume keybag"]
  KEYBAG --> VKEY["Unwrapped volume key"]
  VKEY --> META["Volume metadata decryption"]
  VKEY --> DATA["File data decryption"]
  CSB["Container superblock"] --> VOL["Volume superblock"]
  VOL --> ENCFLAG["Encryption state and keybag reference"]
  ENCFLAG --> KEYBAG
  SSV["Sealed System Volume"] --> HASH["Hash tree verification"]
```

The diagram shows that a password or recovery key unwraps a keybag. The keybag holds the volume key used for metadata and data. The volume superblock records encryption state. The sealed system volume uses a hash tree for integrity rather than user encryption.

### 2.3 Keybags and key types

A keybag stores wrapped keys. A personal key is derived from a user password. A recovery key is a separate secret that can unlock the volume. An institutional key may be held by an organization. Multi-user systems can have several keybag entries. Each entry unlocks the same volume key.

Encryption algorithms used by APFS include Advanced Encryption Standard (AES) in XEX-based tweaked-codebook mode with ciphertext stealing (XTS) for file data. The examiner should not rely on a specific algorithm for every version. The volume metadata records the encryption state.

A locked encrypted volume may still expose the container structure and volume superblock. File names and content may be unreadable. An examiner should record what was visible without keys and what required keys.

### 2.4 Sealed system volume

Modern macOS uses a signed system volume. Its contents are covered by a hash tree. The seal allows the system to verify that system files have not changed. This is integrity verification, not confidentiality. The Data volume holds user files and is not sealed in the same way.

For forensics, a verified system volume helps establish the operating system version and confirms that system binaries are intact. A failed verification is a finding that needs explanation. It may indicate modification or an interrupted update.

### 2.5 Space sharing and the space manager

The container space manager tracks free blocks with allocation structures. Each volume reports used and free space, but the numbers come from the shared pool. A quota limits how much a volume may consume. A reserve guarantees a minimum. When blocks are freed, they return to the pool and become available to all volumes.

Snapshots and clones affect space accounting. A snapshot holds references to blocks so they cannot be reused. A clone shares blocks until modified. Reported volume usage may therefore differ from the sum of file sizes. The examiner should not use reported free space alone to estimate recovery potential.

### 2.6 Interaction between features

Encryption and snapshots interact. A snapshot of an encrypted volume preserves encrypted blocks. Without keys, a parser may see extent maps but not content. Clones and snapshots interact because both hold references to shared blocks. The space manager must keep any block referenced by at least one tree. Deleting a file may not free blocks if a snapshot or clone still references them.

---

## 3. Forensic Analysis

### 3.1 Observable evidence

The examiner observes clone relationships, extent maps, encryption flags, keybag references, volume roles, quotas, reserves, and container space manager values. From these the examiner can derive shared blocks, protection state, and capacity limits. These are observations about the working copy.

### 3.2 Artifact creation and storage

Clones are created by file copy commands and application operations. Encryption is configured at volume creation or later. Keybags change when passwords or keys change. Quotas and reserves are set by administrators. Space manager values change on every allocation and free.

### 3.3 Recovery methods

Recovery begins by identifying volume roles and encryption state. Encrypted volumes should be acquired and recorded before any unlock attempt. For readable volumes, the examiner builds an extent map for each file and compares maps to detect shared blocks. Clone metadata and file hashes help group related files.

Space analysis uses container space manager values plus volume quotas and reserves. Deleted files are recovered from free blocks, snapshots, and older checkpoints. Shared blocks held by snapshots are not available even if the live volume reports them as free.

### 3.4 Supported conclusions

Shared extents support the conclusion that two file objects reference the same physical blocks. A clone relationship supports the conclusion that one file was created from another through a clone operation. An encryption flag supports the conclusion that the volume is protected. A quota value supports the conclusion that a limit was configured. A hash tree verification supports the conclusion that the system volume matched its seal at verification time.

### 3.5 Unsupported conclusions

Shared extents do not prove which file was the source. Encryption does not prove who knew the password. A quota does not prove that the volume ever reached the limit. A verified seal does not prove that the system was never compromised. Reported free space does not prove that deleted content is recoverable.

### 3.6 Alternative explanations

Identical hashes can result from a clone, a normal copy, or independent creation of the same content. A locked volume can result from a missing key, an incorrect password, or an unsupported tool. Unusual space usage can result from snapshots, clones, or fragmentation. Each alternative should be tested.

### 3.7 Reliability and limitations

Clone detection is reliable when extent trees and clone metadata validate. Encryption state is reliable from volume metadata. Capacity figures depend on the space manager state at acquisition. Limitations include tool support for new encryption features and the inability to read locked volumes.

### 3.8 Correlation

Correlate clone relationships with shell history and application logs. Correlate encryption state with FileVault configuration and key escrow records. Correlate quotas with administrative configuration. Correlate shared blocks with snapshot membership.

---

## 4. Practical Implementation

### 4.1 Environment

Use a macOS laboratory system for `diskutil` commands and a Linux laboratory system with APFS readers for image parsing. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Listing volume roles and encryption

```bash
# Purpose: list APFS volumes with roles and encryption state on a lab system
diskutil apfs list
```

Expected illustrative output shows container capacity, volume names, roles, mount points, and encryption type. Interpretation: identify the Data volume as the main source of user evidence. Limitation: live output differs from an acquired image if changes occurred after acquisition.

### 4.3 Creating and comparing a clone in a lab

```bash
# Purpose: create a clone on disposable lab data
cp -c /Volumes/Lab/source.txt /Volumes/Lab/clone.txt

# Purpose: compare inode and extent information
ls -li /Volumes/Lab/source.txt /Volumes/Lab/clone.txt
```

The `-c` flag creates a clone instead of copying bytes. Expected illustrative output shows two different inode numbers. Interpretation: different OIDs with shared extents indicate a clone. Limitation: `ls` does not show extent sharing. A parser is required.

### 4.4 Detecting shared blocks with Python

```python
# Objective: find files whose extent maps point to the same blocks
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
files = {
    "source.txt": frozenset(range(1000, 1006)),
    "clone.txt": frozenset(range(1000, 1006)),
    "other.txt": frozenset(range(2000, 2008)),
}

seen = {}
for name, blocks in files.items():
    for block in blocks:
        seen.setdefault(block, set()).add(name)

for block, names in sorted(seen.items()):
    if len(names) > 1:
        print("shared_block", block, "files", sorted(names))
```

The dictionaries are illustrative extent maps. Interpretation: a block referenced by more than one file shows sharing, which is consistent with a clone or snapshot. Limitation: sharing can also come from hard links or snapshot references.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should store file OIDs, extent maps, clone relationships, and hashes in linked tables. Shared blocks can be indexed by physical block number. This makes it possible to find all files that reference a block. Encryption state and keybag metadata should be recorded per volume.

Automation must preserve which checkpoint or snapshot supplied each extent map. A block may be shared in one state and unique in another.

### 5.2 Timeline construction

Clone creation has no dedicated timestamp in the file object. The clone's creation time may be copied from the source. The examiner should look at directory entry timestamps and external logs. Encryption changes can be correlated with configuration changes and user logins. Space changes can be correlated with file operations but not precisely dated.

### 5.3 Cross-source correlation

Correlate clone relationships with command history and application logs. Correlate encryption state with login records and key escrow. Correlate quota changes with administrative logs. Correlate shared blocks with snapshot lists. A clone relationship supported by both metadata and shell history is stronger than metadata alone.

### 5.4 Encrypted evidence handling

The examiner should acquire the encrypted image, hash it, and record the protection state. Decryption should happen on a working copy. Keys should be documented by source but not stored in the report. An examiner who cannot unlock the volume should report exactly which structures were visible and which were not.

### 5.5 Anti-forensic indicators

Indicators include many clones with unusual names, encrypted volumes with recent keybag changes, quotas changed near an event, and space manager values that disagree with file totals. These can also result from normal application behaviour and administrative work. A baseline is essential.

### 5.6 Research and emerging work

Research focuses on clone detection across snapshots, keybag analysis without passwords, and space accounting accuracy. Apple changes these features across macOS releases, so reference material needs regular review. Deterministic parsing should remain the standard. Heuristic methods can assist triage but must not be reported as proof.

---

### Worked Example: Two Files, One Set of Blocks

This example is illustrative and not based on captured evidence. The examiner parses a volume file tree and finds two files in the same directory. `original.mov` has object identifier 3100. `copy.mov` has object identifier 3101. Both report a size of 2,147,483,648 bytes. Both have identical content hashes. A quick conclusion might be that one file was copied to the other. The examiner does not make that claim yet.

The examiner decodes the extent trees. Both files begin with the same extent that maps logical blocks 0 to 65,535 to physical blocks 900,000 to 965,535. The two extent trees are identical across all ranges. The file objects are different, but the physical blocks are shared. This is consistent with a clone. The examiner records the shared extents as an observation.

The examiner looks for clone metadata. The file objects contain a reference that links one to the other. The examiner records this as a second observation. The interpretation is that one object was created as a clone of the other. The examiner cannot tell which was the source from the metadata alone. The directory entry times may help, but they can be copied during clone creation.

The examiner then checks the shell history and application logs from other evidence sources. A command that created a clone appears in the history. This supports the interpretation. Without that source, the report would say that the two objects share extents and are consistent with a clone. It would not say that a person copied a file.

Next, the examiner considers snapshots. A snapshot tree also contains a file with the same hash and the same extents. The snapshot holds a reference to those blocks. The examiner now knows that deleting both live files would not free the blocks while the snapshot exists. This affects the recovery plan. The examiner can recover the file from the snapshot even if the live objects are removed later.

### Encryption States and What Is Visible

An examiner should record the encryption state of each volume before drawing conclusions about content. Four states are useful to distinguish. An unencrypted volume allows full parsing. An encrypted but unlocked volume can be parsed with keys supplied during acquisition. An encrypted locked volume may expose the container structure and volume superblock but not the file trees. A volume with an unknown state should be reported as unknown until tested.

Keybags store wrapped keys. A personal key derived from a user password, a recovery key, or an institutional key can unwrap the volume key. The examiner should document the source of any key used. The key itself should not be copied into the report. A key obtained from a user should be recorded as user-supplied, with the time and method.

Encryption does not hide everything. The container superblock and volume metadata may be readable. File names may or may not be readable depending on the protection applied. An examiner who sees volume names but no file names should report exactly that. A report saying the volume was empty would be wrong.

### Quotas, Reserves, and Space Accounting

A quota limits the space a volume may use. A reserve guarantees space for a volume. Both are recorded in volume metadata. The examiner should distinguish them from partition sizes. A volume with a 200 gigabyte quota inside a 500 gigabyte container is not a 200 gigabyte partition. It can grow and shrink within the shared pool.

Space reporting can mislead. A volume may report used space that excludes blocks shared through clones or snapshots. The container space manager has the authoritative view of physical allocation. An examiner who wants to know whether deleted content is recoverable should inspect free blocks in the container and check whether snapshots or clones hold references to them.

A quota change near an event of interest is worth reporting. It may show administrative activity or an attempt to limit growth. It does not prove why the change was made. The examiner should compare it with configuration logs.

### Reporting Guidance

The examiner should write four separate fields for each finding: source volume, source state, object identifier, and content hash. For a clone finding, the examiner should add the shared extent ranges. For an encryption finding, the examiner should add the protection state and the key source. For a space finding, the examiner should separate quota, reserve, and actual container usage.

This structure keeps observation separate from interpretation. A statement that two objects share extents is an observation. A statement that a clone operation occurred is an interpretation. A statement that a person intended to hide data is an assumption unless supported by independent evidence.

### Field Reference and Interpretation Limits

The table below lists the values used in clone, encryption, and space analysis. Each value is an observation.

| Source | Field | Forensic use | Limit |
|---|---|---|---|
| File object | Object identifier | Identifies the metadata object | Different from a block address |
| Extent tree | Physical ranges | Detects shared blocks | Sharing can come from snapshots too |
| Clone metadata | Relationship to source | Supports a clone interpretation | Does not name a person |
| Volume superblock | Encryption state | Shows protection status | Does not reveal keys |
| Keybag reference | Keybag object | Locates wrapped keys | Keys may be unavailable |
| Volume superblock | Role | Identifies System or Data volume | Roles can be copied in a backup |
| Volume metadata | Quota and reserve | Shows configuration | Not a partition size |
| Space manager | Free and used blocks | Capacity analysis | State at acquisition only |

### Worked Example: A Clone After Partial Modification

The examiner finds two files with similar names. File A object 600 has hash X. File B object 601 has hash Y. The hashes differ. The examiner decodes both extent trees. The first eight extents are identical. The ninth extent differs in both logical range and physical range. The examiner records the shared and different ranges.

Interpretation: the two objects share most blocks and diverge in one region. This is consistent with a clone that was partially modified. The examiner does not claim that a person copied the file. An application could have created the clone. The examiner checks clone metadata and finds a relationship between the objects. This supports the clone interpretation.

The examiner then compares timestamps. File B has a later modification time. This is consistent with File B being the modified copy. It does not prove which object was the source. The clone metadata may record a direction, but the examiner should state the field and its meaning.

### Encryption State and Report Language

The examiner should use precise language for encryption. Visible means that a structure was parsed. Locked means that keys were not available. Partially readable means that some structures were parsed but trees were not. Unknown means that the state was not determined.

A report that says an encrypted volume was empty is wrong. The correct statement is that the volume was listed and that its trees were not parsed. A report that says a file was deleted is wrong if the examiner only knows that the name is absent from the current tree. The name may exist in a snapshot.

### Space Reporting Pitfalls

A reported volume size is not a partition size. A quota is a limit. A reserve is a guarantee. Container free space is the shared pool. An examiner should label each value with its meaning. A statement that a volume was almost full should be based on used space relative to quota, not relative to the container total.

Snapshots and clones hold blocks. A volume may report a small used value while the container has little free space. The examiner should check the snapshot tree and shared extents before estimating recovery potential.

### Reporting Structure

A clone finding should list both object identifiers, both hashes, the shared extent ranges, and the different ranges. It should state the clone relationship source. It should give the interpretation and the alternatives. An encryption finding should list the volume name, role, protection state, and key source. A space finding should list quota, reserve, volume used space, and container free space with clear labels.

### Final Cross-Source Correlation

Clone relationships become stronger when shell history or application logs show a clone command. Encryption state becomes clearer when login records and configuration files show key use. Space configuration becomes meaningful when administrative logs show quota changes. The examiner should list each independent source and state what it adds. A conclusion supported by three sources is stronger than one supported by metadata alone.

### Common Examination Questions

How can an examiner tell a clone from a normal copy? A normal copy writes new blocks. A clone shares extents until one file changes. The examiner compares extent maps. Two files with identical hashes and identical physical extents are consistent with a clone. A normal copy can produce identical hashes but different physical extents. Clone metadata gives stronger support when present.

Can a clone relationship prove direction? Sometimes. Metadata may record which object was created from which. The examiner should quote the field and its meaning. Timestamps can help but are not decisive because creation times may be copied. Without a clear field, the report should say that the objects share extents and avoid naming a source.

Does encryption hide file names? It depends on the protection applied and on whether keys are available. An examiner may see volume metadata but not file trees. The report should state exactly which structures were parsed. A locked volume should not be described as empty.

Can a sealed system volume be modified? It is designed to be read-only and is verified by a hash tree. A failed verification is an observation. It may result from an interrupted update or from damage. The examiner should not assume malicious change.

Why do volume sizes not add up to container size? Volumes share a pool. A quota is a limit, not a size. A reserve is a guarantee, not an allocation. Snapshots and clones hold blocks that may not be counted in one volume's used figure. The container space manager is the source for physical capacity.

Does a quota change prove an attempt to limit data? No. Quotas are changed for ordinary administration. The examiner should look for configuration logs and note the time. The change is an observation. The reason is an interpretation that needs support.

### Final Reporting Structure

A finding in this area should contain five parts. First, volume identification with name, role, and object identifiers. Second, protection state and key source where applicable. Third, extent and hash comparison for clones. Fourth, configuration values with labels that separate quota, reserve, and physical usage. Fifth, interpretation with alternatives and limitations. A statement that two objects share blocks is an observation. A statement that a person created a clone is an interpretation. A statement about intent is an assumption unless independent evidence supports it.

## References

- [Apple File System Guide](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple Inc. Accessed 2026-11-27.
- [About APFS snapshots](https://support.apple.com/guide/disk-utility/snapshot-apfs-25b8f1493c18/mac) — Apple Inc. Accessed 2026-11-27.
- [libfsapfs](https://github.com/libyal/libfsapfs) — Joachim Metz. Accessed 2026-11-27.
- [diskutil manual page](https://manpagez.com/man/8/diskutil/) — Apple Inc. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
