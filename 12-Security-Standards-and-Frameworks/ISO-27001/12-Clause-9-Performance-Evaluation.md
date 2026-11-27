---
title: Clause 9 Performance Evaluation
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - clause-9
  - monitoring
  - internal-audit
  - management-review
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - ISO/IEC 27007 audit guidance public summaries
---

# Clause 9 Performance Evaluation

> [!info]+ Key idea
>
> Clause 9 asks whether the system works. It separates routine monitoring, independent internal audit, and management review. Each produces different records and different decisions.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. Requirements are paraphrased for learning. No standard text is quoted, and no edition, amendment, or certification stage rule is asserted as verified.

---

## Requirement in original words

The organization must monitor, measure, analyze, and evaluate the information security management system. It must conduct internal audits at planned intervals and carry out management reviews. The results must be recorded and used as input to improvement.

This is a paraphrase. The official wording is copyrighted and is not reproduced here. A real implementation must read the official document and record the edition used.

## Purpose of the clause

A system without evaluation cannot tell whether it works. Clause 9 provides three distinct evaluation mechanisms.

Monitoring and measurement answer whether routine controls operate. Internal audit answers whether the system conforms to its own rules and to the standard. Management review answers whether the system remains suitable, adequate, and effective.

These mechanisms are not interchangeable. A dashboard cannot replace an audit. An audit cannot replace a management decision. A management meeting without data is a discussion, not a review.

> [!note]+ Why independence matters
>
> An operator who audits their own work tends to miss gaps. Internal audit should be independent of the activity being audited. In a small organization this can be achieved with a separate reporting line or an external auditor.

## Monitoring and measurement

Monitoring is routine observation of the system. Measurement assigns values to what is observed. Analysis looks for patterns. Evaluation judges whether the results are acceptable against criteria.

The organization decides what to monitor. Useful areas include the following.

- Status of risk treatment actions.
- Completion and timeliness of control evidence.
- Number and age of open nonconformities.
- Incident counts and time to close.
- Training completion and competence gaps.
- Backup test results and restore times.
- Changes to systems and suppliers.
- Results of control checks.

A useful measure has a name, a definition, an owner, a data source, a frequency, a target, and a decision that it informs. A number without a decision is decoration.

Targets are local decisions. The standard does not prescribe them. A target should be realistic and linked to risk. For example, a high-risk treatment action may have a shorter allowed delay than a low-risk documentation update.

## Internal audit

Internal audit is a planned, independent examination. It checks whether the system conforms to the organization's own procedures and to the requirements the organization has adopted. It also checks whether the system is effectively implemented and maintained.

A basic internal audit program includes the following elements.

- An audit plan with scope, criteria, frequency, methods, and auditors.
- Auditor selection based on competence and independence.
- Preparation, including document review and a checklist.
- Fieldwork, including interviews, observation, and record sampling.
- Findings recorded with evidence and criteria.
- A report to relevant management.
- Correction and corrective action, followed by verification.

```mermaid
flowchart TD
  A["Define audit objectives"] --> B["Select audit criteria"]
  B --> C["Choose competent independent auditors"]
  C --> D["Prepare checklist and sample plan"]
  D --> E["Conduct fieldwork and collect evidence"]
  E --> F["Record findings against criteria"]
  F --> G["Report to management"]
  G --> H["Correction and corrective action"]
  H --> I["Verify effectiveness"]
  I --> A
```

The diagram shows the audit lifecycle as a loop. The last step returns to objectives because verified results shape the next audit. Auditors should record what they observed, not only what they concluded. An observation with a date, a document identifier, and an interviewee is reviewable. A conclusion without evidence is not.

## Management review

Management review is a meeting or set of meetings led by top management. It considers whether the system continues to suit the organization and achieve its objectives. It is not a status presentation by the security team. It is a decision forum.

Typical inputs include the following.

- Results of monitoring and measurement.
- Internal and external audit results.
- Incident and nonconformity information.
- Status of corrective actions.
- Changes in context, scope, and interested party needs.
- Risk assessment and treatment results.
- Feedback from suppliers and customers.
- Resource needs and competence gaps.
- Opportunities for improvement.

Typical outputs include decisions on improvement, changes to the system, resource allocation, revised objectives, and any need for further assessment.

Minutes should record decisions and owners. A minute that says "security was discussed" has no audit value. A minute that says "budget approved for a second administrator by 2026-12-15, owner operations director" is evidence.

> [!warning]+ Management review is not a certification audit
>
> Internal management review is an organizational activity. A certification audit is performed by an external certification body. Do not describe one as the other.

## Technical interpretation

Evaluation depends on reliable data. Useful technical practices include the following.

- Define measures in a machine-readable catalogue with owner and source.
- Generate evidence exports on a fixed schedule.
- Keep audit samples with links to original records.
- Track nonconformities with identifiers and status.
- Automate reminders for overdue reviews and actions.
- Preserve raw data so a conclusion can be checked.

A common failure is to compute a single overall score and treat it as proof of compliance. The standard does not require such a score. A score can hide a serious gap in one area. Keep findings visible at the level where action can be taken.

## Organizational interpretation

Evaluation can feel threatening. Staff may hide problems before an audit. Good audit culture treats findings as information for improvement. Leadership sets that tone by asking what happened and what changed, not by punishing the first messenger.

Independence must be real. If an auditor reports to the person whose work they audit, their findings may be softened. Document the reporting line.

## Workflow

A practical clause 9 workflow follows these steps.

1. Define measures with definitions, owners, and decision rules.
2. Collect and review monitoring data at planned intervals.
3. Plan internal audits based on risk and past findings.
4. Select auditors and confirm independence.
5. Perform audits and record evidence-based findings.
6. Report findings and assign actions.
7. Prepare management review inputs from all sources.
8. Hold the review and record decisions.
9. Track actions to closure and verify effectiveness.
10. Feed verified results into clause 10 improvement.

The cycle repeats. Audit plans should change when risk changes. If a risk has recently increased, audit that area sooner.

## Example: a quarterly evaluation cycle

A mid-size manufacturer reviews its system each quarter. Monitoring data shows that backup tests are late in two of three months. Internal audit samples six controls and finds that one procedure is followed in four cases out of five. Management review receives the data, the audit report, incident trends, and the status of last quarter's actions.

The review makes three decisions. The backup owner gets an assistant and a new calendar rule. The procedure with four of five compliance is rewritten with the team that performs it. A second audit of backup and access control is scheduled for the next quarter because both relate to a high risk.

The minutes record each decision, an owner, and a date. Two months later, effectiveness is checked. Backup tests are on time and the procedure passes five of five samples. The findings are closed with evidence, not with a statement that they were discussed.

## Evidence expected

An auditor looks for the following.

- A monitoring plan with defined measures.
- Dated measurement reports.
- An audit program and audit plan.
- Auditor competence and independence records.
- Audit checklists, samples, and reports.
- Nonconformity records with criteria and evidence.
- Management review agenda, inputs, minutes, and decisions.
- Records of action closure and effectiveness verification.

## Common audit findings

- Measures are collected but never reviewed.
- Audit is performed by the control owner.
- Findings lack evidence or criteria.
- Management review minutes contain no decisions.
- The same finding repeats across cycles.
- Corrective actions are closed without checking effectiveness.
- Audit scope excludes high-risk areas.

## Related Annex A control themes

- A.5 Policies sets the criteria against which conformance is checked. See [[15-A.5-Information-Security-Policies]].
- A.12 Operations supplies many monitored controls. See [[22-A.12-Operations-Security]].
- A.16 Incident management supplies event data. See [[26-A.16-Incident-Management]].
- A.18 Compliance supplies legal and contractual checks. See [[28-A.18-Compliance]].

## Practical example: audit finding tracker

The script below summarizes open findings by severity and age. It is a learning example.

Purpose: list findings that need management attention before a review meeting.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`csv`, `datetime`, `pathlib`).

Installation: save data as `findings.csv` and script as `check_findings.py`.

```csv
finding_id,criteria,severity,raised,status,owner
F-001,Procedure ACC-04 step 3,low,2026-10-01,closed,Team Lead
F-002,Backup test schedule,high,2026-09-15,open,IT Operations Lead
F-003,Policy communication,medium,2026-10-20,open,HR Manager
```

```python
import csv
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
ESCALATE_DAYS = 60

with Path("findings.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

for row in rows:
    fid = row.get("finding_id", "?")
    status = (row.get("status") or "").strip().lower()
    if status == "closed":
        continue
    try:
        raised = date.fromisoformat(row.get("raised", ""))
    except ValueError:
        print(f"{fid}: bad raised date")
        continue
    age = (TODAY - raised).days
    if age >= ESCALATE_DAYS:
        print(f"{fid}: {row.get('severity')} open for {age} days")

print(f"reviewed {len(rows)} findings")
```

Explanation: the script lists open findings older than 60 days. The threshold is a local rule for this exercise, not a standard requirement. Closed findings are skipped but still counted in the summary.

Execution: run `python check_findings.py` from the folder containing both files.

Expected output format: one line per aged open finding, followed by a count line.

Error handling: invalid dates become reported problems. A missing file raises `FileNotFoundError`.

Security considerations: findings may reveal vulnerabilities. Restrict the file and the output.

Limitations: the script does not judge whether closure was effective. Code validation: `NOT_TESTED` in this vault.

Testing method: change `F-003` status to closed and confirm its line disappears.

## Advanced evaluation design

Evaluation has three layers. Monitoring watches controls. Audit checks conformance. Management review decides change. A weakness at one layer cannot be fixed by adding more of another. More monitoring does not replace a management decision.

Metrics should be few. A useful set covers risk treatment status, evidence completeness, overdue actions, incident trends, and training currency. Each metric needs a definition and a decision. A metric that changes with no response should be removed.

### Metric definition check

Purpose: find metrics with no owner or decision rule.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `metrics.json` and script as `check_metrics.py`.

```json
[
  {"metric": "Open high risks", "owner": "Risk Lead", "decision": "Escalate if over 5"},
  {"metric": "Training completion", "owner": "", "decision": ""}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("metrics.json").read_text(encoding="utf-8"))
for item in items:
    name = item.get("metric", "?")
    if not (item.get("owner") or "").strip():
        print(f"{name}: no owner")
    if not (item.get("decision") or "").strip():
        print(f"{name}: no decision rule")
print(f"checked {len(items)} metrics")
```

Explanation: the script requires an owner and a decision rule. Expected output is one line per gap and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: metrics reveal risk posture; restrict them. Limitations: the script does not judge whether a decision rule is useful. Code validation: `NOT_TESTED`. Testing method: complete the second row and confirm findings clear.

## Audit independence revisited

Independence is a relationship, not a title. An auditor should not report to the person whose work they audit. They should not be asked to soften a finding. Management should respond to findings rather than to the messenger.

In small organizations, an external auditor may be the practical option. Agree the scope and criteria in advance. Keep the report even if no findings are raised.

## Where to go next

Read [[36-Internal-Audit-and-Management-Review]] for the combined practice and the lab [[Internal-Audit-Lab]]. Read [[13-Clause-10-Improvement]] for what happens after findings. Read [[37-Certification-Audit]] for the external audit distinction.

## Summary

Clause 9 requires monitoring, internal audit, and management review. Monitoring watches routine controls. Internal audit provides independent examination. Management review produces decisions. Evidence must show criteria, observations, decisions, and verified closure. No overall score is required by the standard. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify audit guidance document manually. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
