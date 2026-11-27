---
title: Forensic Hypothesis Lab
aliases:
  - Lab: Forensic Hypothesis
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

# Forensic Hypothesis Lab

> [!info]+ Key idea
>
> This lab turns a single synthetic artifact into competing hypotheses, predictions, and tests. The learner records which explanation is better supported and which alternatives remain open. A hypothesis that survives testing is supported, not proven.

## Lab Title

Forensic Hypothesis Lab. This lab practises hypothesis development and testing on invented data. The learner writes several explanations for one observation, predicts what evidence each would require, and checks those predictions against simulated artifacts. The output is a hypothesis log with bounded findings.

The exercise is deliberately small. One observation and five artifacts are enough to show the whole method. A larger case would add more sources and more competing ideas, but the reasoning would be identical. Mastering the small version prevents the common error of collecting many artifacts without a testable question.


## Objective

The objective of this lab is to practice forensic hypothesis on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner to intermediate. The learner should understand the difference between observation and interpretation. Reading [[Forensic-Hypothesis-Development]] and [[Scientific-Method-in-Digital-Investigations]] first is recommended.

## Estimated Completion Time

Two hours. This includes scenario reading, construction of the hypothesis log, script execution, and review questions. No real evidence is examined.

## Learning Objectives

After completing this lab, the learner can:

1. State a testable hypothesis from an observation.
2. Generate several competing explanations before testing.
3. Write a prediction for each hypothesis.
4. Identify a discriminating artifact that separates hypotheses.
5. Test predictions on a verified working copy.
6. Rank support without claiming proof.
7. Separate observation, interpretation, and assumption in a finding.
8. State alternatives that remain after testing.

The objectives emphasise comparison. A learner who tests only one explanation has not met them.

A further objective is to record the reasoning, not just the outcome. A matrix that lists hypotheses and results is useful, but a short paragraph explaining why one discriminator mattered is more useful. The paragraph forces the learner to state the logic that connects an artifact to a hypothesis. Reviewers read that paragraph first because it reveals whether the ranking was deliberate.


## Prerequisites

Basic computer and file-system concepts. Read the introduction notes in `Forensics-Fundamentals/` before starting.

## Background Scenario

A training image contains a log file with one unexpected entry. The entry records a process start at 03:14 local time on a weekday. Normal activity on this workstation occurs between 08:00 and 18:00. The requester asks what caused the entry.

The examiner refuses to answer who caused it. The question is narrowed to what kind of process produced the event. The available sources are a process audit log, a scheduler configuration, a package manager log, an authentication log, and a synthetic memory image captured shortly after the event. All data are invented.

The examiner writes three candidate explanations. A scheduled job started the process. An update service started the process. An interactive session started the process. A fourth mundane explanation is added: the log entry is a parsing artifact. The learner tests all four.

The order of the candidates is deliberately mixed. If the learner started with the most dramatic explanation, the exercise would encourage confirmation. Listing a parsing error alongside behavioural explanations keeps the reasoning balanced. In real work, mundane causes explain many artifacts that initially look suspicious.

## Evidence Description

The simulated evidence set contains five artifacts. Each is described only enough for the exercise.

- A process audit log with one entry at 03:14 local time.
- A scheduler configuration file with no matching job.
- A package manager log with no event near that time.
- An authentication log containing a session record starting at 03:12.
- A synthetic memory image containing a process structure and its parent identifier.

None of these artifacts proves a human action. The audit log records a system event. The session record may be automated. The memory image is a snapshot taken later. The learner must keep these limits visible.

Notice also that the artifacts come from different time bases. The audit log and authentication log use local time. The memory summary has no timestamp at all. Before any correlation, the learner would need to record the timezone of each source and consider clock drift. In this simplified lab the values are close enough to compare, but the limitation should still be written down.

## Evidence Identifiers

| Identifier | Artifact | Role in testing |
|---|---|---|
| H-SYN-001 | Process audit entry | Observation to explain |
| H-SYN-002 | Scheduler configuration | Test for H1 |
| H-SYN-003 | Package manager log | Test for H2 |
| H-SYN-004 | Authentication session record | Test for H3 |
| H-SYN-005 | Synthetic memory summary | Test for H3 and parsing check |

Identifiers are assigned for the lab. They do not represent real evidence numbers. In a real case, each artifact would also carry the identifier of its source image or export.

The learner should use the same identifier in the matrix, the finding, and the review answers. Switching between file names and labels makes the chain hard to follow. Consistent naming is a small discipline that pays off when a reviewer asks where a statement came from.

## Authorization and Scope

The authority reference is synthetic. The scope covers one workstation image and the stated window. It permits read-only examination. It excludes cloud records and other devices.

The learner must not expand the question to attribution. Identifying a person would require account records, physical seizure information, or witness statements that are not in scope. This boundary is part of the exercise. See [[Ethical-and-Legal-Considerations]].

## Required Software

- A POSIX shell or Windows PowerShell.
- Python 3 standard library.
- A plain text editor.
- No forensic acquisition tool is required.

The learner should verify that Python runs before beginning. All files are created by the setup script.

## Tool Versions

| Tool | Version used in this lab | Purpose |
|---|---|---|
| Python 3 | 3.10 or later | Generate the hypothesis matrix |
| POSIX shell | Any current version | Create lab directories |
| sha256sum | Any current version | Baseline hash of artifacts |
| grep | Any current version | Search simulated logs |
| PowerShell | 7 or later, optional | Windows alternative |

Record the actual versions present on the lab machine.

## Lab Architecture

The lab separates simulated artifacts, work output, and records. The learner reads artifacts but never edits them. The hypothesis matrix is written into the work directory.

```mermaid
flowchart TD
  A["Lab root"] --> B["evidence simulated artifacts"]
  A --> C["work hypothesis matrix"]
  A --> D["records scope and hashes"]
  B --> E["read only tests"]
  E --> C
  C --> F["finding with limits"]
```

The diagram shows that tests flow from artifacts into the matrix. The final finding is derived from recorded tests, not from intuition.

## Dataset Source

All artifacts are generated by the setup script. They contain invented names, times, and identifiers. No external dataset is downloaded. This gives the learner complete control over provenance and avoids licensing questions.

## Dataset Licensing Information

The dataset is original to this lab. The learner may copy, read, and delete it within the lab. No third-party licence applies. If a public dataset is substituted, its source and licence must be recorded before use.

## Setup Instructions

1. Create the lab directories.

```bash
mkdir -p hypothesis-lab/evidence hypothesis-lab/work hypothesis-lab/records
```

2. Create the simulated artifacts.

```bash
printf '2026-11-20T03:14:10+03:00 process_start name=synthetic_tool pid=4242\n' > hypothesis-lab/evidence/audit.log
printf 'no matching job entry\n' > hypothesis-lab/evidence/scheduler.txt
printf 'no package event at 03:14\n' > hypothesis-lab/evidence/packages.log
printf '2026-11-20T03:12:00+03:00 session_start user=synthetic_user\n' > hypothesis-lab/evidence/auth.log
printf 'pid=4242 parent=session_manager\n' > hypothesis-lab/evidence/memory_summary.txt
```

3. Record the authority and scope.

```bash
printf 'authority=SYN-AUTH-2026-003\nscope=one workstation image; process start question\nexcluded=attribution; cloud records\n' > hypothesis-lab/records/scope.txt
```

4. Confirm the artifact count.

```bash
wc -l hypothesis-lab/evidence/*
```


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use only the synthetic scenario supplied with the lab.

## Evidence Preservation Instructions

Hash all artifacts before testing. Store the manifest in records.

```bash
sha256sum hypothesis-lab/evidence/* > hypothesis-lab/records/artifacts.sha256
sha256sum -c hypothesis-lab/records/artifacts.sha256
```

The check should report OK for each file. Interpretation: the digests support integrity of the simulated artifacts. They do not prove authenticity. Do not edit artifacts after the baseline. If an edit is needed, record it and compute a new baseline.

The manifest should be stored in the records directory rather than beside the artifacts. In a real case, a manifest stored with the evidence it describes can be changed along with the evidence. Separation is a simple control that makes tampering more visible.

## Step-by-Step Procedure

1. Write the observation in one sentence without interpreting it.
2. Write at least three candidate hypotheses, including one mundane cause.
3. For each hypothesis, state what artifact must exist if it is true.
4. Identify one discriminator that would separate at least two hypotheses.
5. Test each prediction using read-only commands.
6. Record which predictions were observed and which were absent.
7. Check whether an absent artifact could have been recorded at all.
8. Rank hypotheses by support.
9. Write the alternatives that remain.
10. State the limits of the finding.

Step seven prevents a common error. An absent scheduler entry supports H1 only if the scheduler log was enabled and complete. The simulated scheduler artifact says no matching job, so the test is meaningful within the lab. A real case would require a configuration check.

Step nine is equally important. A finding that lists only the supported hypothesis invites the reader to assume the others were disproved. Writing the remaining alternatives tells the reader exactly how strong the support is. The phrase cannot be excluded is often more informative than a stronger claim that would not survive review.

## Commands and Code

The script below produces a hypothesis matrix from the learner's entries.

```python
from __future__ import annotations

from dataclasses import dataclass

WORK = "hypothesis-lab/work/hypothesis_matrix.txt"


@dataclass(frozen=True)
class Hypothesis:
    name: str
    required_artifact: str
    observed: bool
    note: str


def render(rows: list[Hypothesis]) -> str:
    lines = ["hypothesis | required artifact | observed | support | note"]
    for row in rows:
        support = "supported" if row.observed else "weakened"
        lines.append(
            f"{row.name} | {row.required_artifact} | {row.observed} | {support} | {row.note}"
        )
    return "\n".join(lines)


if __name__ == "__main__":
    rows = [
        Hypothesis("H1 scheduled job", "scheduler entry", False, "none found"),
        Hypothesis("H2 update service", "package event", False, "none found"),
        Hypothesis("H3 interactive session", "session record", True, "03:12 record"),
        Hypothesis("H4 parsing artifact", "second parser disagreement", False, "not tested"),
    ]
    with open(WORK, "w", encoding="utf-8") as handle:
        handle.write(render(rows) + "\n")
    print(WORK)
```

Purpose. Record each hypothesis with its prediction and test result.

Structure. A frozen dataclass prevents silent changes. `render` builds a text table. Expected output. A path to the matrix file. Interpretation. H3 gains relative support from the session record. H4 remains untested and must not be treated as eliminated.

Validation status: NOT_TESTED. The script was not executed in this writing environment.

The learner should also consider a manual test for H4. Reading the raw bytes of the audit record with a hex viewer would show whether the record contains fields the parser ignored. If the raw record matches the parsed output, H4 is weakened. If extra fields exist, the parser must be investigated before any conclusion is drawn. This manual test is not performed in the lab, which is why H4 remains untested.

## Expected Output

The learner should produce a matrix, a finding, and an artifact hash manifest. Illustrative content follows. This is example text, not captured tool output.

```text
H3 interactive session | session record | True | supported | 03:12 record
H1 scheduled job | scheduler entry | False | weakened | none found
```

The finding should state that an interactive session record precedes the process event. It should not identify a person. It should state that the session may have been automated and that the memory summary is a snapshot taken later.

A good finding also names what was not tested. H4 remains open because no second parser was used. Writing that sentence shows the reader where the work stopped. It is better than implying that every hypothesis was checked.

## Technical Explanation

Hypothesis testing works by comparison. A single hypothesis tested alone will usually survive, because ambiguous data can be read favourably. Competing hypotheses force the examiner to find evidence that separates them. That evidence is called a discriminator.

A good prediction names a specific artifact. The prediction for H3 is that a session record should precede the process start. This is specific and could fail. The prediction for H1 is that a scheduler entry should exist. Both were checked. H3 survived; H1 was weakened.

Parsing error is included as a hypothesis because tools can misread data. A second parser or a direct inspection of the raw record would test it. In this lab it remains untested, so the report must say that it was not eliminated.

A hypothesis that survives one test is not proven. It has simply failed to be eliminated by that test. Additional sources might weaken it. The memory summary supports the idea of a session-related parent process, but it is a snapshot taken after the event. Process structures can change. The learner should write support in relative terms rather than treating H3 as the answer.

## Evidence Interpretation

- Observation. The audit log contains a process start entry at 03:14 local time.
- Interpretation. A system recorded a process start at that value.
- Assumption. An interactive human caused the process.

The third statement is not supported. The session record may be automated. The memory summary shows a parent process, not a person. The finding stops at interpretation.

## Alternative Explanations

Several alternatives remain. The session may belong to a service account running a script. The package log may be incomplete. The scheduler configuration may have been changed after the event. The audit entry may have been written by a process with a copied name. The clock may be wrong, which would weaken the time ordering. The learner lists these and states which the data exclude.

## Validation Procedure

1. Confirm the artifact hash check reports OK.
2. Confirm at least three hypotheses were written before testing.
3. Confirm each hypothesis has a prediction.
4. Confirm at least one discriminator was identified.
5. Confirm H4 is marked untested rather than eliminated.
6. Confirm the finding contains no attribution.
7. Confirm alternatives and limits are stated.

If a check fails, amend the matrix and rerun validation. Record amendments with a date.

An extra validation is to ask whether each hypothesis could have been wrong. If a candidate predicts nothing that could be absent, rewrite it. A vague idea such as something unusual happened cannot be tested and should not appear in the matrix. This check is quick and prevents a common error in student work.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The lab uses simulated artifacts. No real memory image or parser is used. The memory summary is a text file, not a captured image. Real cases require symbol tables, validated plugins, and careful treatment of live acquisition changes. Plugin names in Volatility 3 are version-specific; verified examples include `windows.pslist` and `windows.pstree`. Do not assume a Volatility 2 plugin exists in Volatility 3.


## Troubleshooting

If an evidence type is unclear, re-read the definition and state the observation before the interpretation. If the report lacks a limitation, add one rather than strengthening the conclusion.

## Cleanup Instructions

Delete the lab directory when finished.

```bash
rm -rf hypothesis-lab
```

Confirm removal. Do not run this command against any other directory. Cleanup applies only to this synthetic lab.

## Review Questions

1. Why should competing hypotheses be written before testing?
2. What is a discriminator, and how is it different from a prediction?
3. Why is parsing error included as a hypothesis?
4. What is the risk of treating an absent artifact as proof?
5. Why must H4 remain untested in this lab?
6. How should support be expressed in the finding?
7. Why is attribution outside the question?
8. What does a second reviewer check in the matrix?

Use [[Forensic-Hypothesis-Development]] to check your answers. A complete answer states a rule and a reason.

After answering, write one paragraph describing what additional source would most improve the finding. A candidate answer is a process creation record with an account identifier, because it would directly test whether the session was interactive. Naming the missing source makes the limitation concrete and gives the requester a clear next step.

As a final exercise, rewrite the finding using the phrase consistent with instead of suggests, and then rewrite it again with a stronger claim. Compare the three versions. The strongest version will likely say more than the evidence supports. The middle version is usually the right one for forensic reporting. This comparison trains the language discipline that separates a defensible finding from an overclaim.

A last point about H4. In a real case, a parsing error would be tested before the finding was released. The learner should name the test: read the raw audit record with a hex viewer and compare it with the parsed output. Writing down an untested alternative is good practice. Writing down how to test it is better, because it turns a limitation into a next step.

Before closing the lab, reread the first observation you wrote and compare it with your final finding. If the finding contains words that were absent from the observation, ask where they came from. Some will be interpretations supported by tests. Others may be assumptions that slipped in without being noticed. This simple comparison is the fastest way to check that the method worked as intended.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
