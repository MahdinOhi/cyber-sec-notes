---
title: APFS
aliases:
  - Apple File System
  - APFS Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - macos
  - apfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# APFS

> [!info]+ Key idea
>
> APFS is an object-based, copy-on-write file system with checkpoints instead of a journal. A container holds several volumes that share space. Snapshots and clones preserve older versions. APFS timestamps use nanoseconds since 1970 and do not prove when a person acted.

The Apple File System appeared in 2017 and is now the default on macOS, iOS, and other modern Apple platforms. It differs sharply from HFS Plus. An examiner who understands containers, objects, checkpoints, and snapshots can recover evidence that a live view hides. This note gives the architecture and the forensic consequences. Deeper details appear in [[APFS-Containers-and-Volumes]], [[APFS-Checkpoints]], and [[APFS-Copy-on-Write-and-Snapshots]].

Related notes include [[HFS-Plus]] and [[Filesystem-Recovery]].

---

## 1. Fundamentals

### 1.1 Definition

APFS is a 64-bit file system built from objects identified by numbers. A container holds the physical space. Several volumes live inside the container and share that space.

Updates use copy-on-write. New objects are written, and a new checkpoint makes them current. There is no traditional journal.

### 1.2 Purpose

APFS was designed for flash storage, encryption, snapshots, and space sharing. It supports clones and fast directory operations.

For forensics, snapshots and checkpoints are the most valuable features. They can preserve versions that are no longer visible.

### 1.3 Historical context

Apple introduced APFS in 2017 with macOS High Sierra and iOS 10.3. It replaced HFS Plus over several releases.

An examiner records the APFS version because features changed across releases. Tool support also varies by version. A parser validated on one version may miss structures in another. Validation results belong in the case record.

### 1.4 Terminology

A container is the shared physical storage area.

A volume is a file system tree inside a container.

An object identifier (oid) names an object.

A transaction identifier (xid) names a point in time.

A checkpoint is a consistent set of objects at one transaction.

A snapshot is a named, read-only view of a volume at a point in time.

A clone is a file that shares data blocks with another file.

### 1.5 A simple example

Consider a document edited on APFS. The edit writes new blocks. A new checkpoint records the changed metadata. The old blocks may remain.

If a snapshot was taken before the edit, the old version is still reachable through the snapshot. An examiner can extract it directly.

### 1.6 Why APFS matters in forensics

APFS is the default on modern Apple devices. Evidence from these systems appears in many cases. Snapshots, clones, and encryption shape what can be recovered.

### 1.7 Container and volume model

A container begins with a header and checkpoint descriptors. Volumes are objects inside it. Each volume has its own root tree, encryption settings, and snapshots.

Files in different volumes share the same physical space. A free block in one volume may be used by another. An examiner works at the container level first. Volume-level analysis follows that step.

### 1.8 Identifying APFS in an image

Identification starts with the container superblock magic value. A second copy at a fixed offset helps confirm the result.

An examiner verifies block size and container size before parsing objects. A wrong block size shifts every read and produces invalid results.

### 1.9 Fusion and space sharing

APFS can span multiple physical devices, including a fusion configuration with flash and spinning storage. The container presents one logical space.

An examiner images all member devices. A single device may hold only part of the object set and no complete volume.

### 2.21 Checkpoint selection

When two checkpoints are valid, the examiner uses transaction identifiers to order them. The newer one is current. The older one may preserve recent changes.

An examiner records which checkpoint produced each finding. A report that mixes checkpoints without labeling them is hard to review. Labeling is part of the method record.

### 2.22 Deleted object recovery

Copy-on-write leaves old objects until space is reclaimed. An examiner reads older checkpoints to find objects that are no longer current.

A recovered object has an identifier and transaction. Those values are recorded with the content hash and the checkpoint source.

### 3.14 Timeline considerations

APFS timestamps use nanoseconds since 1970. An examiner converts to UTC and records the rule.

Clock drift on a device can shift values. Correlation with other sources needs a tolerance. See [[Timeline-Reconstruction]].

### 3.15 Clone interpretation

A clone has its own metadata but shares data blocks with its source. Two paths may show identical content with different timestamps.

The examiner reports the sharing relationship. A statement about which file was created first requires additional evidence. Timestamps alone are not enough.

### 5.10 Acquisition planning

An APFS container may be encrypted. An examiner records lock state and key availability at acquisition. Both affect what the image can reveal.

A live image may expose decrypted structures that a dead image cannot. The method and its limits belong in the report.

### 5.11 Limits of state evidence

APFS shows states at transactions. It does not show people. A snapshot shows an earlier state, not who caused the change.

The examiner reports states and alternatives. Correlation with logs is needed for statements about people. A state is not an action by a person.

---

---

## 2. Technical Internals

### 2.1 Container superblock

The container superblock appears at the start of the container. A copy also appears at a fixed offset, often 32 mebibytes from the start.

It records the block size, container size, object identifiers for key structures, and the current transaction number.

An examiner compares the two copies. A disagreement may indicate damage or an incomplete update. The copy with the higher valid transaction usually reflects the newer state.

### 2.2 Objects and transaction identifiers

Every object has an object identifier and a transaction identifier. The pair identifies one version of that object.

Copy-on-write means an update creates a new version rather than overwriting the old one. Older versions may remain until space is reclaimed.

An examiner reads objects by identifier and transaction. This is different from reading inodes by number. Both values belong in the notes.

### 2.3 Object map

The object map maps a logical object identifier to a physical location. It changes as objects move or are rewritten.

An examiner resolves the map before reading an object. A stale map points to an older version. The map must match the checkpoint being analyzed.

### 2.4 Checkpoints

A checkpoint records the state of the container at one transaction. It includes a descriptor and a mapping of objects.

There is no journal. The file system writes new objects and then publishes a new checkpoint. Crash recovery selects the last valid checkpoint in the container.

An examiner can inspect older checkpoints to find prior states.

### 2.5 Volume superblock

Each volume has a superblock object. It records the volume name, features, encryption state, and root tree identifier. These fields decide which structures can be parsed.

An examiner enumerates volumes before parsing files. A file path is meaningful only inside a volume. The same path in two volumes may refer to different objects with different content.

### 2.6 File system tree

Files and directories live in a B-tree. Directory entries map names to file identifiers. File records hold metadata and extents.

An examiner parses the tree to enumerate objects. Deleted entries may remain in tree nodes. A residual entry is a lead that needs confirmation.

### 2.7 Snapshots

A snapshot records the state of a volume at a transaction. It preserves files and metadata as they were.

An examiner lists snapshots early. A file changed or deleted after a snapshot may still exist in that snapshot. Snapshot discovery often changes the scope of an examination significantly.

### 2.8 Clones

A clone is a file that shares extents with another file at creation. Later changes are copy-on-write.

Two files with different names and timestamps may share content. An examiner detects this through extent analysis and hashing across volumes and snapshots.

### 2.9 Encryption

APFS supports single-key encryption and per-file keys. Encrypted metadata may hide names and content.

An examiner records encryption state as a limitation. Keys may be needed before analysis. A locked device may yield only container-level structure.

### 2.10 Timestamps

APFS stores nanoseconds since 1970-01-01. This is the Unix epoch with nanosecond precision.

The values are recorded by system clocks. Clock drift and timezone display affect interpretation. They do not prove when a person acted. The field name and conversion rule belong in every report.

### 2.11 Comparison table

The table below compares APFS with HFS Plus.

| Property | HFS Plus | APFS |
|---|---|---|
| Structure | B-tree files | Objects and B-trees |
| Update model | In-place with journal | Copy-on-write with checkpoints |
| Volumes | One per volume | Many volumes per container |
| Snapshots | No | Native snapshots |
| Timestamps | 1904 epoch | 1970 epoch, nanoseconds |
| Encryption | Separate FileVault | Integrated |

### 2.12 Analysis sequence

The diagram shows the parsing order.

```mermaid
flowchart TD
  A["Read container superblock"] --> B["Read checkpoint descriptors"]
  B --> C["Resolve object map"]
  C --> D["Enumerate volumes"]
  D --> E["List snapshots"]
  E --> F["Parse file system trees"]
  F --> G["Extract current and snapshot versions"]
  G --> H["Hash and report with limits"]
```

The diagram starts with the container. A wrong checkpoint can hide recent changes.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the container identifier, object identifier, transaction identifier, volume, snapshot, raw fields, and hash. Tool and version belong in the record.

### 3.2 Interpretation

Interpretation reconstructs versions and relationships. A file in a snapshot may be older. Shared extents may indicate a clone.

Interpretation must not claim who caused changes. APFS records operations performed by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This volume contains this file at this transaction.
- This snapshot preserves this version.
- These files share content hashes.
- These timestamps are recorded.

Unsupported conclusions include the following.

- A named person created or edited the file.
- The recorded time is the exact time of a human action.
- A clone was created to hide content.

### 3.4 Artifact creation

Creating a file writes objects and a new checkpoint. Editing writes new blocks. Snapshots add a new root reference. Clones share extents.

These operations are routine. They do not identify a person.

### 3.5 Reliability and limitations

Reliability depends on tool support, encryption state, and intact checkpoints. A parser that ignores snapshots misses versions that matter to the case.

Encryption can block analysis. Snapshot and clone interpretation needs care. Timestamps are recorded values.

### 3.6 Alternative explanations

Shared content has alternatives. It may come from a clone, a copy, or independent creation. An older version may come from a snapshot or from free space.

### 3.7 Correlation

APFS findings combine with macOS logs and application artifacts. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is ignoring snapshots. The second is treating a clone as proof of copying by a person. The third is assuming timestamps are human event times. The fourth is parsing only the current checkpoint.

### 3.9 Worked scenario

An examiner finds a document in the current volume view. A snapshot from an earlier transaction holds a different version of the same path.

The examiner records volume and snapshot identifiers, transaction numbers, timestamps, and hashes. Both versions are extracted.

Interpretation is limited. Two versions exist. Possible explanations include an edit, a synchronization client, and an application that recreated the file. The examiner does not say who edited it.

---

## 4. Practical Implementation

### 4.1 Listing snapshots

```bash
# List APFS snapshots on a mounted working copy
diskutil apfs listSnapshots /Volumes/Data
```

Purpose: enumerate snapshots. Installation: built into macOS. Syntax: `diskutil apfs listSnapshots MOUNTPOINT`. Privileges: usually none for listing. Expected output: snapshot names and identifiers. Interpretation: each snapshot may hold older versions. Limitation: use a working copy for any operation that mounts.

### 4.2 Python: reading the container header

```python
#!/usr/bin/env python3
"""Read selected APFS container superblock fields."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")

def main():
    with IMAGE.open("rb") as handle:
        sb = handle.read(256)
    magic = sb[:4].decode("ascii", errors="replace")
    xid = struct.unpack_from("<Q", sb, 8)[0]
    block_size = struct.unpack_from("<I", sb, 32)[0]
    print(f"magic={magic}")
    print(f"xid={xid} block_size={block_size}")

if __name__ == "__main__":
    main()
```

Objective: inspect the container header. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 apfs_header.py`. Expected output: labeled values. Interpretation: field offsets depend on the format version. Code validation: NOT_TESTED.

### 4.3 Python: decoding nanosecond timestamps

```python
#!/usr/bin/env python3
"""Convert an APFS nanosecond timestamp to UTC."""
import datetime as dt

EPOCH = dt.datetime(1970, 1, 1, tzinfo=dt.timezone.utc)

def decode(nanoseconds):
    return EPOCH + dt.timedelta(microseconds=nanoseconds // 1000)

def main():
    sample = 1_700_000_000_000_000_000
    print(decode(sample).isoformat(timespec="microseconds"))

if __name__ == "__main__":
    main()
```

Objective: convert a recorded APFS time. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 apfs_time.py`. Expected output: an ISO string shown as illustrative. Interpretation: the result is a recorded value, not proof of a human event. Code validation: NOT_TESTED.

### 4.4 Python: grouping snapshot versions

```python
#!/usr/bin/env python3
"""Find name matches with different hashes across snapshot folders."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/snapshots")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    by_name = defaultdict(list)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            by_name[path.name].append((str(path), sha256_file(path)))
    for name, entries in by_name.items():
        if len({value for _, value in entries}) > 1:
            print(name, len(entries))

if __name__ == "__main__":
    main()
```

Objective: find version differences across snapshots. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 apfs_versions.py`. Expected output: names and counts. Interpretation: different hashes mean different bytes. Code validation: NOT_TESTED.

### 4.5 Validation

Validate findings with a second parser. Record tool versions and image hashes. Confirm that snapshots were enumerated.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline reads containers, volumes, and snapshots across images. It hashes files and groups versions. Each object carries its transaction identifier.

### 5.2 Cross-source correlation

APFS findings combine with macOS unified logs and application artifacts. Use path text for other domains.

### 5.3 Encrypted evidence

Encrypted volumes may hide metadata. An examiner records encryption state and key availability. A locked device may yield little.

### 5.4 Anti-forensic indicators

Indicators include removed snapshots, many clones, and checkpoint gaps. These are observations. They do not identify who acted.

### 5.5 Research and validation

APFS evolves. A parser must be validated against known samples. Validation belongs in the case record.

### 5.6 Additional limitations

APFS records states and operations, not people. Timestamps are recorded values. State these limits clearly.

### 5.7 Reporting

A report states container and volume identifiers, transaction identifiers, snapshot names, timestamps, hashes, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

The method section records the acquisition method, image hash, APFS version, parser version, and whether keys were available. It states which checkpoints and snapshots were examined. This context supports review.

### 5.12 Practical workflow

An examiner often follows a sequence on APFS evidence.

1. Read the container superblock and confirm the magic value.
2. Compare the primary and secondary headers.
3. Enumerate checkpoints and choose the current one.
4. Resolve the object map for each checkpoint of interest.
5. Enumerate volumes and record their roles.
6. List snapshots and note their identifiers.
7. Parse file and directory trees.
8. Extract current and earlier versions and hash them.
9. Correlate with logs and write findings with alternatives.

Each step produces a record that another examiner can repeat.

### 5.13 Snapshot interpretation limits

A snapshot shows a state at one transaction. It does not show why that state existed. A file in a snapshot may be an older version, or it may be a file that was later deleted.

An examiner reports the state and lists alternatives. A claim about a person requires more evidence.

### 5.14 Container-level artifacts

The container itself holds artifacts beyond volumes. Checkpoint descriptors, space manager structures, and object maps all record state.

An examiner who only parses files misses these artifacts. A report should state which container structures were examined.

### 5.15 Volume roles in practice

A system volume may hold operating system files. A data volume holds user content. A preboot volume holds files needed before the system starts.

An examiner identifies roles before drawing conclusions. A file in a system volume may be routine even if its name looks unusual.

### 2.13 Checkpoint descriptor area

The container begins with a checkpoint descriptor area. It holds a series of descriptor blocks. Each descriptor names the objects that form one consistent state.

An examiner reads the descriptor area to find valid checkpoints. Two descriptors may be valid at the same time. The newer transaction identifies the current state. The older one may still be useful.

An older descriptor can expose a recent prior state. That state may contain files deleted after the newer checkpoint.

### 2.14 Space manager

The space manager tracks free and used blocks in the container. It uses a structure that differs from simple bitmaps.

An examiner reads the space manager to know which blocks are in use. A free block may still hold old content. Copy-on-write increases this possibility because old versions are freed gradually.

### 2.15 Object map details

The object map is itself an object. It maps logical identifiers to physical locations at a transaction.

An examiner resolves the map for the checkpoint of interest. Using the map from another checkpoint can point to the wrong version.

### 2.16 Volume roles

A container may hold a system volume, a data volume, a preboot volume, a recovery volume, and others. Each role affects what artifacts are present.

An examiner records volume roles. User data usually lives on the data volume. System artifacts live on the system volume. A finding should name its volume.

### 2.17 File records and extents

File records hold timestamps, size, and extent lists. Extents map logical file ranges to physical blocks.

A small file may store data inline. A large file uses one or more extents. An examiner checks both cases.

### 2.18 Directory entries

Directory entries map names to file identifiers. They are stored in the file system B-tree.

A deleted entry may remain in a node. An examiner searches nodes for names that no longer appear in the live view.

### 2.19 Snapshot naming

Snapshots have identifiers and may have names. A name may be chosen by a backup tool or by the operating system.

An examiner records both the identifier and the name. The name does not prove who created the snapshot or why it exists.

### 2.20 Clone detection

A clone shares extents with its source at creation. Later changes use copy-on-write.

An examiner compares extent lists and hashes. Shared extents support a clone relationship. A matching hash alone is not enough. Two independent files can have identical bytes.

### 3.10 Reliability of snapshot evidence

Snapshot evidence is strong when the snapshot is intact. It preserves names, metadata, and content from an earlier transaction.

Reliability falls when encryption blocks parsing or when the snapshot was deleted. An examiner states which snapshots were available.

### 3.11 Worked scenario with alternatives

Consider a case where a spreadsheet changed. The current version contains one set of values. A snapshot from an earlier transaction contains a different set.

The examiner records container and volume identifiers, snapshot identifiers, transaction numbers, timestamps, and hashes. Both versions are extracted into separate working folders.

Interpretation is limited. Two versions exist. Possible explanations include a user edit, a synchronization client, and an application that rewrote the file.

The examiner does not say who changed the file. Correlation with logs is required.

### 3.12 Deleted snapshots

A deleted snapshot may still be referenced by an older checkpoint. An examiner examines checkpoints before concluding that no snapshot exists.

A recovered snapshot is evidence of an earlier state. It does not show who created or removed it.

### 3.16 Encryption states

APFS supports several encryption states. A volume may be unencrypted, locked, or unlocked at acquisition. Each state changes what an examiner can see.

A locked volume may expose structure but not names or content. An unlocked volume may expose full metadata. The examiner records the state at acquisition and any change during the examination itself.

### 3.17 Space reclamation

Copy-on-write frees old blocks, but reclamation may lag. An older object may remain readable even when no checkpoint references it.

An examiner searches free space for object structures. A recovered object without a checkpoint reference is weaker evidence than one in a snapshot. It is still worth hashing and reporting.

### 4.7 Python: hashing extracted versions

```python
#!/usr/bin/env python3
"""Hash files from two APFS versions for comparison."""
import hashlib
from pathlib import Path

CURRENT = Path("working/current")
OLDER = Path("working/older")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    current = {p.name: sha256_file(p) for p in CURRENT.iterdir() if p.is_file()}
    older = {p.name: sha256_file(p) for p in OLDER.iterdir() if p.is_file()}
    for name in sorted(set(current) & set(older)):
        if current[name] != older[name]:
            print(name, "changed")

if __name__ == "__main__":
    main()
```

Objective: find files whose content differs across versions. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 apfs_compare.py`. Expected output: names marked changed. Interpretation: a change in bytes does not identify an actor. Code validation: NOT_TESTED.

### 3.13 Encrypted metadata

Some APFS configurations encrypt file names and metadata. An examiner may see volume structure without readable names.

An examiner records encryption state. A locked device may yield only container-level information. That limitation belongs in the report.

### 4.6 Python: inventory across volume folders

```python
#!/usr/bin/env python3
"""Inventory extracted APFS volume files with times and hashes."""
import csv
import hashlib
from pathlib import Path

SOURCE = Path("working/volumes")
OUTPUT = Path("reports/apfs-inventory.csv")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    rows = []
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            stat = path.stat()
            rows.append({
                "path": str(path.relative_to(SOURCE)),
                "size": stat.st_size,
                "mtime": int(stat.st_mtime),
                "sha256": sha256_file(path),
            })
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0]))
        writer.writeheader()
        writer.writerows(rows)
    print(f"Wrote {len(rows)} rows")

if __name__ == "__main__":
    main()
```

Objective: build a repeatable inventory across volumes. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 apfs_inventory.py`. Expected output: a count and a CSV file. Interpretation: times describe extracted copies. Code validation: NOT_TESTED.

### 5.8 Common errors

A frequent error is parsing only the current checkpoint. Another is ignoring snapshots. A third is treating a clone as proof of copying by a person. A fourth is assuming timestamps are human event times.

### 5.9 Reporting detail

A report states container and volume identifiers, transaction identifiers, snapshot names, timestamps with conversion notes, hashes, tools, and alternatives. It states that snapshots show states, not people.

---

## Summary

APFS uses objects, copy-on-write, and checkpoints instead of a journal. A container holds volumes that share space. Snapshots preserve older versions and clones share content. Parse the container, then volumes and snapshots. State limits on timestamps, encryption, and intent. Each finding names its checkpoint, volume, and snapshot source explicitly in the report.

---

## References

- [Apple File System Reference](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/) — Apple. Accessed 2026-11-27.
- [APFS Documentation](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
