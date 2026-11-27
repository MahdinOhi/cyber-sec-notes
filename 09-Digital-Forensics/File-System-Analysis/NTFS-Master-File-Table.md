---
title: NTFS Master File Table
aliases:
  - NTFS MFT Overview
  - NTFS Metadata Core
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS ext4 APFS Internals
difficulty: advanced
---

# NTFS Master File Table

> [!info]+ Key idea
>
> The Master File Table (MFT) is the central metadata database of the New Technology File System (NTFS). Every file and directory has at least one MFT record, so the MFT is both the inventory and the history of an NTFS volume.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the evidence identifier, hashes, tool names, versions, timezones, and every transfer. A matching hash supports integrity. It does not prove authenticity or correct collection.

---

## 1. Fundamentals: What the Master File Table Is

The Master File Table (MFT) is a structured database stored inside an NTFS volume. NTFS uses it to describe every object on the volume. An object can be a regular file, a directory, a symbolic link (a file that points to another path), or an internal system file. There is no separate "inode table" and "directory table" as in some other file systems. Instead, the MFT holds metadata and, for small files, the file content itself. This design is the single most important fact to learn before examining NTFS evidence.

The MFT is itself a file named `$MFT`. NTFS treats it like any other file and gives it a record in itself. Record 0 describes `$MFT`. This self-reference is deliberate. It allows the operating system to locate the table through the boot sector and then validate the table through its own record.

Each entry in the MFT is called a file record (also called an MFT record). A typical file record is 1024 bytes long. The size is defined in the boot sector (in the field "clusters per file record segment"). Most modern NTFS volumes use 1024-byte records regardless of cluster size. A small file may fit completely inside its record. A large file gets a record for metadata and one or more clusters for content.

Why does this matter to an investigator? Because the MFT records more than the current state of the disk. When a file is deleted, NTFS marks its record as not in use. The record content often remains intact until it is reused. That means an examiner can recover file names, timestamps, and sometimes the entire file content long after deletion. The MFT is also the source of the eight NTFS timestamps, the alternate data streams, and the file references that link directories to files.

### 1.1 Core terminology

| Term | Meaning |
|---|---|
| MFT | Master File Table, the metadata database of NTFS |
| File record | One fixed-size entry in the MFT, usually 1024 bytes |
| Base record | The primary record for a file when other records are needed |
| Extension record | An additional record used when attributes do not fit in one record |
| Attribute | A typed block of metadata inside a file record |
| Resident attribute | An attribute whose value is stored inside the MFT record |
| Non-resident attribute | An attribute whose value is stored in clusters outside the MFT record |
| Data run | A mapping from logical clusters of a file to physical clusters on the volume |
| Cluster | The smallest allocation unit of an NTFS volume |
| LSN | Log Sequence Number, an identifier for a transaction in the NTFS log |
| Sequence number | A counter in a file record that changes when the record is reused |
| File reference | An 8-byte value combining a record number and a sequence number |

### 1.2 A simple example

Consider a text file of 40 bytes created on an NTFS volume. NTFS allocates one MFT record for it. Inside that record NTFS writes the file name, the creation time, the modification times, the security identifier, and the 40 bytes of text. The text is a resident `$DATA` attribute. No data cluster is allocated. If the examiner deletes the file and then reads the raw record, the name and timestamps may still be present. This is why MFT analysis is often the first step in a file system examination.

Now consider a 500 megabyte video. Its MFT record holds metadata and a non-resident `$DATA` attribute. The data runs in that attribute point to thousands of clusters. The record itself stays small. Deleting the video clears the in-use flag but leaves the runs. Recovery software can follow the runs and rebuild the file, provided the clusters have not been overwritten.

### 1.3 Why the MFT exists

NTFS was designed in the early 1990s to overcome limits of the File Allocation Table (FAT) family. FAT stores names in directory entries and allocation in a separate table. FAT also has weak recovery after a crash. NTFS instead centralizes metadata, records every metadata change in a transaction log, and uses a fixed record structure that is easy to validate. The design gives NTFS three properties that matter in forensics:

1. Metadata is redundant in structured ways. The first records are mirrored in `$MFTMirr`, and metadata changes are logged in `$LogFile`.
2. Metadata is self-describing. Each attribute carries a type code and a length, so a parser can walk a record even after partial corruption.
3. Metadata is durable. Standard information timestamps, file name timestamps, and sequence numbers survive many user-level actions that hide data.

---

## 2. Technical Internals: Architecture and Data Structures

### 2.1 Volume layout and the NTFS architecture

An NTFS volume starts with a boot sector. The boot sector contains the BIOS Parameter Block (BPB), a structure that describes sector size, sectors per cluster, total sectors, the cluster address of `$MFT`, and the cluster address of `$MFTMirr`. The operating system reads this sector before it can parse any file. From `$MFT` it finds every other metadata file.

The diagram below shows the main components of NTFS and the relationships an examiner uses.

```mermaid
flowchart TD
  BOOT["Boot sector with BPB"] --> MFT["Master File Table $MFT"]
  BOOT --> MIRR["Mirror file $MFTMirr"]
  MFT --> REC["MFT file record 1024 bytes"]
  REC --> HDR["Record header with fixups"]
  REC --> ATTR["Typed attributes"]
  ATTR --> RES["Resident attribute value"]
  ATTR --> NON["Non-resident data runs"]
  MFT --> LOG["Transaction log $LogFile"]
  MFT --> USN["Change journal $UsnJrnl"]
  MFT --> BMP["Cluster bitmap $Bitmap"]
  MFT --> ROOT["Root directory index"]
  MIRR --> REC
```

The boot sector is the entry point. It points to `$MFT` and `$MFTMirr`. Each MFT record contains a header and a list of attributes. Attributes are either resident or non-resident. `$LogFile` records metadata transactions, `$UsnJrnl` records high-level file changes, and `$Bitmap` records which clusters are allocated. The root directory is stored as an index inside MFT record 5. The mirror file repeats the first records so that `$MFT` can be repaired.

### 2.2 The first sixteen MFT records

NTFS reserves the first sixteen records for system files. These records are the backbone of the volume. An examiner who can read them can reconstruct the volume layout without relying on the operating system.

| Record number | File name | Purpose |
|---:|---|---|
| 0 | `$MFT` | The Master File Table itself |
| 1 | `$MFTMirr` | A partial mirror of the first records |
| 2 | `$LogFile` | The transaction log for metadata changes |
| 3 | `$Volume` | Volume name, version, and dirty flag |
| 4 | `$AttrDef` | Definitions of valid attribute types |
| 5 | `.` | The root directory |
| 6 | `$Bitmap` | Cluster allocation bitmap |
| 7 | `$Boot` | The boot sector as a file |
| 8 | `$BadClus` | Bad cluster list |
| 9 | `$Secure` | Security descriptor database |
| 10 | `$UpCase` | Uppercase mapping table for name comparison |
| 11 | `$Extend` | Directory for extension attributes such as `$UsnJrnl` |
| 12 | reserved | Reserved for future use |
| 13 | reserved | Reserved for future use |
| 14 | reserved | Reserved for future use |
| 15 | reserved | Reserved for future use |

User files normally start at record 16. Some tools therefore report "MFT entry 16" for the first user file. This offset is a common source of confusion. The record number is the physical index in the table, while the file reference is the record number combined with a sequence number.

### 2.3 The MFT record header

Every record begins with a header. The header contains the fields a parser needs to validate the record and to find the first attribute.

| Offset (typical) | Field | Size | Purpose |
|---:|---|---:|---|
| 0x00 | Signature | 4 bytes | ASCII "FILE" for an allocated record, "BAAD" for a corrupted record |
| 0x04 | Update Sequence Array (USA) offset | 2 bytes | Location of the fixup array |
| 0x06 | USA count | 2 bytes | Number of entries in the fixup array |
| 0x08 | $LogFile Sequence Number (LSN) | 8 bytes | Identifies the last metadata transaction |
| 0x10 | Sequence number | 2 bytes | Increments when the record is reused |
| 0x12 | Hard link count | 2 bytes | Number of directory entries pointing to the file |
| 0x14 | First attribute offset | 2 bytes | Offset from record start to the first attribute |
| 0x16 | Flags | 2 bytes | Bit 0 set means in use, bit 1 set means directory |
| 0x18 | Used size | 4 bytes | Bytes of the record actually in use |
| 0x1C | Allocated size | 4 bytes | Total record size |
| 0x20 | Base file record reference | 8 bytes | Points to the base record for extension records |
| 0x28 | Next attribute instance | 2 bytes | Value used for the next attribute instance number |

The sequence number is especially important in forensic work. When a file is deleted and its record is later reused, NTFS increments the sequence number. A stale reference that contains the old sequence number will not resolve to the new file. This prevents accidental links, but it also tells the examiner that the record has been recycled at least once.

The flags field tells whether the record is allocated and whether it describes a directory. Deletion clears the in-use bit. The directory bit remains. An examiner who sees "not in use, directory" has likely found a deleted folder.

### 2.4 Fixups and the update sequence array

NTFS records are 1024 bytes, but the physical disk uses 512-byte sectors. A torn write could leave a sector half updated. NTFS detects this with an update sequence array (USA), also called fixup. The last two bytes of every 512-byte sector inside the record are replaced with a copy of an update sequence number. The original two bytes are stored in the USA. A parser reads the record, checks that each sector ends with the expected number, and then restores the original bytes.

This mechanism matters in two ways. First, a valid "FILE" signature plus valid fixups is strong evidence that a carved record is genuine. Second, a record recovered from unallocated space may show a mismatch if the disk wrote only part of the sector. The examiner should record fixup status rather than silently ignoring it.

### 2.5 Resident and non-resident attributes

An attribute is a typed block with a common header. The first four bytes are the attribute type code. The next four bytes are the attribute length. A one-byte flag indicates whether the attribute is resident. A one-byte name length and a two-byte name offset allow named attributes.

A resident attribute stores its value directly after the header. `$STANDARD_INFORMATION` and `$FILE_NAME` are almost always resident because they are small. A small `$DATA` attribute is also resident. This is why a deleted tiny file can often be recovered in full from the MFT alone.

A non-resident attribute stores a value outside the record. Its header includes the starting virtual cluster, the last virtual cluster, the data run offset, the compression unit, allocated size, real size, and initialized size. The data runs appear after the header. The clusters are not necessarily contiguous. NTFS allocates wherever space is available, so a fragmented file has many runs.

A data run is a compact list of pairs. Each pair has a length field and an offset field. The low nibble of the length byte gives the number of bytes in the offset field. The high nibble gives the number of bytes in the length field. The offset is relative to the previous run, so the first run is absolute and later runs are deltas. This encoding is compact, but it means a single corrupted run can break the mapping for the rest of the attribute.

### 2.6 Attribute types

| Type code | Attribute name | Main use |
|---:|---|---|
| 0x10 | `$STANDARD_INFORMATION` | Four timestamps, flags, owner identifier, security identifier |
| 0x20 | `$ATTRIBUTE_LIST` | Lists attributes stored in extension records |
| 0x30 | `$FILE_NAME` | File name, parent reference, four more timestamps |
| 0x40 | `$OBJECT_ID` | Globally unique identifier for distributed linking |
| 0x50 | `$SECURITY_DESCRIPTOR` | Access control information |
| 0x60 | `$VOLUME_NAME` | Volume label |
| 0x70 | `$VOLUME_INFORMATION` | File system version and flags |
| 0x80 | `$DATA` | File content or an alternate data stream |
| 0x90 | `$INDEX_ROOT` | Small directory index stored in the record |
| 0xA0 | `$INDEX_ALLOCATION` | Large directory index stored in clusters |
| 0xB0 | `$BITMAP` | Allocation map for an index or attribute list |
| 0xC0 | `$REPARSE_POINT` | Symbolic links and mount points |
| 0xD0 | `$EA_INFORMATION` | Extended attribute summary |
| 0xE0 | `$EA` | Extended attribute data |
| 0x100 | `$LOGGED_UTILITY_STREAM` | Used by features such as encryption and auditing |

A file record can contain two `$FILE_NAME` attributes. One uses the Portable Operating System Interface (POSIX) namespace and one uses the Win32 namespace. Windows Explorer usually shows the Win32 name. A forensic tool may report both. When the two differ, the examiner must record both and avoid assuming that one is correct.

### 2.7 Directories and indexes

A directory in NTFS is not a simple list. It is a B-tree (a balanced search tree) stored in `$INDEX_ROOT` for small directories and in `$INDEX_ALLOCATION` for large ones. Each index entry contains a file reference, the file name timestamps, and the file name. This is why directory entries have their own timestamps. A rename updates the index entry and the parent directory, which can conflict with the timestamps in `$STANDARD_INFORMATION`.

The root directory is MFT record 5. Its index entries point to the records of top-level files. Following these references is how a tool builds a directory tree. Carving can bypass this tree and still recover records, but then the original path is unknown and must be reconstructed from parent references.

### 2.8 Growth and allocation of the MFT

When a volume is formatted, NTFS reserves a contiguous area for the MFT near the start of the volume. As files are added, the table grows in chunks. On a heavily used volume the MFT can become highly fragmented. NTFS may allocate extension records far from the base record. `$ATTRIBUTE_LIST` tells the parser where to find them.

Fragmentation has a forensic consequence. A carved record with no base reference may be an extension record that contains only part of a file's attributes. The examiner should look for a matching `$ATTRIBUTE_LIST` before concluding that data is missing.

---

## 3. Forensic Analysis of the MFT

### 3.1 Observable evidence

An examiner can observe the following from the MFT of a working copy:

- A list of allocated records, including internal system records and user files.
- A list of records marked not in use that still contain valid attributes.
- File names in `$FILE_NAME` attributes, including names in more than one namespace.
- Eight timestamps per file, four in `$STANDARD_INFORMATION` and four in `$FILE_NAME`.
- File references that reveal parent directories.
- Sequence numbers that reveal record reuse.
- Resident data for small files.
- Non-resident data runs for large files.
- Flags for read-only, hidden, system, archive, temporary, and compressed files.
- Alternate data streams with their own names and sizes.

### 3.2 Artifact creation and storage location

The MFT is updated when a file is created, renamed, modified, or deleted. Creation writes a record and index entries. Modification updates timestamps and may extend data runs. Deletion clears the in-use bit, clears index entry status, frees clusters in `$Bitmap`, and writes entries to `$UsnJrnl` and `$LogFile`. The raw bytes of the record remain in the MFT area until the record is reused.

Because the MFT is a file, parts of it can appear in `$LogFile` as transaction records. An examiner who finds a deleted record with no valid name can sometimes reconstruct the name from log data or from `$UsnJrnl`.

### 3.3 Recovery methods

Recovery follows three paths. First, parse allocated records with a tool such as The Sleuth Kit (TSK) and compare with the directory tree reported by the operating system. Second, enumerate not-in-use records and treat each as a candidate deleted file. Third, carve the unallocated portion of the volume for the "FILE" signature and validate each candidate with the fixup array and attribute lengths.

Each path has a different confidence level. Allocated records parsed by two independent tools agree strongly. Not-in-use records with valid fixups are reliable evidence of a former file, but the path may be uncertain. Carved records without a parent reference are weaker because a fragment of an old MFT area can produce a plausible record that no longer corresponds to a real file.

### 3.4 Supported and unsupported conclusions

Supported conclusions include: a record with a valid header and a name existed on the volume; a record number was reused at least once; a file had an alternate data stream with a given name; two records share a parent reference; a file was resident and therefore small enough to fit in one record.

Unsupported conclusions include: a timestamp proves that a person performed an action; a deleted record proves that a file was intentionally hidden; a sequence number proves deliberate anti-forensic behavior; a carved name proves the file existed at a specific date. Timestamps record file system events, not human actions. They can be changed by tools, by clock changes, and by synchronization.

### 3.5 Alternative explanations

A not-in-use record can result from normal deletion, from a failed create, from formatting that left old records, or from a tool that restored a file and left the old record behind. A mismatch between `$STANDARD_INFORMATION` and `$FILE_NAME` timestamps can result from a move between directories, a clock change, a backup restore, or deliberate timestamp manipulation. The examiner must list these alternatives before choosing an interpretation.

### 3.6 Reliability and limitations

The MFT is reliable for inventory when fixups validate and when two tools agree. It is less reliable after a format, after a defragmentation, or on a solid-state drive (SSD) where the TRIM command (a command that tells the drive that blocks are no longer needed) causes the controller to erase physical blocks. On a solid-state drive the MFT area may be erased quickly after deletion. On a spinning disk the old records may persist for weeks.

Another limitation is that the examiner sees the state of the image, not the state of the original system at the time of an event. A forensic image is a snapshot. The MFT changes constantly on a live system, which is why live analysis should be avoided unless volatile evidence justifies it.

### 3.7 Correlation with other sources

MFT findings should be correlated with `$UsnJrnl` records, `$LogFile` transactions, the cluster bitmap, event logs, and file content hashes. A deleted record plus a matching USN (Update Sequence Number) journal entry gives a much stronger timeline than either artifact alone. A record that claims a file was created at a given time should be compared with the system clock recorded in event logs.

---

## 4. Practical Implementation

### 4.1 Tooling overview

The examples below use The Sleuth Kit (TSK), a collection of command-line tools for forensic analysis. Install it on a Linux laboratory system from the distribution package repository, for example `sudo apt install sleuthkit`. Run commands against a verified working copy of a forensic image. All commands in this section are labelled `NOT_TESTED` because they are written as reference syntax and were not executed for this note. Shown output is illustrative, not captured.

### 4.2 Listing allocated and deleted records with fls

`fls` lists file names and records in a file system. The `-r` flag recurses into directories. The `-d` flag lists deleted entries. The `-p` flag shows the full path.

```bash
# Purpose: list allocated and deleted file names from an NTFS image
# Privileges: normal user; read-only access to the working copy
fls -r -p -d /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/fls_all.txt
```

The command reads the image read-only and writes the list to a separate output directory. The `-d` flag shows deleted entries. Expected output is a list with a record number before each path, for example `* 42-128-3: Reports/Q3.txt`. The asterisk marks a deleted entry. The number before the dash is the MFT record number. Interpret this as an observation: the record existed. Do not interpret it as proof of when the deletion occurred.

Common errors include pointing `fls` at the original evidence by mistake, and forgetting that a deleted entry may have no valid parent. The limitation is that `fls` reports what the current MFT says. It does not carve.

### 4.3 Reading a specific record with istat

`istat` prints the metadata of a record, including attributes and data runs.

```bash
# Purpose: inspect MFT record 42 in detail
istat /cases/CASE-0001/working/ntfs.img 42 > /cases/CASE-0001/output/istat_42.txt
```

Expected illustrative output shows the record number, sequence number, flags, the four `$STANDARD_INFORMATION` times, the `$FILE_NAME` times, and the data runs. Interpretation focuses on the difference between the two time sets and on the run list. If the record is marked not in use, the timestamps describe the last state before deletion, not the deletion time itself.

### 4.4 Extracting the raw MFT with icat

MFT record 0 is the `$MFT` file. `icat` extracts the content of a record.

```bash
# Purpose: extract the raw Master File Table for offline parsing
icat /cases/CASE-0001/working/ntfs.img 0 > /cases/CASE-0001/output/MFT_raw.bin
```

The output is the raw sequence of MFT records. A parser can read it record by record. The file may be large. Ensure the output directory has enough space. Never write extracted data back into the evidence directory.

### 4.5 Parsing a record header with Python

The following Python example reads the first 48 bytes of a record and prints the header fields. It uses only the standard library.

```python
# Objective: read and validate an NTFS MFT record header
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

RECORD_SIZE = 1024
image = Path("/cases/CASE-0001/working/ntfs.img")

with image.open("rb") as handle:
    handle.seek(42 * RECORD_SIZE)
    record = handle.read(RECORD_SIZE)

signature = record[0:4]
usa_offset, usa_count = struct.unpack_from("<HH", record, 4)
lsn = struct.unpack_from("<Q", record, 8)[0]
sequence, links = struct.unpack_from("<HH", record, 16)
first_attr, flags = struct.unpack_from("<HH", record, 20)
used, allocated = struct.unpack_from("<II", record, 24)

print("signature:", signature)
print("usa_offset:", usa_offset, "usa_count:", usa_count)
print("lsn:", lsn)
print("sequence:", sequence, "hard_links:", links)
print("first_attribute_offset:", first_attr)
print("flags:", hex(flags))
print("used:", used, "allocated:", allocated)
```

The code opens the working copy in binary read mode, seeks to record 42, and unpacks little-endian fields. The `<` character selects little-endian byte order. `struct.unpack_from` reads fields at fixed offsets. Interpretation: a signature other than `FILE` means the record is corrupt or unused in an unexpected way. A flags value with bit 0 clear means the record is not in use. A used size larger than the allocated size indicates corruption.

Error handling is minimal by design. A production script should check the file length and catch `struct.error`. Evidence-integrity implication: the script never writes to the image. Limitation: the script does not apply fixups, so attribute parsing would need an additional step.

### 4.6 Vendor and open-source tools

On Windows, `fsutil` can query file system information. Tools such as NTFSInfo and MFTView display records in a graphical form. These tools are useful for teaching but should not replace a command-line parser when reproducibility matters. The open-source library `libfsntf` provides a documented parser. An examiner should record tool versions because parsers differ in how they handle name namespaces and timestamps.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A single image may contain millions of MFT records. Manual review is impossible. An examiner writes a script that walks every record, applies fixups, extracts attributes, and writes normalized rows to a database. Each row should include the evidence identifier, record number, sequence number, in-use flag, file name, parent reference, eight timestamps, stream names, and a hash of the raw record. Storing the raw hash lets a reviewer verify that the parser read the bytes correctly.

Automation must preserve the distinction between observation and interpretation. A pipeline should output raw fields first and derived fields in a separate table. A later step can mark a record as "candidate deleted file" based on the in-use flag. That mark is an interpretation and should be labelled as such.

### 5.2 Timeline construction

The MFT provides the highest-density timeline source on a Windows system. Each record contributes up to eight timestamps. A timeline builder normalizes them to Coordinated Universal Time (UTC), records the original timezone offset, and sorts events. The examiner then correlates with `$UsnJrnl` records, event logs, and registry artifacts. Correlation is stronger when the same file appears in multiple sources with consistent file references.

Clock drift is a persistent problem. If the system clock was wrong, every timestamp is shifted. The examiner should look for a known event with an independent time source, such as a network log with a server timestamp, and document the offset. Never state that a timestamp proves when a person acted.

### 5.3 Cross-source correlation

A deleted record with sequence number 5 and parent reference 32 can be compared with a USN journal entry that names the same parent and file. The record gives the file metadata; the journal gives the reason for the change and a USN value that orders it against other changes. `$Bitmap` can show whether the clusters were freed. `$LogFile` can show whether a transaction committed. Together these sources can support a conclusion about the order of events, while still leaving the exact wall-clock time uncertain.

### 5.4 Encrypted and compressed volumes

BitLocker (Microsoft full-volume encryption) encrypts the volume at the block layer. The MFT cannot be parsed until the volume is unlocked or the keys are available. An examiner should acquire the encrypted image, record the protection state, and avoid attempting to decrypt on the original media. NTFS compression changes data runs. A compressed `$DATA` attribute has compression units, and the run list describes compressed extents. Decompression must be done on a working copy.

### 5.5 Anti-forensic indicators

An attacker who understands NTFS may try to hide activity. Indicators include records with all timestamps set to the same value, records with names that do not match the index, a high number of reused sequence numbers, an `$UsnJrnl` that is unexpectedly small or cleared, and `$LogFile` resets. None of these proves anti-forensics by itself. A freshly installed system can show some of the same patterns. The examiner must compare with a baseline and report uncertainty.

### 5.6 Large-scale and research considerations

Enterprises may collect thousands of images. A scalable workflow stores parsed MFT data in a columnar database and uses indexed queries for record numbers, names, and timestamps. Parsers should be versioned and tested against synthetic images with known ground truth. Research in this area focuses on recovering records from heavily fragmented MFTs, validating carved records, and estimating deletion time from allocation state. Uncertainty estimates are more useful than single timestamps.

---

## References

- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [libfsntf](https://github.com/libyal/libfsntf) — Joachim Metz. Accessed 2026-11-27.
- [NTFS-3G](https://www.tuxera.com/community/open-source-ntfs-3g/) — Tuxera. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
