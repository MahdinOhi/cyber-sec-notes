---
title: Timeline Reconstruction
aliases:
  - Forensic Timeline Reconstruction
  - Timeline Analysis
tags:
  - digital-forensics
  - file-system-analysis
  - timelines
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# Timeline Reconstruction

> [!info]+ Key idea
>
> Timeline reconstruction arranges recorded events in time order to show sequences and relationships. File-system timestamps are only one source. Timezone, precision, and clock drift limit every timeline. A timeline shows what systems recorded. It does not show what a person did or when they did it.

A timeline turns individual observations into a sequence. It can show that a file appeared before a log entry, or that two systems disagree about the same event. This note explains how timelines are built, which sources feed them, how timestamp analysis works, and how to report results without claiming more than the data supports.

Related notes include [[File-Timestamps]], [[Metadata-Extraction]], [[Journaling]], and [[Filesystem-Artifacts]]. Log timelines belong in `08-Log-Analysis/`.

---

## 1. Fundamentals

### 1.1 Definition

A forensic timeline is an ordered list of events with their sources, timestamps, and descriptions. An event is a recorded change. A file creation, a modification, a journal entry, and a log record are events.

Timeline reconstruction is the process of collecting events from several sources, normalizing them, sorting them, and interpreting the sequence. The output may be a table, a chart, or an index that an examiner queries. Each form has the same requirement. The reader must be able to see which source produced each event and how certain its time is.

### 1.2 Purpose

The purpose is to establish order and correlation. Order answers what happened before what. Correlation answers whether two sources describe the same event.

Timelines also reveal gaps. A period with no recorded events may mean no activity, or it may mean missing evidence. An examiner must distinguish those possibilities.

### 1.3 Historical context

Early examiners built timelines by hand from directory listings. The `mactime` tool from The Sleuth Kit automated the process for file-system times. Later tools such as Plaso collected events from many sources including logs, registry entries, and browser artifacts. Modern workflows load events into an index such as Timesketch for collaborative analysis.

The tools changed. The principles did not. An event still needs a source, a recorded time, and a statement of uncertainty. Modern tools automate collection, but the examiner remains responsible for deciding which events are comparable and what the sequence supports.

### 1.4 Terminology

An event is a recorded occurrence with a time and a description.

A time source is the system or field that supplied the timestamp.

Normalization is the conversion of values to a common timezone and precision.

A super timeline combines events from many sources into one ordered set.

Clock drift is the difference between a system clock and a reference clock. It grows over time and can change when the clock is synchronized.

### 1.5 A simple example

Consider three events. A file record reports a modification time of 09:15. A log entry reports a process start at 09:17. A journal record reports a directory change at 09:16. Sorted together, the sequence suggests that the file changed, then the directory changed, then the process started.

That sequence is an interpretation of recorded values. The examiner must still ask whether all three clocks agreed. If the log came from a different system with a clock two minutes fast, the real order may differ.

### 1.6 Why timelines matter in forensics

Timelines are the main tool for testing hypotheses about sequence. A hypothesis that a file was created before a connection may be supported or contradicted by a timeline. The same timeline may also fail to answer the question if the clocks differ and the gap is small. Knowing when a timeline cannot decide is as important as knowing when it can. Timelines also expose inconsistencies. Two sources that claim incompatible times for the same event demand explanation.

### 1.7 Event sources

Common event sources include file-system metadata, journal and change logs, operating system logs, application logs, network captures, memory artifacts, and cloud synchronization records. This note focuses on file-system sources and the general method. Other domains explain their own sources in depth.

File-system events describe changes to objects. Log events describe messages produced by software. The two do not map one to one. A single user action can create many file events and one log event, or no log event at all. Correlation must therefore be careful. An examiner asks whether the sources describe the same operation before merging them into one narrative.

---

## 2. Technical Internals

### 2.1 Timestamp formats

File systems store time in different formats. Windows file time counts 100-nanosecond intervals since 1601-01-01 UTC. Unix time counts seconds since 1970-01-01 UTC. FAT stores separate date and time fields in local wall-clock form. HFS Plus stores seconds since 1904-01-01. APFS stores nanoseconds since 1970-01-01.

An examiner must convert each format correctly. A wrong epoch produces an error of years. A wrong unit produces an error of seconds or nanoseconds.

### 2.2 Precision and resolution

Precision is the number of digits reported. Resolution is the smallest difference the source can represent. FAT has a resolution of two seconds. NTFS has a nominal resolution of 100 nanoseconds. ext4 supports nanoseconds.

A timeline should not display more precision than the source supports. Showing FAT times with fractional seconds creates false accuracy.

### 2.3 Timezone semantics

Some timestamps carry an implicit UTC reference. Others store local wall-clock time without any zone information. A local value cannot be converted to UTC without knowing the timezone and daylight saving state at that moment.

The examiner records the timezone rule used. If the rule is unknown, the event stays labeled as recorded local time. Mixing labeled and unlabeled values in one timeline is dangerous because the reader may assume they are comparable.

### 2.4 Clock drift

A system clock is a physical device. It drifts relative to a reference. Network time synchronization corrects drift, sometimes with a step that moves the clock backward. An event recorded just before a step can appear later than an event recorded just after it.

Clock drift matters most when sources come from different machines. The examiner estimates the drift and states a tolerance. Events closer than the tolerance cannot be confidently ordered.

### 2.5 Journal and change records

Journals and change logs add events that metadata alone cannot provide. The NTFS USN journal records changes such as creation, deletion, and renaming. ext journals record metadata transactions. These records can survive after a file record is reused.

Their timestamps come from the same clock as the file system. They inherit the same drift and timezone limits.

### 2.6 Event normalization pipeline

The diagram shows how raw values become comparable events.

```mermaid
flowchart TD
  A["Collect raw timestamps"] --> B["Identify source format and timezone"]
  B --> C["Convert to UTC where possible"]
  C --> D["Apply precision of source"]
  D --> E["Assign event identifier and source"]
  E --> F["Sort by normalized time"]
  F --> G["Group events within clock tolerance"]
  G --> H["Interpret sequence with alternatives"]
```

The diagram shows two important gates. Conversion must respect the source format. Grouping accounts for clock tolerance. Interpretation comes last.

### 2.7 Data model for events

A useful event record has fields for event time, time source, timezone rule, precision, event type, object path, image identifier, offset or record, tool, and confidence. Keeping these fields separate allows later filtering. An examiner can, for example, show only events from one clock or one source.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation is a stored value with a source. The examiner records the exact value, the field name, and the tool that read it. Example: the file record for this object reports a modification time of this value, read with this tool version.

### 3.2 Interpretation

Interpretation adds meaning. A cluster of modification times may suggest a bulk operation. A gap may suggest inactivity or missing data. A mismatch between clocks may suggest drift.

Interpretation must not become a claim about a person. A sequence of events does not identify who caused them.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- These events appear in this order after normalization.
- Two sources disagree by this amount.
- This event has this source and this confidence.
- The recorded values use these formats.

Unsupported conclusions include the following.

- A named person performed the actions.
- The events occurred exactly at the displayed times.
- The absence of an event proves that nothing happened.

### 3.4 Artifact creation

File-system events are created by routine operations. Creating a file writes a creation time. Writing content updates modification time. Reading may update access time. Changing permissions updates change time on Unix systems.

Many applications write several files in sequence. That produces clusters of events. A cluster is not automatically suspicious. Software installation and system updates produce large clusters every day.

### 3.5 Reliability and limitations

Reliability depends on clock accuracy, source precision, timezone knowledge, and completeness. A timeline built from one well-synchronized system is more reliable than one built from three systems with unknown drift.

Completeness is rarely guaranteed. Logs rotate. Journals wrap. File records are reused. The examiner states which sources were available and which were not.

### 3.6 Alternative explanations

An event cluster may come from a user, an application, a scheduled task, or an operating system service. A gap may come from inactivity, log rotation, or acquisition limits. A clock jump may come from synchronization or from a manual change. Alternatives belong in the report.

### 3.7 Correlation

Correlation compares events across sources. A file modification can be compared with a log entry. A deletion record can be compared with a process start in `06-Memory-Forensics/`. A connection time can be compared with `07-Network-Forensics/`. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is treating displayed time as absolute truth. The second is ignoring timezone. The third is mixing sources with different clocks without a tolerance. The fourth is treating missing events as proof of no activity. The fifth is claiming that a sequence identifies a person.

### 3.9 Worked sequence

Consider a file whose creation time is 08:00, modification time is 08:05, and access time is 08:10. A journal record at 08:06 mentions the file name. A log entry from another system at 08:04 mentions the same name.

The examiner normalizes all values to UTC and records the timezone rule for each. The second system is known to run two minutes fast. After correction, the log event moves to 08:02. The sequence becomes creation, log, modification, journal, access.

The report presents this as an interpreted sequence with stated corrections. It does not say who created or modified the file. It lists alternatives for the access time, including automated scanning.

---

## 4. Practical Implementation

### 4.1 Safety rules

Parse images or working copies. Do not mount evidence read-write. Write timeline output to a separate directory. Record tool versions and timezone settings.

### 4.2 The mactime tool

The Sleuth Kit produces a body file and then a timeline with `mactime`.

```bash
# Create a timeline from a body file for a date range
mactime -b bodyfile.csv -d 2026-11-01,2026-11-30 > reports/timeline.txt
```

Purpose: sort file-system events by time. Installation: install The Sleuth Kit. Syntax: `mactime -b BODYFILE -d START,END`. Privileges: none. Options: `-b` names the body file, `-d` limits dates, `-z` sets the output timezone. Expected output: rows with time, size, type, mode, owner, and path. Interpretation: each row is a recorded metadata event. Limitation: the tool reports what metadata says, not what happened. Record the timezone flag used.

### 4.3 Plaso and log2timeline

Plaso collects events from many sources through parsers. The `log2timeline.py` command creates a storage file, and `psort.py` exports a timeline.

```bash
# Process an image with Plaso and export a timeline
log2timeline.py --storage-file case.plaso working/evidence.dd
psort.py -o l2tcsv -w reports/super-timeline.csv case.plaso
```

Purpose: build a super timeline from many parsers. Installation: install Plaso from the official project documentation. Syntax: `log2timeline.py --storage-file OUTPUT IMAGE` then `psort.py -o FORMAT -w OUTPUT STORAGE`. Privileges: none for image input. Expected output: a storage file and a CSV timeline. Interpretation: each row carries a parser name and a timestamp description. Limitation: parser coverage varies. Record the Plaso version and parser list. A parser that fails silently produces a gap that looks like inactivity. Check the processing log for errors before trusting output. Code validation: NOT_TESTED.

### 4.4 Python: timestamp analysis

This script converts Windows file time and Unix time to UTC and shows precision limits.

```python
#!/usr/bin/env python3
"""Convert common timestamp formats to UTC datetime values."""
import datetime as dt

WINDOWS_EPOCH = dt.datetime(1601, 1, 1, tzinfo=dt.timezone.utc)
UNIX_EPOCH = dt.datetime(1970, 1, 1, tzinfo=dt.timezone.utc)

def from_filetime(value):
    ticks = value // 10_000_000
    return WINDOWS_EPOCH + dt.timedelta(seconds=ticks)

def from_unix(value):
    return UNIX_EPOCH + dt.timedelta(seconds=value)

def fmt(value, precision):
    return value.isoformat(timespec=precision)

def main():
    samples = [
        ("windows", 133_000_000_000_000_000, "milliseconds"),
        ("unix", 1_700_000_000, "seconds"),
    ]
    for kind, value, precision in samples:
        converted = from_filetime(value) if kind == "windows" else from_unix(value)
        print(kind, fmt(converted, precision))

if __name__ == "__main__":
    main()
```

Objective: demonstrate epoch conversion and precision display. Dependencies: Python 3 standard library. Installation: none. Structure: `from_filetime` divides 100-nanosecond ticks by ten million to get seconds. `from_unix` adds seconds to the Unix epoch. `fmt` limits displayed precision. Execution: `python3 timestamp_analysis.py`. Expected output: two ISO strings. Interpretation: values are illustrative. Real values must come from evidence. Error handling: invalid types raise exceptions. Limitation: timezone is UTC by construction. Code validation: NOT_TESTED.

### 4.5 Python: timeline generation

This script builds a timeline from file-system metadata and writes it as CSV.

```python
#!/usr/bin/env python3
"""Generate a simple file-system timeline from a working directory."""
import csv
import datetime as dt
from pathlib import Path

SOURCE = Path("working/recovered")
OUTPUT = Path("reports/fs-timeline.csv")

def iso(seconds):
    return dt.datetime.fromtimestamp(seconds, tz=dt.timezone.utc).isoformat()

def main():
    events = []
    for path in sorted(SOURCE.rglob("*")):
        if not path.is_file():
            continue
        stat = path.stat()
        events.append((stat.st_mtime, "mtime", str(path)))
        events.append((stat.st_ctime, "ctime", str(path)))
    events.sort(key=lambda item: item[0])
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["time_utc", "event", "path"])
        for seconds, event, name in events:
            writer.writerow([iso(seconds), event, name])
    print(f"Wrote {len(events)} events")

if __name__ == "__main__":
    main()
```

Objective: produce a sorted timeline from metadata. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 generate_timeline.py`. Expected output: a count and a CSV file. Interpretation: `st_ctime` means metadata change time on Unix and creation time on Windows. Record the platform. Error handling: unreadable files stop the run. Limitation: no timezone inference, no journal events, no clock tolerance. Code validation: NOT_TESTED.

### 4.6 Python: duplicate detection as timeline support

Identical content across files can indicate copies at different times. This groups files by hash.

```python
#!/usr/bin/env python3
"""Group files by SHA-256 to support timeline correlation."""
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
            groups[sha256_file(path)].append((path.name, int(path.stat().st_mtime)))
    for digest, entries in groups.items():
        if len(entries) > 1:
            print(digest, entries)

if __name__ == "__main__":
    main()
```

Objective: find identical content across time-stamped files. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 duplicates_timeline.py`. Expected output: illustrative hash and entry pairs. Interpretation: identical hashes mean identical bytes. They do not prove one file was copied from the other. Error handling: unreadable files stop the run. Limitation: no timeline ordering of the pairs is applied. Code validation: NOT_TESTED.

---

## 5. Advanced Analysis

### 5.1 Super timelines and indexing

A super timeline combines file-system, log, registry, and network events. Tools load events into a database for filtering and tagging. An examiner can focus on one host or one time window without rebuilding the timeline.

### 5.2 Clock tolerance and confidence

Events from different clocks need tolerance. The examiner estimates drift from known synchronization records. Events within the tolerance are labeled consistent. Events outside it are flagged for explanation. Confidence labels must be defined in the report.

### 5.3 Encrypted and cloud sources

Encrypted volumes may hide metadata until keys are available. Cloud sync clients write local times that reflect synchronization, not original creation. Those times must be labeled as sync events. See [[Network-File-System-Considerations]].

### 5.4 Anti-forensic indicators

Uniform timestamp values, future timestamps, creation times later than modification times, and missing journals all affect timeline reliability. They are observations. They do not identify who changed the data. A uniform timestamp may come from a tool that set all values, from a copy operation that preserved them, or from a file system with low resolution. Each possibility is recorded.

### 5.5 Research and tool validation

Parsers change. A new file system or application version can introduce new event types. Examiners validate tools with synthetic data where the true sequence is known. Validation results belong in the case record.

### 5.6 Reporting

A report states the sources, formats, timezones, tolerances, and tools. It separates observation, interpretation, and assumption. It never claims that a timeline proves when a person acted.

A good report also includes a short method section. That section names the acquisition method, the image hash, the parsers used, the version of each tool, the timezone rules, and the validation steps. A reader who has only the timeline table cannot judge its reliability. The method section supplies that judgment.

### 5.13 Worked interpretation with alternatives

Consider a timeline with three events on a single host. A file is created at 10:00, modified at 10:03, and a log records a related process at 10:02. All times use the same clock and are recorded in UTC.

The observation is the three values. The interpretation is that the process was recorded between creation and modification. The assumption would be that the process caused the modification. That assumption is not evidence. The modification could have come from another process, a scheduled task, or a service that reacted to the new file.

The report lists at least two alternatives. It states that the same-clock relationship is strong for order but silent on cause. It gives the confidence level for the observed order and withholds confidence from the causal claim.

This pattern applies to every timeline. Order is supported. Cause and authorship require additional evidence.

### 5.14 Large-scale processing

Large investigations may process hundreds of images. A distributed pipeline parses each image, writes events to a shared store, and tags them by case and host. Each event keeps its provenance. Analysts query the store instead of re-parsing images.

Scale introduces new risks. A parser error can affect thousands of events. A timezone setting applied globally can shift an entire host's events. Sampling and validation are even more important at scale. A small set of images with known content is used as a control. If the control fails, the pipeline is fixed before case data is trusted.

### 5.7 Timezone handling in practice

Timezone errors are among the most common problems in timeline work. Consider a device configured for a zone with daylight saving time. An event recorded at 01:30 on the day the clock moves forward is ambiguous. That wall-clock time may occur twice, or not at all, depending on the direction of the change. A local time string without a date cannot be resolved uniquely.

The examiner handles this by recording both the local string and the conversion rule. When the rule is uncertain, both possible UTC values are shown. The report states that the event is ambiguous within that window. This is more honest than choosing one value silently.

Some formats store UTC and then display local time. Others store local time and display it unchanged. A tool that displays local time does not change the stored value. An examiner who exports from two tools may see different strings for the same event. The stored value and the display convention must both be recorded.

### 5.8 Estimating clock drift

Clock drift can be estimated when a system records synchronization events. A log entry that shows a time correction gives a before-and-after relationship. The examiner records the correction amount and the time it was applied. Events before the correction are shifted by one relationship, and events after it by another.

When no synchronization record exists, drift cannot be measured precisely. The examiner states that the clocks are uncorrelated. Events from different systems are then shown in separate columns rather than merged into one strict order. This prevents a false impression of precision.

A practical rule is to group events into buckets when the clock uncertainty is larger than the observed gap. If two clocks may each be wrong by two minutes, a three-minute gap does not establish order. The report labels such events as simultaneous within tolerance.

### 5.9 Comparing timeline sources

The table below compares common timeline sources and the limits each carries.

| Source | Typical precision | Timezone behavior | Main limitation |
|---|---|---|---|
| NTFS file times | 100 nanoseconds nominal | UTC based | Clock may not match nominal precision |
| FAT directory times | Two seconds | Local wall clock | Zone unknown without system settings |
| ext4 timestamps | Nanoseconds | UTC based | Creation time not always present |
| USN journal | File time | UTC based | Wraps on busy volumes |
| Operating system logs | Seconds to milliseconds | Varies by product | Rotation and deletion |
| Network captures | Microseconds | UTC or local by tool | Capture point clock drift |

The table shows why a single ordered list can mislead. Each row has its own uncertainty. A careful timeline keeps source identity visible beside every event.

### 5.10 Completeness and missing events

No timeline is complete. File records are reused. Journals wrap. Logs rotate. Access time updates may be disabled. Acquisition may miss volatile sources entirely. The absence of an event therefore has weak meaning.

An examiner describes which sources were collected and which were not. A statement such as no event was observed in this source is accurate. A statement such as no activity occurred is not supported. The difference matters in reporting.

### 5.11 Validation of a timeline

A timeline is validated before it is used as evidence.

- Re-read a sample of events directly from the image.
- Confirm that conversion used the recorded epoch and timezone.
- Confirm that precision matches the source.
- Confirm that events from different clocks carry a tolerance.
- Confirm that every event has a source and tool version.
- Confirm that assumptions are listed separately from observations.

If any check fails, the timeline is rebuilt. Validation is recorded with the case notes so that another examiner can repeat it.

### 5.12 Interpretation limits

A timeline supports statements about order, not statements about people. It can show that a file changed before a connection. It cannot show which person caused either event. It cannot prove that an event happened at the exact displayed time. It cannot prove that an unrecorded event did not occur.

These limits are not minor caveats. They define what a timeline is. An examiner who states them clearly produces a report that survives review. An examiner who omits them risks presenting inference as fact.

---

## Summary

Timeline reconstruction orders recorded events from several sources. It depends on correct formats, timezone handling, and clock tolerance. File-system metadata is one source among many. Timelines support statements about sequence and correlation. They do not identify people or prove exact human event times. Record sources, tools, and uncertainty with every timeline.

---

## References

- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [Plaso Documentation](https://plaso.readthedocs.io/) — Plaso contributors. Accessed 2026-11-27.
- [Timesketch Documentation](https://timesketch.org/doc/) — Timesketch contributors. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
