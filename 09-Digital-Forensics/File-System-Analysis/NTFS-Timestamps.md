---
title: NTFS Timestamps
aliases:
  - NTFS FILETIME Semantics
  - Eight NTFS Timestamps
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

# NTFS Timestamps

> [!info]+ Key idea
>
> NTFS stores four timestamps in `$STANDARD_INFORMATION` and four more in `$FILE_NAME`. These eight values record different events, change under different operations, and must never be treated as proof of when a person acted.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Record the timezone of the system and of the examiner. Do not claim that a file timestamp proves human action.

---

## 1. Fundamentals: Time Stored by the File System

NTFS records time as a Windows FILETIME value. A FILETIME is a 64-bit integer that counts 100-nanosecond intervals since 00:00:00 Universal Coordinated Time on 1 January 1601. The unit is called a tick. There are ten million ticks in one second. The year 1601 is the start of the Gregorian cycle used by Windows.

Each file has two sets of four timestamps. The `$STANDARD_INFORMATION` attribute holds creation, modification, MFT change, and access times. The `$FILE_NAME` attribute holds its own copy of the same four labels. The two sets are updated by different operations, so they often disagree. That disagreement is a forensic artifact, not necessarily an error.

A directory also has timestamps, and its index entries hold copies of the file name timestamps. A complete time picture for one file can therefore include values from the file record, the directory index, the USN journal, and event logs. The general topic of file timestamps is covered in [[File-Timestamps]]. This note focuses on NTFS semantics.

### 1.1 Why there are eight timestamps

Microsoft designed NTFS to keep both a POSIX-style view and a Windows view of a file. The `$STANDARD_INFORMATION` times correspond to the times reported by many application programming interfaces. The `$FILE_NAME` times are tied to the name and its directory entry. When a file is moved between directories, NTFS updates the `$FILE_NAME` times in the new index but may leave `$STANDARD_INFORMATION` unchanged. Over time the two sets diverge.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| FILETIME | 64-bit count of 100-nanosecond ticks since 1601-01-01 UTC |
| SI | `$STANDARD_INFORMATION` attribute |
| FN | `$FILE_NAME` attribute |
| Creation time | Time the object was created, as recorded by NTFS |
| Modification time | Time the file content or metadata was last changed |
| MFT change time | Time the record itself was last changed |
| Access time | Time the file was last read |
| Timezone | Offset from UTC used to display local time |
| Clock drift | Difference between the system clock and true time |

### 1.3 A simple example

A file is created at 10:00 UTC. Its SI and FN creation times both show 10:00. At 11:00 the file is moved to another folder. NTFS updates the FN times in the new directory index. The SI creation time stays at 10:00, but the FN time may change. At 12:00 a user edits the content. The SI modification time becomes 12:00. The access time may update to 12:00 or later depending on settings. An examiner who reads only one time set will build an incomplete history.

---

## 2. Technical Internals: Time Fields and Behaviour

### 2.1 FILETIME encoding

A FILETIME value is stored as two 32-bit unsigned integers: a low part and a high part. Together they form a 64-bit little-endian value. Converting to a Unix timestamp requires two steps. First, compute ticks divided by ten million to get seconds since 1601. Second, subtract the number of seconds between 1601 and 1970, which is 11,644,473,600. The result is seconds since the Unix epoch. Milliseconds and nanoseconds come from the remainder.

The theoretical resolution is 100 nanoseconds. Actual resolution depends on the file system and the hardware clock. NTFS typically updates timestamps at a coarser interval on modern Windows systems. An examiner should not claim precision that the system cannot deliver.

### 2.2 The two timestamp sets

| Attribute | Field | Typical trigger |
|---|---|---|
| `$STANDARD_INFORMATION` | Creation | Object creation |
| `$STANDARD_INFORMATION` | Modification | Content or metadata change |
| `$STANDARD_INFORMATION` | MFT change | Any change to the record |
| `$STANDARD_INFORMATION` | Access | Read operation, depending on settings |
| `$FILE_NAME` | Creation | Name entry creation, often copied at creation |
| `$FILE_NAME` | Modification | Copy of SI value at creation or rename |
| `$FILE_NAME` | MFT change | Name or index entry change |
| `$FILE_NAME` | Access | Copy of SI value at creation or rename |

The FN times are often copies of the SI times at the moment the name was created. They are updated when the name or directory entry changes. This is why the FN creation time is sometimes closer to the true creation time after a move, while the SI creation time may be more easily changed by user tools.

### 2.3 The signature situation

Windows maintains a "file time signature" mechanism in some versions. When a file is copied, NTFS may set the SI and FN creation times to the source file's creation time. When a file is renamed, NTFS may update FN times to the current time. These behaviours are called signature situations. They make the eight timestamps a set of clues rather than a single truth.

An examiner should never assume that the earliest of the eight times is the true creation time. A copy preserves an old creation time. A timestamp manipulation tool can set arbitrary values. A restore from backup can set all times to an earlier date. The examiner must use external sources to test hypotheses.

### 2.4 Access time behaviour

Windows updates the last access time with a delay in many configurations. On newer systems, last access updates may be disabled by default on some volumes. A file that was read recently may show an old access time. A file that was never read may show an access time equal to its creation time. The examiner should document the last access setting when it can be determined and avoid drawing strong conclusions from access times alone.

```mermaid
flowchart TD
  CREATE["File created"] --> SI["SI four times written"]
  CREATE --> FN["FN four times written"]
  WRITE["Content written"] --> SIM["SI modification and MFT change"]
  MOVE["File moved"] --> FNM["FN times updated in new index"]
  READ["File read"] --> SIA["SI access time maybe updated"]
  EDIT["Times changed by tool"] --> INCON["SI and FN disagree"]
  COPY["File copied"] --> OLDC["Creation time preserved from source"]
```

The diagram shows how different operations update different time sets. Creation writes both sets. A write updates SI. A move updates FN. A read may update SI access. Timestamp tools can make the sets disagree. A copy can preserve an old creation time.

### 2.5 Timezones and display

FILETIME values are stored in UTC. Tools display them in local time based on the timezone setting of the examining system or the timezone supplied by the examiner. If the system that created the evidence used a different timezone, the displayed value will be shifted. Daylight saving time adds another shift. The examiner should record the timezone of the source system from registry or configuration evidence, record the timezone of the analysis system, and state which conversion was used.

A common error is to compare a UTC timestamp from a log with a local timestamp from a file without conversion. This can produce a false conclusion about the order of events. The examiner should normalize all times to UTC for comparison and keep the original values in the notes.

### 2.6 Clock drift and external time

The system clock may be wrong. Clock drift is the difference between the system clock and a reliable external source. Network Time Protocol (NTP) servers, domain controllers, and log servers can provide reference times. An examiner can estimate drift by comparing a file timestamp with a log entry generated by a known event at a known time. The estimate should be described as an approximation with a range, not an exact correction.

---

## 3. Forensic Analysis of NTFS Times

### 3.1 Observable evidence

The examiner observes eight raw FILETIME values per file, plus directory index times, USN record times, and log times. Each value has a source and a label. The raw values are observations. Any statement about what happened at that time is an interpretation.

### 3.2 Artifact creation and storage

Time values are written when the file system performs certain operations. SI times live in the MFT record. FN times live in the `$FILE_NAME` attribute and in directory index entries. USN records carry a time for each change. `$LogFile` transactions may contain older copies of timestamps. Deletion clears the in-use flag but does not set a deletion time in the record.

### 3.3 Recovery methods

Recovery begins by extracting all eight values from a record. The examiner converts them to UTC and records the raw tick values. Next, the examiner extracts directory index times for the same file and compares them. Then the examiner finds USN records by file reference and compares their times. Finally, the examiner compares with event logs and other time sources.

A useful technique is to sort all values and note the spread. A tight cluster suggests normal creation. A wide spread suggests moves, copies, restores, or manipulation. The pattern is a clue, not a conclusion.

### 3.4 Supported conclusions

A raw FILETIME supports the conclusion that the file system stored that value. A disagreement between SI and FN supports the conclusion that the two sets diverged through some operation. A FN time that matches a USN rename record supports the conclusion that the rename was recorded at that time. A set of times that matches a backup job time supports the conclusion that a restore may have occurred.

### 3.5 Unsupported conclusions

Timestamps do not prove who acted. They do not prove that the clock was correct. They do not prove that a file was created at the earliest recorded time. They do not prove that a user opened a file at the access time. They do not prove deletion time. A timestamp is a file system record, not a witness statement.

### 3.6 Alternative explanations

A creation time older than the volume format can come from a copy or restore. A modification time older than creation can come from timestamp manipulation or a malformed value. An access time equal to modification can come from disabled access updates. A FN time that differs from SI can come from a move, a copy, a rename, or manipulation. Each alternative should be listed.

### 3.7 Reliability and limitations

The most reliable use of NTFS timestamps is relative ordering within one source, especially USN values. Absolute times depend on the clock and timezone. FILETIME resolution is high but real precision is lower. Last access time is unreliable on many systems. Deletion time is not stored in the record. These limitations must be stated in any report.

### 3.8 Correlation

Correlate timestamps with USN values, event logs, registry keys, browser history, and network logs with server-side time. A file timestamp that agrees with several independent sources is more useful than one that stands alone. Correlation should be done in UTC with documented conversions.

---

## 4. Practical Implementation

### 4.1 Tools

The Sleuth Kit `istat` prints timestamps from records. Python can decode raw FILETIME values. The examples below are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Reading timestamps with istat

```bash
# Purpose: print all metadata including timestamps for record 42
istat /cases/CASE-0001/working/ntfs.img 42 > /cases/CASE-0001/output/istat_42.txt
```

Expected illustrative output shows SI times and FN times with labels. Interpretation: list all eight values in a table and compare them. Do not choose one as "the" time without explanation. Errors include a parser that shows only local time without a label. Limitation: `istat` may not report the timezone used for display.

### 4.3 Converting FILETIME with Python

```python
# Objective: convert a Windows FILETIME to UTC and Unix time
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
from datetime import datetime, timezone

EPOCH_DIFFERENCE = 11644473600

def filetime_to_utc(raw):
    ticks = int.from_bytes(raw, "little") if isinstance(raw, bytes) else raw
    seconds = ticks // 10_000_000 - EPOCH_DIFFERENCE
    remainder = ticks % 10_000_000
    return datetime.fromtimestamp(seconds, tz=timezone.utc), remainder

sample = bytes.fromhex("00 80 1B 2C 9E 1D D8 01")
utc_time, subsecond = filetime_to_utc(sample)
print("utc:", utc_time.isoformat(), "subsecond_ticks:", subsecond)
print("unix:", int(utc_time.timestamp()))
```

The function reads a little-endian 64-bit value, converts ticks to seconds, subtracts the 1601 to 1970 difference, and returns a timezone-aware UTC datetime. Interpretation: compare the result with values reported by a forensic tool. If they differ by exactly the timezone offset, the tool is displaying local time.

Error handling is minimal. A production script should reject negative results and impossible dates. Evidence integrity: the script performs arithmetic only. Limitation: the sample value is illustrative and not captured evidence.

### 4.4 Comparing SI and FN values

```python
# Objective: compare four SI and four FN FILETIME values from a record
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ntfs.img")
record = IMAGE.read_bytes()[42 * 1024:43 * 1024]

first = struct.unpack_from("<H", record, 20)[0]
used = struct.unpack_from("<I", record, 24)[0]
offset = first
times = {}

while offset + 16 <= used:
    attr_type, attr_len = struct.unpack_from("<II", record, offset)
    if attr_len < 16 or offset + attr_len > used:
        break
    if attr_type == 0x10:
        times["SI"] = struct.unpack_from("<4Q", record, offset + 24)
    if attr_type == 0x30:
        fn_off = struct.unpack_from("<H", record, offset + 20)[0]
        times["FN"] = struct.unpack_from("<4Q", record, offset + fn_off + 32)
    if attr_type == 0xFFFFFFFF:
        break
    offset += attr_len

for label in ("SI", "FN"):
    if label in times:
        print(label, [hex(value) for value in times[label]])
```

The script walks the attribute chain. For `$STANDARD_INFORMATION` it reads four 64-bit values at offset 24. For `$FILE_NAME` it reads the value offset and then four 64-bit values at offset 32 from the value start. Interpretation: differing SI and FN values indicate that the two sets diverged. The script prints raw hex so the examiner can convert with the previous function.

Limitation: the FN value offset layout assumes a standard version 1 or later `$FILE_NAME` attribute. A production script should validate the version.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should extract all time values for every record into a table with columns for source attribute, label, raw ticks, UTC time, and conversion timezone. It should also record whether a value is identical across SI and FN. Identical values can indicate a fresh file or a synchronized set. Divergent values can indicate a move or manipulation.

Automation must keep raw values. A tool that converts to local time and discards the raw tick value prevents later review when the timezone is corrected.

### 5.2 Timeline construction

A timeline builder should sort events by a normalized time and keep the original source label. USN order should be preserved as a separate sequence. When a file appears with eight different times, the timeline may contain several events for one object. The examiner should group them by file reference and label each event with its source.

Clock drift should be estimated from an independent source and reported as a range. The examiner should not silently shift timestamps. Instead, the report should state the observed offset and its basis.

### 5.3 Cross-source correlation

Correlate file times with USN records, event logs, registry last-write times, browser history, and network logs. A file modification time that matches a USN `DATA_OVERWRITE` record and a log event is strong evidence of a file system event. A file creation time that predates the operating system installation likely came from a copy or restore. Report the correlation and the alternative explanations.

### 5.4 Encrypted and volatile evidence

Encrypted volumes prevent timestamp reading until unlocked. Live queries can update access times. Acquisition should happen before live inspection when possible. Memory artifacts such as process handles may show that a file was open at a given time, which can complement disk timestamps.

### 5.5 Anti-forensic indicators

Indicators include all eight times set to the same round value, modification time earlier than creation time, access times consistently equal to creation times, FN times that differ from SI times without a plausible move, and creation times far in the future. These can also result from legitimate tools. Backup restore, file synchronization, and virtual machine snapshots can produce unusual patterns. A baseline is essential.

### 5.6 Research and emerging work

Research examines timestamp behaviour across Windows versions, the effect of modern access-time settings, and methods for estimating true event time from multiple sources. Machine learning has been used to flag manipulated timestamps, but it requires labelled data and should be used only for triage. The examiner should prefer explicit comparison sources and documented uncertainty.

---

### Worked Example: Eight Times in One Record

This example is illustrative. An examiner reads MFT record 88 on a working copy. The `$STANDARD_INFORMATION` attribute gives four raw FILETIME values. The `$FILE_NAME` attribute gives four more. The examiner converts all eight to UTC and records the raw ticks in a separate column.

The SI creation time and FN creation time are one minute apart. The SI modification time is three hours later. The FN modification time equals the FN creation time. The SI MFT change time is close to the modification time. The FN MFT change time is close to the FN creation time. The SI access time is later than the modification time.

The examiner records these as observations. The interpretation is that the two sets diverged. A move between directories can update FN times without updating SI times. A content write can update SI modification and MFT change times. The examiner does not claim to know which operation caused the difference. The alternative explanations include a copy from another volume, a restore from backup, and a timestamp change by a tool.

The examiner then reads the USN journal. A record for file reference 88 has reason `RENAME_NEW_NAME` at a time close to the FN MFT change time. This supports the move interpretation. Another record has reason `DATA_OVERWRITE` at a time close to the SI modification time. The two sources agree on the order of events. The examiner records the USN values as the primary sequence.

A directory index entry is found with the file name. Its embedded times match the FN times. This is expected because the index entry stores a copy of `$FILE_NAME`. The examiner notes that this is not an independent source. Agreement between the index and the FN attribute does not add much weight because they derive from the same write.

### Timezone Handling in Practice

The examiner records three timezones. The first is the timezone configured on the source system. The second is the timezone used by the tool that displayed the values. The third is the timezone used in the report. All comparisons are made in UTC. Raw values are preserved so a later reviewer can repeat the conversion.

A common error is comparing a UTC value from a network log with a local value from a file. The apparent difference may be exactly the timezone offset. A second error is ignoring daylight saving time. A system that recorded a time in local time during summer and another in winter can differ by an hour even when clocks are correct. The examiner should state whether the source used daylight saving rules.

### Estimating Clock Drift

Clock drift is estimated by comparing a local file time with an event whose time comes from a reliable external source. For example, a server log may record a network login at a known UTC time. If a file was created during that login, the difference between the file time and the log time is an estimate of drift. The estimate is a range because the exact moment of file creation within the login is unknown.

The examiner should report the range and the basis. The examiner should not silently shift all timestamps by the estimate. A corrected timeline is useful for analysis, but the report must keep the original values and show the correction as a separate column. This allows a reviewer to judge the assumption.

### Why Timestamp Claims Must Stay Narrow

A timestamp is a field written by a file system. It records a metadata event. It does not record identity, intent, or authorship. A file may be written by an application on behalf of a user. A clock may be wrong. A file may be copied with preserved times. A backup may restore old times. An examiner who says that a person acted at a specific second goes beyond the evidence. The supportable statement is that the file system recorded an event at that value, subject to clock and timezone limits.

### Field Reference for the Eight Times

The table below lists the four fields in each attribute and the operations that commonly affect them. The word commonly is important. Behaviour varies by Windows version and by configuration.

| Attribute | Field | Commonly affected by | Reliability for absolute time |
|---|---|---|---|
| `$STANDARD_INFORMATION` | Creation | Object creation, copy, restore | Medium |
| `$STANDARD_INFORMATION` | Modification | Content write, some metadata writes | Medium |
| `$STANDARD_INFORMATION` | MFT change | Record update | Medium |
| `$STANDARD_INFORMATION` | Access | Read, delayed update, or disabled | Low |
| `$FILE_NAME` | Creation | Name entry creation, copy | Medium |
| `$FILE_NAME` | Modification | Copy of SI value at creation or rename | Medium |
| `$FILE_NAME` | MFT change | Rename or move between directories | Medium |
| `$FILE_NAME` | Access | Copy of SI value, rename | Low |

No entry in this table supports the word high. Every NTFS timestamp depends on the system clock. A clock can be wrong by seconds, hours, or days. The examiner should treat the values as records of file system events.

### Worked Example: A Copy Preserves Creation Time

A file is created on one volume at 09:00 and copied to another volume at 15:00. The copy operation preserves the source creation time. The target record shows a creation time of 09:00 even though the object on the target volume did not exist until 15:00. The modification time may also be preserved. The MFT change time on the target reflects the copy operation.

The examiner observes that the creation time predates the volume's last format time by a plausible amount, or that multiple files share an identical creation time that matches a source collection. The interpretation is that the files were copied with preserved times. The alternative explanation is that the system clock was set backward. The examiner needs evidence from outside the file system to choose.

This example shows why the earliest timestamp is not automatically the true creation time. The examiner should compare all eight values, the volume creation time, and external logs.

### Worked Example: Daylight Saving Shift

A tool displays a FILETIME value as 02:30 local time on a day when daylight saving time changes. A second tool displays 01:30 or 03:30 local time. Both may be correct if they use different timezone rules. The raw FILETIME value is the same. The examiner should convert to UTC using a recorded rule set and keep the raw value.

A timeline that mixes local times from different dates can place events in the wrong order near a daylight saving boundary. The examiner should normalize all values to UTC before sorting. The local display can be added as a separate column for readability.

### Access Time Settings

Windows can delay last access updates. It can also disable them on a volume. A delayed update may write the old access time hours later. A disabled update leaves the creation time in the access field. An examiner who sees a recent access time should consider whether it was written by a read operation or by a delayed maintenance write. An examiner who sees an old access time should not conclude that the file was never read.

### Conversion Checklist

The examiner should record four items for each conversion. First, the raw 64-bit value in hexadecimal. Second, the ticks-per-second constant of ten million. Third, the offset between 1601 and 1970 of 11,644,473,600 seconds. Fourth, the resulting UTC value. Keeping these items makes the conversion reviewable.

A common error is treating FILETIME as Unix seconds. The two epochs differ by 369 years. A value converted with the wrong epoch will land far in the future or past. A second error is ignoring the 100-nanosecond unit and dividing by one million instead of ten million. A third error is applying a timezone offset twice. The examiner should check the result against a known date.

### Reporting Guidance

A timestamp finding should say that the file system stored a value in a named field. It should give the converted UTC time and the raw value. It should state the source of the timezone information. It should then list what the value supports and what it does not. A statement about a person's action requires an independent source. This discipline is the difference between a forensic finding and an unsupported claim.

## References

- [FILETIME structure](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) — Microsoft Learn. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [USN_RECORD_V2 structure](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-usn_record_v2) — Microsoft Learn. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
