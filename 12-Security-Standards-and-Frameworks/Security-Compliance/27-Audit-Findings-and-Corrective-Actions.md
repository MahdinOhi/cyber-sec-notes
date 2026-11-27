---
title: Audit Findings and Corrective Actions
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Intermediate
tags:
  - security-compliance
  - audit-findings
  - root-cause-analysis
  - corrective-action
  - remediation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/27001
  - https://www.nist.gov/cyberframework
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# Audit Findings and Corrective Actions

This note explains how audit findings are written, ranked, investigated, and closed. It covers root cause analysis, corrective action planning, verification of effectiveness, and the metrics that show whether remediation works. All examples use the fictional Meridian DataWorks organization.

> [!info]+ Key idea
>
> A finding is a statement that a requirement was not met. A corrective action removes the cause of the finding, not just its symptom. A finding is closed only after someone verifies that the action worked. Without verification, closure is an opinion.

## Types of findings

Auditors use several labels. The labels help readers understand what happened.

- Nonconformity. A requirement was not met. This is the most serious category.
- Major nonconformity. A systemic failure or a failure that threatens the whole management system.
- Minor nonconformity. An isolated failure with limited effect.
- Observation. A practice that is not a breach but could become one or could improve.
- Opportunity for improvement. A suggestion with no breach attached.
- Exception. A term used in SOC 2 and PCI DSS reporting for a tested item that did not meet the criteria.

The distinction matters. A nonconformity demands correction. An observation demands consideration. Mixing them inflates or deflates the apparent health of a program.

> [!note]+ Source of labels
>
> Different frameworks use different words. ISO/IEC 27001 audit practice uses nonconformity. SOC 2 reports use exceptions. PCI DSS uses findings and compliance status. This note uses "finding" as the general word. It does not claim that the labels are interchangeable.

## Writing a good finding

A finding has four parts.

1. Criteria. The requirement that applies. State the source and version.
2. Condition. What was actually observed. State the count and the population.
3. Cause. Why the condition occurred. State what is known and what is still a hypothesis.
4. Effect. The risk or impact that follows.

A fifth part, recommendation, is optional but useful. The auditor suggests an outcome, not a specific product. The auditee owns the solution.

Example finding from the fictional internal audit at Meridian DataWorks:

```text
Finding F-2026-03 (fictional)
Criteria: Internal access control procedure requires revocation of access
within five business days of termination.
Condition: 4 of 20 sampled leaver accounts remained active on day 10.
Cause: HR termination feed reaches the identity platform once per week.
One termination in the sample was entered after the weekly run.
Effect: Former staff retain access to the analytics platform for up to
12 days. Risk of unauthorized data access.
Recommendation: Reduce feed latency and add an exception report.
```

Fictional data. No real organization is described. The condition uses a number and a population. The cause is a mechanism, not a person. The effect is a risk, not an accusation.

## Ranking severity

Severity combines impact and likelihood. The scale below is analytical guidance used in this vault. No standard defines these exact levels.

| Level | Meaning | Example | Target action time |
|---|---|---|---|
| Critical | Active exposure with high impact | Production admin credentials found in a public repository | Immediate containment |
| High | Significant control failure with plausible impact | Access reviews not performed for a quarter | 30 days |
| Medium | Isolated failure with moderate impact | Four of twenty leavers late | 60 days |
| Low | Minor gap with limited impact | Missing approval note on one ticket | 90 days |
| Observation | No breach but improvement possible | Manual step that could be automated | Next cycle |

Ranking is a judgment. Two auditors may rank the same condition differently. A written rubric reduces disagreement. Record who assigned the level and why.

> [!important]+ Severity is not compliance status
>
> A "low" finding can still be a nonconformity. A framework audit may require closure of every nonconformity regardless of internal severity. Do not use a low internal rating to ignore a contractual requirement.

## Root cause analysis

A symptom is what the auditor saw. A root cause is the deepest reason the control failed. Correcting a symptom prevents one repeat. Correcting a cause prevents a class of repeats.

Three simple methods:

1. Five Whys. Ask "why" repeatedly until the answer points to a process or a system, not a person. Stop when a change would prevent the whole class.
2. Fishbone diagram. Group possible causes into people, process, technology, and environment. Useful when several causes interact.
3. Barrier analysis. Identify the barriers that should have stopped the event and ask why each failed.

Worked example with the fictional leaver finding:

- Why were accounts active? Because the HR feed ran weekly.
- Why did a termination miss the run? Because HR entered it after the run.
- Why was entry late? Because the offboarding form had no deadline for HR entry.
- Why was there no deadline? Because the process defined a deadline for IT but not for HR.
- Why? Because the process was written from the IT perspective.

The root cause is a process design gap, not a slow feed. The fix is a shared deadline and an exception report. Simply reminding IT to check faster treats a symptom.

> [!warning]+ Avoid blame as a root cause
>
> "The analyst forgot" is not a root cause. Ask why the system allowed a forgetful moment to become a control failure. A good root cause leads to a change in process, tooling, or checks.

## The finding lifecycle

The diagram shows how a finding moves from discovery to closure. It is an analytical synthesis of common practice.

```mermaid
flowchart TD
  A["Detect condition"] --> B["Document criteria and evidence"]
  B --> C["Rank severity"]
  C --> D["Agree facts with auditee"]
  D --> E["Perform root cause analysis"]
  E --> F["Write corrective action plan"]
  F --> G["Contain immediate risk"]
  G --> H["Implement permanent action"]
  H --> I["Collect verification evidence"]
  I --> J{"Action effective?"}
  J -->|No| E
  J -->|Yes| K["Close finding"]
  K --> L["Monitor for recurrence"]
```

The loop back to root cause analysis is important. If verification fails, the cause was wrong or the action was incomplete. Reopening is not failure. Silent closure is.

A second view shows the three different actions that people often confuse.

```mermaid
flowchart LR
  S["Symptom: account still active"] --> C["Correction: disable this account"]
  S --> R["Root cause: no shared HR deadline"]
  R --> CA["Corrective action: deadline and exception report"]
  CA --> PA["Preventive action: apply the same design to all joiner-mover-leaver steps"]
```

Correction fixes the instance. Corrective action fixes the cause. Preventive action applies the lesson to similar areas before a finding occurs there.

## Corrective action plans

A corrective action plan, often shortened CAPA, contains:

- Finding identifier and severity.
- Root cause statement.
- Containment step, with owner and date.
- Permanent action, with owner and due date.
- Resources needed.
- Verification method and verifier.
- Effectiveness check date.
- Status and evidence links.

Ownership must be a named role, not a department. A due date must be a date, not "soon". The verifier should be independent of the implementer for high-severity items.

Meridian's plan for F-2026-03:

```yaml
finding_id: F-2026-03
severity: Medium
root_cause: "HR entry deadline absent from offboarding process"
containment:
  action: "Disable the four open accounts immediately"
  owner: "Identity lead"
  due: "2026-02-14"
permanent_action:
  action: "Daily HR feed plus exception report to HR and IT"
  owner: "HR systems lead"
  due: "2026-03-31"
verification:
  method: "Reperform leaver sampling for April 2026"
  verifier: "Internal audit"
  effectiveness_check: "2026-05-15"
status: Open
evidence:
  - "EV-2026-0112 daily feed job log"
  - "EV-2026-0130 April leaver sample"
```

Fictional data. The plan shows containment separate from the permanent fix. The verification method is a test, not a statement by the owner.

## Verification and effectiveness

Verification answers one question: did the action remove the cause? Three levels exist.

1. Evidence check. Did the artifact exist? A new procedure document was published. This is weak by itself.
2. Operation check. Did the control operate? The exception report ran every day in April.
3. Effectiveness check. Did the result improve? A fresh sample in April showed no late accounts.

Level 3 is the real closure test. A finding closed on level 1 often reappears. Meridian tracks a recurrence flag. If the same cause appears again within twelve months, the finding is reopened and the severity is raised.

## Disagreements and escalation

An auditee may disagree with a finding. Common reasons include wrong facts, wrong criteria, or a different interpretation. A good process handles this calmly.

1. State the disputed point in writing.
2. Reperform the test together.
3. Cite the exact criteria version.
4. Escalate to a governance body if needed.
5. Record the final decision, including a "not agreed" outcome with rationale.

An auditor should not remove a finding just to keep a report clean. An auditee should not accept a finding that is wrong. Both owe accuracy to the report reader.

## Metrics that show remediation health

| Metric | Definition | Why it matters |
|---|---|---|
| Open finding count | Findings not closed at period end | Backlog size |
| Average age | Mean days from open to close | Speed of remediation |
| Overdue rate | Open findings past due divided by open findings | Schedule discipline |
| Recurrence rate | Findings with a prior root cause divided by closed findings | Quality of root cause work |
| Verification pass rate | Effective actions divided by verified actions | Quality of fixes |
| Repeat auditor exceptions | Same exception in two periods | Persistent weakness |

Track trends, not single values. A falling open count with a rising recurrence rate means teams are closing quickly but not fixing causes.

## Practical: a small CAPA tracker

The script below reads a fictional YAML-like CSV of findings and reports overdue and recurrent items. It uses the standard library.

Purpose: give a compliance team a quick view of remediation debt. Prerequisites: Python 3.8 or later. Dependencies: none. Installation: install Python from the official source. No secrets are used.

```python
# capa_tracker.py
# Fictional data. NOT_TESTED unless executed locally.
import csv
from datetime import date

TODAY = date(2026, 11, 27)


def load(path):
    with open(path, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))


def report(rows):
    overdue = []
    recurrent = []
    for row in rows:
        if row["status"] != "Closed":
            due = date.fromisoformat(row["due"])
            if TODAY > due:
                overdue.append(row["id"])
        if row["recurrence"] == "Yes":
            recurrent.append(row["id"])
    return overdue, recurrent


if __name__ == "__main__":
    rows = load("capa.csv")
    late, again = report(rows)
    print("Overdue:", ", ".join(late) if late else "none")
    print("Recurrent:", ", ".join(again) if again else "none")
```

Example `capa.csv` with fictional rows:

```csv
id,status,due,recurrence
F-2026-03,Open,2026-03-31,No
F-2026-07,Closed,2026-05-15,Yes
F-2026-11,Open,2026-12-20,No
```

Expected output format: two labeled lines with comma-separated identifiers or the word `none`. The output above is illustrative and was not produced by execution. Error handling: invalid dates raise `ValueError`. A missing file raises `FileNotFoundError`. A production version should validate input. Security considerations: the data is fictional and contains no personal data. Limitations: the script does not store evidence links or verification results. Testing method: run with the CSV above and confirm one overdue and one recurrent identifier. Validation status: NOT_TESTED.

## Case study connection

Meridian's February 2026 internal audit raised seven findings. By November 2026, five were closed and two were open. One open finding was a recurrence of a prior-year issue in vendor onboarding. The team raised its severity after the recurrence flag fired. This story continues in [[31-Fictional-Organization-Case-Study]] and [[34-Remediation-Planning-Case-Study]]. The gap assessment that found the issues is in [[33-Gap-Assessment-Case-Study]].

## Advanced topics

- Conditional rating. Some frameworks rate findings by condition of the control, not by business impact. Keep both views if the contract requires it.
- Aggregation. Ten minor findings with one cause are one systemic problem. Group before ranking.
- Remediation backlogs. A backlog with no owner is a risk register in disguise. Feed open findings into risk management.
- Escalation paths. Critical findings should reach the governance body within a defined time.
- Evidence of closure. Store verification evidence with the finding. A closure note without a test is not closure.
- External audit follow-up. An external auditor may require evidence of internal verification before accepting closure.

## Summary

A good finding states criteria, condition, cause, and effect. Ranking uses impact and likelihood with a written rubric. Root cause analysis looks for a process or system reason, never a person. Corrective action contains the risk and removes the cause. Verification tests operation and effectiveness before closure. Metrics on age, overdue items, and recurrence show whether remediation is real.

### Finding labels in practice

The labels used by auditors depend on the engagement. Understanding the label prevents an internal team from misreading an external report.

- In an ISO/IEC 27001 audit, a nonconformity means a requirement was not met. A major nonconformity affects the whole management system. A minor nonconformity is isolated. An observation is not a breach.
- In a SOC 2 examination, an exception describes a control that did not operate as described during the period. The examiner's report explains the exception. It does not rank it with the internal severity scale.
- In PCI DSS validation, a requirement can be in place, not in place, or not applicable. A finding may also be marked as a compensating control situation.

Meridian keeps an internal severity field and a separate external label field. A high internal finding can appear as a SOC 2 exception. A medium internal finding can be a minor nonconformity. The two fields are not converted into each other.

> [!note]+ External labels belong to the auditor
>
> Only the auditor can assign an external label. The internal team can prepare a draft, but the report uses the auditor's wording. Never rewrite an external finding to soften it.

### Three root cause examples

The first example is the leaver finding already discussed. The root cause was a process design gap. The fix was a shared deadline and a feed.

The second example is F-2026-05, missing change approvals. Five Whys:

- Why were approvals missing? Because the free-text field did not require an identity.
- Why did the field not require an identity? Because the ticket form was designed for speed.
- Why was speed chosen? Because engineers complained about a previous slow form.
- Why was there no compromise? Because the change board never reviewed the form.
- Why? Because form configuration was not in the change board's scope.

The root cause was a governance gap in form ownership. The fix assigned the form to the change board and required an approver identity.

The third example is the expired TLS waiver, F-2026-11. Five Whys:

- Why was the waiver still active? Because nobody reviewed the expiry.
- Why was the expiry not reviewed? Because no alert was attached to the date.
- Why was there no alert? Because waivers were stored in a document, not a system.
- Why were they in a document? Because the waiver process was created before the GRC tool.
- Why was it not migrated? Because no owner was assigned to the migration.

The root cause was an unowned migration. The fix assigned an owner and moved waivers into the system with expiry alerts. These examples show that root causes are usually about ownership or design.

### Verification test design

A verification test should be planned at the same time as the corrective action. Meridian uses a four-field verification design.

| Field | Question | Example |
|---|---|---|
| Population | What full set will be examined? | All leavers in April 2026 |
| Method | How will the test be performed? | Recompute elapsed days from HR record |
| Criterion | What counts as success? | Zero accounts beyond 5 business days |
| Independent verifier | Who performs the test? | Internal audit, not the implementer |

The criterion must be binary or numeric. "Improved process" is not a criterion. "Zero late accounts in 20 sampled items" is a criterion.

Verification can fail for three reasons. The action was not implemented. The action was implemented but ineffective. The original root cause was wrong. Each requires a different response. Reopen the finding and repeat root cause analysis rather than closing with a new excuse.

### Escalation matrix

Meridian uses a written escalation matrix for overdue findings.

| Days overdue | Action | Audience |
|---|---|---|
| 1 to 10 | Reminder to owner | Control owner |
| 11 to 30 | Escalate to function lead | Function lead and compliance |
| 31 to 60 | Escalate to CISO | CISO and steering committee |
| More than 60 | Board notification and risk acceptance decision | Board |

The matrix removes judgment from escalation. A lead does not have to decide whether to embarrass a colleague. The rule does it. This is the same discipline used in [[30-Compliance-Dashboards-and-Reporting]] for dashboard thresholds.

### A disagreement example

In February 2026, the identity lead disputed F-2026-03. He argued that the five-day clock should start when HR entered the termination, not when the employee left. The auditor reread the procedure. The procedure said "termination date," not "entry date." The auditor performed the test again with the same result.

The disagreement was recorded in the working paper. The final decision was to keep the finding and clarify the procedure language. The identity lead agreed to the clarification. The finding remained open until the automated feed reduced the elapsed time. The process mattered. Both parties could state their case, and the criteria decided the outcome.

### Detailed practical: a root cause worksheet

The worksheet below is fictional. It can be copied into a text editor and completed for any finding.

```text
Root cause worksheet (fictional)
Finding ID: F-2026-11
Condition: TLS 1.0 waiver expired without review
Criteria: Waiver procedure requires review before expiry
Why 1: Nobody reviewed the expiry
Why 2: No alert was attached to the expiry date
Why 3: Waivers lived in a document, not a system
Why 4: The process predated the GRC tool
Why 5: No owner was assigned to migrate waivers
Root cause statement: The waiver process was migrated without an accountable owner
Contributing factors: Document-based storage, no expiry alert
Corrective action: Assign owner, migrate waivers, enable expiry alerts
Preventive action: Require an owner field for every migrated process
Verification: Sample 10 waivers in June and confirm active expiry alerts
Effectiveness check: No expired waiver for two consecutive quarters
```

Purpose: turn a chain of questions into an actionable statement. Prerequisites: a finding and an agreed criterion. Dependencies: none. No secrets. The root cause statement is about a system and an owner, not a person.

Expected output: a signed worksheet attached to the corrective action. Error handling: if the chain ends in a person's name, continue asking why. Security considerations: the worksheet can reveal process weaknesses. Restrict access. Limitations: Five Whys can oversimplify a problem with several independent causes. Use fishbone analysis when several causes interact. Testing method: ask a second person to derive the same root cause from the worksheet. Validation status: NOT_TESTED.

### Metrics pitfalls

- A falling open count can mean fast closure or poor finding quality. Pair it with recurrence rate.
- A low recurrence rate can mean that repeat findings are not being recognized. Review identifiers carefully.
- Average age hides outliers. Show the oldest open item.
- Verification pass rate can be gamed if verifiers are chosen by implementers. Record independence.
- Counting findings across frameworks can double count one condition. Deduplicate by root cause.

Meridian's November 2026 dashboard showed five closed, two open, and one reopened item. The reopened item was the vendor onboarding finding. It was raised again after a new vendor was onboarded without review. The recurrence flag caught it. That is the value of tracking root causes rather than titles.

### Closure checklist

A finding should be closed only when every item below is true.

- The root cause statement names a process or system, not a person.
- Containment happened and is recorded.
- The permanent action is implemented.
- Verification evidence exists and is dated after the fix.
- The verifier did not implement the fix.
- The effectiveness check passed.
- The residual risk is within appetite or formally accepted.
- Any new control has an owner.
- The risk register and the mapping were updated if needed.
- The closure was approved by a role other than the implementer.

Meridian's reviewer uses this checklist before signing a closure. A failed item returns the finding to `In progress`. The checklist is not a formality. It caught the TLS waiver closure attempt, where the implementer had attached a policy document but no expiry alert configuration.

### Roles during remediation

Four roles appear in a corrective action. Confusing them creates weak closure.

- The finder raised the condition. The finder does not have to agree with the fix, but should confirm that the fix addresses the observed condition.
- The owner is accountable for delivery. The owner may delegate implementation but remains accountable.
- The implementer performs the work. The implementer must not be the sole verifier.
- The verifier tests the result. The verifier reports to the governance body, not to the implementer.

In small teams one person may hold two roles. When that happens, record the overlap and add a compensating review. Meridian's internal auditor verified findings that the platform lead fixed. The platform lead could not close his own work.

## References

- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition requires manual verification. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
