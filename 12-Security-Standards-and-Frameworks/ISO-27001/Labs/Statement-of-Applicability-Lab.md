---
title: Statement of Applicability Lab
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - lab
  - statement-of-applicability
  - controls
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Statement of Applicability Lab

> [!info]+ Key idea
>
> In this lab you build a Statement of Applicability from treatment decisions, check it for consistency, and defend one exclusion. The document becomes the auditor's map of what to test.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This lab teaches a method in original words. Topic identifiers are learning shorthand, not a verified official numbering. No copyrighted standard text is reproduced.

---

## Lab Title

Building and checking a synthetic Statement of Applicability

## Objective

By the end of this lab you can do the following.

1. Turn treatment decisions into applicable control topics.
2. Write justifications that link topics to risks.
3. Record exclusions with reasons and review triggers.
4. Mark implementation status honestly.
5. Use a Python checker to find inconsistent rows.

## Difficulty

Advanced. You need the risk work from [[32-Risk-Evaluation-and-Treatment]] and the SoA concepts from [[33-Statement-of-Applicability]].

## Estimated Duration

120 to 150 minutes. Reading takes about 20 minutes. Building the SoA takes about 55 minutes. Script work and review take about 50 minutes.

## Required Knowledge

Read these notes first.

- [[14-Annex-A-Overview]] for the themes.
- [[32-Risk-Evaluation-and-Treatment]] for how topics are selected.
- [[33-Statement-of-Applicability]] for fields and examples.
- [[39-Control-Tracker-and-Evidence-Register]] for the checker style.

You also need the fictional clinic scenarios from the Risk Assessment Lab.

## Prerequisites

- Python 3.9 or newer.
- A text editor.
- A writable folder such as `D:\labs\iso27001-soa\`.
- The six treatment decisions from the Risk Assessment Lab, or the sample data below.
- Synthetic data only.

The lab makes no network calls and does not modify external systems.

## Environment Setup

Create the working folder and files.

```powershell
New-Item -ItemType Directory -Force -Path "D:\labs\iso27001-soa" | Out-Null
Set-Location "D:\labs\iso27001-soa"
New-Item -ItemType File -Force -Path "soa.json" | Out-Null
New-Item -ItemType File -Force -Path "check_soa_lab.py" | Out-Null
python --version
```

Expected output shows the Python version. If Python is not recognized, install it and restart the terminal.

## Tools

| Tool | Role | Installation |
|---|---|---|
| Python 3.9+ | Runs the SoA checker | Install from the official Python site |
| Text editor | Writes JSON and notes | Any editor works |
| PowerShell | Runs commands | Built into Windows |

Standard library modules: `json`, `collections`, `pathlib`.

## Dataset or Sample Configuration

Use the fictional Northwind Clinic treatment decisions.

| Risk | Treatment | Topic |
|---|---|---|
| S-01 Stolen password | modify | A.9 Access control |
| S-02 Ransomware | modify | A.17 Continuity |
| S-03 Misaddressed email | modify | A.13 Communication security |
| S-04 Paper forms | retain | none |
| S-05 Cloud outage | share | A.15 Supplier relationships |
| S-06 Developer change | modify | A.14 Acquisition |

The clinic also decides the following.

- A.5 policies are applicable because they set direction for all controls.
- A.6 organization is applicable because roles own the treatments.
- A.8 asset management is applicable because patient data must be classified.
- A.10 cryptography is partially applicable because transport encryption is in place while key governance is planned.
- A.11 physical security is applicable because paper records exist.
- A.12 operations security is applicable because restore tests and logging are selected.
- A.16 incident management is applicable because a notification duty exists.
- A.18 compliance is applicable because health data law applies.
- A.7 human resource security is excluded because a separate certified HR process is claimed. This is intentionally weak and you must improve it in the exercise.
- Other themes may be excluded with reasons you write yourself.

## Step-by-Step Procedure

1. Copy your six treatment decisions into a working table.
2. For each treatment that modifies risk, mark the chosen topic as applicable.
3. For each applicable topic, write a justification that names the risk.
4. Decide implementation status honestly: implemented, planned, in progress, or not applicable.
5. Add an evidence reference only if evidence exists.
6. For each excluded topic, write a reason and a review trigger.
7. Fix the weak A.7 exclusion by giving a defensible reason or marking it applicable.
8. Assign an owner to every row.
9. Write the rows into `soa.json`.
10. Create and run the checker.
11. Fix all reported issues and rerun.
12. Write a paragraph defending one exclusion.
13. Complete the Verification checks.

## Commands and Code

Start with this JSON file. It contains deliberate problems.

```json
[
  {
    "topic_id": "A.5",
    "topic_name": "Information security policies",
    "applicable": "yes",
    "justification": "Sets direction for all selected controls",
    "risk_ids": ["S-01", "S-02"],
    "status": "implemented",
    "evidence": ["policy-register.csv"],
    "owner": "Security Manager"
  },
  {
    "topic_id": "A.9",
    "topic_name": "Access control",
    "applicable": "yes",
    "justification": "Stolen password risk selected multi-factor authentication",
    "risk_ids": ["S-01"],
    "status": "implemented",
    "evidence": [],
    "owner": "Data Lead"
  },
  {
    "topic_id": "A.10",
    "topic_name": "Cryptography",
    "applicable": "partial",
    "justification": "Transport encryption in place, key policy planned",
    "risk_ids": ["S-01"],
    "status": "planned",
    "evidence": ["certificate-inventory.csv"],
    "owner": "Platform Lead"
  },
  {
    "topic_id": "A.11",
    "topic_name": "Physical security",
    "applicable": "yes",
    "justification": "Paper records in scope",
    "risk_ids": ["S-04"],
    "status": "implemented",
    "evidence": ["visitor-log.pdf"],
    "owner": "Facilities Lead"
  },
  {
    "topic_id": "A.7",
    "topic_name": "Human resource security",
    "applicable": "no",
    "justification": "HR handles this",
    "risk_ids": [],
    "status": "implemented",
    "evidence": [],
    "owner": "HR Manager"
  },
  {
    "topic_id": "A.13",
    "topic_name": "Communication security",
    "applicable": "yes",
    "justification": "Misaddressed email risk selected transfer checklist",
    "risk_ids": ["S-03"],
    "status": "planned",
    "evidence": [],
    "owner": "Operations Lead"
  }
]
```

Create the checker as `check_soa_lab.py`.

```python
import json
from collections import Counter
from pathlib import Path

VALID_APPLICABILITY = {"yes", "no", "partial"}
VALID_STATUS = {"implemented", "planned", "in progress", "not applicable"}

data = json.loads(Path("soa.json").read_text(encoding="utf-8"))
problems = []
seen = set()

for row in data:
    topic = row.get("topic_id", "?")
    if topic in seen:
        problems.append(f"{topic}: duplicate topic")
    seen.add(topic)

    applicability = (row.get("applicable") or "").strip().lower()
    status = (row.get("status") or "").strip().lower()
    if applicability not in VALID_APPLICABILITY:
        problems.append(f"{topic}: unknown applicability")
    if status not in VALID_STATUS:
        problems.append(f"{topic}: unknown status")
    if not (row.get("justification") or "").strip():
        problems.append(f"{topic}: no justification")
    if not (row.get("owner") or "").strip():
        problems.append(f"{topic}: no owner")

    if applicability in {"yes", "partial"} and not row.get("risk_ids"):
        problems.append(f"{topic}: applicable but no risk link")
    if status == "implemented" and not row.get("evidence"):
        problems.append(f"{topic}: implemented but no evidence")
    if applicability == "no" and status != "not applicable":
        problems.append(f"{topic}: excluded topic has active status")
    if applicability == "no" and len((row.get("justification") or "").strip()) < 30:
        problems.append(f"{topic}: exclusion reason too short")

counts = Counter((r.get("status") or "?").strip() for r in data)
for problem in problems:
    print(problem)
print(f"{len(data)} topics, {len(problems)} issues")
print("status: " + ", ".join(f"{k}={v}" for k, v in sorted(counts.items())))
```

Run it.

```powershell
python check_soa_lab.py
```

Explanation of the code: the script enforces controlled values, requires justification and owner, requires a risk link for applicable and partial rows, requires evidence for implemented rows, and requires excluded rows to have not-applicable status. It also applies a local rule that exclusion reasons must be at least thirty characters. These are lab rules, not ISO requirements.

Expected issues with the sample data: A.9 has no evidence, A.7 has an active status, a short exclusion reason, and no risk link is required for exclusions so that check passes. After you fix the rows, the output should be clean.

Expected output format: one problem per line, a count line, then a status count line.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys produce empty values and reported problems.

Security considerations: a SoA reveals which controls are absent. Use fictional data and restrict real documents.

Limitations: the checker cannot judge whether a justification is sound. The short-reason rule is a crude proxy for quality.

## Expected Results

You should observe the following.

- A SoA with at least six rows.
- Every applicable row linked to a risk identifier.
- Every exclusion with a reason and not-applicable status.
- A checker run with reported issues, followed by a clean run.
- A paragraph defending one exclusion with a review trigger.

## Technical Explanation

The Statement of Applicability is the bridge between risk treatment and audit evidence. It shows which topics the organization selected and why. Auditors use it as a test plan.

Justifications must name risks. A justification such as "good practice" does not show that selection followed assessment. A justification such as "stolen password risk selected multi-factor authentication" is traceable.

Exclusions are decisions. They need reasons because a reader cannot otherwise tell whether the topic was considered. A weak reason, such as "HR handles this", assumes another process covers the risk without evidence. A better approach is either to mark the topic applicable with a link to the HR process evidence, or to record the exclusion with a named process, a reference, and a review trigger.

Status must be honest. Planned is not implemented. Partial applicability is useful when only part of a topic applies. Claiming implemented status without evidence is a common audit finding.

The checker enforces structure. It cannot replace judgment about whether a reason is credible. That is why the lab asks you to defend one exclusion in writing.

> [!note]+ Topic identifiers
>
> The labels A.5 through A.18 are used here for study only. This lab does not verify official numbering or edition. A real SoA must use the structure of the document the organization has adopted.

## Verification

Complete all of the following checks.

1. Run `python check_soa_lab.py` and confirm a clean output.
2. Confirm each applicable topic names at least one risk.
3. Confirm each exclusion has a reason of at least one sentence and a review trigger.
4. Confirm no implemented topic lacks an evidence reference.
5. Confirm A.7 is handled defensibly, either as applicable with evidence or excluded with a strong reason.
6. Confirm every row has an owner.
7. Explain aloud how an auditor would use your SoA to select samples.
8. Confirm no real data appears in the file.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `JSONDecodeError` | Syntax error in JSON | Check near the reported line |
| Excluded topic has active status | Status left as implemented | Set status to not applicable |
| Exclusion reason too short | Reason under thirty characters | Write a full sentence with a trigger |
| Implemented but no evidence | Empty evidence list | Add a reference or change status to planned |
| Applicable but no risk link | Missing risk identifiers | Add the scenario identifier |
| Duplicate topic reported | Same topic entered twice | Merge the rows |

## Security Considerations

- Use fictional clinic data only.
- Do not include real control gaps or evidence paths in a learning file.
- A real SoA is sensitive because it lists exclusions. Restrict access.
- The script reads local files only.
- Keep the SoA under document control when used for real work.

## Cleanup

Keep the files for your learning record. To reset the lab, remove only the files you created.

```powershell
Remove-Item -Path "D:\labs\iso27001-soa\soa.json" -ErrorAction SilentlyContinue
Remove-Item -Path "D:\labs\iso27001-soa\check_soa_lab.py" -ErrorAction SilentlyContinue
```

### Extended Practice

Add four more topics to your SoA. Include one with partial applicability and one exclusion with a strong reason. Give every new row an owner and an evidence reference where status is implemented.

Then write a short change note for one row. State what changed, why, and who approved. This mirrors real document control.

### Optional risk coverage check

A useful check asks whether every treatment decision appears in the SoA. Add the following block to the checker and create a matching `treatments.json` file with your six decisions.

```python
treatments = json.loads(Path("treatments.json").read_text(encoding="utf-8"))
linked = set()
for row in data:
    for rid in row.get("risk_ids", []):
        linked.add(rid)
for item in treatments:
    if item.get("treatment") == "modify" and item.get("risk_id") not in linked:
        print(f"{item.get('risk_id')}: modification not reflected in SoA")
```

Explanation: the block compares modification decisions with SoA risk links. Expected output is one line per unlinked modification and no output when coverage is complete. Error handling: a missing treatments file raises `FileNotFoundError`. Security considerations: treatment data is sensitive; restrict it. Limitations: the check does not judge whether the chosen topic is appropriate. Code validation: `NOT_TESTED`. Testing method: remove a risk link from one row and confirm the line appears.

### Boundary case exercise

A topic can be difficult to classify. Take the communication security topic and imagine that the clinic starts sending appointment reminders through a third-party messaging service. Write the SoA change that would follow. State the new risk, the justification, the status, and the evidence you would expect.

Now imagine the service is withdrawn six months later. Write the reverse change. Note that an exclusion after a period of applicability needs a reason too. The SoA is a living record, not a one-time decision.

### Auditor walkthrough

Pretend an auditor asks you to prove one applicable topic. Choose A.9. Show the risk, the SoA row, the control, and two evidence samples from different quarters. Write each step as one line with an identifier.

Then pretend the auditor asks why A.14 is excluded. Answer with a reason and a review trigger. A clear answer shows the decision was considered. A vague answer becomes a finding.

### Approval record practice

Write a short approval block for your SoA. Include the approver, the date, the version, and the list of risks considered. A reviewer should be able to tell that the SoA was approved after the risk assessment, not before it.

Note one change that would require a new version. A new service or a closed finding are good examples. Record the version rule in the document so future editors follow it.

### Reflection on honesty in status

Write two sentences about why planned status should not be reported as implemented. A plan shows intent. An implemented control shows operation. Claiming implementation early removes the signal that work remains.

Name one consequence of an inaccurate status. An auditor may sample a control that does not exist and raise a finding. Management may believe a risk is treated when it is not.

### Discussion prompts

Discuss why an exclusion needs a review trigger. A topic excluded today may apply after a change. Without a trigger, nobody reconsiders it.

Discuss why implemented status needs evidence. Status is a claim. Evidence supports the claim. An auditor samples the evidence, not the status.

## Review Questions

1. What does the SoA record for each topic?
2. Why must a justification name a risk?
3. What is the difference between planned and implemented status?
4. Why does an exclusion need a reason?
5. What was wrong with the original A.7 exclusion?
6. Why does the checker avoid judging reason quality beyond length?
7. How would an auditor use the SoA?
8. Why are topic identifiers treated as unverified here?

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify control guidance manually. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
