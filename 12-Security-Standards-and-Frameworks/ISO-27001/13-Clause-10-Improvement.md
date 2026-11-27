---
title: Clause 10 Improvement
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - clause-10
  - improvement
  - corrective-action
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Clause 10 Improvement

> [!info]+ Key idea
>
> Clause 10 requires the organization to act on failures. It distinguishes a correction from a corrective action and expects effectiveness to be checked. Improvement closes the management system loop.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. Requirements are paraphrased for learning. No standard text is quoted and no edition or amendment is asserted as verified.

---

## Requirement in original words

The organization must deal with nonconformities that arise. It must take action to control and correct them and to deal with the consequences. It must evaluate the need for action to eliminate the causes of nonconformities so that they do not recur. It must continually improve the information security management system.

This is a paraphrase. The official wording is copyrighted and is not reproduced here. A real implementation must read the official document and record the edition used.

## Purpose of the clause

Clause 9 finds problems. Clause 10 makes sure they lead to change. Without this clause, audits produce reports that nobody acts on.

The clause also sets a higher bar than simple repair. Fixing the immediate issue is necessary but not sufficient. If the same issue happens again, the system has not learned. Clause 10 asks for cause analysis and effectiveness verification.

> [!note]+ Key terms in plain language
>
> A nonconformity is a failure to meet a requirement. A correction fixes the immediate problem. A corrective action removes the cause so the problem does not recur. Continual improvement raises the effectiveness of the system over time.

## Nonconformity

A nonconformity can come from an internal audit, a management review, monitoring, an incident, a supplier issue, or an external audit. It is recorded against a criterion. Without a criterion, there is no nonconformity, only an observation.

A useful nonconformity record contains the following fields.

- An identifier and date.
- The criterion that was not met, with a reference.
- The observed fact, with evidence.
- The severity or effect.
- The owner.
- The immediate correction.
- The cause analysis.
- The corrective action.
- A target date.
- The verification result and date.

Severity is a local classification. The standard does not prescribe categories. A practical scheme uses business effect rather than effort to fix.

## Correction versus corrective action

This distinction is central and often misunderstood.

A correction addresses the symptom. If a quarterly access review was late, the correction is to complete it now. If a backup test failed, the correction is to fix the backup and run a successful test.

A corrective action addresses the cause. The access review may have been late because the owner left the company and no handover recorded the task. The corrective action updates the role assignment, adds a calendar entry with a backup owner, and includes handover checks in the leaver process.

Both are needed. Correction restores compliance. Corrective action prevents recurrence. An auditor may accept correction for a minor issue but will look for corrective action when a finding repeats.

## Cause analysis

Cause analysis asks why a failure happened, not who failed. Useful questions include the following.

- Was the requirement clear?
- Was the task assigned to a named owner?
- Was the owner competent and available?
- Was there a schedule and a reminder?
- Did the tool or procedure support the work?
- Was the risk of failure identified?
- Did management receive and act on warning signs?

Simple techniques such as repeated questioning can work. More formal methods exist, but the tool is less important than honesty. A cause analysis that ends with "human error" has not gone far enough. Human error is usually a symptom of a design issue.

> [!warning]+ Do not confuse incident response with corrective action
>
> Incident response contains and recovers from an event. Corrective action changes the system so the event is less likely or less harmful next time. Both may arise from the same incident, but they are different records. See [[26-A.16-Incident-Management]].

## Continual improvement

Continual improvement is the repeated raising of system effectiveness. It includes small changes and larger changes. Examples include simplifying a procedure, automating evidence collection, revising risk criteria, changing an audit schedule, and reallocating resources.

Improvement should be based on evidence. A change that feels good but does not reduce risk or effort is not clearly an improvement. Record the reason and the expected effect. Later, check whether the effect appeared.

Improvement also applies to the system itself. If the Statement of Applicability is hard to maintain, improve the template. If monitoring produces numbers nobody uses, change the measures.

## Technical interpretation

Improvement work benefits from structured tracking.

- Give each finding, correction, and action a stable identifier.
- Link the action to the original criterion and evidence.
- Store the cause statement and the expected effect.
- Track the owner and due date.
- Keep a verification record with a date and verifier.
- Detect repeated findings by criterion across cycles.

Automation can flag repeats. A simple check can count findings by criterion and highlight those appearing in more than one audit. That signal is more useful than a single overall score.

## Organizational interpretation

Improvement depends on trust. If people fear blame, findings will be minimized and causes will be hidden. Leaders should ask about the process first. A useful question is "what made the right action hard?" rather than "why did you not do it?"

Resources matter. Corrective actions compete with normal work. Management review should allocate time and budget to them. An action with no resources is unlikely to close.

## Workflow

A practical clause 10 workflow follows these steps.

1. Record the nonconformity with criterion and evidence.
2. Contain the immediate problem with a correction.
3. Assign an owner and a target date.
4. Analyze the cause without blame.
5. Define the corrective action and expected effect.
6. Implement the action and record what changed.
7. Verify effectiveness after a suitable period.
8. Close the finding with evidence.
9. Feed the result into the next monitoring and audit cycle.
10. Look for repeated patterns across findings.

Step 7 is the most often skipped. Verification should use the same kind of evidence that revealed the finding. If a late review was the problem, check later review dates. If an uncommunicated policy was the problem, ask staff again.

## Example: repeated access review finding

An internal audit finds that privileged access reviews were late in two consecutive quarters. The criterion is the internal procedure that requires reviews within the first two weeks of each quarter. Evidence is the ticket timestamps.

Correction: the current quarter's review is completed within three days.

Cause analysis: the original owner moved to another team. The handover checklist did not include recurring security tasks. The calendar reminder was tied to the old owner's account. No deputy was assigned.

Corrective action: the responsibility matrix is updated with a new owner and a deputy. The leaver checklist gains a step to transfer recurring tasks. The calendar reminder is moved to a shared group. The procedure is updated with a three-day escalation rule.

Verification: two later quarters are sampled. Both reviews are on time. A staff interview confirms the deputy knows the task. The finding closes with evidence.

Improvement: the leaver checklist change is applied to all roles, not only this one. The audit plan adds a recurring check of ownership transfers. This broader change reduces similar findings elsewhere.

## Evidence expected

An auditor looks for the following.

- A nonconformity register with criteria and evidence.
- Correction records.
- Cause analysis notes.
- Corrective action plans with owners and dates.
- Implementation records.
- Effectiveness verification with dates.
- Closure records.
- Evidence of system-wide improvement where relevant.

## Common audit findings

- Findings are closed without cause analysis.
- Actions are marked complete before they are implemented.
- No effectiveness check is recorded.
- The same finding repeats with a new identifier.
- Cause analysis blames an individual without addressing process.
- Findings have no owner or due date.
- Improvement actions are not linked to evidence.

## Related Annex A control themes

- A.5 Policies may need revision when a finding shows unclear rules. See [[15-A.5-Information-Security-Policies]].
- A.6 Organization may need role changes. See [[16-A.6-Information-Security-Organization]].
- A.16 Incident management supplies findings from events. See [[26-A.16-Incident-Management]].
- A.18 Compliance supplies findings from legal or contractual checks. See [[28-A.18-Compliance]].

## Practical example: repeat finding detector

The script below identifies criteria that appear in more than one finding cycle. It is a learning example.

Purpose: highlight recurring nonconformities that need corrective action rather than correction.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`csv`, `collections`, `pathlib`).

Installation: save data as `findings_history.csv` and script as `find_repeats.py`.

```csv
finding_id,criterion,cycle,status
F-001,ACC-04 review timing,Q1,closed
F-002,ACC-04 review timing,Q2,closed
F-003,Backup test evidence,Q1,closed
F-004,Backup test evidence,Q1,closed
```

```python
import csv
from collections import Counter, defaultdict
from pathlib import Path

with Path("findings_history.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

by_criterion = defaultdict(list)
for row in rows:
    by_criterion[row["criterion"]].append(row["cycle"])

for criterion, cycles in sorted(by_criterion.items()):
    unique_cycles = set(cycles)
    if len(cycles) > 1 or len(unique_cycles) > 1:
        print(f"{criterion}: {len(cycles)} findings across {len(unique_cycles)} cycle(s)")

print(f"analysed {len(rows)} findings")
```

Explanation: the script groups findings by criterion and prints those with more than one finding or findings across more than one cycle. The sample flags both criteria. A single criterion repeated in one cycle may indicate multiple instances; across cycles it suggests recurrence.

Execution: run `python find_repeats.py` from the folder containing both files.

Expected output format: one summary line per repeated criterion, then a count line.

Error handling: a missing file raises `FileNotFoundError`. A missing criterion column raises `KeyError`; validate the schema for production use.

Security considerations: findings data is sensitive. Restrict access and avoid storing unnecessary personal details.

Limitations: the script cannot judge cause or effectiveness. It only surfaces a pattern. Code validation: `NOT_TESTED` in this vault.

Testing method: remove one of the duplicate rows and confirm the criterion no longer appears.

## Advanced improvement practice

Improvement should be proportionate to the finding. A minor isolated gap may need a correction and a note. A repeated systemic gap needs cause analysis and a change to the process. Treating every finding the same wastes effort.

A useful severity question is how many people or systems could be affected by the same cause. If the answer is many, the action should be system-wide. If the answer is one, a local fix may be enough.

### Cause quality check

Purpose: find corrective actions with shallow cause statements.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `actions.json` and script as `check_actions.py`.

```json
[
  {"action": "New owner and calendar rule", "cause": "Handover did not include recurring tasks", "verification": "Two later reviews on time"},
  {"action": "Retrain staff", "cause": "Human error", "verification": ""}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("actions.json").read_text(encoding="utf-8"))
SHALLOW = {"human error", "mistake", "carelessness"}
for item in items:
    label = item.get("action", "?")
    cause = (item.get("cause") or "").strip().lower()
    if cause in SHALLOW:
        print(f"{label}: cause too shallow")
    if not (item.get("verification") or "").strip():
        print(f"{label}: no verification plan")
print(f"checked {len(items)} actions")
```

Explanation: the script flags a small set of shallow cause phrases and missing verification plans. The phrase list is a local aid. Expected output is one line per issue and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: action records reveal gaps; restrict them. Limitations: the script cannot judge cause quality fully. Code validation: `NOT_TESTED`. Testing method: replace the shallow cause with a process cause and confirm the line disappears.

## Verification methods

Verification should use the same kind of evidence that revealed the finding. If a late review was the problem, check later review dates. If an uncommunicated policy was the problem, ask staff again. If a failed restore was the problem, run another restore.

A statement from the owner that the action is complete is not verification. It is a claim. Keep both the claim and the independent check.

## Where to go next

Read [[12-Clause-9-Performance-Evaluation]] for how findings arise. Read [[36-Internal-Audit-and-Management-Review]] for the combined practice. Read [[26-A.16-Incident-Management]] for event-driven improvement.

## Summary

Clause 10 requires action on nonconformities. A correction fixes the immediate issue. A corrective action removes the cause. Effectiveness must be verified before closure. Continual improvement uses evidence to raise system effectiveness. Repeated findings signal that corrections alone are not enough. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
