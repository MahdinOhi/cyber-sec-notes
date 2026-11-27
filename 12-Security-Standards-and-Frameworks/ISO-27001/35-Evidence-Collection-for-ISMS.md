---
title: Evidence Collection for ISMS
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - evidence
  - audit
  - records
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Evidence Collection for ISMS

> [!info]+ Key idea
>
> Evidence is proof that a control operated. Good evidence is created during normal work, linked to a control, dated, and kept in a controlled place. Templates alone prove nothing.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains practice in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified.

---

## Purpose of this note

This note turns the idea of evidence into a collection method. It complements [[10-Clause-7-Support]] and [[12-Clause-9-Performance-Evaluation]]. It provides an evidence register example and an audit checklist.

## What counts as evidence

Evidence is information that shows a control happened. It can be a record, an export, a ticket, a signed review, a test result, or an observation captured during an audit.

Evidence is stronger when it has the following properties.

- A date, preferably in a consistent format.
- A performer or reviewer with a name or identifier.
- A scope, such as which systems or accounts were reviewed.
- An outcome, such as pass, fail, or exception.
- A link to the control it supports.
- A source that can be checked, such as a system export.
- Integrity protection, such as restricted access or a hash.

A screenshot of a setting without a date is weak. A dated configuration export with a reviewer name is stronger. A statement that a control was followed, with no record, is not evidence.

## Evidence lifecycle

1. Identify the evidence a control needs before implementing it.
2. Decide who creates it and when.
3. Define where it is stored and for how long.
4. Create it as part of the work.
5. Link it to the control and risk identifiers.
6. Protect it from change.
7. Review it for completeness.
8. Sample it during audit.
9. Dispose of it according to retention rules.

Step 1 is often missed. Teams implement a control and only later discover they cannot prove it. Design the evidence with the control.

## Evidence register fields

An evidence register contains the following fields.

- Evidence identifier.
- Control identifier.
- Title or description.
- Type, such as export, ticket, report, or record.
- Created date and performer.
- Period covered.
- Location or file path.
- Integrity reference, such as a hash.
- Status, such as draft, approved, or superseded.
- Review date.

Keep the register itself controlled. It reveals which controls have evidence and which do not.

## Python example: evidence register checker

Purpose: find evidence records with missing links, missing dates, or problems that an auditor would flag.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `datetime`, `pathlib`).

Installation: save data as `evidence.json` and the script as `evidence_register.py`.

```json
[
  {
    "evidence_id": "E-001",
    "control_id": "C-01",
    "title": "Privileged access review Q3",
    "type": "ticket",
    "created": "2026-10-05",
    "performer": "Analyst A",
    "period": "2026-07-01 to 2026-09-30",
    "location": "tickets/ACC-214.pdf",
    "hash": "b7f1...",
    "status": "approved"
  },
  {
    "evidence_id": "E-002",
    "control_id": "",
    "title": "Firewall export",
    "type": "export",
    "created": "",
    "performer": "Engineer B",
    "period": "2026-10-01",
    "location": "exports/fw.txt",
    "hash": "",
    "status": "draft"
  }
]
```

```python
import json
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
VALID_TYPES = {"ticket", "export", "report", "record", "test result"}
VALID_STATUS = {"draft", "approved", "superseded"}


def load(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))


def check(records):
    problems = []
    for item in records:
        eid = item.get("evidence_id", "?")
        for field in ("control_id", "title", "performer", "period", "location"):
            if not (item.get(field) or "").strip():
                problems.append((eid, "missing " + field))
        if (item.get("type") or "").strip() not in VALID_TYPES:
            problems.append((eid, "unknown type"))
        if (item.get("status") or "").strip() not in VALID_STATUS:
            problems.append((eid, "unknown status"))
        raw = (item.get("created") or "").strip()
        if not raw:
            problems.append((eid, "no created date"))
            continue
        try:
            created = date.fromisoformat(raw)
        except ValueError:
            problems.append((eid, "bad created date"))
            continue
        if created > TODAY:
            problems.append((eid, "future created date"))
        if (item.get("status") or "").strip() == "approved" and not (item.get("hash") or "").strip():
            problems.append((eid, "approved evidence has no integrity reference"))
    return problems


if __name__ == "__main__":
    records = load("evidence.json")
    issues = check(records)
    for eid, reason in issues:
        print(f"{eid}: {reason}")
    print(f"{len(records)} evidence items, {len(issues)} issues")
```

Explanation: the script requires core fields, controlled values, a valid creation date, and an integrity reference for approved evidence. The integrity rule is a local practice choice, not an ISO requirement.

Execution: run `python evidence_register.py` from the folder containing `evidence.json`.

Expected output format: one `evidence_id: reason` line per issue, then a count line. The sample flags E-002 for no control link, no date, unknown status, and missing hash.

Error handling: malformed JSON raises `json.JSONDecodeError`. Bad dates become reported issues.

Security considerations: evidence paths may reveal internal systems. Restrict access to the register.

Limitations: the script cannot verify that the referenced file exists or that the evidence is credible. Add a file existence check for production use. Code validation: `NOT_TESTED` in this vault.

Testing method: complete E-002 fields and confirm the findings disappear.

## Sampling for audit

Auditors sample rather than examine everything. A sample should be representative across time and scope. Useful sampling rules include the following.

- Pick records from different months, not one cluster.
- Include both routine and exception cases.
- Include more samples for higher-risk controls.
- Record the selection method so it can be repeated.

An organization can use the same approach for self-audit. Select five access reviews across a year and check each for date, reviewer, scope, decision, and follow-up.

## Audit checklist

Use the following checklist when preparing evidence for an internal audit. It is a learning aid, not an official audit form.

1. Confirm the scope and the audit criteria.
2. List the controls selected in the Statement of Applicability.
3. For each control, identify the expected evidence.
4. Confirm the control owner is named.
5. Select samples across time.
6. Check each sample for date, performer, scope, and outcome.
7. Trace the control to a risk identifier.
8. Trace the risk to the treatment decision.
9. Check that exceptions have actions and closure.
10. Record observations with evidence references.
11. Raise nonconformities against a stated criterion.
12. Report findings and assign actions.
13. Verify closure after implementation.

A useful addition is a column for the question asked and the answer received in interviews. Interviews often reveal gaps that records do not.

## Common evidence problems

- Evidence created only before an audit.
- No link to a control identifier.
- Records without dates or performers.
- Evidence stored in a personal folder.
- Superseded versions still in use.
- Aggregated numbers with no source data.
- Screenshots that cannot be verified.
- Exceptions recorded but never closed.

## Advanced evidence design

Evidence should be designed before the control operates. Ask what a reviewer would need to see to believe the control ran. Then make the work produce that record automatically.

A good evidence item has a stable identifier, a date, a performer, a scope, an outcome, and a link to the control. It should be possible to read it without asking the author for explanation.

Raw data and interpretation should be separate. A configuration export is raw data. A reviewer's conclusion is interpretation. Store both, but label them. An auditor may want to check the conclusion against the raw data.

### Evidence completeness check

Purpose: find evidence items with missing core fields.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `evidence_items.json` and script as `check_evidence_items.py`.

```json
[
  {"id": "E-001", "control": "C-01", "date": "2026-10-05", "performer": "Analyst A", "scope": "Privileged accounts", "outcome": "2 exceptions"},
  {"id": "E-002", "control": "C-02", "date": "", "performer": "", "scope": "", "outcome": ""}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("evidence_items.json").read_text(encoding="utf-8"))
for item in items:
    eid = item.get("id", "?")
    for field in ("control", "date", "performer", "scope", "outcome"):
        if not (item.get(field) or "").strip():
            print(f"{eid}: missing {field}")
print(f"checked {len(items)} items")
```

Explanation: the script requires five core fields. Expected output is one line per gap and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: evidence metadata may reveal control coverage; restrict it. Limitations: the script does not confirm that a referenced file exists. Code validation: `NOT_TESTED`. Testing method: complete E-002 and confirm findings clear.

## Sampling theory for beginners

An auditor samples because examining everything is expensive. A good sample is representative. It covers different time periods, different parts of the scope, and both normal and exceptional cases.

A sample of one is an example, not evidence of a pattern. A sample of five across a year gives a reasonable view for a small control. The organization can use the same approach for self-audit.

Record the sampling method. If an auditor asks how you chose the records, a clear answer builds confidence. A vague answer suggests the samples were chosen to pass.

## Retention and integrity

Retention rules should be written for each evidence type. A short retention period saves space but may lose proof. A long period preserves proof but increases privacy and storage duties. The rule is a local decision shaped by law and contract.

Integrity protection prevents quiet change. Restrict write access. Use hashes for important records. Keep a version history. An evidence item that can be edited without trace is weak.

## Failure modes

- Evidence created only before an audit.
- No link to a control.
- Records without dates or performers.
- Personal storage locations.
- Superseded versions still used.
- Aggregated numbers with no source data.
- Exceptions recorded but never closed.

## Where to go next

Read [[39-Control-Tracker-and-Evidence-Register]] for the combined tracker, [[36-Internal-Audit-and-Management-Review]] for audit practice, and [[12-Clause-9-Performance-Evaluation]] for the requirement. Practice in [[Internal-Audit-Lab]].

## Summary

Evidence proves that controls operated. Good evidence is created during work, dated, linked, and controlled. An evidence register plus a Python checker can catch structural gaps. An audit checklist turns records into repeatable sampling. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify audit guidance manually. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
