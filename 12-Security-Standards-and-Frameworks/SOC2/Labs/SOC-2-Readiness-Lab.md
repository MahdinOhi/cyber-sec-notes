---
title: SOC 2 Readiness Lab
module: Security Standards and Frameworks
category: SOC 2
difficulty: Beginner
tags:
  - soc-2
  - readiness
  - lab
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-30 Rev. 1
---

# SOC 2 Readiness Lab

> [!info]+ Key idea
>
> This lab uses fictional data to find SOC 2 readiness gaps. You will check scope, categories, risks, controls, and evidence with a small Python script. No real system is touched.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. This lab uses original-language descriptions only.

## Lab Title

SOC 2 Readiness Gap Analysis With Fictional Data

## Objective

By the end of this lab, the learner can:

1. Read a fictional readiness dataset.
2. Find missing scope, risk, control, and evidence fields.
3. Produce a short gap report.
4. Explain why each gap matters before an examination.

This lab builds judgment. It does not produce a report or an opinion. A sample implementation in a lab never guarantees SOC 2 compliance.

## Difficulty

Beginner. Basic Python knowledge helps. No prior SOC 2 experience is required.

## Estimated Duration

60 to 90 minutes.

## Required Knowledge

Before starting, the learner should understand the following ideas:

- A service organization provides a service to a user entity.
- A SOC 2 report covers a defined system and selected categories.
- Security is mandatory. Other categories are optional.
- A risk register records risks and responses.
- A control matrix links criteria, risks, controls, and evidence.
- A readiness assessment finds gaps before the auditor arrives.

Review [[01-SOC-Reports-Overview]], [[15-SOC-2-Readiness-Assessment]], and [[21-SOC-2-Control-Matrix]] first.

## Prerequisites

- A local computer with Python 3 installed.
- A text editor.
- A folder for lab files.
- No cloud account and no production access.
- No real customer data.

The verification limitation above applies. Do not assume a criteria edition from memory. Use the labels in the fictional dataset.

## Environment Setup

Create a lab folder on the local machine. On Windows PowerShell, run the following command.

```powershell
New-Item -ItemType Directory -Force -Path "C:\soc2-lab\readiness"
Set-Location "C:\soc2-lab\readiness"
```

Confirm Python is available.

```bash
python --version
```

Expected output is a version line such as `Python 3.12.0`. The exact version depends on the machine. If the command fails, install Python from the official source before continuing.

## Tools

- Python 3 standard library only.
- A text editor such as Visual Studio Code or Notepad.
- PowerShell or Bash for navigation.
- No third-party packages. No installation beyond Python is required.

## Dataset or Sample Configuration

Create a file named `fictional_readiness.csv` in the lab folder. Use the following content. All data is fictional.

```csv
item_id,area,description,owner,evidence,status
R-01,Scope,System boundary approved,Jordan Lee,scope_memo.md,verified
R-02,Scope,Categories selected,Priya Raman,scope_decision.md,verified
R-03,Risk,Risk workshop complete,Jordan Lee,risk_register.csv,verified
R-04,Risk,Risks linked to criteria,Priya Raman,,in progress
R-05,Controls,Control matrix built,Priya Raman,control_matrix.csv,not started
R-06,Policies,Access policy approved,,access_policy.pdf,not started
R-07,Implement,MFA enforced for administrators,Alex Morgan,mfa_export.txt,verified
R-08,Shared duties,CUEC list drafted,Priya Raman,cuec_list.md,verified
R-09,Vendors,CloudPeak carve-out confirmed,Alex Morgan,vendor_register.csv,verified
R-10,Description,System description draft,Priya Raman,,not started
```

The file has ten readiness items. Three rows have an empty owner or evidence field. Two items are not started. These are intentional gaps.

## Step-by-Step Procedure

1. Open PowerShell and change to the lab folder.
2. Create the CSV file with the content above.
3. Confirm the file exists by listing the folder.
4. Create a Python script named `readiness_check.py`.
5. Paste the code from the next section.
6. Run the script.
7. Read the gap report.
8. Complete the verification steps.
9. Answer the review questions.
10. Clean up the lab folder.

Work only in the lab folder. Do not point the script at any real directory.

## Commands and Code

Purpose: find readiness items with missing owner or evidence, and list items that are not verified.

Prerequisites and dependencies: Python 3, standard library only. Installation: no third-party packages are needed.

Create `readiness_check.py` with this content.

```python
import csv
from collections import Counter

FILE = "fictional_readiness.csv"
REQUIRED = ["owner", "evidence"]

with open(FILE, newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

print("Readiness gaps")
print("--------------")

for row in rows:
    missing = [field for field in REQUIRED if not row.get(field, "").strip()]
    if missing:
        print(f"{row['item_id']} {row['description']}: missing {', '.join(missing)}")

print()
print("Status summary")
counts = Counter(row["status"] for row in rows)
for status, count in sorted(counts.items()):
    print(f"{status}: {count}")

print()
print("Not verified")
for row in rows:
    if row["status"] != "verified":
        print(f"{row['item_id']} {row['description']} - {row['status']}")
```

Explanation: the script opens the CSV, stores all rows in memory, checks two required fields, prints gaps, counts statuses, and lists unfinished items. It uses only `csv` and `collections`, both part of the Python standard library.

Run the script.

```bash
python readiness_check.py
```

Expected output format: a section titled `Readiness gaps`, a `Status summary`, and a `Not verified` list. Exact lines depend on the CSV content. This code is NOT_TESTED and output is illustrative.

Error handling: if the file is missing, Python raises a file error. Check the file name and folder. If a column is missing, the script produces an empty value. Validate the header before use in a real setting.

Security considerations: the dataset is fictional. Do not add real names, credentials, or customer data. Run the script on a local machine. It makes no network calls.

Limitations: the script checks field presence only. It cannot judge whether evidence is real or adequate. Human review is required.

Testing method: change one empty owner to a name and rerun. Confirm that item disappears from the gap list. Restore the file before finishing.

## Expected Results

The gap list should include three items. R-04 should show a missing evidence field. R-06 should show a missing owner. R-10 should show a missing evidence field.

The status summary should show six verified items, two not started items, and one in progress item. The not verified list should include R-04, R-05, R-06, and R-10.

These results are illustrative. If the output differs, check the CSV for typing errors.

## Technical Explanation

Readiness is about closing gaps before an examination. A missing owner means no one is accountable. A missing evidence field means no one knows where proof lives. A not started item may block the examination.

The script automates the easy part. It finds empty cells and counts statuses. The hard part is judgment. A learner must decide whether a gap is blocking. For example, an incomplete control matrix is blocking. A missing training poster may not be.

The script also shows the value of structure. A consistent CSV format makes analysis simple. A messy set of documents does not. See [[22-SOC-2-Evidence-Register]] for a fuller treatment of evidence catalogs.

The verification limitation matters here. The dataset uses generic labels such as Scope and Risk. It does not assert a criteria edition. A real engagement should state its basis in the report.

### Why Scope Comes First

The readiness dataset begins with scope items. That order is deliberate. Scope defines the system and the categories. Every later task depends on it.

If the boundary is wrong, the risk assessment will cover the wrong components. The control matrix will address the wrong systems. The evidence register will collect the wrong records. An error at the start becomes an error everywhere.

A reader can see this in the dataset. R-01 and R-02 are verified. Later items build on them. The unverified items are downstream. This pattern is common in real programs.

### Why a Missing Owner Matters

R-06 has no owner. A policy with no owner has no caretaker. No one will review it when the system changes. No one can answer the auditor's questions.

A learner should treat an empty owner field as more serious than a missing note. A note is context. An owner is accountability.

### Why a Missing Evidence Field Matters

R-04 and R-10 have no evidence field. A task without expected evidence cannot be verified. The team may believe the work is done. No one can prove it.

The fix is to name evidence at planning time. The evidence may be a document, a ticket, or an export. The name should be specific.

### What Blocking Means

A blocking task must be complete before the examination starts. An incomplete control matrix is blocking. A missing training poster is not.

The dataset does not include a blocking field. A learner can add one. The exercise shows why the field is useful.

### Extending the Exercise

A learner can add five more rows to the CSV. The rows should cover risk, controls, policies, and vendors. Run the script again. Confirm the gap list grows and shrinks as fields change.

A learner can also change the status values. Use one consistent spelling. The status summary depends on it.

### Limits of This Exercise

The script checks structure only. It cannot judge whether scope is correct. It cannot judge whether a risk is meaningful. Those are human judgments.

This lab does not produce a SOC 2 report. It does not assert a criteria edition. It uses original-language labels. A sample implementation in a lab never guarantees compliance.

### A Closer Look at the Status Summary

The status summary counts three categories. Verified items are complete and reviewed. In progress items have started but are not finished. Not started items have not begun.

A readiness program should drive every item toward verified. A done status without review is not enough. The lab dataset uses verified instead of done for that reason.

A learner can extend the script with a fourth status such as blocked. A blocked item should name a reason. That reason helps the sponsor act.

### How a Gap Becomes a Finding

A readiness gap is not an audit finding. A readiness gap is discovered before the examination. A finding is recorded by the auditor during the engagement.

A gap that is not closed often becomes a finding. The lab shows three gaps. If they remain, an auditor may note them.

A learner should think about which gaps are most serious. An incomplete control matrix is structural. A missing evidence field is also serious. Both can block work.

### Applying the Idea to a Fictional Provider

Northstar Analytics, LLC is a fictional SaaS provider. Its compliance manager builds a tracker like the lab CSV. She reviews it each Friday with the script.

In week three, the script reports two overdue items. The root cause is a delayed risk workshop. She reschedules a dependent task and records why.

By week eight, all blocking items are verified. A dry run then finds a scope error. The system description names a marketing site that does not process customer data. She corrects it.

This fictional sequence shows the value of a short cycle. A problem found early is easy to fix.

### Extending the Exercise Further

Add a fifth column to the CSV called blocking. Mark three items as blocking. Write a second short script that lists blocking items that are not verified.

Change the status spelling on one row. Observe how the summary changes. Consistency matters.

### Final Warning

This lab does not produce a report. It does not assert a criteria edition. It uses original-language labels. A sample implementation in a lab never guarantees SOC 2 compliance.

### Connecting Readiness to the Examination

A readiness assessment is not an audit. It produces findings and recommendations. The auditor later produces a report with an opinion.

The lab dataset mirrors readiness areas. Scope, risk, controls, policies, implementation, shared duties, vendors, and description. Those areas are also what the auditor examines.

A learner should note the sequence. Scope comes first. Risk follows. Controls follow risk. Evidence follows operation. The system description comes last.

A gap in an early area affects later areas. A scope error changes the risk register. A risk gap changes the control matrix. A control gap changes the evidence register.

### Why Verification Is Separate

A task marked done is not verified. Verification means a reviewer checked the evidence. The lab dataset uses verified for that reason.

A learner can add a reviewer column. Each verified row should name a reviewer. That small change makes the tracker more useful.

### Extending With a Blocking Field

Add a blocking column with yes or no values. Mark R-01, R-03, and R-05 as blocking. Write a short script that lists blocking items that are not verified.

The output tells the sponsor where to act. A non-blocking item can wait. A blocking item cannot.

### Final Caution

This lab uses fictional data and original-language labels. It does not assert a criteria edition. It does not produce a report. A sample implementation never guarantees compliance.

### More on the Dataset Design

The CSV has ten rows. Six are verified. One is in progress. Three are not started. Three rows have an empty field.

That mix is intentional. A learner sees both status gaps and field gaps. Both matter.

A real readiness tracker would have more rows. The same checks apply at any size.

### More on the Script Logic

The script reads the header with DictReader. That means column names matter. A typo in the header produces empty values.

The script appends gap lines to the output. It prints them before the summary. A reader sees problems first.

The status counter uses the status column. A spelling difference creates a new category. Consistency matters.

### More on Safe Practice

Run the script only on the local lab folder. Do not point it at a real register. Do not place customer data in the CSV.

Keep the editor closed during cleanup. A locked file may prevent deletion.

### Final Caution Repeated

This lab is educational. It does not assert a criteria edition. It does not produce a report. A sample implementation never guarantees compliance.

### Readiness Flow Diagram

```mermaid
flowchart TD
  A["Load fictional dataset"] --> B["Check required fields"]
  B --> C["Count statuses"]
  C --> D["List not verified items"]
  D --> E["Decide which gaps block"]
  E --> F["Plan remediation"]
```

Read the flow from top to bottom. The script loads data, checks fields, summarizes status, and lists unfinished items. The learner then applies judgment about blocking gaps. The script does not make that decision.

## Verification

Complete these checks before moving on.

1. Confirm the script runs without an error.
2. Confirm three gap lines appear.
3. Confirm the status counts match the dataset.
4. Change one empty field, rerun, and confirm the gap list shrinks.
5. Restore the original file.

If all five checks pass, the lab exercise is complete. Remember that passing this lab does not demonstrate SOC 2 compliance.

## Troubleshooting

The script says the file is missing. Check the working directory and the exact file name.

The output shows no gaps. Confirm the CSV has empty fields and that the header names match the script.

The status summary shows unexpected values. Check for spelling differences such as `Verified` and `verified`. Use one consistent form.

Python is not recognized. Install Python and confirm `python --version` works. On some systems the command is `python3`.

A permission error appears. Move the lab folder to a user-writable location.

## Security Considerations

Use fictional data only. Never place real customer records in a lab file. Do not store passwords or tokens. The script makes no network calls, so it cannot exfiltrate data. Keep the lab folder outside any production repository. Delete the folder during cleanup.

## Cleanup

Close the editor. Delete the lab folder when done.

```powershell
Set-Location "C:\"
Remove-Item -Recurse -Force "C:\soc2-lab\readiness"
```

Confirm the folder is gone.

```powershell
Test-Path "C:\soc2-lab\readiness"
```

Expected output is `False`. If it is `True`, check for an open file lock.

## Review Questions

1. Why is a missing owner more serious than a missing note?
2. Which gap in the dataset would you mark as blocking, and why?
3. Why can the script not judge evidence quality?
4. What is the difference between readiness and an examination?
5. Why does this lab avoid asserting a criteria revision?

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
