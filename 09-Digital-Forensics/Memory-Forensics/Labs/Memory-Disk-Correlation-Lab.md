---
title: Memory Disk Correlation Lab
aliases:
  - Volatility Memory Disk Correlation Lab
tags:
  - digital-forensics
  - memory-forensics
  - lab
  - correlation
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: advanced
---

# Memory Disk Correlation Lab

> [!info]+ Key idea
>
> Combine volatile and persistent sources to test a hypothesis. A process in memory matched with a file on disk is stronger than either alone. Every join must record which source supplied which fact, the timezone used, and where disagreement remains.

## Lab Title

Correlating Volatile Process Evidence with Disk Artifacts and Building a Timeline.


## Objective

The objective of this lab is to practice memory disk correlation on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. The learner should complete the process and shell-history labs and understand file timestamps from `05-File-System-Analysis/`.

## Estimated Completion Time

Five to six hours, including timeline review.

## Learning Objectives

After completing this lab, the learner can:

1. Select memory plugins that support a correlation question.
2. Extract disk-side artifact records from a prepared synthetic image.
3. Join memory and disk observations using documented identifiers.
4. Build a timeline with explicit timezone handling.
5. Separate observation, interpretation, and assumption in a combined finding.
6. Explain why a timestamp does not prove when a person acted.
7. List alternative explanations for agreement and disagreement between sources.


## Prerequisites

Basic operating-system memory concepts. Read `[[RAM-Architecture]]` and `[[Virtual-Memory]]` before starting.

## Background Scenario

The disposable virtual machine used in earlier labs ran a synthetic launcher, a helper, and a shell command. A disk image of the same machine was captured as part of the exercise. The supervisor asks whether memory evidence and disk evidence support the same account of activity. Your task is to enumerate processes and shell history from memory, extract prepared disk artifact records, join the sources, build a timeline, and write a careful finding. All data is synthetic.

## Evidence Description

Two evidence items are used.

1. A verified working copy of a memory image. Volatile artifacts include process structures and shell history buffers.
2. A verified working copy of a synthetic disk image or a prepared artifact export derived from it. Persistent artifacts include a program file and a history file created by the lab setup script.

The disk image is documented using file system concepts from `05-File-System-Analysis/`. This lab does not repeat file system theory. It focuses on the correlation method.

## Evidence Identifiers

| Identifier | Meaning | Example value |
|---|---|---|
| Case identifier | Unique case reference | `LAB-MEM-2026-006` |
| Memory evidence identifier | Unique item reference | `MEM-0006` |
| Disk evidence identifier | Unique item reference | `DSK-0006` |
| Memory image hash | From acquisition record | `<recorded>` |
| Disk image hash | From acquisition record | `<recorded>` |
| Timezone | Timezone used for normalization | `UTC` |
| Timeline output | Derived timeline file | `timeline.csv` |

Keep memory and disk identifiers distinct. Never merge the two images into one file.

## Authorization and Scope

> [!warning]+ Authorized environment only
>
> Use only the synthetic memory image and disk image created for this course. Do not correlate evidence from systems you are not authorized to examine. Do not treat a correlated timestamp as proof of a person's action.

Scope boundaries:

- In scope: two working copies, verified memory plugins, prepared disk artifact records, Python correlation and timeline scripts, and the finding.
- Out of scope: the original images, real hosts, network evidence, and any personal data.
- Stop condition: if either working copy hash fails verification, stop and report the mismatch.

## Required Software

- Volatility 3 with a matching symbol table for the memory image.
- A forensic tool or prepared export for disk artifact metadata from `10-Forensics-Tools/`.
- Python 3 for joining sources and building a timeline.
- A text editor for the finding.
- Documentation of the timezone used by each source.

## Tool Versions

| Tool | Version field | Where recorded |
|---|---|---|
| Volatility 3 | `<from vol --version>` | Finding header |
| Disk artifact tool | `<from tool version output>` | Finding header |
| Plugin names | `<from installed build>` | Finding header |
| Python | `<from python --version>` | Script manifest |

Record observed values only.

## Lab Architecture

```mermaid
flowchart TD
  MEM["Memory working copy"] --> P1["linux.pslist"]
  MEM --> P2["linux.bash"]
  DISK["Disk working copy"] --> D1["Prepared file metadata export"]
  P1 --> J["Python join on identifiers and names"]
  P2 --> J
  D1 --> J
  J --> TZ["Normalize timestamps to UTC"]
  TZ --> TL["Timeline output"]
  TL --> F["Finding with interpretation and limits"]
```

The diagram shows two evidence branches converging on a join. Timezone normalization happens before the timeline is written. The finding states where the sources agree and where they do not. Each branch keeps its own provenance.

## Dataset Source

The memory and disk images come from the same disposable virtual machine created for this course. The setup script created synthetic files, processes, and a shell command. If course-supplied images are used instead, record each dataset name, source URL, and license wording from the exact dataset page. Do not assume redistribution rights.

## Dataset Licensing Information

Learner-created synthetic data has no third-party license conditions for this exercise. Do not include real personal data or credentials. External datasets from NIST CFReDS, Digital Corpora, or DFRWS challenges must be checked item by item. This note asserts no license for any external dataset.

## Setup Instructions

1. Confirm both working copy hashes against their acquisition records.
2. Create an `analysis` directory for this lab.
3. Confirm the memory symbol table matches the image.
4. Confirm `vol -l` lists `linux.pslist` and `linux.bash`.
5. Prepare a disk artifact export with file name, path, and timestamp fields. Use a tool documented in `10-Forensics-Tools/` and record its version.
6. Record the timezone used by the guest and the timezone used for output.
7. Record date, time, and timezone for the lab session.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire memory only from an authorized test VM. Record any visible impact on the guest.

## Evidence Preservation Instructions

1. Run memory plugins against the memory working copy only.
2. Run disk artifact tools against the disk working copy only.
3. Write all exports into separate files in the analysis directory.
4. Capture error logs for every tool.
5. Do not modify either working copy.
6. Keep raw timestamp values alongside normalized values.
7. Do not join the images or rewrite exports after creation.

## Step-by-Step Procedure

1. Run `linux.pslist` and `linux.bash` on the memory working copy.
2. Extract disk artifact metadata from the disk working copy.
3. Inspect the headers of every export and record column names.
4. Join memory processes to disk files by program name or path where documented.
5. Join shell history entries to disk files by command argument where documented.
6. Normalize each timestamp to Coordinated Universal Time and record the rule used.
7. Build a sorted timeline in Python.
8. Identify agreements and disagreements between sources.
9. Write a finding with observation, interpretation, assumption, and alternatives.

## Commands and Code

```bash
# Purpose: enumerate processes from the memory working copy.
vol -f /cases/LAB-MEM-2026-006/working/mem-0006.lime -r csv linux.pslist \
  > /cases/LAB-MEM-2026-006/analysis/pslist.csv \
  2> /cases/LAB-MEM-2026-006/analysis/pslist.err

# Purpose: recover shell history structures from the same image.
vol -f /cases/LAB-MEM-2026-006/working/mem-0006.lime -r csv linux.bash \
  > /cases/LAB-MEM-2026-006/analysis/bash.csv \
  2> /cases/LAB-MEM-2026-006/analysis/bash.err
```

For a Windows image, use `windows.pslist` and `windows.hashdump` for credential material where authorized. Confirm renderer flags in the installed build. Expected output is two CSV files with headers. Empty output requires investigation before interpretation.

```bash
# Purpose: document the disk artifact tool command used for metadata export.
# Use a tool approved by the course and record its exact version.
# Example placeholder command; replace with the documented tool syntax.
<approved-tool> --image /cases/LAB-MEM-2026-006/working/dsk-0006.img --export csv \
  > /cases/LAB-MEM-2026-006/analysis/disk_files.csv \
  2> /cases/LAB-MEM-2026-006/analysis/disk_files.err
```

The placeholder is intentional because tool syntax varies. Do not present it as a captured command. Replace it with the command from the installed tool's documentation and record the version.

```python
import csv
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-006/analysis")

for name in ("pslist.csv", "bash.csv", "disk_files.csv"):
    path = analysis / name
    if not path.exists():
        print(name, "MISSING")
        continue
    with path.open(newline="", encoding="utf-8") as handle:
        reader = csv.DictReader(handle)
        print(name, reader.fieldnames or [])
```

Validation status: NOT_TESTED. The objective is to discover real headers before joining. Dependencies are Python standard library. The script reads derived files only. Key function is `csv.DictReader`. Expected output is a header list per file. A missing file means a prerequisite step failed.

```python
import csv
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-006/analysis")

def load(name):
    path = analysis / name
    with path.open(newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))

processes = load("pslist.csv")
history = load("bash.csv")
files = load("disk_files.csv")

proc_header = list(processes[0].keys()) if processes else []
file_header = list(files[0].keys()) if files else []

name_col = next((c for c in proc_header if "name" in c.lower() or "image" in c.lower()), None)
path_col = next((c for c in file_header if "path" in c.lower() or "name" in c.lower()), None)

proc_names = {str(row.get(name_col, "")).strip() for row in processes} if name_col else set()
file_names = {str(row.get(path_col, "")).strip() for row in files} if path_col else set()

print("process names:", sorted(proc_names))
print("matching disk paths or names:", sorted(proc_names & file_names))
print("process names without disk match:", sorted(proc_names - file_names))
```

Validation status: NOT_TESTED. The objective is a name-based join that acts as a lead generator. Dependencies are Python standard library. The script reads derived files and writes nothing. Key functions are set operations. Expected output is three lists. A limitation is that name matching is weak: a file may be deleted, renamed, or absent from the export. Do not report a missing match as proof of fileless activity.

```python
import csv
from datetime import datetime, timezone
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-006/analysis")
target = analysis / "timeline.csv"

events = []

def add_events(filename, time_column, description_column):
    path = analysis / filename
    if not path.exists():
        return
    with path.open(newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            raw = str(row.get(time_column, "")).strip()
            if not raw:
                continue
            events.append({
                "source": filename,
                "raw_time": raw,
                "description": str(row.get(description_column, "")).strip(),
            })

# Replace column names with those observed in the real headers.
add_events("pslist.csv", "<timestamp column>", "<name column>")
add_events("bash.csv", "<timestamp column>", "<command column>")
add_events("disk_files.csv", "<timestamp column>", "<path column>")

# Sort by raw text only as a first pass. Normalize with a verified parser in production.
events.sort(key=lambda item: item["raw_time"])

with target.open("w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=["source", "raw_time", "description"])
    writer.writeheader()
    writer.writerows(events)

print("timeline rows:", len(events))
```

Validation status: NOT_TESTED. The objective is a transparent timeline assembly. Dependencies are Python standard library. The script reads derived files and writes only to the analysis directory. Key functions are `csv.DictWriter` and sorting. Expected output is a row count and a timeline file. Placeholder column names must be replaced from real headers. Limitations are significant: raw text sorting is not reliable for all formats, and no timezone conversion is performed. A production timeline must normalize to Coordinated Universal Time using a verified parser for each source, preserve raw values, and document clock drift.

## Expected Output

The learner should produce:

1. Memory exports for processes and shell history with error logs.
2. A disk artifact export with its command and tool version recorded.
3. A header discovery report.
4. A name-join report listing matches and unmatched names.
5. A timeline file with source, raw time, and description columns.
6. A finding that separates observation, interpretation, and assumption.

All values must come from the learner's own runs. Placeholders in this note are templates.

## Technical Explanation

### What correlation adds

Correlation joins observations from independent sources. A single source can describe its own view, but it cannot confirm that the view matches another representation of the system. A process in memory and a file on disk are two representations. Agreement supports a statement about both. Disagreement is informative but ambiguous, because it can arise from timing, deletion, incomplete exports, or capture gaps.

The analyst records the join key for every comparison. A name is a weak key because it can be truncated, renamed, or shared. An identifier is stronger when both sources record it. In practice, volatile and persistent sources often share only a name or a path, so the finding must state that the join is weak.

### Independent sources and circular reasoning

Two plugins that read the same kernel structures are not independent witnesses. They are two views of one source. A memory process compared with a disk file is more independent because the mechanisms of creation and storage differ. A baseline written by the same setup script is related to both and should not be treated as fully independent. A packet capture would be independent if it were available.

Circular reasoning occurs when an analyst uses one source to interpret another and then presents both as confirmation. Avoid it by naming each source's mechanism and by stating which facts came from where.

### Time normalization in practice

A timeline is only as trustworthy as its timezone handling. Each source may record time differently. The first rule is to preserve the raw value. The second is to record the conversion rule. The third is to note that a clock can be wrong or changed. Normalizing to Coordinated Universal Time allows ordering but does not fix clock drift.

The Python timeline in this lab is a first-pass sort. It is deliberately transparent rather than clever. A production timeline uses a verified parser for each source format and applies the recorded timezone rule. It keeps raw and normalized values in separate columns. It does not discard rows with unusual values; it flags them for review.

### Reporting joint findings

A joint finding has a fixed shape. First, list each observation with its source. Second, state the join key and its strength. Third, interpret the combined pattern with support. Fourth, name the assumption that goes beyond the evidence. Fifth, list alternatives for both agreement and disagreement. Sixth, state which questions remain unanswered.

This shape prevents the most common error in correlation: treating a tidy timeline as proof of a human narrative. A timestamp records what a system clock reported. A process name records what a structure contained. Neither records a person's intent. The finding stays within those limits.

Correlation joins observations from independent sources. Memory plugins read volatile kernel and user-space structures. Disk tools read persistent file metadata. Agreement between them supports a statement about state across two representations. Disagreement is informative but ambiguous.

A name-based join is the simplest method and the weakest. Process names can be truncated, files can be renamed or deleted, and a path in a shell command may not match a current file. Stronger joins use identifiers that both sources record, but such identifiers are often unavailable across volatile and persistent data. The analyst must state the join key and its limitations.

Timeline construction requires timezone discipline. Each source may use a different clock representation. Normalizing to Coordinated Universal Time is necessary for ordering, but normalization does not fix clock drift. A timestamp records what a system clock reported. It does not prove when a person acted.

### Keeping the two evidence chains separate

The memory chain begins with the memory image hash and ends with plugin exports. The disk chain begins with the disk image hash and ends with artifact metadata. Do not merge the chains. Each export records which chain produced it. When the Python join combines them, it writes the source name into every timeline row so that a reviewer can trace a fact back to its chain.

A join is an analytical operation, not a new evidence item. Its output is derived and must be labeled as such. The raw exports remain unchanged. If a reviewer disagrees with the join key, the original data supports a different join.

### Reviewing the timeline

Before using the timeline, check that every row has a source, a raw time, and a description. Check that placeholder column names were replaced with real ones. Check that the sort rule is documented and that raw values are preserved. Rows with unusual values should be flagged rather than deleted. A timeline is a tool for reasoning, not proof of a sequence of human actions.

## Evidence Interpretation

Observation: a process name in memory matched a file path on disk; a shell history entry referenced a path present in the disk export. Interpretation: the sources are consistent with a program being launched from that path. Assumption: a person intentionally launched it at the recorded time. That assumption needs identity and clock evidence beyond these sources. State it as an assumption.

Where sources disagree, report the disagreement first. Do not select the source that supports a preferred narrative. List explanations such as deletion before disk capture, file rename, incomplete export, and capture gap.

## Alternative Explanations

- Memory process without disk match: deleted file, renamed file, executable from a package path outside the export, or incomplete disk export.
- Disk file without memory process: file not running at capture time, or exited process.
- Shell command without matching file: command failed, path was mistyped, file was removed, or history entry is stale.
- Timestamp disagreement: timezone conversion error, clock drift, or timestamp semantics differ between sources.
- Apparent agreement: both sources reflect the same synthetic setup script rather than independent human activity.

## Validation Procedure

1. Confirm both working copy hashes match their acquisition records.
2. Confirm every export has a header and an error log.
3. Confirm real column names were used in joins and timeline generation.
4. Confirm raw timestamps are preserved alongside normalized values.
5. Confirm timezone and conversion rules are documented.
6. Confirm each disagreement has at least two alternatives.
7. Confirm the finding labels observation, interpretation, and assumption separately.
8. Have a second learner repeat the join and compare results.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- Name joins are weak and can produce false matches.
- Timestamps do not prove human action.
- Disk exports may omit deleted or renamed files.
- Memory captures may omit swapped pages.
- The timeline script performs a first-pass sort only.
- The lab uses synthetic data and a single host.


## Troubleshooting

If no symbols load, record the image build and create or obtain matching symbols. A missing process may have exited before capture. Plugin names change between Volatility versions; confirm them against installed help output.

## Cleanup Instructions

1. Keep all exports, logs, scripts, timeline, and the finding.
2. Do not modify either working copy or either original image.
3. Remove temporary scripts outside the analysis directory.
4. Keep the tool version records with the disk export.
5. Delete the disposable virtual machine when finished.

## Review Questions

1. Why is a name-based join considered weak?
2. What additional evidence would strengthen a correlation finding?
3. Why must raw timestamps be preserved?
4. What does a timestamp prove, and what does it not prove?
5. Name three explanations for a memory process with no matching disk file.
6. How should a finding label observation, interpretation, and assumption?

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility Output Interpretation documentation](https://volatility3.readthedocs.io/en/latest/simple-plugin.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
