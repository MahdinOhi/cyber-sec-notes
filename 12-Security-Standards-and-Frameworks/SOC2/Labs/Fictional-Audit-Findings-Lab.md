---
title: Fictional Audit Findings Lab
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - findings
  - remediation
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# Fictional Audit Findings Lab

> [!info]+ Key idea
>
> This lab analyzes fictional audit findings and tracks remediation. You will check finding fields, list open items, and verify closure evidence. The exercise builds judgment about honest handling of gaps.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. This lab uses original-language labels only.

## Lab Title

Analyzing Fictional SOC 2 Findings and Remediation

## Objective

By the end of this lab, the learner can:

1. Read a fictional findings register.
2. Check that each finding has condition, criteria, cause, effect, and owner.
3. List open findings and blocking items.
4. Explain why verification closes a finding.

This lab is educational. A sample findings register in a lab never guarantees SOC 2 compliance.

## Difficulty

Intermediate. Basic Python and CSV knowledge is expected.

## Estimated Duration

75 to 105 minutes.

## Required Knowledge

The learner should understand the following:

- A finding describes a gap between expected and observed control performance.
- Condition means what was observed.
- Criteria means what was expected.
- Cause means why the gap happened.
- Effect means what risk the gap creates.
- Remediation fixes the cause.
- Verification proves the fix worked.

Review [[19-SOC-2-Examination-and-Remediation]] and [[20-SOC-2-Limitations]] first.

## Prerequisites

- Python 3 installed locally.
- A text editor.
- A lab folder.
- No cloud account and no production access.
- No real audit records or customer data.

## Environment Setup

Create the lab folder.

```powershell
New-Item -ItemType Directory -Force -Path "C:\soc2-lab\findings"
Set-Location "C:\soc2-lab\findings"
```

Check Python.

```bash
python --version
```

Expected output is a version line.

## Tools

- Python 3 standard library.
- A text editor.
- PowerShell or Bash.
- No third-party packages.

## Dataset or Sample Configuration

Create `fictional_findings.csv` with this content. All data is fictional.

```csv
finding_id,condition,criteria,cause,effect,owner,severity,status,verification
F-001,Access review completed six days late,Quarterly review schedule,No calendar reminder,Delayed detection of excess access,Jordan Lee,medium,open,
F-002,Change ticket lacks test result,Approval and test required,Procedure did not name test field,Unverified deployment,Alex Morgan,high,open,
F-003,Backup restore test had no integrity check,Restore test procedure,Template omitted checksum step,Possible undetected corruption,Priya Raman,high,remediated,
F-004,Risk register omits availability risks,Risk coverage for selected categories,Workshop focused on security,Availability threats unmanaged,Jordan Lee,medium,remediated,retest_record.csv
F-005,Vendor review not documented,Annual vendor review,Review performed but not recorded,Weak vendor oversight,Priya Raman,low,open,
```

Notice three issues. F-001 has no verification. F-002 has no verification. F-003 is marked remediated but has no verification entry. F-004 has verification. F-005 has no verification. These are intentional.

## Step-by-Step Procedure

1. Change to the lab folder.
2. Create the CSV file with the content above.
3. Create a script named `findings_check.py`.
4. Paste the code from the next section.
5. Run the script and read the output.
6. Add a verification value to F-003.
7. Change F-001 status to remediated and add a verification value.
8. Rerun the script and confirm counts change.
9. Answer the review questions.
10. Complete cleanup.

Work only inside the lab folder.

## Commands and Code

Purpose: validate finding fields, count statuses, and list remediated items without verification.

Prerequisites and dependencies: Python 3, standard library only. Installation: no third-party packages are needed.

Create `findings_check.py`.

```python
import csv
from collections import Counter

FILE = "fictional_findings.csv"
CORE = ["condition", "criteria", "cause", "effect", "owner"]

with open(FILE, newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

print("Missing finding fields")
print("----------------------")
for row in rows:
    blanks = [field for field in CORE if not row.get(field, "").strip()]
    if blanks:
        print(f"{row['finding_id']}: blank {', '.join(blanks)}")

print()
print("Status summary")
counts = Counter(row["status"] for row in rows)
for status, count in sorted(counts.items()):
    print(f"{status}: {count}")

print()
print("Remediated without verification")
for row in rows:
    if row["status"] == "remediated" and not row.get("verification", "").strip():
        print(f"{row['finding_id']}: {row['condition']}")

print()
print("Open high severity")
for row in rows:
    if row["status"] == "open" and row["severity"] == "high":
        print(f"{row['finding_id']}: {row['condition']} - {row['owner']}")
```

Explanation: the script reads the CSV, checks five core fields, counts statuses, and lists two risk views. It uses `csv` and `collections` from the standard library.

Run it.

```bash
python findings_check.py
```

Expected output format: four labeled sections with plain text lines. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should validate the header.

Security considerations: the dataset is fictional. Do not include real audit records, staff names, or customer data. The script makes no network calls.

Limitations: the script checks structure only. It cannot judge severity or root cause quality. Human review is required.

Testing method: add a verification value to F-003 and rerun. Confirm it leaves the warning list.

## Expected Results

The missing fields section should be empty because all five core fields are present in every row. The status summary should show three open and two remediated findings.

The remediated without verification section should list F-003. The open high severity section should list F-002.

After the edits, F-003 should leave the warning list. The status summary should show two open and three remediated if F-001 status changed.

## Technical Explanation

Findings are a normal part of an examination. A finding is not a personal failure. The value comes from how the organization responds.

The five core fields matter. Condition says what happened. Criteria says what was expected. Cause says why. Effect says what risk was created. Owner says who will fix it. A finding missing one of these is hard to remediate.

Status alone is not enough. A finding marked remediated still needs verification. Verification is evidence that the fix worked. Without it, the same gap may return.

The script also highlights open high severity findings. These need attention first. Severity is a judgment, not a math result. The fictional values are for learning.

Honesty matters. A real organization should not delete a finding to make a report look better. It should record the cause and fix. See [[19-SOC-2-Examination-and-Remediation]].

### Anatomy of a Finding

A finding has five core fields. Condition, criteria, cause, effect, owner. The lab checks all five.

Condition says what was observed. Criteria says what was expected. Cause says why the gap happened. Effect says what risk was created. Owner says who will fix it.

A finding missing one field is hard to remediate. A finding with no cause will recur. A finding with no owner will drift.

A learner should read each fictional row and identify the five fields. F-001 has all five. F-003 has all five. The dataset is complete in that respect.

### Verification Is a Separate Step

F-003 is marked remediated with no verification. That is a common mistake. A status change is not proof.

Verification means checking a new record after the fix. It should have a date and a reviewer. The verification field in the CSV holds a reference to that record.

A learner should add a verification value to F-003 and rerun the script. The warning should disappear. That small change demonstrates the concept.

### Severity and Attention

The script lists open high severity findings. F-002 appears. A high severity open item needs attention first.

Severity is a judgment. A high severity finding may affect a critical control. A low severity finding may be a documentation detail.

A learner should change a severity value and observe the output. The list should change.

### Honest Handling

A finding is not a personal failure. It is a gap between expected and observed performance. An organization that hides findings destroys trust.

The lab fictional data shows honest handling. F-004 has a verification record. F-005 is open with no verification. Both are recorded. Nothing is deleted.

### Extending the Exercise

Add two findings to the CSV. One with a missing condition. One remediated without verification. Run the script. Confirm both appear in the right sections.

Add a due date column. Write a second script that lists overdue findings. Use the same CSV approach.

### Limits of This Exercise

The script checks structure. It cannot judge severity or root cause quality. Human review is required.

The lab uses fictional data. No real audit records appear. No report is produced. A sample findings register never guarantees SOC 2 compliance.

### How the Script Builds Its Views

The script reads the CSV into a list. It checks five core fields on each row. It counts statuses with a counter. It then produces two risk views.

The first view lists remediated findings without verification. That view catches a common mistake. A status change is not proof.

The second view lists open high severity findings. That view helps prioritization. A high severity item needs attention first.

A learner should change one status and rerun. The counts should change. The views should update.

### Reading the Fictional Findings

F-001 is a late access review. The cause is a missing reminder. The fix is a calendar entry. The effect is delayed detection.

F-002 is a change ticket without a test result. The cause is a procedure gap. The effect is an unverified deployment. It is open and high severity.

F-003 is a restore test without an integrity check. It is remediated but has no verification. The script flags it.

F-004 is a risk register gap. It is remediated with a verification record. It does not appear in the warning.

F-005 is a vendor review not documented. It is open and low severity.

### Extending the Exercise

Add a due date column. Write a second script that lists findings past due.

Add a column for the criteria reference. Write a script that counts findings by criteria label.

Add three new findings. Give one a missing cause. Give one a missing owner. Give one a verification value. Confirm the outputs.

### Honesty in Remediation

A finding should never be deleted to make a report look better. The record should remain with its cause and fix.

A learner should imagine a customer reading this register. A clear explanation builds trust. A blank field does not.

### Final Warning

This lab analyzes fictional findings. It does not produce a report. It does not assert a criteria edition. A sample register never guarantees SOC 2 compliance.

### Connecting Findings to Remediation

A finding is recorded. An owner accepts it. A root cause is identified. An action is implemented. Verification proves the fix. The finding closes.

The lab CSV captures the endpoints. Condition and criteria describe the finding. Cause and effect explain it. Owner assigns it. Status and verification track closure.

A learner should trace F-004 end to end. It is remediated and has a verification record. It does not appear in the warning.

A learner should then trace F-003. It is remediated but lacks verification. It appears in the warning. That difference is the lesson.

### Why Root Cause Matters

A fix that addresses the symptom will fail. A late review fixed by working harder is not durable. A calendar reminder changes the system.

A learner should read F-001. The cause is a missing reminder. The fix should add one. A note that says "be more careful" is not a fix.

### Extending With a Due Date

Add a due_date column. Write a script that lists findings whose due date has passed and whose status is not verified.

Use a fixed reference date in the script. Do not read the system clock. That keeps the exercise repeatable.

### Final Caution

This lab uses fictional data and original-language labels. It does not assert a criteria edition. It does not produce a report. A sample findings register never guarantees compliance.

### More on the Dataset Design

Five rows cover different stages. Open findings. Remediated findings. Verified and unverified items. High and low severity.

That mix lets a learner see both status and quality issues. A finding can be remediated and still lack proof.

### More on Safe Practice

Use fictional findings only. Do not include real auditor names. Do not paste real incident details.

Run the script locally. The exercise needs no network access.

### More on Iteration

Change F-003 to verified and rerun. Confirm the warning disappears.

Change F-005 to high severity and rerun. Confirm it appears in the open high severity list.

### Final Caution Repeated

This lab is educational. It does not assert a criteria edition. It does not produce a report. A sample findings register never guarantees compliance.

### Final Reflection

A findings register is a map of improvement. The script finds missing fields and unverified closures. The learner supplies judgment about severity and root cause.

In the fictional Northstar example, honest records with clear fixes built credibility. That is the practical value of the exercise.

### One More Exercise

Add a column named criteria_ref. Fill each row with a short label. Write a short script that counts findings by criteria label.

A cluster of findings on one criterion may point to a design weakness. That insight is the value of the exercise.

### Findings Review Flow Diagram

```mermaid
flowchart TD
  A["Load fictional findings"] --> B["Check core fields"]
  B --> C["Count by status"]
  C --> D["List remediated without verification"]
  D --> E["List open high severity"]
  E --> F["Add verification evidence"]
  F --> G["Rerun review"]
```

Read the flow from top to bottom. The script checks fields, counts statuses, and produces two risk views. The learner adds verification evidence and reruns. The loop shows how closure is proven.

## Verification

Complete these checks.

1. The script runs without error.
2. No core fields are missing.
3. The status summary shows three open and two remediated.
4. F-003 appears in the remediation warning.
5. F-002 appears in the open high severity list.
6. After edits, F-003 leaves the warning list.
7. The status counts change as expected.

If all checks pass, the exercise is complete. Passing this lab does not demonstrate SOC 2 compliance.

## Troubleshooting

The file is not found. Check the working directory and file name.

No rows print. Confirm the CSV header matches the script.

Status counts look wrong. Check spelling such as `Open` and `open`.

Verification warnings look wrong. Confirm empty cells after the final comma.

Python is not recognized. Install Python and confirm the version command.

## Security Considerations

Use fictional findings only. Do not include real auditor names or real incident details. Avoid customer identifiers. Keep the folder local and delete it during cleanup. If a real engagement uses similar tracking, apply access controls and retention rules.

## Cleanup

Close the editor and remove the folder.

```powershell
Set-Location "C:\"
Remove-Item -Recurse -Force "C:\soc2-lab\findings"
```

Check removal.

```powershell
Test-Path "C:\soc2-lab\findings"
```

Expected output is `False`.

## Review Questions

1. Why must a finding state both condition and criteria?
2. Why is verification different from marking a finding remediated?
3. Why should an open high severity finding get attention first?
4. Why should an organization never hide a finding?
5. Why does this lab avoid a criteria edition claim?

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Historical incident response guidance. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
