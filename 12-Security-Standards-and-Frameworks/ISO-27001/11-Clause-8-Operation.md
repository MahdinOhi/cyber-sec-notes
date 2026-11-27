---
title: Clause 8 Operation
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - clause-8
  - operation
  - risk-assessment
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Clause 8 Operation

> [!info]+ Key idea
>
> Clause 8 is where the system runs. It requires operational planning, execution of risk assessment and treatment, and evaluation of the results. Plans become dated records and real decisions.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. Requirements here are paraphrased for learning. No standard text is quoted and no edition or amendment is asserted as verified.

---

## Requirement in original words

The organization must plan and implement the processes needed to meet the requirements of the system. It must carry out the information security risk assessment and risk treatment at planned intervals and when significant changes occur. It must evaluate the results of the treatment and keep documented information as evidence.

This is a paraphrase. The official wording is copyrighted and is not reproduced. A real implementation must read the official document and record the edition used.

## Purpose of the clause

Clause 6 designed the process. Clause 7 made it possible. Clause 8 performs it.

The main purpose is to prevent a gap between planning and reality. Many organizations write an excellent risk method, then update the register once a year just before an audit. Clause 8 expects the assessment to be an operating activity with a schedule, participants, and current results.

A second purpose is evaluation of treatment. Choosing a control is not enough. The organization must check whether the control was implemented and whether it reduced risk as expected. This is a learning loop inside the operating cycle.

## Operational planning and control

Operational planning means defining how the processes run day to day. It includes criteria, responsibilities, schedules, and records. Control means making sure the processes are performed as planned and that change is managed.

A practical operational plan states the following for each recurring process: purpose, owner, frequency, inputs, steps, outputs, evidence, and escalation. Examples of recurring processes include risk review, access review, backup testing, vulnerability management, log review, supplier review, and incident handling.

Change control is part of operation. A change to a system can introduce risk. The process should require a security check before significant change and should update the risk register when the change alters the risk picture.

> [!warning]+ A schedule without escalation is fragile
>
> If a review is late and nobody is notified, the control fails quietly. Define an escalation path and a maximum delay. Track exceptions as part of performance evaluation.

## Performing risk assessment

Clause 8 requires the risk assessment to be performed, not merely designed. The organization applies the approved method to the current scope and records the results.

Key characteristics of a good operating assessment include the following.

- It uses the approved criteria from clause 6.
- It covers the declared scope from clause 4.
- It involves people with relevant knowledge.
- It produces a dated record with clear decisions.
- It is repeated at planned intervals and after significant change.
- It replaces or supersedes earlier versions in a controlled way.

Significant change triggers are decided locally. Common triggers include a new system, a major architecture change, a new supplier, a major incident, a regulatory change, and a repeated audit finding. A trigger list makes the requirement actionable.

## Performing risk treatment

Treatment implementation is tracked as work. Each treatment has an owner, a target date, selected controls, and a verification method. The status moves from planned to implemented to verified.

Implementation means the control exists. Verification means the control works as intended and evidence exists. These are different states. A policy can be published without being followed. A backup job can run without producing a restorable copy.

Residual risk is the risk that remains after treatment. The treatment record should state the residual risk and the person who accepted it. Acceptance belongs to an authorized owner, as decided in clause 5 and clause 6.

## Evaluation of results

The organization evaluates whether treatment achieved its objective. This evaluation answers several questions.

- Was the control implemented as planned?
- Did the control operate during the period?
- Did the risk level change as expected?
- Did new risks appear?
- Are any actions overdue?
- Is the Statement of Applicability still accurate?

The output feeds clause 9 monitoring and management review. It also triggers correction when a treatment did not work. A treatment that fails is not a reason to hide the result. It is information for improvement.

## Technical interpretation

Operation generates the evidence auditors sample. Technical design should make evidence collection routine.

Useful practices include the following.

- Export configuration and log evidence on a fixed schedule.
- Timestamp records automatically and preserve the source.
- Use stable identifiers that link evidence to controls and risks.
- Keep raw exports separate from summaries and interpretations.
- Detect exceptions with simple checks, such as overdue actions or missing evidence.
- Preserve evidence integrity through restricted access and hashes where appropriate.

Automation is helpful but must be transparent. A script that declares a control compliant without showing its inputs is not useful evidence. Keep the inputs and the logic.

## Organizational interpretation

Operation is a discipline problem. People must do routine work even when nothing dramatic happens. That is hard because security work is often invisible when successful.

Good organizations make operation visible. They review evidence in meetings, rotate responsibilities to avoid single points of failure, and treat late reviews as a process signal rather than a personal fault. They also keep the workload proportionate. A control that consumes hours without reducing risk should be reconsidered through the treatment process.

## Workflow

A practical clause 8 workflow follows these steps.

1. Confirm the current scope, criteria, and approved methods.
2. Schedule recurring processes and assign owners.
3. Gather current information about assets, threats, vulnerabilities, and controls.
4. Perform and document the risk assessment.
5. Implement treatment actions and record progress.
6. Verify controls and collect evidence.
7. Evaluate treatment results and residual risk.
8. Update the SoA and risk register where needed.
9. Escalate overdue or failed actions.
10. Feed results into clause 9 evaluation.

The loop repeats. Each cycle should produce a dated snapshot that can be compared with the previous one.

## Example: quarterly access review cycle

A company runs a quarterly access review as an operating process. The operational plan names the IT operations lead as owner, sets the review in the first two weeks of each quarter, and defines the input as a current account export.

At the start of the quarter, the analyst exports accounts from the identity system. The export is saved with a date and a hash. The analyst compares each privileged account to an approved list and records exceptions.

The review produces a signed ticket with the scope, the reviewer, the date, the exceptions, and decisions. Exceptions become treatment actions with owners and due dates. One exception shows a former contractor account still active. The action removes the account and adds a check to the leaver process.

Evaluation asks whether the review happened on time, whether evidence is complete, and whether the risk of unauthorized access changed. The result is reported in the next management review. The risk register is updated if the exception pattern suggests a process weakness.

Notice that the control is the review procedure. The evidence is the export and the ticket. The treatment evaluation is the analysis of exceptions and risk change. These are three different records.

## Evidence expected

An auditor looks for the following.

- An operational plan or procedure with schedules and owners.
- Dated risk assessments from more than one period.
- Treatment records showing implementation and verification.
- Evidence samples linked to controls.
- Records of reassessment after change.
- Exception and escalation records.
- Updated risk register and SoA.
- Treatment evaluation reports.

Auditors often sample across time. One perfect record from last month does not prove the process runs quarterly.

## Common audit findings

- The risk register is dated more than a year earlier.
- Treatment actions have no owner or are overdue.
- Evidence exists for some controls but not others.
- The SoA says implemented while the evidence is missing.
- No evaluation of treatment effectiveness is recorded.
- Significant change did not trigger reassessment.
- Escalation rules exist but no exception was ever escalated.

## Related Annex A control themes

Clause 8 draws on many themes because it is the execution layer.

- A.8 Asset management supplies the inventory used in assessment. See [[18-A.8-Asset-Management]].
- A.9 Access control produces frequent operational evidence. See [[19-A.9-Access-Control]].
- A.12 Operations security covers routine handling and logging. See [[22-A.12-Operations-Security]].
- A.14 Acquisition covers security in new systems. See [[24-A.14-Information-Systems-Acquisition]].
- A.15 Supplier relationships covers external dependencies. See [[25-A.15-Supplier-Relationships]].
- A.16 Incident management handles events. See [[26-A.16-Incident-Management]].
- A.17 Continuity preserves availability. See [[27-A.17-Business-Continuity]].

## Practical example: operational due-date checker

The script below checks treatment actions for overdue items and missing evidence. It is a learning example.

Purpose: list treatment actions that need escalation before a review meeting.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `datetime`, `pathlib`).

Installation: save data as `treatments.json` and script as `check_treatments.py`.

```json
[
  {
    "action_id": "T-001",
    "risk_id": "R-014",
    "owner": "IT Operations Lead",
    "due": "2026-11-15",
    "status": "done",
    "evidence": ["access-review-q3.pdf"]
  },
  {
    "action_id": "T-002",
    "risk_id": "R-021",
    "owner": "Engineering Lead",
    "due": "2026-10-30",
    "status": "open",
    "evidence": []
  }
]
```

```python
import json
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)

actions = json.loads(Path("treatments.json").read_text(encoding="utf-8"))
flagged = []
for action in actions:
    aid = action.get("action_id", "?")
    status = (action.get("status") or "").lower()
    due_raw = action.get("due", "")
    try:
        due = date.fromisoformat(due_raw)
    except ValueError:
        flagged.append((aid, "bad due date"))
        continue
    if status == "done" and not action.get("evidence"):
        flagged.append((aid, "done but no evidence"))
    if status != "done" and due < TODAY:
        flagged.append((aid, f"overdue since {due.isoformat()}"))

for aid, reason in flagged:
    print(f"{aid}: {reason}")
if not flagged:
    print("no treatment exceptions")
```

Explanation: the script flags two exception types. A completed action without evidence is not verifiable. An open action past its due date needs escalation.

Execution: run `python check_treatments.py` from the folder containing both files.

Expected output format: one `action_id: reason` line per exception, or `no treatment exceptions`.

Error handling: malformed JSON raises `json.JSONDecodeError`. Unknown status values are treated as open, which is a safe default.

Security considerations: the file may reveal internal weaknesses. Keep it restricted.

Limitations: the script cannot verify evidence quality or whether risk actually fell. Code validation: `NOT_TESTED` in this vault.

Testing method: add an evidence reference to `T-002` and set its status to done; confirm only the overdue finding disappears.

## Advanced operation control

Operation is where plans meet reality. A useful discipline is to make each recurring task produce a record with the same core fields: date, performer, scope, outcome, and exception. Consistent fields make sampling fast.

Change is the main source of operational risk. A change record should be understandable by someone who was not present. Include the reason, the affected systems, the test evidence, the approver, and the rollback path.

### Operational exception check

Purpose: find overdue or unrecorded operational tasks.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `operations.json` and script as `check_operations.py`.

```json
[
  {"task": "Access review", "due": "2026-11-15", "performed": true, "evidence": "ticket-214"},
  {"task": "Restore test", "due": "2026-10-30", "performed": false, "evidence": ""}
]
```

```python
import json
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
items = json.loads(Path("operations.json").read_text(encoding="utf-8"))
for item in items:
    task = item.get("task", "?")
    due = date.fromisoformat(item.get("due", ""))
    if due < TODAY and not item.get("performed"):
        print(f"{task}: overdue and not performed")
    if item.get("performed") and not (item.get("evidence") or "").strip():
        print(f"{task}: performed but no evidence")
print(f"checked {len(items)} tasks")
```

Explanation: the script flags overdue unperformed tasks and performed tasks without evidence. Expected output is one line per issue and a count. Error handling: invalid dates raise `ValueError`. Security considerations: operational records reveal control gaps; restrict them. Limitations: the script does not verify evidence quality. Code validation: `NOT_TESTED`. Testing method: mark the restore test performed with evidence and confirm findings clear.

## Evaluation of treatment

Treatment evaluation should answer whether risk changed. Compare the current assessment with the previous one. If a risk level did not fall after a control was implemented, ask why. The control may not address the cause or may not operate as intended.

This evaluation is different from monitoring. Monitoring asks whether the control runs. Evaluation asks whether it helped. Both are needed.

## Where to go next

Read [[12-Clause-9-Performance-Evaluation]] for monitoring and audit. Read [[32-Risk-Evaluation-and-Treatment]] for treatment depth. The labs [[Risk-Assessment-Lab]] and [[Internal-Audit-Lab]] give practice in operation and evaluation.

## Summary

Clause 8 requires the organization to execute the plans. Risk assessment and treatment run on a schedule and after change. Controls are implemented, then verified. Treatment results are evaluated and fed into performance evaluation. Evidence must be dated, linked, and sampled across time. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
