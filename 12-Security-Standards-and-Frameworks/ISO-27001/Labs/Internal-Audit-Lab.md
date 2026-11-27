---
title: Internal Audit Lab
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - lab
  - internal-audit
  - evidence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - ISO/IEC 27007 audit guidance public summaries
---

# Internal Audit Lab

> [!info]+ Key idea
>
> In this lab you plan a small internal audit, sample synthetic evidence, record findings against criteria, and check your audit package with Python. You practice independence and evidence-based reporting.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This lab teaches a method in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified.

---

## Lab Title

Planning and executing a miniature internal audit with evidence sampling

## Objective

By the end of this lab you can do the following.

1. Define an audit scope, criteria, and sampling plan.
2. Select a competent and independent auditor.
3. Sample records and record observations with evidence references.
4. Raise a nonconformity against a stated criterion.
5. Prepare management review decisions and verify closure.

## Difficulty

Advanced. You need [[12-Clause-9-Performance-Evaluation]] and [[36-Internal-Audit-and-Management-Review]].

## Estimated Duration

180 to 210 minutes. Planning takes about 40 minutes. Sampling and fieldwork take about 70 minutes. Reporting and script work take about 60 minutes.

## Required Knowledge

Read these notes first.

- [[12-Clause-9-Performance-Evaluation]] for monitoring, audit, and review.
- [[35-Evidence-Collection-for-ISMS]] for evidence and an audit checklist.
- [[36-Internal-Audit-and-Management-Review]] for the combined practice.
- [[13-Clause-10-Improvement]] for corrective action.

You also need the synthetic SoA from the Statement of Applicability Lab.

## Prerequisites

- Python 3.9 or newer.
- A text editor.
- A writable folder such as `D:\labs\iso27001-internal-audit\`.
- Synthetic evidence records supplied in this lab.
- A willingness to separate observation from interpretation.

No network access is needed. The lab uses local files only.

## Environment Setup

Create the working folder and files.

```powershell
New-Item -ItemType Directory -Force -Path "D:\labs\iso27001-internal-audit" | Out-Null
Set-Location "D:\labs\iso27001-internal-audit"
New-Item -ItemType File -Force -Path "audit_package.json" | Out-Null
New-Item -ItemType File -Force -Path "check_audit_package_lab.py" | Out-Null
python --version
```

Expected output shows the Python version. If Python is not recognized, install it and restart the terminal.

## Tools

| Tool | Role | Installation |
|---|---|---|
| Python 3.9+ | Runs the readiness checker | Install from the official Python site |
| Text editor | Writes JSON and reports | Any editor works |
| PowerShell | Runs commands | Built into Windows |

Standard library only: `json`, `pathlib`.

## Dataset or Sample Configuration

The fictional audit has the following configuration.

- Audit scope: the access review control and the restore test control at Northwind Clinic.
- Criteria: internal procedure ACC-04 for access reviews and internal procedure BC-02 for restore tests.
- Auditor: a quality manager from a different department. This gives independence.
- Sampling rule: pick three access review records from different quarters and two restore tests.

Synthetic evidence records are listed below. You will copy them into your working notes and use them to write findings.

| Record | Quarter | Reviewer named? | Scope named? | Decision recorded? | Result |
|---|---|---|---|---|---|
| ACC-101 | Q1 2026 | yes | yes | yes | pass |
| ACC-102 | Q2 2026 | yes | yes | yes | pass |
| ACC-214 | Q3 2026 | no | yes | yes | gap |
| BC-201 | Q2 2026 | yes | yes | pass | pass |
| BC-202 | Q3 2026 | yes | yes | fail | gap |

Procedure ACC-04 states that each quarterly review must name the reviewer, state the scope, and record a decision. Procedure BC-02 states that a failed restore test must have a corrective action with an owner.

## Step-by-Step Procedure

1. Write an audit plan with scope, criteria, auditor, sampling rule, and dates.
2. Confirm the auditor is independent of the two controls.
3. Apply the sampling rule to the five records above.
4. For each sample, compare the observed fields with the criterion.
5. Write observations that state only what you saw.
6. Decide which observations are nonconformities.
7. For each nonconformity, state the criterion, the evidence, and the gap.
8. Write a short audit report with scope, method, findings, and conclusion.
9. Prepare three management review decisions with owners and due dates.
10. Describe how you would verify closure.
11. Write the package into `audit_package.json`.
12. Create and run the checker.
13. Fix issues and rerun until clean.
14. Complete the Verification checks.

> [!warning]+ Separate fact from interpretation
>
> Write "ACC-214 has no reviewer name" as an observation. Do not write "the team does not care about access control". The second statement is not evidence.

## Commands and Code

Use this JSON package. It contains a deliberate gap for you to fix.

```json
{
  "audit_id": "IA-2026-LAB",
  "scope": "Access review and restore test controls at Northwind Clinic",
  "criteria": ["Procedure ACC-04", "Procedure BC-02"],
  "auditor": "Quality Manager, independent of both control owners",
  "findings": [
    {
      "id": "F-001",
      "criterion": "ACC-04 reviewer field",
      "evidence": "ACC-214 has no reviewer name",
      "owner": "IT Operations Lead"
    },
    {
      "id": "F-002",
      "criterion": "BC-02 corrective action",
      "evidence": "BC-202 failed with no corrective action owner",
      "owner": ""
    }
  ],
  "report_date": "2026-11-10",
  "management_review_date": "2026-11-24",
  "review_decisions": [
    {
      "decision": "Add a required reviewer field to the access review ticket",
      "owner": "IT Operations Lead",
      "due": "2026-12-15"
    },
    {
      "decision": "Assign a deputy for the restore test owner",
      "owner": "Operations Lead"
    }
  ]
}
```

Create the checker as `check_audit_package_lab.py`.

```python
import json
from pathlib import Path

data = json.loads(Path("audit_package.json").read_text(encoding="utf-8"))
problems = []

for field in ("audit_id", "scope", "auditor", "report_date", "management_review_date"):
    if not (data.get(field) or "").strip():
        problems.append("missing " + field)

if not data.get("criteria"):
    problems.append("no audit criteria")

for finding in data.get("findings", []):
    fid = finding.get("id", "?")
    for key in ("criterion", "evidence", "owner"):
        if not (finding.get(key) or "").strip():
            problems.append(f"{fid}: missing {key}")

if not data.get("findings"):
    problems.append("no findings recorded, confirm this is correct")

for index, decision in enumerate(data.get("review_decisions", []), start=1):
    label = f"decision {index}"
    if not (decision.get("owner") or "").strip():
        problems.append(label + ": no owner")
    if not (decision.get("due") or "").strip():
        problems.append(label + ": no due date")

if not data.get("review_decisions"):
    problems.append("management review recorded no decisions")

if problems:
    print("\n".join(problems))
else:
    print("audit package passes basic checks")
print(f"{len(data.get('findings', []))} findings, "
      f"{len(data.get('review_decisions', []))} decisions")
```

Run it.

```powershell
python check_audit_package_lab.py
```

Explanation of the code: the script checks required package fields, audit criteria, findings with criterion, evidence and owner, and management decisions with owner and due date. These are local readiness rules, not ISO requirements.

Expected issues with the sample data: F-002 has no owner and decision two has no due date. After you fix them, the output should be clean.

Expected output format: one problem per line, a clean success line when fixed, then a findings and decisions count line.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys produce empty values and reported problems.

Security considerations: audit packages reveal weaknesses. Use fictional data and restrict real reports.

Limitations: the checker validates presence, not the quality of evidence or the independence claim. You must judge those yourself.

## Expected Results

You should observe the following.

- An audit plan with scope, criteria, auditor, and sampling rule.
- Five sampled records evaluated against two procedures.
- At least two findings with criterion, evidence, and owner.
- Management decisions with owners and due dates.
- A checker run with reported issues, then a clean run.
- A short description of how closure would be verified.

## Technical Explanation

Internal audit is structured evidence work. The plan states what is examined and against which criteria. Without criteria, an observation cannot become a finding.

Sampling is deliberate. Records from different quarters show whether a control operates across time. A single sample can be an exception rather than a pattern. Auditors choose samples that can be repeated by another person.

Independence protects the result. An auditor who operates the control may overlook gaps. In this lab, the quality manager is outside both control areas.

Findings are evidence-based. The criterion states the rule. The evidence states what was observed. The gap states the difference. This structure makes the finding reviewable and hard to dispute.

Management review converts findings into decisions. A decision needs an owner and a date. Without them, nothing changes. Clause 10 then asks for cause analysis and verification of effectiveness. Verification uses the same kind of evidence that revealed the finding. For ACC-214, check later tickets for a reviewer name. For BC-202, check that a corrective action exists and a later restore passes.

The audit lifecycle forms a loop. Results shape the next audit plan. A repeated finding should lead to deeper analysis rather than another correction.

## Verification

Complete all of the following checks.

1. Run `python check_audit_package_lab.py` and confirm a clean output.
2. Confirm the audit plan names both criteria.
3. Confirm the auditor is independent of both controls.
4. Confirm each finding states a criterion, evidence, and gap.
5. Confirm management decisions have owners and due dates.
6. Confirm your closure verification uses new evidence, not a statement.
7. Confirm no observation contains a personal judgment.
8. Confirm all data is fictional.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `JSONDecodeError` | Syntax error in JSON | Check near the reported line |
| Missing field reported | Key absent or empty | Add the field with a value |
| Finding missing owner | Owner field empty | Assign a named role |
| Decision missing due date | Due field absent | Add an ISO date |
| No findings reported | Empty findings list | Add the two sample findings |
| Findings look subjective | Interpretation mixed with observation | Rewrite as observed facts |

## Security Considerations

- Use fictional evidence records only.
- Do not include real audit findings in a learning file.
- Real audit reports are sensitive and must be restricted.
- The script reads local files and makes no network calls.
- Keep audit records under retention rules when used for real work.

## Cleanup

Keep the files for your learning record. To reset the lab, remove only the files you created.

```powershell
Remove-Item -Path "D:\labs\iso27001-internal-audit\audit_package.json" -ErrorAction SilentlyContinue
Remove-Item -Path "D:\labs\iso27001-internal-audit\check_audit_package_lab.py" -ErrorAction SilentlyContinue
```

### Extended Practice

Write a third finding for the restore test sample. BC-202 failed the restore and had no corrective action owner. State the criterion, the evidence, and the gap in three separate sentences. Then add a management decision with an owner and a due date.

Repeat the closure exercise in writing. Describe exactly what evidence you would request in three months to verify the action. Use a date and a performer in your answer.

### Optional finding quality check

A finding should contain a criterion, evidence, and a gap. Add the following block to the checker to confirm your new finding has all three.

```python
for finding in data.get("findings", []):
    fid = finding.get("id", "?")
    if len(finding.get("criterion", "").split()) < 3:
        print(f"{fid}: criterion too short")
    if len(finding.get("evidence", "").split()) < 4:
        print(f"{fid}: evidence too short")
```

Explanation: the block checks that criterion and evidence contain several words. Expected output is one line per weak finding. Error handling: missing keys produce empty strings. Security considerations: findings are sensitive; restrict output. Limitations: word count is a weak proxy for quality. Code validation: `NOT_TESTED`. Testing method: shorten one finding and confirm the line appears.

### Audit report writing practice

Write a short audit report of one page. Use five headings: scope, criteria, method, findings, and conclusion. Keep the method section to three sentences. List the samples and the dates they covered.

In the findings section, use the three-part structure for each item. State the criterion, then the evidence, then the gap. Avoid recommendations in this section. Put recommendations in the conclusion or in the management review decisions.

### Closure planning exercise

For each finding, write a corrective action rather than only a correction. For F-001, a correction is to add a reviewer name to the old ticket. A corrective action is to make the field mandatory in the template and train the team. Write the verification you would use after three months.

Then write one sentence explaining why the distinction matters. A correction restores one record. A corrective action changes the process so the gap does not recur.

### Independence reflection

Write two sentences explaining why the quality manager is a suitable auditor in this lab. Then write one sentence describing what would make them unsuitable. If the quality manager also designed the access review procedure, independence would be weakened. Record that limitation if it ever applies in real work.

### Plan approval practice

Write a short approval line for your audit plan. Include the approver, the date, the scope, and the criteria. A plan approved after fieldwork is not a plan; it is a record written to look tidy.

Add one sentence explaining why the criteria were chosen. Criteria should reflect the internal procedures and the requirements the organization adopted. A criterion invented after finding a gap is not fair to the process owner.

### Reflection on finding closure

Write two sentences explaining why a finding is not closed when the action is assigned. Assignment starts work. Closure requires implementation and verification. A register full of assigned but unverified actions overstates progress.

Name one piece of evidence that would close F-002. A corrective action record with an owner and a later successful restore test is a good answer. A statement that the team will do better is not.

Store the audit plan, the sample list, the findings, and the report together. An auditor who returns for a follow-up should be able to find the original sample without asking. Good records reduce repeat work.

Write the date of the audit on every report. A report without a date cannot be placed in a cycle. The date also shows whether the audit happened before management review. Record the date of the closing meeting as well. That date tells a reader when findings were agreed with the process owners. Keep both dates in the report header so a reviewer can see the sequence at a glance. Add the auditor name there too, with the reporting line.

### Discussion prompts

Discuss why an auditor records observations before conclusions. Observations can be checked. Conclusions are judgments. Keeping them separate makes the report defensible.

Discuss why verification uses new evidence. A statement that an action was completed is not the same as proof that the control now operates. The next sample supplies the proof.

## Review Questions

1. Why must an audit state criteria before fieldwork?
2. What makes an auditor independent?
3. Why sample records across different quarters?
4. What three parts make up a well-stated finding?
5. What is the difference between a correction and a corrective action?
6. Why do management decisions need owners and dates?
7. How would you verify closure of F-001?
8. How does audit output shape the next plan?

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify audit guidance manually. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
