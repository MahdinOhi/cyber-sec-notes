---
title: Risk Register Script
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - python
  - risk-register
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Risk Register Script

> [!info]+ Key idea
>
> A risk register script checks structure, tracks treatment progress, and produces a review list. It does not decide what risk is acceptable. That decision stays with authorized people.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains a local tool in original words. No scoring formula is presented as an ISO requirement.

---

## Purpose of the script

This note provides a complete Python tool for maintaining a simple risk register. It complements [[31-Risk-Identification-and-Analysis]] and [[32-Risk-Evaluation-and-Treatment]].

The tool performs four jobs.

1. Load risk records from a JSON file.
2. Validate required fields and controlled values.
3. Report treatments that are overdue or unverified.
4. Produce a summary by impact, likelihood, owner, and treatment status.

The tool does not compute a risk score or rank risks. The organization's approved criteria decide significance. This is a deliberate design choice.

## Prerequisites and installation

- Python 3.9 or newer.
- No third-party packages.
- A folder containing the script and the data file.
- Synthetic or authorized data only.

Save the script as `risk_register.py`. No installation command is needed beyond having Python available.

## Data model

Each risk record contains the following fields.

- `risk_id`: a stable identifier.
- `asset_id`: the affected asset.
- `property`: confidentiality, integrity, or availability.
- `threat`: a specific threat description.
- `vulnerability`: the weakness that enables the threat.
- `impact`: minor, serious, or severe.
- `likelihood`: rare, possible, or likely.
- `owner`: a named person or role.
- `treatment`: modify, avoid, share, retain, or blank.
- `due`: an ISO 8601 date.
- `status`: planned, in progress, implemented, verified, or accepted.
- `evidence`: a list of evidence identifiers.
- `reviewed`: an ISO 8601 date.

## Complete code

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


def load(path):
    data = json.loads(Path(path).read_text(encoding="utf-8"))
    if not isinstance(data, list):
        raise ValueError("risk register must be a JSON list")
    return data


def parse_date(value, label, rid, issues):
    try:
        return date.fromisoformat(value)
    except (TypeError, ValueError):
        issues.append((rid, "bad " + label))
        return None


def validate(records):
    issues = []
    identifiers = set()
    for record in records:
        rid = record.get("risk_id", "?")

        if rid in identifiers:
            issues.append((rid, "duplicate identifier"))
        identifiers.add(rid)

        for field in ("asset_id", "threat", "vulnerability", "owner"):
            if not (record.get(field) or "").strip():
                issues.append((rid, "missing " + field))

        if (record.get("property") or "").strip().lower() not in PROPERTIES:
            issues.append((rid, "unknown property"))
        if (record.get("impact") or "").strip().lower() not in IMPACTS:
            issues.append((rid, "unknown impact"))
        if (record.get("likelihood") or "").strip().lower() not in LIKELIHOODS:
            issues.append((rid, "unknown likelihood"))
        if (record.get("treatment") or "").strip().lower() not in TREATMENTS:
            issues.append((rid, "unknown treatment"))

        status = (record.get("status") or "").strip().lower()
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


def summarize(records):
    return {
        "impact": Counter(r.get("impact", "?") for r in records),
        "likelihood": Counter(r.get("likelihood", "?") for r in records),
        "property": Counter(r.get("property", "?") for r in records),
        "owner": Counter(r.get("owner", "?") for r in records),
        "treatment": Counter((r.get("treatment") or "none") for r in records),
        "status": Counter(r.get("status", "?") for r in records),
    }


def print_summary(summary):
    for name, counter in summary.items():
        parts = [f"{key}={value}" for key, value in sorted(counter.items())]
        print(f"{name}: " + ", ".join(parts))


def main():
    records = load("risk_register.json")
    issues = validate(records)
    for rid, reason in issues:
        print(f"{rid}: {reason}")
    print(f"{len(records)} risks, {len(issues)} data issues")
    print_summary(summarize(records))


if __name__ == "__main__":
    main()
```

## Sample data

Save the following as `risk_register.json`.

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
  }
]
```

## Explanation of the code

`load` reads the JSON file and rejects a non-list root. `parse_date` converts an ISO date and returns `None` on failure while adding an issue. `validate` checks identifiers, required fields, controlled values, overdue active treatments, evidence for implemented work, and review age.

The 365-day review threshold and the controlled value lists are local rules chosen for this exercise. They are not ISO requirements. `ACTIVE` defines which statuses still need a due date. `summarize` counts declared values; it does not calculate risk.

## Execution

Run the following command from the folder containing both files.

```bash
python risk_register.py
```

Expected output format: one `risk_id: reason` line per issue, a count line, then six summary lines. With the sample data, R-002 is reported as overdue because its due date has passed and its status is still planned.

## Error handling

- A missing file raises `FileNotFoundError`. Create `risk_register.json` first.
- Malformed JSON raises `json.JSONDecodeError`. Check commas and quotes.
- A non-list root raises `ValueError`.
- Bad dates become reported issues rather than crashes.

## Security considerations

- A risk register describes weaknesses. Store it with restricted access.
- Use synthetic data for learning.
- Do not include credentials, personal secrets, or live system identifiers in a practice file.
- The script reads local files only and makes no network calls.

## Limitations

The tool checks data shape and dates. It cannot judge whether an impact level is correct, whether a control is suitable, or whether evidence is credible. It does not implement risk criteria. Those remain human decisions recorded in the approved method. Code validation: `NOT_TESTED` in this vault; run locally before use.

## Testing method

1. Run the script with the sample data and confirm R-002 is flagged as overdue.
2. Change R-002 status to `verified` and add an evidence identifier. Confirm the overdue and evidence findings clear.
3. Add a duplicate risk identifier. Confirm the duplicate is reported.
4. Set an invalid impact value. Confirm it is reported.
5. Restore the original file.

## Extending the tool safely

Useful extensions include exporting a CSV for management review, counting risks by owner, and listing items due in the next thirty days. Avoid adding a numeric score unless the organization has an approved method. If a method exists, implement it in a separate function with the criteria in a controlled file, and label the score as a local decision.

## Advanced tool design

A register tool should make bad data visible without pretending to make decisions. The separation is important. The tool checks structure and dates; people decide significance and acceptance.

### Extending the register safely

Useful extensions include the following.

- Export a CSV view for management review.
- List treatments due in the next thirty days.
- Count risks by owner for workload planning.
- Detect evidence references that point to missing files.
- Keep dated snapshots of the register.

Each extension should avoid scoring. If the organization has an approved method, place it in a separate module with the criteria in a controlled file. Label any result as a local decision.

Purpose: find evidence references that do not exist.

Prerequisites: Python 3.9. No third-party packages.

Installation: save records in `risk_register.json` and the script as `check_evidence_files.py`.

```python
import json
from pathlib import Path

records = json.loads(Path("risk_register.json").read_text(encoding="utf-8"))
for record in records:
    rid = record.get("risk_id", "?")
    for ref in record.get("evidence", []):
        if not Path(ref).exists():
            print(f"{rid}: missing evidence {ref}")
print(f"checked {len(records)} risks")
```

Explanation: the script checks each evidence path on disk. Expected output is one line per missing file and a count. Error handling: a malformed JSON raises `json.JSONDecodeError`. Security considerations: evidence references may reveal internal locations; restrict output. Limitations: the script does not validate content. Code validation: `NOT_TESTED`. Testing method: create one referenced file and confirm its line disappears.

## Data quality rules

A register tool should enforce the shape that review depends on.

- Unique identifiers prevent double counting.
- Required fields prevent ambiguous records.
- Controlled values keep summaries readable.
- Dates in one format allow comparison.
- Evidence requirements for implemented work prevent unsupported claims.

Anything beyond these rules should be added only when a real decision uses it. A field nobody reads is maintenance cost.

## Operating cadence

Run the tool at a fixed point in the cycle. Before management review is a good choice. Keep the output as a dated record. A trend across reviews shows whether data quality is improving.

Assign an owner to the register itself. The owner does not need to fix every issue. They need to route issues to the right people.

## Failure modes in automation

- The script computes a score and users treat it as truth.
- Controlled values drift as teams add new labels.
- Evidence paths are relative to a different folder.
- Snapshots are not dated.
- Output is not kept, so no trend can be seen.

## Where to go next

Read [[31-Risk-Identification-and-Analysis]], [[32-Risk-Evaluation-and-Treatment]], and [[39-Control-Tracker-and-Evidence-Register]]. Practice in [[Risk-Register-Lab]] and [[Risk-Assessment-Lab]].

## Summary

This Python tool loads a risk register, validates structure, flags overdue and unverified treatments, and summarizes declared values. It intentionally avoids scoring. Risk acceptance remains with authorized owners. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify risk guidance manually. Accessed 2026-11-27.
- [NIST Risk Management Framework information](https://csrc.nist.gov/projects/risk-management) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
