---
title: Asset Inventory for ISMS
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - assets
  - inventory
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Asset Inventory for ISMS

> [!info]+ Key idea
>
> An ISMS asset inventory links information and supporting assets to owners, classification, and risks. It is a working register, not a one-time list. A Python validator can keep its basic shape honest.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains practice in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified.

---

## Purpose of this note

This note builds on [[18-A.8-Asset-Management]]. It gives a practical method for constructing and maintaining the inventory and provides a Python example. It avoids repeating the theme theory.

## What to include

An ISMS inventory serves risk assessment. It should cover information assets and the things that support them.

Information assets include databases, document sets, customer records, designs, and knowledge held by people. Supporting assets include servers, endpoints, network devices, applications, cloud services, and facilities.

A minimal record contains the following fields.

- Asset identifier, stable and unique.
- Name and short description.
- Type, such as information, software, hardware, service, or facility.
- Owner, a named person or defined role.
- Location or hosting environment.
- Classification label.
- Status, such as active, retired, or planned.
- In-scope flag.
- Linked risk identifiers.
- Last reviewed date.

Add more fields only if they will be used. A register with thirty empty columns is worse than one with ten useful ones.

## Building the inventory

1. Start with the scope from [[29-ISMS-Scope-and-Context-Analysis]].
2. Collect existing lists from IT, procurement, HR, and facilities.
3. Add information assets from data flow descriptions and interviews.
4. Assign an owner to each item.
5. Apply a classification label.
6. Mark in-scope status.
7. Link each asset to risk records.
8. Review against discovery data and update.

Step 4 is often the hardest. Ownership should sit with the person who decides access and accepts risk, not necessarily the person who administers the system.

## Classification

Classification drives downstream controls. A simple four-level scheme is enough for many organizations.

| Level | Meaning | Typical handling |
|---|---|---|
| Public | Approved for anyone | No special restriction |
| Internal | For staff and authorized partners | Access on request |
| Confidential | Limited business need | Access approval, encryption in transit |
| Restricted | Serious harm if disclosed | Strict access, encryption at rest, logged access |

These labels are examples. The organization chooses its own scheme and defines the handling rules. The Python example below accepts any labels but warns when a field is blank.

## Maintaining accuracy

Inventories decay. New cloud services appear without approval. Devices retire without a status change. Owners move role.

Practical maintenance includes the following.

- Require an inventory entry before a new system goes live.
- Trigger updates from procurement and onboarding.
- Reconcile quarterly with discovery tools.
- Flag records with no owner or old review dates.
- Keep retired records for history but mark status clearly.

## Worked example: clinic inventory

Northwind Clinic records the appointment database as an information asset with a Data Lead owner, restricted classification, and a link to risks about disclosure and availability. The cloud hosting service is a service asset with an Operations Lead owner and internal classification. Paper forms in the second office are an information asset with an Office Manager owner and confidential classification.

The marketing website is recorded as out of scope with a note. The accounting service is out of scope but has an interface record. This prevents an auditor from assuming it was forgotten.

## Python example: asset inventory validator

This example builds an inventory from a JSON file and reports data quality problems. It is a learning tool, not an audit system.

Purpose: find asset records with missing owners, unknown classifications, stale reviews, or no risk link.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `datetime`, `pathlib`).

Installation: save the data as `assets.json` and the script as `asset_inventory.py`. No installation step beyond Python is needed.

```json
[
  {
    "asset_id": "A-001",
    "name": "Appointment database",
    "type": "information",
    "owner": "Data Lead",
    "classification": "restricted",
    "status": "active",
    "in_scope": true,
    "risk_ids": ["R-001", "R-004"],
    "last_reviewed": "2026-10-15"
  },
  {
    "asset_id": "A-002",
    "name": "Legacy laptop",
    "type": "hardware",
    "owner": "",
    "classification": "internal",
    "status": "retired",
    "in_scope": false,
    "risk_ids": [],
    "last_reviewed": "2025-02-01"
  },
  {
    "asset_id": "A-003",
    "name": "Cloud hosting",
    "type": "service",
    "owner": "Operations Lead",
    "classification": "internal",
    "status": "active",
    "in_scope": true,
    "risk_ids": ["R-004"],
    "last_reviewed": "2026-11-01"
  }
]
```

```python
import json
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
MAX_AGE_DAYS = 365
KNOWN_TYPES = {"information", "software", "hardware", "service", "facility"}
KNOWN_CLASSIFICATIONS = {"public", "internal", "confidential", "restricted"}


def load(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))


def validate(records):
    problems = []
    seen = set()
    for asset in records:
        aid = asset.get("asset_id", "?")
        if aid in seen:
            problems.append((aid, "duplicate identifier"))
        seen.add(aid)

        if not (asset.get("owner") or "").strip():
            problems.append((aid, "no owner"))

        atype = (asset.get("type") or "").strip().lower()
        if atype not in KNOWN_TYPES:
            problems.append((aid, "unknown type"))

        classification = (asset.get("classification") or "").strip().lower()
        if classification not in KNOWN_CLASSIFICATIONS:
            problems.append((aid, "unknown classification"))

        status = (asset.get("status") or "").strip().lower()
        if status not in {"active", "retired", "planned"}:
            problems.append((aid, "unknown status"))

        if asset.get("in_scope") and not asset.get("risk_ids"):
            problems.append((aid, "in scope but no risk link"))

        raw = (asset.get("last_reviewed") or "").strip()
        if not raw:
            problems.append((aid, "no review date"))
            continue
        try:
            reviewed = date.fromisoformat(raw)
        except ValueError:
            problems.append((aid, "bad review date"))
            continue
        if (TODAY - reviewed).days > MAX_AGE_DAYS:
            problems.append((aid, "review older than one year"))
    return problems


def summarize(records):
    counts = {}
    for asset in records:
        key = (asset.get("type", "?"), asset.get("classification", "?"))
        counts[key] = counts.get(key, 0) + 1
    return counts


if __name__ == "__main__":
    inventory = load("assets.json")
    issues = validate(inventory)
    for aid, reason in issues:
        print(f"{aid}: {reason}")
    print(f"{len(inventory)} assets, {len(issues)} data issues")
    for (atype, classification), count in sorted(summarize(inventory).items()):
        print(f"{atype}/{classification}: {count}")
```

Explanation: `load` reads the JSON file. `validate` checks identifiers, owners, controlled values, risk links for in-scope assets, and review age. The 365-day threshold and the controlled value lists are local rules chosen for this exercise. They are not ISO requirements. `summarize` counts assets by type and classification to show coverage.

Execution: run `python asset_inventory.py` from the folder containing `assets.json`.

Expected output format: one `asset_id: reason` line per issue, then a count line, then one `type/classification: count` line per group. With the sample data, A-002 is flagged for no owner, no risk link, and an old review; A-002 is retired and out of scope, so the risk link rule does not fire.

Error handling: malformed JSON raises `json.JSONDecodeError`. A missing file raises `FileNotFoundError`. Bad dates become reported issues rather than crashes.

Security considerations: an inventory reveals systems and owners. Store it in a controlled location. Do not put credentials or secrets in inventory fields.

Limitations: the script cannot discover unrecorded assets or judge ownership correctness. Pair it with discovery tools and interviews. Code validation: `NOT_TESTED` in this vault; run it locally before use.

Testing method: add a duplicate identifier and a blank classification. Confirm both are reported. Then restore the file.

## Linking assets to risk

Each in-scope asset should appear in at least one risk record. The link can be a risk identifier stored on the asset, or an asset identifier stored on the risk. Keep one direction authoritative to avoid drift.

A useful check counts in-scope assets with no risk link. Those assets are unassessed. They may be harmless, but the absence should be deliberate and recorded.

## Audit perspective

An auditor may ask for a specific asset and trace it to an owner, a classification, a risk, and controls. If the inventory cannot support that trace, it is not serving the system.

Common findings include unowned assets, retired assets still marked active, and cloud services missing from the register. The validator above catches the first two if the data is entered.

## Advanced inventory operations

An inventory is a system of record. Like any system of record, it needs an update path. Three triggers cover most changes: procurement, development, and departure.

Procurement should create an inventory entry before a service goes live. Development should register a new application before production release. Departure should transfer ownership of every asset held by the person leaving. These triggers are easier to enforce than a quarterly cleanup.

A reconciliation should follow a different path. Discovery tools show what exists; the inventory shows what is known. Differences are questions, not automatic corrections. A printer found by a scan may be intentionally unmanaged. A server missing from a scan may be in a segment the scanner cannot reach.

### Inventory versioning

An inventory changes over time. Keep dated snapshots so an auditor can reconstruct which assets existed at a review date. A simple approach copies the file into a dated folder at each quarterly review.

Purpose: list inventory files that lack a date in the name.

Prerequisites: Python 3.9. No third-party packages.

Installation: create a folder of copies named `assets-2026-11-27.json` and run the script below.

```python
from datetime import date
from pathlib import Path

for path in sorted(Path("snapshots").glob("*.json")):
    try:
        date.fromisoformat(path.stem.replace("assets-", ""))
    except ValueError:
        print(f"{path.name}: not a dated snapshot")
print(f"checked {len(list(Path('snapshots').glob('*.json')))} snapshots")
```

Explanation: the script validates that each snapshot name contains an ISO date. Expected output is one line per badly named file and a count. Error handling: a missing folder produces an empty list, so create it first. Security considerations: snapshots contain asset data; restrict access. Limitations: the script does not compare snapshot contents. Code validation: `NOT_TESTED`. Testing method: add a badly named file and confirm it is reported.

## Ownership transfer

Ownership is the most fragile field. People change roles and owners disappear. A transfer checklist should include assets, risks, controls, recurring tasks, and evidence. The departing person confirms, and the receiving person accepts.

A useful rule is that no asset may have a vacant owner for more than a defined period. A short vacancy is acceptable during reorganization. A long vacancy means the asset is unmanaged.

## Classification review

Classification should be reviewed when information changes purpose. A dataset collected for internal analytics may later be shared with a customer. Its label should change before the sharing occurs.

Review classification after incidents as well. If a minor-labeled dataset caused serious harm, the label was wrong. Update the label and the handling rules. Record the reason so the change is not reversed later.

## Failure modes

- Hardware listed but information assets omitted.
- Cloud service created outside procurement.
- Owner field holds a team name.
- Labels with no handling rules.
- Disposal record missing.
- Risk register references unknown assets.
- Retired assets still active in the register.

## Where to go next

Read [[31-Risk-Identification-and-Analysis]] for using assets in risk work and [[18-A.8-Asset-Management]] for the theme. Practice with the lab [[Risk-Register-Lab]].

## Summary

An ISMS asset inventory connects information and supporting assets to owners, classification, scope, and risks. Keep fields minimal and maintained. A Python validator can catch missing owners, unknown values, stale reviews, and absent risk links. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify control guidance manually. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
