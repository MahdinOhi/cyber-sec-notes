---
title: Evidence Register Lab
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - lab
  - evidence
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-137
---

# Evidence Register Lab

> [!info]+ Key idea
>
> In this lab you build a synthetic compliance evidence register, map artifacts to control statements, and write a Python checker that reports stale and missing evidence. You produce a small but realistic audit-readiness artifact.

> [!warning]+ Copyright and scope note
>
> This lab explains PCI DSS concepts in original words. It does not reproduce standard text. Consult official PCI SSC documents for exact requirements.

## Lab Title

Evidence Register Lab: building and checking a PCI DSS evidence inventory.

## Objective

By the end of this lab you will be able to create an evidence register with identifiers, owners, locations, dates, and status, write a control statement in original words, map artifacts to requirement themes, and automate a stale-evidence check with Python. The lab applies [[36-Compliance-Evidence-Inventory]] and supports the validation concepts in [[28-SAQ-ROC-and-AOC]].

## Difficulty

Intermediate. The exercise involves careful record keeping and a short Python script.

## Estimated Duration

Two to three hours. Register design takes about an hour. Scripting and verification take the rest.

## Required Knowledge

- Basic CSV and Markdown editing.
- Familiarity with the idea of a compliance requirement and an evidence artifact.
- Beginning Python, including reading CSV files and comparing dates.
- Understanding that validation method depends on entity role and applicable requirements.

## Prerequisites

- Python 3.9 or newer installed locally.
- A text editor.
- No access to production evidence or cardholder data.
- A folder for synthetic artifacts.

## Environment Setup

Create a folder named `evidence-register-lab`. Inside it create `evidence.csv`, `controls.md`, and `check_evidence.py`. Also create a subfolder named `artifacts` with a few empty text files whose names match identifiers in the register. Work entirely offline.

## Tools

- Python 3.9 or newer.
- A Markdown and CSV editor.
- A terminal or command prompt.
- Optional: a spreadsheet program for viewing the register.

No external packages are needed. The script uses only the Python standard library.

## Dataset or Sample Configuration

Use these synthetic control statements and requirement themes. They are descriptions written for the lab, not quotations from the standard.

| Identifier | Control statement | Theme |
|---|---|---|
| C-01 | Inbound traffic to the CDE is restricted by documented firewall rules. | Network security controls |
| C-02 | Stored account data is rendered unreadable through tokenization. | Protect stored account data |
| C-03 | Access to CDE systems is reviewed by owners on a defined cadence. | Restrict access |
| C-04 | Audit records are collected centrally and reviewed daily. | Log and monitor |
| C-05 | Systems are scanned for vulnerabilities on a recurring schedule. | Test security |
| C-06 | Personnel complete security awareness training annually. | Security policy and program |

### Sample artifact types

For each control, choose a direct artifact. For C-01, use a firewall configuration export with a date. For C-02, use a design note describing tokenization and a key inventory entry. For C-03, use an access review record with reviewer names. For C-04, use a daily review record from the ticket system. For C-05, use a scan report with a finding summary. For C-06, use a training completion report.

Avoid using a policy document as the only evidence for an operational control. A policy proves intent. An export or record shows operation. When both exist, register both and mark the operational artifact as primary.

Create register rows for at least eight artifacts. Include a mix of current, stale, and missing entries. Use dates relative to 2026-11-27 so some are expired and some are valid. Assign each row a stable identifier such as `EV-001`, an owner such as `security-lead`, a location such as `artifacts/firewall-export.txt`, a created date, a valid-through date, and a status.

## Step-by-Step Procedure

1. Write the six control statements in `controls.md` using your own words.
2. Create `evidence.csv` with the columns `evidence_id,control_id,theme,artifact_type,location,owner,created,valid_through,status`.
3. Add at least eight rows. Map each to one or more control identifiers from the table.
4. Make two rows stale by setting `valid_through` before 2026-11-27.
5. Make one row missing by giving it a location that does not exist in the artifacts folder.
6. Write `check_evidence.py` to report stale and missing items.
7. Run the script and record the output in `controls.md` under a heading named `Check Results`.
8. Fix the stale and missing items by updating valid-through dates and creating the missing file.
9. Rerun the script and confirm the problems are gone.
10. Write a short paragraph explaining how the validation method depends on entity role and applicable requirements, and which artifacts in your register would matter most for a service provider.

## Commands and Code

Use this Python checker. It is illustrative and NOT_TESTED.

```python
import csv
from datetime import date
from pathlib import Path

REGISTER = Path("evidence.csv")
TODAY = date(2026, 11, 27)

with REGISTER.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        valid_through = date.fromisoformat(row["valid_through"])
        if valid_through < TODAY:
            print(f"STALE {row['evidence_id']} owner={row['owner']}")
        if not Path(row["location"]).exists():
            print(f"MISSING {row['evidence_id']} location={row['location']}")
```

Purpose: find evidence that has expired or whose referenced artifact is absent. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Execution: run `python check_evidence.py` from the lab folder. Expected output: one `STALE` or `MISSING` line per problem item, or no output when the register is clean. Error handling: malformed dates raise `ValueError`; check the date format if this happens. Security considerations: use only synthetic paths and data. Limitations: the script cannot verify artifact accuracy, only presence and date. Testing method: create one stale and one missing row and confirm both are reported, then fix them and confirm clean output.

## Expected Results

The first run prints at least three lines: two stale items and one missing artifact. The register shows a mix of evidence families: a firewall export for C-01, a tokenization design note for C-02, an access review record for C-03, a log review record for C-04, a scan report for C-05, and a training record for C-06.

After remediation, the second run prints nothing. `controls.md` contains the original output and the clean output with dates. The short paragraph explains that a merchant using a hosted payment page and a service provider that stores card data face different validation paths, and that the applicable requirements determine which evidence is needed.

### What a good register looks like

A good register has no blank owner cells, no dates in ambiguous formats, and no paths that point to personal folders. Each identifier is unique and stable. Each control identifier in `controls.md` appears in at least one row. If a control has no evidence, that is a gap to record rather than a row to omit.

The status field should not be left blank. Use values such as current, stale, missing, or not applicable. If a row is not applicable, write a reason. An assessor will ask why no evidence exists for a theme, and a documented reason is a better answer than silence.

## Technical Explanation

An evidence register is a control system for evidence. Each row makes a claim: this artifact supports this control, it is owned by this person, and it is valid until this date. Without the owner and date fields, the register is only a list of files. With them, it becomes a tool for finding gaps.

Separating accuracy from currency is important. The Python script checks presence and dates. It cannot tell whether a firewall export actually matches the live device. That requires human verification, recorded in a last-verified field in a fuller register. Automation handles the mechanical check; people handle judgement.

Validation method depends on entity role and applicable requirements. A merchant that outsources all card handling may need only a short self-assessment and a small set of artifacts. A service provider that stores card data for others faces a broader assessment and must evidence more controls. The register should be built from the applicable requirements for the entity, not copied from another organization.

### Why the checker is deliberately limited

The checker reports stale dates and missing files. It does not open artifacts, verify their contents, or confirm that a firewall export matches the live device. Those checks require human review. A tool that claimed to verify accuracy from a CSV would be misleading.

Extend the register with a `last_verified` field and a verifier name if you want to model human verification. Add a check that lists items not verified in the last ninety days. This small extension teaches an important lesson: automation covers mechanical properties, while governance covers trust.

## Verification

Verify the lab with five checks.

1. Every control identifier in `controls.md` has at least one evidence row.
2. Every evidence row has a valid-through date in ISO format.
3. The first script run reported the deliberate problems.
4. The second script run produced no output.
5. The written paragraph mentions role, level, and applicable requirements without quoting the standard.

Ask a partner to use the register to answer a question such as "show me the evidence for daily log review." If they can find it in under a minute, the index works.

### Extension exercise

Add three more rows to the register: a segmentation test report, a penetration test report, and a vendor attestation. Give each a different valid-through period. Run the checker and confirm it handles all three. Then add a control statement for each in `controls.md` and verify that every new row maps to one of them.

This extension models a realistic assessment pack. It also demonstrates that evidence families have different currency rules. A segmentation test report may be valid for months, while an access review record may need quarterly refresh.

## Troubleshooting

- If a date error appears, confirm dates use the YYYY-MM-DD format.
- If the script reports every row as missing, check that you ran it from the lab folder.
- If a row seems unmapped, add a control identifier or remove the row.
- If the output is empty on the first run, confirm two valid-through dates are before 2026-11-27.

## Security Considerations

Use synthetic artifacts only. Do not register real evidence paths or copy real reports into the lab. Do not include cardholder data in any artifact. Keep the register local and treat it as a model of sensitive architecture information.

## Cleanup

Delete or archive the lab folder when finished. If you published any files to a shared location, remove them. Do not merge the synthetic register into a production compliance workspace.

## Review Questions

1. Why does an evidence row need a valid-through date?
2. What can the Python script verify, and what can it not verify?
3. How does the entity's role affect which artifacts matter?
4. Why should failed scan reports be retained?
5. What would you add to the register to support human verification?

### Model answers

A valid-through date tells the reader whether an artifact still reflects the current environment. A policy and a scan report age at different rates, so one date cannot serve both.

The checker verifies that a referenced path exists and that the date has not passed. It cannot verify accuracy. A firewall export may exist and be current in date but describe an old rule set.

A merchant using a hosted payment page may need only a short self-assessment. A service provider that stores card data for others faces broader validation. The applicable requirements determine the evidence needed.

Failed scan reports show discovery and remediation. Keeping only a passing report hides the work that produced it and weakens the evidence.

Add a last-verified field and a verifier name. Add a check that lists items not verified within a defined period. This models the human judgement that a script cannot supply.

### Why the lab matters

Evidence registers fail in predictable ways. Owners are missing, dates are stale, paths break, and failed reports disappear. A small script catches the mechanical failures. The discipline of assigning owners and verification dates catches the rest. Practising both in a synthetic lab builds the habit needed for a real assessment.

### Closing reflection

An evidence register is only useful if someone maintains it between assessments. The lab shows a simple cycle: register the artifact, set a date, check it, fix the gap, and check again. Repeat that cycle each month and assessment preparation becomes a review of existing records rather than a search.

The register also teaches an important distinction. Presence is not accuracy. A file can exist with a valid date and still describe the wrong environment. Human verification closes that gap. Record who verified an artifact and when. Over time the verification history becomes evidence of a controlled process.

Finally, remember that validation method depends on entity role and applicable requirements. A register copied from a different organization will contain the wrong evidence. Build it from the requirements that apply to your own scope and role.

### Optional extension with a status summary

Add a small script that counts rows by status and prints a summary such as `current: 6 stale: 2 missing: 1`. Use a dictionary to collect counts. Run it before and after remediation and record both outputs. This teaches a useful reporting habit: a single summary number is easier for a manager to act on than a list of individual rows.

As a second extension, add a `control_id` column to the checker and report which controls have no current evidence. This turns the tool from a date checker into a simple readiness indicator. Keep the extensions small so the script stays readable and easy to verify.

### Final reflection

Notice how much of the lab is about consistency rather than complex code. Stable identifiers, fixed date formats, named owners, and controlled paths matter more than advanced programming. A register with simple fields that everyone follows is more useful than a sophisticated tool with inconsistent data.

Before you close the lab, read the register as if you were a new assessor. Can you find each artifact without asking anyone? Are the dates unambiguous? Does each row name a person? If not, fix the register now. The habit of reading your own evidence cold is one of the best preparation techniques available. It reveals gaps that are invisible to the person who built the register, because that person fills in missing context without noticing, while a fresh reader cannot fill it in for them.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-137, Information Security Continuous Monitoring](https://csrc.nist.gov/pubs/sp/800/137/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC validation resources](https://www.pcisecuritystandards.org/merchants/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
