---
title: Type II Readiness Tracker
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - type-2
  - readiness
  - tracker
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# Type II Readiness Tracker

> [!info]+ Key idea
>
> A Type II readiness tracker schedules control activities and evidence collection across the period. It turns a long interval into monthly work. It prevents gaps that cannot be repaired later.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Tracker design is explained here in original words.

## Introduction

A Type 2 examination covers a period. The length may be three, six, or twelve months. The hardest part is not starting. The hardest part is keeping controls running and records complete for the whole period.

A tracker makes that discipline visible. It lists each recurring control activity, its owner, its due date, and the evidence it produces. A monthly review confirms completion. A gap found early can be addressed honestly.

This note describes a fictional tracker for Type 2 readiness. It uses synthetic data. It does not claim that a tracker guarantees a SOC 2 report or a clean opinion.

## Type 1 Versus Type 2 Tracking

The two trackers serve different purposes.

The Type 1 tracker focuses on design tasks. It ends when the as-of date arrives. See [[27-Type-I-Readiness-Tracker]].

The Type 2 tracker focuses on recurring operations. It runs throughout the period. It repeats monthly, quarterly, or annually.

A Type 2 tracker should also carry design tasks at the start. Scope, risk, and control matrix work still matter. After that, the tracker becomes a schedule of evidence.

## Tracker Structure

A useful Type 2 tracker includes these columns:

- Activity identifier.
- Control identifier.
- Activity description.
- Frequency.
- Owner.
- Due date or due month.
- Completion date.
- Evidence identifier.
- Evidence location.
- Status.
- Reviewer.
- Notes.

Frequency values may be monthly, quarterly, semiannual, or annual. The due month should be clear.

Status values can be scheduled, due, complete, verified, missed, or not applicable. A missed activity needs a reason and a remediation note.

## Recurring Activities

Common recurring activities include the following:

- Access reviews, often quarterly.
- Change ticket reviews, often monthly.
- Monitoring alert reviews, often monthly.
- Backup restore tests, often quarterly.
- Vulnerability scans, often monthly.
- Patch compliance reviews, often monthly.
- Vendor report reviews, often annual or semiannual.
- Risk register reviews, often semiannual.
- Control meetings, often monthly.
- Policy reviews, often annual.
- Training, often annual or at onboarding.

Each activity should match the control matrix. A mismatch creates confusion. See [[21-SOC-2-Control-Matrix]].

## The Monthly Cycle

The diagram below shows the monthly rhythm. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Month starts"] --> B["List activities due"]
  B --> C["Owners perform activities"]
  C --> D["Evidence added to register"]
  D --> E["Tracker updated"]
  E --> F["Reviewer checks completeness"]
  F --> G["Gaps logged"]
  G --> H["Remediation assigned"]
  H --> F
  F --> I["Month closed"]
  I --> A
```

Read the diagram as a repeating cycle. Each month starts with a due list. Owners perform activities. Evidence is added to the register. The tracker is updated. A reviewer checks completeness. Gaps are logged and assigned. When the month is clean, it closes. The next month begins.

## Evidence Linkage

Every tracker row should point to an evidence register entry. The link turns a schedule into proof. Without the link, the tracker says only that work was planned.

The evidence register is described in [[22-SOC-2-Evidence-Register]]. The relationship is simple. The tracker answers "what should happen?" The register answers "what record proves it happened?"

## Coverage Views

A Type 2 reviewer needs two views.

The calendar view shows activities by month. It reveals clustering and gaps.

The control view shows all activities for one control. It reveals whether a control ran on schedule across the period.

A tracker should support both views. A CSV file can be filtered. A spreadsheet can use pivot tables. The tool is less important than the clarity.

## Python Due-Activity Report

The script below lists activities due in a given fictional month and flags those not verified. It supports monthly review.

Purpose: produce a due list and highlight incomplete items.

Prerequisites: Python 3. Dependencies: standard library only. Installation: no third-party packages are needed.

```python
import csv

TARGET_MONTH = "2026-08"

with open("fictional_type2_tracker.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

due = [row for row in rows if row.get("due_month", "") == TARGET_MONTH]

print(f"Activities due in {TARGET_MONTH}:")
for row in due:
    state = "verified" if row["status"] == "verified" else row["status"]
    print(f"{row['activity_id']} {row['activity']} ({state}) - {row['owner']}")

open_count = sum(1 for row in due if row["status"] != "verified")
print(f"Not yet verified: {open_count} of {len(due)}")
```

Explanation: the script filters rows by a target month, prints each due activity with status and owner, and counts items not yet verified.

Expected output format: a header line, one line per activity, and a count line. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should validate the header.

Security considerations: the sample file is fictional. Use role names rather than personal contact details.

Limitations: the script reads status values only. It cannot verify evidence quality. Human review is required.

Testing method: create rows for two months with three activities in the target month. Confirm only those three print and the count is correct.

## Handling Missed Activities

A missed activity is a fact. The tracker should record it with a reason.

A practical response includes the following steps:

1. Mark the activity as missed with the date.
2. Record the reason, such as staff absence.
3. Assess the effect on the period.
4. Perform the activity late if it still provides value.
5. Label the late evidence with its actual date.
6. Add a remediation action to prevent recurrence.
7. Verify the remediation later.

Never change the date to make the record look on time. See [[19-SOC-2-Examination-and-Remediation]].

## Period-End Preparation

When the period ends, the tracker becomes a completeness check. The team should confirm that every scheduled activity has an evidence entry.

A final review should ask the following:

- Did every month have the required activities?
- Are all evidence locations valid?
- Are missed activities explained?
- Are corrective actions verified?
- Does the period match the report?

The result is a clean handoff to the auditor. See [[13-SOC-2-Type-II]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It runs a twelve-month Type 2 period. Priya Raman maintains a fictional tracker called Type2Plan.csv.

The tracker lists 14 recurring activities. Access reviews are due each quarter. Change reviews and control meetings are due monthly. Restore tests and vendor reviews are due quarterly and annually.

Priya runs the due script at the start of each month. In August, it shows that a restore test is not verified. She finds that the test ran but the record was not added to Evault, a fictional evidence register. She adds it with the actual date and marks it verified.

In October, a monthly control meeting is missed because of a fictional illness. Priya records the reason, holds the meeting late, and adds a reminder for the next month. The auditor later sees the honest record and the remediation.

Harbor Assurance Group, LLP is the fictional auditor. The clear tracker speeds sample selection. It does not replace testing. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is building the tracker after the period starts. Start before the first activity is due.

The second mistake is treating completion as verification. A reviewer should check the evidence.

The third mistake is changing dates to hide a miss. Record the truth.

The fourth mistake is omitting evidence links. The tracker then cannot support the audit.

The fifth mistake is ignoring annual activities. A policy review due once a year is easy to forget.

The sixth mistake is treating the tracker as proof of control effectiveness. It shows schedule and status, not quality.

## Relationship to Other Concepts

Type 2 examination is described in [[13-SOC-2-Type-II]].

Comparison with Type 1 is in [[14-Type-I-vs-Type-II-Comparison]].

Readiness assessment is in [[15-SOC-2-Readiness-Assessment]].

Evidence register is in [[22-SOC-2-Evidence-Register]].

## Limitations

This note describes a fictional tracker. It does not reproduce official standards. It does not assert an unverified revision label. The Python example is NOT_TESTED. A tracker does not guarantee a report or an opinion. Readers should confirm needs with their auditor.

## Summary

A Type 2 readiness tracker schedules recurring control activities across the period. Each activity has an owner, a frequency, a due month, and an evidence link. A monthly review verifies completion. Misses are recorded honestly with reasons and remediation. A clean tracker speeds the audit but does not replace it.

## More Tracker Fields

A tracker may include the control link, the frequency, the due month, the completion date, the evidence identifier, the location, the reviewer, and notes.

The due month drives monthly planning. The completion date shows timeliness. The evidence link proves work.

A status value of missed should carry a reason. A reason makes the record honest.

## More Activity Examples

Access reviews quarterly. Change reviews monthly. Alert reviews monthly. Restore tests quarterly. Vulnerability scans monthly. Patch reviews monthly. Vendor reviews annually. Risk reviews semiannually. Control meetings monthly. Policy reviews annually. Training annually.

Each activity should match the control matrix. A mismatch creates confusion.

## More Monthly Cycle Details

List activities due. Ask owners to perform them. Add evidence to the register. Update the tracker. Review completeness. Log gaps. Assign remediation. Close the month.

A month that closes cleanly is a small achievement. Repeat it twelve times.

## More Missed Activity Guidance

Mark the activity missed. Record the reason. Assess the effect. Perform it late if useful. Label the evidence with the actual date. Add a remediation action. Verify later.

Never change a date to hide a miss.

## Summary Revisited

A Type 2 tracker schedules recurring activities across the period. Each activity has an owner, frequency, due month, and evidence link. A monthly review verifies completion. Misses are recorded honestly. A tracker speeds the audit but does not replace it.

## More Calendar Views

A calendar view shows activities by month. It reveals clustering and gaps.

A control view shows all activities for one control. It reveals schedule health.

A tracker should support both. A CSV can be filtered. A spreadsheet can use a pivot table.

## More Evidence Links

Each row should point to an evidence register entry. The link turns a schedule into proof.

Without the link, the tracker says only that work was planned.

A broken link is a gap. Review links monthly.

## More Missed Activity Examples

A restore test missed in August. Reason: staff absence. Action: perform in September with actual date. Remediation: add a backup owner.

A control meeting missed in October. Reason: illness. Action: hold late. Remediation: calendar reminder.

Each record is honest. The auditor can follow it.

## More Period-End Steps

Confirm every month has activities. Confirm every evidence link works. Confirm misses have reasons. Confirm actions are verified. Confirm the period matches the report.

## Extended Practical Scenario

Northstar Analytics, LLC is a fictional SaaS provider. It runs a twelve-month Type 2 period. Priya Raman maintains a fictional tracker called Type2Plan.csv.

The tracker lists fourteen recurring activities. Access reviews are due each quarter. Change reviews and control meetings are due monthly. Restore tests and vendor reviews are due quarterly and annually.

Priya runs the due script from this note at the start of each month. In August, it shows that a restore test is not verified. She finds that the test ran but the record was not added to Evault, a fictional evidence register. She adds it with the actual date and marks it verified.

In October, a monthly control meeting is missed because of a fictional illness. Priya records the reason, holds the meeting late, and adds a reminder for the next month. The auditor later sees the honest record and the remediation.

Harbor Assurance Group, LLP is the fictional auditor. The clear tracker speeds sample selection. It does not replace testing. This example is fictional and for learning only.

The scenario shows that honesty is more valuable than a perfect-looking tracker. A recorded miss with a fix tells a credible story.

## More Design Tasks at the Start

The tracker should include design tasks before the period begins. Confirm scope. Confirm categories. Close findings. Configure retention. Publish procedures.

A period that starts with weak design will produce findings. Fix design first.

## More Monthly Discipline

The monthly cycle is the heart of Type 2 readiness. List activities. Perform them. Add evidence. Update the tracker. Review completeness. Log gaps. Verify fixes.

A month that closes cleanly is one step toward a clean report. Repeat the cycle.

## Extended Script Explanation

The due script from this note filters a fictional tracker by a target month. It prints each activity with its status and owner. It counts items not yet verified.

The output supports a monthly meeting. The owner list assigns follow-up. The count shows how much work remains.

A production version should validate the header. It should parse due dates properly. It should report clear errors. The sample uses fictional data and role names.

Testing method: create rows for two months. Put three activities in the target month. Confirm only those three print and the count is correct. The sample code is NOT_TESTED and output is illustrative.

## More Framework Notes

NIST SP 800-53 Rev. 5 can inform control selection. NIST CSF 2.0 can organize the program. These sources help design activities. They are not official SOC 2 mappings.

## Final Note

A tracker speeds the audit. It does not replace it. Honest records matter more than a perfect-looking schedule.

## Extended Review Questions and Answers

What does the tracker schedule? Recurring control activities and their evidence.

Why link to the evidence register? The schedule becomes proof.

How are misses handled? Record the reason, perform late if useful, remediate.

Can a date be changed to hide a miss? No. That destroys credibility.

Does a tracker prove effectiveness? No. It shows schedule and status.

When is the period complete? When every scheduled activity has evidence or an explanation.

## More on Ownership

A recurring activity needs a stable owner. A role is better than a person.

A backup owner helps during absence. Record the backup.

Handoffs should be recorded. A new owner should understand the evidence duty.

## Final Checklist

Activities scheduled. Owners named. Frequencies set. Due months clear. Evidence links valid. Monthly reviews held. Misses explained. Remediation verified. Period complete.

## More on Period Start

The period should start when controls are ready. A period that starts with gaps will produce findings.

Confirm retention settings before the start. Confirm evidence locations. Confirm owners. Confirm the register is open.

A short stability check helps. Run one cycle of each recurring activity before the period begins.

## More on Management Reporting

A monthly report should show scheduled, completed, and missed activities. It should show open remediation items.

A sponsor should review the report. Escalation should be quick.

## Final Checklist

Period set. Retention ready. Activities scheduled. Owners named. Evidence links valid. Monthly reviews held. Misses explained. Remediation verified. Period closed.

## Extended Scenario Continued

In the fictional month eleven, Priya Raman runs the due script again. It shows that the quarterly vendor review is not verified. She finds that CloudPeak Hosting's report was reviewed but the memo was not stored in Evault, a fictional evidence register. She stores it with the actual review date.

In month twelve, all activities are verified. The period closes. Priya prepares a completeness check with the tracker and register side by side. Every scheduled activity has an entry or an explanation.

Harbor Assurance Group, LLP is the fictional auditor. The clear handoff speeds sample selection. The tracker does not replace testing.

## More on Period-End Checks

Compare the tracker with the register. A scheduled activity without an evidence entry is a gap.

Check dates. A record outside the period does not count.

Check explanations. A missed activity should name a reason and a fix.

Check verification. A remediated item should have a verification note.

## Final Summary

A Type 2 readiness tracker schedules recurring activities across the period. Each activity has an owner, frequency, due month, and evidence link. A monthly review verifies completion. Misses are recorded honestly. A tracker speeds the audit but does not replace it.

## Additional Review Questions

What happens if a month closes with gaps? Record them and continue. Do not hide them.

Can a missed activity be backdated? No. Use the actual date.

What proves a fix worked? A new record with a date and a reviewer.

Does a tracker replace the audit? No. It supports it.

## Closing Note

A tracker makes a long period manageable. It turns twelve months into twelve repeatable cycles. Honest records matter more than a perfect-looking schedule.

## Final Review Checklist

Period set. Retention ready. Activities scheduled. Owners named. Frequencies set. Due months clear. Evidence links valid. Monthly reviews held. Misses explained. Remediation verified. Period closed.

## Closing Checklist Repeated

Activities scheduled. Owners named. Evidence linked. Reviews held. Misses explained. Remediation verified. Period closed. The tracker supports preparation. It never replaces the auditor's own work.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
