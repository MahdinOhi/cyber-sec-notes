---
title: Internal Audit and Management Review
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - internal-audit
  - management-review
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - ISO/IEC 27007 audit guidance public summaries
---

# Internal Audit and Management Review

> [!info]+ Key idea
>
> Internal audit examines the system independently. Management review decides what changes. One produces findings; the other produces decisions. Both are required for a living system.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains practice in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified.

---

## Purpose of this note

This note combines two clause 9 activities that are often confused. It complements [[12-Clause-9-Performance-Evaluation]] with practical detail and a worked example.

## Internal audit

Internal audit is a planned, independent examination. It checks whether the system meets its own rules and the requirements the organization has adopted. It also checks whether the system is implemented and maintained effectively.

Independence is the defining feature. An auditor should not audit work they performed. In a small organization, independence may come from a separate reporting line or an external auditor.

### Audit program

An audit program defines the overall approach. It states objectives, scope, criteria, frequency, methods, roles, and reporting. It should consider the importance of the areas and the results of previous audits. High-risk areas deserve more attention.

```mermaid
flowchart TD
  A["Set audit objectives"] --> B["Define scope and criteria"]
  B --> C["Select competent independent auditors"]
  C --> D["Prepare plan and checklist"]
  D --> E["Open meeting with process owners"]
  E --> F["Collect evidence by interview and sampling"]
  F --> G["Record findings against criteria"]
  G --> H["Close meeting with preliminary observations"]
  H --> I["Issue audit report"]
  I --> J["Assign actions and owners"]
  J --> K["Verify effectiveness of actions"]
  K --> A
```

The diagram shows a full audit cycle. The open and close meetings keep process owners informed. Verification at the end ensures findings lead to change. The loop returns to objectives because results shape the next audit.

### Auditor competence

Auditors need method skills and subject knowledge. Method skills include sampling, interviewing, and reporting. Subject knowledge comes from experience or training. A team can combine both.

Auditor competence should be recorded. A short training record and a note of prior audits are enough for a small organization.

### Fieldwork

Fieldwork uses three techniques.

- Interviews ask people what they do.
- Observation watches the work.
- Record sampling examines evidence.

A good auditor separates what was observed from what was inferred. A finding should state the criterion, the evidence, and the gap. For example: the procedure requires a quarterly review; the sample showed the last review in June; no review record exists for September.

### Reporting

A report contains the scope, criteria, auditors, dates, method, findings, and conclusions. Findings are classified in a local way. A nonconformity is a failure to meet a requirement. An observation is a note that may not be a failure but is worth attention.

Reports go to relevant management. They should not be used to blame individuals. The purpose is improvement.

## Management review

Management review is a decision meeting led by top management. It considers whether the system remains suitable, adequate, and effective.

### Inputs

Prepare inputs in advance so the meeting makes decisions.

- Results of monitoring and measurement.
- Internal and external audit results.
- Incident and nonconformity information.
- Status of previous actions.
- Changes in context, scope, and interested party needs.
- Risk assessment and treatment results.
- Resource needs and competence gaps.
- Feedback from suppliers and customers.
- Opportunities for improvement.

### Outputs

Outputs are decisions.

- Improvement actions.
- Changes to the system or scope.
- Resource allocation.
- Revised objectives.
- Need for further risk assessment.
- Follow-up dates and owners.

Minutes should record each decision with an owner and a date. A minute that only says the system was reviewed is not useful evidence.

> [!warning+] Management review is not a presentation
>
> If the security team presents slides and leaders make no decisions, the review has not occurred in a meaningful sense. Auditors look for decisions and follow-up.

## Relationship between the two

Internal audit supplies independent findings. Management review uses those findings along with other information to decide change. Correction and corrective action then implement the decisions. Clause 10 covers that work.

The two activities also differ in audience. Audit reports go to process owners and management. Management review minutes go to leadership and are used by auditors as evidence of governance.

## Worked example

A company plans one internal audit per year covering the full system, plus a focused audit of access control after a significant incident. The auditor is a trained manager from a different department.

The audit samples five access reviews across the year. Four are complete. One lacks a reviewer name. The auditor records a nonconformity against the internal access procedure and attaches the ticket identifier.

The report goes to the operations director. Management review receives the report, incident trends, and the status of last year's actions. The review decides to add a reviewer field to the ticket template, assign a deputy for the review owner, and schedule a follow-up sample in three months.

Minutes record the decisions. The follow-up sample passes. The finding closes with evidence. The next audit plan considers the same area again because it had a finding.

## Python example: audit checklist checker

Purpose: check that an internal audit package has the required records before management review.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `pathlib`).

Installation: save data as `audit_package.json` and script as `check_audit_package.py`.

```json
{
  "audit_id": "IA-2026-01",
  "scope": "Information security management system",
  "criteria": ["internal procedure ACC-04", "adopted management system requirements"],
  "auditor": "Quality Manager",
  "findings": [
    {"id": "F-001", "criterion": "ACC-04 step 3", "evidence": "ticket ACC-214", "owner": "Team Lead"}
  ],
  "report_date": "2026-11-10",
  "management_review_date": "2026-11-24",
  "review_decisions": [
    {"decision": "Add reviewer field to ticket", "owner": "IT Lead", "due": "2026-12-15"}
  ]
}
```

```python
import json
from pathlib import Path

data = json.loads(Path("audit_package.json").read_text(encoding="utf-8"))
problems = []

for field in ("scope", "auditor", "report_date", "management_review_date"):
    if not (data.get(field) or "").strip():
        problems.append("missing " + field)
if not data.get("criteria"):
    problems.append("no audit criteria")
if not data.get("findings"):
    problems.append("no findings recorded, confirm this is correct")

for finding in data.get("findings", []):
    fid = finding.get("id", "?")
    for key in ("criterion", "evidence", "owner"):
        if not (finding.get(key) or "").strip():
            problems.append(f"{fid}: missing {key}")

for decision in data.get("review_decisions", []):
    if not (decision.get("owner") or "").strip():
        problems.append("review decision has no owner")
    if not (decision.get("due") or "").strip():
        problems.append("review decision has no due date")

if not data.get("review_decisions"):
    problems.append("management review recorded no decisions")

print("\n".join(problems) if problems else "audit package passes basic checks")
```

Explanation: the script checks that an audit package has scope, criteria, an auditor, dates, findings with evidence, and management decisions with owners and due dates. These are local readiness rules, not ISO requirements.

Execution: run `python check_audit_package.py` from the folder containing `audit_package.json`.

Expected output format: one problem per line, or a single success line.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys produce empty values and are reported.

Security considerations: audit packages contain findings and may reveal weaknesses. Restrict access.

Limitations: the script checks presence, not quality. Code validation: `NOT_TESTED` in this vault.

Testing method: remove an owner from a review decision and confirm the script reports it.

## Common audit findings

- Auditors audit their own work.
- No audit criteria are stated.
- Findings lack evidence.
- Management review has no input from incidents or audit.
- Minutes contain no decisions.
- Actions have no owner or date.
- Effectiveness is never verified.

## Advanced audit practice

Audit quality depends on preparation. A checklist built from the criteria keeps the auditor focused. The checklist should include questions, expected evidence, and a place to record observations.

An opening meeting sets expectations. It confirms the scope, the people to be interviewed, and the evidence to be provided. A closing meeting shares preliminary observations so facts can be checked before the report.

A report should separate observation, conclusion, and recommendation. An observation is what was seen. A conclusion judges it against a criterion. A recommendation suggests a response. Mixing them makes findings hard to challenge.

### Sampling plan check

Purpose: find audit samples that do not span time.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `samples.json` and script as `check_samples.py`.

```json
[
  {"control": "C-01", "samples": ["2026-01-15", "2026-04-15", "2026-07-15"]},
  {"control": "C-02", "samples": ["2026-10-01"]}
]
```

```python
import json
from datetime import date
from pathlib import Path

items = json.loads(Path("samples.json").read_text(encoding="utf-8"))
for item in items:
    cid = item.get("control", "?")
    samples = item.get("samples", [])
    parsed = []
    for value in samples:
        try:
            parsed.append(date.fromisoformat(value))
        except ValueError:
            print(f"{cid}: bad sample date {value}")
    if len(set(parsed)) < 2:
        print(f"{cid}: fewer than two distinct sample dates")
    elif (max(parsed) - min(parsed)).days < 60:
        print(f"{cid}: samples too close in time")
print(f"checked {len(items)} controls")
```

Explanation: the script flags controls with fewer than two distinct sample dates or samples less than sixty days apart. The threshold is a local rule. Expected output is one line per issue and a count. Error handling: invalid dates become reported problems. Security considerations: sample lists reveal audit focus; restrict them. Limitations: the script does not judge sample relevance. Code validation: `NOT_TESTED`. Testing method: add a second sample four months later to C-02 and confirm the finding disappears.

## Management review quality

A review is useful when it changes something. Prepare inputs in advance. Give leaders a short pack with status, trends, and decisions needed. A long pack will not be read.

Minutes should be written during or immediately after the meeting. Record the decision, the owner, and the date. Record also the inputs considered. An auditor may ask how the review reached its conclusion.

Follow-up is part of the review. Check at the next meeting whether earlier decisions were implemented. A decision that never lands should be escalated.

## Independence in small organizations

A two-person team cannot always find an independent auditor. Options include an auditor from another department, a temporary external auditor, or a reciprocal arrangement with a trusted peer organization. Record the arrangement and the reason.

Independence does not mean ignorance. The auditor may need training on the criteria. Competence and independence are separate requirements.

## Failure modes

- Auditor audits own work.
- Criteria not stated.
- Findings lack evidence.
- Review minutes with no decisions.
- Actions without owners.
- Effectiveness never verified.
- Same finding repeated.

## Where to go next

Read [[12-Clause-9-Performance-Evaluation]] for the requirement, [[13-Clause-10-Improvement]] for action closure, and [[37-Certification-Audit]] for the external audit. Practice in [[Internal-Audit-Lab]].

## Summary

Internal audit provides independent findings. Management review turns findings and other inputs into decisions. Both need records: plans, criteria, evidence-based findings, minutes with owners, and verified closure. A readiness checker can catch missing fields. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify audit guidance manually. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
