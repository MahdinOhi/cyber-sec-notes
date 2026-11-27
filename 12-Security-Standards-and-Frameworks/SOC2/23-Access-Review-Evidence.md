---
title: Access Review Evidence
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - access-review
  - identity
  - evidence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Access Review Evidence

> [!info]+ Key idea
>
> An access review confirms that users still need the permissions they hold. The review record is common evidence in a SOC 2 examination. It must show who reviewed, what was reviewed, when, and what changed.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Access review practice is explained here in original words.

## Introduction

Access tends to grow. A user changes roles and keeps old permissions. A contractor finishes a project but retains an account. A service account is created for a one-time task and never removed. These leftovers create risk.

An access review is a periodic check that corrects this drift. A reviewer compares current permissions with what each user needs. The reviewer approves, removes, or escalates each item.

Auditors often sample access reviews. The record must be clear. A note that says "reviewed, all fine" is weak. A record that lists users, decisions, dates, and a reviewer name is strong.

This note explains access review evidence in original words. It includes a fictional Python example.

## Why Access Reviews Matter

Access reviews support several criteria. They help security by limiting unauthorized access. They help confidentiality by protecting designated information. They help processing integrity when access to processing functions is restricted.

Access reviews also support the Common Criteria. They are a monitoring activity. They show that the organization checks its own controls.

A review that finds nothing is still useful. It shows that permissions remained appropriate. A review that finds issues is more useful when changes are tracked.

## Review Scope

A review should define what it covers. Scope decisions include the following:

- Which systems are included.
- Which account types are included.
- Which privileges are examined.
- Which time period the review covers.

Account types include human users, service accounts, and privileged accounts. Service accounts often need special attention because they have no person attached. Each service account should have an owner.

Privileges should be grouped. An administrator role deserves closer review than a read-only role. A high-privilege account may need monthly review. A standard account may need quarterly review.

The scope should match the control matrix. If the matrix says "quarterly privileged access review," the record should cover privileged accounts each quarter.

## Review Frequency

Frequency depends on risk. Common patterns include monthly, quarterly, and annual reviews.

High-privilege accounts usually need more frequent review. Standard accounts may need less. Temporary access should have an expiry date instead of relying on a periodic review.

The frequency should be documented in a procedure. The auditor will compare actual records with the stated schedule. A missed review is a finding.

> [!important]+ Consistency matters
>
> A quarterly review should happen four times a year. If only three records exist, the auditor will ask why. Explain gaps honestly.

## Independence

The reviewer should be independent of the accounts being reviewed. A manager reviewing their own permissions is weak. A security analyst reviewing the whole environment is stronger.

Independence does not require a separate department. It requires that the reviewer can make an objective decision. In a small organization, the owner may review another team's access and have their own access reviewed by a peer.

The record should name the reviewer. It should also name the approver if a decision requires approval.

## The Review Workflow

The diagram below shows a practical workflow. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Export current access list"] --> B["Compare with role expectations"]
  B --> C["Reviewer marks each account"]
  C --> D["Approve or remove access"]
  D --> E["Change ticket created"]
  E --> F["Review record signed"]
  F --> G["Evidence stored in register"]
  G --> H["Monthly check of completion"]
```

Read the flow in order. The team exports the current list. It compares each account with the expected role. The reviewer marks a decision. Removals become tickets. The record is signed and stored. A monthly check confirms completion.

## Evidence Content

A strong access review record includes the following:

- Review identifier and date.
- System or application covered.
- Reviewer name and role.
- Source of the access list.
- List of accounts reviewed.
- Decision for each account.
- Reason for removal or escalation.
- Ticket identifiers for changes.
- Approval name and date.
- Completion date.

The underlying access list should be retained too. A decision list without the source data is hard to verify.

## Onboarding and Offboarding Links

Access reviews do not replace onboarding and offboarding controls. Together they form a complete access lifecycle.

Onboarding should include a request, an approval, a role assignment, and a record. Offboarding should include a departure notice, an account disable action, and a timestamp.

A review may reveal an account that should have been removed during offboarding. That becomes a finding and a ticket. The root cause may be a gap in the departure process.

See [[03-Service-Organizations-and-User-Entities]] for CUECs that often assign access duties to customers.

## Python Access Review Helper

The script below checks a fictional access list for accounts without an expiry date and for shared account names. It supports review preparation.

Purpose: flag accounts that need closer review.

Prerequisites: Python 3. Dependencies: standard library only. Installation: no third-party packages are needed.

```python
import csv

with open("fictional_access_list.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

for row in rows:
    flags = []
    if not row.get("expiry_date", "").strip():
        flags.append("no expiry date")
    if row.get("account_type", "") == "service" and not row.get("owner", "").strip():
        flags.append("service account without owner")
    if flags:
        print(f"{row['account_id']}: {', '.join(flags)}")
```

Explanation: the script reads a CSV access list, checks two conditions, and prints flagged accounts. Output is plain text lines.

Expected output format: `ACC-014: no expiry date`. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should validate the header.

Security considerations: the file is fictional. Do not place real credentials or tokens in an access list. Use account identifiers only.

Limitations: the script flags simple conditions. It cannot decide whether access is appropriate. Human review is required.

Testing method: create three rows, one clean, one without expiry, and one service account without owner. Confirm the script flags two rows.

## How the Auditor Tests Access Reviews

In a Type 1 engagement, the auditor reads the access control policy and the review procedure. The auditor checks that the control was in place at the as-of date.

In a Type 2 engagement, the auditor samples review records across the period. The auditor checks the reviewer name, the date, the account list, and the decisions. The auditor may trace a removal to a ticket.

Common exceptions include a late review, a missing reviewer name, a source list that was not retained, and removals that never happened.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It selects security and confidentiality. Its fictional security lead, Jordan Lee, reviews privileged access each quarter.

At the start of each quarter, Jordan exports the access list from the identity platform. He runs the helper script. In one quarter, it flags a service account with no owner. Jordan assigns an owner before the review.

The review record lists twelve privileged accounts. Jordan approves ten and removes two. Each removal becomes a ticket in TrackPoint, a fictional ticket system. The record names Jordan as reviewer and the chief executive as approver. It is stored in Evault, a fictional evidence register.

Harbor Assurance Group, LLP is the fictional auditor. It samples four quarterly reviews. It finds that one review was completed six days late. The report notes the exception. Northstar adds a calendar reminder and verifies the next review is on time. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is reviewing only human accounts. Service accounts need owners and reviews.

The second mistake is keeping the decision list but not the source list. Both are needed.

The third mistake is self-review by the account owner. Independence matters.

The fourth mistake is a vague decision field. "OK" is not a reason.

The fifth mistake is skipping removal tracking. A decision to remove must lead to action.

The sixth mistake is treating a clean review as proof of perfect access. Reviews sample a moment in time. See [[20-SOC-2-Limitations]].

## Relationship to Other Concepts

Access reviews are part of control design. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

Evidence storage is covered in [[22-SOC-2-Evidence-Register]].

CUECs may assign customer access duties. See [[03-Service-Organizations-and-User-Entities]].

## Limitations

This note explains access review evidence in original words. It does not reproduce official standards. It does not assert an unverified revision label. The Python example is NOT_TESTED. The fictional example uses invented companies and data. Readers should confirm needs with their auditor.

## Summary

An access review confirms that permissions remain appropriate. Define scope, frequency, and independence in a procedure. The record must name the reviewer, the accounts, the decisions, and the dates. Retain both the source list and the decision record. Auditors sample these records in Type 2 engagements.

## More Review Scope Questions

Which systems are covered? Which account types are included? Which privileges are examined? What period does the review cover?

Human accounts need review. Service accounts need owners. Privileged accounts need closer attention.

A review of only standard users misses the highest risk. Include administrators.

## More Evidence Content

A review record should name the system, the reviewer, the date, the source list, and the decisions. It should name the approver and the removals.

Retain the source list. A decision list alone is hard to verify.

A removal should lead to a ticket. The ticket should have a date.

## More Independence Guidance

The reviewer should not review their own access. A peer can help. In a small team, rotate reviewers.

An approval step adds independence. The approver should be senior to the reviewer.

## More Auditor Tests

The auditor checks dates. Checks reviewer names. Checks decisions. Traces removals.

A late review is an exception. A review with no source list is a gap. A removal with no ticket is a gap.

## Summary Revisited

An access review confirms that permissions remain appropriate. Define scope, frequency, and independence. The record must name the reviewer, accounts, decisions, and dates. Retain the source list. Auditors sample these records.

## More Account Types

Human users need review. Service accounts need owners. Privileged accounts need close attention. Shared accounts should be avoided.

A service account with no owner is a common gap. Assign one before the review.

A former employee account is a high-risk item. Offboarding should remove it. The review catches misses.

## More Review Records

A review record should show the source list. It should show the date. It should show the reviewer. It should show each decision.

A removal should produce a ticket. The ticket should have a date.

A decision to keep access should name a reason. "Still needed" is weak. Name the job function.

## More Script Notes

The helper flags accounts without expiry and service accounts without owners. It does not decide appropriateness.

Test it with three rows. One flags no expiry. One flags a missing owner. One is clean. The sample is NOT_TESTED.

## More Auditor Notes

The auditor samples reviews. Checks dates. Checks independence. Checks decisions. Traces removals.

A late review is an exception. Explain the cause.

## Summary Revisited

An access review confirms that permissions remain appropriate. Define scope, frequency, and independence. Retain the source list and the decision record. Auditors sample these records.

## More Onboarding Links

Onboarding creates access. The request should name the role. An approver should decide. The identity platform should record the account.

The review later checks whether the access is still needed. The two controls connect.

## More Offboarding Links

Offboarding removes access. The departure notice should have a date. The disable action should have a date. The gap between them matters.

A review may find an account that should have been removed. That becomes a ticket and a finding.

## More Independence Examples

A manager reviews the team's access. A peer reviews the manager's access. A security analyst reviews service accounts.

Rotation prevents routine self-review. Record the reviewer.

## More Auditor Exceptions

Late review. Missing source list. Missing reviewer. No removal ticket. Self-review.

Each exception has a fix. Schedule. Retention. Assignment. Tracking. Rotation.

## More Review Frequency Guidance

High privilege accounts may need monthly review. Standard accounts may need quarterly review. Temporary access should expire.

The schedule should be in the procedure. The auditor compares records with the schedule.

A missed review should be logged with a reason. A late review should carry its actual date.

## More Evidence Storage

Store the source export and the decision record together. Use consistent names with dates.

A register entry should point to both. See [[22-SOC-2-Evidence-Register]].

Limit access. A user list may contain sensitive role information.

## More Common Findings

A review with no reviewer name. A review with no source list. A removal with no ticket. A review performed by the account owner. A review done late.

Each finding has a fix. Add fields. Retain the source. Track removals. Rotate reviewers. Use a calendar.

## More Framework Notes

NIST SP 800-53 Rev. 5 includes access control families. CIS Controls v8.1 includes account management safeguards. These help design the control. They are not official SOC 2 mappings.

## More Worked Review Records

Record one. System: dashboard. Date: March 31. Reviewer: security lead. Source: identity export. Accounts: twelve. Decisions: ten approved, two removed. Tickets: two.

Record two. System: dashboard. Date: June 30. Reviewer: security lead. Source: identity export. Accounts: eleven. Decisions: all approved.

Record three. System: database. Date: September 30. Reviewer: peer reviewer. Source: database roles export. Accounts: six. Decisions: one escalated.

Each record should be stored with its source export. The pair is strong evidence.

## More on Removals

A removal should happen promptly. The ticket should show when.

A removal that never happens is a gap. The review decision alone is not enough.

A reviewer should follow up on open removals. The next review should confirm.

## More on Privileged Access

Administrators deserve closer review. A smaller population makes review practical.

A privileged account should have a named person. A shared privileged account breaks accountability.

A service account with privileged rights needs an owner and an expiry review.

## More on Review Preparation

Export the access list before the review. Use a consistent format. Include all account types.

Compare with the role expectations. A role should define the access it needs.

Mark each account. Write a reason for each decision.

## More on Evidence Packaging

Store the source export and the decision record together. Use the same identifier.

Add both to the register. The auditor can then request one package.

## More on follow-up

Check removals after a week. Confirm the account is disabled.

Archive the completed package. Retain it for the period.

## More on Customer Duties

A customer may hold access to the provider's portal. Those accounts are user entity duties. See [[03-Service-Organizations-and-User-Entities]].

A CUEC may require the customer to review access. Assign it to an owner.

## Final Review Checklist

Scope defined. Frequency stated. Independence confirmed. Source retained. Decisions recorded. Removals ticketed. Evidence stored. Auditor samples ready.

A review program that passes this check is prepared. It still requires honest operation.

## Extended Practical Scenario

Northstar Analytics, LLC is a fictional SaaS provider. Its security lead, Jordan Lee, reviews privileged access each quarter. At the start of each quarter, he exports the access list from the identity platform and runs the helper script from this note.

In one quarter, the script flags a service account with no owner. Jordan assigns an owner before the review begins. The review record lists twelve privileged accounts. Jordan approves ten and removes two. Each removal becomes a ticket in TrackPoint, a fictional tracker. The record names Jordan as reviewer and the chief executive as approver.

The source export and the decision record are stored together. Both are added to Evault, a fictional evidence register.

Harbor Assurance Group, LLP is the fictional auditor. It samples four quarterly reviews. It finds one review completed six days late. The report notes the exception. Northstar adds a calendar reminder and verifies the next review is on time.

The scenario shows that access review is a cycle. Export, compare, decide, remove, record, verify. Each step leaves evidence.

## Extended Script Explanation

The helper script from this note reads a fictional access list. It flags two conditions. An account without an expiry date is flagged. A service account without an owner is flagged.

The expiry check matters because temporary access should end. A missing expiry means the account may persist indefinitely. The owner check matters because a service account with no owner cannot be reviewed meaningfully.

The script uses only the standard library. It does not connect to an identity platform. A real implementation would read an export. It would protect the data file.

The output is a list of flagged accounts. The reviewer then decides what to do. The script does not decide appropriateness. That requires knowledge of roles.

Testing method: create three rows. One clean. One without an expiry date. One service account without an owner. Confirm the script flags two rows. The sample code is NOT_TESTED and output is illustrative.

## Final Note

Access review is a cycle, not an event. Export, compare, decide, remove, record, verify. Each step should leave evidence.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63 Digital Identity Guidelines](https://csrc.nist.gov/publications/detail/sp/800-63/3/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [Center for Internet Security](https://www.cisecurity.org/controls/v8-1) — CIS. Accessed 2026-11-27.
