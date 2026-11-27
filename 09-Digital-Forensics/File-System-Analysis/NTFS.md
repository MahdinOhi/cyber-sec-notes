---
title: NTFS
aliases:
  - New Technology File System
  - NTFS Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
  - windows
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# NTFS

> [!info]+ Key idea
>
> NTFS stores every object as one or more records in the master file table. Attributes inside those records hold names, timestamps, security data, and content. Journals and change logs record updates. NTFS is rich in artifacts, but its timestamps are recorded values and never prove who acted.

The New Technology File System is the main Windows file system today. Most Windows forensic work happens on NTFS. Its structures are well documented and heavily instrumented across versions. This note gives the architecture and the main forensic artifacts. Deeper internals appear in [[NTFS-Master-File-Table]], [[MFT-Records]], [[NTFS-File-Record-Attributes]], [[NTFS-Timestamps]], and [[LogFile-and-USNJrnl]].

Related fundamentals include [[Inodes]], [[Directory-Entries]], and [[Alternate-Data-Streams]].

---

## 1. Fundamentals

### 1.1 Definition

NTFS is a journaling file system that stores metadata and data in fixed-size records. The master file table (MFT) is the central structure. Each file or directory has at least one MFT record in the table.

A record contains attributes. An attribute is a typed block of metadata or data with a defined header. Common attributes hold the file name, standard information, security descriptor, data, and index information.

### 1.2 Purpose

NTFS was designed for reliability, security, and large volumes. Journaling protects metadata after sudden crashes. Access control lists restrict access. Compression, encryption, and quotas are supported.

For forensics, the key feature is the amount of recorded state. Many artifacts survive deletion and reuse. The examiner gains context but must handle that context carefully.

### 1.3 Historical context

NTFS appeared with Windows NT in the 1990s. It replaced FAT on Windows client and server systems. Versions added features such as shadow copies, self-healing, and reparse points.

The on-disk format is documented by Microsoft and by independent researchers. Examiners consult both the official documentation and community research for details. Version differences matter when interpreting newer structures.

### 1.4 Terminology

The master file table is the database of file records.

A file record is usually 1024 bytes and describes one object.

An attribute is a typed field inside a record.

A resident attribute stores its value inside the record.

A non-resident attribute points to clusters in the data area.

An index is a structure that maps names to records.

The USN journal records change events for applications.

### 1.5 A simple example

Consider a text file on NTFS. The MFT holds a record for it. The record contains a standard information attribute with four timestamps and flags. It contains a file name attribute with the name and parent reference. It contains a data attribute holding the text or pointing to clusters.

Deleting the file marks the record as not in use. The attributes may remain. The `$Bitmap` marks the clusters free. The USN journal may record the deletion.

### 1.6 Why NTFS matters in forensics

NTFS provides more evidence than simpler file systems. Multiple timestamps, security identifiers, change journals, and alternate data streams all contribute. The challenge is interpreting them correctly and keeping observations separate from conclusions. A rich artifact set can tempt an examiner to overstate what the evidence shows, so explicit limits matter.

### 1.7 Reserved system records

The first records in the MFT are reserved for system files. Record zero is `$MFT`. Record one is `$MFTMirr`, a partial mirror. Record two is `$LogFile`. Record three is `$Volume`. Record four is `$AttrDef`. Record five is the root directory. Record six is `$Bitmap`. Record seven is `$Boot`.

An examiner recognizes these records by number. Damage to them affects the whole volume and limits recovery.

### 1.8 The master file table mirror

`$MFTMirr` holds copies of the first few MFT records. It helps recovery when the start of the MFT is damaged. It is not a full copy. An examiner compares the mirror with the primary records when the primary area is suspect.

A disagreement between them is a finding. It may come from damage or from an interrupted update. Repair choices belong on a working copy only.

### 1.9 Sequence numbers

Each MFT record has a sequence number. It is incremented when a record is reused. A file name attribute or journal entry records a sequence number with its record reference.

An examiner uses sequence numbers to tell whether a reference points to the same object or a reused record. A mismatch means the reference is stale. This is an important check in journal analysis.

---

## 2. Technical Internals

### 2.1 Boot sector and MFT location

The NTFS boot sector holds the bytes per sector, sectors per cluster, cluster count, MFT starting cluster, MFT mirror cluster, cluster and record sizes, and a volume serial number.

The MFT starting cluster is the key value. From it the examiner computes the byte offset of record zero and every later record. Each record has a fixed size recorded in the boot sector.

### 2.2 File record structure

A file record begins with a header. The header contains a signature, update sequence array offsets, a sequence number, a link count, attribute offsets, and flags.

The update sequence array supports integrity checking. Before writing a record, NTFS stores a value in the array and copies it into the last two bytes of each sector. On read, the value is checked and restored. This is called fixup. A tool that ignores fixup reports corrupted records.

### 2.3 Attributes

Attributes share a common header. The header holds a type code, length, name information, flags, and an attribute identifier.

Important type codes include standard information, attribute list, file name, object identifier, security descriptor, data, index root, index allocation, bitmap, reparse point, extended attribute information, extended attribute, and logged utility stream.

Resident attributes include their value in the record. Non-resident attributes include a data run list that maps logical clusters to physical clusters.

### 2.4 Standard information attribute

The standard information attribute holds creation, modification, MFT change, and access timestamps. It also holds flags, maximum versions, version, class identifier, owner identifier, security identifier, quotas, and an update sequence number.

These timestamps use Windows file time format. They count 100-nanosecond intervals since 1601-01-01 UTC. See [[NTFS-Timestamps]].

### 2.5 File name attributes

A file name attribute holds a parent directory reference, timestamps, allocated size, real size, flags, and the name. A file can hold several file name attributes, one for each hard link.

The timestamps in a file name attribute can differ from those in standard information. An examiner records both sets and explains differences with caution. A difference may come from a rename, a copy, or a tool that set one set explicitly. It does not by itself indicate manipulation.

### 2.6 Data attributes and streams

The unnamed data attribute holds the default content. Named data attributes hold alternate data streams. A small file may be resident in the MFT record.

Resident content can survive in record slack after deletion. Non-resident content uses data runs. Data runs are compact encoded pairs that describe offset and length.

### 2.7 Index structures

Directories use B-tree indexes. The index root attribute holds the root node. The index allocation attribute holds additional nodes when the directory grows. The bitmap attribute marks used entries in index nodes.

Index records contain file name attributes for children. Deleted entries may remain inside index nodes. Slack space in index nodes is a source of deleted names.

### 2.8 The $Bitmap file

`$Bitmap` records cluster allocation. A bit of one means the cluster is in use. Deleting a file clears its bits while data may remain. The examiner compares bitmap state with actual content.

### 2.9 Journals

`$LogFile` records metadata transactions for crash recovery. `$Extend\$UsnJrnl` records change events for applications. They are separate structures.

The USN journal can show a deletion, rename, or write even after a file record is reused. It is finite and wraps. See [[LogFile-and-USNJrnl]].

A journal entry records a record number and a sequence number. An examiner checks both before linking an entry to a record. A stale sequence number means the record now describes a different object.

### 2.10 Comparison of artifacts

The table below summarizes key NTFS artifacts.

| Artifact | Location | Survives deletion | Main value |
|---|---|---|---|
| MFT record | Master file table | Until reuse | Metadata and resident data |
| File name attribute | MFT record | Often | Names and parent links |
| Standard information | MFT record | Often | Four timestamps |
| USN journal | `$Extend` | Briefly | Change events |
| `$LogFile` | Root area | Briefly | Metadata transactions |
| Index slack | Directory nodes | Often | Deleted names |
| Alternate streams | `$DATA` attributes | Often | Hidden or origin data |

### 2.11 Parsing sequence

The diagram shows the order of analysis.

```mermaid
flowchart TD
  A["Read boot sector"] --> B["Locate MFT"]
  B --> C["Parse file records with fixup"]
  C --> D["Read attributes"]
  D --> E["Reconstruct names and times"]
  E --> F["Walk data runs"]
  F --> G["Read journals"]
  G --> H["Correlate and report with limits"]
```

The diagram starts with the boot sector. A wrong MFT location breaks every later step.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the record number, sequence number, attribute types, raw values, and offsets. The tool and version belong in the record.

### 3.2 Interpretation

Interpretation reconstructs objects and events. A record marked not in use with intact attributes suggests deletion. A USN entry with a close time may describe that deletion.

Interpretation must not claim who caused the events. NTFS records operations performed by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This record contains these attributes.
- These names and timestamps are recorded.
- The data runs point to these clusters.
- A journal entry with this change type exists.

Unsupported conclusions include the following.

- A named person deleted the file.
- The recorded time is the exact time of a human action.
- The deletion was intentional.

### 3.4 Artifact creation

Creating a file allocates a record and writes attributes. Writing content updates standard information and data runs. Renaming changes file name attributes. Deleting marks the record free, clears allocation bits, and updates the journal.

These operations are performed by the file system. They do not identify a person.

### 3.5 Reliability and limitations

Reliability depends on record reuse and journal age. A reused record may hold a new object with remnants of the old. A wrapped journal loses older events.

Timestamps are recorded values. They are affected by clock drift and timezone display settings. They do not prove when a person acted.

### 3.6 Alternative explanations

A deleted record may come from a user action, an application cleanup, or an operating system service. A timestamp mismatch may come from clock drift, timezone conversion, or a tool that set times. A name mismatch may come from a hard link.

### 3.7 Correlation

NTFS findings combine with logs, memory artifacts, and registry data. Use path text for other domains such as `08-Log-Analysis/` and `06-Memory-Forensics/`.

### 3.8 Common mistakes

The first mistake is reading only standard information times. The second is ignoring fixup. The third is treating a USN entry as proof of a person. The fourth is assuming a free record means erased content. The fifth is confusing resident data with allocated content.

### 3.9 Worked scenario

An examiner finds an MFT record marked not in use. It holds a file name attribute with a document name and standard information with four timestamps. The data attribute is resident and contains text.

A USN entry records a deletion with a time near the recorded MFT change time. The examiner records all observations.

The interpretation is limited. A file with that name existed and is no longer active. The journal records a deletion event. Possible explanations include user deletion, application cleanup, and a rename that recreated the file elsewhere.

The examiner does not say who deleted it or when a person acted.

---

## 4. Practical Implementation

### 4.1 The Sleuth Kit

```bash
# List NTFS records including deleted ones
fls -r -d -o 2048 working/image.dd
```

Purpose: enumerate file records and names. Installation: The Sleuth Kit. Syntax: `fls -r -d -o OFFSET IMAGE`. Privileges: none. Expected output: lines with addresses and names. Interpretation: deleted entries are leads. Limitation: tool support for NTFS versions varies.

```bash
# Show details of one MFT record
istat -o 2048 working/image.dd 42
```

Purpose: read attributes and timestamps. Installation: The Sleuth Kit. Syntax: `istat -o OFFSET IMAGE ADDRESS`. Expected output: times, sizes, and runs. Interpretation: values are recorded by the file system. Limitation: fixup must be applied by the tool.

### 4.2 PowerShell

```powershell
Get-Item -Path 'C:\Lab\file.txt' | Select-Object CreationTimeUtc, LastWriteTimeUtc, LastAccessTimeUtc
```

Purpose: read Windows timestamps in UTC form. Installation: built into PowerShell. Syntax: `Get-Item | Select-Object FIELDS`. Privileges: none. Expected output: UTC values. Interpretation: display in UTC avoids local-time ambiguity. Limitation: access to evidence may change metadata. Use a working copy.

### 4.3 Python: reading MFT record headers

```python
#!/usr/bin/env python3
"""Read basic fields from an NTFS MFT record header."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")
MFT_OFFSET = 4_194_304
RECORD_SIZE = 1024
INDEX = 42

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(MFT_OFFSET + INDEX * RECORD_SIZE)
        record = handle.read(RECORD_SIZE)
    signature = record[:4].decode("ascii", errors="replace")
    usa_offset, usa_count = struct.unpack_from("<HH", record, 4)
    sequence = struct.unpack_from("<H", record, 16)[0]
    link_count = struct.unpack_from("<H", record, 18)[0]
    print(f"signature={signature}")
    print(f"usa_offset={usa_offset} usa_count={usa_count}")
    print(f"sequence={sequence} links={link_count}")

if __name__ == "__main__":
    main()
```

Objective: inspect a record header. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 mft_header.py`. Expected output: labeled fields. Interpretation: a signature other than FILE suggests a damaged or unused record. Error handling: short reads raise errors. Limitation: fixup is not applied here. Code validation: NOT_TESTED.

### 4.4 Python: decoding Windows file time

```python
#!/usr/bin/env python3
"""Convert a Windows file time to UTC."""
import datetime as dt

EPOCH = dt.datetime(1601, 1, 1, tzinfo=dt.timezone.utc)

def from_filetime(value):
    return EPOCH + dt.timedelta(microseconds=value // 10)

def main():
    sample = 133_000_000_000_000_000
    print(from_filetime(sample).isoformat())

if __name__ == "__main__":
    main()
```

Objective: convert a recorded value to a UTC datetime. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 filetime.py`. Expected output: an ISO string shown as illustrative. Interpretation: the result is a recorded value, not proof of a human event. Error handling: invalid values raise errors. Code validation: NOT_TESTED.

### 4.5 Python: hashing resident data

```python
#!/usr/bin/env python3
"""Hash extracted NTFS content files."""
import hashlib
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
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            print(sha256_file(path), path.name)

if __name__ == "__main__":
    main()
```

Objective: produce hashes for extracted content. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hash_ntfs.py`. Interpretation: a hash identifies bytes, not origin. Code validation: NOT_TESTED.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline parses records, applies fixup, reads attributes, and extracts content. It records record numbers and sequence numbers for every object. Journals are parsed separately and correlated by record reference.

### 5.2 Cross-source correlation

NTFS findings combine with event logs, registry artifacts, and memory. A USN entry can be compared with a process artifact. An alternate data stream can be compared with a download marker. Use path text for other domains.

### 5.3 Encrypted evidence

BitLocker or file encryption can hide content. Metadata may remain visible on an unlocked volume. See `04-Disk-Forensics/BitLocker.md`. An examiner records encryption state as a limitation.

### 5.4 Anti-forensic indicators

Indicators include cleared journals, records with zeroed attributes, timestamp clustering, and many deleted entries with intact data. These are observations. They do not identify who acted.

### 5.5 Research and validation

NTFS versions differ. A parser must be validated against samples from several Windows versions. Validation results belong in the case record.

### 5.6 Additional limitations

NTFS records operations, not people. A timestamp is a stored value. A journal entry is a record of a change. Neither identifies an actor. Correlation with logs, memory, and other sources is required before any statement about a person.

### 5.7 Reporting

A report states record numbers, sequence numbers, attributes, timestamps with timezone notes, hashes, tools, and alternatives. It separates observation from interpretation. It never claims that a timestamp proves when a person acted.

The method section names the acquisition method, image hash, parser version, and whether fixup was applied. It states which journals were parsed. A reader needs this context to judge the findings.

### 5.10 File record slack

A record may contain unused space after the last attribute. Old attribute bytes may remain there. An examiner inspects record slack for remnants of names or times.

Slack content is weak evidence. It may belong to a previous object or to a partially written attribute. It is reported as residue with alternatives.

### 2.12 Resident and non-resident attributes

An attribute is resident when its value fits inside the MFT record. Small files, short names, and small streams are often resident. A resident attribute stores the value directly after the attribute header.

A non-resident attribute stores a data run list instead of the value. Each run encodes a length and an offset relative to the previous run. This compact encoding keeps records small.

The distinction matters for recovery. Resident content can survive in record slack. Non-resident content survives in clusters that the bitmap may mark free. An examiner checks both.

### 2.13 The update sequence array

NTFS protects each sector of a record with an update sequence value. The value is stored in the update sequence array and copied into the last two bytes of each sector. On read, a tool checks that the copied value matches the array. It then restores the original bytes.

This process is fixup. A tool that skips fixup sees wrong bytes at sector boundaries. Attribute offsets may appear invalid. An examiner validates that the tool applies fixup before trusting parsed attributes.

### 2.14 Attribute lists

A file with many attributes may not fit in one record. An attribute list attribute points to additional records. Those extension records hold the remaining attributes.

The sequence number in each record helps match extension records to the base record. An examiner follows the list to read all attributes. A missing extension record produces an incomplete object.

### 2.15 Security identifiers and ownership

NTFS stores a security identifier in standard information and may store a security descriptor attribute. The identifier references an account. It is a numeric reference, not a human identity.

An examiner resolves identifiers through account artifacts. The resolved name is an interpretation. The identifier is the observation. A report keeps them separate.

### 2.16 Hard links and file name attributes

Each hard link adds a file name attribute to the record. The link count in the record header should match the number of name attributes. A mismatch suggests a deleted name.

All names share the same standard information and data attributes. This is why two paths can show identical content and timestamps. See [[Hard-Links]].

### 2.17 Reparse points

A reparse point is an attribute that redirects access. Symbolic links, junctions, and mount points use it. The attribute holds a tag and a path string.

An examiner reads the tag before interpreting the path. Different tags imply different behavior. A symbolic link can target a remote path. A junction usually targets a local volume.

### 3.10 Reliability of timestamps

NTFS stores four timestamps in standard information and four in each file name attribute. They can differ for several reasons. A rename may update one set. A copy operation may set times explicitly. Clock drift may shift values.

An examiner records each set with its source attribute. A statement such as the file was modified at this time should name the attribute and field. This precision prevents overclaiming.

### 3.11 Worked scenario with alternatives

Consider a record marked not in use. It holds a file name attribute with a document name and standard information with four timestamps. The data attribute is resident. The USN journal holds a deletion entry with a time close to the MFT change time.

The examiner records the record number, sequence number, attributes, raw timestamps, and resident bytes. A hash of the resident content is computed.

The interpretation is limited. A file with that name existed and its record is no longer active. The journal records a deletion event. Possible explanations include user deletion, application cleanup, a rename that recreated the file, and an operating system update.

The examiner does not conclude that a person deleted the file at the recorded time. Correlation with logs and timeline events is required.

### 3.12 Index slack and deleted names

Directory index nodes contain file name attributes for children. When a name is deleted, its entry may remain with a flag change. Slack at the end of an index node may hold older entries.

An examiner parses index nodes, not just the visible directory tree. Deleted names recovered from index slack provide leads. They do not prove who removed the name.

### 4.6 Python: parsing attribute headers

```python
#!/usr/bin/env python3
"""List attribute type codes and lengths in an MFT record."""
import struct
from pathlib import Path

IMAGE = Path("working/image.dd")
MFT_OFFSET = 4_194_304
RECORD_SIZE = 1024
INDEX = 42

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(MFT_OFFSET + INDEX * RECORD_SIZE)
        record = handle.read(RECORD_SIZE)
    offset = struct.unpack_from("<H", record, 20)[0]
    while offset + 16 <= RECORD_SIZE:
        kind, length = struct.unpack_from("<II", record, offset)
        if kind == 0xFFFFFFFF or length == 0:
            break
        print(f"type={kind:#x} length={length}")
        offset += length

if __name__ == "__main__":
    main()
```

Objective: enumerate attribute headers. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 ntfs_attributes.py`. Expected output: type codes and lengths. Interpretation: fixup is not applied in this minimal example. Code validation: NOT_TESTED.

### 4.7 Python: detecting deleted records

```python
#!/usr/bin/env python3
"""Find MFT records whose in-use flag is cleared."""
from pathlib import Path

IMAGE = Path("working/image.dd")
MFT_OFFSET = 4_194_304
RECORD_SIZE = 1024
COUNT = 2048

def main():
    found = []
    with IMAGE.open("rb") as handle:
        for index in range(COUNT):
            handle.seek(MFT_OFFSET + index * RECORD_SIZE)
            record = handle.read(RECORD_SIZE)
            if record[:4] != b"FILE":
                continue
            flags = record[22]
            if flags & 1 == 0:
                found.append(index)
    print(f"deleted_records={len(found)}")
    print(found[:20])

if __name__ == "__main__":
    main()
```

Objective: count records marked not in use. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 deleted_records.py`. Expected output: a count and a sample list. Interpretation: a cleared flag does not mean content is erased. Code validation: NOT_TESTED.

### 4.8 Validation

Validate findings with a second parser. Confirm that fixup is applied. Compare journal events with record changes. Record tool versions and image hashes.

### 5.8 Common errors

A frequent error is reading only one timestamp set. Another is ignoring fixup. A third is treating a security identifier as a person. A fourth is assuming a journal entry proves an actor. A fifth is skipping index slack.

### 5.9 Reporting detail

A report states record numbers, sequence numbers, attribute types, timestamps with attribute names and timezone notes, hashes, tools, and alternatives. It states that timestamps are recorded values. It separates observation from interpretation.

---

## Summary

NTFS stores objects as MFT records with typed attributes. Names, times, security data, and content live in attributes. Journals record changes. Alternate data streams and index slack add artifacts. Parse the boot sector first, then records with fixup, then attributes and journals. State limits on timestamps and intent.

---

## References

- [Microsoft NTFS Documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/ntfs) — Microsoft. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NTFS Documentation](https://www.kernel.org/doc/html/latest/filesystems/ntfs.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
