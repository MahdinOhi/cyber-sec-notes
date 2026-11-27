---
title: Evidence Examination Records
aliases:
  - Examination Records
  - Forensic Examination Log
tags:
  - digital-forensics
  - chain-of-custody
  - examination
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Examination Records

> [!info]+ Key idea
>
> An examination record logs what an analyst did to a verified working copy, with which tool and version, at what time, and what was observed. It keeps the original evidence untouched and separates observation from interpretation.

## 1. Fundamentals: what an examination record is

An examination record documents the work performed on evidence. It names the analyst, the item, the working copy, the tools, the actions, the times, and the observations. It does not replace the analysis report. The record is the log of actions; the report is the interpretation of results.

Examination should happen on a verified working copy, not on the original evidence. A working copy is a duplicate whose hash matches the source image. The analyst confirms the match before starting. If the working copy is changed during analysis, the original remains intact and the change is confined to a disposable item. Each working copy receives a sub-identifier and its own hash record.

A beginner example: an analyst signs out a drive, creates a working copy, and verifies its hash. The examination record states identifier `EX2026-EV-0040`, working copy `EX2026-EV-0040-WC`, tool `training browser v2.1`, start time, actions taken, and end time. The record also states that the original image hash was not changed. A reviewer can retrace the steps and run the same tool version.

### Examination record versus analysis report

The record answers "what did you do?" The report answers "what did you find and what does it mean?" Keeping them separate avoids confusion. A record may state that a tool listed 42 deleted entries. A report may interpret that a user deleted files, while listing alternative explanations such as application cleanup. The record should not contain the conclusion.

## 2. Technical internals: fields and workflow

The table below lists the fields of an examination record and the question each answers.

| Field | Question it answers |
|---|---|
| Item and working copy identifier | What was examined? |
| Analyst role | Who performed the work? |
| Start and end time with timezone | When did the work occur? |
| Tool name and version | With which software? |
| Command or settings used | How was the tool run? |
| Source hash and working copy hash | Was the copy verified? |
| Actions taken | What was done to the copy? |
| Observations | What was seen? |
| Derived files created | What output was produced? |
| Deviations from plan | What differed from the expected steps? |
| References to notes or screenshots | Where is the detail? |

### Separating observation, interpretation, and assumption

This separation is central to forensic work. An observation is a statement a reader can check, such as "the tool listed a file named report.txt with a deleted flag". An interpretation is a conclusion drawn from observations, such as "the file was deleted by a user". An assumption is accepted without proof, such as "the system clock was correct". A sound record keeps these in separate fields or separate sections.

File timestamps deserve care. A timestamp is an observation about a value stored in a file system. It is not proof of when a person acted. Clocks drift and can be set wrongly. Timezone handling must be stated. The record should name the timezone used by the tool and the timezone used in the report.

### Examination workflow

The diagram shows the steps from verified copy to logged result. Each step produces a record.

```mermaid
flowchart TD
  A["Receive item under access log"] --> B["Create working copy"]
  B --> C["Compare hash with baseline"]
  C --> D{"Hashes match"}
  D -->|No| E["Stop and record discrepancy"]
  D -->|Yes| F["Run documented tool and settings"]
  F --> G["Record observations"]
  G --> H["Save derived output with identifier"]
  H --> I["Write end time and deviate notes"]
  I --> J["Return item to storage"]
```

The decision point is important. Examination must not proceed on an unverified copy. If hashes differ, the analyst stops and records the discrepancy. See [[Hash-Verification]] for the verification method and [[Evidence-Access-Control]] for the access log.

## 3. Forensic analysis: writing a defensible record

A reviewer reads an examination record as a claim about actions. The claim is supported by tool logs, command histories, screenshots, and hashes. A record with no supporting sources is weak. Write the sources into the record so a reviewer can find them.

Interpretation must stay within the record. If the tool reported a deleted entry, the record states that. The report may discuss what deletion means. The record should not say that a person deleted the file. Even in the report, alternative explanations belong: application cleanup, system maintenance, or anti-forensic activity. The examiner states which explanation is supported and which remains open.

A matching hash supports integrity of the working copy at the moment of verification. It does not prove authenticity or correct collection. A hash comparison also does not prove that the analyst followed the recorded steps. Tool logs and access logs support that part.

Alternative explanations for irregularities should be written. A tool version in the record that differs from the tool log may be a typo or a second tool used later. A working copy hash that changes after analysis may mean the copy was modified by the tool, or that a different file was hashed. The examiner compares the files and states the supported explanation.

### Worked scenario: a tool that changes the working copy

An analyst opens a working copy with a browser tool. The tool writes cache files into the same directory. At the end of the session, the analyst hashes the directory and sees that the value differs from the baseline. The analyst stops and investigates.

The analyst lists the directory and finds new cache files. The original image is unchanged because the analyst never wrote to it. The analyst records the observation: new files created by the tool in the working directory. The analyst records the tool version and the setting that enabled cache writing. The working copy is discarded, a fresh copy is made from the image, and the hash is verified again. The examination continues with cache writing disabled.

A reviewer can now see two entries. The first session demonstrates that the tool altered the working copy. The second session uses a corrected setting. The report states that analysis used the second copy and that the first copy was preserved as a record of the tool behaviour. A matching hash on the second copy supports integrity at its start. It does not prove that the first session never happened.

The lesson is that examination tools can change their input. A record that says "no changes made" without checking is not reliable. Verify before and after, or work on a copy that can be discarded.

## 4. Practical implementation: an examination log helper

The Python example below appends examination entries to a JSON Lines (one JSON object per line) file and lists entries for one item.

Objective: keep a simple, append-only examination log that a reviewer can read.

Dependencies: Python 3 and the standard library.

```python
import json
import os
from datetime import datetime, timezone

def add_examination(path, evidence_id, working_copy_id, analyst_role,
                    tool, version, observation):
    entry = {
        "evidence_id": evidence_id,
        "working_copy_id": working_copy_id,
        "analyst_role": analyst_role,
        "tool": tool,
        "version": version,
        "time_utc": datetime.now(timezone.utc).isoformat(),
        "observation": observation,
    }
    with open(path, "a", encoding="utf-8") as handle:
        handle.write(json.dumps(entry) + "\n")
    return entry

def entries_for(path, evidence_id):
    if not os.path.isfile(path):
        return []
    found = []
    with open(path, "r", encoding="utf-8") as handle:
        for line in handle:
            entry = json.loads(line)
            if entry.get("evidence_id") == evidence_id:
                found.append(entry)
    return found

if __name__ == "__main__":
    log = "examination_log.jsonl"
    add_examination(log, "EX2026-EV-0040", "EX2026-EV-0040-WC",
                    "Analyst 1 (fictional)", "training browser", "v2.1",
                    "Tool listed one deleted directory entry")
    for entry in entries_for(log, "EX2026-EV-0040"):
        print(entry["time_utc"], entry["tool"], entry["observation"])
```

Code structure: `add_examination` builds a dictionary and appends one JSON object per line. `entries_for` reads the file line by line and filters by identifier. The main block adds a fictional entry and prints matching entries.

Execution: save as `exam_log.py` and run `python exam_log.py`. Expected output is one line with a UTC time, the tool name, and the observation text. Interpretation: the entry is part of the examination record. Copy the log into the case file.

Error handling: a malformed line raises a JSON error. In production, the tool should report the line number. Limitation: the log stores text only; it does not capture screenshots or command output. It also allows an analyst to append, so the log must be copied to protected storage at the end of each session. Validation status: NOT_TESTED.

Evidence integrity implication: an examination log is derived documentation. It should never modify the evidence or the working copy. The original image remains read-only throughout.

## 5. Advanced practice: examination in complex cases

Large cases involve many analysts and tools. A central register assigns working copies and records every action. Tools may be containerized so that versions are fixed. Automation records the command line and the output hash for each run. This makes repeatability possible.

Cross-domain analysis adds links. A disk image may feed file-system work in `05-File-System-Analysis/` and timeline work in `08-Log-Analysis/`. Each derived data set needs an identifier and a hash. The examination record points to these so that a reviewer can follow the lineage.

Encrypted evidence limits examination. The record should state what could not be read and why. A hash of the encrypted image is still useful. A report must not imply that contents were examined when they were not.

Anti-forensic indicators are observations about artifacts. A cleared log or a wiped area should be recorded as observed. Interpretation as deliberate hiding requires support and alternative explanations. See [[Evidence-Handling-Errors]] and [[Chain-of-Custody-Documentation]].

Research topics include automated tool provenance and reproducible examination environments. These make records stronger but do not replace the analyst's judgement about what was observed.

## Further depth: building a record a reviewer can trust

Write the record while the work is fresh. A note made minutes after an action is more accurate than a note made days later. If a tool produces output, save the output and record where it is stored. A record that says "see notes" without a location is not useful.

Name the exact command or settings. "Ran the browser tool" is too vague. "Ran training browser v2.1 with cache writing disabled on copy EX2026-EV-0040-WC" lets a reviewer repeat the step. If a setting matters to the result, record it.

Record deviations. An analyst who skips a planned step should write why. A deviation that is not recorded looks like an oversight. A recorded deviation becomes a decision that a reviewer can evaluate.

Keep the original safe. Every examination action should target a working copy. If an action must touch the original, it needs specific authorization and a clear record of why. Such actions are rare and should be treated as exceptions.

Close the loop. At the end of a session, the analyst writes the end time, returns the item to storage, and confirms the return entry. An examination record with no end time leaves the item apparently still in use. See [[Evidence-Transfer]] for the return handover.

## Tool provenance and repeatability

Tool provenance means recording which tool and version produced each result. A forensic tool may change its parsing logic between versions. Two versions can produce different output from the same image. A record that names only the tool category is not enough to repeat the work.

Write the tool name, version, and relevant settings. If the tool reports its own build number, record that too. If a plugin or script was used, record its name and version. Save the command line or the configuration file with the record. A reviewer who can reproduce the step can test the finding.

Repeatability does not guarantee correctness. A tool can have a bug. A setting can be wrong. The record allows a reviewer to see what was done and to question it. A record without detail prevents that review.

Derived output needs its own identifier. When a tool writes a report or an extracted file, give it a sub-identifier of the parent item and record its hash. The output is derived evidence, not the original. A report that cites it should name both the derived file and the working copy it came from.

## Worked case: a timezone mismatch

An analyst examines a web browser artifact. The tool reports a timestamp in local time and labels it `UTC`. The analyst writes the value into the examination record as UTC. A reviewer compares it with a server log recorded in a different timezone and finds a two-hour difference.

The reviewer checks the tool documentation and finds that the displayed value used the host system's local zone. The record contained a wrong label. The reviewer writes a note with the observed value, the correct zone, and the tool version. The analysis is revised with the corrected conversion. The original entry is kept.

The report states what changed and why. It also states that the underlying file value is an observation about the browser artifact, not proof of when a person acted. Clock drift and time zone settings remain as limitations.

The lesson is that timezone labels must be verified, not assumed. A tool's output label is a claim by the tool. The examiner checks it against documentation. A matching hash of the artifact would not detect this problem. The hash covers bytes; the interpretation of a timestamp requires separate care.

## Review checklist for examination records

Use these questions before you accept an examination record as complete.

1. Does it identify the working copy? The record should name both the parent item and the copy that was examined.
2. Was the copy verified first? A hash comparison before analysis supports that the copy was safe to use. Record the result.
3. Are tool name and version present? Different versions can produce different output. Record the version and relevant settings.
4. Is the command or configuration saved? A reviewer who can repeat the step can test the finding. Save the command line or configuration file.
5. Are observations separated from interpretation? A tool listed a deleted entry is an observation. A person deleted a file is an interpretation. Keep them apart.
6. Are timestamps labelled with timezone? A tool may display local time while claiming UTC. Verify the label against documentation.
7. Are derived files identified? Each output needs a sub-identifier and a hash. Link it to the working copy.
8. Are deviations recorded? A skipped step should have a reason. A recorded deviation is a decision a reviewer can evaluate.
9. Is the end time present? An examination without an end time leaves the item apparently still in use.
10. Was the item returned? The return entry should follow the examination record. See the transfer note for the handover.

## Handling multiple analysts

When several analysts work on one case, each needs a separate working copy and a separate record. A shared copy makes it hard to attribute a change. Assign a sub-identifier to each copy. Record who created it and when.

Analysts should not edit each other's records. If a correction is needed, append a new entry that refers to the original. The audit trail then shows both values. This matters when a finding changes after review.

A supervisor may review the record and add comments. Those comments belong in a separate review section. They are not examination actions. Keeping them separate prevents a reader from thinking the supervisor ran a tool.

When analysts use different tools for the same artifact, record both results. Differences may come from parsing logic. The report should describe the difference rather than choose one silently. A hash of the artifact supports its integrity; it does not decide which tool is correct.

## Review questions

1. Why must examination happen on a verified working copy?
2. Name three fields that support repeatability of an examination step.
3. Give one example each of an observation, an interpretation, and an assumption.
4. What should an analyst do when a tool writes cache files into the working directory?
5. Why must a timezone label be verified against tool documentation?

Answers should keep observation separate from interpretation. A tool listing a deleted entry is an observation. A claim that a person deleted a file is an interpretation that needs support and alternative explanations.

## Common misconceptions

| Misconception | Correction |
|---|---|
| Examination may run on the original | Use a verified working copy; preserve the original. |
| A hash proves the tool did not change anything | It covers the copy at the moment of comparison. |
| Tool names are enough | Record the version and relevant settings. |
| File timestamps prove when a person acted | They are clock values in a file system. |
| A record may include a conclusion | Keep observation, interpretation, and assumption separate. |

## Summary

Examine verified working copies and leave the original untouched. Record the identifier, analyst, times, tool version, settings, observations, and derived files. Separate observation from interpretation. Verify hashes before and after when the tool can change its input. A matching hash supports integrity; it does not prove authenticity or correct collection. Return the item and close the record.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [Python documentation: json — JSON encoder and decoder](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
