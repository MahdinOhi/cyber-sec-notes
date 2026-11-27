---
title: Risk Register Lab
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - lab
  - risk-register
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Risk Register Lab

> [!info]+ Key idea
>
> In this lab you build a small risk register, run a validator, and fix the data issues it finds. You learn that a register is a working tool, not a document produced once a year.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This lab teaches a local method in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified. No scoring formula is presented as a requirement.

---

## Lab Title

Building and validating a synthetic ISMS risk register with Python

## Objective

By the end of this lab you can do the following.

1. Write risk scenarios that link asset, threat, vulnerability, and property.
2. Record qualitative impact and likelihood without inventing a mandated formula.
3. Use a Python script to validate a register and summarize declared values.
4. Fix data issues reported by the validator.
5. Explain why risk acceptance belongs to an authorized owner.

## Difficulty

Intermediate. You need basic Python familiarity and the concepts from [[31-Risk-Identification-and-Analysis]].

## Estimated Duration

120 to 150 minutes. Background reading takes about 20 minutes. Writing scenarios takes about 50 minutes. Script work and verification take about 45 minutes.

## Required Knowledge

Read these notes first.

- [[04-CIA-and-Security-Properties]] for the properties.
- [[09-Clause-6-Planning]] for the risk requirement.
- [[31-Risk-Identification-and-Analysis]] for identification.
- [[32-Risk-Evaluation-and-Treatment]] for decisions.
- [[38-Risk-Register-Script]] for the reference tool.

You also need to know how to create a JSON file and run a Python script from a terminal.

## Prerequisites

- Python 3.9 or newer.
- A text editor.
- A writable folder such as `D:\labs\iso27001-risk-register\`.
- Synthetic data only.
- Authorization to run local scripts.

The lab makes no network calls. It does not contact any standard body or external service.

## Environment Setup

Create the working folder and files with PowerShell.

```powershell
New-Item -ItemType Directory -Force -Path "D:\labs\iso27001-risk-register" | Out-Null
Set-Location "D:\labs\iso27001-risk-register"
New-Item -ItemType File -Force -Path "risk_register.json" | Out-Null
New-Item -ItemType File -Force -Path "risk_register_lab.py" | Out-Null
python --version
```

Expected output includes the Python version, such as `Python 3.11.9`. If the command is not recognized, install Python and restart the terminal.

## Tools

| Tool | Role | Installation |
|---|---|---|
| Python 3.9+ | Validates and summarizes the register | Install from the official Python site |
| Text editor | Writes JSON and Python | Any editor works |
| PowerShell | Runs commands | Built into Windows |

Standard library modules used: `json`, `collections`, `datetime`, `pathlib`. No package installation is needed.

## Dataset or Sample Configuration

Use the fictional Northwind Clinic from the scope lab. The in-scope assets are the appointment database, the two offices, and the cloud hosting service. The properties that matter are confidentiality and availability.

Write at least six risk scenarios. Use the following sentence form.

Because of weakness X, threat Y could harm property Z of asset A, causing impact I.

Suggested scenarios are listed below. You may change the wording.

| Risk | Asset | Threat | Vulnerability | Property |
|---|---|---|---|---|
| Stolen password | Appointment database | Credential theft | No multi-factor authentication | Confidentiality |
| Ransomware | Appointment database | Encryption by attacker | Restore never tested | Availability |
| Wrong recipient | Patient contact list | Misaddressed email | No transfer checklist | Confidentiality |
| Paper exposure | Paper forms | Visitor reading | No clear desk rule | Confidentiality |
| Cloud outage | Appointment system | Provider outage | No alternate path | Availability |
| Unapproved change | Appointment system | Developer change | No peer review | Integrity |

Use qualitative levels only. Impact values are `minor`, `serious`, and `severe`. Likelihood values are `rare`, `possible`, and `likely`. Treatment values are `modify`, `avoid`, `share`, `retain`, or blank.

## Step-by-Step Procedure

1. Create the scenario list using the sentence form above.
2. Decide an impact level for each scenario and write one reason in a note.
3. Decide a likelihood level and write one reason based on evidence or assumption.
4. Assign an owner who has authority to decide treatment.
5. Choose a treatment option for each scenario.
6. Set a due date for treatment work.
7. Set a status from `planned`, `in progress`, `implemented`, `verified`, or `accepted`.
8. Add evidence identifiers for implemented or verified work.
9. Set a review date within the last year.
10. Write the records into `risk_register.json`.
11. Create the validator script.
12. Run the script and record the issues it reports.
13. Fix the issues and rerun until the output is clean.
14. Complete the Verification checks.

Keep a short separate note explaining why you chose impact and likelihood for two scenarios. That note is part of the learning evidence.

## Commands and Code

Start with this JSON content. It intentionally contains problems for you to fix.

```json
[
  {
    "risk_id": "R-001",
    "asset_id": "A-001",
    "property": "confidentiality",
    "threat": "Stolen staff password",
    "vulnerability": "No multi-factor authentication",
    "impact": "serious",
    "likelihood": "possible",
    "owner": "Data Lead",
    "treatment": "modify",
    "due": "2026-12-15",
    "status": "implemented",
    "evidence": ["mfa-export.txt"],
    "reviewed": "2026-10-15"
  },
  {
    "risk_id": "R-002",
    "asset_id": "A-001",
    "property": "availability",
    "threat": "Ransomware encryption",
    "vulnerability": "Restore never tested",
    "impact": "severe",
    "likelihood": "possible",
    "owner": "Operations Lead",
    "treatment": "modify",
    "due": "2026-10-30",
    "status": "planned",
    "evidence": [],
    "reviewed": "2026-09-01"
  },
  {
    "risk_id": "R-003",
    "asset_id": "A-002",
    "property": "confidentiality",
    "threat": "Misaddressed email",
    "vulnerability": "No transfer checklist",
    "impact": "high",
    "likelihood": "possible",
    "owner": "",
    "treatment": "modify",
    "due": "2026-11-30",
    "status": "implemented",
    "evidence": [],
    "reviewed": "2026-10-01"
  }
]
```

Create the validator as `risk_register_lab.py`.

```python
import json
from collections import Counter
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
PROPERTIES = {"confidentiality", "integrity", "availability"}
IMPACTS = {"minor", "serious", "severe"}
LIKELIHOODS = {"rare", "possible", "likely"}
TREATMENTS = {"modify", "avoid", "share", "retain", ""}
STATUSES = {"planned", "in progress", "implemented", "verified", "accepted"}
ACTIVE = {"planned", "in progress", "implemented"}


def parse_date(value, label, rid, issues):
    try:
        return date.fromisoformat(value)
    except (TypeError, ValueError):
        issues.append((rid, "bad " + label))
        return None


def validate(records):
    issues = []
    seen = set()
    for record in records:
        rid = record.get("risk_id", "?")
        if rid in seen:
            issues.append((rid, "duplicate identifier"))
        seen.add(rid)
        for field in ("asset_id", "threat", "vulnerability", "owner"):
            if not (record.get(field) or "").strip():
                issues.append((rid, "missing " + field))
        if (record.get("impact") or "").strip() not in IMPACTS:
            issues.append((rid, "unknown impact"))
        if (record.get("likelihood") or "").strip() not in LIKELIHOODS:
            issues.append((rid, "unknown likelihood"))
        if (record.get("property") or "").strip() not in PROPERTIES:
            issues.append((rid, "unknown property"))
        if (record.get("treatment") or "").strip() not in TREATMENTS:
            issues.append((rid, "unknown treatment"))
        status = (record.get("status") or "").strip()
        if status not in STATUSES:
            issues.append((rid, "unknown status"))
        due = parse_date(record.get("due"), "due date", rid, issues)
        if due is not None and status in ACTIVE and due < TODAY:
            issues.append((rid, "treatment overdue"))
        if status in {"implemented", "verified"} and not record.get("evidence"):
            issues.append((rid, "no evidence reference"))
        reviewed = parse_date(record.get("reviewed"), "review date", rid, issues)
        if reviewed is not None and (TODAY - reviewed).days > 365:
            issues.append((rid, "review older than one year"))
    return issues


def main():
    records = json.loads(Path("risk_register.json").read_text(encoding="utf-8"))
    issues = validate(records)
    for rid, reason in issues:
        print(f"{rid}: {reason}")
    print(f"{len(records)} risks, {len(issues)} issues")
    for name in ("impact", "likelihood", "property", "owner", "treatment", "status"):
        counts = Counter(r.get(name, "?") for r in records)
        print(name + ": " + ", ".join(f"{k}={v}" for k, v in sorted(counts.items())))


if __name__ == "__main__":
    main()
```

Run it.

```powershell
python risk_register_lab.py
```

Explanation of the code: `parse_date` converts an ISO date and adds an issue on failure. `validate` checks identifiers, required fields, controlled values, overdue active treatments, evidence for implemented work, and review age. The script deliberately does not compute a score. The listed controlled values and the one-year threshold are local choices for this lab.

Expected issues with the sample data: R-002 is overdue, R-003 has an unknown impact value, a missing owner, and no evidence. After you extend the register to six risks, fix all reported issues.

Expected output format: one `risk_id: reason` line per issue, a count line, then six summary lines.

Error handling: malformed JSON raises `json.JSONDecodeError`. A missing file raises `FileNotFoundError`. Bad dates are reported rather than crashing the run.

Security considerations: risk registers reveal weaknesses. Keep the lab file fictional and restrict real registers.

Limitations: the script checks structure and dates only. It cannot judge whether impact is realistic or whether treatment reduces risk.

## Expected Results

You should observe the following.

- Six or more risk scenarios written in the sentence form.
- A qualitative impact and likelihood for each, with reasons for two of them.
- A validator run with reported issues, followed by a clean run.
- Summary lines showing the distribution of impact, likelihood, property, owner, treatment, and status.
- A short note explaining two level choices.

The numbers in your summary are not a score. They are a count of declared values.

## Technical Explanation

A risk register is a structured set of decisions. Each row connects an asset to a threat and a vulnerability, states what property is harmed, and records a treatment decision. The structure is what makes the register useful in audit and review.

Qualitative levels work because they force a written explanation. A number can hide weak reasoning. When you write `serious` and give a reason, another person can challenge the reason. That is how criteria stay consistent.

The validator catches common data failures. An unknown impact value means the team used a different scale. A missing owner means nobody can be asked about the risk. An implemented treatment with no evidence cannot be verified. An overdue treatment needs escalation.

Risk acceptance is deliberately not automated. An authorized owner decides whether residual risk is tolerable. The script has no function for that decision. This mirrors the separation between analysis and authority.

> [!important]+ No mandated score
>
> If you want to add a numeric method, document it as a local rule and keep the criteria in a controlled file. Do not describe the result as an ISO requirement.

## Verification

Complete all of the following checks.

1. Run the validator and confirm a clean output.
2. Confirm each scenario names an asset, threat, vulnerability, and property.
3. Confirm each impact and likelihood has a written reason for at least two scenarios.
4. Confirm every risk has an owner.
5. Confirm every implemented or verified risk has an evidence reference.
6. Confirm no due date is before `2026-11-27` for active treatments.
7. Confirm no risk uses a real organization name or real personal data.
8. Explain aloud who may accept residual risk and why the script does not do it.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `JSONDecodeError` | Missing comma or quote | Check the file near the reported line |
| `FileNotFoundError` | Wrong working folder | Run `Get-ChildItem` and check the path |
| Unknown impact reported | Value outside the list | Use `minor`, `serious`, or `severe` |
| Treatment overdue reported | Past due date with active status | Set a future date or update status with evidence |
| No evidence reported | Implemented treatment has empty list | Add an evidence identifier |
| Output looks odd | Summary counts use raw values | Check spelling and capitalization |

## Security Considerations

- Use fictional clinic data only.
- Do not include real credentials, hostnames, or personal records.
- A real risk register is sensitive. Restrict access and retention.
- The script reads local files and makes no network calls.
- Do not copy the fictional register into a production system.

## Cleanup

Keep the files for your learning record. To reset the lab, remove only the files you created.

```powershell
Remove-Item -Path "D:\labs\iso27001-risk-register\risk_register.json" -ErrorAction SilentlyContinue
Remove-Item -Path "D:\labs\iso27001-risk-register\risk_register_lab.py" -ErrorAction SilentlyContinue
```

### Extended Practice

Repeat the assessment with a different property. Take scenario S-06 and change the harmed property from integrity to availability. Write a new one-sentence reason. Notice how the impact description changes even though the threat is the same.

Then add a seventh scenario of your own. Use a supplier failure or an organizational weakness. This tests whether your register can hold non-technical risks.

### Optional owner workload check

A register can reveal whether one person is overloaded with risk ownership. Add the following block to the validator and rerun.

```python
from collections import Counter

owners = Counter((r.get("owner") or "?").strip() for r in records)
for owner, count in owners.most_common():
    if count > 3:
        print(f"{owner}: owns {count} risks")
```

Explanation: the block counts risks per owner and reports owners with more than three. The threshold is a local exercise rule. Expected output is one line per overloaded owner. Error handling: blank owners are counted under a question mark. Security considerations: owner data is internal; restrict output. Limitations: a count does not measure workload complexity. Code validation: `NOT_TESTED`. Testing method: assign four risks to one owner and confirm the line appears.

### Register review simulation

Imagine you are the risk owner attending a quarterly review. Prepare three questions you would ask about the register. Useful questions include which treatments are overdue, which risks changed since last quarter, and which new systems are missing.

Now answer each question using your validator output. If a question cannot be answered from the register, add a field or a note. This is how a register evolves to support real decisions.

### Handling uncertainty

Some scenarios have weak evidence. Write one sentence that states the uncertainty clearly. For example, say that the likelihood estimate assumes no prior incident because no incident records were available. A stated uncertainty is more useful than a precise-looking guess.

A register should also record who made the estimate. A named assessor can be asked to explain it later. An anonymous level cannot.

### Review output practice

Write a one-page management summary from your validator output. Group items into three sections: data issues, overdue treatments, and summary counts. Keep the summary factual. Do not recommend treatment changes in this summary; that belongs to the risk owner.

Add one sentence naming the decision you want from management. A summary without a requested decision often produces no action.

### Discussion prompts

Discuss why a risk register should include reasons. A level without a reason cannot be reviewed. A reason allows a second person to challenge the judgment.

Discuss the difference between a treatment plan and a treatment result. A plan states intent. A result shows operation. Auditors test the result.

## Review Questions

1. What four elements make up a risk scenario in this lab?
2. Why are impact and likelihood described in words?
3. What does the validator check, and what does it not check?
4. Why must an implemented treatment have evidence?
5. Who accepts residual risk?
6. Why is a scoring formula not treated as a requirement?
7. What would an overdue treatment indicate at management review?
8. How would you detect duplicate risk identifiers?

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify risk guidance manually. Accessed 2026-11-27.
- [NIST Risk Management Framework information](https://csrc.nist.gov/projects/risk-management) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
