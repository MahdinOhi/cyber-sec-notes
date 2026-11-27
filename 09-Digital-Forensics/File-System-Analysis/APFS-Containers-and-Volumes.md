---
title: APFS Containers and Volumes
aliases:
  - APFS Container Architecture
  - APFS Volume Objects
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

# APFS Containers and Volumes

> [!info]+ Key idea
>
> APFS separates storage into a container that owns physical space and volumes that share that space. Objects are addressed by identifiers through an object map, so examiners must resolve object identifiers before they can read file metadata.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Do not mount an evidence image read-write. Mounting can create checkpoints and change metadata.

---

## 1. Fundamentals: Container and Volume Separation

The Apple File System (APFS) was introduced by Apple in 2017. It is designed for flash and solid-state storage. APFS uses a two-level structure. The container is the owner of physical storage. Volumes live inside the container and share its free space. This differs from traditional layouts where each partition has a fixed size and its own file system.

A container has a container superblock, an object map, a space manager, and checkpoint areas. Each volume has a volume superblock, its own object map, and B-trees that store files, directories, extents, and snapshots. The object map is essential. It translates an object identifier (OID), a 64-bit number, into a physical block address. Because writes use copy-on-write, an object can move to a new physical block. The object map records the current location.

For an examiner, this architecture has three consequences. First, a volume cannot be parsed in isolation. The container object map must be read first. Second, free space belongs to the container, not to a volume. A volume can grow at any time. Third, older versions of metadata may remain in checkpoints, so a file system can hold previous states of a volume.

The general APFS family note is [[APFS]]. This note focuses on the container and volume layer.

### 1.1 Terminology

| Term | Meaning |
|---|---|
| Container | Ownership domain for physical blocks and volumes |
| Volume | File system instance inside a container |
| OID | Object identifier, a 64-bit number |
| Omap | Object map that translates OIDs to physical block addresses |
| XID | Transaction identifier used to order checkpoints |
| Checkpoint | Consistent committed state of a container |
| Space manager | Structure that tracks free and allocated blocks |
| Volume superblock | Structure that describes one volume |
| B-tree | Balanced tree used to store APFS metadata |

### 1.2 A simple example

A solid-state drive has one APFS container of 500 gigabytes. Inside it, Apple created a System volume and a Data volume. Later, an administrator adds a third volume for backups. None of the volumes has a fixed partition size. When the backup volume fills, it takes space from the shared pool. When files are deleted from the Data volume, the freed blocks become available to all volumes.

An examiner acquires an image of the disk. The container superblock at the start of the container gives the block size and the location of the object map. The object map gives the physical block of each volume superblock. Only then can the examiner read file names and timestamps.

---

## 2. Technical Internals

### 2.1 Container architecture

```mermaid
flowchart TD
  DISK["Disk partition"] --> CSB["Container superblock NXSB"]
  CSB --> CKPT["Checkpoint descriptors"]
  CSB --> OMAP["Container object map"]
  CSB --> SM["Space manager"]
  OMAP --> VSB["Volume superblock APSB"]
  OMAP --> VOMAP["Volume object map"]
  VOMAP --> FS["Files and directories tree"]
  VOMAP --> EXT["Extents tree"]
  VOMAP --> SNAP["Snapshots tree"]
  FS --> FILE["File object with timestamps"]
  EXT --> BLOCKS["Physical blocks"]
  SNAP --> OLD["Prior version of tree"]
```

The diagram shows the container superblock, its object map, and the space manager. A volume superblock is an object reached through the container object map. Each volume has its own object map and B-trees for files, extents, and snapshots. Snapshots reference older tree states.

### 2.2 The container superblock

The container superblock is the first structure of the container. Its magic is `NXSB`. It records the block size, block count, container features, volume count, the next object identifier, the next transaction identifier, and the locations of checkpoint areas. It also holds a container UUID.

Feature flags describe compatible, read-only compatible, and incompatible features. An examiner must record them because tools from older versions may not parse newer containers. The block size is usually 4096 bytes. All object addresses are block numbers.

The superblock also points to the space manager. The space manager tracks free blocks with a free-space queue and maintains allocation counts. It is stored as objects inside the container, so its own location is resolved through the object map.

### 2.3 Checkpoint areas

APFS writes two checkpoint descriptors near the start of the container. Each descriptor points to a superblock and an object map. The container selects the descriptor with the higher transaction identifier as the current state. Writing alternates between the two descriptors. This gives atomic commits. If a crash occurs during a write, the previous descriptor remains valid.

Checkpoint data blocks hold the objects referenced by descriptors. Older checkpoints may remain until overwritten. An examiner can sometimes read an older superblock or object map and reconstruct earlier volume states. This is a major difference from NTFS and ext4, where logs hold only recent changes.

### 2.4 Object maps

An object map is a B-tree that maps an OID to a physical block address and a generation value. When an object is modified, APFS writes the new version to a different block and updates the object map. The old block may remain until the space manager reuses it.

To read a volume, a parser resolves the volume's OID through the container object map. Then it reads the volume superblock. To read a file, the parser resolves the file's OID through the volume object map. This two-level resolution is why APFS parsing requires the container first.

### 2.5 Volume superblock and trees

A volume superblock has magic `APSB`. It records the volume name, volume OID, features, format and modification timestamps, the root of the file system tree, the extent tree, the snapshot tree, and encryption information. It may also record the volume group and roles such as System or Data.

The file system tree stores directory entries and file metadata. The extent tree maps file extents to physical blocks. The snapshot tree stores named snapshots. Other trees hold reparse points, extended attributes, and clone metadata. Each tree is a B-tree stored as objects.

### 2.6 Space sharing

All volumes in a container draw from one pool of free blocks. Volumes have no fixed boundaries. A volume can be assigned a quota and a reserve. A quota limits the maximum space a volume may use. A reserve guarantees a minimum space. These values are configuration, not partition sizes.

Snapshots also consume space from the pool. Because they share unchanged blocks, a snapshot costs little until the volume changes. Clones share blocks until either file is modified. Space sharing makes capacity planning dynamic and creates forensic links between volumes that share physical blocks.

### 2.7 Roles and sealed system volume

Modern macOS uses a volume group with a System volume and a Data volume. The System volume is sealed (a signed system volume, often called SSV). Its contents are verified by a hash tree. The Data volume holds user files. This separation affects forensics because user artifacts live in the Data volume while system binaries live in a verified read-only volume.

An examiner should identify volume roles early. A sealed system volume may be read-only, and its hash tree can help verify integrity. The Data volume is the main source of user evidence.

---

## 3. Forensic Analysis of Containers and Volumes

### 3.1 Observable evidence

The examiner observes container block size and count, feature flags, UUID, checkpoint transaction identifiers, volume count, volume names and roles, volume timestamps, tree roots, quota and reserve values, and object map entries. These observations describe the container at acquisition.

### 3.2 Artifact creation and storage

The container superblock is written at format time and updated when volumes are added or removed. Checkpoints are written as the container changes. Volume superblocks change when volume metadata changes. Object maps change whenever objects move under copy-on-write. The space manager changes on allocation.

### 3.3 Recovery methods

Recovery begins by locating the container superblock with the `NXSB` magic. The examiner reads the two checkpoint descriptors and compares transaction identifiers. The newer checkpoint is the current state. The older checkpoint is a candidate for prior state recovery.

Next, the examiner resolves volume OIDs through the container object map. Each volume superblock gives tree roots. The examiner reads the file system tree for names and metadata and the extent tree for block locations. Older checkpoints can be parsed the same way to find earlier file states.

### 3.4 Supported conclusions

A valid container superblock supports the conclusion that an APFS container existed with the recorded parameters. A volume superblock supports the conclusion that a volume with that name and role existed. A checkpoint with a lower transaction identifier supports the conclusion that an earlier committed state existed. A quota value supports the conclusion that a limit was configured. A hash tree on a System volume supports the conclusion that the volume was sealed.

### 3.5 Unsupported conclusions

The container does not prove who created a volume. It does not prove that the clock was correct. A checkpoint does not prove when a crash occurred. A volume name does not prove its current mount path. A quota does not prove that the volume ever reached that size.

### 3.6 Alternative explanations

An older checkpoint can come from normal copy-on-write rather than an incident. A missing volume can come from deletion or from a checkpoint that has not yet recorded it. A volume with a System role can come from a standard macOS installation. A mismatch between volume timestamps and logs can come from clock changes. Each alternative should be considered.

### 3.7 Reliability and limitations

Container parsing is reliable when checkpoint checksums and object maps validate. It is limited by tool support for new features and by encryption. If a volume is encrypted, its trees may not be readable without keys. On solid-state drives, older checkpoints may be discarded quickly through TRIM and garbage collection.

### 3.8 Correlation

Correlate volume UUIDs with system configuration and backup catalogs. Correlate checkpoint transaction identifiers with volume modification times. Correlate volume roles with macOS installation records. Correlate space usage with file recovery totals.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with tools that support APFS, such as libfsapfs-based utilities or `apfs-fuse`. Apple tools such as `diskutil` run on macOS and should be used only on lab images. All commands below are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Identifying an APFS container

```bash
# Purpose: list partitions and detect APFS containers
mmls /cases/CASE-0001/working/apfs.img

# Purpose: show filesystem type information
blkid /cases/CASE-0001/working/apfs.img
```

Expected illustrative output from `mmls` shows an Apple partition map or GPT with an APFS partition. `blkid` may report an APFS signature. Interpretation: the partition starting offset must be used when reading the container from a whole-disk image. Errors include ignoring the partition offset. Limitation: `blkid` support varies by distribution.

### 4.3 Listing volumes on macOS

```bash
# Purpose: list APFS containers and volumes on a lab image
diskutil apfs list
```

This command acts on the live system, so it must be used only with a lab image mounted read-only. Expected illustrative output shows container identifier, capacity, volume names, roles, and mount points. Interpretation: compare volume roles with the parsed volume superblocks. Limitation: the command reflects the mounted state, not necessarily an older checkpoint.

### 4.4 Locating container structures with Python

```python
# Objective: find APFS magic values in a raw image
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/apfs.img")
data = IMAGE.read_bytes()

for magic, label in ((b"NXSB", "container_superblock"),
                     (b"APSB", "volume_superblock")):
    positions = []
    start = 0
    while True:
        pos = data.find(magic, start)
        if pos == -1:
            break
        positions.append(pos)
        start = pos + 1
    print(label, "hits", len(positions), "first_offsets", positions[:10])
```

The script searches the image for known APFS magic values and prints the first ten offsets. Interpretation: `NXSB` hits suggest container superblocks. `APSB` hits suggest volume superblocks or copies. Many hits are expected because copy-on-write leaves older objects.

Limitation: magic-value scanning has false positives and does not validate checksums. Evidence integrity: the script reads only.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should parse both checkpoints and all reachable volumes. It should store container UUID, block size, checkpoint transaction identifiers, volume OIDs, names, roles, timestamps, and tree roots in a normalized table. Object map entries should be stored separately with OID, physical block, and generation. Hashing each object allows deduplication.

Automation must handle encryption and feature flags. A parser that cannot read a volume should record the reason rather than skipping it silently.

### 5.2 Timeline construction

APFS containers provide volume creation and modification times in the volume superblock. File trees provide per-file timestamps. Checkpoint transaction identifiers give an internal order. A timeline builder should normalize times to UTC and keep transaction identifiers as a separate sequence. Older checkpoints can add earlier states but not reliable wall-clock times.

### 5.3 Cross-source correlation

Correlate volume UUIDs with backup catalogs and system configuration. Correlate checkpoint order with volume modification times and with macOS logs. Correlate shared physical blocks across volumes to identify clones or snapshots. A file found in a snapshot and in the live volume can be compared by hash.

### 5.4 Encrypted and damaged volumes

FileVault and per-volume encryption can prevent parsing of encrypted metadata. The examiner should acquire the image and record the protection state before attempting decryption. A damaged checkpoint can be bypassed by using the other descriptor. A damaged object map may require object scanning, which produces derived evidence.

### 5.5 Anti-forensic indicators

Indicators include checkpoints with unusual transaction gaps, volumes with recently changed names, space manager values that disagree with file totals, and older checkpoints that are missing. These can also result from normal copy-on-write, maintenance, or TRIM. A baseline is needed before claiming manipulation.

### 5.6 Research and emerging work

Research focuses on parsing newer APFS features, recovering older checkpoints from solid-state drives, and validating object maps after partial overwrite. Apple changes APFS with each macOS release, so documentation needs regular review. Deterministic parsing should remain the standard. Heuristic methods can assist triage but must not be reported as proof.

---

### Worked Example: Resolving a Volume Through Two Object Maps

This example is illustrative and does not describe a real case. The examiner reads the container superblock at the start of the container. The magic is `NXSB`. The block size is 4096 bytes. The container reports three volumes. The checkpoint descriptor with the higher transaction identifier points to a container object map whose root node is object 421.

The examiner resolves the volume objects through that map. Object 1000 maps to physical block 9200. The examiner reads that block and finds a structure with magic `APSB`. This is the volume superblock. It gives the volume name `Data`, its role, and the roots of its file system tree, extent tree, and snapshot tree. These roots are object identifiers, not block addresses.

The examiner now resolves the file system tree root through the volume object map. Object 2000 maps to physical block 15,400. The examiner reads the B-tree node and finds directory entries. One entry carries the name `report.txt` and points to object 2100. Object 2100 maps to physical block 15,900 in the volume object map. The file object there holds timestamps and the root of its extent tree. The extent tree maps file offsets to physical blocks in the container.

The examiner repeats the process for the second checkpoint. Its transaction identifier is lower by 40. Its container object map is different. Object 1000 now maps to physical block 8,800. The volume superblock at that block has the same name but an older modification time. Its file tree does not contain `report.txt`. The examiner records this as an observation. The interpretation is that the volume existed at both checkpoints and that `report.txt` appeared after the older checkpoint. The examiner does not claim to know when a person created it.

This example shows why an examiner must not mix object maps. If the parser used the current container object map with the older volume superblock, it would read the wrong blocks. Each checkpoint forms a closed namespace. Every object resolution must stay inside that namespace.

### Volume Roles in Modern macOS

A modern macOS installation usually places volumes in a volume group. The System volume holds the operating system and is sealed. The Data volume holds user files. Additional volumes may hold backups, virtual machine images, or other data. The volume superblock records a role value. The examiner should read roles before choosing where to look for user evidence.

A sealed system volume is read-only. Its contents are verified by a hash tree. A parser can report the role and the verification state. A failed verification is an observation that needs an explanation. An interrupted system update, a disk error, or a deliberate change can all produce it.

The Data volume is the main source of user artifacts. Its file tree contains home folders, application data, and configuration files. The examiner should record the volume name, identifier, and timestamps. The volume UUID can be compared with system configuration files to link the volume to a known installation.

### Space Sharing in Practice

A container of 500 gigabytes may hold a Data volume that appears to use 300 gigabytes and a System volume that uses 15 gigabytes. The remaining space is shared. There is no fixed partition boundary between them. If the Data volume is assigned a quota of 400 gigabytes, it cannot exceed that value even though the container has more free space. A reserve guarantees a minimum space for a volume.

An examiner should not add reported volume sizes to calculate container capacity. The numbers come from a shared pool. Snapshots and clones also hold blocks. A volume may report less used space than the physical blocks it shares with other volumes. The examiner should use the container space manager values for capacity questions and volume values for configuration questions.

### Common Parsing Errors

The first error is treating an object identifier as a block address. An OID must be resolved through the correct object map. The second error is mixing object maps from different checkpoints. The third error is ignoring volume roles and parsing the sealed system volume when the question concerns user data.

The fourth error is assuming that a volume starts at a partition boundary. Volumes are objects inside a container. They do not have their own partition entries. A tool that looks for a volume signature at a fixed offset will fail.

The fifth error is ignoring encryption state. An encrypted volume may show a valid superblock while its trees remain unreadable. The examiner should record what was visible without keys. A report that says the volume was empty would be wrong if the trees were encrypted.

### Field Reference and Interpretation Limits

The table below lists the values an examiner uses in container and volume analysis. Each value is an observation from the working copy.

| Source | Field | Forensic use | Limit |
|---|---|---|---|
| Container superblock | Magic `NXSB` | Confirms an APFS container | Does not identify a macOS version |
| Container superblock | Block size | Converts block numbers to byte offsets | Wrong value breaks all reads |
| Container superblock | Block count | Checks image completeness | Truncated images disagree |
| Container superblock | Feature flags | Determines parser support | New flags need current tools |
| Container superblock | Container UUID | Links container to configuration | Changes on reformat |
| Container superblock | Next object identifier | Shows allocation history | Not a user event count |
| Checkpoint descriptor | Transaction identifier | Orders container states | Not a wall-clock time |
| Volume superblock | Magic `APSB` | Confirms a volume | Encrypted trees may still be unreadable |
| Volume superblock | Volume name and role | Identifies user data location | Name can be changed |
| Volume superblock | Tree roots | Locates files, extents, snapshots | Must resolve through object map |
| Volume superblock | Format and modification times | Gives volume events | Depends on the clock |

A parser must resolve every object identifier through the correct object map. An object identifier is not a block address. A report should state the checkpoint identifier used for each resolution.

### Worked Example: Two Volumes, One Shared Pool

An examiner parses a container with two volumes. Volume A reports 40 gigabytes used. Volume B reports 20 gigabytes used. The container reports 100 gigabytes total and 40 gigabytes free. The examiner does not add the volume figures to get 60 used and compare with 100. The container free space value is authoritative for physical capacity.

The examiner reads the quota and reserve values. Volume A has a quota of 50 gigabytes and no reserve. Volume B has no quota and a reserve of 10 gigabytes. These are configuration values. They do not change the physical pool. They limit or guarantee what a volume may use.

The examiner then looks for shared blocks. A file in Volume A and a file in Volume B have the same hash. The extent trees point to the same physical blocks. This may be a clone created across volumes or a snapshot reference. The examiner records the shared ranges and does not claim a copy operation without further evidence.

### Identifying the Data Volume

The examiner should read volume roles before choosing a target. A role value may mark a volume as System, Data, or another type. The Data volume holds user files on modern macOS. The System volume is sealed and read-only. An examiner who parses the System volume for user documents will find little.

The volume superblock may also record a volume group identifier. Volumes in the same group share a common installation. The examiner should record the group identifier with each volume. A backup disk may contain volume groups copied from a source system. A UUID match with configuration files supports the link.

### Parsing Error Patterns

A common error is treating a volume as a partition. Volumes are objects inside a container. They do not appear in the GUID Partition Table as separate file systems. A tool that lists partitions will show one APFS container. The examiner must parse inside it.

A second error is reading a volume superblock with the container object map from a different checkpoint. The object map changes under copy-on-write. A volume object identifier may resolve to different blocks in two checkpoints. The examiner should use one checkpoint consistently.

A third error is assuming that a volume name is stable. A rename changes the name in the volume superblock. An older checkpoint may show the previous name. The examiner should report both names with their checkpoint identifiers.

A fourth error is ignoring encryption state. A volume may be listed but not readable. The examiner should report that the volume was visible and that its trees were not parsed without keys.

### Reporting Structure

A container finding should list the container UUID, block size, feature flags, checkpoint identifiers, and volume list. Each volume entry should include name, role, object identifier, timestamps, and the checkpoint used. The report should then state which conclusions are supported. A statement that a volume existed is supported by a volume superblock. A statement that a person created it requires an independent source.

## References

- [Apple File System Guide](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple Inc. Accessed 2026-11-27.
- [libfsapfs](https://github.com/libyal/libfsapfs) — Joachim Metz. Accessed 2026-11-27.
- [APFS file system](https://en.wikipedia.org/wiki/Apple_File_System) — Wikipedia. Accessed 2026-11-27.
- [diskutil manual page](https://manpagez.com/man/8/diskutil/) — Apple Inc. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
