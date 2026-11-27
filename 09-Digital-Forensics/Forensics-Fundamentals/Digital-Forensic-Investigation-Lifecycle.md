---
title: Digital Forensic Investigation Lifecycle
aliases:
  - Forensic Investigation Lifecycle
  - Investigation Phases
tags:
  - digital-forensics
  - fundamentals
  - principles
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Principles
difficulty: beginner
---

# Digital Forensic Investigation Lifecycle

> [!info]+ Key idea
>
> A forensic investigation moves through preparation, identification, preservation, acquisition, verification, examination, analysis, reporting, and review. Each phase has a distinct output, and later phases depend on records created earlier.

The lifecycle is the spine of the discipline. It turns a vague request into a repeatable process. A person who knows the lifecycle can say what should happen next, what record should exist at each step, and what is lost if a step is skipped. This note presents the full lifecycle and explains the boundaries between its phases, especially the difference between acquisition, examination, analysis, and reporting.

## 1. Fundamentals: The Eight Phases

### 1.1 The full lifecycle diagram

```mermaid
flowchart TD
  A["Preparation and authorization"] --> B["Identification of evidence sources"]
  B --> C["Preservation and acquisition"]
  C --> D["Verification of integrity"]
  D --> E["Examination of working copies"]
  E --> F["Analysis and hypothesis testing"]
  F --> G["Documentation and reporting"]
  G --> H["Review and preservation of results"]
```

The diagram reads left to right. Preparation creates authority and readiness. Identification decides what to collect. Preservation and acquisition produce images without altering originals. Verification confirms that copies match. Examination makes data visible. Analysis interprets it. Documentation communicates findings. Review checks the work and preserves the outputs. The phases are a guide, not a rigid sequence. In practice, the examiner often loops back. A question raised during analysis may require more examination.

### 1.2 Phase by phase

1. Preparation and authorization. Define the question, scope, legal authority, team, and tools. Confirm that the laboratory and personnel are ready. Output: an investigation plan and authority record.
2. Identification of evidence sources. List devices, accounts, logs, network captures, and remote services that may hold relevant data. Prioritize by fragility and relevance. Output: an evidence source list.
3. Preservation and acquisition. Prevent change to originals and create copies with documented methods. Capture volatile sources first where appropriate. Output: original evidence records and forensic images.
4. Verification of integrity. Compute hashes of source and image, compare them, and record the result. Create verified working copies. Output: a verification record.
5. Examination of working copies. Parse, decode, and organize data. Recover artifacts. Output: an examination log and extracted data with provenance.
6. Analysis and hypothesis testing. Interpret artifacts, form hypotheses, test alternatives, and correlate sources. Output: supported findings with alternatives and limits.
7. Documentation and reporting. Write findings in plain language with method, evidence identifiers, and limitations. Output: a forensic report.
8. Review and preservation of results. Have another qualified person review the work. Store the report and derived data with access control. Output: reviewed case record.

### 1.3 Why outputs matter

A phase without an output record is effectively unfinished. If identification produced no list, a reader cannot tell what was considered. If verification produced no record, a reader cannot know whether the image was checked. The outputs are not paperwork for its own sake. They are the evidence that the process was sound. [[Forensic-Soundness]] develops this idea.

## 2. Technical Internals: Boundaries Between Phases

### 2.1 Acquisition versus preservation

Preservation is the set of actions that keep evidence from changing. Acquisition is the act of creating a copy. They happen together but are not identical. A device may be preserved by sealing and storing it; acquisition happens later in a laboratory. A memory image may be acquired quickly during an incident; its preservation is the hash and secure storage that follow.

### 2.2 Acquisition versus examination

Acquisition creates a faithful copy. Examination reads and organizes that copy. The boundary is important because examination tools can change metadata or create temporary files. If an examiner examines the original during acquisition, the original is no longer pristine. The rule is simple: acquire, verify, then examine a working copy.

### 2.3 Examination versus analysis

This boundary is the most commonly blurred. Examination answers what is present. Analysis answers what it means. Running a parser that lists file names is examination. Stating that a file was created by a specific process is analysis. Keeping the two separate allows a reader to see where observation ends and interpretation begins. See [[Forensic-Examination-vs-Analysis]].

### 2.4 Analysis versus reporting

Analysis produces findings with supporting reasoning. Reporting communicates them to a reader. Reporting is not a mechanical copy of analysis output. It requires structure, plain language, and explicit limitations. A finding that is clear in a notebook may be misleading in a report if the context is omitted.

### 2.5 Documentation is continuous

Although the diagram places documentation near the end, documentation actually runs through every phase. Notes taken during acquisition become part of the report. An examiner who waits until the end will forget tool versions, times, and decisions. The chain of custody module treats continuous recording in depth. [[Forensic-Documentation]] covers the practice.

## 3. Forensic Analysis: Soundness and Hypotheses

### 3.1 Forensic soundness

Forensic soundness means that the process preserves evidence, uses documented methods, produces repeatable results, and supports honest conclusions. It depends on several conditions:

- Original evidence is preserved and working copies are used.
- Every transfer and access is recorded.
- Tools are identified by name and version.
- Methods are reproducible by another qualified person.
- Alternative explanations are considered.
- Limitations are stated.

A matching hash supports integrity. It does not establish authenticity or prove that collection was correct. Soundness comes from the whole record, not a single value.

### 3.2 Hypothesis development

A hypothesis is a testable idea about what happened. The examiner forms hypotheses from observations, then predicts what further evidence should exist if each hypothesis is true. The next step is to look for that evidence and for evidence that would disprove the idea. Hypotheses that survive testing are supported, not proven. [[Forensic-Hypothesis-Development]] gives the full method, and [[Scientific-Method-in-Digital-Investigations]] places it in the scientific tradition.

### 3.3 Separate statements

In every analysis section, the examiner separates three kinds of statement.

- Observation. A value directly visible in the evidence.
- Interpretation. A meaning inferred from observations.
- Assumption. Something taken as true without direct support.

A report that mixes them invites overclaiming. A report that labels them allows review.

### 3.4 Alternative explanations and limits

A single artifact usually supports several stories. A file timestamp may reflect editing, copying, or clock error. A connection may be legitimate or malicious. The examiner lists alternatives and states which are excluded. Limitations such as encryption, missing logs, and capture gaps are recorded. [[Limitations-of-Digital-Forensics]] collects them.

## 4. Practical Implementation: Running the Lifecycle in a Lab

### 4.1 Objective

Create a lifecycle record for a synthetic case. The exercise demonstrates phase outputs without real evidence.

### 4.2 Environment

A disposable directory on a lab machine. Python 3 standard library only.

### 4.3 Code

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone


PHASES = [
    ("Preparation", "investigation plan and authority record"),
    ("Identification", "evidence source list"),
    ("Preservation and acquisition", "evidence records and images"),
    ("Verification", "integrity verification record"),
    ("Examination", "examination log and extracted artifacts"),
    ("Analysis", "findings with alternatives and limits"),
    ("Reporting", "forensic report"),
    ("Review", "reviewed case record"),
]


@dataclass(frozen=True)
class PhaseRecord:
    phase: str
    output: str
    completed_utc: str


def build_records() -> list[PhaseRecord]:
    now = datetime.now(timezone.utc).isoformat()
    return [PhaseRecord(phase, output, now) for phase, output in PHASES]


if __name__ == "__main__":
    for record in build_records():
        print(f"{record.phase}: {record.output} [{record.completed_utc}]")
```

Purpose. Produce one record per phase with its expected output and a timestamp.

Structure. `PHASES` holds the eight phases and outputs. `PhaseRecord` is frozen so a record cannot change silently. `build_records` assigns the same generation time to all records for simplicity.

Expected output. Eight lines, each naming a phase and its output. Interpretation. The records describe a plan. They are not evidence that the phases were actually performed.

Error handling. No external input. Limitations. A real case needs separate completion times, operator names, and evidence identifiers. Evidence-integrity implications. Phase outputs should be stored with the case record and protected from change.

Validation status: NOT_TESTED. Not executed in this writing environment.

### 4.4 A verification command

```bash
sha256sum original.bin image.raw
```

Purpose. Compare digests of a source and its image.

Privileges. Read access to both files. Expected output. Two digest lines. Interpretation. Identical digests support the claim that the copy matches the source at the byte level. They do not prove that the copy came from the correct device. Errors. A mismatch means stop and investigate before examination. Limitations. The command assumes the same algorithm and no concurrent changes.

## 5. Advanced: The Lifecycle at Scale

### 5.1 Iteration and feedback

Real cases loop. Analysis raises a question, examination returns to the image, and acquisition may need to include another source. Each loop creates new records. The lifecycle diagram should be read as a map of activities, not a one-way assembly line.

### 5.2 Parallel workstreams

Large cases run several workstreams: disk, memory, network, and logs. Each follows the same lifecycle. A coordination step correlates the findings. Time normalization to Coordinated Universal Time (UTC) is essential before correlation.

### 5.3 Automation and reproducibility

Scripts can automate examination steps. An automated step needs a version, input list, and log so that another person can reproduce it. Deterministic output is a goal. If a tool changes between runs, the report should say which version produced the findings.

### 5.4 Review and quality assurance

Review checks whether methods were appropriate, records complete, findings supported, and limits stated. A reviewer should be able to follow the chain from evidence identifier to finding. Gaps are corrected or reported.

## 6. Common Mistakes and Misconceptions

- Skipping verification and examining an image that was never checked.
- Treating examination as analysis and reporting tool output as a conclusion.
- Writing the report at the end from memory instead of from continuous notes.
- Forgetting that documentation runs through every phase.
- Claiming a hypothesis is proven because it fits one artifact.
- Ignoring the review phase.

## 7. Relationship to Other Notes

[[Introduction-to-Digital-Forensics]] introduces the discipline. [[Forensic-Readiness]] covers preparation. [[Forensic-Soundness]], [[Scientific-Method-in-Digital-Investigations]], and [[Forensic-Hypothesis-Development]] explain the reasoning. [[Forensic-Examination-vs-Analysis]] and [[Forensic-Reporting]] cover the phase boundary. [[Digital-Evidence-Preservation]] covers preservation. The four labs let the reader practise planning, identification, hypotheses, and inventory.

## 8. Summary

The investigation lifecycle provides structure and accountability. Prepare with authority, identify sources, preserve and acquire, verify integrity, examine working copies, analyze with hypotheses, report clearly, and review. Every phase has an output and every output has a record. Keep acquisition, examination, analysis, and reporting distinct, and keep documentation continuous.

## 9. Worked Scenario: One Case Through All Eight Phases

### 9.1 Preparation and authorization

A training case begins with a written request. The question is whether a specific synthetic spreadsheet was present on a laboratory workstation during a stated window. The request names the device, the date range, and the permitted actions. Legal authority is recorded as laboratory policy for a training image owned by the organization. The examiner writes a plan that lists the sources, the tools, and the expected outputs. This is phase one. Its output is the plan and the authority record.

Before any work begins, the examiner checks that the tools are installed and validated. The version of each tool is written into the plan. A tool that has not been tested on known data is not used in the case.

### 9.2 Identification

The examiner lists the sources. The workstation disk holds files and metadata. The operating system audit log may hold file events. The application history may hold a recent-file entry. A central log server may hold authentication events. A remote service export may hold a copy of the document. The list is prioritized by fragility and by the chance that each source contains the answer.

The output of identification is the source list. It includes what is expected from each source and what would make the source unreliable. This list is later used to explain gaps.

### 9.3 Preservation and acquisition

The workstation is imaged with a documented tool and version. A write blocker is used where feasible. The image receives an identifier. The central log export is requested and saved with the request time. The remote service export is requested separately. Volatile data was not captured because the workstation was already powered off when the request arrived. This limitation is written down at acquisition time, not remembered later.

The output is a set of evidence records and images. Each record includes collector, time, timezone, method, tool version, and hash.

### 9.4 Verification

Hashes are computed for the source where available and for the image. The values match. A working copy is created from the verified image and hashed again. The verification record states the algorithm, the values, the comparison result, and the operator. This is the point where the examiner earns the right to begin examination. A failed comparison would stop the case.

### 9.5 Examination

The working copy is mounted read-only in the analysis environment. The examiner lists files, extracts file records, parses the history database, and exports relevant log lines. Each extraction receives its own identifier and is stored as derived evidence. The examination log records every command and tool version. No conclusion is written during this phase. The examiner is making data visible.

A question arises during examination. The application history row uses a field whose meaning is unclear. The examiner checks the application version and consults documentation before interpreting it. That small loop is normal.

### 9.6 Analysis and hypothesis testing

The examiner forms two hypotheses. The first says the spreadsheet was created and saved locally. The second says it was copied from the remote service. Predictions are written for each. Local creation predicts editor artifacts and matching file records. Copying predicts a transfer log and metadata that may preserve older timestamps.

The examiner tests both on the working copy and the exports. A sync client log contains a download event close to the file time. This supports the second hypothesis. No editor temp file is found. The first hypothesis is weakened but not eliminated, because temp files may have been cleaned. The finding states which explanation is better supported and which remains possible.

Observation, interpretation, and assumption are kept separate. The observed fact is a record with a value. The interpretation is that a system wrote it. The assumption that a person created the file is not made.

### 9.7 Documentation and reporting

The report presents the question, scope, sources, methods, findings, alternatives, and limits. It names evidence identifiers and tool versions. It states that memory was not captured and that the sync client log may be incomplete. It explains that timestamps were converted to Coordinated Universal Time (UTC) using the recorded source timezone. It does not name a person, because the question did not ask for one and the data could not support one.

### 9.8 Review and preservation of results

A second examiner reviews the case. The reviewer follows the chain from each finding back to an evidence identifier and a tool output. The reviewer asks whether alternatives were considered and whether limits were stated. One gap is found: the application version was not recorded in the examination log. The report is amended to note this. The case record, including the report, images, logs, and derived data, is stored with access control.

### 9.9 Lessons

The scenario shows that the lifecycle is practical rather than ceremonial. Each phase produces an output that the next phase needs. Verification comes before examination. Examination comes before analysis. Documentation runs throughout. Review catches gaps that the examiner missed. A lifecycle followed in this way produces findings that survive scrutiny.

## 10. Lifecycle Self-Check

1. Why must verification come before examination?
2. What output should identification produce, and how is it used later in the report?
3. Give one example of a question raised during analysis that would send the examiner back to examination.
4. Why is documentation described as continuous even though the diagram shows it near the end?
5. What does the review phase check that the examiner may have missed?
6. Explain the difference between acquisition and examination in one sentence each.

Answering these questions reinforces the practical point of the lifecycle. Verification before examination ensures that the data being read is the data that was acquired. The identification list is used later to explain gaps. Iteration is normal when analysis raises a question that examination can answer. Documentation runs throughout because details such as tool versions cannot be reconstructed afterwards. Review checks chain, method, support, and limits. Acquisition creates a faithful copy; examination makes that copy visible without interpreting it.

## 11. Closing Note on Phase Records

A useful way to test an investigation is to ask for the output of each phase before asking for the conclusion. If a phase has no record, the investigation is incomplete even when the final report reads well. The eight outputs named earlier are the minimum: plan and authority, source list, evidence records and images, verification record, examination log, analysis findings, report, and reviewed case record. A reviewer who can follow these outputs in order can evaluate the work. A reviewer who cannot will treat the conclusion as unsupported. Keep the records, and the lifecycle becomes visible rather than assumed.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology. August 2012. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
