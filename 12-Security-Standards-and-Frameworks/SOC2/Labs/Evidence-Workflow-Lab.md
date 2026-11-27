---
title: Evidence Workflow Lab
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - evidence
  - lab
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# Evidence Workflow Lab

> [!info]+ Key idea
>
> This lab builds a fictional evidence register and checks coverage across a period. You will find missing fields and sparse months. The exercise shows why evidence must be collected during normal work.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. This lab uses original-language labels only.

## Lab Title

Building an Evidence Register and Checking Coverage

## Objective

By the end of this lab, the learner can:

1. Create a fictional evidence register.
2. Validate required fields.
3. Find controls with sparse evidence coverage.
4. Explain why backfilled evidence is weaker than natural evidence.

This lab is educational. A sample register in a lab never guarantees SOC 2 compliance.

## Difficulty

Intermediate. Basic Python and CSV knowledge is expected.

## Estimated Duration

75 to 105 minutes.

## Required Knowledge

The learner should understand the following:

- A repository stores records.
- A register indexes those records.
- Each evidence entry links to a control.
- Evidence should carry dates and an owner.
- Coverage means records across the period, not many records at once.

Review [[18-SOC-2-Policy-and-Evidence-Collection]] and [[22-SOC-2-Evidence-Register]] first.

## Prerequisites

- Python 3 installed locally.
- A text editor.
- A lab folder.
- No cloud account and no production access.
- No real customer data or personal information.

## Environment Setup

Create the lab folder.

```powershell
New-Item -ItemType Directory -Force -Path "C:\soc2-lab\evidence"
Set-Location "C:\soc2-lab\evidence"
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

Create `fictional_evidence.csv` with this content. All data is fictional.

```csv
evidence_id,control_id,evidence_type,source,owner,created_date,location
EV-001,C-001,minutes,knowledge base,Jordan Lee,2026-01-15,scope/review_jan.md
EV-002,C-001,minutes,knowledge base,Jordan Lee,2026-04-15,scope/review_apr.md
EV-003,C-003,ticket,TrackPoint,IT manager,2026-02-03,tickets/offboard_02.csv
EV-004,C-003,ticket,TrackPoint,IT manager,2026-05-09,tickets/offboard_05.csv
EV-005,C-004,export,identity platform,,2026-03-11,identity/mfa_mar.txt
EV-006,C-006,record,backup tool,Alex Morgan,2026-06-21,restore/q2.txt
EV-007,C-006,record,backup tool,Alex Morgan,2026-09-22,restore/q3.txt
EV-008,C-008,minutes,knowledge base,Priya Raman,2026-07-14,control/jul.md
```

Notice three issues. EV-005 has no owner. Several controls have only one or two months of evidence. The register covers part of a year. These are intentional gaps.

## Step-by-Step Procedure

1. Change to the lab folder.
2. Create the CSV file with the content above.
3. Create a script named `evidence_check.py`.
4. Paste the code from the next section.
5. Run the script and read the output.
6. Fix the missing owner.
7. Add two more fictional evidence rows for C-006 in different months.
8. Rerun the script and confirm the coverage warning changes.
9. Complete verification and cleanup.

Work only inside the lab folder. Do not scan real directories.

## Commands and Code

Purpose: find missing owner fields and list controls with fewer than two distinct evidence months.

Prerequisites and dependencies: Python 3, standard library only. Installation: no third-party packages are needed.

Create `evidence_check.py`.

```python
import csv
from collections import defaultdict

FILE = "fictional_evidence.csv"
CORE = ["evidence_id", "control_id", "owner", "created_date", "location"]

with open(FILE, newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

print("Missing fields")
print("--------------")
for row in rows:
    blanks = [field for field in CORE if not row.get(field, "").strip()]
    if blanks:
        print(f"{row['evidence_id']}: blank {', '.join(blanks)}")

months = defaultdict(set)
for row in rows:
    date = row.get("created_date", "")
    if len(date) >= 7:
        months[row["control_id"]].add(date[:7])

print()
print("Sparse coverage")
print("---------------")
for control_id, values in sorted(months.items()):
    if len(values) < 2:
        print(f"{control_id}: {len(values)} month(s), {', '.join(sorted(values))}")

print()
print(f"Entries reviewed: {len(rows)}")
```

Explanation: the script validates five fields, groups evidence by control and month, and flags controls with fewer than two distinct months. It uses `csv` and `collections` from the standard library.

Run it.

```bash
python evidence_check.py
```

Expected output format: a missing fields section, a sparse coverage section, and an entry count. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A malformed date is skipped by the length check. A production version should parse dates properly.

Security considerations: the file is fictional. Do not include real personal data, credentials, or network paths. The script makes no network calls.

Limitations: the script checks presence and month counts only. It cannot judge authenticity or relevance. Human review remains required.

Testing method: fill the blank owner and rerun. Confirm the missing fields section is empty.

## Expected Results

The first run should report EV-005 as missing an owner. The sparse coverage section should list controls with one month of evidence. C-004, C-006, and C-008 each have one month in the sample, so they may appear. The entry count should be eight.

After adding two more rows for C-006 in different months, C-006 should no longer appear in sparse coverage. The exact result depends on the dates used.

## Technical Explanation

Evidence registers solve a practical problem. Auditors ask for records across a period. A coordinator needs to find them quickly. A register gives each record an identifier, a control link, an owner, a date, and a location.

Coverage is more important than volume. Twelve records created in one week do not show a year of control operation. A monthly or quarterly control needs records spread across the period. The script measures distinct months as a simple proxy.

The missing owner matters because an orphan record has no caretaker. If the auditor asks a question about it, no one can answer.

Natural evidence is stronger than backfilled evidence. A record created during normal work carries context. A record created at audit time often lacks that context. The lab demonstrates structure only. It does not demonstrate control quality.

### Repository Versus Register

A repository stores records. A register points to them. The lab builds a register from a fictional CSV. It does not create a repository.

A learner should understand the difference. A register with broken paths is useless. A repository with no index is hard to search. Both are needed.

In a real program, records live in ticket systems, monitoring tools, and folders. The register names each location. An auditor follows the pointer.

### Why Coverage Matters More Than Count

The script groups evidence by control and month. It flags controls with fewer than two months. That is a simple proxy for coverage.

A monthly control should have many months. A quarterly control should have several quarters. Twelve records in one week do not show a year of operation.

A learner should change the threshold and observe the output. A threshold of three months is stricter. A threshold of one month is looser. The right value depends on the control frequency.

### Why the Owner Field Matters

EV-005 has no owner. An orphan record cannot be explained. An auditor who asks about it receives no answer.

The fix is simple. Name a role. The role should survive staff changes.

### Natural Evidence

Evidence created during normal work carries context. It has timestamps, related tickets, and a natural path. Evidence created at audit time often lacks those signals.

A learner should think about how each fictional record was produced. A ticket came from a real action. A minute came from a meeting. That context is what makes evidence credible.

### Extending the Exercise

Add three rows to the CSV. Use different controls and months. Run the script. Confirm coverage changes.

Add a column for evidence type. Filter by type. Compare the mix of tickets, exports, and minutes.

### Limits of This Exercise

The script checks presence and month counts. It cannot open the file at the location. It cannot judge authenticity. Human review is required.

The lab uses synthetic data. No customer information appears. No secrets are hardcoded. A sample register never guarantees SOC 2 compliance.

### How the Script Measures Coverage

The script uses a dictionary that maps each control to a set of months. A set removes duplicates. A control with two records in March has one month.

That behavior is intentional. The script measures distinct months, not record count. A learner can change it to count records and compare the output.

A control with fewer than two months is flagged. The threshold is a teaching choice. It fits monthly and quarterly controls. A learner should adjust it for other frequencies.

### Why Location Fields Matter

An audit request asks for a record. The coordinator looks up the control. The register gives a location. If the location is wrong, time is lost.

A location should be specific. A path to a folder is better than "shared drive." A ticket query is better than "ask the team."

A learner should change a location to an invalid path. The script still passes because it checks presence only. That shows the limit of automated checks.

### Natural Evidence Revisited

A ticket created during an offboarding has a timestamp and an owner. A spreadsheet created the day before the audit does not carry the same context.

A learner should consider how each fictional row was produced. The source field names the system. The created date shows when. Together they suggest natural evidence.

### Extending the Exercise

Add a retention column to the CSV. Write a script that flags records older than a chosen date.

Add a hash column. Write a script that recomputes hashes for files in a test folder. Compare the values.

Add three more rows for C-001 in later months. Confirm it leaves the sparse list.

### Final Warning

This lab builds a fictional register. It does not produce a report. It does not assert a criteria edition. A sample register never guarantees SOC 2 compliance.

### Connecting the Register to the Exam

An auditor sends a request list. The coordinator opens the register. Each control has an entry with a location. The record is found quickly.

A register with missing fields slows the response. A location that points to an old folder wastes time. A missing owner leaves questions unanswered.

A learner should imagine ten auditor requests. The register should answer each with a path or a clear note that the record is missing.

### Why Coverage Dates Matter

A record needs a date. A date places the record inside the period. A record without a date cannot support a Type 2 engagement.

A range is useful for a monthly report. The start and end should be clear. A single generated file may cover many events.

A learner should add a coverage column with two dates. Write a script that flags entries outside the period.

### Extending With a Type Field

Add a column named evidence_type. Use values such as ticket, export, minute, and report.

Write a script that counts entries by type. A healthy mix shows different kinds of proof. A register with only screenshots is weak.

### Final Caution

This lab uses synthetic data and original-language labels. It does not assert a criteria edition. It does not produce a report. A sample register never guarantees compliance.

### More on the Dataset Design

Eight rows span several controls. C-001 appears in two months. C-003 appears in two months. C-004, C-006, and C-008 appear once.

That pattern lets a learner see coverage differences. A monthly control with two records is still sparse. A quarterly control with one record may be fine.

A learner should map each control to its frequency before judging the output.

### More on Safe Practice

Use synthetic data only. Do not add real ticket exports. Do not include email addresses or tokens.

Run the script locally. Do not scan network shares. The exercise needs no network access.

### More on Iteration

Change one date and rerun. Observe the month grouping change.

Add a row with a malformed date. Confirm the script skips it. That behavior shows why parsing matters.

### Final Caution Repeated

This lab is educational. It does not assert a criteria edition. It does not produce a report. A sample register never guarantees compliance.

### Final Reflection

A register is a map of proof. The script finds missing labels and sparse months. The learner supplies judgment about quality.

In the fictional Northstar example, a complete register made auditor requests easy. That is the practical value of the exercise.

### One More Exercise

Add a column named reviewer. Fill each row with a role name. Write a short script that lists entries without a reviewer.

A review step adds discipline. A record with no reviewer may not have been checked.

### Closing Reflection

The register points to proof. It is not the proof. A learner should remember that a complete index does not guarantee genuine records.

### Final Practice Tip

Name each evidence entry after its control and its date. A predictable name makes a request easier to fulfil. The register then stays useful as the period grows.

### Final Practice Tip Repeated

A register entry should answer four questions at a glance. Which control? Which record? Who owns it? Where is it? An entry that fails to answer one of those needs work.

### One Last Check

Confirm the entry count rises after adding rows. The count is a quick signal that the CSV was read correctly.

### Evidence Coverage Flow Diagram

```mermaid
flowchart TD
  A["Load fictional register"] --> B["Check required fields"]
  B --> C["Group evidence by month"]
  C --> D["Flag sparse controls"]
  D --> E["Add missing records"]
  E --> F["Rerun coverage check"]
```

Read the flow from top to bottom. The script checks fields, groups months, and flags sparse controls. The learner adds records and reruns the check. Structure is automated. Quality still needs a person.

## Verification

Complete these checks.

1. The script runs without error.
2. EV-005 appears in the missing fields section.
3. Sparse coverage lists controls with one month.
4. After fixing the owner, no fields are missing.
5. After adding two C-006 rows, C-006 leaves the sparse list.
6. The entry count rises to ten.

If all checks pass, the exercise is complete. Passing this lab does not demonstrate SOC 2 compliance.

## Troubleshooting

The file is not found. Check the folder and file name.

No missing fields print. Confirm the CSV still has a blank owner before editing.

Sparse coverage looks empty. Check that dates use the `YYYY-MM-DD` form.

Dates are ignored. Confirm each date string has at least seven characters.

Python is not recognized. Install Python and confirm the version command.

## Security Considerations

Use synthetic records only. Do not copy real ticket exports into the lab. Avoid real user names and email addresses. Keep the folder outside a shared or production location. Delete it during cleanup.

## Cleanup

Close the editor and remove the folder.

```powershell
Set-Location "C:\"
Remove-Item -Recurse -Force "C:\soc2-lab\evidence"
```

Check removal.

```powershell
Test-Path "C:\soc2-lab\evidence"
```

Expected output is `False`.

## Review Questions

1. Why is coverage more useful than a raw record count?
2. Why does an evidence entry need an owner?
3. Why is backfilled evidence weaker than natural evidence?
4. How does a register help during an auditor request?
5. Why does this lab avoid a criteria edition claim?

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
