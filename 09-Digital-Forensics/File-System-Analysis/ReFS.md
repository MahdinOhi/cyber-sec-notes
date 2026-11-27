---
title: ReFS
aliases:
  - Resilient File System
  - ReFS Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - refs
  - windows
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# ReFS

> [!info]+ Key idea
>
> ReFS is a Microsoft file system built for resilience. It uses B-trees and checksums and repairs metadata online. It does not have the master file table of NTFS. An examiner must not assume that NTFS artifacts exist on a ReFS volume.

The Resilient File System appeared in Windows Server 2012. It was designed for large storage pools and automatic repair. ReFS is less common than NTFS but appears on servers, storage pools, and some modern Windows configurations. An examiner who recognizes it early avoids applying the wrong analysis methods. This note explains its architecture and the forensic consequences.

Related notes include [[NTFS]], [[Journaling]], and [[File-Timestamps]].

---

## 1. Fundamentals

### 1.1 Definition

ReFS is a file system that stores metadata in B-tree structures and protects it with checksums. It validates metadata during reads and repairs damage without taking the volume offline.

The design differs fundamentally from NTFS. There is no master file table. Objects are identified differently. Version awareness is essential because features changed across releases.

### 1.2 Purpose

ReFS was created for resilience and scale. It supports large volumes, large files, and integration with Storage Spaces. It detects and repairs metadata corruption automatically.

For examiners, the design has two effects. Some familiar artifacts are absent. New artifacts such as integrity streams and clones appear. Both effects require a deliberate change in method.

### 1.3 Historical context

ReFS version 1 appeared with Windows Server 2012. Version 2 appeared with Windows 8.1 and Server 2012 R2. Version 3 appeared with Windows 10 and Server 2016. Each version changed available features.

An examiner records the ReFS version before interpreting structures. A feature present in one version may be absent in another.

### 1.4 Terminology

A B-tree is a balanced tree structure that keeps data sorted and searchable.

A checksum is a value computed over data to detect changes.

An integrity stream is a ReFS feature that checksums file data as well as metadata.

A clone is a new file that shares data blocks with an existing file.

Storage Spaces is a Windows feature that pools disks and provides redundancy.

### 1.5 A simple example

Consider a file on a ReFS volume with integrity streams enabled. ReFS computes a checksum over the file data. If a read returns data whose checksum does not match, the file system can repair it from a redundant copy.

The examiner sees the file normally. The checksum data is not part of the user content. It is metadata that may still be relevant as evidence of the file system state.

### 1.6 Why ReFS matters in forensics

ReFS appears in enterprise environments and modern Windows systems. An examiner who applies NTFS methods will miss artifacts or misinterpret structures. Understanding the differences prevents errors and avoids false conclusions about missing evidence.

### 1.7 Version differences

ReFS versions differ in supported features. Early versions lacked some NTFS features. Later versions added capabilities such as block cloning and improved integrity streams.

The examiner identifies the version from the volume header and documentation. Tool support varies by version.

### 1.8 When ReFS appears

ReFS is most common on Windows Server systems and on volumes that are part of Storage Spaces. It may appear on client systems for specific roles such as virtualization storage. Its presence is easy to miss if an examiner only looks for NTFS. An examiner should not assume a Windows volume is NTFS.

Identification is quick. A tool that reports file system type from the volume header settles the question. That step belongs at the start of every Windows disk examination.

### 1.9 Boot and compatibility considerations

A system volume usually remains NTFS for compatibility. ReFS often holds data volumes. This split matters because boot artifacts and most application artifacts live on the system volume.

An examiner identifies all volumes and their types before choosing an analysis path. A case may require NTFS methods for the system volume and ReFS methods for a data volume.

### 2.15 Allocation and free space

ReFS tracks allocation through structures that differ from NTFS bitmaps. An examiner uses a ReFS-aware parser to determine which blocks are in use.

A block marked free may still hold old data that has not been overwritten. Copy-on-write increases this possibility because old blocks are freed after updates. The examiner compares allocation state with raw bytes before concluding that space is empty.

### 2.16 Name handling

ReFS stores names as Unicode. It does not rely on the short-name aliases of FAT or NTFS in common configurations. An examiner recovers names from B-tree nodes.

Deleted names may remain in tree nodes for some time. A stale node entry is a useful lead. It does not prove who removed the name.

### 3.13 Checksum interpretation

A checksum mismatch is a strong technical observation. It means the stored value does not match the data at read time. The location and block size are recorded with the finding.

The interpretation is limited. Causes include hardware faults, partial writes, interrupted operations, and deliberate change. A checksum is not a signature. It cannot authenticate data or identify an actor.

An examiner reports the mismatch with its location, size, and checksum algorithm. Alternatives are always listed.

### 5.10 Acquisition planning

A ReFS volume inside Storage Spaces requires special planning. The examiner images all member disks with write protection. The pool metadata is recorded with hashes of each member image.

A single member disk may contain only fragments. Attempting to parse it as a standalone volume produces misleading results. The report states how the pool was reconstituted.

---

---

## 2. Technical Internals

### 2.1 Volume structure

A ReFS volume begins with a superblock and volume header. The header records the version, block size, and object identifiers for root structures.

Metadata is organized as B-trees. Each tree holds keys and values. Trees reference blocks that are checksummed.

### 2.2 Object identifiers

ReFS uses 64-bit object identifiers instead of MFT record numbers. Each object has an identifier that remains stable during its lifetime.

An examiner records object identifiers rather than record numbers. A tool that reports NTFS record numbers is likely applying assumptions from another file system.

### 2.3 B-trees and directories

Directory contents are stored in B-trees. Names are keys that map to object identifiers. The tree keeps names sorted for efficient lookup.

Deleted entries may remain in tree nodes until the node is rewritten. An examiner parses tree nodes to find stale names. Stale entries are leads that must be confirmed against other artifacts.

### 2.4 Checksums

ReFS stores checksums for metadata blocks. Integrity streams extend checksums to file data. A mismatch indicates corruption or a change after the checksum was written.

A checksum detects changes whether accidental or intentional. It is a simple integrity value, not a cryptographic signature. It does not prove authenticity or identify who changed data.

An examiner records the checksum algorithm and the result. A match means the data is consistent with the stored value at read time. It does not mean the data is original. A mismatch means the data and value disagree. It does not tell why.

### 2.5 Online repair

ReFS repairs damaged metadata during normal operation. It uses redundant copies where available. This means an image taken after a repair may no longer show the original damage. The examiner cannot assume that the acquired state matches an earlier state.

An examiner records when acquisition happened relative to suspected events. Online repair can remove evidence of corruption.

### 2.6 Storage Spaces

ReFS often runs on Storage Spaces, which pools multiple disks. Data may be striped or mirrored across disks. A single disk image may not contain a complete volume.

The examiner must image the entire pool or understand the layout. This is a major acquisition consideration. Imaging a single member without pool metadata can produce data that cannot be interpreted.

### 2.7 Clones and block cloning

ReFS supports clones that share data blocks. A clone has its own metadata but points to the same blocks as the original. Changes are written to new blocks through copy-on-write. The two objects may therefore diverge over time while still sharing older blocks.

Clones matter in forensics. Two files may have different names and timestamps but share content. A hash shows the relationship. It does not show which file was created first.

### 2.8 Timestamps

ReFS timestamps use the same Windows file time convention as NTFS. They count 100-nanosecond intervals since 1601-01-01 UTC.

They are recorded values. They do not prove when a person acted. Clock drift and timezone display affect interpretation. An examiner records the field name and the conversion rule for every reported time.

### 2.9 NTFS features not present

Common configurations of ReFS do not support all NTFS features. Alternate data streams, short names, file compression, and encryption may be absent or limited. An examiner should not assume these artifacts exist.

See [[Alternate-Data-Streams]] for the NTFS behavior. On ReFS the absence is a structural property, not evidence of cleanup.

### 2.10 Comparison table

The table below compares ReFS and NTFS.

| Property | NTFS | ReFS |
|---|---|---|
| Main structure | Master file table | B-trees |
| Object identifier | Record number | 64-bit object identifier |
| Metadata checksums | Limited | Extensive |
| Online repair | No | Yes |
| Alternate data streams | Yes | Limited or absent |
| Common use | Client and server | Server and storage pools |

### 2.11 Analysis sequence

The diagram shows the recommended order.

```mermaid
flowchart TD
  A["Identify ReFS version"] --> B["Read superblock and header"]
  B --> C["Locate metadata B-trees"]
  C --> D["Enumerate objects and names"]
  D --> E["Check integrity stream state"]
  E --> F["Identify clones by hash"]
  F --> G["Parse timestamps with limits"]
  G --> H["Report with alternatives"]
```

The diagram starts with version identification. A wrong assumption about version changes every later step.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the version, object identifier, tree node location, raw name bytes, timestamps, and hashes. The tool and version belong in the record.

### 3.2 Interpretation

Interpretation reconstructs objects and relationships. Shared hashes suggest clones. Stale tree entries suggest deleted names. Checksum mismatches suggest corruption or change.

Interpretation must not claim who caused changes. ReFS records operations performed by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This object has this identifier and name.
- These two objects have identical content hashes.
- A checksum mismatch exists at this block.
- These timestamps are recorded.

Unsupported conclusions include the following.

- A named person created the clone.
- The recorded time is the time of a human action.
- The checksum mismatch was caused deliberately.

### 3.4 Artifact creation

Creating a file writes metadata into a B-tree and allocates blocks. Integrity streams compute checksums. Cloning creates a new metadata object that references existing blocks.

Repair operations may rewrite metadata. Those operations are normal file system behavior. They do not identify a person.

### 3.5 Reliability and limitations

Reliability depends on tool support and version knowledge. ReFS is newer than NTFS and less supported by some forensic tools. An examiner validates each tool against known samples.

Online repair can alter evidence after an event. Acquisition timing matters. Storage pools require complete imaging.

### 3.6 Alternative explanations

A checksum mismatch has alternatives. It may come from hardware errors, a partial write, or deliberate change. It does not identify a person.

A shared hash has alternatives. It may come from a clone, a copy, or identical content created independently.

### 3.7 Correlation

ReFS findings combine with logs and memory artifacts. Use path text for other domains. Do not assume NTFS-specific artifacts exist.

### 3.8 Common mistakes

The first mistake is applying NTFS methods to ReFS. The second is ignoring version. The third is treating a checksum as authentication. The fourth is imaging one disk of a pool. The fifth is claiming that a timestamp proves a human action.

### 3.9 Worked scenario

An examiner finds a server volume formatted with ReFS. Two files have different names and timestamps but identical content hashes. Integrity streams are enabled. A checksum mismatch exists in one metadata block.

The examiner records version, object identifiers, tree locations, hashes, and the checksum finding.

Interpretation is limited. The two files share content. Possible explanations include a ReFS clone, a copy operation, and identical content created separately. The checksum mismatch may reflect corruption or a change. It does not identify a person.

### 3.14 Recovering older versions

Copy-on-write can leave older blocks after a file changes. An examiner may find a prior version in unallocated space or in a clone relationship.

Recovery starts with the current object metadata. The examiner identifies blocks that were freed and checks whether they hold recognizable content. Validation uses file signatures and hashes.

A recovered older version is evidence that a file had earlier content. It does not show who changed it or when a person acted. The report states that limitation.

### 3.15 Interaction with virtualization

ReFS is often used for virtual machine storage. A virtual hard disk may be stored as a large file on ReFS. Changes inside the virtual machine are not directly visible in ReFS metadata.

An examiner analyzes the virtual disk separately. The ReFS layer shows the container file. The guest file system shows the internal artifacts. These are different layers and must not be confused in a report.

### 4.7 Python: hash comparison across versions

This script compares hashes of files and a prepared list of earlier hashes.

```python
#!/usr/bin/env python3
"""Compare current file hashes with a prepared list of prior hashes."""
import hashlib
from pathlib import Path

SOURCE = Path("working/extracted")
PRIOR = Path("reports/prior-hashes.txt")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    prior = set(PRIOR.read_text().splitlines())
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file() and sha256_file(path) in prior:
            print(path.name)

if __name__ == "__main__":
    main()
```

Objective: find files whose content matches a prior hash set. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 compare_prior.py`. Expected output: matching file names. Interpretation: a match means identical bytes. Code validation: NOT_TESTED.

---

## 4. Practical Implementation

### 4.1 PowerShell inspection

```powershell
Get-Volume -DriveLetter E | Select-Object FileSystem, FileSystemVersion, HealthStatus
```

Purpose: identify the file system and version. Installation: built into Windows PowerShell. Syntax: `Get-Volume -DriveLetter LETTER | Select-Object FIELDS`. Privileges: usually none. Expected output: a table with file system fields. Interpretation: version guides tool selection. Limitation: only works on a live or attached volume.

### 4.2 Python: checking a volume header signature

```python
#!/usr/bin/env python3
"""Read the first bytes of a volume image for identification."""
from pathlib import Path

IMAGE = Path("working/volume.dd")

def main():
    with IMAGE.open("rb") as handle:
        head = handle.read(64)
    print(head[:16].hex(" "))
    print(head[:8].decode("ascii", errors="replace"))

if __name__ == "__main__":
    main()
```

Objective: inspect leading bytes for a file system marker. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 refs_header.py`. Expected output: hexadecimal and ASCII text. Interpretation: identification must be confirmed with documented structures. Code validation: NOT_TESTED.

### 4.3 Python: grouping identical content

```python
#!/usr/bin/env python3
"""Group extracted ReFS files by SHA-256 to find clones."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/extracted")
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

Objective: find objects with identical bytes. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 refs_clones.py`. Expected output: hash and count lines. Interpretation: identical hashes do not prove which object was created first. Code validation: NOT_TESTED.

### 4.4 Validation

Validate findings with a tool that supports the specific ReFS version. Record tool versions and image hashes. Confirm pool layout before interpreting a single disk.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline identifies versions, parses trees, and hashes content across many volumes. It records object identifiers for every object. Clones are grouped by hash.

### 5.2 Storage pool considerations

A Storage Spaces pool may span disks. A complete image includes all members. Striping means a single disk holds fragments. An examiner reconstitutes the pool before parsing ReFS.

### 5.3 Cross-source correlation

ReFS findings combine with server logs and memory artifacts. Use path text for other domains. Do not carry over NTFS assumptions.

### 5.4 Anti-forensic indicators

Indicators include unusual checksum mismatches, many clones, and missing expected metadata. These are observations. They do not identify who acted.

### 5.5 Research and validation

ReFS is newer than NTFS. Tool support changes. An examiner validates each tool with known samples and records the result. A tool that parsed one version correctly may fail on another.

### 5.6 Additional limitations

ReFS is designed to repair itself. That behavior can alter evidence. An examiner states when acquisition occurred relative to suspected events. If a repair is known to have run, that fact belongs in the report.

### 5.7 Reporting

A report states version, object identifiers, tree locations, hashes, checksum findings, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

The method section records the acquisition method, the image hashes of all pool members, the ReFS version, and the parser version. It states whether the pool was reconstituted. This context is essential because ReFS findings depend heavily on tooling and layout.

### 5.11 Common errors

A frequent error is assuming that NTFS artifacts exist on ReFS. A master file table search on ReFS finds nothing. That absence is structural.

Another error is treating a checksum mismatch as proof of tampering. Hardware errors and interrupted writes produce mismatches.

A third error is ignoring copy-on-write. Old blocks may hold prior versions. A fourth is imaging one disk of a pool. A fifth is claiming that a timestamp identifies a person.

### 5.12 Reporting clones

When reporting clones, an examiner states the object identifiers, names, hashes, and timestamps of each object. The hash relationship is a direct observation. The conclusion that one object was created from another is a separate interpretation.

Alternative explanations include a copy operation and independent creation of identical content. A clone is supported when the file system metadata shows shared blocks. A matching hash alone is not enough.

### 5.13 Limits of timestamp evidence

ReFS timestamps are recorded values. They use Windows file time format and inherit its precision. They do not establish human event times.

Clock drift on a server can shift values. Timezone display can change the rendered string. An examiner records the conversion rule and states uncertainty. Correlation with logs is required for any claim about sequence.

### 2.12 Checksum scope

ReFS checksums metadata by default. Integrity streams extend checksums to file data when enabled for a file or directory. A volume may therefore contain files with and without data checksums.

An examiner records the integrity state of each object of interest before attempting recovery. A file without data checksums has no built-in way to detect silent data change. A file with checksums may reveal a mismatch. Neither state identifies a person.

### 2.13 Copy-on-write behavior

ReFS uses copy-on-write for metadata and, in some configurations, for file data. An update writes new blocks and updates pointers. Old blocks may remain until freed.

This creates recovery opportunities. An older version of a file may still exist in unallocated space. It also complicates interpretation. Two copies of similar content may represent versions rather than separate files.

### 2.14 Object metadata

Each ReFS object has metadata that includes timestamps and identifiers. The exact fields differ from NTFS attributes. An examiner uses a parser that understands ReFS structures rather than mapping NTFS names onto them.

A tool that reports NTFS-style attribute names on ReFS is likely mapping concepts rather than reading structures. The report should state which tool produced each value.

### 3.10 Reliability of ReFS evidence

Reliability depends on three factors. The tool must support the ReFS version. The acquisition must include the full storage pool. The volume must not have repaired itself before acquisition.

An examiner states these factors. A negative finding from an unsupported tool means little. A finding from a validated tool on a complete image is stronger.

### 3.11 Worked scenario with alternatives

Consider a ReFS volume with two files that share content. One file has a recent timestamp. The other has an older timestamp. Integrity streams are enabled and both checksums match.

The examiner records object identifiers, names, timestamps, and hashes.

Interpretation is limited. The files share identical bytes. Possible explanations include a ReFS clone, a copy, and independent creation of identical content. The timestamp difference does not establish which file was created first. It may reflect a copy operation that preserved or reset times.

The examiner does not say who created either file. Correlation with logs is required.

### 3.12 Online repair effects

ReFS can repair metadata during normal operation. A repair may rewrite tree nodes and remove stale entries. An image taken after a repair may lack evidence that existed earlier.

This does not mean ReFS destroys evidence deliberately. It is normal behavior. The examiner records acquisition time and any known repair events.

### 4.5 Python: inventory with timestamps

```python
#!/usr/bin/env python3
"""Inventory extracted ReFS files with size, time, and hash."""
import csv
import hashlib
from pathlib import Path

SOURCE = Path("working/extracted")
OUTPUT = Path("reports/refs-inventory.csv")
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
            "name": path.name,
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

Objective: create a repeatable inventory. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 refs_inventory.py`. Expected output: a count and a CSV file. Interpretation: timestamps describe the extracted copy unless preserved. Code validation: NOT_TESTED.

### 4.6 Validation checklist

- Is the ReFS version recorded?
- Was the full pool imaged?
- Does the tool support the version?
- Were integrity states recorded?
- Were clones grouped by hash?
- Are alternatives listed?

### 5.8 Additional investigative value

ReFS clones and snapshots can preserve earlier versions. A file that was changed may have an older copy in unallocated space. An examiner who recognizes copy-on-write patterns can recover useful prior content.

The same patterns can mislead. Two similar files may be versions, not separate objects. A report should state which interpretation is supported and which is only possible.

### 5.9 Reporting detail

A report states version, object identifiers, tree locations, integrity states, hashes, tools, and alternatives. It states that checksums detect change but do not authenticate data. It separates observation from interpretation.

---

## Summary

ReFS uses B-trees and checksums for resilience. It lacks the master file table of NTFS and repairs metadata online. Clones share content through copy-on-write. Identify the version and pool layout first. Validate tools against known samples. Never assume NTFS artifacts exist. State limits on timestamps and intent. A validated tool and a complete pool are prerequisites for a defensible conclusion.

---

## References

- [Microsoft ReFS Documentation](https://learn.microsoft.com/en-us/windows-server/storage/refs/refs-overview) — Microsoft. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Microsoft Learn: Resilient File System](https://learn.microsoft.com/en-us/windows-server/storage/refs/refs-overview) — Microsoft. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
