---
title: SOC 2 Risk Assessment and Control Design
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - risk-assessment
  - control-design
  - risk-register
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-30 Rev. 1
---

# SOC 2 Risk Assessment and Control Design

> [!info]+ Key idea
>
> Risk assessment identifies what could prevent the system from meeting the selected criteria. Control design chooses safeguards that address those risks. The link between risk and control is what the auditor examines.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Risk and design concepts are explained here in original words.

## Introduction

A SOC 2 examination is risk-driven. The auditor does not expect every possible control. The auditor expects the organization to understand its risks and choose sensible responses.

Risk assessment and control design are two connected activities. Risk assessment finds and analyzes threats. Control design selects safeguards. If the link is weak, the report will show gaps.

This note explains both activities in original words. It includes a small Python example for scoring a fictional risk register. The example uses fictional data only.

## Risk Fundamentals

A risk is an event or condition that could harm an objective. In SOC 2, the objectives come from the selected categories.

A threat is a cause of harm. A threat may be a person, a defect, or an event. A vulnerability is a weakness that a threat can exploit. Risk combines the chance of a threat event with the impact if it happens.

A simple formula helps learning. Risk score equals likelihood multiplied by impact. This is a teaching model, not an official requirement. It gives a consistent way to compare risks.

Likelihood describes how often an event may occur. Impact describes the damage if it occurs. Both can use a small scale, such as one to five.

A risk register is the record of this work. It lists risks, owners, analysis, responses, and status. See [[06-Common-Criteria-Overview]].

## The Risk-to-Control Diagram

The diagram below shows the chain from objective to evidence. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Selected criteria"] --> B["Objectives"]
  B --> C["Risk identification"]
  C --> D["Likelihood and impact"]
  D --> E["Risk response decision"]
  E --> F["Control selection"]
  F --> G["Control owner"]
  G --> H["Control operation"]
  H --> I["Evidence"]
  I --> J["Auditor testing"]
  J --> K["Remediation"]
  K --> C
```

Read the diagram from top to bottom. Criteria become objectives. Objectives reveal risks. Risks are analyzed. The organization decides a response. The response becomes a control. The control has an owner. Operation produces evidence. The auditor tests the evidence. Remediation feeds back into risk identification. The loop shows that risk work is continuous.

## Step One: Set Objectives

Objectives come from the selected categories. A provider with availability in scope may set an objective to keep the dashboard reachable as promised. A provider with confidentiality in scope may set an objective to protect designated customer records.

Objectives should be measurable where possible. A vague objective is hard to test. A measurable objective names a target or a behavior.

The objectives should match the system description. A mismatch creates confusion. See [[16-SOC-2-Scope-and-System-Description]].

## Step Two: Identify Risks

Identification should be systematic. Useful sources include the following:

- Architecture review.
- Data flow analysis.
- Incident history.
- Vulnerability scans.
- Customer complaints.
- Vendor notifications.
- Threat intelligence.
- Staff workshops.

A workshop brings owners together. Each owner describes what could fail in their area. The facilitator records the risks in plain language.

A good risk statement names a specific failure. "A failed nightly load produces incomplete dashboard totals" is useful. "Security is weak" is not.

Risks should cover all selected categories. A provider often forgets availability and processing integrity risks because security gets more attention.

## Step Three: Analyze Risks

Analysis assigns likelihood and impact. A simple scale works.

Likelihood scale example:

- 1: Rare, expected less than once a year.
- 2: Unlikely, expected a few times a year.
- 3: Possible, expected monthly.
- 4: Likely, expected weekly.
- 5: Almost certain, expected daily.

Impact scale example:

- 1: Minor, little customer effect.
- 2: Low, limited disruption.
- 3: Moderate, noticeable customer effect.
- 4: High, serious customer effect.
- 5: Severe, major contract or safety effect.

The scales are illustrative. A provider should define its own. Consistency matters more than precision.

The score is likelihood times impact. A score of 1 to 4 may be low. 5 to 9 medium. 10 to 25 high. These bands are a teaching convention. The provider should set thresholds that fit its risk appetite.

## Step Four: Choose a Response

Four responses are common.

Reduce means apply controls to lower likelihood or impact. Most SOC 2 controls are risk reduction measures.

Accept means live with the risk. Acceptance should be explicit and approved by an owner. Monitoring should continue.

Avoid means change the plan so the risk no longer applies. Decommissioning an old server is an example.

Share means transfer part of the risk. Insurance and vendor contracts are examples. Sharing does not remove customer duties.

The response should be recorded in the register. The reason should be clear.

## Step Five: Select Controls

Control selection follows the response. A reduction response needs one or more controls.

Controls may be classified in several ways.

Preventive controls stop a problem before it happens. Access control and change approval are preventive.

Detective controls find a problem after it happens. Log alerts and reconciliation are detective.

Corrective controls restore after a problem. Backup restore and incident response are corrective.

Automated controls run by systems. Configuration checks and vulnerability scans are automated.

Manual controls rely on people. Access reviews and meeting minutes are manual.

A strong program uses a mix. Automated controls scale well. Manual controls add judgment. Detective controls catch failures in preventive controls.

## Step Six: Assign Owners and Evidence

Every control needs an owner. The owner ensures operation and evidence. The owner is not necessarily the person who performs every step.

Evidence should be named at design time. The organization should know what record will prove operation. This habit prevents gaps later. See [[22-SOC-2-Evidence-Register]].

## A Small Python Risk Scoring Example

The following script reads a fictional CSV risk register and prints risks above a threshold. It supports review planning. It does not replace judgment.

Purpose: rank fictional risks by a simple score.

Prerequisites: Python 3 is installed. Dependencies: only the Python standard library. Installation: install Python from the official source if needed. No third-party packages are required.

```python
import csv

THRESHOLD = 10

with open("fictional_risks.csv", newline="", encoding="utf-8") as handle:
    rows = csv.DictReader(handle)
    ranked = []
    for row in rows:
        likelihood = int(row["likelihood"])
        impact = int(row["impact"])
        score = likelihood * impact
        if score >= THRESHOLD:
            ranked.append((score, row["risk_id"], row["description"]))

for score, risk_id, description in sorted(ranked, reverse=True):
    print(f"{risk_id}: score {score} - {description}")
```

Explanation: the script opens a CSV file, reads each row, converts likelihood and impact to integers, multiplies them, and filters by a threshold. It sorts results from highest to lowest. The output format is one line per high risk with an identifier, score, and description.

Expected output format: lines such as `R-004: score 12 - Failed nightly load produces incomplete dashboard totals`. The exact output depends on the input file. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column raises a key error. A non-numeric value raises a value error. A production version should catch these and report clear messages.

Security considerations: the script reads local data only. It does not hardcode secrets. It should run in a trusted environment. Do not place real personal data in the sample file.

Limitations: the score is a teaching convention. It does not measure real probability. It ignores dependencies between risks. It should support discussion, not replace it.

Testing method: create a CSV with three rows, one above the threshold and two below. Confirm that only the high risk prints. Change the threshold and confirm the output changes.

## Control Design in Practice

A control design should be written clearly. A useful control statement includes the action, the owner, the frequency, and the evidence.

Weak statement: "We review access."

Strong statement: "The security lead reviews the privileged access list each quarter. The review result is recorded in TrackPoint with a date and reviewer name."

The strong statement is testable. The auditor can sample a quarter and inspect the record.

Control design should also state the risk it addresses. This link is the heart of the examination. A control with no risk link may be unnecessary. A risk with no control may need acceptance or a new design.

## Common Control Examples

The table below shows sample links for a fictional provider. These are learning examples, not requirements.

| Risk | Response | Control | Evidence |
|---|---|---|---|
| Former employee retains access | Reduce | Disable account within one business day of departure | Offboarding ticket with dates |
| Unapproved change breaks service | Reduce | Require approval and test before deployment | Change ticket with approval and test note |
| Backup cannot be restored | Reduce | Run quarterly restore test | Restore result record |
| Vendor outage stops service | Reduce | Review vendor status and report annually | Vendor review record |
| Processing error produces wrong totals | Reduce | Reconcile row counts and sums nightly | Reconciliation log |
| Low-impact cosmetic defect | Accept | Monitor and revisit annually | Risk acceptance note |

## How the Auditor Evaluates Design

The auditor reads the register and the control matrix. The auditor traces selected risks to controls. The auditor asks whether the control would address the risk if performed as described.

The auditor also checks that the risk assessment is current. A register last updated two years ago may not reflect the system.

In Type 2, the auditor then tests operation. A good design with no evidence still produces an exception. See [[13-SOC-2-Type-II]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It selects security and availability. Its fictional security lead, Jordan Lee, runs a risk workshop with four owners.

The workshop records fourteen risks. Two are high. One is "a failed nightly load produces incomplete dashboard totals." Its likelihood is 3 and impact is 4, giving a score of 12. The response is reduce. The control is nightly reconciliation of row counts and sums. The owner is the data lead. The evidence is a reconciliation log.

The second high risk is "an administrator leaves with active credentials." Its likelihood is 2 and impact is 5, giving a score of 10. The response is reduce. The control is account disable within one business day. The owner is the IT manager. The evidence is an offboarding ticket.

Jordan Lee records the scores in a fictional CSV file and runs the script above. The script prints the two high risks. The team reviews them at a monthly control meeting.

Harbor Assurance Group, LLP is the fictional auditor. It selects both high risks and traces them to controls. It samples four reconciliation logs and five offboarding tickets. One offboarding ticket was completed in three days. The report notes the exception. Northstar updates its process. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is copying a generic risk list. Risks must fit the system.

The second mistake is ignoring category coverage. Every selected category needs risks.

The third mistake is treating the numeric score as truth. Judgment still matters.

The fourth mistake is designing controls without evidence in mind. Evidence gaps appear later.

The fifth mistake is accepting risk without a named owner. Acceptance must be explicit.

The sixth mistake is never revisiting the register. Risk changes over time.

## Relationship to Other Frameworks

NIST SP 800-30 Rev. 1 provides general risk assessment guidance. It is older US government guidance and should be treated accordingly. NIST SP 800-53 Rev. 5 offers a control catalog. NIST Cybersecurity Framework 2.0 organizes risk work across six functions. These sources can inform the program. They are not official SOC 2 mappings. See [[02-AICPA-and-Trust-Services-Criteria]].

## Limitations

This note explains risk and design in original words. It does not reproduce official criteria. It does not assert an unverified revision label. The Python example is NOT_TESTED. The fictional example uses invented companies and data. Readers should confirm requirements from their auditor.

## Summary

Risk assessment identifies and analyzes events that could harm the selected objectives. Responses include reduce, accept, avoid, and share. Control design selects safeguards and links them to risks. Each control needs an owner and named evidence. Auditors trace risks to controls and test operation. The process is continuous.

## Running a Risk Workshop

A workshop turns risk assessment into a group activity. A good workshop has a clear agenda.

Start by listing the objectives from the selected categories. Read each objective aloud. Ask what could prevent it.

Use a data flow diagram. Walk through each step. Ask what could fail at each step.

Record risks in plain language. Avoid vague nouns. Name the failure.

Assign likelihood and impact. Discuss disagreements. The discussion is as valuable as the number.

Choose a response for each risk. Reduce, accept, avoid, or share. Name an owner.

Close the workshop with a summary. List the highest risks. Assign follow-up work.

Schedule the next workshop. A twice-yearly rhythm is common.

## Risk Register Fields in Detail

A register should be more than a list. Useful fields include the following.

Risk identifier. A unique label.

Description. A specific failure statement.

Category. The Trust Services Category affected.

Likelihood. A value on the chosen scale.

Impact. A value on the chosen scale.

Score. The product of likelihood and impact.

Response. Reduce, accept, avoid, or share.

Control. The control that implements the response.

Owner. The accountable person.

Review date. When the risk was last reviewed.

Status. Open, mitigated, or accepted.

A register with these fields supports both management and the auditor.

## Control Design Quality

A control statement should be testable. It should name the action, the owner, the frequency, and the record.

A weak statement says "access is controlled." A strong statement says "the security lead reviews the privileged access list each quarter and records the result."

A weak statement says "backups are tested." A strong statement says "the operations lead restores a sample database each quarter into an isolated environment and records row counts."

A strong statement tells the auditor what to ask for. It also tells the owner what to do.

## Control Types and Trade-offs

Preventive controls stop problems. Detective controls find them. Corrective controls restore. Automated controls scale. Manual controls add judgment.

A strong program uses a mix. MFA is preventive. Alerting is detective. Restore is corrective. Each covers a different gap.

Preventive controls alone are risky. A preventive control may fail silently. A detective control reveals the failure.

Detective controls alone are slow. They find problems after harm. A preventive control reduces the harm.

Automated controls are consistent. They also fail consistently if configured wrongly. Review the configuration.

Manual controls adapt well. They also drift. Training and scheduling help.

A provider should name the type for each control. The matrix can include this field. It helps balance the program.

## Risk Acceptance

Acceptance is a legitimate response. It should be explicit.

An accepted risk should name the reason. It should name the owner. It should name the review date.

A risk should not be accepted because a control is too hard to build. The owner should consider alternatives first.

An accepted risk may become unacceptable later. Change in the system or contracts can alter impact. Reassess.

Auditors read acceptance records. A record with a clear reason is credible. A blank field is not.

## Reference Data Risks

Reference data deserves a place in the register. A wrong rate or table affects many results.

The risk statement should name the data. The control should name the approval path. The evidence should show version history.

A provider should limit who can change reference data. A single editor is easier to control than a shared spreadsheet.

## Questions Readers Ask

Is the risk register current? Check the review dates.

Does every category have risks? Check the category column.

Do controls address risks? Trace a sample.

Are owners named? Check the owner column.

Are accepted risks explained? Read the reason.

## Risk Communication

A risk register is useful only when people read it. Communication should be regular.

Publish a summary to control owners. Show the risks they own. Show due dates.

Review the highest risks at a management meeting. Record decisions.

Tell customers about risks that affect them. A dependency risk may need disclosure.

Update the register after an incident. An incident reveals a risk that was underestimated.

## More on Control Evidence

A control should name its evidence at design time. This habit prevents gaps.

Evidence may be a ticket, a log, a report, a minute, or a configuration export. Each should have a source and a date.

A provider should test the export process early. A tool that cannot export history will cause problems.

A register should link control to evidence. See [[22-SOC-2-Evidence-Register]].

## Summary Revisited

Risk assessment finds and analyzes failure modes. Responses include reduce, accept, avoid, and share. Control design selects safeguards and links them to risks. Each control needs an owner and named evidence. Auditors trace risks to controls and test operation.

## More Risk Questions

Does the register cover all categories? Check the column.

Are risks specific to the system? Read the statements.

Are owners named? Check the column.

Are accepted risks explained? Read the reason.

Are reviews dated? Check the history.

## More Control Design Questions

Does each control name an action? Read the statement.

Does it name a frequency? Check.

Does it name evidence? Check.

Does it name an owner? Check.

Does it link to a risk? Trace it.

## Extended FAQ

Is a numeric score required? No. It is a teaching aid.

Which response is best? It depends on the risk and appetite.

Can risk be accepted? Yes, with an owner and a reason.

Does every risk need a control? No. Some are avoided or accepted.

Does every control need evidence? Yes, if it is to be tested.

How often should the register be reviewed? On a schedule and after major change.

## More on Workshop Facilitation

A facilitator should keep the discussion specific. Vague risks produce weak controls.

Ask participants to describe a recent near miss. Real events produce better risks than brainstorming alone.

Record the discussion. The record helps later reviewers understand why a response was chosen.

Close with a list of owners and dates. Without owners, the workshop produces no action.

## More Risk Scenarios

A new feature collects location data. The risk is unauthorized disclosure. The response is reduce. The controls are classification, access control, and notice review.

A vendor suffers an outage. The risk is service interruption. The response is reduce and share. The controls are vendor monitoring and a contract commitment.

A calculation changes. The risk is wrong results. The response is reduce. The controls are change approval and reconciliation.

A low-impact cosmetic defect appears. The risk is minor. The response is accept. The record names an owner and a review date.

Each scenario shows the same pattern. Name the failure. Analyze it. Choose a response. Select controls. Name evidence.

## Summary Revisited

Risk assessment identifies failure modes and chooses responses. Control design selects safeguards. Each control needs an owner and evidence. Auditors trace risks to controls and test operation. The process is continuous.

## More Evidence Design Questions

Does the control leave a record? If not, design one.

Does the record have a date? If not, add one.

Does the record name an owner? If not, add one.

Can the record be exported? If not, fix the tool.

Is retention long enough? If not, extend it.

## More Framework Notes

NIST SP 800-30 Rev. 1 is older guidance. Treat it as a source of ideas. NIST SP 800-53 Rev. 5 provides control detail. NIST CSF 2.0 organizes program work. None of these replaces the SOC 2 examination.

## More Risk Analysis Detail

Likelihood and impact scales should be defined in writing. A scale with no definition produces inconsistent scores.

A workshop should record disagreements. Two people may see the same risk differently. The reason should be captured.

A risk statement should be short. "A failed nightly load produces incomplete totals" is clear. A paragraph-long statement is hard to track.

A risk response should be approved. Acceptance by a person with authority is better than silence.

## More Control Selection Detail

A control should be proportional. A low-impact risk does not need an expensive control.

A control should be tested. A control that cannot be tested should be redesigned.

A control should be owned. A role name is stable across staff changes.

A control should be reviewed. A control that no longer fits the risk should be retired.

## More Python Notes

The scoring script in this note is a teaching aid. It multiplies two numbers. It does not measure real probability. It should not be used to make legal or safety decisions.

A production version would validate input types and handle errors. It would also protect the data file. The sample uses fictional values only.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
