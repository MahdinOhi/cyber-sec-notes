---
title: File Timestamps
aliases:
  - MAC Times and File System Time
tags:
  - digital-forensics
  - file-system-analysis
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: file-system-analysis
---

# File Timestamps

> [!info]+ Key idea
>
> File timestamps record file-system events measured by a system clock. They are precise numbers with ambiguous meaning. Never treat them as proof of when a person acted.

## Introduction

Almost every file system records time. The fields are often called MAC times, short for modification, access, and creation or change. Different file systems add or omit fields, and operating systems update them in different ways.

Timestamps are among the most used and most misused artifacts. They help order events and correlate sources. They do not identify a person, prove intent, or guarantee real-world time. Clock drift, timezone settings, copies, and deliberate changes all affect them.

This note explains timestamp types, encodings, update rules, and interpretation. It connects to [[Metadata-File-System]], [[Inodes]], and [[Journaling]].

> [!warning]+ Time rule
>
> State the timezone assumption for every timestamp. State that the value reflects a host clock. Do not claim that a timestamp proves when a human performed an action.

## Fundamentals

Four common time concepts appear in file systems. Modified time records when content last changed. Access time records when content was last read. Creation or birth time records when the file was created, when supported. Change time records when metadata last changed.

The acronym MACB extends MAC with Birth. B is not present in every file system. ext4 supports a creation time in newer layouts. NTFS has creation time in both of its main time sets. FAT has a creation date and time with coarse resolution.

Access time is the least stable. Many systems mount volumes with reduced access-time updates to reduce writes. A read may not change the field. A backup tool or antivirus scan may change it without any human reading the file.

Change time is distinct from modified time. Editing content changes both. Changing permissions changes only the metadata change time on many systems. This difference helps separate content events from metadata events.

Timestamps are stored as numbers, not as formatted dates. Interpretation requires knowing the epoch, unit, timezone, and any daylight-saving rules. A Unix timestamp counts seconds since 1 January 1970 Coordinated Universal Time. A Windows FILETIME counts 100-nanosecond intervals since 1 January 1601 Coordinated Universal Time.

## Technical Internals

ext4 stores several times in the inode. Access, modification, change, and deletion times appear in fields defined by the inode layout. Extra epoch bits and nanosecond fields can extend the range and precision. The superblock feature flags determine which fields are present.

NTFS stores two sets of times. `$STANDARD_INFORMATION` holds creation, modification, metadata change, and access times. `$FILE_NAME` holds another set attached to each name. The two sets can differ. File copies often set `$STANDARD_INFORMATION` times to the copy time while preserving `$FILE_NAME` times from the source. Cross-volume moves and renames produce other patterns.

FAT stores modification, access, and creation fields in the directory entry. Resolution is coarse, often two seconds for modification time and a day for creation date. Time is stored in local time rather than UTC on many FAT implementations. The timezone is therefore essential to interpretation.

APFS stores creation and modification times as object properties with nanosecond precision. Snapshots preserve older values. A file in a snapshot may show different times from the same file in the live view.

Time updates follow rules that vary by operation. Creating a file sets creation and change times. Writing content updates modification and change times. Renaming updates directory entries and may update name-attribute times. Deleting changes directory and inode state, and may set a deletion time. Copying usually creates new times. Moving within a volume may leave most times unchanged.

Time fields can be inconsistent. A modification time later than the change time suggests deliberate setting or a copy from a system with a different clock. A creation time later than the modification time can result from a restored file. None of these patterns proves manipulation on its own.

Storage precision matters. A field that stores seconds cannot distinguish events within one second. A timeline built from such a field must show a range or a tie. Treating equal second values as ordered is a mistake.

## Forensic Analysis

Start by listing every time field with its source structure. Do not collapse them into one "date" column. A `$STANDARD_INFORMATION` modification time and a `$FILE_NAME` modification time are two observations. Record both.

Normalize to a single reference timezone for comparison. Keep the raw value and the conversion in the report. State whether daylight saving was considered. If the host timezone is unknown, say so and avoid fine-grained comparisons across hosts.

Look for update patterns. A file with creation equal to modification and change times was likely created and written in one short operation. A file with modification older than creation was likely copied or restored. A file with a recent access time but old modification times may have been read by a tool. Each pattern has several explanations.

Correlate with directory times. A directory's modification time changes when entries are added or removed. It can bracket a file creation or deletion even when the file's own times are unreliable. Journal records can add another layer of sequence.

Correlate with non-file-system sources. Application logs, event logs, and network records use their own clocks. Agreement supports a sequence. Disagreement may come from clock drift, timezone error, or delayed writes. Do not assume one source is correct without evidence.

Assess clock drift. A host clock can be wrong by seconds, minutes, or more. Network time synchronization can step a clock backward or forward. If a system was synchronized during the period of interest, times before and after may use different offsets. Report this possibility when precision matters.

Respect limits. Timestamps do not prove who acted. They do not prove that content was written at the exact displayed moment. A tool can set times deliberately. A virtual machine can resume with a stale clock.

## Practical Implementation

The examples below are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy.

```bash
# Read inode times from an ext4 working copy
istat case-image.dd 2048
```

Purpose: display raw time fields for one inode. Expected output is labeled lines for access, modification, change, and deletion times. Record the values before conversion.

```bash
# Show file names and times with full paths
fls -r -p case-image.dd > output/paths.txt
```

Purpose: list paths with metadata references for timeline building. Expected output is a text listing. Combine with `istat` or a timeline tool to attach times.

A Python helper can convert several encodings into UTC.

```python
# Convert Unix and Windows time values to UTC. NOT_TESTED.
from datetime import datetime, timezone

def unix_seconds_to_utc(value: int) -> str:
    return datetime.fromtimestamp(value, tz=timezone.utc).isoformat()

def windows_filetime_to_utc(value: int) -> str:
    if value == 0:
        return "unset"
    seconds = value / 10_000_000 - 11_644_473_600
    return datetime.fromtimestamp(seconds, tz=timezone.utc).isoformat()

print("unix:", unix_seconds_to_utc(1_700_000_000))
print("filetime:", windows_filetime_to_utc(133_500_000_000_000_000))
```

Objective: normalize two common encodings to UTC. Dependencies: Python 3 standard library. Installation: system Python. Structure: two conversion functions with explicit UTC. Key detail: the constant 11644473600 converts the 1601 epoch to the 1970 epoch. Execution: run in a scratch directory. Expected output: two ISO-formatted times. Error handling: zero FILETIME is treated as unset. Evidence integrity: no image is touched. Limitations: no timezone adjustment and no clock-drift correction.

## Advanced Perspectives

Timeline construction uses file-system times as a backbone. Each event needs a time, a source structure, a description, and a confidence label. Normalize all times to one reference zone and show ties instead of inventing order.

Precision conflicts need explicit handling. A log with millisecond precision and a FAT entry with two-second precision are not comparable at millisecond level. Represent the FAT event as a range. A timeline that shows both as exact points overstates the evidence.

NTFS duplicate times deserve separate treatment. Compare `$STANDARD_INFORMATION` and `$FILE_NAME` values. A difference can indicate a rename, a copy, or timestamp manipulation. Record both and list explanations. Do not choose one automatically.

Encrypted and cloud-backed files complicate time. Encrypted volumes hide file times until unlock. Cloud placeholders may show sync times rather than authorship times. The decrypted view is derived evidence. Cross-domain background belongs in `04-Cryptography/`.

Anti-forensic indicators include times set far in the future, creation after modification, and uniform times across many unrelated files. Legitimate operations such as mass copying or restoration can produce the same patterns. Report indicators with alternative explanations.

Research focuses on timestamp forensics that models normal update rules per operating system, on detecting clock changes through inconsistent records, and on probabilistic timelines that express uncertainty. A new model should be validated against generated activity with known times.

## Summary

Timestamps are numeric records of file-system events. Their meaning depends on the field, the file system, the operating system, and the host clock. Good analysis records the source of each field, converts with a stated timezone, correlates across sources, and stops before claims about people or intent.

Continue with [[Metadata-File-System]] for the records that hold time fields, [[Journaling]] for residual change records, and [[Deleted-Files]] for how deletion affects times.

## Worked Timeline Example

The example below is invented for teaching. It shows how time fields become a supported sequence rather than a story about a person.

An examiner has a synthetic NTFS image. A file of interest has two sets of times. The `$STANDARD_INFORMATION` modification time is 14:05 local time. Its change time is 14:09. Its creation time is 09:12. The `$FILE_NAME` creation time for the same file is 08:40. All four values are recorded in UTC after applying the stated timezone.

The examiner does not merge the two creation times. She treats them as two observations from two structures. A difference between them is consistent with a copy or a move from another volume. It is also consistent with a tool that set times deliberately. She records both explanations.

She checks the parent directory. Its modification time is 14:09, matching the change time of the file. That suggests the directory changed at the same moment as the file metadata. The matching values raise confidence in a sequence but do not identify an actor.

She checks the update sequence number journal. A rename record for the same file reference appears at 14:08. That fits between the content modification and the metadata change. Three sources now agree on order. She writes the order into the report with a note that each time is measured by the host clock.

She checks the application log from the same lab host. It records a backup job at 14:00. That job could explain a metadata change. The examiner adds it as a plausible cause. She does not conclude that the backup caused the change because the evidence does not prove causation.

She then assesses precision. The log has millisecond times. The NTFS fields have 100-nanosecond units but the host clock may be inaccurate. The directory time comes from a structure with its own update rules. She presents the sequence with relative order, not as exact intervals.

### Interpretation Rules

Rule one is to name the field. Modified time and change time are not interchangeable. Rule two is to name the structure. A time from a name attribute and a time from a standard attribute are different observations. Rule three is to state the timezone and the conversion. Rule four is to state the clock assumption. Rule five is to list alternatives before concluding.

These rules seem slow. They prevent the most common error in digital forensics, which is turning a timestamp into a person.

### Common Patterns

Several patterns appear often. Creation equal to modification suggests a file written once. Modification older than creation suggests a copy or restore. Change newer than modification suggests a metadata operation. Access much newer than the others may reflect a scan or a backup. Deletion time after change time suggests a delete after the last metadata edit.

Each pattern has exceptions. A tool can set any field. A virtual machine can resume with a stale clock. A cloud sync client can write placeholder times. Treat patterns as prompts for more checks, not as findings.

### Timezone and Clock Drift

Timezone conversion must be explicit. A local time without a zone cannot be compared with a UTC log. Daylight saving adds another ambiguity when an event falls in the repeated hour. State which rule was used.

Clock drift is the difference between the host clock and real time. A host that is five minutes fast records events five minutes early. A host synchronized during the event may step its clock. If the record includes synchronization events, compare them with the file times. If it does not, state that drift cannot be ruled out.

### Precision Conflict

A timeline that mixes precise and coarse sources must show the difference. A FAT modification time with two-second resolution cannot be placed inside a one-second window. Represent it as a range. A carved file has no reliable time at all. Do not assign it a time from the block where it was found.

A range is more honest than a point. It also helps a reviewer see where the evidence is weak. The goal of a timeline is to support a sequence, not to display impressive precision.

## Questions and Answers

Why can two creation times exist for one NTFS file? NTFS keeps a time set in the `$STANDARD_INFORMATION` attribute and another in each `$FILE_NAME` attribute. The first can change during maintenance. The second often reflects the name entry. A copy or a cross-volume move can set them differently. Record both and do not choose one without corroboration.

Does an access time prove that a person opened a file? No. Many systems reduce or disable access-time updates. A backup job, an antivirus scan, or an indexing service can change the field without a person reading the file. An access time is a weak indicator that must be corroborated.

What is clock drift? It is the difference between a host clock and real time. A host clock can run fast or slow, or it can step when synchronized. Every file timestamp is measured by that clock. State the drift assumption when precision matters.

How should a timezone be reported? State the timezone used for each conversion and keep the raw value. If a log uses UTC and a file system uses local time, convert both to one reference zone. Note daylight-saving ambiguity when an event falls in an ambiguous hour.

What does a deletion time add? Some file systems record when a file was deleted. That value can support a sequence when it agrees with directory times and journal records. It still reflects the host clock and can be changed by tools. It does not identify the actor.

How do I handle equal timestamps? Treat them as ties. Do not invent an order. A file system with second-level precision cannot separate events inside one second. Show the tie in the timeline and explain the precision limit.

Can a carved file be placed in a timeline? Not from its own metadata. A carved file has no reliable time field. A time inferred from the block where it was found is the time of the block's current owner, not the carved file. Label such a placement as speculative or omit it.

Why compare file-system times with logs? Independent sources can confirm a sequence. Agreement raises confidence. Disagreement points to clock drift, timezone error, delayed writes, or incomplete logs. The comparison does not prove that one source is correct.

What is the most common reporting error? Turning a timestamp into a statement about a person. A file changed at a time. A person may or may not have caused that change. Keep the two statements apart.

## Practice Scenarios

A learner records the four time fields of a newly created synthetic file. Creation, modification, and change times are close together. Access time is older or unset depending on the platform. The learner writes each value with its field name and source structure. The exercise shows that one label such as date is not enough.

A second learner edits the file without changing permissions. Modification and change times both move. She then changes only permissions and observes that change time moves while modification time stays. That difference lets her describe a metadata event separate from a content event.

A third learner copies the file to a second volume. The new file has a recent creation time while content-derived times may be older. The learner reports a copy as a plausible explanation and does not claim that the original was created at the new time.

A fourth learner builds a timeline from file times and a log that uses a different timezone. She converts both to UTC, keeps raw values, and marks two events as tied because the file system has second-level precision. The timeline shows relative order without inventing precision.

A fifth learner encounters a host whose clock was corrected during the period of interest. Events before and after the correction use different offsets. The report states that fine comparison across the correction is unreliable. That statement is more useful than a confident but wrong interval.

A final rule covers reporting. Write the raw value, the field name, the source structure, the conversion, and the limit in the same record. A reader should never need to guess which clock or which timezone produced a number in a timeline. That discipline is slow but it keeps the finding reviewable.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [Microsoft FILETIME structure documentation](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) — Microsoft. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [Plaso timeline documentation](https://plaso.readthedocs.io/) — Plaso project. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
