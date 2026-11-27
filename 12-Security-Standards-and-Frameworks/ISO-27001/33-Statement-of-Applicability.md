---
title: Statement of Applicability
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - statement-of-applicability
  - soa
  - controls
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Statement of Applicability

> [!info]+ Key idea
>
> The Statement of Applicability records which control topics apply, why, whether they are implemented, and why any are excluded. It is the bridge between risk treatment and audit evidence.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains the document in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified. Topic identifiers are learning shorthand, not a confirmed official numbering.

---

## Purpose of the document

The Statement of Applicability, shortened to SoA, makes control selection explicit. It shows that the organization considered the topics and decided which apply based on risk treatment.

An auditor uses the SoA as a map. Topics marked applicable are tested. Excluded topics are checked for reasons. A SoA that lists everything as applicable without justification does not help anyone.

The SoA also prevents drift. When a risk changes, the SoA should change. When a control stops operating, the status should change.

## Fields

A useful SoA contains the following fields for each topic.

- Topic identifier and name.
- Applicability, usually yes or no.
- Justification for the decision.
- Linked risk identifiers.
- Implementation status.
- Evidence references.
- Owner.
- Review date.

Some organizations add a partial applicability value. If a topic has several parts, record which parts apply and which do not. A blanket yes can hide a gap.

> [!warning] Warnings matter
>
> If a topic is marked implemented but no evidence reference exists, expect an audit finding. If a topic is excluded with no reason, expect a finding. These are the two most common SoA problems.

## How to build it

1. Start from the control topic list in use for the organization.
2. For each topic, check whether any treatment selected it.
3. If yes, record the risk identifiers and the justification.
4. If no, decide whether the topic is genuinely not applicable and record why.
5. State implementation status honestly.
6. Link to evidence that already exists.
7. Assign an owner and a review date.
8. Approve the SoA at management level.
9. Update it after risk review, incidents, and audit findings.

Step 8 gives the document authority. Step 9 keeps it alive.

## Worked example

Northwind Clinic uses the theme labels A.5 through A.18 as learning shorthand. Its fictional SoA contains the following representative rows.

| Topic | Applicable | Justification | Risks | Status | Evidence |
|---|---|---|---|---|---|
| A.5 Policies | yes | Required to set direction and rules | R-001, R-002 | implemented | policy register |
| A.6 Organization | yes | Roles needed for risk ownership | R-001, R-002 | implemented | responsibility matrix |
| A.8 Asset management | yes | Patient data must be identified and classified | R-001 | implemented | asset inventory |
| A.9 Access control | yes | Stolen password risk selected MFA and review | R-001 | implemented | mfa export, review ticket |
| A.11 Physical security | yes | Paper records and offices in scope | R-003 | implemented | visitor log |
| A.12 Operations security | yes | Restore and logging processes selected | R-002 | implemented | restore test report |
| A.15 Supplier relationships | yes | Cloud provider holds patient data | R-002 | implemented | assurance record |
| A.17 Continuity | yes | Availability risk selected restore testing | R-002 | implemented | restore test report |
| A.18 Compliance | yes | Health data law applies | R-001 | implemented | requirements register |
| A.10 Cryptography | partial | Transport encryption applies, key policy under development | R-001 | planned | certificate inventory |
| A.13 Communication security | no | No sensitive transfer outside approved internal path; interface documented | none | not applicable | interface register |
| A.14 Acquisition | no | No custom development or major purchase in period; review at next change | none | not applicable | change log |
| A.16 Incident management | yes | Incident process needed for notification duty | R-002 | implemented | incident records |
| A.7 Human resource security | yes | Staff access requires joiner and leaver process | R-001 | implemented | HR tickets |

The table shows the important pattern. Applicable topics link to risks and evidence. Excluded topics have reasons and a trigger for review.

> [!important]+ Partial applicability
>
> A.10 is marked partial because encryption in transit is in place while key governance is still planned. The status is planned, not implemented. This honesty is better than claiming full implementation.

## Python example: SoA builder and checker

This script reads SoA rows and reports consistency problems. It also counts coverage by status.

Purpose: check a Statement of Applicability before management approval.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `collections`, `pathlib`).

Installation: save the data as `soa.json` and the script as `soa_builder.py`.

```json
[
  {
    "topic_id": "A.9",
    "topic_name": "Access control",
    "applicable": "yes",
    "justification": "Stolen password risk selected MFA and review",
    "risk_ids": ["R-001"],
    "status": "implemented",
    "evidence": ["mfa-export.txt", "review-q3.pdf"],
    "owner": "Data Lead"
  },
  {
    "topic_id": "A.10",
    "topic_name": "Cryptography",
    "applicable": "partial",
    "justification": "Transport encryption in place, key policy planned",
    "risk_ids": ["R-001"],
    "status": "planned",
    "evidence": ["cert-inventory.csv"],
    "owner": "Platform Lead"
  },
  {
    "topic_id": "A.11",
    "topic_name": "Physical security",
    "applicable": "yes",
    "justification": "Paper records in scope",
    "risk_ids": ["R-003"],
    "status": "implemented",
    "evidence": [],
    "owner": "Facilities Lead"
  },
  {
    "topic_id": "A.13",
    "topic_name": "Communication security",
    "applicable": "no",
    "justification": "No sensitive external transfer path in scope",
    "risk_ids": [],
    "status": "not applicable",
    "evidence": [],
    "owner": "Operations Lead"
  }
]
```

```python
import json
from collections import Counter
from pathlib import Path

VALID_APPLICABILITY = {"yes", "no", "partial"}
VALID_STATUS = {"implemented", "planned", "in progress", "not applicable"}


def load(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))


def check(rows):
    problems = []
    seen = set()
    for row in rows:
        topic = row.get("topic_id", "?")
        if topic in seen:
            problems.append((topic, "duplicate topic"))
        seen.add(topic)

        applicability = (row.get("applicable") or "").strip().lower()
        if applicability not in VALID_APPLICABILITY:
            problems.append((topic, "unknown applicability"))

        status = (row.get("status") or "").strip().lower()
        if status not in VALID_STATUS:
            problems.append((topic, "unknown status"))

        if not (row.get("justification") or "").strip():
            problems.append((topic, "no justification"))
        if not (row.get("owner") or "").strip():
            problems.append((topic, "no owner"))

        if applicability in {"yes", "partial"}:
            if not row.get("risk_ids"):
                problems.append((topic, "applicable but no linked risk"))
        if status == "implemented" and not row.get("evidence"):
            problems.append((topic, "implemented but no evidence"))
        if applicability == "no" and status != "not applicable":
            problems.append((topic, "excluded topic has active status"))
    return problems


def status_counts(rows):
    return Counter((r.get("status") or "?").strip().lower() for r in rows)


if __name__ == "__main__":
    soa = load("soa.json")
    issues = check(soa)
    for topic, reason in issues:
        print(f"{topic}: {reason}")
    print(f"{len(soa)} topics, {len(issues)} issues")
    for status, count in sorted(status_counts(soa).items()):
        print(f"{status}: {count}")
```

Explanation: `check` enforces controlled values, requires justification and owner, requires a risk link for applicable or partial topics, requires evidence for implemented topics, and checks that excluded topics are not marked active. These are local data quality rules, not ISO requirements.

Execution: run `python soa_builder.py` from the folder containing `soa.json`.

Expected output format: one `topic: reason` line per issue, a count line, then one status count line. The sample flags A.11 for implemented with no evidence.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys produce empty values and are reported.

Security considerations: the SoA reveals which controls are absent. Restrict access.

Limitations: the script cannot judge whether a justification is sound. Code validation: `NOT_TESTED` in this vault.

Testing method: add an evidence reference to A.11 and confirm the finding disappears.

## Audit perspective

An auditor asks the following.

- Is the SoA approved and dated?
- Does each applicable topic link to a risk?
- Does each exclusion have a reason?
- Is status consistent with evidence?
- Did the SoA change after incidents and audits?
- Are risk identifiers current?

A strong self-check is to pick a high risk and trace it to a topic, then to evidence, then to a dated record. Break the chain and you have found a finding before the auditor does.

## Common findings

- Exclusions with no reason.
- Implemented status with no evidence.
- SoA older than the risk register.
- Risk identifiers that no longer exist.
- Every topic marked applicable without analysis.
- No approval record.
- Partial applicability recorded as full.

## Advanced SoA governance

The SoA is a controlled document. It needs an owner, an approver, a version, and a review date. Changes should be traceable. A register that changes silently cannot be audited.

A change record should state what changed, why, who approved, and which risk or finding triggered it. Common triggers include a new risk, an incident, an audit finding, a new system, and a supplier change.

> [!warning]+ Never use the SoA as a scoreboard
>
> Counting how many topics are marked applicable does not measure security. A small organization with six well-operated controls may be safer than a large one with fourteen weakly operated controls. The document records decisions, not effectiveness.

### SoA change log

Purpose: find SoA changes with no recorded reason.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `soa_changes.json` and script as `check_soa_changes.py`.

```json
[
  {"change_id": "CH-001", "topic": "A.9", "change": "marked implemented", "reason": "MFA deployed", "approver": "Security Manager"},
  {"change_id": "CH-002", "topic": "A.10", "change": "marked partial", "reason": "", "approver": ""}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("soa_changes.json").read_text(encoding="utf-8"))
for item in items:
    cid = item.get("change_id", "?")
    if not (item.get("reason") or "").strip():
        print(f"{cid}: no reason")
    if not (item.get("approver") or "").strip():
        print(f"{cid}: no approver")
print(f"checked {len(items)} changes")
```

Explanation: the script requires a reason and an approver for each change. Expected output is one line per gap and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: change logs reveal control gaps; restrict them. Limitations: the script cannot judge whether a change was appropriate. Code validation: `NOT_TESTED`. Testing method: complete CH-002 and confirm findings clear.

## Partial applicability in practice

Partial applicability is often the honest answer. A topic may have several parts, some relevant and some not. Record exactly which parts apply.

For example, a cryptography topic may apply to transport encryption but not to customer-managed keys. Mark the status of each part. A blanket implemented status hides the unimplemented part.

Partial rows need extra care in audit. An auditor will ask which part is in scope. Your evidence should match the applied part. A certificate inventory supports transport encryption but says nothing about key governance.

## Exclusion review

An exclusion is a decision to revisit. Every excluded topic should have a trigger. A common trigger is a change in scope or a new service. A topic excluded because there is no custom development should be reviewed when development starts.

A review that confirms the exclusion should update the date. A stale exclusion date suggests nobody has reconsidered it.

## Failure modes

- Exclusions with no reason.
- Implemented status with no evidence.
- SoA older than the risk register.
- Risk identifiers that no longer exist.
- All topics applicable without analysis.
- No approval record.
- Partial recorded as full.

## Where to go next

Read [[09-Clause-6-Planning]] for the requirement, [[32-Risk-Evaluation-and-Treatment]] for how topics are selected, and [[39-Control-Tracker-and-Evidence-Register]] for tracking. Practice in [[Statement-of-Applicability-Lab]].

## Summary

The Statement of Applicability records which topics apply, why, their status, and reasons for exclusion. It links risk treatment to audit evidence. A Python checker can enforce structure but cannot judge justification. Edition details and official numbering remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify control guidance manually. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
