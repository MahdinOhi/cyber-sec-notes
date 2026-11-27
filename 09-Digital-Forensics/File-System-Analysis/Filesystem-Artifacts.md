---
title: Filesystem Artifacts
aliases:
  - File System Artifacts
  - Filesystem Evidence Sources
tags:
  - digital-forensics
  - file-system-analysis
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: intermediate
---

# Filesystem Artifacts

> [!info]+ Key idea
>
> A filesystem artifact is a structure or trace created by file system activity. Artifacts include directory entries, inodes, journals, bitmaps, slack space, and timestamps. They show that operations occurred. They do not identify the person who caused them.

Every file system leaves traces. Some are obvious, such as a file name in a directory. Others are subtle, such as a stale bitmap bit or a fragment in slack space. This note maps the main artifact classes, explains how they are created, and describes how an examiner uses them together.

Related notes include [[Directory-Entries]], [[Inodes]], [[Journaling]], [[Deleted-Files]], [[File-Attributes]], and [[Alternate-Data-Streams]].

---

## 1. Fundamentals

### 1.1 Definition

A filesystem artifact is any structure or residue produced by file system activity. It may be active and in use. It may be stale and no longer referenced. Both kinds are evidence. Active artifacts describe current state. Stale artifacts may reveal past state. Stale artifacts are often more valuable but harder to interpret because their context may be gone.

Artifacts differ from files. A file is a logical object that a user sees. An artifact may be a structure that supports files, such as an inode or a bitmap. It may be residue left after a file changes.

An examiner studies both. Files provide content. Artifacts provide context and history. A case built only on files misses evidence of deleted or renamed objects. A case built only on artifacts lacks content to show relevance.

### 1.2 Purpose of artifacts

Artifacts exist because file systems must track state. They record which blocks are free, where names live, what changed recently, and how to recover after a crash. Those bookkeeping structures become evidence.

An examiner studies artifacts to answer questions that file listings cannot. Which names existed before deletion? Which blocks were reused? Did a journal record a change that metadata no longer shows?

### 1.3 Historical context

Early file systems kept few structures. A directory and an allocation table were enough. Modern systems add journals, checksums, snapshots, and logs. Each addition creates new artifacts and new interpretive challenges.

The growth of artifacts is useful. More traces mean more ways to reconstruct activity. It also means more ways to misread evidence. An examiner must know which structure produced each observation.

A modern file system may write the same event into several structures. A rename can update a directory entry, a metadata record, and a journal. Those are not three events. They are three traces of one operation. An examiner who counts them as separate activity overstates what happened.

This problem is called double counting. Avoiding it requires grouping traces by operation where possible. Timestamps, object identifiers, and journal transaction numbers help with grouping. A report that lists traces should state whether they represent one operation or several.

### 1.4 Terminology

An active artifact is still referenced by the file system.

A stale artifact is no longer referenced but still present.

Residue is leftover bytes from earlier file content that was never fully erased. An orphan is a metadata object with no live name. A stale entry is a structure that still exists but no longer describes a live object.

A structure is a defined format such as an inode or directory entry.

A trace is evidence of an operation.

### 1.5 A simple example

Consider a text file that a user deletes. The directory entry may remain with a deletion marker. The inode may hold a deletion time. The bitmap marks the blocks as free. The data blocks may still hold the text. The journal may record the deletion.

Each item is a separate artifact. Together they support a limited conclusion about the object's earlier presence. A file with this name existed and its data was present at some point. None of them identifies who deleted it.

### 1.6 Why artifacts matter in forensics

Artifacts provide evidence beyond current content. They support timeline reconstruction, deletion analysis, and cross-source correlation. They also reveal limitations. A bitmap that says a block is free does not prove the block is empty.

### 1.7 Categories of artifacts

Artifacts fall into several groups. Grouping helps an examiner apply the right rules and state the right limits.

Allocation artifacts record which space is in use. Examples include bitmaps, file allocation tables, and free-space B-trees.

Naming artifacts record names and paths. Examples include directory entries and index records.

Metadata artifacts describe objects. Examples include inodes and master file table records.

Change artifacts record recent operations. Examples include journals and change logs.

Residue artifacts are leftover bytes. Examples include slack space and unallocated space.

---

## 2. Technical Internals

### 2.1 Allocation artifacts

Allocation structures track free and used space. FAT uses a table of cluster entries. NTFS uses the `$Bitmap` file. ext families use block and inode bitmaps. XFS and Btrfs use B-trees.

These structures are updated when files are created and deleted. A bit may be cleared when a file is removed even though the data remains. An examiner compares allocation state with actual bytes before drawing conclusions.

### 2.2 Naming artifacts

Directory entries map names to object identifiers. FAT directory entries are 32 bytes and store times and size. ext directory entries are variable length. NTFS uses B-tree index records.

Deleted names often survive. FAT marks the first byte. ext may clear parts of the entry. NTFS index records may keep slack entries. Recovery of names depends on which bytes survived.

### 2.3 Metadata artifacts

Inodes and master file table records hold size, times, ownership, permissions, and pointers. They may persist after a name is gone. A record may be reused for a new object, overwriting the old values.

A link count records how many names point to the object. A count mismatch can reveal deleted names. See [[Hard-Links]].

### 2.4 Change artifacts

Journals record intended metadata changes. Change logs record operations for applications. On NTFS the `$LogFile` and USN journal are separate. On ext families the journal uses JBD2.

Journals wrap. Older records disappear. An examiner acquires the image quickly when journal evidence matters.

### 2.5 Residue artifacts

Slack space is the unused tail of a final block or cluster. Unallocated space is space marked free. Both can hold old content until reused.

On solid-state drives, TRIM and garbage collection reduce residue. The examiner records the media type as a limitation.

### 2.6 Structure lifecycle

The diagram shows the life of a typical artifact.

```mermaid
flowchart TD
  A["File created"] --> B["Metadata and directory entry written"]
  B --> C["Allocation structures updated"]
  C --> D["File modified and journal records change"]
  D --> E["File deleted"]
  E --> F["Name marked or entry removed"]
  F --> G["Allocation marked free"]
  G --> H["Residue remains until reused"]
  H --> I["Examiner parses image and records artifacts"]
```

The diagram shows that artifacts are created at different times. An examiner uses their order cautiously because clocks and update behavior vary.

### 2.7 Comparison table

The table below summarizes the main artifact classes.

| Class | Examples | Created by | Survives deletion | Main value |
|---|---|---|---|---|
| Allocation | Bitmaps, FAT chains | File system | Often briefly | Shows space state |
| Naming | Directory entries, index records | File system | Often | Recovers names |
| Metadata | Inodes, file records | File system | Until reuse | Recovers size and times |
| Change | Journals, USN | File system | Briefly | Records operations |
| Residue | Slack, unallocated | Data writes | Until reuse | Recovers content |

The table shows why no single class is enough. Reliable findings come from agreement between classes.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the artifact class, its exact location, and its raw values. Example: a directory entry at this offset carries a deletion marker and this name.

The examiner records the tool and the interpretation rules used. Another examiner can repeat the observation. Exact locations matter because artifacts are small and easily overwritten.

### 3.2 Interpretation

Interpretation connects artifacts to operations. A deletion marker plus a stale bitmap bit suggests a deletion. A journal record plus a reused inode suggests a sequence of changes.

Interpretation must not claim who caused the operations. Artifacts are produced by file system code.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This artifact exists at this location with these values.
- Two artifacts agree about an object.
- A name is no longer active.
- A data range matches a known format and hash.

Unsupported conclusions include the following.

- A named person caused the change.
- The change happened at the exact recorded time.
- The change was intentional or malicious.

### 3.4 Artifact creation mechanisms

Artifacts are created by routine file system operations. Creation writes a name, metadata, and allocation state. Modification updates metadata and data. Deletion changes names and allocation state. Journaling records these changes before or after they are applied.

Understanding the mechanism prevents errors. A free bit does not mean empty bytes. A timestamp does not mean a human event.

### 3.5 Reliability and limitations

Reliability depends on preservation, tool support, and elapsed time. Artifacts are overwritten by normal use. A busy system churns through them quickly. A system under heavy write load may overwrite deleted entries within minutes. An examiner records the acquisition time because it bounds what could still be present.

File system type matters. Copy-on-write systems keep older versions in snapshots. Journaling systems add change records. FAT has little redundancy. The examiner states which sources were available. A statement that no artifact of a certain class was found is accurate. A statement that no operation occurred is not supported by that absence.

Media type also matters. On solid-state drives, TRIM and wear leveling can remove residue quickly. On spinning disks, old bytes may persist longer. The examiner records the media type as part of the limitation.

### 3.6 Alternative explanations

An artifact pattern has alternatives. A deletion marker may come from a user action, an application cleanup, or an operating system service. A stale name may come from a rename. A fragment in slack space may come from an earlier version of a live file.

### 3.7 Correlation

Artifacts become stronger when correlated. A recovered name can be compared with a journal record. A timestamp can be compared with a log. A data hash can be compared with a known file set. Use path text for other domains such as `08-Log-Analysis/`.

### 3.8 Common mistakes

The first mistake is treating one artifact as proof. The second is ignoring alternative explanations. The third is assuming free space is empty. The fourth is over-reading timestamps. The fifth is claiming that artifacts identify a person.

### 3.9 Worked scenario

An examiner finds a stale directory entry with a deletion marker. The inode exists with a deletion time and intact block pointers. The bitmap marks those blocks as free. The data blocks still contain a document. The journal holds a change record naming the file.

The observations are recorded separately. Interpretation suggests that the file was present and later unlinked. The journal may show when the change was recorded.

Alternatives include user deletion, application cleanup, and a rename that recreated the name elsewhere. The examiner does not conclude that a person acted at the recorded time.

---

## 4. Practical Implementation

### 4.1 Listing artifacts with The Sleuth Kit

```bash
# List active and deleted directory entries with metadata addresses
fls -r -d -o 2048 evidence.dd
```

Purpose: enumerate deleted entries in an image. Installation: The Sleuth Kit. Syntax: `fls -r -d -o OFFSET IMAGE`. `-d` shows deleted entries. Privileges: none for image input. Expected output: lines with type character, address, and name. Interpretation: a deleted entry is a lead. Limitation: entries may be overwritten.

### 4.2 Displaying metadata

```bash
# Show metadata for a given address
istat -o 2048 evidence.dd 42
```

Purpose: read inode or record details. Installation: The Sleuth Kit. Syntax: `istat -o OFFSET IMAGE ADDRESS`. Privileges: none. Expected output: times, size, ownership, and block pointers. Interpretation: values are recorded by the file system. Limitation: a reused record shows the new object.

### 4.3 Python: directory inventory

This script builds an inventory of files with size, times, and hashes.

```python
#!/usr/bin/env python3
"""Inventory files in a working directory with size, times, and hash."""
import csv
import hashlib
from pathlib import Path

SOURCE = Path("working/recovered")
OUTPUT = Path("reports/artifact-inventory.csv")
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
        if not path.is_file():
            continue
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

Objective: create a repeatable inventory. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 artifact_inventory.py`. Expected output: a count and a CSV file. Interpretation: times describe the working copy unless preserved. Error handling: an empty source raises an index error. Limitation: no deleted artifacts are included. Code validation: NOT_TESTED.

### 4.4 Python: duplicate detection

Duplicate content can link artifacts across directories.

```python
#!/usr/bin/env python3
"""Group inventory files by SHA-256."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/recovered")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    groups = defaultdict(list)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            groups[sha256_file(path)].append(str(path))
    for digest, paths in groups.items():
        if len(paths) > 1:
            print(digest, len(paths))

if __name__ == "__main__":
    main()
```

Objective: find identical content. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 artifact_duplicates.py`. Expected output: hash and count lines. Interpretation: identical bytes do not prove common origin. Code validation: NOT_TESTED.

### 4.5 Validation

Validate artifact findings by parsing raw structures with a second tool. Record tool versions and image hashes. State which artifact classes were available.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline parses artifacts from many images, normalizes values, and indexes them for query. Each artifact carries its source and offset. Analysts filter by class, time, or file system type.

### 5.2 Cross-source correlation

Artifacts combine with logs, memory, and network evidence. A journal record can be compared with a process artifact. A recovered name can be compared with a web artifact. Use path text for other domains.

### 5.3 Copy-on-write systems

Btrfs and APFS preserve older metadata in snapshots and checkpoints. An artifact removed from the live view may remain in an older version. This changes recovery strategy. See [[Btrfs]] and [[APFS]].

### 5.4 Anti-forensic indicators

Indicators include cleared journals, uniform timestamps, many deleted entries with intact data, and bitmap states that disagree with content. These are observations. They do not identify who acted.

### 5.5 Research and validation

File systems evolve. Artifact formats change. A parser must be validated against known samples. Validation results belong in the case record.

### 5.6 Additional limitations

Artifacts are structural traces. They show that operations occurred. They do not show who caused them or why. A report must keep structure separate from interpretation and assumption.

### 5.7 Reporting

A report states the artifact class, location, raw values, tool and version, validation, and alternatives. It separates observation from interpretation. It never claims that an artifact proves a person's intent.

The method section names the acquisition method, the image hash, the file system type, and the tools used to parse each artifact class. It states whether analysis happened on a working copy. Without this context, a reader cannot judge the reliability of a finding.

### 5.10 Artifact classes by file system

Different file systems emphasize different artifacts. The table below gives a broad comparison.

| File system | Naming structure | Allocation structure | Change structure | Notable artifact |
|---|---|---|---|---|
| FAT | 32-byte directory entry | FAT chain | None | Deletion marker byte |
| NTFS | B-tree index entries | `$Bitmap` | `$LogFile`, USN journal | File name attributes |
| ext4 | Directory entries | Block bitmaps | JBD2 journal | Inode extra fields |
| XFS | B-tree directories | Free-space B-trees | Metadata journal | Allocation group headers |
| Btrfs | B-tree items | Extent tree | Copy-on-write roots | Snapshots |
| APFS | B-tree nodes | Space manager | Checkpoints | Object map |

The table is a map, not a complete reference. Each family has its own dedicated note in this module.

### 5.11 Practical workflow

An examiner often follows a sequence when studying artifacts.

1. Identify the file system and record boot or superblock values.
2. List active and deleted names.
3. Inspect metadata for orphaned or deleted objects.
4. Compare allocation state with actual content.
5. Examine journals and change logs if present.
6. Search residue for relevant content.
7. Hash every object of interest.
8. Correlate with other domains.
9. Write findings with alternatives and limits.

Each step produces a record. The record supports review and repetition.

### 5.12 Common errors in artifact interpretation

A frequent error is treating the most recent artifact as the most important. Old artifacts can be more relevant to a case. A stale name may identify a file that no longer exists.

Another error is assuming that all artifact classes are present. FAT has no journal. An image may omit a volume. A busy system may have overwritten old records. The examiner states which classes were examined.

A third error is confusing the time an artifact was written with the time a person acted. A journal record time is a system value. It does not identify a human event time.

---

### 2.8 Boot and superblock artifacts

The boot sector or superblock defines the file system. It records block size, cluster size, structure locations, and a signature. Damage to this area can make an intact volume unreadable.

An examiner records the boot sector values early. They determine how every other artifact is interpreted. A wrong block size shifts every offset. Backup superblocks can restore a damaged primary structure.

This artifact is also evidence of format. A signature at a known offset identifies the file system family. See [[File-Signatures]] for identification methods.

### 2.9 Bitmap artifacts

Allocation bitmaps record the state of blocks, clusters, or inodes. A bit of one usually means in use. A bit of zero usually means free.

The bitmap is updated at delete time. When a file is deleted, its blocks are marked free even though the bytes remain. This mismatch is a useful artifact. It tells the examiner where to look for residue.

Bitmaps can also be stale. A crash may leave bits inconsistent with actual use. File systems repair them at mount time. An examiner parsing a raw image sees the state at acquisition, which may differ from the last clean state.

### 2.10 Journal artifacts

A journal records metadata transactions. Some file systems write intent before applying changes. Others write the change after. The exact behavior affects what the journal contains.

The journal is finite. It wraps when full. On a busy volume, records may survive only minutes. Journal evidence is time-sensitive. Acquisition should happen before extensive analysis.

### 3.10 Artifact agreement

A strong finding usually rests on several artifact classes.

- A directory entry provides a name.
- An inode or record provides size and times.
- A bitmap shows allocation state.
- A journal may record the operation.
- Data blocks provide content.

When all five agree, the finding is strong. When they disagree, the examiner investigates. A name with no metadata may be a stale entry. Metadata with no name may be an orphan. Data with no metadata may be carved content.

### 3.11 Worked scenario with alternatives

Consider a stale directory entry, an inode with a deletion time, a bitmap that marks blocks free, and data that still contains a document. The journal has no matching record.

The examiner records each observation separately. Interpretation suggests that a file existed and was unlinked. The absence of a journal record limits the conclusion about when the change was recorded.

Alternatives include routine cleanup, application behavior, and a rename that left a stale entry. The examiner does not conclude that a person deleted the file at a particular time.

### 3.12 Preservation requirements

Artifacts are fragile. Mounting evidence read-write can change allocation structures and journals. Acquisition must use write protection. Analysis must happen on a verified working copy.

The chain-of-custody record includes the image hash and tool versions. A matching hash supports integrity. It does not establish authenticity. See `02-Chain-of-Custody/` for the full rules.

### 4.6 Python: classifying artifact findings

This script reads a prepared list of artifact observations and groups them by class.

```python
#!/usr/bin/env python3
"""Group artifact observations by class from a prepared text file."""
from collections import defaultdict
from pathlib import Path

LISTING = Path("reports/artifact-notes.txt")

def main():
    groups = defaultdict(list)
    for line in LISTING.read_text(encoding="utf-8", errors="replace").splitlines():
        if "|" not in line:
            continue
        kind, detail = line.split("|", 1)
        groups[kind.strip()].append(detail.strip())
    for kind, details in sorted(groups.items()):
        print(kind, len(details))
        for detail in details:
            print("  ", detail)

if __name__ == "__main__":
    main()
```

Objective: organize findings by artifact class. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 group_artifacts.py`. Expected output: class names with detail lines. Interpretation: grouping helps check agreement across classes. Code validation: NOT_TESTED.

### 4.7 Validation checklist

Before reporting an artifact finding, an examiner checks the following.

- Is the exact location recorded?
- Are raw values preserved?
- Is the tool and version recorded?
- Did a second tool confirm the structure?
- Are alternative explanations listed?
- Is the claim limited to what the artifact supports?

### 5.8 Additional investigative value

Artifacts help answer questions that cannot be answered from live files. They reveal deleted names, old versions, and attempted cleanup. They also show limits. A journal that wrapped cannot show older events. A bitmap that was repaired cannot show the earlier inconsistency. A name that was overwritten cannot be recovered from that entry. Each limit belongs in the report beside the finding it affects.

A good report states both what the artifacts reveal and what they cannot. This balance is the hallmark of forensic work.

The remaining notes in this module examine individual file system families. Each family implements the artifact classes described here in its own way. Understanding the general classes first makes the family-specific details easier to follow.

### 5.9 Limits of structural evidence

Artifacts are produced by code. They show what code did. They do not show the reasoning or identity of a person. Even a pattern that looks deliberate has alternatives. Software bugs, updates, and maintenance produce unusual patterns.

The examiner records the structure and stops short of claims about people. Correlation with other sources can support a stronger statement, but the artifact itself remains structural.

---

## Summary

Filesystem artifacts are structures and residues created by file system activity. They include allocation structures, names, metadata, journals, and leftover bytes. Each class has different survival and reliability. Agreement between classes strengthens findings. Artifacts show operations, not people. Record location, values, tools, and alternatives. Observations, interpretations, and assumptions stay separate in every finding and in every report.

---

## References

- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ext4 Documentation](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — The Linux Kernel Organization. Accessed 2026-11-27.
- [NTFS Documentation](https://www.kernel.org/doc/html/latest/filesystems/ntfs.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
