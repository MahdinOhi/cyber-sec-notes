---
title: Remediation Planning Case Study
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - remediation
  - case-study
  - corrective-action
  - fictional-data
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.cisecurity.org/controls/v8-1
  - https://www.pcisecuritystandards.org/document_library/
---

# Remediation Planning Case Study

This note follows the fictional Meridian DataWorks team as it turns gaps and findings into a remediation plan. It covers prioritization, dependencies, owners, verification, and the moment a remediation creates new risk. All data is fictional. The planning method is analytical.

> [!info]+ Key idea
>
> A remediation plan assigns an owner, a date, a verification method, and a residual risk target to every gap. It is a working schedule, not a wish list. The plan changes when evidence shows that risk did not fall.

## Starting point

By February 2026, Meridian had two inputs.

- The gap register from [[33-Gap-Assessment-Case-Study]] with 17 open or partial controls.
- The February internal audit findings from [[27-Audit-Findings-and-Corrective-Actions]], including seven findings.

The team merged them into one remediation backlog. Merging mattered. A gap and a finding with the same cause should produce one fix, not two projects. Three pairs merged: the leaver gap and F-2026-03, the change approval gap and F-2026-05, and the vendor review gap and F-2026-09.

The merged backlog had 21 items. Four were duplicates removed.

## Prioritization rules

Meridian used four rules, applied in order.

1. Contractual deadlines first. Items that affect the SOC 2 observation window or PCI assessment have fixed dates.
2. Critical and high risk next. Items with a score of 10 or more get a plan before lower items, regardless of effort.
3. Dependencies before dependents. A fix that unblocks others goes earlier.
4. Quick wins fill gaps in the schedule. Low-effort, moderate-risk items go into spare capacity.

> [!important]+ Deadlines override comfort
>
> A contractual date is not negotiable inside the program. If a fix cannot finish in time, the team must escalate and document a compensating control. Silence is not a plan.

## Dependencies

The team found three dependencies.

- Identity feed automation had to finish before the leaver process could be verified. The weekly exception report depended on the feed.
- Change approval enforcement in the pipeline had to finish before old tickets could be backfilled. Backfilling first would create records that the pipeline could not validate.
- Evidence metadata standards had to be agreed before the automated collector could be trusted.

Dependency order is shown in the fictional plan diagram.

```mermaid
flowchart TD
  A["Agree evidence metadata standard"] --> B["Deploy automated collector"]
  B --> C["Refresh evidence for SOC 2 window"]
  D["Automate HR to identity feed"] --> E["Weekly leaver exception report"]
  E --> F["Verify leaver sample in April"]
  G["Enforce approval in change pipeline"] --> H["Backfill older change records"]
  H --> I["Reperform change sample"]
  C --> J["Readiness review"]
  F --> J
  I --> J
  J --> K["External examination"]
```

The diagram shows three tracks that converge at the readiness review. A track that slips delays the review even if the other tracks finish early.

## The remediation plan

The plan is a table with owners and dates. The fictional entries below are representative, not the full list.

| Item | Action | Owner | Due | Verification | Residual target |
|---|---|---|---|---|---|
| R-01 | Automate HR to identity feed | Marcus Hale | 2026-03-31 | April leaver sample | 4 (low) |
| R-02 | Enforce approval in change pipeline | Leah Chen | 2026-03-15 | March change sample | 4 (low) |
| R-03 | Document Q1 restore test | Leah Chen | 2026-02-28 | Test record review | 2 (low) |
| R-04 | Vendor review backlog cleanup | Daniel Okafor | 2026-06-30 | 14 review records | 6 (moderate) |
| R-05 | Evidence metadata standard | Daniel Okafor | 2026-03-10 | Sample of 20 items | 3 (low) |
| R-06 | Expired TLS waiver review | Priya Raman | 2026-04-15 | Waiver or removal record | 4 (low) |

R-06 was added after a monitoring alert showed that a waiver had expired without action. The team treated the alert as a finding. That is correct behavior. A waiver expiry is a control failure until someone acts.

## Containment versus permanent fix

Every high item had two stages. Containment reduced immediate risk. The permanent fix removed the cause.

For R-01, containment meant manually disabling the four known active accounts within 24 hours. The permanent fix was the automated feed. For R-02, containment meant a manual approval checklist for changes. The permanent fix was pipeline enforcement.

> [!warning]+ Containment is not closure
>
> A team can live with a manual checklist for weeks. It cannot call the finding closed while the checklist is the only control. Closure requires the permanent fix and a verified result.

## Verification design

Meridian defined verification before starting work. Each item had a method, a sample, and a verifier who did not implement the fix.

| Item | Verification method | Sample | Verifier |
|---|---|---|---|
| R-01 | Recompute days from termination to disable | 20 leavers in April | Internal audit |
| R-02 | Inspect approval records in pipeline | 25 changes in March | Internal audit |
| R-03 | Read restore test record and result | One record | Compliance lead |
| R-04 | Check review dates for all vendors | 14 vendors | CISO |
| R-05 | Check metadata fields on collected items | 20 items | Internal audit |
| R-06 | Confirm waiver status or removal | One system | Platform lead |

The sample for R-01 matched the original audit sample size. That allowed a direct comparison. The verifier for R-04 was the CISO, who did not perform the reviews.

## Rescoring residual risk

After verification, the team rescored each item. The fictional results:

- R-01: inherent 12, residual 4. Closed in May 2026.
- R-02: inherent 16, residual 4. Closed in June 2026.
- R-03: inherent 8, residual 2. Closed in April 2026.
- R-04: inherent 8, residual 6. Still open in November 2026.
- R-05: inherent 6, residual 3. Closed in March 2026.
- R-06: inherent 12, residual 6. Still open in November 2026.

The two open items were reported to the steering committee each month. They were also disclosed in the internal dashboard. Hiding them would have made the program look healthier and made the risk real.

## When remediation creates new risk

Two fictional events showed that fixes have side effects.

1. The automated identity feed needed a service account with write access to the identity platform. That account became a new privileged identity. The team added it to the privileged access review and enabled MFA. Without that step, the fix would have created a stronger attack path than the gap it closed.
2. Enforcing approval in the change pipeline slowed emergency changes. Engineers began to bypass the pipeline twice in March. The team added an emergency path with after-the-fact approval within 24 hours. The control remained intact, and the bypass stopped.

> [!important]+ Review every fix for new exposure
>
> Automation adds identities. New tools add data flows. Process changes add workarounds. A remediation that introduces an unreviewed privilege is a risk transfer, not a risk reduction.

## Practical: a remediation tracker

The script below reads a fictional remediation CSV and prints items that are due soon or overdue. It uses the standard library.

Purpose: give the program team a weekly view of schedule risk. Prerequisites: Python 3.8 or later and a CSV file. Dependencies: none. No secrets are used.

```python
# remediation_view.py
# Fictional data. NOT_TESTED unless executed locally.
import csv
from datetime import date

TODAY = date(2026, 11, 27)
WINDOW_DAYS = 30


def load(path):
    with open(path, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))


def due_soon(rows):
    result = []
    for row in rows:
        if row["status"] == "Closed":
            continue
        due = date.fromisoformat(row["due"])
        delta = (due - TODAY).days
        if delta <= WINDOW_DAYS:
            result.append((row["id"], row["owner"], delta))
    return result


if __name__ == "__main__":
    for item_id, owner, delta in due_soon(load("remediation.csv")):
        state = "overdue" if delta < 0 else "due in days"
        print(f"{item_id} {owner} {state}={delta}")
```

Example `remediation.csv` with fictional rows:

```csv
id,owner,due,status
R-04,Daniel Okafor,2026-06-30,Open
R-06,Priya Raman,2026-04-15,Open
R-07,Leah Chen,2026-12-10,Open
```

Expected output format: one line per open item due within the window, with an owner and a signed day count. With these rows, only R-07 appears, with `due in days=13`. This output is illustrative and was not produced by execution. Error handling: invalid dates raise `ValueError`. Missing files raise `FileNotFoundError`. Security considerations: fictional data only. Limitations: the script has no dependency logic and no risk score. Testing method: add an item due yesterday and confirm a negative count with the word `overdue`. Validation status: NOT_TESTED.

## Governance of the plan

The remediation plan is reviewed weekly by the program team and monthly by the steering committee. Changes to due dates require a reason and an approver. An item cannot be closed by the implementer alone. The internal auditor records the verification result.

The board receives a quarterly summary with three numbers: items closed, items open, and items reopened after failed verification. A reopened item gets a short explanation.

## Common planning mistakes

- One owner for twenty items. Ownership must be specific.
- No verification method. The team cannot know whether the fix worked.
- Ignoring dependencies and then missing a fixed date.
- Closing on evidence of activity rather than evidence of result.
- Not rescoring residual risk after a fix.
- Treating an expired waiver as paperwork.
- Hiding open items from governance.

## Advanced topics

- Risk acceptance. If an item cannot be fixed, an authorized owner may accept the risk. Acceptance needs a written reason, a compensating control, and a review date.
- Remediation capacity. A team can only fix so much per cycle. Track capacity explicitly instead of promising everything.
- Change fatigue. Too many simultaneous fixes cause errors. Stagger high-risk changes.
- Audit interaction. An external auditor may accept a dated plan for an open item, depending on the framework. Do not assume acceptance.
- Continuous feedback. Monitoring data should reopen a finding when a control fails again. See [[28-Continuous-Control-Monitoring]].

## Summary

Meridian merged gaps and findings into one backlog, prioritized by contract, risk, and dependency, and assigned owners and verification methods. Containment came first, permanent fixes second. Residual risk was rescored after verification. Two open items remained visible to governance. Two fixes created new exposure and were corrected. The plan is a living schedule, not a closing document.

### Dependency network detail

The three tracks in the plan had hidden dependencies that were found during review.

- The identity feed needed a service account. Creating that account required an access request and MFA enrollment. The access request track had to finish before the feed could be deployed.
- The change pipeline enforcement needed a policy definition approved by the change board. The board met only twice a quarter. That meeting date became the critical path.
- The evidence metadata standard needed agreement from three teams. Without agreement, the collector would write fields that some owners rejected.

Meridian drew a dependency network before assigning dates. A dependency network is a graph where each node is a task and each edge means "must finish before." The longest path through the graph sets the earliest completion date. The team learned that the change board meeting, not the engineering work, controlled the schedule.

> [!note]+ Critical path
>
> The critical path is the longest chain of dependent tasks. A delay on that path delays the whole plan. A delay off the path may have no effect. Track the path, not just individual tasks.

### Capacity planning

The program team had four people. The plan initially required twenty-one items in six weeks. That was not possible. Meridian used a simple capacity rule: each person could carry three active items at a time, and one person was reserved for audit support. That gave nine active slots.

The team then sequenced work so that no more than nine items were active. Items outside capacity were scheduled for later cycles. This was honest. A plan that ignores capacity is a wish list.

| Week | Active items | New starts | Notes |
|---|---:|---:|---|
| 1 | 6 | 6 | Quick wins and containment |
| 2 | 9 | 3 | Identity feed starts |
| 3 | 9 | 0 | Change board meeting waits |
| 4 | 8 | 1 | Approval granted |
| 5 | 7 | 0 | Verification begins |
| 6 | 5 | 0 | Closure preparations |

Fictional data. The table shows that new starts stopped when capacity was full.

### Risk acceptance form

When an item cannot be fixed in time, an authorized owner may accept the risk. Meridian's form has eight fields.

```text
Risk acceptance (fictional)
Item: R-06 Expired TLS waiver
Residual score: 6 (moderate)
Reason: Legacy partner integration cannot support TLS 1.2 before 2026-06
Compensating control: Isolated network and daily log review
Owner: Priya Raman, CISO
Approver: Security steering committee
Review date: 2026-05-15
Expiry: 2026-06-30
```

Acceptance is not closure. The item remains open and visible. It is reported to governance until the expiry. Acceptance expires automatically. A form with no expiry becomes a permanent exemption.

### Verification evidence examples

Verification must produce evidence, not a statement.

| Item | Verification evidence | Why it works |
|---|---|---|
| R-01 | April leaver sample with recomputed dates | Shows operation after the fix |
| R-02 | March change sample with approver identities | Shows the field is enforced |
| R-03 | Restore test report with timestamp | Shows a test actually happened |
| R-04 | Vendor review register with 14 dates | Covers the full population |
| R-05 | Twenty evidence items with metadata fields | Shows the standard is used |
| R-06 | Waiver record with alert configuration | Shows the control now exists |

A statement such as "the team confirms the fix is complete" is not evidence. It is an assertion. The auditor needs a record that can be tested.

### A detailed practical: plan validator

The script below checks a fictional remediation plan for missing owners and verification methods.

```python
# plan_validate.py
# Fictional data. NOT_TESTED unless executed locally.
import csv

REQUIRED = ["id", "owner", "due", "verification", "status"]


def check(path):
    issues = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            identifier = row.get("id", "NO_ID")
            for field in REQUIRED:
                if not row.get(field):
                    issues.append(f"{identifier}: missing {field}")
            if row.get("owner") == "IT":
                issues.append(f"{identifier}: owner is not a person")
    return issues


if __name__ == "__main__":
    problems = check("plan.csv")
    print("\n".join(problems) if problems else "OK")
```

Purpose: catch incomplete plan rows before governance review. Prerequisites: Python 3.8 or later and `plan.csv`. Dependencies: none. No secrets. Expected output format: one line per issue or `OK`. This output is illustrative and was not produced by execution. Error handling: a missing file raises `FileNotFoundError`. A missing column raises `KeyError`. Security considerations: the plan is internal. Limitations: the script cannot assess whether a date is realistic. Testing method: add a row with `owner` set to `IT` and confirm an issue line. Validation status: NOT_TESTED.

### Escalation example

R-06 was due on 2026-04-15. By 2026-04-25 it was still open. The escalation matrix sent a reminder to the owner, then escalated to the CISO, then to the steering committee. The committee asked for a decision at its May meeting. The options were to fix the integration, accept the risk with a compensating control, or discontinue the service.

The committee chose a time-limited acceptance. It set a review date and an expiry. The item stayed on the dashboard. That visibility kept the decision alive. A hidden acceptance would have quietly become permanent.

### Post-remediation review

Meridian held a review in September 2026 after the major items closed. The review asked four questions.

1. Did residual risk fall to the target?
2. Did any fix introduce a new control that needed its own owner?
3. Did any fix create telemetry that could be used for monitoring?
4. Did the mapping need to change because the control changed?

The identity feed created a service account. That account became a new privileged identity with an owner and an MFA requirement. The change pipeline enforcement produced an approver field that became a monitored check. The mapping rows for access control stayed valid, but the evidence source changed. All four questions produced an action.

### Common planning mistakes continued

- Treating a plan as a one-time document. It is reviewed weekly.
- Allowing implementers to close their own items.
- Recording a due date without a verification date.
- Hiding items behind a composite status such as "on track."
- Ignoring the work needed to maintain a new control after the fix.
- Forgetting to update the risk register after closure.

### Summary of the fictional outcome

By November 2026, four of six representative items were closed. Two remained open and visible. The board received a quarterly summary with closed, open, and reopened counts. One item was reopened after failed verification. The team treated that as a success of the verification process, not a failure of the program. It meant the check caught an incomplete fix.

### Communicating the plan to governance

A remediation plan has three audiences with different needs. The program team needs the full task list. The steering committee needs exceptions, dependencies, and decisions. The board needs closure trends and open high items. Meridian produces three views from one plan record.

The board view contains five numbers: closed this quarter, open, overdue, reopened, and the oldest open item. It also contains one decision request. A board view with twenty rows is not a board view.

The steering view contains the critical path and any item that missed a date. It asks for decisions on acceptance and capacity. The program view contains every task with owner, date, verification method, and evidence link.

One source record, three views. Editing a view must never change the underlying plan. Meridian learned this when a committee member adjusted a date in a slide. The plan still showed the old date. The team now generates all views from the plan file.

### Handling a failed verification

In June 2026, verification of the change approval fix failed. The sample showed two changes without approver identity. The team had implemented the field but left a legacy import path open. The finding was reopened, and the severity stayed unchanged.

The response had four steps. First, contain by disabling the import path. Second, repeat root cause analysis: the import path was not in the original process map. Third, update the fix to cover both paths. Fourth, verify with a larger sample. The second verification passed in July.

A failed verification is not a punishment. It is information. The alternative is closing a finding that is still real. That is worse for the organization and worse for the audit.

### Linking remediation to the risk register

Every remediation item links to one or more risk entries. Closing a task does not automatically lower a risk score. The risk owner must rescored using the residual likelihood and impact. Meridian performs that rescoring at the same meeting where verification is reported.

A risk can remain above appetite after all linked tasks close. That is a signal to change the control design, not to close the risk. R-18 vendor risk in [[31-Fictional-Organization-Case-Study]] stayed at 6 after the review backlog cleared. The residual likelihood fell but the impact stayed high because a vendor could still hold sensitive data. The team added a contract review requirement.

### Detailed practical: a dependency report

The script below lists fictional plan items that block other items. It uses the standard library.

```python
# dependencies.py
# Fictional data. NOT_TESTED unless executed locally.
import json


def blockers(rows):
    blocked = set()
    for row in rows:
        blocked.update(row.get("depends_on", []))
    return [row for row in rows if row["id"] in blocked]


if __name__ == "__main__":
    with open("plan.json", encoding="utf-8") as handle:
        rows = json.load(handle)
    for row in blockers(rows):
        print(f"{row['id']} blocks others, owner={row['owner']}")
```

Purpose: find tasks that must finish early. Prerequisites: Python 3.8 or later and `plan.json`. Dependencies: none. No secrets. Expected output format: one line per blocking task. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. A missing `id` raises `KeyError`. Security considerations: internal fictional data only. Limitations: the script does not compute the longest path. Testing method: add a dependency on a task and confirm it appears. Validation status: NOT_TESTED.

### Final review of the fictional program

By November 2026, Meridian had closed 19 of 21 merged backlog items. Two remained open. One was a time-limited acceptance with an expiry. One was a vendor review that needed a supplier response. The board received both numbers.

The program did not end. The next cycle began with the November internal audit plan. The lessons from closed items fed the control catalog. The two open items carried forward. That is the normal state of a compliance program. There is no finish line, only a maintained state.

### A closing caveat

The remediation plan is fictional. The target dates reflect an invented risk appetite and an invented staff capacity. A real plan must come from the organization's own deadlines, resources, and risk decisions. The transferable ideas are the separation of containment from permanent fix, the use of named owners, the verification method planned in advance, and the visible tracking of open items.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
