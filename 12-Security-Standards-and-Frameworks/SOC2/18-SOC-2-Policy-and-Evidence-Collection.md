---
title: SOC 2 Policy and Evidence Collection
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - policies
  - evidence
  - documentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# SOC 2 Policy and Evidence Collection

> [!info]+ Key idea
>
> Policies state what an organization requires. Evidence shows what the organization actually did. A SOC 2 examination needs both. Evidence must be complete, dated, and tied to controls.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Policy and evidence concepts are explained here in original words.

## Introduction

Many organizations write good policies and still fail an examination. The reason is simple. The auditor tests operation, not intentions. A policy without evidence is a claim, not proof.

The reverse is also true. Evidence without policy is hard to interpret. A ticket that says "approved" does not explain what approval means. Policies define the rule. Evidence shows the rule was followed.

This note explains how to build a policy set and an evidence collection process. It includes a fictional Python example for validating evidence metadata. The example uses synthetic data.

## The Document Hierarchy

Organizations use several kinds of documents. The hierarchy below is a practical convention.

A policy is a high-level statement of intent approved by management. It says what the organization requires and why.

A standard is a specific mandatory requirement. It may name a configuration or a threshold.

A procedure is a step-by-step description of how to perform an activity.

A guideline is advice that is not mandatory.

A record is evidence that an activity occurred. A ticket, a log, and a meeting minute are records.

The hierarchy helps writers. A policy should not contain detailed steps. Those belong in a procedure. A standard should be testable. A guideline should be clearly optional.

> [!note]+ Keep records separate
>
> A record is not a policy. Mixing them makes version control and retention difficult. Store records in a system designed for evidence.

## Policy Lifecycle

A policy has a lifecycle. Managing it produces evidence of governance.

The stages are as follows:

1. Draft the policy with a clear owner.
2. Review with stakeholders.
3. Approve with an authorized person.
4. Publish to the audience.
5. Communicate and train.
6. Review on a schedule, often annually.
7. Update after major change.
8. Retire when no longer needed.

Each stage should leave a record. An approval record shows a date and an approver. A publication record shows where the policy is available. A training record shows who read it.

The auditor may sample policies and check approval dates. A policy with no approval date is weak evidence.

## Core Policy Topics

A SOC 2 program usually includes several policy topics. The exact set depends on scope.

An information security policy sets overall direction. It establishes governance and roles.

An access control policy defines account management, privileges, and reviews.

A password or authentication policy defines credential rules and multi-factor requirements.

A change management policy defines how changes are requested, approved, tested, and deployed.

An incident response policy defines detection, response, and escalation.

A backup and recovery policy defines what is backed up and how often.

A vulnerability management policy defines scanning and remediation timelines.

A vendor management policy defines how third parties are assessed.

A data classification or confidentiality policy defines handling rules.

A privacy policy or notice defines commitments about personal information.

An acceptable use policy defines expected behavior by staff.

Each policy should link to procedures. A policy that says "access is reviewed regularly" needs a procedure that defines the schedule and method.

## The Policy-to-Evidence Diagram

The diagram below shows how policy becomes evidence. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Policy approved"] --> B["Standard or procedure"]
  B --> C["Staff trained"]
  C --> D["Control performed"]
  D --> E["Record created"]
  E --> F["Evidence register"]
  F --> G["Internal review"]
  G --> H["Auditor sample"]
  H --> I["Exception or pass"]
  I --> J["Remediation"]
  J --> D
```

Read the diagram in sequence. An approved policy leads to a procedure. Staff are trained. The control is performed. A record is created. The record enters the evidence register. Internal review checks it. The auditor samples it. The result is a pass or an exception. Remediation feeds back into performance.

## What Makes Good Evidence

Evidence has several useful qualities.

Relevant means it relates to the control and criterion. An unrelated document does not help.

Complete means it includes all expected parts. A change ticket without a test note is incomplete.

Dated means the timing is clear. Timing links the record to the period.

Attributable means a person or system can be identified. An anonymous review is weak.

Authentic means the record plausibly came from the system that produced it. An exported log is stronger than a typed summary.

Retained means the record still exists at audit time. Retention should cover the full period.

Consistent means the record matches other records. A ticket closed before it was opened is a problem.

> [!important]+ Natural evidence wins
>
> Evidence produced during normal work is stronger than evidence created for the audit. Natural records carry context. See [[15-SOC-2-Readiness-Assessment]].

## Evidence Sources

Common evidence sources include the following:

- Ticket systems for onboarding, offboarding, changes, and incidents.
- Identity platforms for user lists and authentication settings.
- Version control for policy documents and code.
- Monitoring tools for alerts and uptime reports.
- Backup tools for job results and restore tests.
- Vulnerability scanners for findings and remediation.
- Vendor portals for assurance reports.
- Meeting tools for minutes and decisions.
- Training platforms for completion records.
- Spreadsheets or registers for risk and control tracking.

Each source should have an owner and a retention rule. A register of sources helps the auditor.

## Evidence Retention

Retention should cover the examination period plus a margin. A twelve-month period needs twelve months of records. A margin protects against delays.

The organization should define retention by record type. A short retention setting on a log tool can destroy evidence before the audit. Configure retention before the period starts.

Legal and contract duties may require longer retention. The organization should follow the strictest applicable rule.

Archived evidence should remain readable. A proprietary format that no one can open is a problem. Export to a common format where possible.

## Chain of Custody

Chain of custody describes how evidence moves from source to auditor. A clear chain protects integrity.

A practical chain includes these steps:

1. Identify the source system.
2. Export the record in a stable format.
3. Record the export date and the person who exported it.
4. Store the record in a controlled location.
5. Limit access to the evidence set.
6. Provide the auditor with a copy and a list.

A hash value can support integrity. A hash is a fixed-length value computed from a file. A change to the file changes the hash. The auditor may compare hashes.

## A Python Evidence Metadata Validator

The script below checks a fictional CSV evidence register for missing fields. It helps before an audit.

Purpose: find incomplete evidence records.

Prerequisites: Python 3. Dependencies: only the standard library. Installation: no third-party packages are needed.

```python
import csv

REQUIRED = ["evidence_id", "control_id", "owner", "created", "location"]

with open("fictional_evidence.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

problems = []
for index, row in enumerate(rows, start=2):
    missing = [field for field in REQUIRED if not row.get(field, "").strip()]
    if missing:
        problems.append((index, row.get("evidence_id", "unknown"), missing))

if problems:
    for line, evidence_id, missing in problems:
        print(f"Line {line}, {evidence_id}: missing {', '.join(missing)}")
else:
    print(f"Checked {len(rows)} records. No missing required fields.")
```

Explanation: the script reads all rows, checks five required fields, and reports rows with empty values. It uses the row number so a reader can find the line. The output is plain text lines.

Expected output format: `Line 4, EV-009: missing owner` or a success line with a count. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A malformed CSV may produce unexpected columns. A production version should validate the header first.

Security considerations: the script reads local fictional data. It does not hardcode secrets. It should not process real personal information without a lawful basis.

Limitations: the script checks presence only. It cannot judge authenticity or relevance. A human review is still required.

Testing method: create a CSV with two complete rows and one row with a missing owner. Confirm the script reports only the incomplete row.

## Building the Evidence Register

The evidence register is a catalog. It should list the following fields at minimum:

- Evidence identifier.
- Control identifier.
- Evidence type.
- Source system.
- Owner.
- Creation date.
- Period covered.
- Storage location.
- Retention date.
- Review status.

The register should be reviewed monthly during a Type 2 period. The review looks for gaps. A control with no recent evidence is a warning sign.

See [[22-SOC-2-Evidence-Register]] for a fuller treatment.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It prepares for a Type 2 examination with a twelve-month period.

Its fictional compliance manager, Priya Raman, creates eight policies. Each policy has an owner, an approval date, and a review date. Procedures explain access reviews, change approval, and backup testing.

Priya builds a fictional evidence register called Evault. Each entry names a control, a source, an owner, and a date range. Sources include TrackPoint for tickets, PulseView for monitoring, and KeyVault for key rotation.

Each month, Priya runs the metadata validator above. It flags three records with missing owner fields. She corrects them. She also notices that backup evidence stops at month nine. The operations team runs a restore test for month ten and adds it.

Harbor Assurance Group, LLP is the fictional auditor. The auditor samples the register and requests records. The records are easy to locate because locations are recorded. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is writing policies without procedures. Staff cannot follow vague rules.

The second mistake is collecting evidence at the end. Gaps cannot be repaired honestly.

The third mistake is using screenshots without context. A screenshot may help, but an export with metadata is stronger.

The fourth mistake is short log retention. Evidence disappears before the audit.

The fifth mistake is ignoring policy review dates. Stale policies weaken governance.

The sixth mistake is treating the evidence register as the evidence. It is a catalog, not the underlying records.

## Relationship to Other Concepts

Policies support control design. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

Evidence supports examination. See [[19-SOC-2-Examination-and-Remediation]].

Specific evidence topics appear in [[23-Access-Review-Evidence]], [[24-Change-Management-Evidence]], [[25-Incident-Response-Evidence]], and [[26-Backup-Verification-Evidence]].

## Limitations

This note explains policy and evidence in original words. It does not reproduce official standards. It does not assert an unverified revision label. The Python example is NOT_TESTED. The fictional example uses invented companies and tools. Readers should confirm requirements from their auditor.

## Summary

Policies state required behavior. Procedures explain how to perform it. Evidence shows what happened. Good evidence is relevant, complete, dated, attributable, authentic, retained, and consistent. An evidence register catalogs records. Retention and chain of custody protect integrity. Auditors sample records, not intentions.

## Policy Templates and Metadata

A policy template should include metadata at the top. Useful fields are title, owner, approver, version, approval date, review date, and scope.

The metadata turns a document into evidence. An auditor can see who approved it and when.

A policy without an owner is hard to maintain. A policy without a review date may become stale.

Version history matters. A document that changed should show what changed. A simple change log is enough.

A template should be consistent across policies. A reader can then find the same fields quickly.

A provider should not copy a template without editing it. Text that does not match the system will fail during walkthroughs.

## Evidence Quality Review

A monthly evidence review checks four things.

First, presence. Does the record exist?

Second, completeness. Are all expected fields filled?

Third, timing. Does the date fall in the right period?

Fourth, attribution. Is an owner or source named?

A record that fails one check should be flagged. The owner should fix it. The fix should be verified.

A provider can use a small script for presence checks. The script in this note covers basic fields. Human review covers quality.

## Retention Design

Retention should be set per record type. A ticket system may keep records by default. A log tool may keep thirty days.

A provider should list each source and its retention setting. The list should be reviewed before the period starts.

A short setting can be extended. A deleted record cannot be recovered. Act early.

Archived records should remain readable. A common export format helps.

## Common Evidence Failures

Missing dates are common. A record without a date cannot be placed in the period.

Missing owners are common. An orphan record cannot be explained.

Screenshots without context are common. An export is stronger.

Backfilled records are common. They lack natural context.

Short retention is common. Evidence disappears.

Each failure has a fix. Add fields to templates. Name owners. Export from source. Collect during work. Extend retention.

## Policy Communication

A policy is only useful when people know it exists. Communication should be deliberate.

Publish policies in a central location. A knowledge base works. A shared drive works if access is controlled.

Announce new policies. A short message with a link is enough. Record the announcement.

Require acknowledgement for key policies. The record should name the person and the date.

Train staff on procedures. A policy explains what. A procedure explains how. Training should cover both.

Review understanding. A short set of questions can reveal confusion.

Update communication when a policy changes. A new version without an announcement will be missed.

## Evidence from Meetings

Meetings often produce important evidence. A control meeting may decide remediation. A risk review may change a response.

Minutes should be short and complete. Record the date, the attendees, the topics, the decisions, and the actions.

An action should have an owner and a due date. A decision without an owner will drift.

Minutes should be stored where the auditor can find them. A register entry should point to the location.

A meeting that produces no decisions may still be useful. Record the topics. Show that oversight occurred.

## Questions Readers Ask

Are policies approved? Check the date and approver.

Are procedures current? Check the version.

Does evidence exist? Check the register.

Is evidence dated? Check the period.

Is evidence attributable? Check the owner.

Is evidence retained? Check the setting.

## Evidence Chain in Practice

A chain of custody describes how a record moves from source to auditor. A clear chain protects integrity.

Step one. The system creates the record during work.

Step two. The owner exports it in a stable format.

Step three. The export is labeled with a date and a source.

Step four. The record is stored in a controlled location.

Step five. The register points to the location.

Step six. The auditor receives a copy and a list.

A hash value can support integrity. A change to the file changes the hash. Record it at export time.

## Longer Evidence Scenario

Northstar Analytics, LLC is a fictional SaaS provider. Priya Raman is its fictional compliance manager.

Priya creates eight policies. Each has metadata. Each is approved and published.

She builds an evidence register with 180 entries. Each names a control, a source, an owner, and a date range.

Each month, she runs a metadata validator. It flags empty fields. She corrects them.

She notices that backup evidence stops at month nine. The operations team performs a restore test for month ten and adds the record.

Harbor Assurance Group, LLP is the fictional auditor. The records are easy to locate. The engagement proceeds smoothly.

The scenario shows that evidence work is routine. It is not a last-minute project.

## Summary Revisited

Policies state required behavior. Procedures explain how to perform it. Evidence shows what happened. Good evidence is relevant, complete, dated, attributable, authentic, retained, and consistent. A register catalogs it. Auditors sample records, not intentions.

## Extended Policy Examples

An access control policy should state the purpose, the scope, the roles, the rules for account creation, the rules for privilege assignment, the review frequency, and the duties of owners. It should link to a procedure.

A change management policy should state what counts as a change. It should name the required approvals. It should describe the emergency path. It should require a record for every change.

An incident policy should define severity levels. It should name the response roles. It should describe escalation. It should require a post-incident review.

A backup policy should name the systems covered. It should set the schedule. It should define retention. It should require restore tests.

Each policy should have metadata and approval. Each should be reviewed on a schedule.

## Extended Evidence Examples

An access review record should list the accounts, the decisions, the reviewer, and the date.

A change ticket should show the request, the approval, the test result, and the deployment note.

An incident record should show the timeline, the decisions, the actions, and the review.

A restore record should show the source, the target, the integrity check, and the result.

A vendor review memo should name the report, the period, the exceptions, and the conclusion.

A meeting minute should show the date, the attendees, the decisions, and the actions.

Each example has a date and an owner. Those two fields make it testable.

## Policy Lifecycle in Detail

A policy begins as a draft. The owner writes it from the actual system. Stakeholders review it. An authorized person approves it. The date and approver are recorded.

Publication follows. The policy goes into a central location. Staff are told. An announcement record helps.

Training follows for important policies. Completion records show reach.

Review happens on a schedule. Annual review is common. A major change may trigger earlier review.

Updates require the same approval as the original. The version history should show what changed.

Retirement happens when a policy is no longer needed. The retired version should remain available for historical reference.

## Evidence Retention in Detail

A retention plan should name each source. It should state the setting. It should name the owner. It should state the review date.

Log tools often default to short retention. Extend before the period starts. A deleted record cannot be recovered.

Ticket systems usually keep records. Verify the export format. A record that cannot be exported is hard to provide.

Shared drives need access control. Evidence may contain sensitive detail. Limit access to the coordinator and reviewers.

The register should point to the current location. A moved folder should be updated.

## More Questions Readers Ask

Are policies approved? Check metadata.

Are procedures current? Check version.

Is evidence present? Check register.

Is evidence dated? Check period.

Is evidence attributable? Check owner.

Is evidence retained? Check setting.

## Summary Revisited

Policies state required behavior. Procedures explain how to perform it. Evidence shows what happened. A register catalogs records. Retention and chain of custody protect integrity. Auditors sample records.

## More Chain-of-Custody Steps

Export from the source system. Record the export time. Compute a hash if the tool supports it. Store in a controlled folder. Add a register entry. Limit access. Provide a list to the auditor.

A clear chain protects integrity. It also speeds requests.

## More Policy Topics

A vendor management policy should define assessment and review. A privacy notice should define commitments. A data classification policy should define levels. An acceptable use policy should define staff behavior.

Each topic should have an owner and a review date.

## More Communication Records

An announcement record should name the policy, the date, and the audience.

An acknowledgement record should name the person and the date.

A training record should name the course and the completion date.

A concern channel record should show that reports are received and reviewed.

## More Evidence Quality Checks

Check that the source system appears. Check that the date is present. Check that the owner is present. Check that the record is complete. Check that it still exists.

A record that fails any check should be flagged. The owner should fix it.

## More Retention Details

Set retention before the period. Review settings monthly. Extend before expiry. Keep archived records readable.

A vendor may control retention. The contract should address it.

## More Script Notes

The Python validator in this note checks presence. It does not judge authenticity. Human review is required. The sample file is fictional. No secrets are hardcoded.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
