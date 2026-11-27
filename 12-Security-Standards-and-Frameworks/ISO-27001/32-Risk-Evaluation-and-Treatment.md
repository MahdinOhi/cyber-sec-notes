---
title: Risk Evaluation and Treatment
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - risk
  - treatment
  - statement-of-applicability
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - ISO/IEC 27005 risk guidance public summaries
---

# Risk Evaluation and Treatment

> [!info]+ Key idea
>
> Evaluation compares risk with approved criteria. Treatment decides what to do. The outcome feeds the Statement of Applicability and becomes real only when controls operate and evidence exists.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains decisions in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified. No scoring formula is presented as an ISO requirement.

---

## Purpose of this note

This note continues [[31-Risk-Identification-and-Analysis]]. It covers evaluation against criteria, the four treatment options, selection of controls, residual risk, and the record that connects everything.

## Evaluation against criteria

Evaluation asks whether an analyzed risk is acceptable under the approved criteria. The criteria were set in clause 6 planning and applied in clause 8 operation.

A defensible evaluation has three properties.

- It uses criteria approved before the assessment.
- It applies them consistently across risks.
- It records the reason for the conclusion.

An organization may use a qualitative matrix, scenario judgment, or numeric estimates. The method must be documented. The vault does not present any particular formula as required.

> [!important]+ Criteria are not adjusted after the fact
>
> If a risk is inconveniently high, the answer is treatment or explicit acceptance by an authorized owner. Changing the criteria to make the risk disappear is an audit finding.

## Treatment options

Four broad options are commonly described in risk guidance. They are learning categories, not quoted requirements.

1. Modify the risk by applying a control that reduces likelihood or impact.
2. Avoid the risk by not performing the activity that creates it.
3. Share the risk with another party, such as an insurer or supplier.
4. Retain the risk by accepting it explicitly.

Modification is the most common option in information security. Avoidance may be appropriate for a feature that offers little value. Sharing does not remove the risk and still requires oversight of the other party. Retention requires authority and a record.

## Selecting controls

When modification is chosen, the organization selects controls. Candidate topics come from the annex themes in [[14-Annex-A-Overview]]. Selection should follow the risk, not the other way around.

For each candidate, ask the following.

- Does this control reduce the likelihood or impact of this risk?
- Is it proportionate to the risk?
- What does it cost in money, time, and friction?
- Who will own and operate it?
- What evidence will show it works?
- Does it create a new risk?

The last question is often missed. A new approval step may slow an emergency process. A new logging rule may collect personal data. Record the decision and its trade-offs.

## Residual risk

Residual risk remains after treatment. It should be evaluated against the same criteria used before treatment. If residual risk is below the acceptance threshold, the owner may accept it. If it remains high, further treatment or explicit management acceptance is needed.

Acceptance must be recorded with an approver and a date. Silence is not acceptance.

## Risk treatment workflow

```mermaid
flowchart TD
  A["Analyzed risk"] --> B["Evaluate against approved criteria"]
  B --> C{"Acceptable?"}
  C -- Yes --> D["Record explicit acceptance"]
  C -- No --> E["Choose treatment option"]
  E --> F["Select candidate controls from annex themes"]
  F --> G["Assess cost, fit, and new risk"]
  G --> H["Record treatment and owner"]
  H --> I["Implement controls"]
  I --> J["Collect evidence of operation"]
  J --> K["Evaluate residual risk"]
  K --> L{"Residual acceptable?"}
  L -- Yes --> M["Owner accepts and closes treatment"]
  L -- No --> E
```

The diagram shows a loop. If residual risk remains above the threshold, treatment returns to selection. The loop prevents a plan from being declared finished before risk is reduced. Evidence collection sits inside the loop because treatment is not complete without proof of operation.

## The Statement of Applicability connection

Control selection produces the Statement of Applicability, shortened to SoA. The SoA records which topics are applicable, why, their status, and reasons for exclusions. See [[33-Statement-of-Applicability]].

The flow is simple. A risk is evaluated. Treatment selects a control. The control belongs to an annex topic. That topic becomes applicable in the SoA with the risk as justification. If no risk selects a topic, record why it is excluded.

> [!warning]+ Do not reverse the flow
>
> Marking every topic applicable and then writing risks to match creates a register that mirrors the control list. Auditors can detect this pattern. It shows that risk did not drive selection.

## Implementation records

A treatment record contains the following fields.

- Treatment identifier and linked risk identifier.
- Chosen option.
- Selected control topic or internal control.
- Owner and target date.
- Implementation status.
- Evidence reference.
- Residual risk level.
- Acceptance approver and date.
- Verification result.

Track status carefully. Planned means work has not started. Implemented means the control exists. Verified means evidence shows it operates. These are different states.

## Worked example

Northwind Clinic has two high risks from [[31-Risk-Identification-and-Analysis]].

Risk R-001 concerns stolen passwords exposing patient records. Treatment modifies the risk through multi-factor authentication and a quarterly access review. The access control topic is marked applicable in the SoA with R-001 as justification. The owner is the Data Lead. Evidence is the authentication configuration export and the review ticket.

Risk R-002 concerns ransomware and an untested restore. Treatment modifies the risk through a tested restore schedule and an emergency access rule. The continuity and operations topics are marked applicable. The owner is the Operations Lead. Evidence is the restore test report and the emergency access review.

Residual risk for R-001 is evaluated as low after both controls operate. The Data Lead accepts it. Residual risk for R-002 is medium, which is below the clinic's threshold for high risk. The Operations Lead accepts it with a note that the next exercise will test a larger restore.

## Practical example: treatment tracker

This Python script reads treatment records and reports gaps before a management review.

Purpose: list treatments that are unverified, overdue, or accepted without authority.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `datetime`, `pathlib`).

Installation: save data as `treatments.json` and script as `treatment_tracker.py`.

```json
[
  {
    "treatment_id": "T-001",
    "risk_id": "R-001",
    "option": "modify",
    "control_topic": "A.9",
    "owner": "Data Lead",
    "due": "2026-11-15",
    "status": "verified",
    "evidence": ["mfa-export.txt", "access-review-q3.pdf"],
    "residual": "low",
    "accepted_by": "Operations Director"
  },
  {
    "treatment_id": "T-002",
    "risk_id": "R-002",
    "option": "modify",
    "control_topic": "A.17",
    "owner": "Operations Lead",
    "due": "2026-10-30",
    "status": "implemented",
    "evidence": [],
    "residual": "medium",
    "accepted_by": ""
  }
]
```

```python
import json
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
VALID_OPTIONS = {"modify", "avoid", "share", "retain"}
VALID_STATUS = {"planned", "implemented", "verified", "closed"}


def load(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))


def review(records):
    issues = []
    for item in records:
        tid = item.get("treatment_id", "?")
        if (item.get("option") or "").strip() not in VALID_OPTIONS:
            issues.append((tid, "unknown treatment option"))
        if (item.get("status") or "").strip() not in VALID_STATUS:
            issues.append((tid, "unknown status"))
        status = (item.get("status") or "").strip()
        if status in {"implemented", "verified"} and not item.get("evidence"):
            issues.append((tid, "no evidence reference"))
        try:
            due = date.fromisoformat(item.get("due", ""))
        except ValueError:
            issues.append((tid, "bad due date"))
            continue
        if status not in {"verified", "closed"} and due < TODAY:
            issues.append((tid, "overdue"))
        if status in {"verified", "closed"} and not (item.get("accepted_by") or "").strip():
            issues.append((tid, "no acceptance approver"))
    return issues


if __name__ == "__main__":
    treatments = load("treatments.json")
    findings = review(treatments)
    for tid, reason in findings:
        print(f"{tid}: {reason}")
    print(f"{len(treatments)} treatments, {len(findings)} issues")
```

Explanation: the script checks treatment options and statuses, requires evidence for implemented or verified treatments, flags overdue open work, and requires an acceptance approver for completed work. These are local data quality rules, not ISO requirements.

Execution: run `python treatment_tracker.py` from the folder containing `treatments.json`.

Expected output format: one `treatment_id: reason` line per issue, then a count line. The sample flags T-002 for no evidence, overdue, and no acceptance approver.

Error handling: malformed JSON raises `json.JSONDecodeError`. Bad dates become reported issues.

Security considerations: treatment records reveal open weaknesses. Restrict access.

Limitations: the script cannot judge whether residual risk is acceptable. Code validation: `NOT_TESTED` in this vault.

Testing method: add evidence and an approver to T-002 and set a future due date; confirm the findings disappear.

## Common audit findings

- High risks with no treatment decision.
- Treatment marked complete with no evidence.
- Residual risk accepted by someone without authority.
- No reason recorded for excluding an annex topic.
- Controls selected before risks and justified afterward.
- Overdue actions with no escalation.
- Treatment records not updated after an incident.

## Advanced treatment decisions

Treatment decisions are constrained by authority, budget, and feasibility. A control that cannot be operated should not be selected. A control that requires a budget not approved will remain planned. Record constraints honestly.

Some risks cannot be reduced to a low level. The organization may still proceed if an authorized owner accepts the residual risk. Acceptance should state the reason and a review date. A permanent acceptance without review becomes a blind spot.

Avoidance is underused. If a feature creates a high risk and delivers little value, removing the feature may be the best treatment. It removes the risk entirely. Document the business decision.

Sharing transfers consequence but not accountability. The organization still owns the relationship and the duty to monitor the other party. A supplier contract does not remove the risk from the register.

### Treatment option check

Purpose: find treatments that lack a justification.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `options.json` and script as `check_options.py`.

```json
[
  {"risk": "R-001", "option": "modify", "reason": "Control reduces exposure", "approver": "Data Lead"},
  {"risk": "R-002", "option": "retain", "reason": "", "approver": ""},
  {"risk": "R-003", "option": "share", "reason": "Contract transfers consequence", "approver": "Operations Director"}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("options.json").read_text(encoding="utf-8"))
for item in items:
    rid = item.get("risk", "?")
    if not (item.get("reason") or "").strip():
        print(f"{rid}: no treatment reason")
    if item.get("option") in {"retain", "share"} and not (item.get("approver") or "").strip():
        print(f"{rid}: retention or sharing needs an approver")
print(f"checked {len(items)} decisions")
```

Explanation: the script requires a reason for every decision and an approver for retention or sharing. Expected output is one line per gap and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: treatment data reveals weaknesses; restrict it. Limitations: the script cannot judge whether a reason is sound. Code validation: `NOT_TESTED`. Testing method: add a reason and approver to R-002 and confirm findings clear.

## Residual risk communication

Residual risk should be stated in plain language for management. Avoid only saying that a risk is medium. Describe what remains and what could still happen. An owner who understands the residual state can accept it meaningfully.

Review residual risk after a control changes. A control that was added may reduce risk. A control that was removed may increase it. The register should reflect the current state, not the state at the last audit.

## Trade-offs

- Stronger controls cost more and may slow work.
- Removing a control saves effort but increases exposure.
- Sharing with a supplier adds dependency.
- Acceptance avoids cost but keeps exposure.

These trade-offs are business decisions supported by technical analysis. The security team should present them clearly and let the owner decide.

## Failure modes

- High risks with no treatment.
- Treatment marked complete with no evidence.
- Acceptance by an unauthorized person.
- Exclusion of a topic with no reason.
- Overdue actions with no escalation.
- Residual risk never re-evaluated.

## Where to go next

Read [[33-Statement-of-Applicability]] for the decision record, [[09-Clause-6-Planning]] for the requirement, and [[11-Clause-8-Operation]] for execution. Practice in [[Risk-Assessment-Lab]] and [[Statement-of-Applicability-Lab]].

## Summary

Evaluation compares risk with approved criteria. Treatment chooses to modify, avoid, share, or retain. Selected controls become applicable topics in the Statement of Applicability. Residual risk must be evaluated and accepted by an authorized owner. No scoring formula is mandated. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify risk guidance document manually. Accessed 2026-11-27.
- [NIST Risk Management Framework information](https://csrc.nist.gov/projects/risk-management) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
