---
title: Process Enumeration Lab
aliases:
  - Volatility Process Enumeration Lab
tags:
  - digital-forensics
  - memory-forensics
  - lab
  - processes
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: intermediate
---

# Process Enumeration Lab

> [!info]+ Key idea
>
> Use `windows.pslist`, `linux.pslist`, or `mac.pslist` to observe the kernel's process view at capture time. Preserve full output first, then parse it to check duplicates, missing values, and consistency with a documented baseline.

## Lab Title

Process Enumeration and Baseline Comparison with Verified Volatility Plugins.


## Objective

The objective of this lab is to practice process enumeration on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner should understand process concepts from `06-Operating-System-Security/` and the plugin architecture in [[Volatility-Plugin-Architecture]].

## Estimated Completion Time

Three to four hours, depending on symbol preparation.

## Learning Objectives

After completing this lab, the learner can:

1. Select the correct process enumeration plugin for an image family.
2. Run a verified plugin on a working copy and preserve structured output.
3. Parse plugin output with Python without modifying evidence.
4. Check for duplicate identifiers and missing-value markers.
5. Compare memory findings with a documented process baseline.
6. State what a process list supports and what it does not support.
7. Explain why a missing process is not proof that it never ran.


## Prerequisites

Basic operating-system memory concepts. Read `[[RAM-Architecture]]` and `[[Virtual-Memory]]` before starting.

## Background Scenario

A disposable virtual machine ran a small set of documented synthetic processes before its memory was captured. The lab supervisor kept a baseline list of processes that were started deliberately. Your task is to enumerate processes from the memory image, compare the result with the baseline, and report any difference with alternative explanations. The scenario uses only synthetic data.

## Evidence Description

The evidence is a verified working copy of a memory image. The acquisition record supplies its hash and operating system family. A separate baseline text file records the synthetic processes started by the lab setup script and the time window in which they ran. The baseline is analytical documentation, not original evidence.

The plugin output is derived evidence. It reflects the captured kernel view, not a complete execution history.

## Evidence Identifiers

| Identifier | Meaning | Example value |
|---|---|---|
| Case identifier | Unique case reference | `LAB-MEM-2026-002` |
| Evidence identifier | Unique item reference | `MEM-0002` |
| Image family | Namespace selector | `linux` |
| Baseline file | Documented synthetic processes | `baseline_processes.txt` |
| Output file | Plugin export | `pslist.csv` |
| Timezone | Timezone for recorded times | `UTC` |

The operating system family determines which verified plugin is used: `windows.pslist`, `linux.pslist`, or `mac.pslist`.

## Authorization and Scope

> [!warning]+ Authorized environment only
>
> Run the plugin only on a working copy from an authorized disposable image. Do not analyze a production host. Do not treat a missing process as proof of malicious removal without corroboration.

Scope boundaries:

- In scope: one working copy, one process enumeration plugin, derived output, and the synthetic baseline.
- Out of scope: the original image, other images, and any system outside the laboratory.
- Stop condition: if the plugin reports unsatisfied requirements, stop and resolve symbol readiness using [[Volatility-Symbol-Tables]] before continuing.

## Required Software

- Volatility 3 installed in an activated environment.
- A verified working copy of a memory image.
- A matching symbol table for the image family.
- Python 3 for output parsing.
- A text editor for the finding.

## Tool Versions

| Tool | Version field | Where recorded |
|---|---|---|
| Volatility 3 | `<from vol --version>` | Finding header |
| Plugin name and version | `<from installed build>` | Finding header |
| Symbol source | `<file or package>` | Finding header |
| Python | `<from python --version>` | Script manifest |

Record exact observed values. Do not infer versions from this note.

## Lab Architecture

```mermaid
flowchart TD
  WC["Verified working copy"] --> SYM["Confirm symbol match"]
  SYM --> PLUGIN["Run verified pslist plugin"]
  PLUGIN --> CSV["Structured output file"]
  CSV --> PARSE["Python parse and quality checks"]
  PARSE --> BASE["Compare with synthetic baseline"]
  BASE --> FIND["Finding with observation and alternatives"]
```

The diagram shows the analysis chain. Symbol confirmation precedes the plugin run. Python checks the export before comparison. The finding separates observation from interpretation. Each product is derived output in the analysis directory.

## Dataset Source

Use the working copy from the Memory Acquisition Lab or a course-supplied synthetic image. The dataset was created on a disposable virtual machine with only lab-generated processes. If a course-supplied image is used, record the source URL, dataset name, and license wording from the exact dataset page. Do not assume redistribution rights.

## Dataset Licensing Information

Learner-created synthetic data has no third-party license conditions for this exercise. Do not include real account names or personal files. For external images, consult NIST CFReDS, Digital Corpora, or Volatility Foundation sample pages and record the specific item's terms. This note asserts no license for any external dataset.

## Setup Instructions

1. Confirm the working copy hash against the acquisition record.
2. Create an `analysis` directory for this lab.
3. Confirm Volatility starts and record its version.
4. Confirm the symbol table matches the image family.
5. Obtain the baseline file created by the lab setup script.
6. Record the current date, time, and timezone.
7. Confirm `vol -l` shows the chosen plugin name.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire memory only from an authorized test VM. Record any visible impact on the guest.

## Evidence Preservation Instructions

1. Run the plugin with the working copy path only.
2. Redirect output into the analysis directory.
3. Capture standard error to a separate log file.
4. Never write derived output into the evidence directory.
5. Keep the full unfiltered output before applying any filter.
6. If the plugin fails, preserve the error log and do not overwrite the output file.

## Step-by-Step Procedure

1. Choose the plugin from the image family: `windows.pslist`, `linux.pslist`, or `mac.pslist`.
2. Run the plugin with a structured renderer if the installed build supports it.
3. Save both output and error logs.
4. Open the output file and record the actual column names.
5. Count rows and check for missing-value markers.
6. Check for duplicate process identifiers.
7. Compare process names with the synthetic baseline.
8. Investigate each difference by checking symbol status and capture completeness.
9. Write a finding that separates observation, interpretation, and assumption.
10. List alternative explanations for every difference.

## Commands and Code

```bash
# Purpose: enumerate Linux processes from a verified working copy.
# Installation: Volatility 3 with matching Linux symbol table.
# Privileges: read-only on working copy; write to analysis directory.
# Confirm the renderer flag in vol --help for the installed build.
vol -f /cases/LAB-MEM-2026-002/working/mem-0002.lime -r csv linux.pslist \
  > /cases/LAB-MEM-2026-002/analysis/pslist.csv \
  2> /cases/LAB-MEM-2026-002/analysis/pslist.err
```

For a Windows image, replace the plugin with `windows.pslist`. For macOS, use `mac.pslist`. Expected output is a CSV file with a header row. An empty file with an error log indicates a symbol or layer problem. Do not guess a different plugin name to force output.

```bash
# Purpose: enumerate processes from a Windows image in an alternate run.
vol -f /cases/LAB-MEM-2026-002/working/mem-win.raw -r csv windows.pslist \
  > /cases/LAB-MEM-2026-002/analysis/pslist_win.csv \
  2> /cases/LAB-MEM-2026-002/analysis/pslist_win.err
```

If `-r csv` is unsupported, use text output and adapt the parser. Preserve the exact command in the finding.

```python
import csv
from collections import Counter
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-002/analysis")
source = analysis / "pslist.csv"
quality = analysis / "pslist_quality.txt"

markers = ("unreadable", "unparsable", "notapplicable", "notavailable")

with source.open(newline="", encoding="utf-8") as handle:
    reader = csv.DictReader(handle)
    header = reader.fieldnames or []
    rows = list(reader)

# Identify columns from the actual header. Adjust these names after inspection.
pid_column = "PID" if "PID" in header else header[0]
name_column = next((c for c in header if "name" in c.lower() or "image" in c.lower()), header[1])

ids = [row.get(pid_column, "") for row in rows if row.get(pid_column, "")]
counts = Counter(ids)
duplicates = [key for key, value in counts.items() if value > 1]

marker_rows = 0
for row in rows:
    if any(marker in str(value).lower() for value in row.values() for marker in markers):
        marker_rows += 1

lines = [
    f"columns: {', '.join(header)}",
    f"rows: {len(rows)}",
    f"duplicate_identifiers: {duplicates}",
    f"rows_with_markers: {marker_rows}",
]
quality.write_text("\n".join(lines) + "\n", encoding="utf-8")
print("\n".join(lines))
print("sample names:", sorted({row.get(name_column, "") for row in rows})[:20])
```

Validation status: NOT_TESTED. The objective is a data-quality check and a quick inventory of observed names. Dependencies are Python standard library. The script reads derived output and writes only to the analysis directory. Key functions are `csv.DictReader`, `Counter`, and generator expressions. Expected output is a quality report and a short name list. An error means the export is missing or malformed. A limitation is that guessed column names may be wrong; adjust them after reading the header. The script does not modify evidence.

```python
from pathlib import Path

baseline_path = Path("/cases/LAB-MEM-2026-002/analysis/baseline_processes.txt")
export_path = Path("/cases/LAB-MEM-2026-002/analysis/pslist.csv")

# This comparison uses process names only. It is a lead generator, not attribution.
baseline = {line.strip() for line in baseline_path.read_text(encoding="utf-8").splitlines() if line.strip()}

observed = set()
with export_path.open(newline="", encoding="utf-8") as handle:
    import csv
    for row in csv.DictReader(handle):
        for key, value in row.items():
            if "name" in key.lower() or "image" in key.lower():
                if value:
                    observed.add(str(value))

print("in baseline and observed:", sorted(baseline & observed))
print("in baseline but not observed:", sorted(baseline - observed))
print("observed but not in baseline:", sorted(observed - baseline))
```

Validation status: NOT_TESTED. The objective is a simple set comparison. Dependencies are Python standard library. Expected output is three lists. A limitation is that process names are weak identifiers; a name match does not prove the same process instance. Never report a name difference as malicious without corroboration.

## Expected Output

The learner should produce:

1. A structured process export and a saved error log.
2. A quality report with row count, duplicate identifiers, and marker counts.
3. A baseline comparison listing expected, missing, and unexpected names.
4. A short finding with observation, interpretation, and alternatives.

No output values are supplied by this note. All values come from the learner's run. Column names illustrated here are templates.

## Technical Explanation

### What enumeration means

To enumerate means to list items from a defined source. A process enumeration plugin does not scan every byte of memory looking for process-like patterns. It follows a list maintained by the operating system kernel. That choice makes output fast, structured, and reproducible. It also means the plugin reports the kernel's view, which can differ from the set of programs that have run on the system.

A process that has exited may leave structures in memory that the kernel list no longer contains. A process that was deliberately unlinked from the list may still have valid structures reachable by other means. Neither case is visible in a plain list. The analyst records this limitation and uses other sources when the question demands a stronger claim.

### Why identifiers need validation

A process identifier is a number assigned by the operating system. It can be reused after a process exits. Two rows with the same identifier in one export may therefore represent different process instances at different times, or the export may contain a parsing error. A duplicate is a prompt to investigate, not a conclusion of tampering.

Column names also need validation. An exported header is the authority for a parser. A script that assumes a fixed name may read the wrong column and produce false duplicates. Print the header, choose columns by name, and confirm by inspecting a few rows. This habit is more reliable than memorizing a build's output format.

### Missing-value markers in a process list

A process row may contain a marker when a field cannot be read. Unreadable often means a page was swapped out or not captured. Unparsable often means a structure field did not match the symbol definition. Not applicable may be normal for a particular process state. Not available means a newer plugin or better symbols could supply the value. Each marker should be described in the finding. Replacing a marker with zero hides the limitation.

### Baseline comparison logic

A baseline is a record of expected synthetic processes. It is useful because it is independent of the memory capture. But it is also incomplete by design: a hand-written list rarely includes every system service. A baseline process missing from memory is a lead with several explanations. A memory process missing from the baseline is often a normal service. The comparison produces questions, not verdicts.

A stronger comparison uses a second memory source, such as a tree plugin, because it reads related but distinct fields. Agreement between two plugins increases confidence in the recorded view. It still does not prove human action, which requires identity and clock evidence.

### Reporting discipline

A process finding should state the question, the plugin, the symbol status, the observed rows, and the limitations in separate paragraphs. It should not describe a person's actions. It should list alternatives for any difference from the baseline. It should keep raw values, including raw timestamps, so that another analyst can recheck conversions. This structure makes the finding reviewable even for someone who did not run the commands.

A process enumeration plugin reads kernel tracking structures. On Windows these are process structures; on Linux they are task structures; on macOS they are process structures. The plugin follows a defined list rather than scanning all memory. This makes output fast and structured, but it also means an attacker who removes an entry from that list can hide a process from this view.

A structured renderer produces columns that can be parsed. Column names vary across builds, so a parser must read the header. Duplicate identifiers can occur when an identifier is reused after a process exits. Missing-value markers indicate a field that could not be read or does not apply. Both conditions require explanation, not silent cleanup.

A baseline comparison is a lead generator. A process that appears in the baseline but not in memory may have exited before capture. A process in memory but not in the baseline may be a normal system service omitted from the hand-written list. Neither difference proves malicious activity.

### Questions to ask before writing the finding

Did the plugin name match the image family? Was the symbol match verified? Did the export contain a header and at least one row? Were duplicate identifiers and missing-value markers reviewed? Was the baseline created by the lab setup and free of real data? Does the finding separate observation from interpretation? Each answer should be recorded, not assumed.

A useful final check is to read the finding aloud as three separate statements. The observation should contain only values from the export. The interpretation should use words such as consistent with and suggests. The assumption should name what would be needed to support it. If any sentence mixes these levels, rewrite it.

## Evidence Interpretation

Observation: the plugin returned a specific number of rows with certain identifiers and names. Interpretation: the captured kernel view recorded those processes at capture time. Assumption: the baseline file is complete and accurate. That assumption must be tested; a hand-written baseline often omits system processes. State both limitations in the finding.

Never write that a process "ran at" a time based solely on a memory timestamp. Record the raw value, the timezone used, and clock drift uncertainty.

## Alternative Explanations

- Missing baseline process: exited before capture, swapped out, unlinked from the list, or never started.
- Unexpected process: normal service, lab helper, stale structure, or a process created by the acquisition tool.
- Duplicate identifier: identifier reuse after exit, or a parsing error from a wrong column.
- Missing-value marker: unreadable page, invalid pointer, or a field that does not apply.
- Name mismatch: cast string truncation or a symbol mismatch.

### Final review reminder

Before submitting, read the error log even if the export looks complete. A warning about an unreadable page explains a marker that might otherwise be ignored. Read the header again to confirm that the parser used the real column names. Confirm that the finding names the plugin and the family, and that it does not claim human action from a timestamp. These three checks catch most errors in this exercise.

### Submission check

Confirm that the export, error log, quality report, baseline comparison, and finding are all present. A finding without its export cannot be reviewed. An export without its error log hides warnings. Keep the five products together in the analysis directory.

## Validation Procedure

1. Confirm the working copy hash matches the acquisition record.
2. Confirm the export file has a header and at least one row.
3. Confirm the error log is empty or explains any warning.
4. Confirm the parser used the real column names.
5. Confirm duplicate and marker counts were reviewed, not ignored.
6. Confirm the baseline file was created by the lab setup and contains no real data.
7. Have a second learner rerun the parser and compare the report.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- A list plugin depends on one enumeration source.
- The capture may omit pages.
- Symbol errors can produce plausible but wrong values.
- Process names are weak identifiers.
- The lab uses synthetic processes and does not model sophisticated concealment.
- Timestamps carry clock and timezone uncertainty.


## Troubleshooting

If no symbols load, record the image build and create or obtain matching symbols. A missing process may have exited before capture. Plugin names change between Volatility versions; confirm them against installed help output.

## Cleanup Instructions

1. Keep the export, logs, parser outputs, and finding.
2. Do not modify the working copy.
3. Remove temporary scripts outside the analysis directory.
4. Keep the baseline file with the lab documentation.
5. Delete the disposable virtual machine if it is no longer needed.

## Review Questions

1. Which plugin enumerates processes on Windows, Linux, and macOS?
2. Why must full output be preserved before filtering?
3. What does a duplicate process identifier suggest?
4. Why is a process name a weak identifier?
5. What does a missing-value marker indicate?
6. Give three explanations for a baseline process missing from memory output.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Windows Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [macOS Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-mac-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
