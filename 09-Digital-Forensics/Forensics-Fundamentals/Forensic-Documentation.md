---
title: Forensic Documentation
aliases:
  - Forensic Documentation Practices
  - Documentation in Investigations
tags:
  - digital-forensics
  - fundamentals
  - evidence-quality
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Quality and Practice
difficulty: beginner
---

# Forensic Documentation

> [!info]+ Key idea
>
> Forensic documentation is the continuous record of what was found, what was done, who did it, when, with which tool, and why. It runs through every phase of the investigation. A finding without a record behind it cannot be reviewed or trusted.

Documentation is often treated as the last step, when the report is written. That view is wrong. By the time writing begins, most details are already gone. Tool versions, exact times, decisions, and failures must be captured as they happen. This note explains what to record, how to structure it, and how to keep records useful rather than burdensome.

## 1. Fundamentals: What Documentation Is

### 1.1 Definition

Forensic documentation is the set of records that describe an investigation from authorization to final report. It includes the plan, evidence identifiers, acquisition notes, hash records, examination logs, analysis notes, hypothesis records, review notes, and the report itself.

Documentation has three purposes. It supports reproducibility, because another person can follow the steps. It supports accountability, because actions and decisions are attributed. It supports comprehension, because the reader can see how a finding was reached.

### 1.2 Continuous versus final

Continuous documentation happens during work. Final documentation is the report. The report should be derived from the continuous notes, not written from memory. A useful rule is that anything not written down at the time does not exist for the case.

### 1.3 What must be recorded

A defensible record includes the evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history. For analysis, it also includes hypotheses, predictions, tests, results, alternatives, and limits.

### 1.4 Types of records

| Record | When created | Main content |
|---|---|---|
| Authorization and scope | Before collection | Question, authority, limits |
| Evidence intake | At collection | Identifier, source, condition |
| Acquisition note | During acquisition | Method, tool, version, times |
| Verification record | After acquisition | Hash algorithm, values, result |
| Examination log | During examination | Commands, tools, parameters |
| Analysis notes | During analysis | Hypotheses, tests, alternatives |
| Review note | Before final report | Gaps found and resolved |
| Report | At completion | Findings, methods, limits |

### 1.5 A documentation diagram

```mermaid
flowchart TD
  A["Authorization and scope"] --> B["Evidence intake"]
  B --> C["Acquisition note"]
  C --> D["Verification record"]
  D --> E["Examination log"]
  E --> F["Analysis notes"]
  F --> G["Review note"]
  G --> H["Final report"]
```

Each record feeds the next. A missing early record leaves a gap that later records cannot fill.

## 2. Technical Internals: Good Records

### 2.1 Identifiers

Every item receives a unique identifier. The identifier appears on the physical label, in the acquisition record, in the hash record, and in the report. A reader should be able to follow one identifier through every record. Ambiguous names such as `disk_image_final.raw` are poor identifiers because they do not indicate case or sequence.

### 2.2 Time and timezone

Record time with timezone and format. Coordinated Universal Time (UTC) is preferred for comparison. Local time is acceptable when the source timezone is recorded. Never write a bare time without saying what it means. Clock accuracy is a separate field; record whether it was verified.

### 2.3 Tool versions and parameters

Tools change between versions. A result produced by one version may differ from another. Record the tool name, version, command, and important parameters. For scripts, record the script version or hash. For graphical tools, record the settings used.

### 2.4 Failures and changes

Failed steps are findings. A failed acquisition, a parser error, or an unexpected tool behaviour must be recorded. So must deliberate changes, such as live acquisition effects. Hiding failures makes a report look cleaner but weakens it.

### 2.5 Observation, interpretation, assumption in notes

Analysis notes should use three labels. Observation records what the data show. Interpretation records what it may mean. Assumption records what is taken as true without support. This habit makes the final report easier to write and harder to challenge.

## 3. Forensic Analysis: Documentation as Reasoning

### 3.1 Why notes affect conclusions

An examiner who does not write down alternatives will forget that they were considered. An examiner who does not record clock settings will later speak confidently about exact times. Documentation is therefore not only administrative. It shapes the quality of reasoning.

### 3.2 Reproducibility

A reviewer should be able to repeat the work. That requires the input identifier, tool version, command, and environment. If a result cannot be reproduced, the report should say why. Deterministic scripts help, but they need version control.

### 3.3 Alternative explanations in notes

Notes should list competing hypotheses and the evidence that discriminates among them. This makes it clear that the examiner did not simply pick a favourite story. The hypothesis development note gives a method for this.

### 3.4 Limits in notes

Record limits when they are discovered, not at the end. If memory was not captured, write it at acquisition time. If a log was rotated, write it when noticed. These facts are easy to forget later and essential to the report.

## 4. Practical Implementation: A Simple Case Log

### 4.1 Objective

Create a structured case log for a synthetic investigation. All entries are invented.

### 4.2 Dependencies

Python 3 standard library. Disposable working directory.

### 4.3 Code

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone


@dataclass(frozen=True)
class Entry:
    phase: str
    action: str
    tool: str
    result: str


def log_line(entry: Entry) -> str:
    stamp = datetime.now(timezone.utc).isoformat()
    return f"{stamp} | {entry.phase} | {entry.action} | tool={entry.tool} | {entry.result}"


if __name__ == "__main__":
    entries = [
        Entry("acquisition", "image created", "synthetic-acquirer 1.0", "hash recorded"),
        Entry("examination", "file list parsed", "synthetic-parser 2.1", "312 records"),
        Entry("analysis", "hypothesis tested", "manual", "one alternative excluded"),
    ]
    for entry in entries:
        print(log_line(entry))
```

Purpose. Produce a time-stamped chronological log.

Structure. A frozen dataclass holds each entry. `log_line` adds a UTC generation time. Expected output. Three log lines. Interpretation. The log shows sequence and tool use. Error handling. No user input. Limitations. A real log needs evidence identifiers and operator names. Evidence-integrity implications. Store the log with the case and protect it from change.

Validation status: NOT_TESTED. Not executed in this writing environment.

### 4.4 Shell logging of a command

```bash
{ date -u +'%Y-%m-%dT%H:%M:%SZ'; sha256sum case001.raw; } | tee -a work/acquisition.log
```

Purpose. Append a UTC time and a digest to a log file. `tee -a` appends while also displaying output.

Expected output. Two lines displayed and appended. Interpretation. The log now contains a time and a value. Limitations. The operator name and tool version must be added separately.

## 5. Advanced: Documentation at Scale

### 5.1 Evidence management systems

Large cases use systems that track identifiers, locations, transfers, and access. Automation reduces clerical errors but must be validated. A system that allows silent edits weakens the record.

### 5.2 Templates and consistency

Templates help ensure that required fields are present. The chain of custody module provides reusable templates. A template should not encourage empty or copied text. Each field needs a real entry or an explicit not applicable.

### 5.3 Automation logs

Scripts that process evidence should write their own logs: input list, version, parameters, start and end time, and output hashes. A script without a log produces a result with no provenance.

### 5.4 Review and correction

Corrections must be visible. Crossing out an error in a paper record with a signature and date is better than erasing it. In digital records, keep an audit trail. A clean-looking record with no corrections may be less credible than one that shows honest amendments.

## 6. Common Mistakes and Misconceptions

- Writing the report from memory instead of notes.
- Omitting tool versions and parameters.
- Recording only successful steps.
- Using a bare time without timezone.
- Reusing vague identifiers.
- Erasing corrections instead of recording them.

## 7. Relationship to Other Notes

[[Forensic-Documentation]] supports every other note in this module. [[Forensic-Soundness]] depends on records. [[Evidence-Admissibility]] relies on custody and method documentation. [[Forensic-Reporting]] turns notes into a reader-facing document. The chain of custody module provides templates.

## 8. Summary

Documentation is continuous, not final. Record identifiers, times with timezones, tools and versions, hashes, failures, changes, hypotheses, alternatives, and limits as work happens. Derive the report from those records. A finding that cannot be traced back through the notes is not defensible.

## 9. Worked Scenario: The Missing Note

### 9.1 The situation

Two examiners analyze the same synthetic image. One keeps detailed notes during work. The other relies on memory and writes the report at the end. Both reach a similar initial conclusion, but their reports fare very differently in review.

### 9.2 Examiner A: notes during work

Examiner A records the evidence identifier, tool names, versions, commands, times, and timezones as work proceeds. When a parser produces an unexpected field, the examiner writes down the observation, forms two hypotheses, and records a test. When a tool fails on a compressed record, the failure is logged and a second tool is used. The analysis notes label observations, interpretations, and assumptions separately.

The report is assembled from these notes. Every finding has an identifier and a command behind it. The limitations section lists the failed tool, the missing memory, and the unverified clock.

### 9.3 Examiner B: notes at the end

Examiner B works quickly and writes the report two days later. The tool version is remembered incorrectly. The exact parsing parameters are forgotten. The failed tool attempt is omitted because it seemed unimportant. The clock setting is not mentioned. The report states a confident conclusion.

### 9.4 Review of Examiner A

The reviewer follows each finding to a note, then to a tool output, then to an evidence identifier. The chain is complete. The failed tool attempt is visible and explained. The reviewer asks one clarifying question about timezone, which is answered from the notes. The report is accepted after a small amendment.

### 9.5 Review of Examiner B

The reviewer cannot reproduce the parsing step because the parameters are missing. The stated tool version does not match the analysis machine's history. The conclusion depends on a timestamp whose timezone was never recorded. The reviewer asks for the notes and learns they were not kept. The report is returned for rework.

### 9.6 Observation, interpretation, assumption

- Observation. Examiner A has a note naming the parser version.
- Interpretation. The parse can be reproduced.
- Assumption. Examiner B used the same version.

The third statement cannot be supported, which is exactly why the version must be written down.

### 9.7 Alternative explanations

The difference is not intelligence or skill. It is documentation discipline. Examiner B may have used the correct version, but nobody can confirm it. In a forensic context, unrecorded work has no value for review.

### 9.8 Finding

Documentation determines whether work can be reviewed. Detailed notes make a report traceable. Memory-based reporting leaves gaps that cannot be filled later.

### 9.9 Lessons

Write at the time. Record tools, versions, parameters, times, timezones, failures, and decisions. Label observation, interpretation, and assumption. The few minutes spent on notes are repaid during review.

## 10. Record Keeping Rules

### 10.1 Never rely on memory

Human memory compresses and edits. Details such as exact times and version numbers are the first to go. Treat notes as the only reliable record of what happened.

### 10.2 Use consistent identifiers

The same identifier must appear on the label, in the log, and in the report. Inconsistent naming is a common source of broken chains.

### 10.3 Record failures

A failed step is part of the method. It explains why a source was incomplete and why a second tool was used. Omitting failures makes the work look cleaner but weaker.

### 10.4 Make corrections visible

Cross out an error, write the correction, add a date and initials. In digital records, keep an audit trail. Erasing errors suggests an attempt to hide something.

### 10.5 Separate products

Keep raw evidence, images, working copies, derived data, and output in separate locations with separate records. A single notes file that mixes them becomes unusable.

### 10.6 Final self-check

1. Why must notes be written during work?
2. Name five fields that should accompany a command.
3. Why are failures recorded?
4. How should a correction be made?
5. Why must data products be kept separate in notes?

Answers. Memory is unreliable for exact details. Record time, timezone, tool, version, and parameters. Failures explain gaps in evidence. Corrections should be visible and dated. Separation prevents confusion about what was actually examined.

## 11. More Practical Documentation Patterns

### 11.1 The running log

A running log captures events in order. Each line contains a time with timezone, an evidence identifier, an action, a tool with version, and a result. The log is append-only. Corrections are added as new lines rather than edits to old ones. This pattern is simple and works for both manual and automated work.

### 11.2 The evidence record

An evidence record captures the static facts about an item. It includes the identifier, source, description, condition, collector, time, timezone, hash algorithm, hash value, verification status, and storage location. The record is created once and amended only with visible changes. It is the anchor for all later notes.

### 11.3 The analysis note

An analysis note captures reasoning. It records the question, hypotheses, predictions, tests, results, alternatives, and limits. It labels observations, interpretations, and assumptions. It refers to evidence identifiers and examination outputs. It is written during analysis, not reconstructed later.

### 11.4 The transfer record

A transfer record captures movement. It names the item, the sending and receiving parties, the time, the purpose, and the method. It is created for every handoff, including internal moves between directories. A transfer without a record is a gap in the chain.

### 11.5 The failure record

A failure record captures what did not work. It names the tool, version, input, error, and the alternative approach. Failures matter because they affect completeness. A parser that could not read a compressed record explains why some data are missing from the report.

### 11.6 The review note

A review note captures the reviewer's questions and the examiner's responses. It records amendments with dates and version numbers. It shows that the work was checked and that gaps were resolved or disclosed.

### 11.7 Templates without emptiness

Templates help ensure that fields are present. They also encourage empty entries. A field should contain a real value or an explicit not applicable with a reason. A template filled with copied text is worse than no template, because it looks complete while saying nothing.

### 11.8 Digital audit trails

Where records are kept in a system, the system should preserve an audit trail. Edits should be attributed and dated. Access to records should be logged. A record that can be silently changed provides weak support.

### 11.9 Final self-check

1. What belongs in a running log line?
2. What is the purpose of an evidence record?
3. What does an analysis note contain?
4. Why record failures?
5. How should a review note handle amendments?

Answers. A log line has time, identifier, action, tool, and result. An evidence record anchors static facts. An analysis note records reasoning. Failures explain gaps. Amendments are dated and attributed.

## 12. Final Review Points

Documentation is the bridge between work and report. Without it, the report is an assertion. With it, the report is a traceable account. The bridge is built from small entries made at the time of work. No later effort can reconstruct a version number that was never written down.

A useful discipline is to write as if a hostile reviewer will read every line. That reviewer will ask where a value came from, which tool produced it, and who recorded it. A note that answers those questions is sufficient. A note that does not is a gap.

Another discipline is to keep observation, interpretation, and assumption in separate parts of the notes. This makes the analysis section of the report almost self-writing. The examiner copies the observations from one part, the interpretations from another, and the explicitly unsupported ideas from a third. The report then shows its reasoning naturally.

Corrections should be visible. An erased error looks like a hidden decision. A crossed-out entry with a date and initials looks like normal professional work. Digital systems should provide the same visibility through audit trails. A record that can be silently edited is weak.

Templates help only when filled with real values. An empty field with a note explaining why it is empty is better than a plausible-looking default. Defaults copied from a previous case are dangerous because they create false facts.

Finally, documentation serves the examiner as well as the reviewer. It protects the examiner from misremembering and from unfair challenge. A complete record is a professional defence. It is also the clearest way to show that the work was done properly.

### 12.1 Closing thought

Write at the time, with identifiers and times. Record failures. Make corrections visible. Keep products separate. The report will follow from the notes, and it will be defensible.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/feb2023) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
