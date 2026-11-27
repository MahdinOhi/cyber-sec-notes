---
title: LogFile and USNJrnl
aliases:
  - NTFS $LogFile
  - NTFS $UsnJrnl
  - NTFS Change Journal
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

# LogFile and USNJrnl

> [!info]+ Key idea
>
> `$LogFile` records low-level NTFS metadata transactions, while `$UsnJrnl` records high-level file changes with reasons such as create, rename, or delete. Together they provide an ordered history that is often more useful than timestamps alone.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Do not query or change a live journal on original media. Reading a journal through the operating system can update metadata.

---

## 1. Fundamentals: Two Logs for Two Purposes

NTFS keeps two different logs. The first, `$LogFile`, is a transaction log used by the file system itself to survive crashes. It records the low-level operations that change metadata, such as updating an MFT record or an index block. The second, `$UsnJrnl`, is the Update Sequence Number journal. It records user-visible file changes and the reason for each change. Both are files inside NTFS, and both are readable from a forensic image.

The distinction is important. `$LogFile` is internal and complex. It tells the file system how to redo or undo an operation. `$UsnJrnl` is simpler and designed for applications such as search indexing and backup software. It tells an application that a file changed and why. For an examiner, `$UsnJrnl` is usually the first choice because it is easier to parse and gives readable names. `$LogFile` becomes valuable when the USN journal is disabled, cleared, or wrapped.

### 1.1 Why two logs exist

A file system must keep its own structure consistent after a power loss. NTFS marks a transaction start, writes the new metadata, and marks the transaction committed. If a crash happens before the commit, the recovery process undoes the partial change. If the crash happens after the commit, recovery redoes it. This is the job of `$LogFile`.

Applications need a different view. A backup program does not want to parse transaction records. It wants a list of files that changed since a given sequence number. `$UsnJrnl` provides that list with a monotonically increasing number, a timestamp, and reason flags.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| LSN | Log Sequence Number, the identifier of a `$LogFile` record |
| USN | Update Sequence Number, the identifier of a `$UsnJrnl` record |
| Redo | Reapplying a committed change during recovery |
| Undo | Reversing an uncommitted change during recovery |
| Journal wrap | Condition where the journal fills before entries are consumed |
| Reason flag | Bitmask that says why a USN record was written |
| `$J` | The data stream of `$UsnJrnl` that holds change records |
| `$Max` | The metadata stream of `$UsnJrnl` that holds journal limits |

### 1.3 A simple example

A user renames a file. NTFS writes an index update and a `$FILE_NAME` attribute change. `$LogFile` receives transaction records that describe those metadata edits. `$UsnJrnl` receives two records: one with the reason `RENAME_OLD_NAME` and one with `RENAME_NEW_NAME`. Both carry the same file reference and adjacent USN values. An examiner can read the USN records and see the old name, the new name, and the time. The log records can confirm the transaction and may recover earlier attribute bytes if the MFT record has been reused.

---

## 2. Technical Internals

### 2.1 The role of $LogFile

`$LogFile` is MFT record 2. It is implemented as a circular log with two logical log pages. The file begins with a restart area that points to the current log position. Records carry an LSN and links to previous, undo, and redo records. A transaction contains an update record that lists the metadata fragments to change, followed by commit or abort records.

The log stores before-and-after images of small metadata areas. This is why it can contain pieces of MFT records, index entries, and bitmap bytes. After a crash, NTFS scans from the restart point and replays committed transactions. The log is not a history of all activity. It is reused continuously, so old transactions are overwritten.

### 2.2 The structure of $UsnJrnl

`$UsnJrnl` is a file in the `$Extend` directory. It has two named data streams. `$J` holds the change records. `$Max` holds journal parameters such as the first USN, next USN, lowest valid USN, maximum size, allocation size, and version. The journal grows as needed and is truncated when appropriate. If the journal fills before applications consume it, a wrap condition occurs and earlier records are lost.

```mermaid
flowchart TD
  EXTEND["$Extend directory"] --> USN["$UsnJrnl file"]
  USN --> J["$J data stream"]
  USN --> MAX["$Max metadata stream"]
  J --> R1["USN record with reason flags"]
  J --> R2["USN record with file reference"]
  J --> R3["USN record with timestamp"]
  MAX --> LIMITS["First next and lowest USN"]
  LOG["$LogFile"] --> TX["Metadata transactions"]
  TX --> MFT["MFT record changes"]
  TX --> IDX["Index changes"]
  MFT --> RECOVER["Deleted record recovery"]
  IDX --> NAMES["Deleted name recovery"]
```

The diagram shows that `$UsnJrnl` is a named-stream file under `$Extend`. Its `$J` stream holds records with reasons, references, and times. `$Max` holds journal limits. `$LogFile` holds transactions that change MFT records and indexes, which can help recovery.

### 2.3 USN record fields

A version 2 USN record has a fixed header followed by a variable-length name. The main fields are:

| Field | Size | Meaning |
|---|---:|---|
| Record length | 4 | Total length of this record |
| Major version | 2 | Usually 2 for modern records |
| Minor version | 2 | Minor version of the record format |
| File reference number | 8 | MFT record number plus sequence number |
| Parent file reference number | 8 | Reference of the parent directory |
| USN | 8 | Monotonic change number |
| Timestamp | 8 | Windows FILETIME of the change |
| Reason | 4 | Bitmask describing the change |
| Source info | 4 | Origin of the change |
| Security identifier | 4 | Security identifier of the file |
| File attributes | 4 | NTFS attribute flags |
| File name length | 2 | Length of the name in bytes |
| File name offset | 2 | Offset of the name from record start |
| File name | variable | Unicode name |

Because each record carries its own length, a parser can walk the `$J` stream sequentially. A zero or invalid length indicates the end of valid data or damage.

### 2.4 Reason flags

Reason flags explain what happened. Common values include data overwrite, data extension, data truncation, named data overwrite, close, rename old name, rename new name, indexable change, basic information change, hard link change, compression change, encryption change, object identifier change, reparse point change, stream change, and integrity change. A single record can hold several flags.

The `CLOSE` flag is written when a file handle closes. It does not mean the file was deleted. `RENAME_OLD_NAME` and `RENAME_NEW_NAME` appear as a pair. A delete often produces indexable change and basic information change records, but the exact pattern depends on the Windows version and how the delete was performed. An examiner should not rely on a single flag as proof of deletion.

### 2.5 Ordering and wrap behaviour

USN values increase. They give a reliable order of changes within a single volume. The timestamp gives wall-clock time, but it depends on the system clock. When two clocks disagree, the USN order is more trustworthy than the absolute time.

Journal wrap occurs when the journal reaches its limit before applications have read the entries. NTFS sets a flag in `$Max` and may require a backup application to rescan the volume. For forensics, wrap means that earlier records are gone. The lowest valid USN field helps detect loss. An examiner should record whether wrap occurred before interpreting gaps in the timeline.

### 2.6 Relationship to $LogFile

The two logs are not duplicates. A `$LogFile` transaction may update several metadata areas and produce no USN record. A USN record may be produced by an operation that touches several log transactions. They can be correlated by time, file reference, and operation type, but there is no simple one-to-one key. An examiner should use `$LogFile` to fill gaps and confirm consistency, not to replace `$UsnJrnl`.

---

## 3. Forensic Analysis of the Logs

### 3.1 Observable evidence

From `$UsnJrnl` the examiner observes an ordered list of changes with file references, parent references, USN values, timestamps, reason flags, attributes, and names. From `$Max` the examiner observes journal limits and version. From `$LogFile` the examiner observes transaction records with LSN values and fragments of metadata.

### 3.2 Artifact creation and storage

USN records are created by file system operations. They are stored in the `$J` stream of `$UsnJrnl`. `$LogFile` records are written before and during metadata changes to support recovery. Both files are themselves NTFS files, so their own changes appear in the MFT. The journal can be disabled, cleared, resized, or wrapped. Each of those actions affects what the examiner can recover.

### 3.3 Recovery methods

Recovery starts by extracting `$J` and parsing records sequentially. Each record is validated by length and version. The examiner normalizes file references and groups records by file. Reason flags are decoded into readable actions. The timeline is built from USN order first and timestamps second.

When the USN journal is absent, the examiner parses `$LogFile`. This is harder because records use internal transaction structures. Tools such as libfsntf can extract log records. The goal is to find MFT record fragments that contain names and timestamps from deleted files. Recovery from log data is less reliable than from USN records because the log is circular and often overwritten.

### 3.4 Supported conclusions

A USN record supports the conclusion that NTFS recorded a change for a given file reference with a given reason. A pair of rename records supports the conclusion that the name changed from one value to another. A monotonic USN gap supports the conclusion that records are missing or that the journal was reset. A wrap flag supports the conclusion that earlier records were lost. A `$LogFile` fragment that matches a deleted MFT record supports the conclusion that the record once held those values.

### 3.5 Unsupported conclusions

A USN record does not prove who performed the change. It does not prove that a delete was intentional. It does not prove that the timestamp is correct in absolute time. It does not prove that the file content survived. A `CLOSE` flag does not prove deletion. A missing USN record does not prove that no change occurred, because the journal may have been disabled or wrapped.

### 3.6 Alternative explanations

A missing journal can result from a disabled feature, a cleared journal, a system restore, or an image taken before the journal was created. A jump in USN values can result from wrap, from a volume format, or from a restore of an older image. A rename pair can result from normal application behaviour. A fragment in `$LogFile` can come from a transaction that was later undone. Each alternative should be investigated.

### 3.7 Reliability and limitations

USN records are reliable for ordering within the volume when the journal is intact. They are limited by wrap and by the fact that they do not store content. `$LogFile` is limited by complex encoding and rapid reuse. Both logs depend on the system clock for wall-clock time. Neither log records network identity or user identity by itself.

### 3.8 Correlation

Correlate USN file references with MFT records. Correlate rename records with directory index entries. Correlate journal limits with event logs that indicate backup or maintenance activity. Correlate `$LogFile` transaction LSNs with MFT record LSN fields. A change that appears in all sources with consistent values is stronger than a change seen in one source.

---

## 4. Practical Implementation

### 4.1 Tools

On Linux, The Sleuth Kit can extract files from an image. Python can parse USN records with the standard library. On Windows, `fsutil usn` can query journal state on a live system, but live queries should be avoided on evidence. All code below is `NOT_TESTED` and output is illustrative.

### 4.2 Extracting the journal files

```bash
# Purpose: list the NTFS metadata files including UsnJrnl
fls -r -p /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/fls_all.txt

# Purpose: extract the $J stream from the UsnJrnl file
icat -n '$J' /cases/CASE-0001/working/ntfs.img <usn_record> > /cases/CASE-0001/output/usn_J.bin
```

The placeholder `<usn_record>` must be replaced with the record number found in `fls`. The `-n` flag selects the named stream. Interpretation: the output is a binary stream of USN records. It is not human-readable until parsed. Errors include an incorrect record number and a wrong stream name. Limitation: `icat` cannot parse the record structure for you.

### 4.3 Querying journal state on a disposable lab volume

```powershell
# Purpose: display USN journal parameters on a disposable test volume
# Use only on a lab volume, never on evidence
fsutil usn queryjournal D:
```

Expected illustrative output includes first USN, next USN, lowest valid USN, maximum size, allocation size, and version. Interpretation: a large gap between first and next USN after a short test indicates prior activity. A wrap flag indicates lost records. Errors include insufficient privileges. Limitation: this is a live query and changes nothing by itself, but it reflects current state, not the state of an acquired image.

### 4.4 Parsing USN records with Python

```python
# Objective: walk USN version 2 records in a $J stream
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

STREAM = Path("/cases/CASE-0001/output/usn_J.bin")
data = STREAM.read_bytes()
pos = 0

REASON_NAMES = {
    0x00000001: "DATA_OVERWRITE",
    0x00000002: "DATA_EXTEND",
    0x00000004: "DATA_TRUNCATION",
    0x00000020: "CLOSE",
    0x00000040: "RENAME_OLD_NAME",
    0x00000080: "RENAME_NEW_NAME",
    0x00000200: "BASIC_INFO_CHANGE",
    0x00008000: "STREAM_CHANGE",
}

while pos + 66 <= len(data):
    length = struct.unpack_from("<I", data, pos)[0]
    if length < 66 or pos + length > len(data):
        print("invalid_record_length at", pos)
        break
    major, minor = struct.unpack_from("<HH", data, pos + 4)
    file_ref = struct.unpack_from("<Q", data, pos + 8)[0]
    parent_ref = struct.unpack_from("<Q", data, pos + 16)[0]
    usn = struct.unpack_from("<q", data, pos + 24)[0]
    raw_time = struct.unpack_from("<Q", data, pos + 32)[0]
    reason = struct.unpack_from("<I", data, pos + 40)[0]
    name_len = struct.unpack_from("<H", data, pos + 60)[0]
    name_off = struct.unpack_from("<H", data, pos + 62)[0]
    name_start = pos + name_off
    name_end = name_start + name_len
    name = ""
    if name_end <= pos + length:
        name = data[name_start:name_end].decode("utf-16-le", errors="replace")
    flags = [label for bit, label in REASON_NAMES.items() if reason & bit]
    print("usn", usn, "record", file_ref & 0xFFFFFFFFFFFF,
          "name", repr(name), "reasons", flags)
    pos += length
```

The script reads each record length and validates it. It unpacks version, file reference, parent reference, USN, timestamp, reason flags, and name offsets. It decodes the name as Unicode. The reason dictionary maps common bits to readable labels. Interpretation: adjacent USN values show ordered changes. A rename pair should share a file reference.

Error handling stops on an invalid length. A production script should log the offset and try to resynchronize. Evidence integrity: the script reads a derived `$J` file, not the original image. Limitation: the timestamp is printed as a raw FILETIME value and needs conversion to a timezone-aware format.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should parse `$J` into a normalized table with record number, sequence number, parent, USN, timestamp, reason bits, and name. A separate table should hold decoded reason labels. Hashing each raw record lets a reviewer verify parsing. Because USN values are ordered, the table can be indexed by USN for fast range queries across large journals.

Automation must detect wrap. A jump in first USN or a wrap flag should be recorded as a limitation of the timeline. A parser should not silently fill gaps.

### 5.2 Timeline construction

The USN journal provides one of the best timelines on a Windows system. It should be combined with MFT timestamps, event logs, and registry artifacts. Use USN order as the primary sequence and FILETIME as the displayed time. Record the timezone source. When a USN timestamp disagrees with an event log time, report both and explain the possible causes: clock drift, timezone mismatch, or manipulation.

### 5.3 Cross-source correlation

Join USN records to MFT records by file reference. Join rename records to directory index entries. Join `$LogFile` LSN values to MFT header LSN fields. A change that appears in the journal and in the MFT with consistent values is strong evidence of a file system event. A change present only in the journal may have been followed by record reuse.

### 5.4 Encrypted and volatile evidence

The journal is stored on disk and survives reboot. It is therefore more durable than memory artifacts. On a BitLocker volume it cannot be read until the volume is unlocked. On a live system, query commands may create new USN records. Acquisition should happen before live queries when the investigation allows it.

### 5.5 Anti-forensic indicators

An attacker may clear the journal with `fsutil usn deletejournal`, resize it, or allow it to wrap. Indicators include a journal that is unexpectedly small, a `$Max` stream with a recent first USN, missing records for known activity, and `$LogFile` transactions that do not match journal entries. These indicators need a baseline. A newly installed system may have a short journal. Report the observation and alternatives.

### 5.6 Research and emerging work

Research examines USN patterns for different Windows versions, recovery of records from journal slack, and correlation between USN and `$LogFile` sequences. Machine learning has been proposed for classifying user activity from reason flags, but it needs labeled data and should be used only for triage. The examiner should prefer deterministic decoding and explicit uncertainty.

---

### Worked Example: Reconstructing a Rename

This example is illustrative and not taken from a real case. The examiner parses `$J` and finds three USN records for file reference 42-3. The first has USN 900 and reason `DATA_EXTEND`. The second has USN 901 and reasons `RENAME_OLD_NAME` and `RENAME_NEW_NAME`. The third has USN 902 and reason `CLOSE`. All three carry the same file reference. The names show `draft.tmp` as the old name and `report.txt` as the new name.

The examiner records these as observations. The interpretation is that the file system renamed the object from one name to the other at that point in the change sequence. The examiner does not claim that a person typed a rename command. A script, an application, or a user action could have produced the same records.

The examiner then checks the MFT record 42. Its `$FILE_NAME` attribute shows `report.txt`. The `$STANDARD_INFORMATION` modification time is earlier than the USN rename time. This is consistent with a file that was written and then renamed. The examiner records this as a second observation and notes that it supports, but does not prove, the rename interpretation.

Next, the examiner parses `$LogFile`. A transaction with LSN 7700 contains a fragment of an index entry with the name `draft.tmp`. Another fragment contains the new name. The LSN values do not map directly to USN values, but the names and file reference match. The examiner records the log fragments as corroborating evidence from an independent source.

The final note lists each source separately. It states the USN order as the primary sequence. It states the wall-clock time as a FILETIME value converted to UTC with the recorded timezone. It states that the clock was not independently verified. It lists alternative explanations: an application rename, a restore operation, or a scripted change.

### Journal Wrap and Missing Records

A USN journal has a maximum size. When it fills, NTFS cannot add new records until space is freed. If applications consume records, NTFS truncates old entries and the journal continues. If they do not, the journal wraps. In a wrap condition, early records are lost. The `$Max` stream records the first USN, next USN, and lowest valid USN. A large value of first USN relative to next USN is a sign that many entries are gone.

An examiner should check these values before building a timeline. A gap in USN values does not necessarily mean a gap in activity. It may mean that the journal was truncated or reset. A journal that was deleted and recreated will have a new first USN. A volume restored from an older image may show USN values that do not match other evidence.

When the journal is missing entirely, `$LogFile` is the fallback. It is harder to parse, and it covers only metadata transactions. It can still reveal names and timestamps from deleted records. The examiner should not treat a missing USN journal as proof that no changes occurred. The journal may be disabled, cleared, wrapped, or not acquired with the image.

### Difference Between an Event and an Action

A USN record is a file system event. It says that the file system recorded a change with a reason. It does not say who caused the change or why. An examiner can build a reliable sequence of events from USN values. To turn that sequence into a statement about a person, the examiner needs independent evidence: a login record, a process start, a command history, or a witness. Without such evidence, the report must stay at the event level. This discipline protects the investigation from a mistaken attribution.

### Field Reference for USN Version 2 Records

The table below lists the fields an examiner uses most often. The value of each field is an observation. The meaning assigned to it is an interpretation.

| Field | Bytes from record start | Forensic use | Limit |
|---|---:|---|---|
| Record length | 0 | Walks the `$J` stream | A bad length stops parsing |
| Major version | 4 | Selects the correct layout | Different versions have different fields |
| File reference | 8 | Joins records to MFT records | Sequence number may be stale |
| Parent reference | 16 | Places the change in a directory | Parent may have been renamed |
| USN | 24 | Orders changes | Not a wall-clock time |
| Timestamp | 32 | Gives a FILETIME value | Depends on the system clock |
| Reason | 40 | Describes the change | Often a bitmask with several bits |
| Source info | 44 | Gives an origin hint | Not a user identity |
| Security identifier | 48 | Links to an account | May be zero or stale |
| File attributes | 52 | Shows flags at change time | May reflect a later state |
| Name length | 60 | Locates the name | Zero for some records |
| Name offset | 62 | Locates the name | Must be validated against record length |

A parser must validate name offset and name length before decoding. A record with a name offset beyond its length is damaged. The examiner should record the offset and stop rather than decoding random bytes.

### Reason Flags in Detail

Reason flags are cumulative in some cases. A file that is written and then closed may produce a data overwrite record and a close record. A file that is renamed may produce old name and new name records. A file that is copied may produce creation and data extension records. The examiner should read the full bitmask and avoid translating it into one verb.

Common patterns include the following. A new file often produces data extend and close records. A rename produces a pair with old and new name flags. A delete often produces indexable change and basic information change records, but there is no universal delete flag. A stream change may be recorded when a named attribute is written. An object identifier change may appear when link tracking updates a file. Each pattern varies by Windows version and by how the operation was performed.

### Correlating Journal and MFT Records

The join key is the file reference. The record number and sequence number together identify a slot version. If the current MFT record has a different sequence number, the journal entry refers to an older version of that slot. This is a sign of reuse. The examiner should report the name from the journal with the sequence number from the journal, not with the current sequence number.

Parent references give a second join. A journal record's parent reference can be resolved through the MFT. If the parent record is deleted or reused, the path is uncertain. The examiner should report the name and note that the full path could not be reconstructed.

### What $Max Tells the Examiner

The `$Max` stream holds first USN, next USN, lowest valid USN, maximum size, allocation size, and version. A first USN far from zero means older records were consumed. A next USN equal to first USN may mean a new journal. A wrap flag means lost records. These values should be recorded before timeline work begins. They set the limits of what the journal can show.

### Writing the Finding

A good finding lists each observed record with its USN, file reference, name, decoded flags, and converted time. It then states the order inferred from USN values. It then lists the supported conclusions and the unsupported ones. Finally it lists alternative explanations and the limitations from journal size and clock accuracy. This structure keeps the report honest and reviewable.

## References

- [USN_RECORD_V2 structure](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-usn_record_v2) — Microsoft Learn. Accessed 2026-11-27.
- [USN journal overview](https://learn.microsoft.com/en-us/windows/win32/fileio/usn-journal) — Microsoft Learn. Accessed 2026-11-27.
- [fsutil usn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-usn) — Microsoft Learn. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [libfsntf](https://github.com/libyal/libfsntf) — Joachim Metz. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
