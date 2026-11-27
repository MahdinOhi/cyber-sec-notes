---
title: Evidence Source Identification Lab
aliases:
  - Lab: Evidence Source Identification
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

# Evidence Source Identification Lab

> [!info]+ Key idea
>
> This lab builds a source inventory from a synthetic scenario. The learner identifies where relevant records could exist, ranks them by fragility, and records what each source can and cannot answer. Identification is a plan, not a finding.

## Lab Title

Evidence Source Identification Lab. This lab practises the second phase of the investigation lifecycle. The learner lists devices, logs, application records, network captures, and remote services that could hold relevant data. No source is examined in depth. The output is a source inventory with priorities and limits.


## Objective

The objective of this lab is to practice evidence source identification on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Beginner. The learner needs a command line and a text editor. No prior acquisition experience is required. Reading [[Types-of-Digital-Evidence]] and [[Volatile-vs-Non-Volatile-Evidence]] first is useful.

## Estimated Completion Time

Ninety minutes, including scenario reading, inventory construction, script execution, and review questions. The lab uses only simulated data.

## Learning Objectives

After completing this lab, the learner can:

1. Distinguish a source from an artifact.
2. List candidate sources for a narrow question.
3. Rank sources by volatility and by chance of containing the answer.
4. State what each source can and cannot show.
5. Mark sources as in scope or out of scope.
6. Record source identifiers consistently.
7. Explain why an absent source is not the same as an absent event.

These objectives concern judgment. A learner who can recite a list of sources but cannot explain priority has not met them.

A useful way to test the objectives is to explain one ranking decision aloud. For example, why is the recent-file list ranked above the central authentication log for the question about opening a file? The answer should mention that the recent-file list records file paths, while the authentication log records sessions. The correct answer is not that one tool is easier to use.


## Prerequisites

Basic computer and file-system concepts. Read the introduction notes in `Forensics-Fundamentals/` before starting.

## Background Scenario

A training organization asks whether a synthetic spreadsheet named `budget_sheet.xlsx` was opened on a laboratory workstation during a one-day window. The requester also asks whether the file was sent to an external address. The examiner splits this into two questions because they require different sources.

The workstation is a standard laboratory machine. It has a local disk, an operating system audit configuration, a spreadsheet application, and a web browser. The organization runs a central log server and a network sensor. A cloud service is used for file sharing, but the scope explicitly excludes cloud records.

The examiner must identify sources before examining anything. The learner recreates that step. All device names, accounts, and addresses are invented.

The second question about an external address cannot be answered from the workstation alone. A network sensor may show a connection, but it cannot show which process created it unless a memory capture exists. A DNS cache may show a resolved name without showing that a connection occurred. The inventory should record these limits before any tool is run. A learner who writes down the limits early will not be tempted to overclaim later.

## Evidence Description

Nine candidate sources are described. Each has a different fragility and a different chance of answering one of the two questions.

- The workstation disk, which may hold the spreadsheet and file records.
- The recent-file list of the desktop environment.
- The spreadsheet application history and temporary files.
- The operating system audit log, if file access events were enabled.
- The central authentication log, which covers logins only.
- The network sensor capture, which may show an upload.
- The DNS cache on the workstation.
- A browser download history, which may show the file arriving.
- A cloud sharing record, explicitly outside scope.

The learner should notice that some sources answer the first question, some answer the second, and some answer neither well. A source that answers neither should be excluded with a reason.

The central authentication log is a useful example. It is in scope and it is reliable for login events, but it cannot answer whether a spreadsheet was opened. Excluding it from the priority list does not mean deleting it from the inventory. The learner keeps it with a note explaining its limited relevance. This distinction prevents a source from being both included and useless.

## Evidence Identifiers

| Identifier | Source | Primary question | In scope |
|---|---|---|---|
| S-SYN-001 | Workstation disk | Both, indirectly | Yes |
| S-SYN-002 | Desktop recent-file list | Opened locally | Yes |
| S-SYN-003 | Spreadsheet history | Opened locally | Yes |
| S-SYN-004 | Operating system audit log | Opened locally | Yes |
| S-SYN-005 | Central authentication log | Neither directly | Yes |
| S-SYN-006 | Network sensor capture | Sent externally | Yes |
| S-SYN-007 | DNS cache | Sent externally, weakly | Yes |
| S-SYN-008 | Browser download history | Arrival, not opening | Yes |
| S-SYN-009 | Cloud sharing record | Both | No |

Identifiers are assigned for planning. They are not device serial numbers. In a real case, physical and logical identifiers would be recorded separately and linked to these planning labels.

Consistent identifiers are what make an inventory usable. The same label must appear in the scope record, the work output, and any later examination log. A learner who uses different names for the same source will create a broken chain. The habit is small but important. It is tested again in later labs when derived evidence must be traced back to a source.

## Authorization and Scope

The authority reference is a synthetic label. The scope names one workstation, one date window, the central log export, and the network sensor capture for that window. It excludes cloud services and personal devices. It permits read-only examination.

The learner should record the exclusion of S-SYN-009 clearly. The source may be relevant, but authority does not cover it. If the requester later wants cloud evidence, a written scope expansion is required. See [[Evidence-Relevance]] for the distinction between logical relevance and authority.

## Required Software

- A POSIX shell or Windows PowerShell.
- Python 3 standard library.
- A plain text editor.
- No forensic acquisition tool is required.

The learner should confirm that Python runs before starting. No installation is needed if Python 3 is already present.

## Tool Versions

| Tool | Version used in this lab | Purpose |
|---|---|---|
| Python 3 | 3.10 or later | Generate the source inventory |
| POSIX shell | Any current version | Create lab directories |
| sha256sum | Any current version | Baseline hash of the inventory |
| PowerShell | 7 or later, optional | Windows alternative |

Actual versions on the lab machine should be recorded in the work directory.

## Lab Architecture

The lab separates simulated sources, generated work, and records. The learner writes into work and records only. The evidence directory is read-only after setup.

```mermaid
flowchart TD
  A["Lab root"] --> B["evidence simulated source descriptions"]
  A --> C["work inventory output"]
  A --> D["records scope and hashes"]
  B --> E["read only enumeration"]
  C --> F["inventory.md"]
  D --> G["inventory.sha256"]
```

The diagram shows the direction of work. Information flows from evidence descriptions into an inventory. Nothing flows back into the evidence directory.

## Dataset Source

All data are generated by the setup script in this lab. The file contains invented source descriptions and identifiers. No external dataset is downloaded and no real system is inspected. This makes the exercise safe and repeatable.

## Dataset Licensing Information

The dataset is original to this lab. The learner may copy, read, and delete it within the lab. No third-party licence applies. If a learner replaces it with a public training image, the source and licence must be recorded in the inventory before use.

## Setup Instructions

1. Create the lab directories.

```bash
mkdir -p source-lab/evidence source-lab/work source-lab/records
```

2. Create the simulated source descriptions.

```bash
printf 'S-SYN-001|workstation disk|both|yes\nS-SYN-002|recent files|opened|yes\nS-SYN-003|spreadsheet history|opened|yes\nS-SYN-004|audit log|opened|yes\nS-SYN-005|central auth|neither|yes\nS-SYN-006|network capture|sent|yes\nS-SYN-007|dns cache|sent weak|yes\nS-SYN-008|browser history|arrival|yes\nS-SYN-009|cloud record|both|no\n' > source-lab/evidence/sources.txt
```

3. Record the authority and scope.

```bash
printf 'authority=SYN-AUTH-2026-002\nscope=workstation plus central log and sensor capture\nexcluded=cloud records\n' > source-lab/records/scope.txt
```

4. Confirm file creation.

```bash
wc -l source-lab/evidence/sources.txt
```

The expected count is nine lines. Each line describes one candidate source.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Use only the synthetic scenario supplied with the lab.

## Evidence Preservation Instructions

Preserve the source description file before working with it.

```bash
sha256sum source-lab/evidence/sources.txt > source-lab/records/sources.sha256
sha256sum -c source-lab/records/sources.sha256
```

The check should report OK. Interpretation: the simulation file has not changed. Do not edit it after the baseline. If an edit is required, record it and compute a new baseline. This habit mirrors real preservation practice, where originals are never modified to fit an analysis.

## Step-by-Step Procedure

1. Read each source description in the evidence directory.
2. For each source, write one sentence on what it could show.
3. For each source, write one sentence on what it cannot show.
4. Rank in-scope sources by fragility.
5. Rank in-scope sources by chance of answering a question.
6. Combine the two rankings into a priority order.
7. Mark S-SYN-009 as out of scope and record the reason.
8. Write the inventory into the work directory.
9. Hash the inventory and store the value in records.
10. Ask a second reader whether any source was overlooked.

Step six is where judgment matters. A source that is fragile but unlikely to answer the question may rank below a stable source that is likely to answer it. The learner should explain the choice rather than applying a formula blindly.

A practical ranking method uses two columns. The first column marks fragility as high, medium, or low. The second marks likelihood of containing the answer in the same terms. A source that is both highly fragile and highly likely goes first. A source that is stable but unlikely goes later. A source that is fragile and unlikely may be captured early only if capture is cheap. Record the reason for each placement so that a reviewer can challenge it.

## Commands and Code

The script below reads the simulated source list and produces a Markdown inventory. It uses only the Python standard library.

```python
from __future__ import annotations

from pathlib import Path

SOURCE = Path("source-lab/evidence/sources.txt")
OUTPUT = Path("source-lab/work/inventory.md")


def build_table(lines: list[str]) -> str:
    rows = ["| id | source | question | in scope |", "|---|---|---|---|"]
    for line in lines:
        parts = line.strip().split("|")
        if len(parts) == 4:
            rows.append("| " + " | ".join(parts) + " |")
    return "\n".join(rows)


if __name__ == "__main__":
    data = SOURCE.read_text(encoding="utf-8").splitlines()
    header = "# Source inventory\n\nGenerated from simulated descriptions.\n\n"
    OUTPUT.write_text(header + build_table(data) + "\n", encoding="utf-8")
    print(OUTPUT)
```

Objective. Convert a pipe-delimited source list into a readable table. Structure. `build_table` validates that each line has four fields. `main` writes the Markdown file.

Expected output. A path to the generated inventory. Interpretation. The table is a plan. It does not say that any artifact was found.

Error handling. A malformed line is skipped. In a real case, a malformed record should be reported rather than skipped silently. Limitations. The script does not rank by fragility. The learner adds that ranking manually.

Validation status: NOT_TESTED. The script was not executed in this writing environment.

## Expected Output

The learner should produce an inventory file, a scope record, and a hash record. Illustrative content follows. This is example text, not captured tool output.

```text
| id | source | question | in scope |
|---|---|---|---|
| S-SYN-001 | workstation disk | both | yes |
| S-SYN-006 | network capture | sent | yes |
| S-SYN-009 | cloud record | both | no |
```

The learner's inventory should also contain a priority column and a limitation column added by hand. The hash check should report OK. All outputs are planning records.

The learner should also write a short paragraph explaining the top three priorities. A table alone does not show reasoning. The paragraph should name both fragility and likelihood of answering. It should state one alternative explanation for a likely gap. This paragraph is the part of the inventory that a reviewer reads first, because it shows whether the ranking was deliberate.

## Technical Explanation

Identification precedes examination because it determines what is preserved. If a fragile source is not identified early, it may be lost before collection. Volatile evidence such as memory and live connections disappears at power off. Logs may rotate. Disk data persists longer but can be altered by use.

A source is not the same as an artifact. A source is a place where evidence might exist. An artifact is a specific record found there. Writing that a source may hold a record is a plan statement. Writing that the record exists would be a finding, and no examination has occurred.

Scope is a separate test. A source can be relevant and still out of scope. The learner records such sources rather than ignoring them. This supports transparency and prevents later claims that the examiner overlooked an obvious source.

The network sensor capture introduces a time-base question. Sensor time may differ from workstation time. Before the capture can be compared with local artifacts, the examiner must record the sensor timezone and synchronization status. This requirement belongs in the inventory because it affects whether correlation is possible at all.

## Evidence Interpretation

The lab does not examine evidence. The interpretation exercise concerns the inventory itself.

- Observation. Nine sources are listed; one is marked out of scope.
- Interpretation. Eight sources are candidates for examination.
- Assumption. The audit log contains file access events.

The third statement is unsupported. The scenario says logging was configured but not which event types were enabled. The inventory should record this as a question to verify at collection time.

## Alternative Explanations

For each source, the learner should consider why it might be empty. An audit log may be disabled or rotated. A spreadsheet history may be cleared by the application. A network capture may not cover the relevant segment. A DNS cache may have expired. A browser history may reflect a download from a different session. These alternatives are not findings. They are questions that guide examination.

The learner should also consider that a matching file name is weak. Many files share names. A stronger link requires a content hash or a unique identifier recorded by more than one source.

## Validation Procedure

1. Confirm the evidence file has nine lines.
2. Confirm the hash check reports OK.
3. Confirm every source has an identifier.
4. Confirm each source has a can-show and cannot-show statement.
5. Confirm S-SYN-009 is marked out of scope with a reason.
6. Confirm the inventory contains a priority order.
7. Ask a second reader to identify a missing source.

If a check fails, amend the work output and rerun the validation. Amendments are recorded with a date.

A further validation is to compare the inventory with the question. If a source has no plausible connection to either question, it should be removed or marked as background only. If a source that clearly matters is absent, the inventory is incomplete. This check is more valuable than counting lines, because it tests whether the identification step actually answered the question it was meant to answer.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The lab uses simulated descriptions. No real artifacts are examined. The learner does not practise acquisition, hashing of real images, or tool validation. Volatility ranking is simplified. Real cases add legal authority, encryption, lock state, and incomplete exports. Tool versions in the table are examples.


## Troubleshooting

If an evidence type is unclear, re-read the definition and state the observation before the interpretation. If the report lacks a limitation, add one rather than strengthening the conclusion.

## Cleanup Instructions

Delete the lab directory when finished.

```bash
rm -rf source-lab
```

Confirm removal. Do not run this command against any other directory. Cleanup applies only to this synthetic lab; real case records are retained under policy.

## Review Questions

1. What is the difference between a source and an artifact?
2. Why are volatile sources ranked early?
3. Why can a relevant source be out of scope?
4. What is the risk of assuming an audit log records file access?
5. Why is a matching file name a weak link?
6. What should be recorded when a source is empty?
7. How do fragility and likelihood of answering interact in ranking?
8. Why should a second reader review the inventory?

Use [[Types-of-Digital-Evidence]] and [[Evidence-Relevance]] to check your answers. A complete answer names both a rule and the reason for it.

When you have finished, compare your inventory with the one you would have written before reading this lab. Identify one source you would have missed. Write down why you missed it. That short reflection is often more useful than the inventory itself, because it reveals a blind spot that will recur in real cases.

Finish by writing one sentence for each in-scope source stating whether it would be captured before or after power off. This forces the volatility ranking to be explicit. A source that survives power loss may still be collected early if it is likely to answer the question, but the reason should be written down.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. September 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
