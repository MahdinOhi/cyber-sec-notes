---
title: ISMS Clauses 4 to 10 Overview
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - clauses
  - isms
  - requirements
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# ISMS Clauses 4 to 10 Overview

> [!info]+ Key idea
>
> Clauses 4 through 10 form a management system cycle. They cover context, leadership, planning, support, operation, performance evaluation, and improvement. The annex adds control topics selected through risk treatment.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. Clause summaries here are paraphrases written for learning. This note does not quote standard text, assert an edition, or identify an amendment as verified.

---

## Purpose of the clause structure

The management system clauses describe how an organization runs security as a repeatable discipline. They apply regardless of industry, size, or technology. A software company and a hospital use the same structure at different scales.

The structure follows a familiar management logic. First the organization understands where it operates. Then leadership commits. Then it plans what to do. Then it provides resources and competence. Then it does the work. Then it checks results. Then it improves.

This structure matters because it prevents a narrow technical view. A team can install excellent tools and still fail the management clauses. For example, a company may have strong encryption and no management review. An auditor can find a nonconformity even though the encryption works.

> [!note]+ Clauses and annex are both in scope
>
> A common mistake is to study only the annex. Certification assessment covers the management system clauses as well as the selected annex topics. The clause notes in this category cover each one in turn.

## The seven clauses at a glance

| Clause | Short name | Central question | Main output |
|---|---|---|---|
| 4 | Context of the organization | Where and why does the system exist | Scope, issues, interested parties |
| 5 | Leadership | Who decides and takes responsibility | Policy, roles, commitments |
| 6 | Planning | What could go wrong and what will be done | Risk assessment, treatment, SoA, objectives |
| 7 | Support | What resources and competence are needed | Competence, awareness, communication, documents |
| 8 | Operation | How work is actually performed and checked | Operational plans, risk assessment execution, evaluation |
| 9 | Performance evaluation | How do we know the system works | Monitoring, audit, management review |
| 10 | Improvement | What changes after problems are found | Nonconformity, corrective action, improvement |

The table is a learning aid. It is not a reproduction of official titles or wording. Some public descriptions use slightly different short names. The meaning is stable.

```mermaid
flowchart TD
  C4["Clause 4 Context"] --> C5["Clause 5 Leadership"]
  C5 --> C6["Clause 6 Planning"]
  C6 --> C7["Clause 7 Support"]
  C7 --> C8["Clause 8 Operation"]
  C8 --> C9["Clause 9 Performance evaluation"]
  C9 --> C10["Clause 10 Improvement"]
  C10 --> C4
  C6 --> A["Annex control topics"]
  A --> S["Statement of Applicability"]
  S --> C8
```

The diagram shows two flows. The outer loop is continual improvement across the seven clauses. The inner branch shows planning feeding annex selection and the Statement of Applicability, which then feeds operation. This branch is the core logic of a risk-based system.

## Clause 4: Context of the organization

Clause 4 asks the organization to understand itself and its surroundings. It requires the organization to determine external and internal issues that affect the system, identify interested parties and their needs, define the scope, and establish the system.

The requirement is about decision inputs. A risk assessment that ignores a legal duty or a key customer need is incomplete. A scope that excludes a system holding important information is incomplete.

Technical interpretation: maintain a context register with issue identifiers, sources, affected assets, and dates. Link each issue to the risk assessment so that it influences criteria. Organizational interpretation: gather input from legal, HR, operations, sales, and IT rather than from security alone.

Evidence includes a scope document, an issues register, a list of interested parties with needs, and records of approval. Typical findings are a scope with no boundaries, an issues list that is never updated, and interested party needs that never reach risk criteria. Related annex topics include A.5 policies, A.6 organization, A.15 suppliers, A.18 compliance, and A.17 continuity. See [[07-Clause-4-Context-of-the-Organization]].

## Clause 5: Leadership

Clause 5 requires top management to demonstrate leadership and commitment. It covers the information security policy, roles and responsibilities, and management commitment to the system.

Leadership is tested through behavior and records. A signed policy is easy. A review meeting with real decisions is harder to fake. Auditors ask leaders what they did, not only what they signed.

Technical interpretation: encode roles in access systems where possible. A named owner should match a named account or group. Organizational interpretation: assign accountability to individuals, not departments, and give them authority to act.

Evidence includes an approved policy, a responsibility matrix, appointment records, and minutes of leadership reviews. Findings include a policy that contradicts actual practice, no named owners, and leaders who cannot describe their role. Related annex topics include A.5 policies and A.6 organization. See [[08-Clause-5-Leadership]].

## Clause 6: Planning

Clause 6 covers risk assessment, risk treatment, the Statement of Applicability, objectives, and plans for achieving them. It is the intellectual core of the system.

The organization defines a risk assessment approach, performs the assessment, evaluates risk against criteria, selects treatment, and records which annex controls are applicable and why. It also sets security objectives and plans to achieve them.

Technical interpretation: keep risk, control, and SoA records with stable identifiers and explicit links. Organizational interpretation: risk acceptance belongs to risk owners with business authority, not to the security team alone.

Evidence includes the risk method, assessment report, treatment plan, SoA, and objective plans. Findings include no approved criteria, a SoA with no reasons for inclusion or exclusion, and objectives that cannot be measured. Related annex topics span all themes because any theme can be selected as treatment. See [[09-Clause-6-Planning]], [[31-Risk-Identification-and-Analysis]], [[32-Risk-Evaluation-and-Treatment]], and [[33-Statement-of-Applicability]].

## Clause 7: Support

Clause 7 covers resources, competence, awareness, communication, and documented information. It asks whether people have what they need to run the system.

Competence means ability to perform work. It is demonstrated by education, training, or experience. Awareness means staff understand the policy, their contribution, and the consequences of nonconformity. Communication means information flows both down and up. Documented information must be controlled.

Technical interpretation: track training completion, version documents, and restrict obsolete copies. Organizational interpretation: plan for skill gaps and turnover, not only for initial training.

Evidence includes a training plan, completion records, awareness materials, a communication plan, and a document control register. Findings include expired training, uncontrolled documents, and staff who cannot state the policy. Related annex topics include A.7 human resource security, A.6 organization, and A.5 policies. See [[10-Clause-7-Support]].

## Clause 8: Operation

Clause 8 covers the execution of plans. It includes operational planning and control, information security risk assessment, information security risk treatment, and evaluation of results.

The distinction from clause 6 is important. Clause 6 establishes the method and the plan. Clause 8 performs the assessment and treatment as an operating activity and evaluates the outcome. Auditors look for evidence that the process actually runs on a schedule and produces current results.

Technical interpretation: automate collection where possible and keep timestamps. Organizational interpretation: make risk review a recurring business process with named participants.

Evidence includes dated risk assessments, treatment progress records, change records, and evaluation reports. Findings include a risk register last updated long ago, treatment actions with no owner, and no evaluation of whether controls reduced risk. Related annex topics include A.12 operations, A.14 acquisition, A.16 incident, and A.17 continuity. See [[11-Clause-8-Operation]].

## Clause 9: Performance evaluation

Clause 9 covers monitoring, measurement, analysis, evaluation, internal audit, and management review. It asks whether the system works.

Monitoring is routine observation. Measurement assigns values. Analysis interprets them. Internal audit is independent examination. Management review is a decision meeting at leadership level. These are different activities and each produces different records.

Technical interpretation: define metrics with owner, source, and decision rule. Organizational interpretation: protect auditor independence and require management to record decisions.

Evidence includes metric reports, audit plans and reports, auditor competence records, and management review minutes. Findings include metrics nobody uses, audits performed by control owners on their own work, and review minutes with no decisions. Related annex topics include A.18 compliance, A.12 operations, and A.5 policies. See [[12-Clause-9-Performance-Evaluation]] and [[36-Internal-Audit-and-Management-Review]].

## Clause 10: Improvement

Clause 10 covers nonconformity, corrective action, and continual improvement. It asks what happens when something fails.

A nonconformity is a failure to meet a requirement. A correction fixes the immediate issue. A corrective action removes the cause. Continual improvement raises the effectiveness of the system over time.

Technical interpretation: track actions to closure with dates and verification of effectiveness. Organizational interpretation: do not treat every finding as a personal failure; focus on process causes.

Evidence includes nonconformity records, root cause analysis, action plans, and effectiveness checks. Findings include repeated findings with no cause analysis and actions closed without verification. Related annex topics include A.16 incident management and A.18 compliance. See [[13-Clause-10-Improvement]].

## How the clauses and annex connect

The clauses describe the management process. The annex describes candidate control topics. The connection is made in clause 6 and executed in clause 8.

A risk identified under clause 6 is evaluated. Treatment selects an action. If the action is a control from an annex theme, that theme is marked applicable in the SoA. Clause 7 ensures people are competent to run it. Clause 8 runs it. Clause 9 checks it. Clause 10 improves it. Clause 4 and clause 5 frame the whole cycle.

> [!warning]+ Do not invert the logic
>
> Selecting every annex control first and then writing risks to justify them inverts the risk-based approach. An auditor can usually detect this because the risk register mirrors the control list too neatly and no exclusions are recorded.

## Practical example: a clause evidence checklist

The script below checks a small JSON register for missing clause evidence. It is a learning aid and not a certification tool.

Purpose: list clauses with no evidence reference.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `pathlib`).

Installation: save data as `clause_evidence.json` and script as `check_clause_evidence.py`.

```json
{
  "clauses": [
    {"id": "4", "name": "Context", "evidence": ["scope.pdf", "context-register.csv"]},
    {"id": "5", "name": "Leadership", "evidence": ["policy.pdf"]},
    {"id": "6", "name": "Planning", "evidence": []},
    {"id": "7", "name": "Support", "evidence": ["training.csv"]},
    {"id": "8", "name": "Operation", "evidence": ["risk-2026-q3.pdf"]},
    {"id": "9", "name": "Performance evaluation", "evidence": ["audit-report.pdf"]},
    {"id": "10", "name": "Improvement", "evidence": []}
  ]
}
```

```python
import json
from pathlib import Path

data = json.loads(Path("clause_evidence.json").read_text(encoding="utf-8"))
expected = {str(n) for n in range(4, 11)}
found = {item["id"] for item in data["clauses"]}

print("missing clauses: " + ", ".join(sorted(expected - found)))
for item in data["clauses"]:
    if not item.get("evidence"):
        print(f"clause {item['id']}: no evidence reference")
```

Explanation: the script compares stored clause identifiers against the expected set 4 through 10 and reports clauses with no evidence reference. The sample data flags clauses 6 and 10.

Execution: run `python check_clause_evidence.py` in the folder containing both files.

Expected output format: a `missing clauses:` line, then one line per clause without evidence.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys raise `KeyError`; validate the schema for production use.

Security considerations: file names can reveal audit timing. Keep the register controlled.

Limitations: a file reference does not prove the file exists or is adequate. Code validation: `NOT_TESTED` in this vault.

Testing method: add evidence to clause 6 and confirm the line disappears.

## Audit lifecycle diagram

The following diagram shows how a certification cycle relates to internal work. It is a learning model, not an official process chart.

```mermaid
flowchart TD
  A["Define scope"] --> B["Build ISMS"]
  B --> C["Operate and collect evidence"]
  C --> D["Internal audit"]
  D --> E["Management review"]
  E --> F["Corrective actions"]
  F --> C
  E --> G["Certification audit stage one"]
  G --> H["Certification audit stage two"]
  H --> I["Certificate decision"]
  I --> J["Surveillance audits"]
  J --> K["Recertification cycle"]
  K --> C
```

The diagram separates internal preparation from external assessment. Internal audit and management review prepare the system. Stage one normally reviews readiness and documents. Stage two examines operation. Surveillance continues after certification. Recertification restarts the cycle. Details of audit stages depend on certification body rules and accreditation requirements, which are not verified here. See [[37-Certification-Audit]].

## Advanced clause integration

The clauses form a system, not a checklist. A finding in one clause usually has a cause in another. Recognizing the pattern leads to better corrective action.

A late risk assessment often has its cause in clause 7. Nobody had assigned time for the work. A risk register that ignores a customer duty has its cause in clause 4. The interested party need was never recorded. A policy that staff ignore has its cause in clause 5 and clause 7. Leadership did not reinforce it and communication was weak.

An auditor who sees a clause 8 finding should ask which earlier clause failed. Fixing only clause 8 will produce the same finding next year.

### Clause dependency check

Purpose: find clause records with no linked upstream clause.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `clause_links.json` and script as `check_clause_links.py`.

```json
[
  {"clause": "8", "depends_on": ["6", "7"]},
  {"clause": "9", "depends_on": ["8"]},
  {"clause": "10", "depends_on": ["9"]},
  {"clause": "4", "depends_on": []}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("clause_links.json").read_text(encoding="utf-8"))
for item in items:
    clause = item.get("clause", "?")
    if clause != "4" and not item.get("depends_on"):
        print(f"clause {clause}: no upstream link")
print(f"checked {len(items)} clauses")
```

Explanation: the script requires an upstream link for every clause except clause 4, which starts the cycle. Expected output is one line per gap and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: the data reveals process structure; restrict it. Limitations: the links are a learning model, not an official mapping. Code validation: `NOT_TESTED`. Testing method: clear the upstream list for clause 9 and confirm the line appears.

## Clause and annex in review

A management review should consider both. Reports often focus on annex controls because they produce visible evidence. Clause performance deserves equal attention. Ask whether objectives were met, whether roles are current, and whether improvement actions closed.

An auditor will sample both. A system with strong controls but no management decisions still has findings.

## Where to go next

Each clause has its own note: [[07-Clause-4-Context-of-the-Organization]] through [[13-Clause-10-Improvement]]. For the control side start with [[14-Annex-A-Overview]]. For risk practice read [[31-Risk-Identification-and-Analysis]] and [[32-Risk-Evaluation-and-Treatment]]. For audit practice read [[36-Internal-Audit-and-Management-Review]] and the lab [[Internal-Audit-Lab]].

## Summary

Clauses 4 through 10 form a cycle of context, leadership, planning, support, operation, evaluation, and improvement. The annex provides control topics selected through risk treatment. Both clauses and annex topics are assessed. The Statement of Applicability is the bridge between risk decisions and control implementation. Edition-specific details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify related document numbers manually. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
