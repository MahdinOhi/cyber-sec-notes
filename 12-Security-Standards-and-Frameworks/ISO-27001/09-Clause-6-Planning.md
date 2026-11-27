---
title: Clause 6 Planning
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - clause-6
  - planning
  - risk
  - statement-of-applicability
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - ISO/IEC 27005 risk guidance public summaries
---

# Clause 6 Planning

> [!info]+ Key idea
>
> Clause 6 turns context into decisions. It requires a risk assessment method, a risk assessment, a treatment plan, a Statement of Applicability, and measurable security objectives.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note paraphrases requirements for learning. It does not quote standard text, assert an edition, or identify an amendment as verified. No scoring formula is presented as an ISO requirement.

---

## Requirement in original words

The organization must plan for the information security management system. This includes establishing a risk assessment approach, performing and maintaining the assessment, determining and evaluating risk, selecting and implementing treatment, preparing a Statement of Applicability, setting information security objectives, and planning how to achieve them.

This is a paraphrase. The official wording is copyrighted and is not reproduced here. A person implementing a real system must read the official document and record the edition used.

## Purpose of the clause

Clause 6 is the decision layer of the system. Clause 4 described the situation. Clause 5 supplied authority. Clause 6 decides what to do about the risk in that situation.

The clause has two halves. The first half is risk: method, assessment, evaluation, treatment, and the Statement of Applicability. The second half is objectives: what the organization wants to achieve and how it will get there.

The two halves must connect. Objectives that ignore the risk assessment are wishes. Risks that never influence objectives or controls are paperwork. Auditors test this connection by tracing a high risk to a treatment and then to an objective or control.

## Risk assessment approach

The organization must define how it assesses risk. The approach should be documented, repeatable, and appropriate to the organization. It normally includes the following elements.

- Criteria for risk evaluation, including which impacts matter and what level of risk is acceptable.
- Criteria for accepting risk, including who may accept it.
- A method for identifying risk.
- A method for analyzing risk, including how likelihood and consequence are considered.
- A method for evaluating risk against criteria.
- A schedule and triggers for reassessment.
- Rules for records and review.

> [!important]+ No mandated scoring formula
>
> The approach may be qualitative, numeric, or scenario-based. A multiplication of likelihood and impact is a common local technique, not an ISO requirement. Whatever method is chosen must be defined, applied consistently, and recorded. This vault does not present any score as an official threshold.

A simple qualitative method can work well. Levels such as low, medium, and high are defined with plain descriptions. A high risk might mean possible serious harm to customer data. A low risk might mean minor inconvenience with an easy recovery. Definitions matter more than symbols.

## Risk identification and analysis

The organization identifies risks to the confidentiality, integrity, and availability of information within the scope. A risk record usually names an asset, a threat, and a vulnerability, then describes the consequence.

Asset identification means listing what has value. Information, systems, processes, and people can all be assets. An asset inventory supports this step. See [[30-Asset-Inventory-for-ISMS]].

Threat identification asks what could harm the asset. Threats can be natural, accidental, or deliberate. Vulnerability identification asks what makes the harm possible. A missing patch, a weak process, or an unclear responsibility can be a vulnerability.

Analysis considers how likely an event is and how serious the consequence would be. The output is not a truth but a structured estimate. Recording the reason for each estimate is more useful than recording a number alone.

See [[31-Risk-Identification-and-Analysis]] for the detailed workflow.

## Risk evaluation and criteria

Evaluation compares analyzed risk with the organization's criteria. The criteria are decided before the assessment, not after. This ordering prevents a team from adjusting criteria to make a preferred result look acceptable.

Criteria should reflect the context from clause 4. Contractual confidentiality duties raise the impact of disclosure. A single-provider dependency raises the importance of availability. Legal duties raise the importance of compliance.

Evaluation produces a priority order. High risks need treatment. Risks below the acceptance threshold may be accepted, but acceptance must be explicit and recorded by an authorized owner.

> [!warning]+ Risk acceptance is not silence
>
> If a risk appears in a register with no treatment and no acceptance record, it is not accepted. It is unmanaged. Auditors treat this as a gap.

## Risk treatment

Treatment means choosing what to do with a risk. Common options are to modify the risk by applying a control, to avoid the risk by not performing the activity, to share the risk with another party, or to retain the risk with acceptance.

The chosen treatment must be recorded and implemented. The record should name the treatment, the owner, a target date, the selected controls, and the method of verification. Treatment is not complete when the plan is written. It is complete when the control operates and evidence exists.

Treatment can include removing a control. If a control no longer treats a relevant risk, keeping it wastes resources and may add friction. Removal is a legitimate treatment decision when justified.

The risk treatment workflow and diagram are covered in [[32-Risk-Evaluation-and-Treatment]].

## Statement of Applicability

The Statement of Applicability, shortened to SoA, records which annex control topics are applicable to the organization, why they are applicable, whether they are implemented, and why any are excluded.

The SoA is a decisive document. It shows that selection was driven by risk treatment rather than convenience. It also gives the auditor the exact set of topics to test.

A useful SoA contains the following fields for each topic: identifier, topic name, applicability, justification, implementation status, evidence reference, owner, and review date. Excluded topics still appear with a reason.

The SoA must be current. A register that lists a control as implemented when it was never operated is a serious finding. See [[33-Statement-of-Applicability]] and the lab [[Statement-of-Applicability-Lab]].

## Information security objectives

The organization must set objectives at relevant functions and levels. Objectives should be measurable, monitored, communicated, and updated when needed. They should be consistent with the policy from clause 5.

Good objectives are specific and tied to risk. Examples include the following.

- Complete a documented access review for all privileged accounts every quarter.
- Restore a sampled backup successfully within a defined recovery time in each test cycle.
- Close a defined percentage of high-risk treatment actions by the agreed date.
- Complete security awareness training for all new staff before system access is granted.

Poor objectives are vague, such as "improve security" or "be compliant". They cannot be tested.

Each objective needs an owner, a measure, a target, a source of data, a review frequency, and a link to a risk or requirement. The measure does not need to be complex. A count with a clear definition is often enough.

> [!note]+ Objectives are not the same as controls
>
> An objective states a desired result. A control is an action that helps achieve it. "Reduce unauthorized access incidents" is an objective. "Quarterly privileged access review" is a control.

## Planning changes

Plans should account for change. New systems, suppliers, products, or laws can invalidate a risk assessment. The plan should state when reassessment occurs and what triggers it.

Common triggers include a major incident, a significant change in architecture, an acquisition, a new regulation, a new critical supplier, and a repeated audit finding. A trigger list turns planning from an annual ritual into a responsive process.

## Technical interpretation

Clause 6 produces structured data. Good technical practice includes the following.

- Use stable identifiers for risks, treatments, controls, objectives, and evidence.
- Store criteria in a controlled document and reference it from risk records.
- Keep a dated version of each assessment so decisions can be reconstructed.
- Link a risk to its treatment and to the selected annex topic.
- Record acceptance with an approver and a timestamp.
- Keep objective measures in a machine-readable format where possible.

A common design is a small relational model: assets, threats, vulnerabilities, risks, treatments, controls, evidence, and objectives. The storage medium can be a spreadsheet, a database, or a dedicated tool. The relationships matter more than the product.

## Organizational interpretation

Planning is a negotiation. Security staff bring technical analysis. Business owners bring context and authority. The two must meet.

Risk acceptance belongs to the business. A security manager should not accept a risk that could harm the business. A business owner should not override technical advice without recording the reason. A healthy process makes both roles visible.

Objectives need resources. If an objective is approved without a budget or staff time, it will fail. Clause 5 provides the authority; clause 6 makes the request concrete.

## Workflow

A practical clause 6 workflow follows these steps.

1. Confirm the context and scope from clause 4.
2. Approve risk evaluation and acceptance criteria.
3. Identify assets, threats, and vulnerabilities.
4. Analyze and evaluate risks against criteria.
5. Choose treatment options for risks above the threshold.
6. Select controls and record reasons.
7. Draft the SoA with inclusions, exclusions, and status.
8. Set objectives with owners, measures, and targets.
9. Obtain approval from top management and risk owners.
10. Maintain the records through clause 8 operations.

Step 10 is where planning becomes real. Without it, the plan decays.

## Example: planning for a new customer portal

A financial services firm adds a customer portal that exposes account summaries. The context includes a contractual duty to protect customer data and a regulator that expects timely breach reporting.

The assessment identifies a risk that a broken access rule lets one customer see another's data. Impact is high because confidentiality and trust are affected. Likelihood is medium because the development team is new to the framework. The risk exceeds the acceptance threshold.

Treatment selects two controls: role-based authorization checks and an independent code review before release. The SoA marks an access control topic as applicable with the justification that customer data is in scope. An exclusion is recorded for a physical security topic because the firm has no own data centre and uses a provider, with the provider risk handled under supplier topics.

Objectives are set. All authorization changes receive an independent review before release. A sampled authorization test runs each release. The owner is the engineering lead. The measure is the count of reviewed changes over total changes. The source is the change system.

Evidence later includes review records, test results, and a signed acceptance for any residual risk. The plan links each of these to the original risk identifier.

## Evidence expected

An auditor looks for the following.

- An approved risk assessment method with criteria.
- A dated risk assessment covering the scope.
- A risk treatment plan with owners and dates.
- Risk acceptance records with authorized approvers.
- A Statement of Applicability with justifications and status.
- Information security objectives with owners and measures.
- Plans for achieving objectives with resources.
- Records showing reassessment after change.

## Common audit findings

- Risk criteria are not approved or are applied inconsistently.
- The SoA excludes a topic with no reason.
- The SoA marks a control implemented with no evidence.
- Risks have no owner and no acceptance decision.
- Objectives are vague or have no measure.
- Treatment actions are overdue with no escalation.
- The risk assessment predates a major system change.

## Related Annex A control themes

Clause 6 interacts with every annex theme because any theme can be selected. The strongest conceptual links are as follows.

- A.5 policies provides the framework for decisions. See [[15-A.5-Information-Security-Policies]].
- A.6 organization assigns responsibility for treatment. See [[16-A.6-Information-Security-Organization]].
- A.12 operations supplies many technical treatments. See [[22-A.12-Operations-Security]].
- A.18 compliance ensures criteria include legal duties. See [[28-A.18-Compliance]].

## Practical example: SoA consistency check

The script below checks a CSV Statement of Applicability for missing justifications and inconsistent status. It is a learning example.

Purpose: find SoA rows where applicability, justification, and status conflict.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`csv`, `pathlib`).

Installation: save data as `soa.csv` and script as `check_soa.py`.

```csv
topic_id,topic,applicable,justification,status,evidence_ref
A.5,Information security policies,yes,Required to set direction,implemented,policies/
A.9,Access control,yes,Customer data in scope,implemented,access/
A.11,Physical security,no,No owned facilities,not-applicable,
A.12,Operations security,yes,Cloud operations in scope,planned,
```

```python
import csv
from pathlib import Path

with Path("soa.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

problems = []
for row in rows:
    topic = row.get("topic_id", "?")
    applicable = (row.get("applicable") or "").strip().lower()
    justification = (row.get("justification") or "").strip()
    status = (row.get("status") or "").strip().lower()
    evidence = (row.get("evidence_ref") or "").strip()

    if applicable not in {"yes", "no"}:
        problems.append(f"{topic}: applicability must be yes or no")
    if not justification:
        problems.append(f"{topic}: no justification")
    if applicable == "yes" and status == "implemented" and not evidence:
        problems.append(f"{topic}: implemented but no evidence reference")
    if applicable == "no" and status not in {"not-applicable", "n/a"}:
        problems.append(f"{topic}: excluded topic has status {status!r}")

print("\n".join(problems) if problems else "SoA passes basic consistency checks")
```

Explanation: the script enforces a few local rules. An applicable control that claims implementation needs an evidence reference. An excluded control should not be marked implemented. Every row needs a justification. These rules are good practice, not ISO requirements.

Execution: run `python check_soa.py` from the folder containing both files.

Expected output format: one problem per line, or a single success line. The sample flags A.12 for implemented-equivalent status without evidence, depending on the status value used.

Error handling: a missing file raises `FileNotFoundError`. Unknown values become reported problems.

Security considerations: the SoA reveals which areas are considered important. Restrict access.

Limitations: the script cannot judge whether a justification is sound. Code validation: `NOT_TESTED` in this vault.

Testing method: add an evidence reference to A.12 and confirm the finding disappears.

## Advanced planning integration

Planning fails when risk work and objective setting run in separate rooms. The risk assessment should inform objectives. Objectives should name the risks they address. A review should be able to trace an objective back to a risk and forward to a control.

A useful planning pack contains the context register, the risk criteria, the current assessment, the treatment plan, the SoA draft, and proposed objectives. Reviewing these together exposes gaps. A proposed objective with no risk link is a candidate for removal.

### Objective quality check

Purpose: find objectives that cannot be measured.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `objectives.json` and script as `check_objectives.py`.

```json
[
  {"objective": "Review all privileged accounts quarterly", "measure": "review completion rate", "owner": "IT Lead", "risk": "R-012"},
  {"objective": "Improve security", "measure": "", "owner": "", "risk": ""}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("objectives.json").read_text(encoding="utf-8"))
for item in items:
    label = item.get("objective", "?")
    for key in ("measure", "owner", "risk"):
        if not (item.get(key) or "").strip():
            print(f"{label}: no {key}")
print(f"checked {len(items)} objectives")
```

Explanation: the script requires a measure, an owner, and a risk link. Expected output is one line per gap and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: objectives reveal priorities; restrict them. Limitations: the script cannot judge whether a measure is meaningful. Code validation: `NOT_TESTED`. Testing method: complete the second row and confirm findings clear.

## Planning for change

A plan that assumes a static environment will fail. Include a trigger list in the planning document. Review the plan when a trigger fires rather than waiting for the next calendar date.

Triggers should be specific. A new critical supplier is a trigger. A change in data location is a trigger. A repeated audit finding is a trigger. A vague trigger such as significant change invites debate about whether it happened.

## Where to go next

Read [[31-Risk-Identification-and-Analysis]], [[32-Risk-Evaluation-and-Treatment]], and [[33-Statement-of-Applicability]] for depth. Read [[11-Clause-8-Operation]] for execution. The labs [[Risk-Register-Lab]], [[Risk-Assessment-Lab]], and [[Statement-of-Applicability-Lab]] provide practice.

## Summary

Clause 6 requires a defined risk method, an assessment, evaluation against criteria, treatment decisions, a Statement of Applicability, and measurable objectives. Risk acceptance belongs to authorized owners. The SoA bridges risk decisions and control implementation. No numeric scoring formula is mandated. Edition and amendment claims remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify risk guidance document manually. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [NIST Risk Management Framework information](https://csrc.nist.gov/projects/risk-management) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
