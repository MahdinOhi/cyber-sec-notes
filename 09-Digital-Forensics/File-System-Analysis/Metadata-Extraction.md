---
title: Metadata Extraction
aliases:
  - File Metadata Extraction
  - Metadata Collection
tags:
  - digital-forensics
  - file-system-analysis
  - metadata
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: intermediate
---

# Metadata Extraction

> [!info]+ Key idea
>
> Metadata extraction collects the descriptive data attached to a file: size, timestamps, ownership, permissions, and embedded properties. File-system metadata is created by the operating system. Embedded metadata is written by applications. Neither proves who acted. Both must be read with timezone and clock-drift limits in mind.

An examiner who identifies a file still needs context. Metadata supplies that context in a form that can be recorded, compared, and repeated by another examiner. It tells when a file was changed according to the system, how large it is, who owns it, and what an application recorded inside it. This note explains where metadata lives, how to extract it, and how to interpret it without overstating conclusions. It also gives Python examples that read metadata without changing evidence.

Related notes include [[File-Timestamps]], [[Extended-Attributes]], [[File-Attributes]], and [[Timeline-Reconstruction]]. The hashing and chain-of-custody rules in `02-Chain-of-Custody/` apply here.

---

## 1. Fundamentals

### 1.1 Definition

Metadata is data about data. For a file, it includes size, timestamps, ownership identifiers, permissions, and flags. Some metadata is stored by the file system. Some is stored inside the file by the application that created it.

File-system metadata is managed by the operating system. Examples include modification time, access time, change time, owner, group, and mode bits. Application metadata is part of file content. Examples include author name, document title, camera model in a photograph, and software version.

### 1.2 Purpose and importance

Metadata helps an examiner place an object in context. A recovered document with a modification time can be compared with a log entry. A photograph with embedded global positioning system (GPS) coordinates can be compared with a location claim. A file with an unusual owner can be compared with account records.

Metadata also guides triage. A small set of files with recent timestamps may be reviewed before a large archive of old files. Triage must be recorded so that excluded objects are still accounted for.

### 1.3 Historical context

Early file systems stored little metadata. A name, a size, and a few times were common. As systems grew, metadata expanded. Unix systems added owner, group, and mode. Windows added security descriptors and alternate data streams. Modern applications add rich embedded properties.

The growth of metadata created a problem. More fields mean more ways for values to be wrong, changed, or misinterpreted. Forensic examiners must know which layer produced each value.

A second problem followed. Applications began writing their own time strings, often without a timezone. A device could record a local time while the operating system recorded UTC. An examiner who mixes the two without noticing creates a timeline with a systematic offset. This is one of the most common errors in forensic timeline work.

### 1.4 Terminology

Examiners use precise terms to avoid confusion.

A timestamp is a numeric value recorded by a system. It is not a statement about a human action.

Mac times refers to modification, access, and change times. Some systems also record a birth or creation time.

Ownership is a numeric identifier such as a user identifier (UID) or a security identifier (SID). An owner field records an account reference, not a verified human identity.

A permission is a rule that controls access. Unix systems use mode bits. Windows systems use access control lists.

Embedded metadata is stored inside the file content. It survives copying the file to another volume. File-system metadata does not.

### 1.5 A simple example

Consider a text file on a Linux system. The `stat` command reports a size of 2,048 bytes. It reports modification time, access time, and change time. It reports a UID and a group identifier (GID). It reports mode bits such as `0644`.

The examiner reads these values as observations. The modification time says when the file content was last written according to the system clock. The change time says when the metadata was last changed. These two values may differ. A permission change updates change time but not modification time.

The examiner does not say that a person edited the file at the modification time. The value is system-recorded. It can be affected by clock drift, synchronization, or tooling.

### 1.6 Why metadata matters in forensics

Metadata turns content into context. It supports timelines. It links files to accounts. It reveals inconsistencies between layers. A document may claim an author in embedded metadata while the file system shows an owner that does not match. That inconsistency is a finding. It is not a conclusion about who acted.

---

## 2. Technical Internals

### 2.1 Two metadata layers

Metadata exists in two layers.

File-system metadata is stored in structures outside the file content. On NTFS it lives in master file table attributes. On ext families it lives in inodes. On FAT families it lives in directory entries. Because it is outside the content, copying a file usually creates new file-system metadata.

Embedded metadata is stored inside the file. A JPEG file can contain Exchangeable Image File Format (EXIF) tags. A portable document format (PDF) file can contain an information dictionary. An Office Open XML file contains XML property parts. Copying the file preserves these values.

### 2.2 File-system metadata structures

Different systems store different fields.

NTFS records standard information and file name attributes. Standard information holds the four timestamps, flags, and identifiers. File name attributes hold a name, parent reference, and another set of timestamps. The two timestamp sets can disagree. That is a well-known forensic consideration.

ext2, ext3, and ext4 store timestamps, size, block pointers, UID, GID, mode, and link count in an inode. ext4 adds creation time in the inode extra space and nanosecond precision.

FAT stores creation, modification, and access dates in the directory entry. It has limited precision. It does not record an owner in the basic entry.

### 2.3 Timestamp semantics

Timestamp semantics describe what a value means.

Modification time usually records the last content write. Access time records the last read, though many systems mount with access time updates disabled for performance. Change time on Unix records the last metadata change. Birth time records creation where the system supports it.

Windows uses similar ideas with different names. Creation time, modification time, master file table change time, and access time are stored in the file record.

A value is recorded by a clock. Clocks drift. Network time synchronization can step a clock backward or forward. A timestamp therefore indicates what the system recorded, not an absolute human event time.

### 2.4 Timezone handling

Many timestamp formats store an offset from an epoch in Coordinated Universal Time (UTC). A Windows file time counts 100-nanosecond intervals since 1601-01-01 UTC. A Unix time counts seconds since 1970-01-01 UTC.

Some file systems store local time without a timezone marker. FAT directory entries store local wall-clock time. To interpret them, an examiner must know the timezone setting of the system that wrote them. If that setting is unknown, the value can only be reported as recorded wall-clock time.

The examiner records the timezone used for conversion. Changing the display timezone of an analysis tool does not change the stored value. It changes the presentation.

### 2.5 Embedded metadata formats

Common embedded metadata systems include EXIF for images, International Press Telecommunications Council (IPTC) for news images, Extensible Metadata Platform (XMP) for many media types, and document properties for office files.

EXIF holds camera settings, date and time strings, and sometimes GPS coordinates. Those strings often lack a timezone. An examiner cannot assume the time is UTC. Document properties may include an author field that a user typed. That field is a claim, not a verified identity.

### 2.6 Comparison of metadata layers

The table below compares the two layers.

| Property | File-system metadata | Embedded metadata |
|---|---|---|
| Stored in | File system structures | File content |
| Survives copying | No, new values are created | Yes |
| Typical fields | Size, times, owner, permissions | Author, title, device, software |
| Controlled by | Operating system | Application or user |
| Time reference | Often UTC or local wall clock | Often local string without zone |
| Main forensic value | System context and timelines | Content provenance clues |

The table shows why both layers matter. One describes the container. The other describes the content.

### 2.7 Extraction pipeline

The diagram shows how metadata moves from evidence to a report.

```mermaid
flowchart TD
  A["Preserved forensic image"] --> B["Parse file-system structures"]
  B --> C["Collect file-system metadata"]
  A --> D["Identify file formats"]
  D --> E["Extract embedded metadata"]
  C --> F["Normalize timestamps and record timezone"]
  E --> F["Normalize timestamps and record timezone"]
  F --> G["Separate observation from interpretation"]
  G --> H["Write inventory and report with limits"]
```

The diagram keeps the two layers separate until normalization. That separation prevents an embedded author field from being confused with a file-system owner.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records a value and its source. An example is: the file record for this object reports a modification time of this recorded value and a size of 4,096 bytes. Another example is: the embedded EXIF block contains this date string and this camera model.

The examiner records the tool and the field name. Different tools label the same field differently. Recording the exact label avoids ambiguity.

### 3.2 Interpretation

Interpretation places the value in a sequence. A modification time earlier than a log event may suggest the file existed before the event. A change time much later than the modification time may suggest metadata updates.

Interpretation must not become a claim about a person. A timestamp is a stored number. It cannot show who wrote the file.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- The file system reports this size and these timestamps.
- The embedded block contains this author string.
- Two timestamp fields disagree by this amount.
- The recorded timezone was this value at conversion time.

Unsupported conclusions include the following.

- A named person created the file.
- The file was accessed at exactly this wall-clock time.
- The author string is the real author.

### 3.4 Artifact creation and storage

File-system metadata is created when a file is created and updated by later operations. Copying usually creates new times. Moving within a volume may preserve some times. Extraction to a new location creates new file-system metadata and can destroy original values if timestamps are not preserved.

Embedded metadata is created by applications. Editing a document may update a last-modified-by field. Some applications preserve old fields. Others overwrite them.

### 3.5 Reliability and limitations

Reliability depends on the field. File-system size is usually reliable. Access time is often unreliable because of mount options. Creation time may not exist on older systems. Embedded date strings may be wrong because device clocks were set incorrectly.

Clock drift is a central limitation. A system clock can be wrong by seconds, minutes, or more. Network synchronization can correct it abruptly. A timeline built from one clock is only as good as that clock.

Timezone errors are another limitation. A value stored in local time and interpreted as UTC shifts by the offset. The examiner must state which convention was used.

### 3.6 Alternative explanations

A timestamp mismatch has several explanations. It may come from clock drift. It may come from a timezone conversion error. It may come from a tool that deliberately set times. It may come from file synchronization.

An author field has alternatives. The user may have typed it. A template may have supplied it. A tool may have copied it from another document. A metadata value can also be changed by a utility designed for that purpose. None of these possibilities can be excluded from the metadata alone.

### 3.7 Correlation

Metadata becomes stronger when correlated. A file modification time can be compared with a log entry in `08-Log-Analysis/`. A creation time can be compared with a process artifact in `06-Memory-Forensics/`. An embedded time can be compared with network evidence in `07-Network-Forensics/`. Use path text for those domains.

Correlation works best when each source is normalized first. Normalization means converting values to a common timezone and precision. Until that happens, two values may look inconsistent when they are merely expressed differently.

### 3.8 Common mistakes

The first mistake is treating a timestamp as proof of a human action. The second is ignoring timezone. The third is assuming access time means a person read the file. The fourth is confusing file-system owner with embedded author. The fifth is overwriting original timestamps by copying evidence incorrectly.

---

## 4. Practical Implementation

### 4.1 Safety rules

Read metadata from a forensic image or a working copy. Do not run tools that update access times on original evidence. When copying files for analysis, use a method that preserves timestamps and record the method. Write reports to a separate directory.

The chain-of-custody rules in `02-Chain-of-Custody/` apply to every extracted object. Record the evidence identifier, tool name and version, hash algorithm and value, and verification status. A metadata report is an analytical output. It is not interchangeable with the original evidence or the forensic image.

### 4.2 Linux stat command

```bash
# Show file-system metadata including nanosecond times and birth time
stat --printf='size=%s mtime=%y atime=%x ctime=%z birth=%w mode=%a uid=%u gid=%g\n' candidate.bin
```

Purpose: print selected metadata fields. Installation: `stat` is part of coreutils. Syntax: `stat --printf=FORMAT FILE`. Privileges: none. Options: `%s` size, `%y` modification time, `%x` access time, `%z` change time, `%w` birth time, `%a` mode, `%u` UID, `%g` GID. Expected output: a single formatted line. Interpretation: birth time may be empty if unsupported. Limitation: times are displayed in the current locale timezone. Record that timezone.

### 4.3 Windows PowerShell command

```powershell
# Show creation, modification, and access times for a file
Get-Item -Path 'C:\Lab\candidate.bin' | Select-Object FullName, Length, CreationTimeUtc, LastWriteTimeUtc, LastAccessTimeUtc
```

Purpose: read Windows file timestamps in UTC form. Installation: built into PowerShell. Syntax: `Get-Item -Path PATH | Select-Object FIELDS`. Privileges: none. Expected output: a table with UTC values. Interpretation: the UTC suffix avoids local-time ambiguity. Limitation: reading a file can update access time depending on system policy. Use a working copy.

### 4.4 Python: file metadata extraction

This script reads file-system metadata with the standard library and writes a report. It reads only.

```python
#!/usr/bin/env python3
"""Extract file-system metadata into a tab-separated report."""
import csv
import datetime as dt
from pathlib import Path

SOURCE = Path("working/recovered")
OUTPUT = Path("reports/metadata.tsv")

def iso(epoch_seconds):
    return dt.datetime.fromtimestamp(
        epoch_seconds, tz=dt.timezone.utc).isoformat()

def main():
    rows = []
    for path in sorted(SOURCE.rglob("*")):
        if not path.is_file():
            continue
        stat = path.stat()
        rows.append({
            "path": str(path.relative_to(SOURCE)),
            "size": stat.st_size,
            "mtime_utc": iso(stat.st_mtime),
            "atime_utc": iso(stat.st_atime),
            "ctime_utc": iso(stat.st_ctime),
            "mode": oct(stat.st_mode & 0o777),
            "uid": stat.st_uid,
            "gid": stat.st_gid,
        })
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0]), delimiter="\t")
        writer.writeheader()
        writer.writerows(rows)
    print(f"Wrote {len(rows)} rows")

if __name__ == "__main__":
    main()
```

Objective: collect size, times, mode, and ownership for many files. Dependencies: Python 3 standard library. Installation: none. Structure: `iso` converts epoch seconds to UTC ISO strings. `stat` supplies the values. Execution: `python3 extract_metadata.py`. Expected output: a count and a tab-separated file. Interpretation: on Unix, `st_ctime` is metadata change time, not creation time. On Windows it is creation time. Record the platform. Error handling: an empty source raises an index error; guard this in production. Limitation: birth time is not exposed by `pathlib.stat()` on all platforms. Code validation: NOT_TESTED.

### 4.5 Python: hashing during extraction

Hashing gives each metadata row a stable content identifier.

```python
#!/usr/bin/env python3
"""Add SHA-256 to a metadata collection workflow."""
import hashlib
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
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            print(sha256_file(path), path.stat().st_size, path.name)

if __name__ == "__main__":
    main()
```

Objective: pair a content hash with size and name. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hash_metadata.py`. Expected output: illustrative lines with hash, size, and name. Interpretation: the hash identifies exact bytes. Limitation: no timestamps are included here. Error handling: unreadable files stop the run. Code validation: NOT_TESTED.

### 4.6 Python: embedded image metadata

The Pillow library can read EXIF data from images.

```python
#!/usr/bin/env python3
"""Read basic EXIF values from images using Pillow."""
from pathlib import Path
from PIL import Image, ExifTags

SOURCE = Path("working/recovered")

def main():
    for path in sorted(SOURCE.rglob("*.jpg")):
        with Image.open(path) as image:
            exif = image.getexif()
        values = {}
        for tag, value in exif.items():
            name = ExifTags.TAGS.get(tag, tag)
            values[name] = value
        print(path.name, "DateTime=", values.get("DateTime"),
              "Make=", values.get("Make"))

if __name__ == "__main__":
    main()
```

Objective: read selected embedded tags. Dependencies: Python 3 and Pillow. Installation: `pip install Pillow`. Syntax: `Image.open(path).getexif()`. Privileges: none. Expected output: file name with date string and make value, shown as illustrative text. Interpretation: EXIF date strings usually lack a timezone. Do not assume UTC. Error handling: files without EXIF return an empty mapping. Limitation: Pillow does not interpret all tags. Code validation: NOT_TESTED.

### 4.7 Python: comparing two timestamp sources

An examiner often needs to compare file-system times with embedded times. This script reads both and prints the difference in minutes. It reads only.

```python
#!/usr/bin/env python3
"""Compare file modification time with an embedded EXIF date string."""
import datetime as dt
from pathlib import Path
from PIL import Image, ExifTags

SOURCE = Path("working/recovered")

def embedded_datetime(path):
    with Image.open(path) as image:
        exif = image.getexif()
    raw = exif.get(306)
    if not raw:
        return None
    return dt.datetime.strptime(str(raw), "%Y:%m:%d %H:%M:%S")

def main():
    for path in sorted(SOURCE.rglob("*.jpg")):
        embedded = embedded_datetime(path)
        if embedded is None:
            continue
        fs_time = dt.datetime.fromtimestamp(path.stat().st_mtime)
        delta = (fs_time - embedded).total_seconds() / 60
        print(f"{path.name} delta_minutes={delta:.1f}")

if __name__ == "__main__":
    main()
```

Objective: quantify a difference between two time sources. Dependencies: Python 3 and Pillow. Installation: `pip install Pillow`. Structure: `embedded_datetime` reads tag 306, the EXIF date-time string. `main` converts the file-system time to a naive local value and computes the difference. Execution: `python3 compare_times.py`. Expected output: file names with a signed minute difference, shown as illustrative text. Interpretation: the difference may come from timezone, device clock, or application behavior. It is not proof of manipulation. Error handling: missing tags are skipped. Limitation: both values are naive; no timezone is applied. Code validation: NOT_TESTED.

### 4.8 Validation

Validate extraction by re-reading a few files with a second tool. Compare values. If they disagree, record both and explain why. Record tool versions and timezones with every report.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

Large cases require automated extraction. A pipeline collects file-system metadata, embedded metadata, and hashes, then loads everything into an index. Each row carries the image identifier and tool version. Analysts query the index rather than re-running tools.

### 5.2 Timestamp normalization

Normalization converts values to a common reference. UTC is preferred. For values stored in local time, the examiner records the assumed timezone and the resulting uncertainty. A timestamp without a known timezone must remain labeled as recorded local time.

### 5.3 Clock drift and correlation

Clock drift means different systems record different times for the same event. Correlation must allow a tolerance. The tolerance is stated in the report. If two sources differ by less than the tolerance, they are consistent. If they differ by more, the examiner looks for another explanation.

### 5.4 Encrypted and cloud evidence

Encrypted files may expose file-system metadata but not content. Embedded metadata stays hidden. Cloud sync clients create local metadata that reflects synchronization time, not original creation time. See [[Network-File-System-Considerations]] for the client and server split.

### 5.5 Anti-forensic indicators

Indicators include uniform timestamps across many files, timestamps in the future relative to acquisition, creation times later than modification times, and author fields that change between copies. These are observations. They suggest manipulation but do not identify who manipulated the data.

### 5.6 Reporting

A report lists the fields, the tools, the timezones, and the validation steps. It separates observation from interpretation. It states that timestamps are recorded values. It never claims that a timestamp proves when a person acted.

### 5.7 Worked scenario: inconsistent timestamps

Consider a recovered document with three recorded times. The file-system modification time is 14:20. The embedded document property says 13:55. The file-system change time is 15:10. The acquisition log shows that the system clock was corrected forward by four minutes at 15:00.

The examiner records the three values and the clock correction as separate observations. The interpretation is limited. The content was last written before the metadata change, as shown by the order of the first two values. The embedded time differs from the file-system time by twenty-five minutes. That difference could come from a device clock, an application that writes its own time, or a timezone mismatch.

The examiner does not choose one value as the truth. Instead, the report lists all three with their sources and states the clock correction. The timeline in [[Timeline-Reconstruction]] carries all three as separate events with different confidence levels.

This scenario shows why extraction is not interpretation. Extraction produces values. Interpretation happens later, with correlation and explicit uncertainty.

### 5.8 Precision and representation

Timestamp precision varies by system. FAT directory entries store time with two-second granularity. Older Unix timestamps store whole seconds. NTFS file times use 100-nanosecond intervals, though the system clock may not be that accurate. ext4 supports nanosecond fields. Embedded strings often store only whole seconds.

An examiner must not report more precision than the source provides. Writing a time with nanoseconds when the source stores seconds creates false accuracy. Report the value with the precision of the field and state the unit.

Representation also matters. A value can be stored as an integer counter, a formatted string, or a binary structure. Conversion between them can introduce errors. The conversion tool and its timezone setting belong in the record.

### 5.9 Validation questions

Before a metadata report is accepted, an examiner asks the following questions.

- Did I record which layer produced each field?
- Did I record the timezone used for any conversion?
- Did I avoid treating an access time as proof of a reader?
- Did I check whether the platform changes the meaning of a field?
- Did I hash each object so the result can be tied to exact bytes?
- Did I list alternatives for any inconsistency?
- Did I avoid claims about who acted?

A negative answer means the report needs revision. These questions turn general rules into a practical checklist.

### 5.10 Limits of metadata as evidence

Metadata is supportive evidence. It places objects in sequence and connects them to accounts. It does not identify people by itself. Ownership identifiers can be shared. Author strings can be typed. Timestamps can be set by software. A strong case uses metadata together with logs, memory artifacts, network records, and witness or documentary evidence.

The examiner states this limit plainly. A reader should never be able to mistake a metadata table for proof of human action.

---

## Summary

Metadata extraction collects file-system and embedded metadata. File-system metadata describes the container. Embedded metadata describes content. Timestamps require careful treatment of semantics, timezone, and clock drift. Hash each object so results can be verified. Separate observation from interpretation. Never use a timestamp as proof of a human action. The next note, [[Timeline-Reconstruction]], shows how these values become events and where the limits of that process appear.

---

## References

- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [ExifTool Documentation](https://exiftool.org/TagNames/EXIF.html) — Phil Harvey. Accessed 2026-11-27.
- [Python os.stat documentation](https://docs.python.org/3/library/os.html#os.stat) — Python Software Foundation. Accessed 2026-11-27.
- [Pillow Documentation](https://pillow.readthedocs.io/en/stable/) — Pillow contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
