---
title: Filesystem Timeline Lab
aliases:
  - File System Timeline Reconstruction Lab
tags:
  - digital-forensics
  - file-system-analysis
  - timeline
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis Labs
difficulty: advanced
---

# Filesystem Timeline Lab

> [!info]+ Key idea
>
> In this lab you build a timeline from synthetic NTFS and ext4 images using The Sleuth Kit body files and a second timeline tool. You will normalize times to UTC, keep raw values, and report what the timeline supports without claiming human action.

---

## Lab Title

File System Timeline Reconstruction from Synthetic NTFS and ext4 Images


## Objective

The objective of this lab is to practice filesystem timeline on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. You should have completed the earlier file system labs and be comfortable with shell redirection and CSV output.

## Estimated Completion Time

Four to six hours. Add time if you install Plaso from a package or virtual environment for the first time.

## Learning Objectives

After completing this lab you can:

1. Reuse synthetic images as a controlled timeline dataset with known ground truth.
2. Produce a The Sleuth Kit body file from an ext4 image and an NTFS image.
3. Convert body files into a readable timeline with `mactime`.
4. Use a second timeline tool and compare results.
5. Normalize timestamps to UTC and record the timezone source.
6. Correlate file system events with USN journal records where available.
7. Explain clock drift and its effect on a timeline.
8. Write a finding that separates observation, interpretation, and assumption.


## Prerequisites

Understanding of files, directories and metadata. Read `[[File-System-Fundamentals]]` before starting.

## Background Scenario

A training organization asks you to reconstruct a timeline from two synthetic images. The images were created in earlier labs with a known sequence of file creation, modification, and deletion. The organization wants to know whether a timeline built from file system metadata can recover that sequence.

You are the examiner. You know the ground truth from the setup steps, but your report must be based on the evidence in the images. Do not use your knowledge of the setup as evidence.

## Evidence Description

The evidence consists of synthetic ext4 and NTFS images. Each contains a root file, a subdirectory, a modified file, and a deleted file. The ext4 image provides inode times including deletion time. The NTFS image provides eight timestamps per record and, if enabled, a USN journal.

A timeline is a sorted list of events with a time, a source, and a description. A file system timeline is not a record of human actions. It is a record of file system metadata changes. The examiner must add external sources before making claims about people.

## Evidence Identifiers

| Field | Example value |
|---|---|
| Case identifier | CASE-FSA-2026-007 |
| Evidence identifier ext4 | EV-FSA-2026-007-EXT4TL |
| Evidence identifier NTFS | EV-FSA-2026-007-NTFSTL |
| Original location | `/cases/CASE-FSA-2026-007/original/` |
| Working copy location | `/cases/CASE-FSA-2026-007/working/` |
| Output location | `/cases/CASE-FSA-2026-007/output/` |
| Collector | Learner name or pseudonym |
| Collection date and time | Record local time and UTC |
| Timezone of source system | Record offset from UTC |
| Timezone of analysis system | Record offset from UTC |
| Acquisition method | Synthetic images from earlier labs |
| Hash algorithm | SHA-256 |
| Hash values | Record both images |
| Verification status | Record after verification |

## Authorization and Scope

Use only disposable virtual machines and synthetic images. Do not build a timeline from a real system disk. Do not write timeline output into the original directory.

The scope is timeline construction and interpretation. You are not asked to analyze registry hives, event logs, memory, or network captures. If you extend the exercise, add those sources in a new lab with a new dataset.

## Required Software

1. Linux virtual machine with The Sleuth Kit for `fls`, `istat`, and `mactime`.
2. Plaso if available, with `log2timeline.py` and `psort.py`.
3. Python 3.9 or newer.
4. `sha256sum`, `sort`, and a text editor.
5. Synthetic ext4 and NTFS images from the earlier labs.

Check whether your distribution provides Plaso. Tool names differ between versions. Record the exact commands you used.

## Tool Versions

| Tool | Command to check | Example output | Your recorded version |
|---|---|---|---|
| Linux kernel | `uname -r` | 6.1.0 | Record |
| `fls` | `fls -V` | 4.12.0 | Record |
| `mactime` | `mactime -V` | 4.12.0 | Record |
| Plaso | `log2timeline.py --version` | 20240308 | Record |
| `psort.py` | `psort.py --version` | 20240308 | Record |
| Python | `python3 --version` | 3.11.2 | Record |

## Lab Architecture

```mermaid
flowchart TD
  A["Synthetic images"] --> B["Hash originals"]
  B --> C["Verified working copies"]
  C --> D["fls body files"]
  C --> E["Plaso processing"]
  D --> F["mactime timeline"]
  E --> G["psort timeline"]
  F --> H["Normalize to UTC"]
  G --> H
  H --> I["Correlate with USN records"]
  I --> J["Structured finding"]
```

The diagram shows two independent timeline paths. Agreement between them increases confidence. Disagreement is a finding to explain, not an error to hide.

## Dataset Source

The datasets are the synthetic images created in the ext4 Metadata Lab and the NTFS Metadata or USN Journal Lab. They are original locally generated material with known setup steps. No third-party dataset or real personal data is used.

If you did not keep those images, recreate them with the setup instructions in those labs. Record the source lab and the image hash.

## Dataset Licensing Information

The images are original synthetic data generated by the learner. No external personal data or copyrighted content is included. The learner controls their use. Tool licenses are separate. The Sleuth Kit and Plaso are open-source projects with their own terms. Verify current terms on official project pages.

## Setup Instructions

1. Copy the synthetic ext4 and NTFS images into the original directory.
2. Hash both images and record the values.
3. Create working copies and verify their hashes.
4. Record the timezone of the analysis system.
5. Generate a body file from each image with `fls`.
6. Generate a readable timeline with `mactime`.
7. Process each image with Plaso and sort the output.
8. Compare the two timelines for the same files.
9. Correlate NTFS events with USN records if present.
10. Write a finding with observation, interpretation, and assumption columns.

Validation status for all code is `NOT_TESTED`. Output shown is illustrative and not captured.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Mount evidence images read-only with `norecovery` where the tool supports it.

## Evidence Preservation Instructions

Treat both images as evidence. Never mount them read-write and never write timeline output into the original directory. Body files and CSV output are derived evidence. Label them as such.

Record timezone settings before starting. A tool that displays local time and a tool that displays UTC can appear to disagree by exactly the timezone offset.

## Step-by-Step Procedure

1. Record identifiers, hashes, and timezones.
2. Generate a body file from the ext4 image.
3. Generate a body file from the NTFS image, including deleted entries.
4. Convert each body file with `mactime`.
5. Process each image with Plaso.
6. Sort Plaso output with `psort.py`.
7. Compare event counts and event order for selected files.
8. Add USN records for the NTFS image if available.
9. Estimate clock drift from the known setup times in the lab notes.
10. Write the final finding.

## Commands and Code

Generate body files with The Sleuth Kit.

```bash
mkdir -p /cases/CASE-FSA-2026-007/{original,working,output}
cp /cases/CASE-FSA-2026-004/working/ext4_working.img /cases/CASE-FSA-2026-007/original/tl_ext4.img
cp /cases/CASE-FSA-2026-003/working/usn_working.img /cases/CASE-FSA-2026-007/original/tl_ntfs.img
cd /cases/CASE-FSA-2026-007/original
sha256sum tl_ext4.img tl_ntfs.img | tee /cases/CASE-FSA-2026-007/output/original.sha256
cp tl_ext4.img /cases/CASE-FSA-2026-007/working/
cp tl_ntfs.img /cases/CASE-FSA-2026-007/working/

fls -r -p -m /cases/CASE-FSA-2026-007/working/tl_ext4.img > /cases/CASE-FSA-2026-007/output/body_ext4.txt
fls -r -p -m -d /cases/CASE-FSA-2026-007/working/tl_ntfs.img > /cases/CASE-FSA-2026-007/output/body_ntfs.txt
```

Purpose: `fls -m` writes a body file, a pipe-delimited format that carries timestamps for each name. `-d` includes deleted entries. Expected output is two text files. Interpretation: each line contributes multiple timestamp events.

Generate readable timelines.

```bash
mactime -b /cases/CASE-FSA-2026-007/output/body_ext4.txt -d > /cases/CASE-FSA-2026-007/output/mactime_ext4.csv
mactime -b /cases/CASE-FSA-2026-007/output/body_ntfs.txt -d > /cases/CASE-FSA-2026-007/output/mactime_ntfs.csv
```

Purpose: convert body files into a comma-separated timeline. `-b` selects the body file. `-d` produces CSV output. Expected output includes rows with a date, size, type, mode, owner, group, inode, and file name.

Process with Plaso.

```bash
log2timeline.py --storage-file /cases/CASE-FSA-2026-007/output/plaso.plaso /cases/CASE-FSA-2026-007/working/tl_ntfs.img
psort.py -o l2tcsv -w /cases/CASE-FSA-2026-007/output/plaso_ntfs.csv /cases/CASE-FSA-2026-007/output/plaso.plaso
```

Purpose: extract events with Plaso and sort them into CSV. Tool names vary by version. Check `log2timeline.py --help` on your system. Expected output is a storage file and a CSV file. Interpretation: compare event times with the `mactime` output. Differences can come from timezone handling or from different source coverage.

Python comparison of two timelines.

```python
# Objective: compare event dates from two timeline files
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import csv
from pathlib import Path

BASE = Path("/cases/CASE-FSA-2026-007/output")

def load(path):
    events = []
    with path.open(newline="", encoding="utf-8", errors="replace") as handle:
        for row in csv.reader(handle):
            if row and row[0].lower().startswith("date"):
                continue
            if len(row) > 8:
                events.append((row[0], row[-1]))
    return events

a = load(BASE / "mactime_ntfs.csv")
b = load(BASE / "plaso_ntfs.csv")
print("tsk_events", len(a), "plaso_events", len(b))
print("tsk_first", a[:3])
print("plaso_first", b[:3])
```

The script reads both CSV files, skips a header row, and prints counts and first events. Interpretation: agreement on order is more useful than exact equality of counts. Different tools extract different event sources. Evidence integrity: the script reads derived output only.

## Expected Output

The following output is illustrative and was not captured from a real run.

```text
tsk_events 48 plaso_events 61
tsk_first [('Thu Jan 15 2026 10:00:00', '/docs/first.txt')]
plaso_first [('2026-01-15T10:00:00+00:00', '/docs/first.txt')]
```

The two formats show the same event at the same moment when timezone handling is correct. A one-hour difference indicates a timezone offset. A several-hour difference suggests a different clock source.

## Technical Explanation

A body file records timestamps from file metadata in a format that `mactime` can sort. Each file can contribute several events. NTFS records contribute eight timestamps per file. ext4 inodes contribute access, change, modification, deletion, and creation times where present.

Plaso processes many sources, not only file system metadata. Its output includes a parser name for each event. This helps an examiner trace an event back to its source. Comparing two tools is good practice because no single parser covers every artifact.

UTC normalization is essential. A tool that displays local time can shift every event by the timezone offset. Daylight saving time adds another shift. The examiner should keep raw values and record the conversion method.

Clock drift is the difference between the system clock and a reliable time source. In this lab, the setup times are known. Comparing recorded times with setup times demonstrates drift. In a real case, the examiner uses an independent source such as a server log.

### Extended Notes on Timeline Construction

A body file is an intermediate artifact. It is not a timeline until a tool sorts it. Each line in a body file carries several timestamps for one file. `mactime` expands those values into separate events. This is why event counts are larger than name counts. An examiner who compares a name count with an event count will be confused. Compare names with names and events with events.

The `-m` flag on `fls` writes the body format. The `-d` flag includes deleted entries. Without `-d`, deleted files are absent from the timeline. A timeline that omits deleted entries gives an incomplete picture of past activity. Record whether you used the flag.

Plaso records a parser name for each event. The parser name tells you which artifact produced the event. This is more informative than a generic type label. An event from the file system parser and an event from a log parser may share a timestamp but have different meaning. Keep the parser name in your notes and in any exported table.

Different tools cover different sources. The Sleuth Kit body file path covers file system metadata. Plaso may cover file system metadata plus logs and other artifacts. A difference in event count is expected. The examiner should compare the events for the same file rather than the total counts. Agreement on order for a known sequence is the useful validation.

Timestamps should be normalized to UTC before comparison. A tool that outputs local time must be labelled. A tool that outputs UTC with an explicit offset is preferred. Record the timezone of the analysis system and the timezone of the source system. If they differ, the apparent order of events near midnight can change.

Clock drift becomes visible when you compare the known setup times with the recorded times. In this lab the difference is small. In a real case, use a server log or another external source. Report the drift as an estimate with a range. Do not silently correct every event, because the correction is an assumption.

Deleted entries need careful wording. An asterisk in `fls` output and an event marked deleted in a timeline both describe metadata state at acquisition. They do not give a deletion time. The deletion time in ext4 is a useful field. NTFS does not store one in the record. A timeline that shows a deletion event for NTFS must explain that the time is inferred from other sources.

### Correlating With the USN Journal

If the NTFS image contains a USN journal, extract the `$J` stream and add its records as a separate source. Join on file reference. The USN value gives a sequence that can be compared with the order of file system events. A rename record supports a name change seen in the directory tree. A data overwrite record supports a modification time change. Keep the USN source labelled so a reviewer can tell it apart from MFT timestamps.

## Evidence Interpretation

| Statement | Category | Basis |
|---|---|---|
| Two tools list the same file at the same moment | Observation | Timeline comparison |
| The file was modified before it was deleted | Interpretation | Event order |
| A person performed the modification at that time | Assumption | Identity not recorded |
| The system clock matched real time | Assumption | No independent check in evidence |

Report events as file system metadata changes. Add the source tool and source artifact for each event. State that timeline order is more reliable than absolute time when clocks are uncertain.

## Alternative Explanations

A modification event can come from a write, a copy, a restore, or a timestamp change. A deletion event in ext4 can come from normal replacement. A gap in a timeline can come from record reuse, journal wrap, or a parser that skipped a source. A disagreement between tools can come from timezone handling or different source coverage. Each alternative should be listed.

### Reporting Checklist

A timeline finding must record the source of every event. Use four fields: source artifact, parser name, normalized UTC time, and event description. A timestamp without a source is not useful because the reader cannot judge its reliability. Plaso provides a parser name for each event. The Sleuth Kit body file path should be labelled with the file system and the flags used.

Record the timezone of the analysis system and of the source system. State the conversion method. A difference between two tools that equals the timezone offset is a display issue. A difference that is not an offset must be investigated as a clock or parser issue.

Separate event order from absolute time. USN values and checkpoint identifiers give order. File timestamps give wall-clock values that depend on the clock. A report should say that event A preceded event B in the change sequence. It should not say that a person acted at a precise second unless independent time evidence exists.

List the alternative explanations for each event of interest. A modification event may come from a write, a copy, a restore, or a changed timestamp. A deleted entry may come from a delete, a move, or a failed create. A missing event may come from record reuse or from a parser that did not cover that source.

The limitations section must mention that the dataset is synthetic and small. It must state that registry, event log, memory, and network sources were not used. It must state that clock drift was demonstrated but not corrected with a real external source. It must state that all shown output is illustrative and was not captured from a real run.

## Validation Procedure

1. Confirm that both original hashes are unchanged after analysis.
2. Confirm that working copy hashes match the originals.
3. Confirm that the timezone of the analysis system is recorded.
4. Confirm that both tools report the same order for the known setup sequence.
5. Confirm that UTC conversions agree within one second.
6. Confirm that deleted entries appear in the NTFS body file.
7. Confirm that each Plaso event has a parser name and source.
8. Record tool versions and command lines.

A matching hash supports integrity. It does not prove authenticity or correct collection.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The dataset is small and synthetic. It does not cover registry events, event logs, memory, or network sources. Timeline tools differ in coverage and output format. Clock drift is demonstrated but not corrected with a real external source. Correlating multiple sources is the subject of further study. All output shown is illustrative and labelled `NOT_TESTED`.


## Troubleshooting

If a parser reports an unsupported feature, record the tool version and use a second parser. Missing metadata does not prove the file was never present. Timezone errors often invert event order; normalize to UTC.

## Cleanup Instructions

1. Keep both original images and the hash manifest.
2. Archive body files, CSV output, and scripts under the output directory.
3. Do not delete case records.
4. Remove temporary files only from the output directory if needed.
5. Record the end time of the lab.
6. Shut down the virtual machine after saving notes.

## Review Questions

1. What is a body file and which tool consumes it?
2. Why does one file produce several timeline events?
3. Why is UTC normalization necessary?
4. How does clock drift affect a timeline?
5. What does a parser name in Plaso output tell you?
6. Why is event order more reliable than absolute time?
7. What alternative explanations exist for a modification event?

## References

- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [Plaso documentation](https://plaso.readthedocs.io/en/latest/) — Plaso Project. Accessed 2026-11-27.
- [mactime manual page](https://man7.org/linux/man-pages/man1/mactime.1.html) — Linux man-pages project. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
