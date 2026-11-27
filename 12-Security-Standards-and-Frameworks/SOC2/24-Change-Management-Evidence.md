---
title: Change Management Evidence
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - change-management
  - deployment
  - evidence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Change Management Evidence

> [!info]+ Key idea
>
> Change management evidence shows that modifications were requested, assessed, approved, tested, and deployed in a controlled way. It protects availability, security, and processing integrity.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Change management practice is explained here in original words.

## Introduction

Changes cause many outages. A configuration edit, a schema migration, or a new release can break a service. Unauthorized changes can also introduce security weaknesses. Change management reduces these risks by adding structure.

A SOC 2 examination looks at change management in several categories. Security cares about unauthorized modification. Availability cares about outages. Processing integrity cares about incorrect logic. Confidentiality cares about changes that expose data.

The evidence record is central. A well-run change leaves a trail. The auditor samples that trail.

This note explains change management evidence in original words. It includes a fictional Python example.

## What Counts as a Change

A change is any modification to the system. Changes include the following:

- Application releases.
- Configuration adjustments.
- Infrastructure changes.
- Database schema updates.
- Firewall rule edits.
- Access policy changes.
- Dependency upgrades.
- Deployment of new scripts or jobs.

Routine actions may be excluded. A password reset by a user is not a system change. A data correction through an approved process may follow a different path. The policy should define the boundary.

The change policy should also define emergency changes. An emergency change still needs a record. The review can happen after deployment, but it must happen.

## The Change Workflow

The diagram below shows a standard workflow. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Change request"] --> B["Risk and impact assessment"]
  B --> C["Approval"]
  C --> D["Build and test"]
  D --> E["Deployment plan"]
  E --> F["Deploy"]
  F --> G["Post-deployment check"]
  G --> H["Close record"]
  H --> I["Evidence stored"]
  I --> J["Auditor sample"]
```

Read the flow in order. A request is opened. The team assesses risk and impact. An approver decides. The change is built and tested. A deployment plan is prepared. The change is deployed. A post-deployment check confirms health. The record is closed and stored for the auditor.

## Required Record Content

A change record should include the following:

- Change identifier and date requested.
- Requestor and business reason.
- Description of the modification.
- Risk and impact assessment.
- Systems and components affected.
- Approver and approval date.
- Test plan and test result.
- Deployment plan and window.
- Rollback plan.
- Deployment date and deployer.
- Post-deployment verification result.
- Closure date and notes.

For an emergency change, the record should state why it was urgent. It should also show the retrospective approval date.

## Risk and Impact Assessment

The assessment asks what could go wrong. It should cover availability, security, and data.

Questions include the following:

- Does the change affect customer data?
- Does it alter access rules?
- Does it change a calculation or workflow?
- Could it cause an outage?
- Is a rollback possible?
- Which customers are affected?

A low-risk change may need a simple assessment. A high-risk change needs more detail. The policy should define thresholds.

## Approval

Approval should come from someone appropriate for the risk. A peer review may be enough for a small change. A manager or change board may be required for a major change.

The approver should not be the requestor when the risk is high. Separation reduces the chance of careless decisions.

The approval must precede deployment for normal changes. The record should show timestamps. An approval added after deployment is an exception unless the change was an emergency.

## Testing

Testing should match the change. A code change needs unit and integration tests. A configuration change may need a staging check. A schema change needs a migration test.

The result should be recorded. A statement that "tests passed" is weak. A link to a test run with a date is stronger.

Test failures should be documented. A change that failed testing should not be deployed until the issue is resolved.

## Deployment and Rollback

Deployment should follow the plan. The record should name the deployer and the time.

A rollback plan is important. It describes how to return to the prior state. A rollback that is never tested may fail under pressure.

Post-deployment verification confirms health. The team may check logs, response times, and key functions. The result belongs in the record.

## Emergency Changes

Emergency changes happen during incidents. The process should allow speed without losing the record.

A practical emergency path includes these steps:

1. Open a record with the reason and time.
2. Make the minimum necessary change.
3. Record the deployer and actions.
4. Verify the result.
5. Review and approve retrospectively within a set window.
6. Add any missing test evidence with an explanation.

The auditor will check that emergency changes were reviewed. An emergency label does not excuse a missing record.

## Python Change Record Checker

The script below checks fictional change records for missing approval or test fields. It supports monthly review.

Purpose: find incomplete change records before the audit.

Prerequisites: Python 3. Dependencies: standard library only. Installation: no third-party packages are needed.

```python
import csv

with open("fictional_changes.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

for row in rows:
    missing = []
    if not row.get("approver", "").strip():
        missing.append("approver")
    if not row.get("test_result", "").strip():
        missing.append("test result")
    if row.get("type", "") == "emergency" and not row.get("retro_review", "").strip():
        missing.append("retrospective review")
    if missing:
        print(f"{row['change_id']}: missing {', '.join(missing)}")
```

Explanation: the script reads a CSV of change records and flags missing fields. Emergency changes also need a retrospective review entry. Output is plain text lines.

Expected output format: `CH-021: missing test result`. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should validate the header.

Security considerations: the file is fictional. Do not include credentials or real customer data.

Limitations: the script checks presence only. It cannot judge whether the approval was appropriate. Human review is required.

Testing method: create three rows, one complete, one missing an approver, and one emergency without retrospective review. Confirm the script flags two rows.

## How the Auditor Tests Changes

In a Type 1 engagement, the auditor reads the change policy and procedure. The auditor checks that the control was in place at the as-of date.

In a Type 2 engagement, the auditor samples changes across the period. The auditor traces each sample through request, approval, test, deployment, and closure.

Common exceptions include approval after deployment, missing test results, and emergency changes without retrospective review.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It selects security, availability, and processing integrity. Its fictional operations lead, Alex Morgan, owns change management.

Each change opens a ticket in TrackPoint, a fictional tracker. The ticket includes a risk assessment, an approver, a test result, and a deployment note. Emergency changes use a separate type.

Priya Raman, a fictional compliance manager, runs the checker each month. In one month, it flags an emergency change with no retrospective review. Alex completes the review the next day and records it.

Harbor Assurance Group, LLP is the fictional auditor. It samples twenty changes across the period. It finds one normal change with approval recorded after deployment. The report notes the exception. Northstar adds approval reminders to the workflow and verifies the next ten changes. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is treating small changes as unworthy of records. Many outages start small.

The second mistake is approving after deployment. The sequence matters for normal changes.

The third mistake is skipping test evidence. A verbal claim is weak.

The fourth mistake is ignoring emergency changes. They need records too.

The fifth mistake is having no rollback plan. Recovery becomes slow and risky.

The sixth mistake is a record with no deployer name. Accountability suffers.

## Relationship to Other Concepts

Change management supports availability. See [[08-Availability-Criterion]].

It supports processing integrity. See [[09-Processing-Integrity-Criterion]].

Evidence storage is covered in [[22-SOC-2-Evidence-Register]].

## Limitations

This note explains change management evidence in original words. It does not reproduce official standards. It does not assert an unverified revision label. The Python example is NOT_TESTED. The fictional example uses invented companies and data. Readers should confirm needs with their auditor.

## Summary

Change management evidence shows that modifications were controlled. A record should include request, risk assessment, approval, testing, deployment, and verification. Emergency changes still need records and retrospective review. Auditors sample changes across the period.

## More Change Types

Application releases need records. Configuration edits need records. Infrastructure changes need records. Database changes need records. Firewall rule changes need records. Dependency upgrades need records.

A provider should define what counts. A password reset may follow a different path. The policy should say so.

## More Approval Guidance

Approval should precede deployment for normal changes. The record should show timestamps.

The approver should be appropriate. A peer may approve small changes. A manager may approve major changes.

Separation matters. A requestor should not approve a high-risk change.

## More Testing Guidance

A code change needs tests. A configuration change needs a staging check. A schema change needs a migration test.

The result should be retained. A link to a test run is stronger than a sentence.

Failed tests should be documented. A change should not deploy until resolved.

## More Emergency Guidance

An emergency change needs a record. The reason and time should be captured. The deployer should be named. Retrospective approval should follow within a set window.

An emergency label does not excuse a missing record.

## Summary Revisited

Change management evidence shows that modifications were controlled. A record should include request, risk assessment, approval, testing, deployment, and verification. Emergency changes still need records. Auditors sample changes across the period.

## More Risk Assessment Questions

Does the change affect customer data? Does it alter access rules? Does it change a calculation? Could it cause an outage? Is rollback possible?

A high-risk change needs more detail. A low-risk change may use a short form.

The assessment should be recorded before approval. A retrospective assessment is weak.

## More Approval Questions

Who approves? Is the approver appropriate? Is approval before deployment? Is there separation from the requestor?

A record with timestamps is stronger than a signature alone.

## More Testing Questions

What test was performed? Where is the result? Did it pass? Were failures resolved?

A link to a test run is stronger than a sentence.

## More Script Notes

The checker flags missing approvers, test results, and emergency retrospectives. It reads presence only.

Test it with three rows. One complete. One missing an approver. One emergency without retrospective review. The sample is NOT_TESTED.

## Summary Revisited

Change management evidence shows controlled modification. A record includes request, risk assessment, approval, testing, deployment, and verification. Emergency changes need records. Auditors sample changes.

## More Deployment Details

A deployment record should name the deployer. It should name the time. It should name the change.

A post-deployment check should confirm health. Check logs and key functions. Record the result.

A rollback should be ready. A plan that was never tested may fail. Test it in a safe environment.

## More Emergency Details

An emergency change still needs a record. State the reason. State the time. Name the deployer.

Retrospective approval should follow quickly. Add missing test evidence with an explanation.

## More Common Exceptions

Approval after deployment. Missing test result. No post-deployment check. Emergency without retrospective review. No deployer name.

Each exception has a fix. Enforce the workflow. Add required fields. Train the team.

## More Auditor Notes

The auditor samples changes. Checks approval. Checks test. Checks deployment. Checks closure.

A ticket with all fields is easy to test. A ticket with gaps becomes an exception.

## More Policy Links

A change policy should define scope, roles, approval levels, testing requirements, and the emergency path.

A procedure should describe the ticket fields. It should name the required evidence.

A policy without a procedure leaves staff guessing. A procedure without a policy lacks authority.

## More Record Quality

A record should carry a unique identifier. It should name the requestor. It should name the reason.

A record should show the risk assessment. It should show the approver. It should show the test result.

A record should show deployment and verification.

## More Review Rhythm

Review tickets monthly. Check required fields. Flag gaps. Ask owners to fix them. Record the review.

A script helps with presence. People judge quality.

## More Common Findings

Approval after deployment. Missing test result. Emergency without review. No rollback plan. No deployer name.

Each finding has a fix. Enforce the workflow. Add required fields. Train the team.

## More Worked Change Records

Record one. A dashboard release. Request: add a filter. Risk: low. Approver: operations lead. Test: staging pass. Deployment: June 3. Verification: health check pass.

Record two. A database migration. Request: add a column. Risk: high. Approver: engineering manager. Test: migration rehearsal pass. Deployment: July 12. Verification: row count check.

Record three. An emergency firewall edit. Request: block an attack. Risk: high. Approver: retrospective next day. Test: rule review. Deployment: August 9. Verification: traffic check.

Each record shows the same fields. Consistency makes sampling easy.

## More on Evidence Storage

Store tickets in the system where they were created. Export them for the audit. Link the export in the register.

A ticket export should include dates and owners. A screenshot may miss fields.

## More on Monitoring Change

Review tickets monthly. Check required fields. Flag gaps.

A curve in late approvals may signal workload. Management should act.

## More on Change Windows

A standard change should follow the normal workflow. Request, assess, approve, test, deploy, verify.

An emergency change should be the exception. The record should explain why.

A provider should track the share of emergency changes. A high share suggests a planning problem.

## More on Rollback

A rollback plan should be written before deployment. It should name the steps.

A rollback should be tested in a safe environment. A test record helps.

A deployment without a rollback is a risk. Note the exception.

## More on Post-Deployment Checks

Check logs. Check response time. Check key functions. Record the result.

A check that finds a problem should open a ticket. The ticket should link to the change.

## More on Customer Impact

A change that affects customers should be communicated. Notice should include timing and impact.

A notice record supports communication controls.

## Final Review Checklist

Policy approved. Procedure written. Request recorded. Risk assessed. Approval before deployment. Test result retained. Deployment recorded. Verification complete. Emergency changes reviewed.

A change program that passes this check is prepared. Auditors will still sample.

## Extended Practical Scenario

Northstar Analytics, LLC is a fictional SaaS provider. Its operations lead, Alex Morgan, owns change management. Every production change opens a ticket in TrackPoint, a fictional tracker. The ticket includes a risk assessment, an approver, a test result, and a deployment note. Emergency changes use a separate type.

Priya Raman, a fictional compliance manager, runs the checker from this note each month. In one month, it flags an emergency change with no retrospective review. Alex completes the review the next day and records it.

During the engagement, Harbor Assurance Group, LLP samples twenty change tickets. It finds one normal change with approval recorded after deployment. The report notes the exception. Northstar adds approval reminders to the workflow and verifies the next ten changes.

The scenario shows the value of structure. A consistent ticket format makes sampling easy. A gap is visible. A fix can be verified.

## Extended Script Explanation

The checker from this note reads a fictional CSV of change records. It flags three conditions. A missing approver. A missing test result. An emergency change without retrospective review.

Each condition maps to a common finding. An approval protects against unauthorised modification. A test result protects against broken deployments. A retrospective review keeps emergency changes honest.

The script checks presence only. It cannot judge whether the approver was appropriate. It cannot judge whether the test was meaningful. Human review is required.

A production version should validate the header. It should parse dates. It should report clear errors. The sample uses fictional data. No credentials or customer data appear.

Testing method: create three rows. One complete. One missing an approver. One emergency without retrospective review. Confirm two rows print. The sample code is NOT_TESTED and output is illustrative.

## Final Note

Change management is a discipline. The record should show the same fields every time. Consistency makes samples easy to test.

## Final Checklist

Policy approved. Procedure written. Request recorded. Risk assessed. Approval before deployment. Test result retained. Deployment noted. Verification done. Emergency reviewed. Exceptions explained.

A change program that meets this list is ready for sampling.

## More on Sample Selection

An auditor may select changes across the period. A sample should cover different months and different risk levels.

A provider can prepare by keeping a complete change list. The list should name every production change. A partial list is a gap.

A learner should note that a sample is a subset. A clean sample does not prove every change was correct.

## Final Note

Change management protects availability, security, and processing integrity. A consistent record makes testing possible.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
