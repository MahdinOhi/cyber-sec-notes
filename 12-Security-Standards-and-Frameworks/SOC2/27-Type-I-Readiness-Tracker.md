---
title: Type I Readiness Tracker
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - type-1
  - readiness
  - tracker
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# Type I Readiness Tracker

> [!info]+ Key idea
>
> A Type I readiness tracker lists design tasks with owners and due dates. It focuses on scope, risk, controls, and proof of placement. It is a planning tool, not an audit opinion.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Tracker design is explained here in original words.

## Introduction

Type 1 work has a short timeline. The organization must define scope, assess risk, design controls, and show placement in operation by an as-of date. Tasks can be missed easily.

A tracker makes the work visible. It lists each task, its owner, its due date, its status, and the evidence that will prove completion. A weekly review keeps momentum.

This note describes a fictional tracker structure. It uses synthetic data. It does not claim that a tracker guarantees a SOC 2 report or a clean opinion.

## What Type 1 Readiness Requires

Type 1 readiness focuses on design and placement. The main workstreams are as follows:

- Define the target report and as-of date.
- Define the system boundary.
- Select the categories.
- Perform a risk assessment.
- Build a control matrix.
- Approve policies and procedures.
- Implement controls.
- Assign control owners.
- Confirm placement in operation.
- Prepare the system description draft.
- Identify CUECs and subservice organizations.
- Run a dry run.

Each workstream becomes tracker rows.

## Tracker Fields

A useful tracker includes the following columns:

- Task identifier.
- Workstream.
- Task description.
- Owner.
- Due date.
- Status.
- Evidence expected.
- Evidence location.
- Reviewer.
- Review date.
- Blocking, yes or no.
- Notes.

A blocking task must be complete before the examination starts. A missing risk register is blocking. A missing training poster is not.

Status values can be not started, in progress, done, verified, or blocked. Verified is different from done. Verified means a reviewer checked the evidence.

## The Tracker Flow

The diagram below shows how tasks move through the tracker. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Task added"] --> B["Owner assigned"]
  B --> C["Due date set"]
  C --> D["Work performed"]
  D --> E["Evidence added"]
  E --> F["Reviewer checks evidence"]
  F --> G["Marked verified"]
  F --> H["Returned for rework"]
  H --> D
  G --> I["Readiness complete"]
```

Read the flow in order. A task is added and assigned. A due date is set. Work is performed. Evidence is added. A reviewer checks it. The task is verified or returned. When all blocking tasks are verified, readiness is complete.

## Sample Tracker Rows

The table below shows fictional tasks for a SaaS provider.

| ID | Workstream | Task | Owner | Due | Status | Evidence |
|---|---|---|---|---|---|---|
| T-01 | Scope | Approve system boundary | Jordan Lee | 2026-06-05 | Verified | Signed scope memo |
| T-02 | Scope | Select security and availability | Priya Raman | 2026-06-05 | Verified | Scope decision record |
| T-03 | Risk | Complete risk workshop | Jordan Lee | 2026-06-12 | Verified | Risk register |
| T-04 | Risk | Link risks to criteria | Priya Raman | 2026-06-16 | In progress | Updated register |
| T-05 | Controls | Build control matrix | Priya Raman | 2026-06-20 | Not started | Matrix CSV |
| T-06 | Policies | Approve access control policy | Jordan Lee | 2026-06-22 | Not started | Approval record |
| T-07 | Implement | Enforce MFA for administrators | Alex Morgan | 2026-06-26 | Not started | Config export |
| T-08 | Shared duties | Draft CUECs | Priya Raman | 2026-06-30 | Not started | CUEC list |
| T-09 | Vendors | Confirm CloudPeak carve-out | Alex Morgan | 2026-07-02 | Not started | Vendor register |
| T-10 | Description | Draft system description | Priya Raman | 2026-07-08 | Not started | Draft document |
| T-11 | Dry run | Simulate auditor walkthrough | ClearPath Review | 2026-07-12 | Not started | Dry run notes |

These rows are examples. A real tracker should reflect the actual system.

## Placement in Operation Evidence

Type 1 requires proof that controls were placed in operation at the as-of date. The tracker should name that proof for each control.

Examples include the following:

- An approved policy with a date before the as-of date.
- A configuration export showing a setting.
- A named control owner in a role document.
- A procedure published before the as-of date.
- A training completion record.
- A first instance of a control activity.

A control described but not implemented is not ready. The tracker should mark it blocked.

## Sequencing the Work

Sequence matters. Scope comes before risk. Risk comes before controls. Controls come before policies and implementation. The system description comes last.

A useful sequence is as follows:

1. Set the as-of date and report type.
2. Approve scope and categories.
3. Run the risk workshop.
4. Build the control matrix.
5. Approve policies and procedures.
6. Implement technical and manual controls.
7. Confirm placement evidence.
8. Draft the system description.
9. Identify CUECs and vendors.
10. Run the dry run.
11. Close blocking tasks.

The tracker should show dependencies. A task that starts too early may be reworked.

## Python Tracker Status Report

The script below summarizes a fictional tracker by status. It supports weekly reviews.

Purpose: count tasks by status and list blocking tasks that are not verified.

Prerequisites: Python 3. Dependencies: standard library only. Installation: no third-party packages are needed.

```python
import csv
from collections import Counter

with open("fictional_type1_tracker.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

counts = Counter(row["status"] for row in rows)
print("Task counts by status:")
for status, count in sorted(counts.items()):
    print(f"{status}: {count}")

print("Blocking tasks not verified:")
for row in rows:
    if row.get("blocking", "").strip().lower() == "yes" and row["status"] != "verified":
        print(f"{row['task_id']}: {row['task']} - {row['status']}")
```

Explanation: the script counts statuses and lists blocking tasks that are not verified. Output is plain text.

Expected output format: status counts followed by lines such as `T-05: Build control matrix - not started`. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should validate the header.

Security considerations: the sample file is fictional. Do not include personal contact details beyond role names.

Limitations: the script does not judge evidence quality. It only reads status values.

Testing method: create four rows with mixed statuses. Confirm counts and blocking list match the input.

## Weekly Review Routine

A weekly review keeps the tracker useful. A short meeting works.

1. Open the tracker and run the status script.
2. Ask each owner for progress on overdue tasks.
3. Identify new blockers.
4. Adjust due dates with a reason.
5. Confirm evidence for tasks marked done.
6. Record minutes.

Minutes become governance evidence. See [[06-Common-Criteria-Overview]].

## Common Mistakes and Misconceptions

The first mistake is marking a task done without evidence. Use verified status only after review.

The second mistake is ignoring dependencies. Work done out of order is reworked.

The third mistake is a huge tracker with hundreds of minor tasks. Keep it focused on meaningful work.

The fourth mistake is forgetting CUECs and vendors. They are part of the system description.

The fifth mistake is treating the tracker as proof. It is a management tool. See [[20-SOC-2-Limitations]].

The sixth mistake is asserting an unverified criteria edition. Use the report's basis.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It targets a Type 1 report with an as-of date. Priya Raman maintains the tracker in a fictional file called Type1Plan.csv.

Each Friday, Priya runs the status script. In week three, it shows that T-04 and T-05 are overdue. The root cause is a delay in the risk workshop. Priya reschedules T-05 and records the reason in the notes column.

By week six, all blocking tasks are verified. The dry run finds one issue. The system description names a fictional marketing site as in scope, but the site does not process customer data. Priya corrects the description.

Harbor Assurance Group, LLP is the fictional auditor. The clean tracker does not replace the audit. It simply makes preparation visible. This example is fictional and for learning only.

## Relationship to Other Concepts

Type 1 examination is described in [[12-SOC-2-Type-I]].

Readiness assessment is described in [[15-SOC-2-Readiness-Assessment]].

Type 2 tracker is described in [[28-Type-II-Readiness-Tracker]].

The lab [[SOC-2-Readiness-Lab]] provides practice.

## Limitations

This note describes a fictional tracker. It does not reproduce official standards. It does not assert an unverified revision label. The Python example is NOT_TESTED. A tracker does not guarantee a report or an opinion. Readers should confirm needs with their auditor.

## Summary

A Type 1 readiness tracker lists design tasks with owners, dates, and evidence. Focus on scope, risk, controls, policies, placement, and the system description. Mark tasks verified only after evidence review. A weekly review keeps the plan current. The tracker supports preparation; it is not the examination.

## More Tracker Fields

A tracker may include dependencies, evidence identifiers, and reviewer names. Dependencies show what must finish first. Evidence links show proof. Reviewers show who verified.

A blocking field separates must-do work from nice-to-do work. A blocking gap stops the engagement.

A notes field records reasons for changes. A reschedule without a reason is hard to explain.

## More Task Examples

Approve scope. Select categories. Run risk workshop. Build control matrix. Approve policies. Implement controls. Confirm placement. Draft description. List CUECs. Confirm vendors. Run dry run.

Each task has an owner and a due date. Each has expected evidence.

## More Placement Examples

An approved policy with a date. A configuration export with a source. A named owner in a role document. A published procedure. A first instance of a control activity.

A planned control is not placed. A document without deployment is not placed.

## More Review Guidance

Run a status script weekly. Ask owners about overdue tasks. Identify blockers. Adjust dates with reasons. Check evidence for done tasks. Record minutes.

## Summary Revisited

A Type 1 tracker lists design tasks with owners, dates, and evidence. Focus on scope, risk, controls, policies, placement, and the description. Mark verified only after review. A tracker supports preparation; it is not the examination.

## More Task Dependencies

Scope comes before risk. Risk comes before control design. Controls come before placement evidence. Description comes last.

A task started too early may be reworked. The tracker should show dependencies.

A blocked task should name the blocker. The sponsor should resolve it.

## More Evidence Examples

An approved policy with a date. A configuration export with a source. A role document with an owner. A published procedure. A first instance of a control.

A planned control is not placed. A document without deployment is not placed.

## More Review Examples

Open the tracker. Run the status script. Ask about overdue tasks. Identify blockers. Adjust dates with reasons. Check evidence for done tasks. Record minutes.

Minutes show oversight. They support governance.

## More Common Errors

Marking done without evidence. Ignoring dependencies. A huge tracker of minor tasks. Forgetting CUECs. Treating the tracker as proof.

## Extended Practical Scenario

Northstar Analytics, LLC is a fictional SaaS provider. It targets a Type 1 report with an as-of date. Priya Raman maintains the tracker in a fictional file called Type1Plan.csv.

Each Friday, Priya runs the status script from this note. In week three, it shows that two tasks are overdue. The root cause is a delay in the risk workshop. Priya reschedules the dependent task and records the reason in the notes column.

By week six, all blocking tasks are verified. The dry run finds one issue. The system description names a fictional marketing site as in scope, but the site does not process customer data. Priya corrects the description.

Harbor Assurance Group, LLP is the fictional auditor. The clean tracker does not replace the audit. It simply makes preparation visible. This example is fictional and for learning only.

The scenario shows the value of a weekly rhythm. A small problem found in week three is easy to fix. The same problem found during fieldwork is costly.

## More Scope Tasks

Scope work should be completed first. Write the boundary statement. Name the categories. Name the exclusions. Get approval.

A scope error affects every later task. A component that handles customer data should not be silently excluded.

## More Policy Tasks

List the policies needed for the selected categories. Draft each. Review with stakeholders. Approve. Publish. Record the dates.

A policy with no approval date is weak evidence. A policy with no owner will drift.

## More Implementation Tasks

Configure technical controls. Publish procedures. Assign owners. Record a first instance of each control.

A planned control is not placed in operation. A document without deployment is not enough.

## Extended Script Explanation

The status script from this note reads a fictional task CSV. It counts tasks by status. It lists blocking tasks that are not yet verified.

The count gives a quick view of progress. The blocking list tells the sponsor where to act. A task marked done but not verified still appears. That is intentional. Verification is a separate step.

A production version should validate the header. It should check for unknown status values. It should report clear errors. The sample uses fictional data and role names.

Testing method: create four rows with mixed statuses. Mark one as blocking and not verified. Confirm the counts and the blocking list match. The sample code is NOT_TESTED and output is illustrative.

## More Framework Notes

NIST SP 800-30 Rev. 1 is older risk guidance. NIST SP 800-53 Rev. 5 offers control detail. These sources help design tasks. They are not official SOC 2 mappings.

## Final Note

A tracker does not guarantee a report. It makes preparation visible. The auditor still performs the examination.

## Extended Review Questions and Answers

What is the as-of date? The date on which controls must be placed in operation.

Does a planned control count? No. It must be implemented.

Does readiness produce an opinion? No. The auditor issues the opinion.

Should blockers be closed before the audit? Yes. They can delay or weaken the engagement.

How often should the tracker be reviewed? Weekly works for most small programs.

Does a verified task need evidence? Yes. Verification without evidence is not verification.

## More on Traceability

Each task should name the evidence that will prove completion. A task without evidence cannot be verified.

A task should name a reviewer. The reviewer should not be the owner when practical.

## Final Checklist

Scope approved. Categories selected. Risks registered. Controls mapped. Policies approved. Controls implemented. Placement confirmed. Description drafted. CUECs listed. Vendors confirmed. Dry run complete. Blockers verified.

## More on As-of Date Planning

The as-of date should be realistic. A date too soon produces gaps. A date too far away delays the report.

Work backward from the date. Allow time for design, implementation, and verification. Add buffer for surprises.

A weekly review keeps the plan on track. A task that slips should be rescheduled with a reason.

## More on Evidence Naming

Each task should name expected evidence. Use the same name in the evidence register. Consistency helps the auditor.

A task with vague evidence cannot be verified. Write the record name.

## Final Checklist

Date set. Scope approved. Categories selected. Risks registered. Controls mapped. Policies approved. Controls implemented. Placement confirmed. Description drafted. CUECs listed. Vendors confirmed. Dry run done.

## Extended Scenario Continued

Priya Raman continues the fictional Type 1 tracker into week seven. The script shows all blocking tasks verified. She schedules the dry run with ClearPath Review, a fictional consultancy.

The dry run reveals that the backup control owner cannot explain the restore procedure. The task is marked not verified. A training session is scheduled. A second walkthrough passes.

Management reviews the tracker at a weekly meeting. The minutes record the decision to proceed. Harbor Assurance Group, LLP is the fictional auditor. The clean tracker reduces preparation time.

## More on Task Fields

A due date should be specific. A month is not enough for a weekly plan.

A notes field should record reasons. A reschedule without a reason is hard to explain.

A reviewer field should name a person. A reviewer should be independent of the owner where practical.

## Final Summary

A Type 1 readiness tracker lists design tasks with owners, dates, and evidence. Focus on scope, risk, controls, policies, placement, and the system description. Mark tasks verified only after review. The tracker supports preparation; it is not the examination.

## Additional Review Questions

What happens if the as-of date slips? Reschedule the engagement and record why.

Can a planned control be marked verified? No. It must exist.

Who approves the start of the engagement? Management. The approval should be recorded.

## Closing Note

A tracker is management information. It shows what is planned, what is done, and what is verified. It does not replace the auditor's work.

## Final Review Checklist

Scope approved. Categories selected. Risks registered. Controls mapped. Policies approved. Controls implemented. Placement confirmed. Description drafted. CUECs listed. Vendors confirmed. Dry run complete. Blocking gaps verified. Management approval recorded.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
