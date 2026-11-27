---
title: MFT Records
aliases:
  - NTFS File Records
  - MFT Entry Structure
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

# MFT Records

> [!info]+ Key idea
>
> An MFT record is the fixed-size container that NTFS uses to hold all metadata about one file or directory. Learning its header, flags, and reuse behaviour lets an examiner tell an active file from a deleted one and a genuine record from a carved fragment.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record identifiers, hashes, tool names, versions, timezones, and transfers. Never write derived output into the evidence directory.

---

## 1. Fundamentals: The Record as a Container

The Master File Table (MFT) is a table of records. Each record has the same size, usually 1024 bytes. NTFS assigns one record to every file and directory. The record holds the object's name, timestamps, security information, flags, and either the content itself or a map to where the content lives. Two files never share a base record, although one file can use several records when its metadata is too large for a single container.

Think of a record as a form with a header and a list of typed boxes. The header says whether the form is valid and how to read it. The boxes are attributes (typed blocks of metadata). Some boxes are small enough to hold a value directly. Others hold only a pointer to data elsewhere. The record has unused space at the end. That unused space is not erased when a file is deleted, so old attribute bytes can remain.

The record number is its index in the table. Record 0 is `$MFT`, record 1 is `$MFTMirr`, and records 0 through 15 are reserved for system files. User files usually begin at record 16. A file reference is an 8-byte value made from the 48-bit record number and the 16-bit sequence number. Directory index entries use file references, not plain record numbers.

### 1.1 Why fixed-size records matter

Fixed size is a design choice with practical results. Because every record is 1024 bytes, a tool can read record number N by seeking to byte N multiplied by 1024. No index is needed. The trade-off is that a record can overflow. NTFS handles overflow with extension records linked through `$ATTRIBUTE_LIST`. A large directory with thousands of files can have a short base record and many extension records.

Fixed size also creates slack. If a record uses only 600 bytes, the remaining 424 bytes may contain remnants of an earlier attribute. An examiner who parses only the "used size" field will miss these remnants. An examiner who carves the full 1024 bytes may find an older file name. Both views are valid observations at different levels.

### 1.2 Basic terminology

| Term | Meaning |
|---|---|
| Record number | Index of the record in the MFT |
| Sequence number | Counter incremented each time the record is reused |
| In-use flag | Bit in the header that marks the record as allocated |
| Directory flag | Bit in the header that marks the record as a directory |
| Base record | The primary record that owns the file's name |
| Extension record | An extra record that holds overflow attributes |
| Fixup | Protection against torn writes using an update sequence array |
| File reference | Record number plus sequence number, stored in 8 bytes |
| Unallocated record | A record whose in-use flag is clear |

### 1.3 A simple example

A user creates a folder and a small note inside it. NTFS allocates record 40 for the folder and record 41 for the note. The note's record is marked in use and not a directory. Its `$FILE_NAME` attribute stores the parent reference 40. Later the user deletes the note. NTFS clears the in-use bit in record 41, removes the index entry from record 40, and frees the note's clusters. The name, timestamps, and content may remain in record 41. A tool that reads only allocated records will not show the note. A tool that reads all records will show it as deleted.

Later the user creates a new file. NTFS may reuse record 41. It increments the sequence number from 1 to 2 and writes new attributes over the old ones. The old name may survive in the unused tail of the record. The sequence number now tells the examiner that at least two different objects used this slot.

---

## 2. Technical Internals: Record Structure and Behaviour

### 2.1 Anatomy of a record

The diagram below shows how a record is organized and how it relates to other records.

```mermaid
flowchart TD
  REC["MFT record 1024 bytes"] --> HDR["Header"]
  REC --> ATTRS["Attribute area"]
  REC --> TAIL["Unused tail"]
  HDR --> SIG["Signature FILE or BAAD"]
  HDR --> FIX["Fixup array"]
  HDR --> SEQ["Sequence number"]
  HDR --> FLAGS["In-use and directory flags"]
  ATTRS --> SI["Standard information"]
  ATTRS --> FN["File name"]
  ATTRS --> DATA["Data attribute"]
  ATTRS --> ALIST["Attribute list"]
  ALIST --> EXT["Extension record"]
  TAIL --> REM["Possible remnants"]
```

The header controls interpretation. The attribute area holds typed metadata. The unused tail can hold remnants of earlier content. The attribute list, when present, points to extension records. Each part has a different forensic value.

### 2.2 Header fields in detail

The first 48 bytes of a record contain the header. The exact offsets are stable enough that a parser can rely on them.

| Field | Offset | Size | Meaning |
|---|---:|---:|---|
| Signature | 0x00 | 4 | `FILE` for a normal record, `BAAD` for a record the operating system marked bad |
| Fixup offset | 0x04 | 2 | Byte offset of the update sequence array |
| Fixup count | 0x06 | 2 | Number of sectors protected, normally 2 for a 1024-byte record |
| Log sequence number | 0x08 | 8 | Identifier of the last `$LogFile` transaction that changed the record |
| Sequence number | 0x10 | 2 | Incremented on reuse |
| Link count | 0x12 | 2 | Number of directory entries referencing the record |
| First attribute offset | 0x14 | 2 | Where the attribute list begins |
| Flags | 0x16 | 2 | Bit 0 in use, bit 1 directory |
| Used size | 0x18 | 4 | Bytes used inside the record |
| Allocated size | 0x1C | 4 | Full record size |
| Base reference | 0x20 | 8 | File reference of the base record, zero for a base record |
| Next instance | 0x28 | 2 | Next attribute instance number |

A parser should validate the signature before reading anything else. A `BAAD` signature means NTFS detected an error and marked the record unusable. It does not mean the bytes are useless. A `BAAD` record may still contain a readable name and timestamps. The examiner should record that the operating system rejected it.

The used size is rounded up to an 8-byte boundary. It should not exceed the allocated size. If it does, the record is corrupt or the parser used the wrong record size. Record size comes from the boot sector, not from an assumption.

### 2.3 Fixups in detail

NTFS writes records in 512-byte sectors. The last two bytes of each sector are overwritten with a fixup value, and the original bytes are saved in the fixup array. A 1024-byte record has two sectors, so the fixup count is normally two plus one for the array itself. The array begins with the fixup value followed by the original two bytes of each sector.

A parser performs three steps. First, it reads the fixup value from the array. Second, it checks that the last two bytes of each 512-byte sector equal that value. Third, it replaces those bytes with the saved originals. If a check fails, the record may be torn or carved from a partially overwritten area. The examiner should record the failure rather than silently repairing it.

Fixups matter when carving. A carved record that starts at the wrong offset will usually fail the fixup check and will not show `FILE` at byte zero. A carved record that passes fixups is strong evidence of a real NTFS record. It is not proof that the record is current, because old records can persist for a long time.

### 2.4 The in-use flag and deletion

Deletion in NTFS is a state change, not an erasure. NTFS clears bit 0 of the flags field. It also updates the parent directory index, frees clusters in `$Bitmap`, and writes a change record to `$UsnJrnl`. The attribute bytes in the record usually remain. The timestamps in `$STANDARD_INFORMATION` are not updated to the deletion time. This is a frequent misconception. The deletion time is not stored in the record itself. It may be inferred from `$UsnJrnl` or from the MFT change time if the corresponding log transaction can be identified.

An examiner should distinguish three states:

1. Allocated record with matching index entry: the file exists now.
2. Not-in-use record with valid attributes: the file existed and was removed.
3. Carved record fragment with no live position: data once existed, but its context is uncertain.

### 2.5 Sequence numbers and reuse

NTFS increments the sequence number when a record is freed for reuse. The increment breaks stale file references. If an old directory entry still pointed to record 41 with sequence number 1, and record 41 now holds sequence number 2, the operating system treats the reference as invalid. This protects against accidental confusion.

For the examiner, the sequence number is a reuse counter. A high value does not reveal how many times the file was deleted, because the counter also changes on some allocation paths and on volume maintenance. It does show that the slot has been recycled. A record with sequence number 1 has probably not been reused since the volume was created. This is a useful but limited indicator.

### 2.6 Base records and extension records

When a file has many attributes, NTFS creates extension records. The base record contains the `$FILE_NAME` attribute and an `$ATTRIBUTE_LIST`. Each extension record has a base file reference pointing back to the base record. Its header has the in-use flag set and may show a different sequence number if it was reused independently.

Extension records are common for large directories, files with many alternate data streams, and files with many fragments. An examiner who finds a record with no `$FILE_NAME` attribute should check the base reference. If the value is zero, the record may be an orphan created by carving. If it is nonzero, follow it.

### 2.7 Record allocation strategy

NTFS keeps a bitmap of MFT records inside `$MFT` itself. When a new file needs a record, NTFS looks for a free slot. Small deleted records may be reused quickly. Fragments of old records are therefore most likely to survive on volumes with many records and low creation rates. On a busy system, deleted records are overwritten within hours or days.

The MFT grows in fixed chunks. NTFS reserves a contiguous area near the beginning of the volume. When that area fills, it allocates more space wherever it can. Heavy fragmentation can scatter records across the disk. A carved record from a fragmented MFT can be physically far from its parent directory record.

### 2.8 Record types and special cases

Not every record describes a visible file. System records 0 through 15 describe metadata files. Some records describe index entries, reparse points (objects that redirect file system calls), or encrypted files. A directory record has the directory flag set and contains `$INDEX_ROOT`. A deleted directory keeps the directory flag, so a not-in-use record with that flag is a candidate deleted folder.

A record can contain more than one `$FILE_NAME` attribute. NTFS keeps a Win32 name and a POSIX name in some cases. Both names appear in the same record. The examiner should report both and avoid choosing one without evidence.

---

## 3. Forensic Analysis of Records

### 3.1 Observable evidence

From a single record an examiner can observe the signature, fixup validity, sequence number, link count, flags, used and allocated size, base reference, attribute types, name attributes, timestamps, and resident or non-resident data. These are observations. They do not by themselves explain how the record reached its state.

### 3.2 How record artifacts are created

Creation allocates a record, writes the header, adds `$STANDARD_INFORMATION` and `$FILE_NAME`, and adds an index entry in the parent directory. Modification updates timestamps and may add data runs. Renaming changes the `$FILE_NAME` attribute and the index entry. Deletion clears the in-use flag and removes index status. Reuse increments the sequence number and overwrites attributes.

The record is therefore a layered artifact. Older bytes survive in unused space. A parser that reads only the current attribute chain sees the latest layer. A carver that reads the full record may see older layers.

### 3.3 Recovery methods

Recovery starts with enumeration. A tool reads every record position and classifies it by flag. Allocated records become the current inventory. Not-in-use records become deletion candidates. Each candidate is validated by signature, fixup, used size, and at least one name attribute. Validation reduces false positives from random bytes that spell `FILE`.

The second method is carving. The examiner searches unallocated areas for the `FILE` signature at 1024-byte boundaries or at arbitrary offsets. Arbitrary offsets allow fragmented or shifted MFT copies. Each candidate is validated as above. Carving is slower but finds records outside the live MFT area.

The third method is log-assisted recovery. `$LogFile` may contain the original attribute bytes of a deleted record. `$UsnJrnl` may contain the file name and parent reference. These sources can fill gaps in a carved record.

### 3.4 Supported conclusions

A valid record supports the conclusion that an object with that name and those metadata values existed on the volume. A cleared in-use flag supports the conclusion that NTFS no longer treats the record as allocated. A nonzero base reference supports the conclusion that the record is an extension of another record. A sequence number above one supports the conclusion that the slot was reused at least once. A failed fixup supports the conclusion that the bytes are damaged or misaligned.

### 3.5 Unsupported conclusions

A record does not prove when a person created, opened, or deleted a file. It does not prove who performed an action. It does not prove that deletion was intentional. It does not prove that a file name in a carved record was the final name. It does not prove that a file's content is intact just because its data runs are present.

### 3.6 Alternative explanations

A not-in-use record can come from deletion, a failed create, a moved file whose old record was released, or a restored image that preserved old bytes. A `BAAD` signature can come from a disk error, a crash, or deliberate manipulation. A name in the unused tail can come from an earlier file in the same slot, not from the current object. A high sequence number can come from normal churn rather than an attempt to hide data.

### 3.7 Reliability and limitations

Record parsing is reliable when the signature and fixups validate and when two independent tools produce the same fields. It is limited by overwriting. On solid-state drives, TRIM can cause the controller to discard pages quickly, so deleted records may not survive. On spinning disks, survival depends on activity after deletion. The examiner should state the acquisition method and the storage medium when reporting recovery results.

### 3.8 Correlation

Record findings should be compared with `$UsnJrnl`, `$LogFile`, `$Bitmap`, directory index entries, and file content. A record with a parent reference can be placed in a directory tree. A USN entry with the same file reference can date the change. A cluster bitmap can show whether the file's clusters were reused. Correlation is what turns a recovered record into a useful finding.

---

## 4. Practical Implementation

### 4.1 Environment and tools

Use a Linux laboratory system with The Sleuth Kit installed. Work on a verified copy of a forensic image. The commands below are reference syntax. Validation status for all code in this section is `NOT_TESTED`. Output shown is illustrative and must not be treated as captured evidence.

### 4.2 Enumerating every record with a Python script

The following script walks record positions, checks the signature and fixups, and writes a comma-separated report. It reads only.

```python
# Objective: classify MFT records by signature, flag, and sequence number
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import csv
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ntfs.img")
OUTPUT = Path("/cases/CASE-0001/output/records.csv")
RECORD_SIZE = 1024

rows = []
with IMAGE.open("rb") as handle:
    index = 0
    while True:
        handle.seek(index * RECORD_SIZE)
        raw = handle.read(RECORD_SIZE)
        if len(raw) < RECORD_SIZE:
            break
        if raw[0:4] not in (b"FILE", b"BAAD"):
            index += 1
            continue
        usa_off, usa_cnt = struct.unpack_from("<HH", raw, 4)
        fixup_ok = True
        if 0 < usa_off < RECORD_SIZE and usa_cnt >= 2:
            fixup_value = struct.unpack_from("<H", raw, usa_off)[0]
            for sector in range(usa_cnt - 1):
                tail = 512 * (sector + 1) - 2
                if tail + 2 <= RECORD_SIZE:
                    if struct.unpack_from("<H", raw, tail)[0] != fixup_value:
                        fixup_ok = False
        seq = struct.unpack_from("<H", raw, 16)[0]
        flags = struct.unpack_from("<H", raw, 22)[0]
        rows.append([index, raw[0:4].decode("ascii"), seq, flags & 1,
                     (flags >> 1) & 1, fixup_ok])
        index += 1

with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["record", "signature", "sequence", "in_use",
                     "directory", "fixup_ok"])
    writer.writerows(rows)

print("records_written:", len(rows))
```

The loop reads 1024 bytes at each position until the image ends. It skips positions without a valid signature. It validates fixups by comparing the fixup value with the last two bytes of each 512-byte sector. It extracts the sequence number and flags, then writes a CSV. Interpretation: a row with `in_use` equal to zero is a deletion candidate. A row with `fixup_ok` false needs manual review.

Error handling is intentionally simple. A production script should catch short reads, validate the record size from the boot sector, and handle large images with a progress counter. Evidence integrity: the image is opened read-only and the report goes to a separate output directory. Limitation: the script does not parse attributes or name namespaces.

### 4.3 Using fls and istat together

```bash
# Purpose: create a name inventory including deleted entries
fls -r -p -d /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/fls_all.txt

# Purpose: inspect one candidate record
istat /cases/CASE-0001/working/ntfs.img 41 > /cases/CASE-0001/output/istat_41.txt
```

`fls` produces names and record numbers. `istat` prints the header and attributes of a chosen record. Compare the two. If `fls` reports record 41 as deleted and `istat` shows a cleared in-use flag, the observations agree. If they disagree, record the discrepancy as a limitation rather than choosing one tool.

Common errors include running `fls` on the original image, using the wrong record size, and assuming that `istat` deletion time equals file deletion time. The limitation is that these tools reflect the parsed MFT state, not historical truth.

### 4.4 Validating a carved record

```bash
# Purpose: carve FILE-signature records from the unallocated area
grep -aob 'FILE' /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/file_hits.txt
```

The `grep` command with `-a` treats binary data as text and `-b` prints byte offsets. Expected output is a list of offsets. Most offsets will be false positives. Validation requires checking the fixup array and attribute chain at each offset. `grep` is a screening tool, not a carver. The forensic relevance is that it finds candidates cheaply; the limitation is a high false-positive rate.

---

## 5. Advanced Analysis

### 5.1 Automating record validation

A mature pipeline separates screening, validation, and interpretation. Screening finds candidate offsets. Validation checks signature, fixups, used size, attribute lengths, and name structure. Interpretation assigns labels such as "allocated file," "deleted file," "directory," or "uncertain fragment." Each stage writes its own output so a reviewer can audit the decision.

A useful technique is to hash the raw 1024 bytes of every candidate. Identical hashes show duplicate records, which can occur when an MFT copy exists in unallocated space. Deduplication reduces workload and reveals backup copies of the MFT.

### 5.2 Record-level timelines

Each record contributes timestamps from two attributes. A timeline builder should keep them separate and label the source. A `$FILE_NAME` timestamp often changes on a move between directories. A `$STANDARD_INFORMATION` timestamp is more easily changed with user tools. When the two disagree, the disagreement is itself an artifact worth reporting.

Record-level timelines can be built for thousands of records and sorted by timestamp. The examiner then filters for records that are not in use. These show files that once existed. Correlation with `$UsnJrnl` can add the change reason, which helps distinguish a create from a rename.

### 5.3 Cross-source correlation

Record number and sequence number form a file reference. USN journal entries, log transactions, and directory index entries all use file references. Joining on this key is the most reliable correlation method available in NTFS. The examiner should normalize the file reference to a consistent string format before joining. Mismatches can arise from endianness or from tools that print only the record number.

### 5.4 Encrypted and damaged images

BitLocker protects the whole volume, so record parsing requires an unlocked volume or recovered keys. The encrypted image should be acquired and hashed before any decryption attempt. A damaged image with bad sectors may yield records with failed fixups. A parser should continue past bad records and log the offsets. Partial parsing is better than stopping at the first error.

### 5.5 Anti-forensic indicators

An attacker may zero the in-use flags, clear unused record space, or overwrite the MFT area. Indicators include a large number of records with no attributes, an MFT area that is mostly zero bytes, a sequence number pattern that is unnaturally uniform, and a mismatch between the directory tree and the record inventory. These indicators require a baseline. A newly formatted volume also has many empty records. Report the observation and the alternative explanations.

### 5.6 Research and emerging techniques

Current research examines MFT record recovery from solid-state drives where TRIM limits survival, reconstruction of fragmented MFTs from log data, and statistical estimation of record age from allocation state. Machine-learning approaches have been proposed for classifying carved records, but they need labeled ground truth and should not replace structural validation. The examiner should prefer deterministic validation and use statistical methods only as a triage aid.

---

### Worked Example: Tracing a Reused Record

Consider record 55 on a working copy. The header shows signature `FILE`, sequence number 4, flags `0x00`, a used size of 512 bytes, and a base reference of zero. The attribute chain contains `$STANDARD_INFORMATION` and `$FILE_NAME`. The name in `$FILE_NAME` is `present.txt`. The in-use bit is clear. These are observations. The interpretation is that the record is not allocated and that the slot has been reused at least three times, because the sequence number is 4.

The examiner then searches unallocated space and finds a second copy of record 55 at another offset. This copy has sequence number 3 and the name `secret.txt`. Its fixups validate. Its base reference is also zero. The carved copy is an older version of the same slot. The sequence numbers order the two versions. The examiner can conclude that the slot once held `secret.txt` and later held `present.txt`. This conclusion is strong only if both copies occupy the same physical record position in the MFT area, or if the carved copy matches the expected layout from the boot sector.

Now suppose the carved copy has sequence number 3 but a different parent reference. The examiner cannot place it in the same directory tree. The name and timestamps still show that an object with that name existed. The path stays uncertain. The report should say that the parent reference could not be resolved rather than guessing a location.

A third possibility is a carved copy with a valid signature but failed fixups. This is a candidate only. The examiner should record the failed sectors and look for a matching name in `$UsnJrnl` or in an index block. A name confirmed by two sources is more reliable than a name from a single damaged record.

This example shows why the examiner should collect four fields before interpreting a record: signature, fixups, sequence number, and flags. Each field answers a different question. The signature says whether the bytes look like a record. The fixups say whether the record was written cleanly. The sequence number says whether the slot was reused. The flags say whether the record is allocated. Missing any one of them weakens the conclusion.

### Common Mistakes in Record Analysis

The first mistake is to assume that record 16 is the first user file on every volume. Some volumes reserve more system records. The first user inode or record should be read from the volume metadata. The second mistake is to assume that a `BAAD` signature means the bytes are useless. A `BAAD` record may still hold a readable name. The third mistake is to treat the used size as the total stored data. Bytes beyond the used size may contain remnants of earlier attributes.

A fourth mistake is to ignore extension records. A record with no `$FILE_NAME` may be an extension whose name lives in the base record. A fifth mistake is to assume that two tools agree. Tools differ in how they show name namespaces and how they handle fixups. Record the tool name and version for every observation.

## References

- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [libfsntf](https://github.com/libyal/libfsntf) — Joachim Metz. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
