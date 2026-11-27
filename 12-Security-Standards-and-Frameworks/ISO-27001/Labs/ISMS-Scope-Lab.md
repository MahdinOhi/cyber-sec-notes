---
title: ISMS Scope Lab
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Beginner
tags:
  - iso-27001
  - lab
  - scope
  - context
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# ISMS Scope Lab

> [!info]+ Key idea
>
> In this lab you define a boundary for a fictional organization, record context inputs, and test the result with a small validator. You work only with synthetic data.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This lab teaches a method in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified.

---

## Lab Title

Defining an ISMS scope and context register for a fictional clinic

## Objective

By the end of this lab you can do the following.

1. State a scope with inclusions, exclusions, and interfaces.
2. Record internal issues, external issues, and interested party needs.
3. Link each need to a risk criterion.
4. Validate a context register with a Python script.
5. Explain why a weak boundary creates blind spots.

## Difficulty

Beginner. No prior audit experience is required. You need to read carefully and follow a method.

## Estimated Duration

90 to 120 minutes. Reading the background note takes about 20 minutes. The written exercise takes about 45 minutes. The script work and verification take about 30 minutes.

## Required Knowledge

Before starting, read the following notes in this category.

- [[01-ISO-and-IEC-Standardization]] for the idea of a standard.
- [[03-ISMS-Fundamentals]] for the system model.
- [[07-Clause-4-Context-of-the-Organization]] for the requirement.
- [[29-ISMS-Scope-and-Context-Analysis]] for the method.

You also need basic file handling in a terminal and the ability to run a Python script. No networking or system administration skill is needed.

## Prerequisites

- Python 3.9 or newer installed on your local machine.
- A text editor.
- A working folder you can write to, such as `D:\labs\iso27001-scope\`.
- Synthetic data only. Do not use real patient, employee, or customer records.
- Permission to run local scripts in your own environment.

This lab runs entirely on your own machine. It makes no network requests and does not modify production systems.

## Environment Setup

Create a working folder and two empty files. Use PowerShell on Windows.

```powershell
New-Item -ItemType Directory -Force -Path "D:\labs\iso27001-scope" | Out-Null
Set-Location "D:\labs\iso27001-scope"
New-Item -ItemType File -Force -Path "context.csv" | Out-Null
New-Item -ItemType File -Force -Path "check_context_lab.py" | Out-Null
Get-ChildItem
```

Expected output is a directory listing showing the two files. If the folder already exists, the commands reuse it without deleting anything.

> [!warning]+ Authorized environment only
>
> Use a lab folder on a machine you own or are authorized to use. Do not place real organizational records in the exercise. The fictional clinic exists only for learning.

## Tools

| Tool | Role in this lab | Installation |
|---|---|---|
| Python 3.9+ | Runs the validator | Install from the official Python site if absent |
| Text editor | Writes the scope and CSV | Any editor works |
| PowerShell or terminal | Creates files and runs Python | Built into Windows |

No third-party Python packages are used. The script imports only `csv`, `datetime`, and `pathlib` from the standard library.

## Dataset or Sample Configuration

The fictional organization is Northwind Clinic. It has two offices, a cloud-hosted appointment system, and paper forms in the second office. It has no own data centre. It uses an out-of-scope accounting service that receives limited appointment data.

Use the following candidate boundaries in your exercise.

| Candidate | Initial guess | Reason to test |
|---|---|---|
| Appointment system | in | Holds patient contact data |
| Two offices | in | Staff and paper records |
| Cloud hosting provider | in as supplier | Hosts in-scope data |
| Marketing website | out | No patient data |
| Accounting service | out with interface | Receives limited data |

Use the following interested parties.

- Patients, who need confidentiality of their records.
- A health regulator, which needs legal compliance.
- Staff, who need clear rules and usable tools.
- The cloud provider, which needs clear contractual duties.

The CSV file you will create has these columns: `id,category,description,source,owner,date,criterion`.

## Step-by-Step Procedure

Follow these steps in order.

1. Read the background notes listed in Required Knowledge.
2. Write a scope statement of one page or less. Include purpose, units, locations, systems, exclusions, interfaces, and an approval line.
3. Apply the three-question test to each candidate boundary. Record in, out, or undecided.
4. Resolve every undecided item by asking whether it handles important information, whether an interested party requires it, or whether exclusion leaves a risk unmanaged.
5. List interfaces between in-scope and out-of-scope elements.
6. Draft seven context records in CSV form. Include at least two internal issues, two external issues, and two interested party needs.
7. Give each record an owner and a source.
8. Link each record to a risk criterion written in plain language.
9. Create the validator script from the Commands and Code section.
10. Run the script and read the output.
11. Fix any reported problems in your CSV, then run the script again.
12. Write a short paragraph explaining one exclusion and one interface.
13. Complete the verification checks in the Verification section.

Keep your scope statement and CSV. They are the evidence for this lab.

## Commands and Code

Create the following CSV content in `context.csv`. It uses synthetic data.

```csv
id,category,description,source,owner,date,criterion
CX-001,external,Health data law applies,statute,Legal Lead,2026-10-01,Disclosure impact
CX-002,internal,Paper forms in second office,interview,Office Manager,2026-11-01,Disclosure impact
CX-003,internal,Small IT team,interview,Operations Lead,2026-10-15,Availability impact
CX-004,external,Reliance on one cloud provider,architecture review,Operations Lead,2026-09-20,Availability impact
CX-005,party need,Patient confidentiality expectation,patient survey,Data Lead,2026-11-01,Disclosure impact
CX-006,party need,Staff need usable access rules,onboarding review,,2026-10-10,Access error impact
CX-007,external,Marketing site holds no patient data,system inventory,Web Lead,2026-11-01,Scope exclusion
```

Create the validator script as `check_context_lab.py`.

```python
import csv
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
MAX_AGE = 365
VALID_CATEGORIES = {"internal", "external", "party need"}

with Path("context.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

problems = []
for row in rows:
    cid = row.get("id", "?")
    category = (row.get("category") or "").strip().lower()
    if category not in VALID_CATEGORIES:
        problems.append(f"{cid}: unknown category")
    for field in ("description", "source", "owner", "criterion"):
        if not (row.get(field) or "").strip():
            problems.append(f"{cid}: missing {field}")
    try:
        recorded = date.fromisoformat(row.get("date", ""))
    except ValueError:
        problems.append(f"{cid}: bad date")
        continue
    if (TODAY - recorded).days > MAX_AGE:
        problems.append(f"{cid}: older than {MAX_AGE} days")

if problems:
    print("\n".join(problems))
else:
    print("context register passes checks")
print(f"checked {len(rows)} records")
```

Run the script.

```powershell
python check_context_lab.py
```

Explanation of the code: the script opens the CSV with `newline=""` so that quoting works across platforms. `csv.DictReader` uses the header row as field names. The loop checks the category against a controlled set, requires four fields, and parses the date. A bad date becomes a reported problem rather than a crash. The 365-day threshold is a local rule chosen for this lab. It is not an ISO requirement.

The sample data produces one problem for CX-006 because the owner field is blank. After you add an owner, the script should report a clean result.

Expected output format before the fix is one problem line followed by `checked 7 records`. After the fix it is `context register passes checks` followed by the count line.

Error handling: a missing file raises `FileNotFoundError`. Create the CSV first. A malformed header produces empty values and several reported problems.

Security considerations: the CSV contains fictional data only. In real work, context registers can name sensitive systems. Store them with restricted access.

Limitations: the script checks shape only. It cannot judge whether a criterion is well designed or whether an exclusion is justified. That judgment is yours.

## Expected Results

You should observe the following.

- A scope statement with clear inclusions and justified exclusions.
- At least one interface record for the accounting service.
- Seven context records with a mix of categories.
- One validator problem before the fix and none after.
- A short written explanation of an exclusion and an interface.

Your scope statement will not match anyone else's exactly. The quality test is whether a reader can decide inclusion for any named system.

## Technical Explanation

Scope defines the boundary of the management system. Context explains the forces that shape it. The two outputs feed risk criteria.

The three-question test works because it connects boundary decisions to consequences. If an item handles important information, excluding it removes that information from assessment. If an interested party requires it, excluding it breaks a commitment. If exclusion leaves a risk unmanaged, the boundary is unsafe.

Interfaces matter because risk crosses boundaries. The accounting service is out of scope, but appointment data crosses into it. That interface needs a control and a supplier duty even though the service itself is excluded. A scope that ignores interfaces creates a gap that is easy to miss.

The context register is a data model. Stable identifiers and controlled categories make it checkable. The Python script enforces only the shape. The important work is the reasoning behind each record.

> [!note]+ Why the script avoids scoring
>
> The validator does not assign points or rank records. A scoring formula is a local technique, not a standard requirement. Keep the tool focused on missing fields and stale dates.

## Verification

Complete all of the following checks.

1. Run `python check_context_lab.py` and confirm the clean output.
2. Read your scope statement and circle every system name. Confirm each appears as in, out, or an interface.
3. Confirm every exclusion has a reason in one sentence.
4. Confirm every context record has an owner and a source.
5. Confirm at least one record links to each of the three properties: confidentiality, integrity, and availability.
6. Explain aloud how one context record becomes a risk criterion.
7. Confirm no real personal data appears in any file.

If any check fails, revise the file and rerun the script.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError` | CSV not in the working folder | Run `Get-ChildItem` and check the path |
| Many missing-field lines | Header names do not match | Use the exact header from this lab |
| Bad date reported | Date not in `YYYY-MM-DD` form | Rewrite the date |
| No problems but data looks wrong | Script checks shape only | Review reasoning manually |
| Python not recognized | Python not on PATH | Install Python and restart the terminal |

## Security Considerations

- Use synthetic data only in this lab.
- Do not copy real contracts, laws, or patient records into the exercise files.
- If you adapt the exercise at work, store the outputs according to your organization's rules.
- Do not publish a real scope statement outside authorized channels. It reveals systems and boundaries.
- The script makes no network calls and reads only the local CSV.

## Cleanup

When you have recorded your results, keep the files for your notes. If you want to reset the lab, remove only the two files you created.

```powershell
Remove-Item -Path "D:\labs\iso27001-scope\context.csv" -ErrorAction SilentlyContinue
Remove-Item -Path "D:\labs\iso27001-scope\check_context_lab.py" -ErrorAction SilentlyContinue
```

Do not delete folders outside `D:\labs\iso27001-scope`. The commands use `-ErrorAction SilentlyContinue` so they are safe to run twice.

### Extended Practice

If you have time, repeat the exercise with a different organization. Choose a small online shop with a warehouse, a payment provider, and a marketing agency. Apply the three-question test to each boundary. Record two interfaces and two exclusions with reasons.

This repetition matters because scope work is context-dependent. A rule that fits a clinic may not fit a shop. The method transfers; the answer does not.

### Optional second validator check

The current script checks field presence. A stronger check verifies that every category has at least one record and that every record links to a criterion. Add the following block to the end of your script and rerun.

```python
from collections import Counter

categories = Counter((r.get("category") or "").strip().lower() for r in rows)
for category in ("internal", "external", "party need"):
    if categories[category] == 0:
        print(f"no context record for {category}")
```

Explanation: the block counts records by category and reports empty categories. The expected result is no output when all three categories are present. Error handling: the `Counter` is built from the same rows already loaded. Security considerations: none beyond the existing file handling. Limitations: a category with one weak record still passes. Code validation: `NOT_TESTED`. Testing method: temporarily delete one category from the CSV and confirm the script reports it.

### Scope negotiation exercise

Scope decisions often involve disagreement. A business unit may want to exclude a system because including it means more work. A security team may want to include everything to avoid blame. Neither position is helpful on its own.

Practice a short negotiation. Take the marketing website in the clinic example. Write the strongest argument for including it. Then write the strongest argument for excluding it. Decide based on the three-question test, not on effort.

Record the decision with its reason. A decision made after weighing both sides is defensible. A decision made to avoid work is not.

### Review trigger practice

Write four triggers that would make you reopen the scope. Use the clinic context. Examples include a new telehealth service, a second cloud provider, a new regulator, and an incident involving an excluded system.

For each trigger, state which document must be updated. The scope statement, context register, asset inventory, risk assessment, and SoA are the usual set. A change that updates only one of them creates inconsistency.

### Discussion prompts

Discuss how a scope boundary affects the audit. An auditor samples from the declared scope. A system left out is not tested. If that system holds important information, the certificate gives false comfort.

Discuss why interested party needs must be linked to criteria. A need that never reaches a criterion has no effect on decisions. It becomes a list entry rather than a driver.

## Review Questions

1. Why is scope defined before the asset inventory?
2. What three questions test a candidate boundary?
3. Why is an interface recorded for an out-of-scope service?
4. What is the difference between an internal issue and an interested party need?
5. How does a context record become a risk criterion?
6. Why does the validator not assign a score?
7. What would be wrong with excluding the marketing website without a reason?
8. How often should the context register be reviewed?

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify implementation guidance manually. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
