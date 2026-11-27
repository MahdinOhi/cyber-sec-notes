---
title: Mobile Timestamp Lab
aliases:
  - Mobile Timestamp Correlation Lab
tags:
  - digital-forensics
  - mobile-forensics
  - timestamps
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09 Mobile Forensics
difficulty: advanced
---

# Mobile Timestamp Lab

> [!info]+ Key idea
>
> In this lab you collect time values from a synthetic mobile backup in several formats, convert them to one timezone, and build a timeline. You will learn that a timestamp records a system event, not a person's action, and that clock drift and timezone handling limit every conclusion.

> [!warning]+ Scope warning
>
> Use only the prepared synthetic backup. Do not use real personal data. Do not claim that a timestamp proves when a person acted. Record every conversion rule you apply.

## Lab Title

Mobile Timestamp Lab: converting and correlating time values from a synthetic mobile backup into a documented timeline.


## Objective

The objective of this lab is to practice mobile timestamp on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. You should be comfortable with epochs, timezones, and basic Python.

## Estimated Completion Time

150 to 180 minutes. The time covers verification, time value collection, conversion, timeline building, interpretation, and the report.

Time is the most common source of overstatement in a forensic report. A value in a file records what a system wrote. It does not record a person's decision. An application may write a time when it stores a record, when it changes a record, or when it syncs a record. Without the application's logic, the meaning of a column is uncertain. This lab gives you the format in the preparation note. A real case rarely gives you that note.

A timeline is therefore a working hypothesis about ordering. Its rows are observations and conversions. Its ordering is an interpretation. Its confidence column is the honest part. Mark each event with the source that produced it and the rule used to convert it. A reader who disagrees with a conversion can rebuild the timeline from the original values. That is the reason for keeping the originals in the table.

Do not remove the offset row. It is the most instructive value in the lab. It shows how a clock error can change the order of events. A report that silently corrects it hides a real limitation. Mark it, explain it, and move on.

## Learning Objectives

After finishing this lab you can:

1. Identify several timestamp formats in a mobile evidence set.
2. Convert each format to a common timezone while preserving the original value.
3. Explain the difference between a system event time and a person's action time.
4. Recognise the effect of clock drift on a timeline.
5. Build a timeline with a source and confidence field for each event.
6. Give alternative explanations for a gap or an ordering in the timeline.
7. Write a finding that does not overstate a timestamp.

Time values look precise, which makes them easy to overtrust. A printed date carries an air of authority that a stored integer does not. Both are only values written by a system. Neither records a person's action on its own. Keep that thought in front of you throughout this lab.

Another useful practice is to write the conversion rule next to each value as soon as you identify it. Do not wait until the end. A rule recalled from memory days later may be wrong. If you discover that a format was misidentified, correct it in the derived table and record the correction. The original values never change. This is why the raw export and the converted timeline are separate files.

The deliberate offset in the evidence is there to test your honesty, not your arithmetic. A tidy timeline with the offset silently removed would be a worse result than a messy one that flags it. A reviewer learns more from a clearly marked uncertainty than from a clean but unsupported sequence.

Write the conversion rule in the timeline itself. A converted date without a rule is a number that nobody can check. The rule column should name the epoch, the unit, and the target timezone. If a value could not be converted, say so. An empty converted cell with a reason is better than a guessed date.

The confidence column is where you record the offset row. Give it a low value and explain why in the finding. Other events may also deserve reduced confidence if their source is indirect. A timeline with mixed confidence is more honest than one that treats every row alike. A reviewer can then weigh the ordering instead of accepting it wholesale.


## Prerequisites

Basic mobile platform concepts. Read `[[Mobile-Device-Architecture]]` before starting.

## Background Scenario

A training academy supplies a synthetic backup containing an application database, a preference plist, and file system metadata captured during preparation. The values use different formats. Your task is to place them on one timeline and report what the timeline supports. The exercise deliberately includes a value with a clock offset so that you must state uncertainty.

> [!note]+ Fictional scenario
>
> The academy, the case number, the device, and the application are invented. All time values are generated. No real person's activity is represented.

## Evidence Description

The evidence set contains these time sources:

- A database table with a column of Unix epoch seconds.
- A plist with a text date that has no timezone marker.
- File metadata with UTC modification times recorded at preparation.
- One database row whose time value was generated with a deliberate clock offset.

Each source is stored under a hashed name in the backup. The manifest maps each to an original path. The evidence is read-only after verification.

## Evidence Identifiers

Use a fixed identifier scheme.

| Field | Example | Meaning |
|---|---|---|
| Case number | `CASE-2026-TRAIN-13` | The exercise as a whole |
| Item number | `E-1301` | The synthetic backup |
| Sub-item | `E-1301-01` | One time value or event |
| Full reference | `CASE-2026-TRAIN-13/E-1301/E-1301-01` | Unique across the lab |

Record the backup hash and the hash of every copied artifact. Give each timeline event an identifier so it can be referenced in the report.

## Authorization and Scope

The academy brief grants authorization. The scope covers the prepared backup and the derived timeline. Permitted actions are verification, value extraction, conversion, timeline building, and reporting. The scope excludes cloud services, real devices, and network time sources other than the documented preparation record.

Do not adjust a value to make the timeline look tidy. Do not discard the offset value. Record it and state the uncertainty. A corrected value belongs in a derived column with the rule recorded. The original must remain visible. This is the only honest way to show what the evidence contained and what you did with it.

## Required Software

- The prepared synthetic backup.
- SQLite command-line tool.
- A plist reader.
- Python 3.10 or later with the standard library.
- A hash tool and a text editor.

All tools are available without a paid licence.

## Tool Versions

Record observed versions.

| Tool | Baseline | Check command |
|---|---|---|
| SQLite CLI | 3.40 or later | `sqlite3 --version` |
| Python | 3.10 or later | `python3 --version` |
| Hash tool | Coreutils or PowerShell | `sha256sum --version` |

Time conversion results depend on the timezone data on the workstation. Record the workstation timezone and the target timezone.

## Lab Architecture

The diagram shows the timeline workflow.

```mermaid
flowchart TD
  BAK["Synthetic backup"] --> SRC["Extract time values from sources"]
  SRC --> FMT["Identify each format"]
  FMT --> CONV["Convert to common timezone"]
  CONV --> KEEP["Keep original values"]
  KEEP --> LINE["Build timeline with sources"]
  LINE --> OFF["Mark offset value as uncertain"]
  OFF --> FIND["Finding with limits"]
```

The diagram shows that conversion does not replace original values. Every event keeps its source and its original form. The offset value is marked, not removed.

## Dataset Source

The dataset is prepared by the academy from generated source data. It contains no real personal information. If you create the backup yourself, record the generation script and the deliberate offset. No third-party dataset is used.

## Dataset Licensing Information

The synthetic backup is supplied for educational use in this course and carries no third-party personal data restrictions. SQLite is in the public domain. Do not redistribute the evidence set outside the course without permission.

## Setup Instructions

1. Create `lab_original`, `lab_working`, and `lab_output` folders.
2. Copy the backup into `lab_original` and set it read-only.
3. Hash every file and record the digests.
4. Read the metadata plist and record the device identity and stated device timezone.
5. Parse the manifest and copy the database and plist into `lab_working`.
6. Record the preparation time and the documented clock offset from the academy note.
7. Set your working timezone to UTC and record the workstation timezone.

Do not change any value in the evidence. All conversion happens in derived output.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use an emulator, test device or synthetic backup. Never bypass a lock on a personal device.

## Evidence Preservation Instructions

Preserve the backup as original evidence. Work only on copies. Hash each copy and compare with the source. Store conversions and the timeline in `lab_output`. Never write converted values back into a database or plist. A change to an original invalidates the exercise.

## Step-by-Step Procedure

1. Verify the evidence and record hashes.
2. Extract every time value from the database and plist.
3. Identify the format of each value by inspecting samples.
4. Convert each value to UTC and keep the original beside it.
5. Mark the value generated with the deliberate offset.
6. Build a timeline sorted by converted time with columns for source, original value, converted value, and confidence.
7. Examine gaps and ordering. Give alternative explanations.
8. Write a finding that states what the timeline supports and what it does not.

Perform steps in order. Format identification comes before conversion so a wrong epoch is not applied silently. Record the command used to extract each value and the file it produced. A timeline that cannot be reproduced from the notes is of little value. If you use a script, keep the script with the derived output and hash it.

## Commands and Code

The following commands are illustrative. Validation status is `NOT_TESTED`.

```bash
sqlite3 -readonly lab_working/events.db ".schema" > lab_output/schema.txt
sqlite3 -readonly -header -csv lab_working/events.db \
  "SELECT * FROM events LIMIT 50;" > lab_output/events_raw.csv
plutil -p lab_working/settings.plist > lab_output/settings.txt
sha256sum lab_output/* > lab_output/manifest.sha256
```

Purpose: export the schema, export raw values, read a plist, and hash output. Expected output is a schema file, a CSV, a plist dump, and a hash manifest. Errors: a wrong table name fails. Limitations: the commands do not convert time.

A Python conversion script:

```python
# NOT_TESTED - illustrative example for an authorized lab
import csv
import datetime
import sys
from pathlib import Path

source = Path(sys.argv[1])
out = Path(sys.argv[2])
rows = []
with source.open(newline="", encoding="utf-8") as handle:
    for item in csv.DictReader(handle):
        original = item.get("created", "")
        try:
            stamp = int(original)
            converted = datetime.datetime.fromtimestamp(
                stamp, datetime.timezone.utc).isoformat()
        except (ValueError, TypeError, OverflowError):
            converted = "unconvertible"
        item["created_utc"] = converted
        item["confidence"] = "standard"
        rows.append(item)
if rows:
    fields = list(rows[0])
else:
    fields = ["created", "created_utc", "confidence"]
with out.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=fields)
    writer.writeheader()
    writer.writerows(rows)
print(f"converted {len(rows)} rows")
```

The script reads a CSV, adds a UTC value, and writes a new CSV. Execution: `python3 convert_times.py lab_output/events_raw.csv lab_output/timeline.csv`. Expected output is a count. Interpretation: the timeline is derived output. Error handling: bad values are marked unconvertible. Evidence integrity: the raw CSV is read-only input. Limitation: the epoch assumption must be verified against the academy note.

## Expected Output

You should see a schema, a raw value CSV, a plist dump, a timeline CSV with original and converted values, a hash manifest, and a written finding with a timeline table. The deliberate offset value should be marked with reduced confidence. The plist text date should be recorded without an assumed timezone unless the academy note supplies one.

## Technical Explanation

An epoch value counts seconds from a reference date. Converting it requires knowing the reference and the unit. A text date without a timezone is ambiguous. File system modification times are recorded by the file system in UTC. Each source has its own meaning. A database value records what the application stored. A file time records a file system event. Neither records a person's action.

Clock drift shifts all device times by some amount. The academy note documents an offset for one value. Mark that event as uncertain instead of correcting it silently. A timeline is a hypothesis about ordering. Its reliability depends on the sources and the conversions.

The reference date is another source of error. Unix epoch seconds count from 1970. Apple epoch seconds count from a different reference. A value in milliseconds is a thousand times larger than one in seconds. The academy note identifies the format for this lab. In a real case you would verify the format by comparing a known event with both candidate conversions. Record the test values and the result.

A text date may include a timezone offset or may omit it. An omitted offset makes the value ambiguous. Do not assume the device timezone unless a record supports it. If the preparation note gives the device timezone, cite it. If the text date includes an offset, use it. Keep the raw string in the timeline so a reviewer can see what you used.

## Evidence Interpretation

Observation: the database holds epoch values. Observation: the plist holds a text date. Observation: one database row carries the documented offset. Interpretation: the application stored time values in different forms. Uncertainty: the offset row may be out of order relative to other events. The text date has no timezone in the file.

Keep observation and interpretation in different parts of the report. An observation is a value you read from a file. An interpretation is a claim about what that value means. A conclusion about a person is a further step that this lab does not support. When a reader can see the three layers, they can accept the parts they find convincing and question the rest.

Write a timeline table with columns for event identifier, source, original value, converted value, timezone rule, and confidence. State in the finding that the timeline orders system events. Do not state that it orders a person's actions. Add a sentence about the offset row and its effect on the ordering.

A careful finding reads like this. The timeline places these system events in this order under the stated conversions. One row carries a documented offset and is marked low confidence. The ordering of that row relative to its neighbours may change if the offset is corrected. The timeline does not establish who caused any event. This wording gives a reviewer the result and the boundary in the same paragraph.

The timezone rule column matters more than it appears. Two analysts using different rules can place the same value on different calendar dates. Recording the rule removes that ambiguity. If the academy note supplies a timezone for the text date, use it and cite the note. If it does not, leave the value unassigned and say so. An invented timezone is a fabricated fact.

## Alternative Explanations

An event that appears early may have been generated with a wrong clock. A gap may result from missing data rather than inactivity. A text date may use a timezone that the file does not record. A file modification time may reflect a copy operation rather than content creation. List these explanations and state which ones the preparation record rules out.

## Validation Procedure

Confirm the backup hash matches the setup record. Confirm that no original file changed. Recompute one conversion by hand and compare with the script output. Confirm that every timeline row keeps its original value. Confirm that the offset row is marked. Confirm that the text date was not assigned a timezone without a source. Confirm that all outputs appear in the hash manifest. Record each check result.

A second validation step is to sort the timeline twice, once ascending and once descending, and confirm that the same rows appear in both. A missing row in one sort indicates a parsing error. A third step is to confirm that the confidence column contains a value for every row. An empty confidence cell is a gap that a reviewer will notice. These checks are simple but they protect against the most common timeline errors.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The backup is synthetic and small. Real devices use more time formats and more sources. The offset is documented in the exercise note; in a real case it would be hard to detect. Cloud records are outside scope. The timeline covers one snapshot. It cannot reach events that left no surviving artifact.

Real investigations also face clock changes made by a user or by a network update. A device clock may be set wrong at one moment and corrected later. That produces events that appear out of order. A timeline should record such inconsistencies rather than smoothing them over. Label each event with its source and its confidence. The reader can then decide how much weight to give the ordering.


## Troubleshooting

If a backup is encrypted, record the lock state and stop rather than attempting recovery. Missing application data often means it was never included in the backup. Verify the tool supports the installed OS version.

## Cleanup Instructions

Keep the hash record, raw exports, timeline, and report. Delete temporary conversion files that are no longer needed. Do not modify the original backup. If the academy supplied the offset note, keep it with the report. Remove any values copied into personal notes.

## Review Questions

1. What does a database timestamp record?
2. Why keep the original value beside the converted value?
3. How does clock drift affect a timeline?
4. Why is a text date without a timezone ambiguous?
5. What does the offset row change in your finding?
6. Name two alternative explanations for a gap in the timeline.
7. Why must a finding avoid claiming a person's action from a timestamp?

## References

- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) — Apple. Accessed 2026-11-27.
- [SWGDE Digital Evidence Guidance](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [DFRWS](https://www.dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
