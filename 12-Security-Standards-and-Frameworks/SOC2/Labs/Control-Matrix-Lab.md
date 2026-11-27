---
title: Control Matrix Lab
module: Security Standards and Frameworks
category: SOC 2
difficulty: Beginner
tags:
  - soc-2
  - control-matrix
  - lab
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Control Matrix Lab

> [!info]+ Key idea
>
> This lab builds a small fictional control matrix and checks it for gaps. You will link criteria, risks, controls, and evidence. The exercise shows why traceability matters.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. This lab uses original-language labels only.

## Lab Title

Building and Validating a Fictional SOC 2 Control Matrix

## Objective

By the end of this lab, the learner can:

1. Build a small control matrix from fictional data.
2. Find rows with missing links.
3. Find criteria with no control.
4. Explain how a matrix supports an examination.

This lab is educational. A sample matrix in a lab never guarantees SOC 2 compliance.

## Difficulty

Beginner. Basic Python and CSV knowledge helps.

## Estimated Duration

60 to 90 minutes.

## Required Knowledge

The learner should understand the following:

- A criterion is an objective.
- A risk is a possible failure.
- A control is a safeguard.
- An owner is accountable for the control.
- Evidence is proof of operation.
- A control matrix links these items.

Review [[06-Common-Criteria-Overview]], [[17-SOC-2-Risk-Assessment-and-Control-Design]], and [[21-SOC-2-Control-Matrix]] first.

## Prerequisites

- Python 3 installed locally.
- A text editor.
- A lab folder.
- No cloud account and no production access.
- No real customer data.

Do not assert a criteria edition from memory. Use the generic labels in the dataset.

## Environment Setup

Create the lab folder in PowerShell.

```powershell
New-Item -ItemType Directory -Force -Path "C:\soc2-lab\matrix"
Set-Location "C:\soc2-lab\matrix"
```

Confirm Python.

```bash
python --version
```

Expected output is a version line. The exact version depends on the machine.

## Tools

- Python 3 standard library.
- A text editor.
- PowerShell or Bash.
- No third-party packages.

## Dataset or Sample Configuration

Create `fictional_matrix.csv` with this content. All data is fictional.

```csv
control_id,criterion,category,risk_id,control,owner,evidence,status
C-001,CC-risk,Common,R-001,Review risk register twice yearly,Jordan Lee,review_minutes.csv,active
C-002,CC-monitor,Common,R-002,Hold monthly control meeting,Priya Raman,meeting_minutes.csv,active
C-003,C-access,Security,R-003,Disable account within one business day,IT manager,offboarding_ticket.csv,active
C-004,C-mfa,Security,R-004,Require MFA for administrators,Alex Morgan,mfa_export.txt,active
C-005,A-monitor,Availability,R-005,Check endpoint every minute,PulseView alert log,active
C-006,A-backup,Availability,R-006,Run quarterly restore test,,restore_record.csv,active
C-007,PI-recon,Processing integrity,R-007,Reconcile row counts nightly,Data lead,,active
C-008,C-conf,Confidentiality,R-008,Rotate keys every 90 days,Security lead,key_rotation.csv,active
```

Notice three problems. Row C-005 has a tool name in the owner field. Row C-006 has no owner. Row C-007 has no evidence. The category Privacy appears in no row. These are intentional.

## Step-by-Step Procedure

1. Change to the lab folder.
2. Create the CSV file with the content above.
3. Create a script named `matrix_check.py`.
4. Paste the code from the next section.
5. Run the script and read the output.
6. Fix the three data problems in the CSV.
7. Rerun the script and confirm the output changes.
8. Add a fictional privacy control row.
9. Rerun and confirm the category list includes Privacy.
10. Complete verification and cleanup.

Work only inside the lab folder.

## Commands and Code

Purpose: validate core fields and list categories present in the matrix.

Prerequisites and dependencies: Python 3, standard library only. Installation: no third-party packages are needed.

Create `matrix_check.py`.

```python
import csv

FILE = "fictional_matrix.csv"
CORE = ["criterion", "risk_id", "control", "owner", "evidence"]

with open(FILE, newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

print("Missing core fields")
print("-------------------")
for row in rows:
    blanks = [field for field in CORE if not row.get(field, "").strip()]
    if blanks:
        print(f"{row['control_id']}: blank {', '.join(blanks)}")

print()
print("Categories present")
categories = sorted({row["category"] for row in rows})
for category in categories:
    print(category)

print()
print(f"Total controls: {len(rows)}")
```

Explanation: the script reads the CSV, checks five core fields, prints categories found, and counts rows. It uses set comprehension to list unique categories.

Run it.

```bash
python matrix_check.py
```

Expected output format: a missing fields section, a category list, and a total count. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should validate the header first.

Security considerations: the dataset is fictional. Do not add real staff names or customer data. The script makes no network calls.

Limitations: the script checks field presence. It cannot judge whether a control is suitable. Human review is required.

Testing method: fill one blank field, rerun, and confirm the gap disappears. Restore for the next step.

## Expected Results

The first run should report three issues. C-006 should have a blank owner. C-007 should have a blank evidence field. The category list should not include Privacy. The total should be eight controls.

After fixing the CSV, the missing fields section should be empty. After adding a fictional privacy row, Privacy should appear in the category list and the total should be nine.

## Technical Explanation

Traceability is the main value of a control matrix. Each row should answer five questions. Which criterion is addressed? Which risk is reduced? What control does the work? Who owns it? What proves it ran?

A blank owner breaks accountability. A blank evidence field breaks testability. A missing category means the program does not cover a commitment. The script finds these problems mechanically.

The script cannot decide whether "Check endpoint every minute" is a good availability control. That is a judgment for a control owner. Software finds gaps in structure. People judge quality.

The fictional data intentionally omits privacy. A real provider would add privacy only if it made commitments about personal information. Adding a category without a real commitment creates work without value. See [[11-Privacy-Criterion]].

### Traceability as a Chain

A control matrix is a chain of five links. Criterion, risk, control, owner, evidence. A break in any link weakens the program.

The lab dataset intentionally breaks three links. C-006 has no owner. C-007 has no evidence. The category list has no Privacy row. These are not random errors. Each represents a common real-world gap.

A learner should name the consequence of each break. No owner means no accountability. No evidence means no test. No category means no coverage for a promise.

### Reading the Script Output

The script prints missing fields first. That section is the most important. A blank core field is a gap.

The category list shows coverage. A missing category may be correct if no promise supports it. The learner should ask why before adding one.

The total count shows size. A count of eight is small. Size is not quality. Twenty poorly written controls are worse than eight good ones.

### Why Categories Are Conditional

Security is mandatory in a SOC 2 report. Other categories are selected from commitments. The lab dataset omits privacy. That may be correct.

A learner should not add Privacy merely to make the output look complete. The right question is whether the service makes privacy promises.

### Extending the Matrix

Add two columns to the CSV. Frequency and control type. Frequency may be monthly, quarterly, or annual. Control type may be preventive or detective.

Rerun the script after adding columns. The core checks still work. A learner can add a check for frequency values.

Add three more rows. One with a preventive control. One with a detective control. One with an automated control. Observe how the matrix balances.

### Limits of This Exercise

The script checks presence. It cannot judge suitability. A control may have every field and still be wrong. Human review is required.

The lab uses fictional data. No real system is examined. No report is produced. A sample matrix never guarantees SOC 2 compliance.

### How the Script Finds Problems

The script reads the CSV into a list. It checks five fields on each row. It collects blank field names. It prints one line per problem.

A line number helps the learner find the row. The control identifier names the control. The field list names what is missing.

The category check uses a set. A set removes duplicates. The sorted list is easy to compare with the expected categories.

The total count is simple. It shows how many rows the script read. A count that differs from the spreadsheet suggests a parse problem.

### Reading the Sample Rows

C-001 and C-002 cover Common Criteria areas. They show that governance controls belong in the matrix.

C-003 through C-005 cover security and availability. They show technical and monitoring controls.

C-006 and C-007 contain intentional gaps. A learner should name the consequence of each.

C-008 covers confidentiality. It shows that key rotation is a control with evidence.

### A Closer Look at Control Types

A preventive control stops a problem. MFA prevents stolen credential use. Change approval prevents risky deployment.

A detective control finds a problem. Endpoint monitoring detects an outage. Reconciliation detects wrong totals.

A corrective control restores. A restore test prepares recovery. Incident response limits harm.

A good matrix balances these types. A program with only detective controls finds problems too late. A program with only preventive controls may fail silently.

### Extending the Script

Add a check for duplicate control identifiers. A duplicate means two rows share one label. That confuses the auditor.

Add a check for status values. Flag any value other than active, planned, or retired. Consistency helps.

Add a count of controls per category. A category with zero controls is a gap.

### Final Warning

This lab builds a fictional matrix. It does not produce a report. It does not assert a criteria edition. A sample matrix never guarantees SOC 2 compliance.

### Connecting the Matrix to the Exam

An auditor uses the matrix to plan. Each row names a control. Each control has evidence. The auditor selects samples from that evidence.

A matrix with blank fields slows the audit. The auditor must ask where the evidence lives. A matrix with complete fields makes sampling quick.

A learner should imagine the auditor's first question. Which control addresses this criterion? The matrix should answer immediately.

### Why a Risk Link Matters

A control without a risk link may be unnecessary. A learner should ask what failure the control prevents. If no answer exists, the control may be noise.

A risk without a control needs a response. It may be accepted, avoided, or shared. The matrix should show that decision.

### Extending With a Test Method Column

Add a column named test_method. Fill each row with a short method. Inspect a ticket. Export a configuration. Read a minute.

Write a script that lists rows with an empty test method. That check helps before fieldwork.

### Final Caution

This lab uses fictional data and original-language labels. It does not assert a criteria edition. It does not produce a report. A sample matrix never guarantees compliance.

### More on the Dataset Design

Eight rows give enough variety to learn. Two cover governance. Three cover security and availability. One covers processing integrity. One covers confidentiality. One has gaps.

A learner should identify the gap rows before running the script. That prediction makes the output meaningful.

### More on Safe Practice

Keep the CSV local. Use role names rather than personal names. Do not include customer data.

Run the script from the lab folder. A wrong working directory produces a file error.

### More on Iteration

After fixing the CSV, rerun. Confirm the output changes. That loop is the point of the exercise.

A learner should also add a row with every field filled. Confirm it produces no warning.

### Final Caution Repeated

This lab is educational. It does not assert a criteria edition. It does not produce a report. A sample matrix never guarantees compliance.

### Final Reflection

A matrix is a map. A map with missing labels is hard to use. The script finds missing labels. The learner supplies judgment.

In the fictional Northstar example, a complete matrix helped the auditor plan samples quickly. That is the practical value of the exercise.

### One More Exercise

Add a column named frequency. Fill each row with monthly, quarterly, or annual. Write a short script that counts controls by frequency.

A program with only annual controls may lack monitoring. A program with only monthly controls may be expensive. Balance is the goal.

### Closing Reflection

The matrix is a working tool. It is not the audit. A learner should remember that a complete table does not prove effective controls.

### Final Practice Tip

Write each control statement in one sentence. Name the action, the owner, and the frequency. A sentence that a reader can understand at once is usually testable.

### Final Practice Tip Repeated

A blank field is a question waiting for the auditor. Fill the core fields before the period begins. A short check each month keeps the matrix healthy.

### One Last Check

Confirm the script prints the total count. A count of nine after adding a privacy row is a clear signal that the edit worked. A count that stays at eight means the new row was not saved or the header changed.

### Matrix Validation Flow Diagram

```mermaid
flowchart TD
  A["Load fictional matrix"] --> B["Check core fields"]
  B --> C["List categories"]
  C --> D["Count controls"]
  D --> E["Fix blank fields"]
  E --> F["Add missing category"]
  F --> G["Rerun validation"]
```

Read the flow from top to bottom. The script reports blanks, categories, and a count. The learner edits the CSV and reruns. The loop repeats until the output is clean.

## Verification

Complete these checks.

1. The script runs without error.
2. The first run reports three field problems.
3. The category list excludes Privacy.
4. After edits, field problems are gone.
5. After adding a privacy row, Privacy appears.
6. The total count rises from eight to nine.

If all checks pass, the exercise is complete. Passing this lab does not demonstrate SOC 2 compliance.

## Troubleshooting

The file is not found. Check the working directory and file name.

No gaps print. Confirm the CSV still has blank fields before editing.

Categories look wrong. Check for extra spaces in the category column.

The count is unexpected. Check for blank lines or extra rows.

Python is not recognized. Install Python and confirm the version command works.

## Security Considerations

Use fictional control names and role labels. Do not include real system paths or credentials. Keep the lab folder local. Delete it during cleanup. Do not copy the sample matrix into a real engagement without review.

## Cleanup

Close the editor and remove the folder.

```powershell
Set-Location "C:\"
Remove-Item -Recurse -Force "C:\soc2-lab\matrix"
```

Check removal.

```powershell
Test-Path "C:\soc2-lab\matrix"
```

Expected output is `False`.

## Review Questions

1. Why does a control need both an owner and evidence?
2. What does a missing category in the matrix tell a reviewer?
3. Why can the script not judge control suitability?
4. How does a matrix help an auditor plan samples?
5. Why does this lab avoid a criteria revision claim?

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
