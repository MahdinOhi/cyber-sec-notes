---
title: Control Tracker and Evidence Register
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - python
  - controls
  - evidence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Control Tracker and Evidence Register

> [!info]+ Key idea
>
> A control tracker shows which controls are planned, implemented, and verified. An evidence register shows what proves operation. Together they turn the Statement of Applicability into an auditable working set.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains a local tool in original words. It does not reproduce copyrighted standard text or assert an edition or amendment as verified.

---

## Purpose of the tool

This note provides a Python tool that reads two related registers and checks their consistency. It complements [[33-Statement-of-Applicability]] and [[35-Evidence-Collection-for-ISMS]].

The tool answers four questions.

1. Does every control have an owner and a status?
2. Does every implemented control have evidence?
3. Does every evidence item link to a known control?
4. Which controls are overdue for review?

These are local data quality questions, not ISO requirements.

## Data model

A control record contains the following fields.

- `control_id`: a stable identifier.
- `topic`: a control theme label used for study.
- `title`: a short name.
- `owner`: a named person or role.
- `status`: planned, implemented, verified, or not applicable.
- `risk_ids`: linked risks.
- `review_due`: an ISO 8601 date.

An evidence record contains the following fields.

- `evidence_id`: a stable identifier.
- `control_id`: the control it supports.
- `created`: an ISO 8601 date.
- `location`: a path or reference.
- `status`: draft or approved.

## Prerequisites and installation

- Python 3.9 or newer.
- No third-party packages.
- Two JSON files in the same folder as the script.
- Synthetic or authorized data only.

Save the script as `control_tracker.py`.

## Complete code

```python
import json
from collections import Counter
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
VALID_CONTROL_STATUS = {"planned", "implemented", "verified", "not applicable"}
VALID_EVIDENCE_STATUS = {"draft", "approved"}


def load(path):
    data = json.loads(Path(path).read_text(encoding="utf-8"))
    if not isinstance(data, list):
        raise ValueError(f"{path} must contain a JSON list")
    return data


def check_controls(controls):
    problems = []
    seen = set()
    for item in controls:
        cid = item.get("control_id", "?")
        if cid in seen:
            problems.append((cid, "duplicate control identifier"))
        seen.add(cid)
        if not (item.get("owner") or "").strip():
            problems.append((cid, "no owner"))
        if not (item.get("title") or "").strip():
            problems.append((cid, "no title"))
        if (item.get("status") or "").strip() not in VALID_CONTROL_STATUS:
            problems.append((cid, "unknown status"))
        if (item.get("status") or "").strip() not in {"not applicable"} and not item.get("risk_ids"):
            problems.append((cid, "no linked risk"))
        try:
            due = date.fromisoformat(item.get("review_due", ""))
        except ValueError:
            problems.append((cid, "bad review date"))
            continue
        if (item.get("status") or "").strip() in {"implemented", "verified"} and due < TODAY:
            problems.append((cid, "review overdue"))
    return problems, seen


def check_evidence(evidence, known_controls):
    problems = []
    by_control = Counter()
    for item in evidence:
        eid = item.get("evidence_id", "?")
        cid = (item.get("control_id") or "").strip()
        if cid not in known_controls:
            problems.append((eid, "unknown control " + (cid or "blank")))
        by_control[cid] += 1
        if (item.get("status") or "").strip() not in VALID_EVIDENCE_STATUS:
            problems.append((eid, "unknown evidence status"))
        if not (item.get("location") or "").strip():
            problems.append((eid, "no location"))
        try:
            date.fromisoformat(item.get("created", ""))
        except ValueError:
            problems.append((eid, "bad created date"))
    return problems, by_control


def check_coverage(controls, by_control):
    problems = []
    for item in controls:
        cid = item.get("control_id", "?")
        status = (item.get("status") or "").strip()
        if status in {"implemented", "verified"} and by_control.get(cid, 0) == 0:
            problems.append((cid, "active control has no evidence"))
        if status == "not applicable" and by_control.get(cid, 0) > 0:
            problems.append((cid, "excluded control has evidence"))
    return problems


def main():
    controls = load("controls.json")
    evidence = load("evidence.json")

    control_issues, known = check_controls(controls)
    evidence_issues, by_control = check_evidence(evidence, known)
    coverage_issues = check_coverage(controls, by_control)

    for cid, reason in control_issues + evidence_issues + coverage_issues:
        print(f"{cid}: {reason}")

    counts = Counter((c.get("status") or "?").strip() for c in controls)
    print(f"{len(controls)} controls, {len(evidence)} evidence items, "
          f"{len(control_issues) + len(evidence_issues) + len(coverage_issues)} issues")
    for status, count in sorted(counts.items()):
        print(f"{status}: {count}")


if __name__ == "__main__":
    main()
```

## Sample control data

Save the following as `controls.json`.

```json
[
  {
    "control_id": "C-01",
    "topic": "A.9",
    "title": "Quarterly access review",
    "owner": "IT Operations Lead",
    "status": "implemented",
    "risk_ids": ["R-012", "R-019"],
    "review_due": "2026-12-15"
  },
  {
    "control_id": "C-02",
    "topic": "A.17",
    "title": "Restore test",
    "owner": "Operations Lead",
    "status": "verified",
    "risk_ids": ["R-021"],
    "review_due": "2026-10-01"
  },
  {
    "control_id": "C-03",
    "topic": "A.11",
    "title": "Server room badge control",
    "owner": "",
    "status": "implemented",
    "risk_ids": ["R-030"],
    "review_due": "2027-01-01"
  }
]
```

## Sample evidence data

Save the following as `evidence.json`.

```json
[
  {
    "evidence_id": "E-001",
    "control_id": "C-01",
    "created": "2026-10-05",
    "location": "tickets/ACC-214.pdf",
    "status": "approved"
  },
  {
    "evidence_id": "E-002",
    "control_id": "C-99",
    "created": "2026-10-10",
    "location": "exports/restore.txt",
    "status": "approved"
  }
]
```

## Explanation of the code

`load` reads each JSON file and requires a list. `check_controls` checks identifiers, owners, titles, status, risk links, and review dates. `check_evidence` checks references to known controls, evidence status, location, and creation date. `check_coverage` flags active controls with no evidence and excluded controls that still have evidence.

The status values and date thresholds are local choices. They are not named requirements in a standard. The tool deliberately avoids marking a control effective. Effectiveness needs human evaluation.

## Execution

Run the following command from the folder containing all three files.

```bash
python control_tracker.py
```

Expected output format: one `identifier: reason` line per issue, a count line, then status count lines. With the sample data, C-02 is flagged for an overdue review, C-03 for no owner, E-002 for an unknown control, and C-02 for no evidence.

## Error handling

- A missing file raises `FileNotFoundError`.
- Malformed JSON raises `json.JSONDecodeError`.
- A non-list root raises `ValueError`.
- Bad dates become reported issues rather than crashes.

## Security considerations

- Control and evidence registers reveal coverage gaps. Store them with restricted access.
- Evidence paths may point to sensitive records. Keep the index, not the content, in this file.
- Use synthetic identifiers in learning exercises.
- The script makes no network calls and executes no referenced files.

## Limitations

The tool checks relationships only. It cannot confirm that a linked evidence file exists, that an owner accepts the role, or that a control reduces risk. Add a file existence check for production use, but keep human review for effectiveness. Code validation: `NOT_TESTED` in this vault.

## Testing method

1. Run the tool with the sample files and confirm the listed findings.
2. Add an owner to C-03 and confirm its finding clears.
3. Change E-002 control reference to C-02 and confirm the unknown-control finding clears.
4. Add an evidence item for C-02 and confirm the no-evidence finding clears.
5. Restore the original files.

## Using the output in review

Print the output at a management review or an internal audit preparation meeting. Group findings by owner. Items with no owner should be assigned before any other action. Overdue reviews and active controls without evidence are the next priority.

Keep the output as a dated record. A trend across several reviews shows whether the register is improving.

## Advanced tracker design

A tracker becomes useful when it answers review questions quickly. Keep the following views available.

- Controls by owner, for workload planning.
- Controls by status, for readiness.
- Active controls with no evidence, for audit preparation.
- Excluded controls with evidence, for consistency checks.
- Reviews due in the next thirty days.

Each view is a filter over the same records. Do not maintain separate files. Duplicated registers drift apart.

### Known limitations of the current tool

The script reads two JSON files. It does not check that an evidence path exists. It does not validate hashes. It does not confirm that an owner has accepted the role. These are deliberate limits.

A production tool can add file existence checks and hash verification. Keep those in a separate function with clear output. A user should still review evidence quality.

Purpose: check that evidence files referenced by the register exist.

Prerequisites: Python 3.9. No third-party packages.

Installation: save `evidence.json` as in this note and run the script.

```python
import json
from pathlib import Path

items = json.loads(Path("evidence.json").read_text(encoding="utf-8"))
for item in items:
    eid = item.get("evidence_id", "?")
    location = (item.get("location") or "").strip()
    if not location:
        continue
    if not Path(location).exists():
        print(f"{eid}: missing file {location}")
print(f"checked {len(items)} evidence items")
```

Explanation: the script flags missing files. Expected output is one line per missing file and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: paths reveal structure; restrict output. Limitations: the script does not open file contents. Code validation: `NOT_TESTED`. Testing method: create one referenced file and confirm its line disappears.

## Data model evolution

As the system matures, add fields only when a decision uses them. Useful additions include a control effectiveness rating, a linked incident count, and a next review trigger. Avoid fields that duplicate the risk register. Keep identifiers as the join between registers.

An effectiveness rating must be a local decision. It should not be presented as a standard requirement. Record who assigns it and on what evidence.

## Operating rhythm

Run the checker before internal audit and before management review. Store the output with a date. Assign each issue to an owner. At the next run, compare with the previous output. A shrinking list is a sign of progress.

A growing list can be healthy if the register is becoming more complete. Read the trend with context rather than as a simple pass or fail.

## Failure modes

- Separate registers for different audiences.
- Status updated without evidence.
- Excluded controls carrying evidence.
- Review dates in the past.
- Owner field left blank.
- Script output ignored.

## Where to go next

Read [[33-Statement-of-Applicability]] for selection and [[35-Evidence-Collection-for-ISMS]] for evidence practice. Practice in [[Statement-of-Applicability-Lab]] and [[Internal-Audit-Lab]].

## Summary

This Python tool checks a control tracker and evidence register for structural gaps. It validates owners, statuses, risk links, evidence references, and review dates. It avoids judging effectiveness. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify control guidance manually. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
