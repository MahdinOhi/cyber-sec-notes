---
title: NTFS File Record Attributes
aliases:
  - NTFS Attribute Types
  - MFT Attributes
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

# NTFS File Record Attributes

> [!info]+ Key idea
>
> Attributes are the typed building blocks inside an MFT record. Each attribute carries a type code, a length, and either a value stored in the record or a run list that maps data to clusters. Reading attributes is how an examiner recovers names, times, streams, and content.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record identifiers, hashes, tool names, versions, timezones, and transfers. Never treat derived output as original evidence.

---

## 1. Fundamentals: Attributes as Typed Metadata

Inside an MFT record, metadata is stored as a sequence of attributes. An attribute is a self-describing block. It begins with a type code that says what the block means, followed by a length that says how big it is. Because each attribute states its own length, a parser can walk from one attribute to the next without external tables. This design is robust against partial corruption and is a major reason NTFS is rich in forensic artifacts.

There are two broad categories of attribute. A resident attribute stores its value directly inside the MFT record. A non-resident attribute stores its value in clusters outside the record and keeps a run list inside the record. Small attributes such as timestamps are always resident. File content may be resident if the file is small, and non-resident otherwise.

Some attributes can be named. A name is a short Unicode string stored in the attribute header. Named `$DATA` attributes are the mechanism behind alternate data streams (ADS). A named stream can hold content that is invisible in a normal directory listing. This is one of the most important hiding places in NTFS.

### 1.1 Why attributes matter in forensics

Attributes determine what can be recovered. `$STANDARD_INFORMATION` and `$FILE_NAME` give eight timestamps. `$DATA` gives content, either resident or mapped by runs. `$ATTRIBUTE_LIST` reveals extension records. `$REPARSE_POINT` reveals links and junctions. `$INDEX_ROOT` and `$INDEX_ALLOCATION` reveal directory contents. `$EA` and `$LOGGED_UTILITY_STREAM` reveal extended metadata used by encryption and utility features.

An examiner who understands attributes can answer questions that tool output alone cannot. For example, a file with two `$FILE_NAME` attributes may have been created in one namespace and accessed in another. A file with four `$DATA` attributes has three alternate streams. A resident `$DATA` attribute means the whole file was once small enough to fit in 1024 bytes.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| Attribute type | Numeric code that identifies the meaning of an attribute |
| Instance | A counter that distinguishes multiple attributes of the same type |
| Resident | Attribute value stored inside the MFT record |
| Non-resident | Attribute value stored outside the MFT record |
| Run list | Mapping from the attribute's virtual clusters to physical clusters |
| Named attribute | Attribute with a name, used for alternate streams |
| Attribute list | Special attribute that lists attributes stored in extension records |
| Compression unit | Group of clusters compressed together in a sparse or compressed file |

### 1.3 A simple example

A 60-byte text file has a resident `$DATA` attribute. The record holds the name, timestamps, and the 60 bytes of text. An examiner can recover the full content from the record even if the data area of the disk is wiped. A 5 megabyte image has a non-resident `$DATA` attribute. The record holds a run list. The pixels live in clusters elsewhere. If those clusters are overwritten, the record still proves that the file existed and gives its name and timestamps, but the content is lost.

Now suppose the same text file has an alternate stream named `notes`. The record contains two `$DATA` attributes. The unnamed one holds the main content. The named one holds the stream content. A directory listing shows only the main file. The examiner must explicitly look for named attributes to find the stream.

---

## 2. Technical Internals: Attribute Structure and Types

### 2.1 Common attribute header

Every attribute begins with a common header. The first 16 bytes are present in both resident and non-resident forms.

| Offset | Field | Size | Meaning |
|---:|---|---:|---|
| 0x00 | Type code | 4 | Identifies the attribute |
| 0x04 | Length | 4 | Total attribute length in bytes |
| 0x08 | Non-resident flag | 1 | Zero for resident, one for non-resident |
| 0x09 | Name length | 1 | Length of the name in Unicode characters |
| 0x0A | Name offset | 2 | Offset of the name from the attribute start |
| 0x0C | Flags | 2 | Compressed, encrypted, or sparse flags |
| 0x0E | Instance | 2 | Unique instance number |

A resident attribute adds the value length at offset 0x10, the value offset at 0x14, and optional indexed and padding flags. The value follows. A non-resident attribute adds the starting virtual cluster, last virtual cluster, data run offset, compression unit, allocated size, real size, and initialized size. The run list appears at the data run offset.

### 2.2 Resident versus non-resident layout

```mermaid
flowchart TD
  ATTR["Attribute"] --> TYPE["Type code and length"]
  TYPE --> FLAG{"Non-resident flag"}
  FLAG -->|No| RES["Resident form"]
  FLAG -->|Yes| NON["Non-resident form"]
  RES --> RVAL["Value length and value offset"]
  RVAL --> RDATA["Value bytes inside record"]
  NON --> CLUSTERS["Starting and last virtual cluster"]
  CLUSTERS --> RUNS["Data run list"]
  RUNS --> PDATA["Value bytes in volume clusters"]
```

The decision is made by NTFS based on size. If the value fits in the remaining record space, NTFS keeps it resident. This is why timestamps and small file contents live in the MFT. If the value grows, NTFS converts the attribute to non-resident and allocates clusters. The conversion leaves the old resident bytes as slack that can sometimes be recovered.

### 2.3 Data run encoding

A data run is a compact list of entries. Each entry has a header byte. The low nibble gives the number of bytes in the offset field. The high nibble gives the number of bytes in the length field. The length field stores the number of clusters in the run. The offset field stores a signed delta from the previous physical cluster. A zero offset field means the run is sparse (a hole that reads as zeros).

Example bytes `21 04 30 08` can be read as follows. The header `0x21` means one offset byte and two length bytes. The next two bytes `04 30` form the little-endian length 0x3004 clusters. The byte `08` is the offset delta. Because this is the first run, the physical starting cluster is 8. A later run with delta `10` would start at cluster 24. The decoder must keep a running total.

Fragmentation produces many runs. A heavily fragmented file can have a run list larger than the record itself, which forces NTFS to move the run list into an extension record. An examiner who reads only the base record will then see no data runs and may wrongly conclude that content is missing.

### 2.4 The main attribute types

| Type | Name | Forensic value |
|---:|---|---|
| 0x10 | `$STANDARD_INFORMATION` | Four timestamps, file flags, owner, security identifier |
| 0x20 | `$ATTRIBUTE_LIST` | References to attributes in extension records |
| 0x30 | `$FILE_NAME` | Name, parent reference, four timestamps, name namespace |
| 0x40 | `$OBJECT_ID` | Unique identifier used by distributed link tracking |
| 0x50 | `$SECURITY_DESCRIPTOR` | Owner, group, and access control entries |
| 0x60 | `$VOLUME_NAME` | Volume label |
| 0x70 | `$VOLUME_INFORMATION` | NTFS version and volume flags |
| 0x80 | `$DATA` | File content or named alternate stream |
| 0x90 | `$INDEX_ROOT` | Small directory index inside the record |
| 0xA0 | `$INDEX_ALLOCATION` | Large directory index in clusters |
| 0xB0 | `$BITMAP` | Allocation bitmap for an index or attribute list |
| 0xC0 | `$REPARSE_POINT` | Junction, symbolic link, or mount point data |
| 0xD0 | `$EA_INFORMATION` | Summary of extended attributes |
| 0xE0 | `$EA` | Extended attribute name and value pairs |
| 0x100 | `$LOGGED_UTILITY_STREAM` | Feature data such as encryption parameters |

### 2.5 Standard information and file name attributes

`$STANDARD_INFORMATION` holds four 64-bit Windows FILETIME values: creation, last modification, master file table change, and last access. FILETIME counts 100-nanosecond intervals since 00:00 Universal Coordinated Time on 1 January 1601. It also holds flags for read-only, hidden, system, archive, temporary, and other states, plus a version, a class identifier, owner identifier, security identifier, and quota information.

`$FILE_NAME` also holds four FILETIME values with the same labels, plus the parent file reference, allocated size, real size, and a namespace value. The namespace can be POSIX, Win32, DOS (8.3 short name), or Win32 and DOS combined. Because the two attributes keep separate timestamps, NTFS files have eight timestamps. The two sets are updated by different operations. A move between directories updates the `$FILE_NAME` set. A content write updates the `$STANDARD_INFORMATION` modification time.

### 2.6 Data attributes and streams

The unnamed `$DATA` attribute holds the main content. Named `$DATA` attributes hold alternate data streams. A stream name is stored in the attribute header. Each stream has its own size, flags, and resident or non-resident state. A stream can be large and fragmented even when the main file is tiny.

ADS is used legitimately by browsers to store zone information (the mark of the web) and by some applications for metadata. Attackers also use ADS to hide payloads because standard directory listings do not show streams. An examiner must enumerate named attributes explicitly. Deleting the main file deletes all its streams, but a carved record may reveal the stream names.

### 2.7 Index attributes and directories

`$INDEX_ROOT` holds a small B-tree in the record. `$INDEX_ALLOCATION` holds a larger B-tree in clusters. `$BITMAP` marks which index entries in the allocation are used. An index entry contains a file reference, the `$FILE_NAME` timestamps, and the file name. These timestamps are a third source of time information, distinct from the two sets in the file's own record.

When a directory is large, NTFS splits the index into fixed-size index blocks. The bitmap tells the parser which blocks are active. Deleting a file may clear an entry without removing its bytes. Carving index blocks can recover names even when the file's MFT record has been overwritten.

### 2.8 Reparse points and extended attributes

`$REPARSE_POINT` stores data that redirects file system calls. It is used for directory junctions, symbolic links, and mounted volumes. The attribute begins with a tag identifier that indicates the type. An examiner who sees a reparse point should resolve the target before concluding where a file lives.

`$EA` and `$EA_INFORMATION` hold extended attributes, which are name and value pairs used by legacy Windows features and by some network protocols. `$LOGGED_UTILITY_STREAM` holds feature-specific data such as encryption parameters. These attributes are less common but can carry important context.

---

## 3. Forensic Analysis of Attributes

### 3.1 Observable evidence

An examiner can observe the attribute type codes, lengths, flags, instance numbers, names, resident values, non-resident sizes, and run lists. From these the examiner can derive the file name namespaces, eight timestamps, stream names, file flags, index entries, and data locations. All of these are observations about the working copy.

### 3.2 Artifact creation and storage

Attributes are written when a file is created or changed. `$STANDARD_INFORMATION` is updated on most content and metadata changes. `$FILE_NAME` is updated on rename and on some move operations. `$DATA` grows when content is written. New streams create new `$DATA` attributes. Index attributes change when a directory is modified. Deletion does not erase attributes; it changes record and index state.

Because attributes carry their own lengths, an examiner can recover a partial attribute chain. If the last attribute is truncated, earlier attributes remain readable. This is valuable in damaged images.

### 3.3 Recovery methods

Recovery begins with walking the attribute chain from the first attribute offset until the used size is reached. Each step validates the type code and length. Resident values are copied directly. Non-resident values are reconstructed by decoding run lists. Named attributes are listed separately.

For deleted files, the examiner reads attributes from not-in-use records. For missing records, the examiner carves index blocks for names and `$LogFile` for attribute bytes. Streams are recovered by decoding named `$DATA` attributes. Resident content is recovered even when data clusters are overwritten.

### 3.4 Supported conclusions

A resident `$DATA` attribute supports the conclusion that the file was small at the time the attribute was written. A named `$DATA` attribute supports the conclusion that an alternate stream existed. Two `$FILE_NAME` attributes support the conclusion that more than one namespace was in use. A run list with a zero offset entry supports the conclusion that the file had a sparse region. A `$REPARSE_POINT` supports the conclusion that the object redirected access.

### 3.5 Unsupported conclusions

Attributes do not prove who changed a file or when a person acted. A `$FILE_NAME` timestamp does not reliably give the original creation time after a move. A resident value does not prove the file was never larger. A run list does not prove that the referenced clusters still hold the original content. A named stream does not prove malicious intent.

### 3.6 Alternative explanations

A named `$DATA` attribute may be a browser mark-of-the-web record rather than a hidden payload. A sparse run may be normal for a database file. A `$REPARSE_POINT` may be a legitimate application redirect. A mismatch between the two timestamp sets may come from a backup restore or a synchronization tool. Each alternative should be checked against file content and other logs.

### 3.7 Reliability and limitations

Attribute parsing is reliable when lengths are consistent and fixups validate. It is limited by attribute overflow into extension records and by overwriting. Some tools silently skip unknown attribute types. An examiner should use a parser that reports unknown types rather than discarding them. Another limitation is the mark-of-the-web stream, which may be removed by normal file operations.

### 3.8 Correlation

Attribute findings should be correlated with `$UsnJrnl` change reasons, directory index entries, and file hashes. A stream name combined with a USN entry gives a strong picture of a file modification. Timestamps from the two sets should be compared with event logs and with the system timezone setting. The examiner should document the timezone because FILETIME is stored in Coordinated Universal Time but displayed in local time by many tools.

---

## 4. Practical Implementation

### 4.1 Tools

The Sleuth Kit provides `istat` for attributes and `icat` for content. Windows Sysinternals tools such as streams can list alternate data streams on a live system, but live analysis changes evidence and should be avoided when a forensic image exists. The examples below use a working copy. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Listing attributes with istat

```bash
# Purpose: display all attributes of one MFT record
istat /cases/CASE-0001/working/ntfs.img 42 > /cases/CASE-0001/output/istat_42.txt
```

Expected illustrative output includes resident `$STANDARD_INFORMATION` with four times, `$FILE_NAME` with four times and a parent reference, and `$DATA` with either resident bytes or a run list. Interpretation: compare the two time sets. A difference suggests a move, a restore, or manipulation. The name namespace field explains which name a tool is showing.

Errors include using the wrong image offset and reading a record that is an extension rather than a base record. Limitation: `istat` does not decode every possible feature attribute in detail.

### 4.3 Extracting a named stream with icat

```bash
# Purpose: extract a named alternate data stream from a record
icat -n notes /cases/CASE-0001/working/ntfs.img 42 > /cases/CASE-0001/output/stream_notes.bin
```

The `-n` flag selects a named stream. The output is the raw stream content. Interpretation requires hashing the output and comparing with known files. Errors include a wrong stream name, which produces an empty or missing output. Limitation: `icat` cannot recover a stream whose run list is damaged.

### 4.4 Parsing the attribute chain with Python

```python
# Objective: walk attributes in an MFT record and print type and size
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ntfs.img")
RECORD_SIZE = 1024
TARGET_RECORD = 42

with IMAGE.open("rb") as handle:
    handle.seek(TARGET_RECORD * RECORD_SIZE)
    record = handle.read(RECORD_SIZE)

first_attr = struct.unpack_from("<H", record, 20)[0]
used = struct.unpack_from("<I", record, 24)[0]
offset = first_attr

while offset + 16 <= used:
    attr_type, attr_len = struct.unpack_from("<II", record, offset)
    if attr_len < 16 or offset + attr_len > used:
        print("invalid_attribute_length at", offset)
        break
    non_resident = record[offset + 8]
    name_len = record[offset + 9]
    name_off = struct.unpack_from("<H", record, offset + 10)[0]
    instance = struct.unpack_from("<H", record, offset + 14)[0]
    name = ""
    if name_len and offset + name_off + 2 * name_len <= offset + attr_len:
        raw_name = record[offset + name_off:offset + name_off + 2 * name_len]
        name = raw_name.decode("utf-16-le", errors="replace")
    print(hex(attr_type), "length", attr_len, "non_resident", non_resident,
          "name", repr(name), "instance", instance)
    if attr_type == 0xFFFFFFFF:
        break
    offset += attr_len
```

The script reads the first attribute offset and used size from the header. It loops through attributes, reading type, length, resident flag, name length, name offset, and instance. It decodes the name as little-endian Unicode. The loop stops at an invalid length or at the end marker. Interpretation: a type of 0x80 with a nonempty name is an alternate stream. A non-resident flag of one means data lives in clusters.

Error handling uses a replace strategy for name decoding so that a damaged name does not stop the parser. Evidence integrity: the image is read only. Limitation: the script does not decode run lists or timestamps.

### 4.5 Decoding a run list

```python
# Objective: decode a non-resident data run list into cluster extents
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct

RUN = bytes.fromhex("21 04 30 08 21 10 00 18 00")

def decode_runs(data):
    pos = 0
    current = 0
    extents = []
    while pos < len(data) and data[pos] != 0:
        header = data[pos]
        pos += 1
        size_bytes = header & 0x0F
        len_bytes = (header >> 4) & 0x0F
        if size_bytes == 0 or len_bytes == 0:
            break
        delta = int.from_bytes(data[pos:pos + size_bytes], "little", signed=True)
        pos += size_bytes
        count = int.from_bytes(data[pos:pos + len_bytes], "little", signed=False)
        pos += len_bytes
        current += delta
        extents.append((current, count))
    return extents

for start, count in decode_runs(RUN):
    print("physical_start", start, "cluster_count", count)
```

The function reads the header nibble pair, then the offset delta, then the run length. It adds the delta to a running cluster position. A zero header ends the list. Interpretation: each pair gives a physical start and a cluster count. If the disk is 4096 bytes per cluster, multiply both by 4096 to get byte offsets.

Limitation: sparse runs have a zero size field and are represented as holes. The example data is synthetic and illustrative, not captured evidence.

---

## 5. Advanced Analysis

### 5.1 Automating attribute extraction

A large examination needs a normalized attribute table. Each row should carry the case identifier, record number, sequence number, attribute type, instance, name, resident flag, value length, and a hash of the raw attribute bytes. Separate tables should hold timestamps and run extents. Keeping raw hashes lets a reviewer verify parsing without re-reading the image.

Automation should preserve unknown attribute types. A parser that records type codes it does not understand is more useful than one that skips them. Unknown types can reveal vendor-specific features or deliberately crafted data.

### 5.2 Timeline and stream analysis

Each file contributes up to eight timestamps plus index timestamps. A timeline builder must label the source of each time. Stream analysis lists every named `$DATA` attribute with its size and hash. Streams with executable content or unusual names deserve review. The mark-of-the-web stream is a common legitimate stream; its absence on a downloaded file may indicate removal.

### 5.3 Cross-source correlation

Attribute data should be joined with `$UsnJrnl` change reasons. A USN entry that records a rename should match a change in `$FILE_NAME`. A USN entry that records a write should match a change in `$STANDARD_INFORMATION` modification time. The file reference is the join key. Any mismatch should be reported as an observation with alternatives, not forced into a narrative.

### 5.4 Encrypted and compressed attributes

Encrypted File System (EFS) files use `$LOGGED_UTILITY_STREAM` and an encrypted `$DATA` attribute. The raw attribute bytes do not contain plaintext. BitLocker encrypts the entire volume so no attribute can be read without keys. NTFS compression and sparse files change run lists. A compressed file stores data in compression units. An examiner should not equate allocated size with logical size for such files.

### 5.5 Anti-forensic indicators

Indicators include files with renamed or unusual streams, timestamps that are all identical to a round value, attributes with inconsistent lengths, and run lists that point into unusual areas. These can also arise from legitimate tools. A backup program may create many streams. A formatting tool may leave unusual attribute remnants. The examiner needs a baseline and should avoid claiming intent from attribute shape alone.

### 5.6 Research and emerging work

Research in this area focuses on recovering attribute values from `$LogFile` transactions, decoding feature-specific utility streams, and validating run lists after partial overwrites. New Windows features add new utility streams, so reference tables need regular review. Deterministic parsing should remain the default. Statistical classification can help triage large sets but must not be presented as proof.

---

### Worked Example: Walking a Small Record

Imagine a 1024-byte record whose first attribute offset is 56 and whose used size is 440 bytes. The examiner reads the first 16 bytes at offset 56. The type code is `0x10` and the length is 96 bytes. The non-resident flag is zero. The name length is zero. This is `$STANDARD_INFORMATION`, resident, with a value length of 72 bytes at offset 16 from the attribute start. The value begins at the value offset, and its first four 64-bit fields are the creation, modification, MFT change, and access times.

The next attribute begins at offset 56 + 96 = 152. Its type is `0x30` and its length is 120 bytes. It is `$FILE_NAME`. Its value contains the parent file reference, four more timestamps, the allocated and real sizes, and the name. Because the name has both Win32 and DOS forms, this record may contain a second `$FILE_NAME` attribute. The examiner must read both and report both names, not choose the shorter one.

The third attribute begins at offset 272. Its type is `0x80`, the length is 88 bytes, and the non-resident flag is zero. The name length is zero, so this is the main `$DATA` attribute. The value length might be 40 bytes. The file content is therefore resident in the MFT record. The examiner can recover the full 40 bytes from the record even if every data cluster on the volume is overwritten.

A fourth attribute might have type `0x80` with a name length of five characters. That is an alternate data stream. Its value length or run list is independent of the main stream. The examiner records its name, size, and hash separately. A file with two `$DATA` attributes is not two files. It is one object with two data forks.

The walk stops when the attribute type is `0xFFFFFFFF`, the end marker, or when the offset reaches the used size. A parser that continues past the used size will read slack and may report a false attribute. A parser that stops before the end marker will miss later streams. Both errors are common in tools that do not validate lengths.

The examiner now has a concrete picture. The record has two timestamp sets, a resident main stream, and a named stream. The observations support the conclusion that a small file with an alternate stream existed. They do not support a conclusion about who created the stream or when a person accessed it. The timestamps record file system events and depend on the clock.

### When Attributes Do Not Fit

If a file has many streams or a long run list, the base record may overflow. NTFS creates extension records and writes an `$ATTRIBUTE_LIST` in the base record. The list contains the type, length, instance, and file reference of each attribute stored elsewhere. An examiner who reads only the base record will see an `$ATTRIBUTE_LIST` but may not see the streams. The correct step is to follow each reference and parse the extension record.

A related case is a large directory. Its `$INDEX_ROOT` may hold only a few entries, while `$INDEX_ALLOCATION` holds the rest in clusters. The `$BITMAP` attribute marks which index blocks are active. Deleting a directory entry may clear a bit without erasing the name bytes. Carving index blocks can therefore recover names that no longer appear in the active tree.

## References

- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [libfsntf](https://github.com/libyal/libfsntf) — Joachim Metz. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [FILETIME structure](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) — Microsoft Learn. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
