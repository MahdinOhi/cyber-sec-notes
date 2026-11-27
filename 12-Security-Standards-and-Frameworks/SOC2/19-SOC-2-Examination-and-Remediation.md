---
title: SOC 2 Examination and Remediation
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - examination
  - remediation
  - findings
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# SOC 2 Examination and Remediation

> [!info]+ Key idea
>
> The examination is a structured engagement that ends with an opinion. Findings describe gaps. Remediation fixes them and verifies the fix. The cycle continues after the report is issued.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Examination concepts are explained here in original words.

## Introduction

The examination is the formal part of SOC 2 work. It involves planning, fieldwork, evaluation, and reporting. Many organizations find the process stressful because the auditor asks for records and interviews staff.

Stress drops when preparation is good. The auditor is not trying to trick the organization. The auditor needs evidence to support an opinion. Clear records make the work faster.

Findings are a normal part of the process. A finding is not a failure of the whole program. It is a gap that needs attention. What matters is how the organization responds.

This note explains the examination and remediation process in original words. It does not reproduce official standards.

## The Examination Flow

The diagram below shows the engagement stages. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Engagement agreement"] --> B["Planning and scoping"]
  B --> C["Risk and control walkthrough"]
  C --> D["Evidence request list"]
  D --> E["Fieldwork and sampling"]
  E --> F["Findings and exceptions"]
  F --> G["Draft report"]
  G --> H["Management review"]
  H --> I["Final report and opinion"]
  I --> J["Remediation plan"]
  J --> K["Verification"]
  K --> L["Next engagement"]
```

Read the diagram in order. The engagement starts with an agreement. The auditor plans and scopes. A walkthrough confirms how controls work. The auditor requests evidence. Fieldwork includes sampling. Findings are documented. A draft report goes to management. The final report carries the opinion. Remediation follows. Verification closes the loop.

## Stage One: Engagement Agreement

The engagement agreement defines the work. It names the system, the report type, the period, and the criteria basis. It also sets fees and responsibilities.

The organization should read the agreement carefully. A mismatch here is expensive. If the customer needs Type 2 and the agreement says Type 1, the whole effort is misdirected.

The agreement should state the auditor's independence. Independence protects the credibility of the opinion.

## Stage Two: Planning and Scoping

The auditor plans procedures based on scope and risk. The auditor reads the system description and the risk register. The auditor identifies controls that address each selected criterion.

The auditor also considers subservice organizations and CUECs. A carved-out vendor changes the testing approach. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

The organization should assign a point of contact. A single coordinator reduces confusion. Control owners should know they may be asked for evidence.

## Stage Three: Walkthroughs

A walkthrough is a guided explanation. The control owner describes the process. The auditor asks questions and traces one example from start to finish.

Walkthroughs help the auditor understand design. They also reveal gaps between the written procedure and actual practice.

A good walkthrough uses a real example. For change management, the owner opens a recent ticket and shows the approval, test, and deployment note. This is stronger than describing the process in the abstract.

Walkthrough notes become workpapers. Workpapers are the auditor's records of evidence and conclusions.

## Stage Four: Evidence Requests

The auditor sends an evidence request list. The list names the records needed and the format.

The organization should respond with complete sets. A partial response leads to follow-up requests. Each record should be labeled with a control identifier where possible.

A fictional evidence register makes this easy. The coordinator looks up the control and provides the listed records. See [[22-SOC-2-Evidence-Register]].

If a record does not exist, the organization should say so. A missing record is a finding. A fabricated record is a serious ethical problem.

> [!warning]+ Never fabricate evidence
>
> Creating false records or backdating them destroys trust and may have legal consequences. Report the gap honestly instead.

## Stage Five: Fieldwork and Sampling

Fieldwork is the testing phase. The auditor selects samples from populations. A population might be all production changes in the period.

The auditor checks attributes. For a change ticket, attributes may include approval, test evidence, and deployment note. A missing attribute becomes a deviation.

The auditor may also inspect configurations. A firewall rule set or an MFA setting can be examined directly.

Interviews supplement documents. The auditor may ask a control owner how a review is performed. The answer should match the procedure.

Fieldwork often takes weeks. The organization should respond quickly to questions.

## Stage Six: Findings and Exceptions

A finding describes a gap. Findings may relate to design or operation.

Common findings include the following:

- A control owner was not assigned.
- A review was performed late.
- A ticket lacked approval or test evidence.
- A policy was not approved or was stale.
- A risk register omitted a selected category.
- A vendor review was not performed.
- Evidence was missing for part of the period.

Each finding should state the condition, the criteria, the cause, and the effect. This structure helps remediation.

Condition means what was observed. Criteria means what was expected. Cause means why the gap happened. Effect means what risk the gap creates.

The auditor may ask management for a response. Management should agree, disagree, or provide context.

## Stage Seven: Draft Report and Management Review

The auditor prepares a draft report. It includes the system description, the opinion, and test results for Type 2.

Management reviews the draft for accuracy. A factual error in the system description should be corrected. Management should not try to change an accurate finding.

This stage is also a chance to add context. An exception may have a reasonable explanation. The report can include that context if the auditor agrees.

## Stage Eight: Final Report and Opinion

The final report carries the auditor's opinion. The opinion refers to the selected criteria and the system description.

A clean opinion supports the claims. A qualified opinion indicates a limitation or deficiency. An adverse opinion means the controls did not meet the criteria.

The report is restricted for SOC 2. It is shared under a non-disclosure agreement. A bridge letter may cover the gap after the period ends.

## Remediation in Detail

Remediation is the work of fixing findings. It should be structured.

Step one is acknowledgement. The owner accepts the finding and confirms the facts.

Step two is root cause analysis. The owner asks why the gap happened. A late review may be caused by an unclear schedule. A missing approval may be caused by a weak procedure.

Step three is design of the fix. The fix should address the cause, not just the symptom. Training alone may not fix a broken workflow.

Step four is implementation. The new procedure or control is deployed.

Step five is verification. Evidence shows the fix works. Verification should happen after implementation, not at the same moment.

Step six is closure. The finding is marked closed with a date and a verification note.

> [!important]+ Verify, do not assume
>
> A finding is closed only when evidence proves the fix. A statement that "the team will do better" is not verification.

## Tracking Remediation

A remediation tracker should include the following fields:

- Finding identifier.
- Description.
- Severity.
- Criteria reference.
- Owner.
- Root cause.
- Planned action.
- Due date.
- Status.
- Verification evidence.
- Closure date.

The tracker should be reviewed at a management meeting. Minutes show oversight. See [[06-Common-Criteria-Overview]] for monitoring.

## Bridge Letters

A bridge letter covers the interval between the end of the report period and a later date. It is a short statement from the auditor. It may say that no changes came to the auditor's attention that would affect the opinion.

A bridge letter is not a new report. It does not include new testing. A customer should treat it as a limited update.

A provider should request one when the gap is significant. A six-week gap is common. A twelve-month gap is not covered well by a short letter.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It undergoes a Type 2 examination for a twelve-month period.

Harbor Assurance Group, LLP is the fictional auditor. During fieldwork, the auditor selects twenty change tickets. One ticket has approval recorded one day after deployment. Another ticket has no test note.

The auditor issues two findings. Northstar's compliance manager, Priya Raman, assigns them to owners. The first finding's root cause is an emergency change path with no same-day documentation rule. The fix adds a rule and a reminder in TrackPoint, a fictional ticket system. The second finding's root cause is a procedure that did not name the test evidence field. The fix updates the procedure and adds a required field.

Priya implements both fixes in month ten. She verifies them by sampling three new tickets in month eleven. Both samples are complete. The findings are closed with verification notes.

The final report describes the two exceptions and the remediation. Riverbend Retail is a fictional customer. It accepts the report because the cause and fix are clear. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is hiding findings. Honesty protects the engagement.

The second mistake is treating a finding as a personal failure. Findings are normal.

The third mistake is fixing only the symptom. Root cause work matters.

The fourth mistake is closing findings without verification. They return later.

The fifth mistake is assuming a bridge letter equals a new report. It does not.

The sixth mistake is disputing accurate findings without evidence. Context is useful. Denial is not.

## Relationship to Other Concepts

Readiness reduces findings. See [[15-SOC-2-Readiness-Assessment]].

Evidence collection supports fieldwork. See [[18-SOC-2-Policy-and-Evidence-Collection]].

The report's limits matter after remediation. See [[20-SOC-2-Limitations]].

## Limitations

This note explains examination and remediation in original words. It does not reproduce official standards. It does not assert an unverified revision label. The fictional example uses invented companies and tools. Readers should confirm engagement details from their auditor.

## Summary

The examination moves from agreement through planning, walkthroughs, evidence, fieldwork, and reporting. Findings describe gaps with condition, criteria, cause, and effect. Remediation fixes root causes and verifies the fix. A bridge letter gives limited coverage after the period. Honest handling of findings protects credibility.

## Detailed Examination Stages

The engagement agreement sets expectations. It names the system, the report type, the period, and the criteria basis. It states fees and responsibilities. It confirms auditor independence.

Planning follows. The auditor reads the system description, the risk register, and the control matrix. The auditor identifies controls for each criterion. The auditor considers vendors and CUECs.

Walkthroughs come next. A control owner explains a process. The auditor traces one real example. The auditor asks questions. Differences between procedure and practice appear here.

Evidence requests follow. The auditor sends a list. The coordinator gathers records. Missing records are reported honestly.

Fieldwork includes sampling and interviews. The auditor checks attributes. The auditor records workpapers.

Findings are documented. Each describes condition, criteria, cause, and effect.

A draft report goes to management. Factual errors can be corrected. Accurate findings should be accepted.

The final report carries the opinion. Remediation follows.

## Auditor Communication

Auditors ask direct questions. A provider should answer with records.

A common question is how a control works. Answer with the procedure and a real example.

Another is when the control ran. Answer with dates.

Another is who owns it. Answer with a name or role.

Another is what happens when it fails. Answer with the deficiency process.

A provider should not guess. If a record is missing, say so. A wrong answer damages trust.

A single coordinator should handle requests. The coordinator tracks each request and response. The log becomes evidence of cooperation.

## Workpapers and Their Role

Workpapers are the auditor's records. They contain evidence and conclusions. A provider does not normally receive them.

The report summarizes the work. The reader sees the opinion and the test descriptions. The detail stays with the auditor.

A provider should not expect to review workpapers before the report. It can review the draft report for accuracy.

## Root Cause Analysis in Detail

A finding describes a gap. Root cause analysis explains why it happened.

Start with the condition. A change ticket had no test result.

Ask whether the procedure required one. If not, the procedure is the cause.

If the procedure required one, ask whether the owner knew. If not, communication is the cause.

If the owner knew, ask whether the tool allowed the field. If not, the tool is the cause.

If the field existed, ask why it was skipped. Time pressure may be the cause.

Each answer points to a different fix. Procedure change, training, tool change, or scheduling.

A fix that addresses only the symptom will fail. A late review fixed by working harder is not durable. A calendar reminder is better.

## Remediation Tracking

A tracker should hold the finding, the owner, the root cause, the action, the due date, and the verification.

Status values may be open, in progress, fixed, and verified. Fixed is not verified.

A weekly review keeps items moving. An overdue item needs escalation.

Verification should be independent. The person who fixed the control should not be the only verifier.

A closed item should retain its record. A future audit may ask about it.

## Bridge Letters

A bridge letter covers the gap after a period. It is a short statement from the auditor.

It is not a new report. It does not include sampling.

A customer should treat it as limited. A long gap needs a new report.

A provider should request one when the gap is material. A six-week gap is common.

## A Longer Remediation Case

Northstar Analytics, LLC is a fictional SaaS provider. Harbor Assurance Group, LLP is its fictional auditor.

The auditor selects twenty change tickets. Two have problems. One has approval after deployment. One has no test result.

For the first, the root cause is an emergency path with no same-day documentation rule. The action is a new rule and a reminder in TrackPoint, a fictional tracker. The owner is Alex Morgan.

For the second, the root cause is a procedure that did not name the evidence field. The action updates the procedure and adds a required field. The owner is Priya Raman.

Both actions are implemented in month ten. Priya samples three new tickets in month eleven. All are complete. The verification notes are dated.

The final report describes the exceptions. Riverbend Retail, a fictional customer, reads it. The explanation is clear. The decision proceeds.

The case shows the value of honest handling. Findings are normal. Concealment is not.

## Questions Readers Ask

Does a finding mean the report failed? Not necessarily. Context matters.

Can a provider dispute a finding? Yes, with evidence.

Should a provider hide a finding? No.

Can exceptions be remediated after the period? Yes, and reported.

Does remediation change the opinion? Not for the past period.

Does a bridge letter include new tests? No.

## Summary Revisited

The examination moves from agreement through planning, walkthroughs, evidence, fieldwork, and reporting. Findings need condition, criteria, cause, and effect. Remediation fixes causes and verifies fixes. A bridge letter gives limited coverage after the period.

## More Examination Questions

What is a walkthrough? A guided explanation with a real example.

What is a workpaper? The auditor's record of evidence and conclusion.

Can management change the system description? Factual errors can be corrected. Accurate findings should not be removed.

Can a provider see the draft report? Yes. It can check accuracy.

Can a provider dispute a finding? Yes, with evidence.

When is a finding closed? After implementation and verification.

## More Remediation Details

A remediation plan should name the finding, the owner, the cause, the action, the due date, and the verification.

A fix should address the cause. A symptom fix will fail.

Verification should use a new sample. The same record that showed the problem cannot prove the fix.

A closed finding should keep its record. A future engagement may ask about it.

## More on Bridge Letters

A bridge letter is a short auditor statement. It covers the gap after a report period.

It is not a new report. It includes no new sampling.

A customer should treat it as limited. A long gap needs a new report.

## Summary Revisited

The examination moves from agreement through planning, walkthroughs, evidence, fieldwork, and reporting. Findings need condition, criteria, cause, and effect. Remediation fixes causes and verifies fixes. A bridge letter gives limited coverage after the period.

## More on Evidence Requests

An auditor request may arrive as a long list. A coordinator should acknowledge it. Each item should be marked as provided, missing, or not applicable.

A missing item should be explained. A fabricated record is never acceptable. Honesty protects the engagement.

A response log helps. It shows what was provided and when. It also shows follow-up questions.

## More on Draft Review

Management should read the draft carefully. Factual errors in the system description should be corrected. An accurate finding should be accepted.

Context can be added. An exception may have a reasonable explanation. The auditor decides whether to include it.

The final report should be stored in a controlled location. Distribution should be tracked.

## More on Remediation Verification

Verification should use a fresh sample. The record that showed the problem cannot prove the fix.

A verification note should name the reviewer and the date. It should point to the evidence.

A closed finding should remain in the tracker. A future engagement may ask about it.

## More Finding Examples

A late access review. Condition: the review happened six days late. Criteria: quarterly schedule. Cause: no calendar reminder. Effect: delayed detection. Owner: the security lead.

A change without test evidence. Condition: no test result on the ticket. Criteria: approval and test required. Cause: procedure did not name the field. Effect: unverified deployment. Owner: the operations lead.

A restore test without integrity checks. Condition: no checksum recorded. Criteria: restore test procedure. Cause: template omitted the step. Effect: possible undetected corruption. Owner: the operations lead.

Each finding has a fix. A calendar reminder. A procedure update. A template update. Each fix needs verification.

## More Planning Details

The auditor reads the system description. Reads the risk register. Reads the control matrix. Identifies controls per criterion. Considers vendors. Considers CUECs.

The provider should assign a coordinator. The coordinator answers questions and tracks requests.

## More Reporting Details

The draft report can be reviewed for accuracy. Factual errors can be corrected. Accurate findings should be accepted.

The final report is restricted. Distribution should be tracked.

## More on Communication Discipline

A provider should answer auditor questions with records. A guess can create a wrong conclusion.

If a record is missing, say so. A gap honestly reported becomes a finding. A fabricated record destroys trust.

A single coordinator should handle requests. The coordinator tracks each response. The log shows cooperation.

## More on Walkthrough Quality

A walkthrough should use a real example. Open a recent ticket. Trace it from start to finish.

Ask the owner to explain the control in their own words. A memorized sentence is weaker than understanding.

A mismatch between procedure and practice is valuable. It reveals a gap before sampling.

## More on Post-Report Work

Management should review the final report. Record acceptance and follow-up actions.

Distribute the report under the restriction. Track recipients.

Set a date for the next readiness review. The cycle continues.

## Summary Revisited

The examination moves from agreement through planning, walkthroughs, evidence, fieldwork, and reporting. Findings need condition, criteria, cause, and effect. Remediation fixes causes and verifies fixes. A bridge letter gives limited coverage after the period.

## More on Independence

Independence protects credibility. The auditor must not be biased by the fee. Professional rules apply.

A readiness consultant should not issue the opinion. Different roles, different responsibilities.

## Final Note

The examination is a structured conversation backed by evidence. Findings are normal. Honest handling matters more than a perfect-looking file.

## Closing Note

The engagement ends with a report. The work continues with remediation and monitoring.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
