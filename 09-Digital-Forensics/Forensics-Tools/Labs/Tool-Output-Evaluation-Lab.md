---
title: Tool Output Evaluation Lab
aliases:
  - Tool Output Evaluation Lab
tags:
  - digital-forensics
  - forensics-tools
  - evaluation
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 10 Forensics Tools
difficulty: intermediate
---

# Tool Output Evaluation Lab

> [!info]+ Key idea
>
> Tool output is not proof. In this lab you run two parsers on the same synthetic evidence, evaluate each row against the source, and classify discrepancies as parser assumptions, scope differences, or genuine contradictions.

## Lab Title

Tool Output Evaluation Lab: testing parser rows against source artefacts on a synthetic data set.


## Objective

The objective of this lab is to practice tool output evaluation on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should be comfortable with command-line tools and with the idea of a working copy. No prior experience with the specific parsers is required.

## Estimated Completion Time

180 to 240 minutes. The time covers setup, two parser runs, row-by-row evaluation, classification of differences, and a written report.

## Learning Objectives

After finishing this lab you can:

1. Describe the difference between a parser row and a source artefact.
2. Verify parsed rows against raw data.
3. Classify a discrepancy as scope, assumption, or contradiction.
4. Identify false positives and false negatives in a controlled set.
5. Record the settings that affect tool output.
6. Write a finding that separates observation, interpretation, and assumption.
7. Explain why agreement between tools is supporting evidence, not proof.


## Prerequisites

Familiarity with the underlying forensic domain. Read the related domain and tool notes before starting.

## Background Scenario

A training coordinator gives you a synthetic evidence folder containing a small SQLite database, a text configuration file, and an EVTX file. Two parsers are approved for the lab. You must run both, compare their output with the source files, and evaluate which rows are supported.

The case is fictional. All values are generated. You work in an isolated virtual machine. Your task is evaluation, not tool promotion.

> [!warning]+ Ethical boundary
>
> Do not run tools on real case data during this exercise. Do not publish synthetic output as if it came from a real investigation. Do not alter the source artefacts to make a parser look correct.

## Evidence Description

The evidence folder contains:

- A SQLite database with a messages table containing five generated rows, one of which uses an unusual timestamp format.
- A text configuration file with three key-value pairs.
- An EVTX file with a small set of generated events, including one event ID that has no map in one parser.
- A manifest of expected values supplied by the coordinator for evaluation only.

The manifest is not evidence. It is an answer key used to test your evaluation method.

## Evidence Identifiers

| Identifier | Value or rule | Purpose |
|---|---|---|
| Case number | `LAB-TOOL-04` | Labels all outputs |
| Evidence item | `EVAL-001` | Synthetic evidence folder |
| Source folder | `lab-eval-set` | Working copy location |
| Hash manifest | SHA-256 of every source file | Verifies inputs |
| Answer key | Coordinator manifest | Used only for validation |
| Parser A | Tool and version recorded | First output |
| Parser B | Tool and version recorded | Second output |
| Examiner | Your laboratory alias | Appears in notes |

## Authorization and Scope

You are authorised to run the two approved parsers on `EVAL-001` inside the laboratory. You may not connect to external services, may not install unapproved tools, and may not modify the source artefacts. All output goes to the case output directory.

## Required Software

- Parser A: a structured artefact parser such as [[ALEAPP]] or [[EvtxECmd]].
- Parser B: a second parser of the same or a different family, such as [[SQLite-Browser]] or [[Hayabusa]].
- A hashing utility.
- A spreadsheet or text editor for the evaluation table.
- An isolated virtual machine.

## Tool Versions

Record exact versions before starting.

| Tool | Version | Settings to record |
|---|---|---|
| Parser A | From help or About | Modules, filters, timezone |
| Parser B | From help or About | Modules, filters, timezone |
| Hash utility | From help | Algorithm |
| Spreadsheet | Version | Used for table only |

## Lab Architecture

```mermaid
flowchart TD
  A["Synthetic evidence folder"] --> B["Hash all source files"]
  B --> C["Parser A run"]
  B --> D["Parser B run"]
  C --> E["Output A rows"]
  D --> F["Output B rows"]
  E --> G["Evaluation table"]
  F --> G
  B --> H["Direct source inspection"]
  H --> G
  G --> I["Classification and report"]
```

Three views feed the evaluation table: two parser outputs and direct source inspection. Direct inspection is the control. The answer key is consulted only after your classification is complete.

## Dataset Source

The primary dataset is generated for this lab by the training coordinator. It contains synthetic messages, configuration values, and events. No real personal information is present.

If your course substitutes a public dataset, record its exact source, URL, file name, and download date here. Verify the licence shown by the provider before use.

## Dataset Licensing Information

The synthetic dataset is teaching material created for this lab. It carries no third-party licence obligations. You may use it in the laboratory and describe the results in a report. Do not redistribute the raw files outside the course.

For a substituted public dataset, record the licence statement from the source page and any attribution requirement. A dataset being downloadable is not proof that it is redistributable. If terms are unclear, do not use it.

## Setup Instructions

1. Create the case directories.

```bash
mkdir -p /case/lab04/evidence /case/lab04/output/parserA /case/lab04/output/parserB /case/lab04/notes
```

2. Copy the supplied evidence folder into the working area.
3. Hash every source file.

```bash
cd /case/lab04/evidence/lab-eval-set
sha256sum * > /case/lab04/notes/source-hashes.txt
```

4. Confirm both parsers are installed and record versions.
5. Do not open the coordinator answer key yet.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Run tools against working copies only. Record the installed tool version before analysis.

## Evidence Preservation Instructions

All parsing reads the working copy. Output goes to separate directories. Hash the source files again after both runs. If a source hash changed, stop and report the incident. Parser A and Parser B must never write into the evidence folder.

Keep the answer key in a separate location and open it only after you have completed your own classification.

## Step-by-Step Procedure

1. Run Parser A on the evidence folder with recorded options.
2. Run Parser B on the same folder with recorded options.
3. Save both outputs.
4. Open each source file directly. For the database, run a SELECT query. For the text file, read the lines. For the EVTX file, use an event viewer or parser at field level.
5. Build the evaluation table with columns: source row, Parser A value, Parser B value, direct observation, classification, confidence.
6. Classify each difference as scope, assumption, contradiction, or unknown.
7. Identify at least one row supported by all views.
8. Identify at least one row supported by one view only.
9. Open the answer key and compare with your classification.
10. Write the report with observation, interpretation, and assumption separated.

## Commands and Code

Database verification query. Validation status: NOT_TESTED; adapt table and column names to the supplied database.

```sql
SELECT rowid, timestamp, sender, body FROM messages ORDER BY rowid;
```

This reads all rows without changing the database. Copy the result into the evaluation table as the direct observation.

Hash verification after parsing:

```bash
cd /case/lab04/evidence/lab-eval-set
sha256sum -c /case/lab04/notes/source-hashes.txt
```

`sha256sum -c` re-checks every listed file. Expected output is one `OK` line per file. Any `FAILED` line is an incident to report.

Parser invocation examples depend on the chosen tools. A structured example for a SQLite extraction:

```bash
sqlite3 /case/lab04/evidence/lab-eval-set/chat.db \
  "SELECT rowid,timestamp,sender,body FROM messages;" \
  > /case/lab04/output/parserB/direct-messages.txt
```

This produces a plain text control output. Record the query exactly.

## Expected Output

Illustrative expected observations, not fabricated output:

- Parser A produces rows from at least two artefact types.
- Parser B produces rows from at least one overlapping artefact type.
- Direct inspection shows five message rows in the database.
- One parser may render an unusual timestamp differently or omit it.
- One EVTX event may appear in one parser but not the other because of mapping coverage.
- Source hashes remain unchanged after both runs.

Exact values are dataset-specific. Do not copy values from this note.

## Technical Explanation

A parser applies assumptions. It searches known paths, selects known tables, converts timestamps using a stated format, and maps fields to names. A row is the product of those assumptions. When a row is missing, the cause may be that the artefact was outside the parser's path list, that a schema differed, or that an extraction filter excluded the file.

Agreement between two parsers is supporting evidence because two independent assumption sets produced the same observation. It is not proof: the tools may share a library or a rule set. Disagreement is more informative. Classify it carefully before deciding which output to trust.

See [[Forensic-Examination-vs-Analysis]] for the general distinction between examination output and analysis. See [[SQLite-Forensics]] and [[File-Timestamps]] for artefact semantics.

## Evidence Interpretation

Observation: both parsers reported the same four message rows, and direct inspection confirmed them. This supports the statement that those rows exist in the database.

Interpretation: the parsers handled the ordinary timestamp format correctly. This is supported by agreement with direct inspection.

Assumption: the database rows represent real messages sent by the named users. This is not supported by the parser output alone. In this lab we know the data is synthetic; in a real case it would require device attribution.

For a row reported by only one parser, state the observation and then list the possible causes. Do not label the other parser wrong until you have checked scope and settings.

## Alternative Explanations

- A missing row can result from a module disabled by a profile.
- A timestamp difference can result from timezone or conversion assumptions.
- An unmapped event can be present in the EVTX file but absent from a mapped CSV.
- A parser can report a value from a WAL file that direct inspection missed.
- Two parsers can agree because they share a library, not because the value is correct.

State these alternatives for each discrepancy in your table.

## Validation Procedure

1. Confirm source hashes before and after.
2. Confirm each parser run used the recorded settings.
3. Compare your classification with the coordinator answer key only after completion.
4. Re-run one parser and compare output hashes for determinism.
5. Verify one row at raw byte or database-page level where feasible.
6. Archive the evaluation table, outputs, commands, and hashes.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses a small synthetic set. It cannot reveal all parser failure modes. Real evidence has larger scale, damaged structures, and more varied schemas.

Parser evaluation limitations:

- A controlled set rewards known patterns.
- A parser may behave differently under load.
- The answer key covers only seeded cases.
- Agreement does not guarantee correctness for unseen data.

Analyst limitations:

- Manual comparison is slow and error prone.
- Confirmation bias can favour the first tool used.
- A classification of unknown is acceptable; do not force a conclusion.


## Troubleshooting

If a command fails, confirm the installed version and its help output. A tool that outputs no records may need a different input format. Never treat an empty result as a negative finding without a second method.

## Cleanup Instructions

1. Close all parsers and save outputs.
2. Verify source hashes again.
3. Archive the evaluation table and report.
4. Keep the answer key separate from the case record unless the coordinator asks otherwise.
5. Delete temporary spreadsheets that contain generated credentials, if any.
6. Do not delete the evidence folder.

### Writing the evaluation report

The value of this lab is the method, not the particular parser output. The report should show that method clearly.

Start with the evaluation question and the settings. Name both parsers, their versions, the modules or filters used, and the input hashes. Without these, a reader cannot tell whether a difference came from the evidence or from configuration. State that the answer key was sealed until after the classification. That detail protects the exercise from hindsight.

The main table presents each evaluated row. Columns should include the source row identifier, the value from Parser A, the value from Parser B, the direct observation, the classification, and the confidence. Use short classifications: scope, assumption, contradiction, or unknown. "Unknown" is an acceptable result. Do not force every difference into a confident category.

| Classification | Meaning | Example from this lab |
|---|---|---|
| Scope | Tool was not asked to examine this artefact | Module disabled by profile |
| Assumption | Tool interpreted source differently | Timestamp conversion format |
| Contradiction | Two views cannot both describe the same bytes | Conflicting row values |
| Unknown | Insufficient information to decide | Source file missing from working copy |

The interpretation section explains what agreement means. Two parsers agreeing supports an observation when their assumption sets differ. If they share a library or a rule set, agreement is weaker. State which is the case where known. Agreement never establishes authorship or intent.

The assumption section lists what the case cannot show from parser output. The database rows are synthetic. The account identifiers do not identify real people. The timestamp conversion was chosen by the module author. These are limits of the data and the tools, not findings.

The validation comparison with the answer key comes last. Report how many classifications changed after opening it. If none changed, say that the method matched the seeded expectations. If some changed, explain what information the key provided that tool output could not. Do not rewrite the earlier table silently; keep a short addendum showing the change.

Limitations include the small dataset, the controlled nature of the seeded errors, and the version dependence of both parsers. A larger case has more varied schemas and more damaged structures. State that the exercise demonstrates a method rather than measuring general parser accuracy.

### Extending the exercise

For a stronger exercise, ask a partner to run the parsers with different settings and compare results again. A settings difference is a legitimate source of disagreement. Record it as a scope or assumption difference rather than a tool defect. This teaches that reproducibility depends on recording configuration, not just naming the tool.

### Preventing confirmation bias

Evaluation invites bias. Once an examiner believes a tool is reliable, they tend to accept its rows. Once they believe it is flawed, they scrutinise it. This lab counters bias by requiring a direct source check for every evaluated row and by sealing the answer key until classification is complete.

A useful rule is to treat every parser output as a claim. The claim is tested against the source. Agreement is recorded as agreement, not as truth. Disagreement is classified before explanation. Only after classification does the analyst consider which tool is generally better. That order matters.

| Bias | How it appears | Control in this lab |
|---|---|---|
| Trust in first tool | Accept its rows without check | Direct source inspection |
| Trust in answer key | Peek before classifying | Sealed key |
| Desire for clean result | Force unknown into a category | Allow unknown |
| Blame the tool | Call every difference a defect | Classify scope first |

A second control is to include a negative case. Pick a value that is not present in the source and confirm that neither parser reported it. This tests whether both tools are over-reporting. A tool that matches everything is not useful.

### Describing settings precisely

"Default settings" is not a reproducible description. Record module names, profiles, filters, timezone options, and input paths. Record the tool version. If a setting was changed halfway through, record both states and the outputs from each. A comparison between two runs with different settings is a configuration experiment, not a tool comparison.

### The place of an answer key

An answer key is a teaching device. In real casework there is no key. The closest equivalent is an independent source examined with a different method. The lesson is to create that independent view deliberately. Where it is unavailable, uncertainty must remain in the report. See [[Forensic-Reporting]].

A good closing paragraph states what the exercise did not prove. It did not measure general tool accuracy. It did not test damaged databases or large files. It did not establish that one tool should be preferred. It demonstrated a repeatable method for evaluating specific outputs.

### Final review before submission

Check that every row in the evaluation table has a classification and that no classification was changed silently after the answer key was opened. Check that the report states the tool versions and settings. Check that at least one row is explicitly labelled as an assumption rather than a finding. Check that the conclusion does not claim that either tool is generally accurate. If any of these are missing, revise the report before submitting it to the coordinator.

### Final note on uncertainty

An unknown classification is a valid result. It records that the available evidence did not decide the question. In a real case, uncertainty is often the most accurate outcome. Do not convert it into a preference for one tool unless a test supports that preference. The coordinator's answer key closed the exercise; in practice the equivalent is more evidence, not a verdict. Finish by stating one question you could answer if additional source data became available.

## Review Questions

1. What is the difference between a parser row and a source artefact?
2. Why is direct inspection used as the control in this lab?
3. Name three causes of a missing row.
4. Why does agreement between tools support but not prove a finding?
5. How did you classify the unusual timestamp row?
6. Which step in your method was most vulnerable to bias?
7. What did the answer key confirm, and what did it not confirm?
8. How would you adapt this lab to a larger dataset?

## References

- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP) — Alexis Brignoni and contributors. Accessed 2026-11-27.
- [EvtxECmd Repository](https://github.com/EricZimmerman/evtx) — Eric Zimmerman. Accessed 2026-11-27.
- [SQLite Documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014; modern-device limits apply. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
