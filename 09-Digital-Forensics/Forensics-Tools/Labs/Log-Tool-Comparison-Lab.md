---
title: Log Tool Comparison Lab
aliases:
  - Log Tool Comparison Lab
tags:
  - digital-forensics
  - forensics-tools
  - log-analysis
  - comparison
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 10 Forensics Tools
difficulty: intermediate
---

# Log Tool Comparison Lab

> [!info]+ Key idea
>
> Log tools answer different questions: full field extraction, rule-based hunting, and collaborative timeline review. In this lab you process one synthetic EVTX set with three tools and document what each reveals, what each omits, and why an alert is not a finding.

## Lab Title

Log Tool Comparison Lab: parsing, hunting, and reviewing the same synthetic Windows event logs.


## Objective

The objective of this lab is to practice log tool comparison on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should understand Windows event records, event IDs, and timezone handling. See [[Windows-Event-Logs]] and [[Timezones]].

## Estimated Completion Time

210 to 270 minutes. The time covers log generation, verification, three tool passes, comparison, and a written limitation statement.

## Learning Objectives

After finishing this lab you can:

1. Generate synthetic Windows events in a disposable virtual machine.
2. Verify a collected EVTX working copy.
3. Extract complete event fields with a field-level parser.
4. Hunt with a Sigma-based rule engine and record the rule set.
5. Review events in a timeline environment.
6. Compare coverage, false positives, and timezone handling across tools.
7. Explain why a rule match is a lead and not a conclusion.


## Prerequisites

Familiarity with the underlying forensic domain. Read the related domain and tool notes before starting.

## Background Scenario

A training coordinator provides a disposable Windows virtual machine. You generate a small set of events: process creation, a failed logon, a successful logon, and a cleared-log event. You collect the logs, then examine them with a field parser, a rule engine, and a timeline review tool. You compare results and report differences.

The case is fictional. All accounts and commands are generated. Only the laboratory virtual machine is in scope.

> [!warning]+ Ethical boundary
>
> Generate events only on a disposable virtual machine you control. Do not install monitoring tools on a shared or production system. Do not treat synthetic credentials as real secrets.

## Evidence Description

The evidence is a small set of EVTX files containing:

- Event ID 4688 process creation events with generated command lines.
- Event ID 4625 failed logon events.
- Event ID 4624 successful logon events.
- Event ID 1102 log cleared.
- Optional Sysmon event ID 1 process creation if Sysmon is installed in the laboratory image.

All timestamps are set by the guest clock. Record the guest timezone.

## Evidence Identifiers

| Identifier | Value or rule | Purpose |
|---|---|---|
| Case number | `LAB-TOOL-05` | Labels all outputs |
| Evidence item | `LOG-001` | Collected EVTX set |
| Source folder | `lab-evtx` | Working copy location |
| Guest timezone | Recorded from guest | Required for interpretation |
| Collection tool | Name and version | Part of acquisition record |
| Hash manifest | SHA-256 of each EVTX | Verifies copies |
| Rule set version | Commit or date | Required for rule engine run |
| Examiner | Your laboratory alias | Appears in notes |

## Authorization and Scope

You are authorised to generate and collect events from the disposable virtual machine and to analyse the collected EVTX files in the laboratory. You are not authorised to collect logs from any other host. Do not connect the analysis environment to external services.

## Required Software

- A field-level EVTX parser such as [[EvtxECmd]] or [[Event-Log-Explorer]].
- A rule engine such as [[Hayabusa]] or [[Chainsaw]] with a documented rule set.
- A timeline review environment such as [[Timesketch]], or a spreadsheet if the platform is unavailable.
- A collection tool such as [[KAPE]] or a manual copy.
- A hashing utility.
- A disposable Windows virtual machine.

## Tool Versions

| Tool | Version | Settings to record |
|---|---|---|
| Field parser | Version from help | Maps, filters |
| Rule engine | Version from help | Rule set, levels, timezone |
| Timeline tool | Version from help | Import format, timezone |
| Collection tool | Version from help | Targets used |
| Guest OS | Build | Timezone |

## Lab Architecture

```mermaid
flowchart TD
  A["Disposable Windows VM"] --> B["Generate synthetic events"]
  B --> C["Collect EVTX files"]
  C --> D["Hash working copy"]
  D --> E["Field parser"]
  D --> F["Rule engine"]
  D --> G["Timeline import"]
  E --> H["Comparison table"]
  F --> H
  G --> H
  H --> I["Findings and limitations"]
```

All three tools read the same working copy. The rule engine adds a rule layer, the field parser preserves raw detail, and the timeline tool supports review. Their outputs are different views, not competing truths.

## Dataset Source

The primary dataset is generated in this lab on the disposable virtual machine. It contains synthetic events only. No third-party dataset is required.

If your course substitutes a public EVTX sample set, record the exact source, URL, file name, and download date here. Public sample logs exist, including the EVTX ATTACK SAMPLES repository, but each source has its own terms. Verify them before use.

## Dataset Licensing Information

The self-generated EVTX set is teaching material. It carries no third-party licence obligations. You may analyse it in the lab and describe it in a report. Do not publish the raw logs as if they came from a real case.

For a substituted public sample, record the licence statement from the source page, the download date, and any attribution requirement. Do not assume that sample logs are free to redistribute.

## Setup Instructions

1. Start the disposable Windows virtual machine and record its timezone.
2. Generate synthetic events with PowerShell. Validation status: NOT_TESTED; commands must be run in your own laboratory.

```powershell
# NOT_TESTED: run only on the disposable lab VM.
Write-EventLog -LogName Application -Source 'Application' -EventId 9999 -EntryType Information -Message 'LAB synthetic event process creation'
```

3. Generate a failed and successful logon by using a generated local account according to the lab guide.
4. Clear a test log only if the lab coordinator explicitly instructs it. Never clear a Security log on a shared system.
5. Copy the EVTX files to the working directory with the approved collection tool.
6. Create output directories.

```powershell
New-Item -ItemType Directory -Force -Path C:\case\lab05\output\parser,C:\case\lab05\output\rules,C:\case\lab05\output\timeline
```

7. Hash each collected EVTX file.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Run tools against working copies only. Record the installed tool version before analysis.

## Evidence Preservation Instructions

The virtual machine is a disposable source. The collected EVTX files are the evidence for this lab. Hash them before analysis and again after analysis. Every tool must write to the output directories. Do not open the working copy with a tool that saves changes back to the source file.

Record the collection method and time. A live collection captures a moment; new events can appear later.

## Step-by-Step Procedure

1. Verify the EVTX hash manifest.
2. Run the field parser with CSV output. Record maps and filters.
3. Run the rule engine with a fixed rule set and UTC output. Record rule count and levels.
4. Review the rule engine results. Pick one alert and one non-alerted event of the same type.
5. Import a normalised timeline into the timeline tool or spreadsheet.
6. Compare event counts across tools.
7. Investigate one difference. Was it caused by filtering, timezone, or rule mapping?
8. Verify the alerted event in the field parser output.
9. Write a finding that states observation, interpretation, and assumption separately.
10. Write a limitation statement covering rule coverage and timezone.

## Commands and Code

Field parsing example. Validation status: NOT_TESTED; flags checked against official documentation.

```powershell
EvtxECmd.exe -d "C:\case\lab05\working\lab-evtx" --csv "C:\case\lab05\output\parser" --co
```

`-d` processes all collected logs. `--csv` writes a table. `--co` saves console messages. Record the console summary with the case notes.

Rule engine example:

```powershell
hayabusa.exe dfir-timeline -d "C:\case\lab05\working\lab-evtx" -t JSONL -U -o "C:\case\lab05\output\rules\timeline.jsonl" --co
```

`-t JSONL` selects machine-readable output. `-U` writes UTC timestamps. Record the rule folder and any level filters. If a different tool is used, record its equivalent settings.

A small PowerShell check for rule engine output:

```powershell
Get-Content C:\case\lab05\output\rules\timeline.jsonl | Measure-Object -Line
```

`Measure-Object -Line` counts lines, which is a rough event count. It is not a count of unique events. State that limitation if you use it.

## Expected Output

Illustrative expected observations, not fabricated output:

- The field parser shows all generated events with event IDs and timestamps.
- The rule engine produces a smaller set of alerts, depending on the rule set.
- Some generated events produce no alert.
- The timeline tool shows events ordered by timestamp.
- Timestamps in the timeline and parser may differ if timezone settings differ.
- Source hashes remain unchanged.

Exact counts and alerts depend on the generated logs and rule version. Do not invent them.

## Technical Explanation

A field parser converts each EVTX record into columns using maps. It aims for completeness. A rule engine compares events to detections and emits only matches; it aims for signal. A timeline tool supports review and annotation but depends on the imported fields.

Coverage differs by design. A parser can show an event that no rule matches. A rule can match an event that a map describes poorly. A timeline import can lose fields that the parser preserved. None of these differences is an error by itself. Record the settings that caused them.

A rule match is an observation about field values and rule logic. It is not proof of malicious behaviour. See [[Event-Correlation]] and [[Log-Tampering-Indicators]].

## Evidence Interpretation

Observation: the field parser shows a process creation event, and the rule engine raised an alert on the same event. This supports the statement that the event satisfied the rule under the recorded rule set.

Interpretation: the command line looked unusual to the rule author. This is a triage judgement, not a finding.

Assumption: the command was run by an attacker. Nothing in the log alone proves this. In this lab it was generated by a script.

For an event that appears in the parser but not in the timeline, check the import format and field names before concluding that the timeline tool failed.

## Alternative Explanations

- A missing alert can result from rule level filters or channel filters.
- A timestamp shift can result from guest timezone or tool display settings.
- A missing event in the timeline can result from an import mapping issue.
- A rule match can come from benign administration activity.
- A low event count can result from log rotation in the guest.

State these alternatives and identify the evidence that would test each.

## Validation Procedure

1. Confirm EVTX hashes before and after analysis.
2. Confirm the rule engine rule set version and levels.
3. Verify one alerted event against the field parser row.
4. Verify one non-alerted event exists in the parser output.
5. Compare timestamps after normalising to UTC.
6. Re-run one tool and compare output hashes.
7. Archive commands, settings, and outputs.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Field parser limitations:

- Maps may not cover custom event IDs.
- Rendered descriptions are interpretive aids.
- CSV output can flatten complex event data.

Rule engine limitations:

- False positives and false negatives are expected.
- Rule coverage changes with version.
- Level filters can hide relevant low-severity events.

Timeline limitations:

- Import mappings can drop fields.
- A shared sketch can be changed by other users.
- Visual ordering can hide duplicate timestamps.

Shared limitations:

- Guest clock accuracy is assumed.
- Live collection may miss events written later.
- Logs can be cleared or rotated before collection.


## Troubleshooting

If a command fails, confirm the installed version and its help output. A tool that outputs no records may need a different input format. Never treat an empty result as a negative finding without a second method.

## Cleanup Instructions

1. Close all tools and export final outputs.
2. Verify EVTX hashes again.
3. Archive outputs, commands, rule version, and notes.
4. Keep the timeline export if the platform will be rebuilt.
5. Shut down the disposable virtual machine if required.
6. Do not delete the evidence folder.

### Reporting alert coverage and timezone

Log analysis reports fail most often at two points: treating alerts as conclusions and mixing timezones. This lab gives a structured way to handle both.

Begin the report with the tool configuration. The field parser's map folder and filters must be named. The rule engine's rule set version, enabled levels, and channel filters must be named. The timeline tool's import format and timezone setting must be named. A result without these details is not reproducible.

The coverage statement comes next. State how many events the field parser reported and how many alerts the rule engine produced, using actual counts from your run. Do not copy counts from another run. State that the rule engine output is a subset by design. A smaller alert count is not a failure.

| Report statement | Supported by | Not supported by |
|---|---|---|
| The log contains the generated event | Field parser row | Alert count alone |
| A rule matched the event | Rule engine output | Field parser alone |
| Events appear in a time order | Timeline view | Rule levels |
| The event was malicious | Not from these tools | Any single tool output |

Timezone handling deserves its own paragraph. The guest clock set the event time. The rule engine was run with UTC output. The timeline import may display local time. If two views differ by a whole number of hours, that is likely display conversion. If they differ by an irregular amount, investigate clock drift. Record the guest timezone and the conversion assumption. See [[Timezones]] and [[Clock-Synchronization]].

The interpretation section states the supported conclusion: the supplied logs contain the generated events and at least one rule matched a generated event. The assumption section states what is not supported: that a real attacker acted, that the log was complete, or that the guest clock was accurate. In this lab the events were produced by a script. That fact must appear in the report.

Alternative explanations for a missing alert include rule level filters, channel filters, rule coverage, and log clearing. Alternative explanations for a timestamp difference include display timezone, guest clock error, and forwarded-event metadata. List them with a test for each. See [[Missing-Log-Analysis]].

Limitations should name rule false positives, map coverage, timeline import mappings, and live collection gaps. Add that the disposable virtual machine does not reproduce a busy production host. A rule set tuned for a quiet lab may behave differently under load.

### Optional extension

Run the same rule engine with a different minimum level and compare alert counts. Record both runs. This demonstrates that alert volume is a configuration outcome, not a property of the evidence alone. Archive both outputs with their rule set and level settings.

### Common log analysis errors

The most common error is treating an alert as a conclusion. A rule matched a set of fields. The meaning of that match depends on the environment and on corroborating evidence. In this lab the events were generated by a script, so there is no attacker to find.

A second error is comparing times from tools with different display settings. The field parser may show local time; the rule engine was run with UTC; the timeline tool may display local time again. Normalise before comparing. A third error is using a level filter and then reporting that low-severity events did not occur. A filter changes the output, not the evidence.

| Error | Effect | Correction |
|---|---|---|
| Alert called malicious | Overstated claim | Call it a rule match |
| Mixed timezones | False sequence | Normalise to UTC |
| Level filter ignored | False absence | Record and state filter |
| Empty category called clean | Coverage error | Check rule and map coverage |
| Map description trusted | Wrong field meaning | Read raw event data |

A fourth error is assuming that the guest clock is correct. Even in a laboratory, clock settings can differ from the host. Record the guest timezone and compare with the UTC output. A mismatch of whole hours is usually display. An irregular difference needs investigation.

### Reporting rule coverage

The report should name the rule set and the date or commit used. It should state that rules produce false positives and false negatives. It should state which event types were present and which rules matched. If a generated event produced no alert, say so and explain that the rule set may not cover it.

A useful addition is a short table of the generated events and their alert status. The table is not a measure of the rule set; it is a record of one controlled test. Do not generalise from it. See [[Event-Correlation]].

### Keeping the timeline honest

A timeline review tool shows events that were imported. It does not show missing collection. Add a note to the report: the timeline contains only the supplied EVTX files. If the workstation had other logs, they are outside this review. That sentence prevents a reader from treating the sketch as the whole system. See [[Timeline-Reconstruction-Logs]].

### Final review before submission

Check that the report names the generated events, the field parser settings, the rule set version, and the timeline import settings. Check that every timestamp comparison was made after normalisation. Check that the report says the events were generated by a script. Check that at least one alert is described as a rule match rather than as malicious activity. Finally, check that the limitation paragraph covers rule coverage, map coverage, import mappings, and live collection. These checks turn the exercise into evidence of a method rather than a list of tool outputs.

## Review Questions

1. Why does a field parser show more events than a rule engine?
2. What does a rule match actually establish?
3. How did timezone settings affect your comparison?
4. Why is an event absent from the timeline not proof that it did not occur?
5. Which tool output would you use to verify a specific field value?
6. Name one false positive explanation for your alert.
7. Why must the rule set version be recorded?
8. What limitation applies to all three tools?

## References

- [EvtxECmd Repository](https://github.com/EricZimmerman/evtx) — Eric Zimmerman. Accessed 2026-11-27.
- [Hayabusa Documentation](https://yamato-security.github.io/hayabusa/) — Yamato Security. Accessed 2026-11-27.
- [Chainsaw Repository](https://github.com/WithSecureOpenSource/chainsaw) — WithSecure OpenSource. Accessed 2026-11-27.
- [Timesketch Documentation](https://timesketch.org/) — Timesketch Project. Accessed 2026-11-27.
- [SigmaHQ Sigma Rules](https://github.com/SigmaHQ/sigma) — SigmaHQ. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
