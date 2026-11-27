---
title: Investigation Plan Lab
aliases:
  - Lab: Investigation Plan
tags:
  - digital-forensics
  - lab
  - fundamentals
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Labs
difficulty: beginner
---

# Investigation Plan Lab

> [!info]+ Key idea
>
> This lab builds a written investigation plan from a synthetic request. The plan defines the question, authority, scope, sources, priorities, and outputs before any evidence is touched. A plan made in calm conditions replaces improvisation during the case.

## Lab Title

Investigation Plan Lab. This lab practices the first phase of the digital forensic investigation lifecycle. The learner turns a loose request into a structured plan that another person can follow and review. All names, devices, times, and data in this lab are invented.


## Objective

The objective of this lab is to practice investigation plan on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner. No prior forensic casework is assumed. The learner should be comfortable with a command line and with reading Markdown. Familiarity with [[Digital-Forensic-Investigation-Lifecycle]] helps but is not required.

## Estimated Completion Time

Ninety minutes. This includes reading the scenario, writing the plan, running the small setup scripts, and answering the review questions. No evidence acquisition is performed.

## Learning Objectives

After completing this lab, the learner can:

1. Turn a broad request into a focused, answerable question.
2. State authority and scope before any collection.
3. Identify candidate evidence sources and rank them by fragility.
4. Name the output that each phase of the lifecycle should produce.
5. Record tool names and versions in a plan.
6. Separate observations from interpretations in a written plan.
7. State limitations that are already known before work begins.

The objectives focus on decisions rather than tools. A learner who completes the lab should be able to explain why each field exists. Being able to fill a template is not the same as understanding the plan. Reviewers test understanding by asking why a source is included or why a limit is stated.


## Prerequisites

Basic computer and file-system concepts. Read the introduction notes in `Forensics-Fundamentals/` before starting.

## Background Scenario

A training organization reports that a laboratory workstation may have been used outside normal hours. The request says only that someone wants to know what happened. The examiner assigned to the case refuses to start work with such a vague request. The examiner asks the requester three questions. What exactly do you want to know? Which devices or accounts may I examine? What time window matters?

The requester answers. The question is whether a synthetic file named `plan_note.txt` was present on the workstation during a stated window. The device is a single laboratory workstation. The window runs from 09:00 to 17:00 local time on one day. No cloud accounts are in scope. No personal devices are in scope.

The examiner writes these answers into a plan. The plan is approved before any data is touched. This lab recreates that exercise with invented data.

Notice that the requester did not ask who was responsible. The examiner does not add that question. Expanding a question without authority would change the scope. If the requester later wants attribution, a new scope and new sources would be needed. The discipline of keeping the original question visible prevents a plan from growing silently.

## Evidence Description

The scenario describes six potential evidence sources. None is examined in this lab. They are listed so that the learner can practise prioritization.

- The workstation disk, which may hold files and file records.
- The operating system audit log, if logging was enabled.
- The application history database of a text editor.
- The recent-file list maintained by the desktop environment.
- A central log server that collects authentication events.
- A cloud service that may hold a copy of the file, explicitly outside scope.

Each source has a failure mode. The disk may have deleted data. The audit log may be disabled. The application database may use an unsupported version. The recent-file list may be cleared. The central server may use a different clock. The cloud service is out of scope regardless of relevance.

## Evidence Identifiers

The plan assigns identifiers before collection. The table below shows the identifiers used in this lab.

| Identifier | Description | In scope |
|---|---|---|
| E-SYN-001 | Laboratory workstation disk | Yes |
| E-SYN-002 | Local audit log on workstation | Yes |
| E-SYN-003 | Editor history database | Yes |
| E-SYN-004 | Desktop recent-file list | Yes |
| E-SYN-005 | Central authentication log export | Yes |
| E-SYN-006 | Cloud service record | No |

The identifiers are assigned by the lab, not taken from real hardware. In a real case, physical serial numbers and logical volume identifiers would also be recorded.

## Authorization and Scope

The written scope is short and specific. It names one workstation, one date range, and one question. It excludes cloud services and personal devices. It authorizes read-only examination and forbids live account access.

> [!warning]+ Scope rule
>
> Relevance does not create authority. If an out-of-scope item appears relevant, record the discovery and request a scope expansion. Do not examine it informally. See [[Ethical-and-Legal-Considerations]].

The plan records the authority reference as a synthetic label. In a real case, this field would point to a warrant, consent form, or organizational policy. The examiner does not interpret the law. Legal counsel does.

## Required Software

- A computer with a POSIX shell, or Windows with PowerShell.
- Python 3 for the small planning script.
- A plain text editor for writing the plan.
- No forensic acquisition tool is required for this lab.

All software should be installed before the lab begins. The learner does not need administrator privileges for the synthetic files created here.

## Tool Versions

| Tool | Version used in this lab | Purpose |
|---|---|---|
| Python 3 | 3.10 or later | Generate the plan record |
| POSIX shell | Any current version | Create directories and files |
| sha256sum | Any current version | Demonstrate a baseline hash |
| PowerShell | 7 or later, optional | Windows alternative |

Version numbers are recorded because results can change between versions. The learner should record the actual versions on the lab machine.

## Lab Architecture

The lab uses three directories. Evidence is simulated in one directory, work output in another, and records in a third. This separation mirrors the rule that original evidence and working output must not be mixed.

```mermaid
flowchart TD
  A["lab root"] --> B["evidence simulated sources"]
  A --> C["work generated plan"]
  A --> D["records authority and identifiers"]
  B --> E["read only listing"]
  C --> F["plan.md"]
  D --> G["scope.txt"]
```

The diagram shows that the lab never writes into the evidence directory. The plan and scope files are outputs created in separate directories.

## Dataset Source

The dataset is created entirely by the setup script in this lab. It contains invented file names and text. It is not copied from a real system and contains no real personal information. No external dataset is downloaded.

Because the data are generated locally, the learner controls the full provenance. This is the safest way to practise planning before working with shared training images. Public training images from NIST CFReDS and Digital Corpora are suitable for later labs, but their licensing should be checked before use.

## Dataset Licensing Information

The synthetic data in this lab are original to this exercise. The learner may copy, modify, and delete them within the lab. No third-party licence applies. External datasets are not used, so no redistribution question arises.

This statement matters because forensic training often uses real-like data. If a learner later substitutes a public dataset, the licence and attribution must be recorded in the plan.

## Setup Instructions

1. Create a disposable lab directory.

```bash
mkdir -p plan-lab/evidence plan-lab/work plan-lab/records
```

2. Create the synthetic evidence list. The list describes sources but contains no evidence content.

```bash
printf 'E-SYN-001 workstation disk\nE-SYN-002 audit log\nE-SYN-003 editor history\nE-SYN-004 recent files\nE-SYN-005 central auth export\nE-SYN-006 cloud record out of scope\n' > plan-lab/evidence/source_list.txt
```

3. Record the authority reference and scope in the records directory.

```bash
printf 'authority=SYN-AUTH-2026-001\nscope=one workstation; one date window; read only\nexcluded=cloud accounts; personal devices\n' > plan-lab/records/scope.txt
```

4. Record the tool versions actually present on the lab machine.

```bash
python3 --version
sha256sum --version
```

Each command creates or displays a small text artifact. The purpose is to build a record before planning begins. No command modifies an original source.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use only the synthetic scenario supplied with the lab.

## Evidence Preservation Instructions

Even in a planning lab, preservation habits apply. Compute a baseline hash of the source list before reading it. Store the hash in the records directory, not beside the file it describes.

```bash
sha256sum plan-lab/evidence/source_list.txt > plan-lab/records/source_list.sha256
sha256sum -c plan-lab/records/source_list.sha256
```

The first command writes a digest. The second checks it. Expected output is an OK line when the file has not changed. Interpretation: the value supports integrity of the simulated source list. It does not prove authenticity.

Do not edit the source list after hashing. If an edit is necessary, record the reason and compute a new baseline. In real work, the original would never be edited.

## Step-by-Step Procedure

1. Read the background scenario and write the question in one sentence.
2. Write the authority reference and scope from the records directory into the plan.
3. Copy the six evidence identifiers into the plan table.
4. Mark each source as in scope or out of scope.
5. Rank the in-scope sources by fragility. Volatile sources come first.
6. For each source, write what question it can answer and what it cannot answer.
7. Name the output expected from each lifecycle phase.
8. Record the tool names and versions that would be used.
9. Write the known limitations of the plan.
10. Have a second person read the plan and ask what is missing.

The tenth step is important. A plan that has not been challenged is usually incomplete.

When ranking sources, use a simple rule. Ask what would be lost if the workstation were powered off immediately. Anything on that list belongs near the front. When writing what a source cannot answer, be specific. A recent-file list cannot identify the person who caused an entry. A central authentication export cannot answer file-level questions. These statements become limitations in the final report.

## Commands and Code

The following script generates a structured plan from the entries written by the learner. It uses only the Python standard library.

```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path

WORK = Path("plan-lab/work")


@dataclass(frozen=True)
class Plan:
    question: str
    authority: str
    scope: str
    sources: list[str]
    limitations: str


def render(plan: Plan) -> str:
    source_lines = "\n".join(f"- {item}" for item in plan.sources)
    return (
        f"# Investigation Plan\n\n"
        f"question: {plan.question}\n"
        f"authority: {plan.authority}\n"
        f"scope: {plan.scope}\n\n"
        f"sources:\n{source_lines}\n\n"
        f"limitations: {plan.limitations}\n"
    )


if __name__ == "__main__":
    sample = Plan(
        "Was plan_note.txt present on E-SYN-001 during the stated window?",
        "SYN-AUTH-2026-001",
        "one workstation; one date window; read only",
        [
            "E-SYN-001 workstation disk",
            "E-SYN-002 local audit log",
            "E-SYN-003 editor history",
            "E-SYN-004 recent-file list",
            "E-SYN-005 central authentication export",
        ],
        "memory not captured; clock accuracy unverified",
    )
    output = WORK / "plan.md"
    output.write_text(render(sample), encoding="utf-8")
    print(output)
```

The `Plan` class is frozen so that entries cannot change silently. `render` builds Markdown text. `main` writes the plan into the work directory. Expected output is the path to the generated file. Interpretation: the plan is a hypothesis about what work is needed, not evidence.

Validation status: NOT_TESTED. The script was not executed in this writing environment.

## Expected Output

The learner should produce four artifacts. Illustrative content is shown below. This is example text, not captured output from a real tool.

```text
question: Was plan_note.txt present on E-SYN-001 during the stated window?
authority: SYN-AUTH-2026-001
scope: one workstation; one date window; read only
sources: E-SYN-001 through E-SYN-005
limitations: memory not captured; clock accuracy unverified
```

The plan.md file should contain the same fields in Markdown form. The scope.txt and source_list.sha256 files already exist from setup. A hash check should report OK. All outputs are analytical or administrative records. None is evidence.

## Technical Explanation

Planning works because it fixes decisions before pressure arrives. A narrow question makes artifacts identifiable. Authority and scope keep collection lawful and focused. A source list prevents the examiner from forgetting fragile sources. Expected outputs give every phase a deliverable.

Ordering by fragility is a direct consequence of volatility. Memory disappears at power off. Logs may rotate. Disk data persists but can be altered. The order of collection follows that pattern. RFC 3227 discusses the same principle.

The plan also separates observation from interpretation. Saying that a source may contain a file is an interpretation. Saying that the file exists would be an observation, and no evidence has been examined yet. Writing this distinction into the plan prevents early assumptions.

Expected outputs matter for the same reason. A phase with no output record is effectively unfinished. The plan names the plan, the source list, the evidence records, the verification record, the examination log, the findings, the report, and the reviewed case record. A reviewer can then ask for each output in turn. This is a practical test of whether the investigation followed its own plan.

## Evidence Interpretation

No evidence is examined in this lab, so there are no forensic findings. The interpretation exercise concerns the plan itself.

- Observation. The source list names six sources, one marked out of scope.
- Interpretation. Five sources are candidates for examination.
- Assumption. The workstation was powered on during the window.

The third statement is not supported by the scenario. The plan should record it as an assumption to check, not as a fact. This habit is the same one used in later analysis work.

## Alternative Explanations

The plan should consider why sources might be missing. A missing audit log may mean disabled logging or rotation. A missing editor record may mean the application was not used or that cleanup ran. A central log gap may mean a forwarding rule excluded the event type. The plan should also consider that the file name may be common and that a matching name is weak evidence.

Listing alternatives at the planning stage is useful. It tells the examiner what to check first. It also reduces the chance of treating an early absence as a conclusion.

## Validation Procedure

1. Check that the plan contains a single focused question.
2. Check that authority and scope are named.
3. Check that all six sources appear with scope status.
4. Check that the out-of-scope source is marked clearly.
5. Check that every lifecycle phase has an output.
6. Run `sha256sum -c plan-lab/records/source_list.sha256` and confirm OK.
7. Ask another person to identify one missing field.

If any check fails, amend the plan and rerun the checks. Record amendments with a date.

A useful additional check is to remove the question from the plan and ask the second reader to infer it from the source list. If the reader cannot, the links between question and sources are too weak. This test exposes plans that list many sources without explaining why each one matters. It also prepares the learner for relevance decisions in later analysis work.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

This lab uses simulated data. No acquisition or examination occurs. The learner does not practise write blocking, memory capture, or tool validation. The plan is a paper exercise. Real cases add legal complexity, time pressure, and technical failure modes that a lab cannot reproduce. The tool versions are examples and must be replaced with actual versions.


## Troubleshooting

If an evidence type is unclear, re-read the definition and state the observation before the interpretation. If the report lacks a limitation, add one rather than strengthening the conclusion.

## Cleanup Instructions

Delete the lab directory when finished.

```bash
rm -rf plan-lab
```

Verify that the directory is gone. Do not run this command against any other directory. In a real case, evidence is retained according to policy and legal holds; cleanup applies only to this synthetic lab.

## Review Questions

1. Why is a broad request turned into a narrow question?
2. What is the difference between relevance and authority?
3. Why are volatile sources collected first?
4. Name the output of the verification phase.
5. Why should tool versions appear in a plan?
6. What is the risk of treating a missing log as evidence of no event?
7. Why should assumptions be listed before examination?
8. What does a second reviewer add to the process?

Answer each question in writing before comparing with the plan you produced. A good answer names a rule and a reason. For example, the answer to the third question should mention that memory and connection state disappear at power off, while disk data persists. Answers that only restate the question are incomplete. Use [[Forensic-Readiness]] and [[Digital-Forensic-Investigation-Lifecycle]] to check your reasoning.

One more check is useful. Ask whether the plan could be reused for a different case by changing only the names. If it could, the plan is too generic. A good plan contains details that came from this specific request, such as the exact window, the named exclusions, and the known limitations of these sources. Those details are what make a plan reviewable rather than decorative.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology. August 2012. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
