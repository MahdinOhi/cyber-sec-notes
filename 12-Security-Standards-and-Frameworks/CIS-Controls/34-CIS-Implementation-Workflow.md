---
title: CIS Implementation Workflow
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - implementation
  - workflow
  - evidence
  - continuous-improvement
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.cisecurity.org/controls/resources
---

# CIS Implementation Workflow

This note presents a complete workflow for implementing CIS Controls v8.1. It combines version selection, scoping, assessment, implementation, evidence, and continuous improvement into a repeatable cycle.

> [!info]+ Key idea
>
> Implementing CIS Controls is a cycle, not a project. Select a group, scope safeguards, assess current state, implement, collect evidence, verify, and repeat as the environment changes.

## Why a workflow is needed

A list of controls does not tell a team what to do on Monday morning. Without a workflow, teams jump between tools and lose track of scope. A workflow makes progress visible and prevents steps from being skipped.

The workflow in this note is derived from CIS guidance and common practice. It is not an official CIS procedure. Adapt it to the organization.

## The eight stages

1. Establish context and version.
2. Select an Implementation Group.
3. Define scope by asset class.
4. Assess current state.
5. Prioritize and plan.
6. Implement safeguards.
7. Collect evidence and verify.
8. Monitor, review, and repeat.

```mermaid
flowchart TD
  A["Establish context and version"] --> B["Select Implementation Group"]
  B --> C["Define scope by asset class"]
  C --> D["Assess current state"]
  D --> E["Prioritize and plan"]
  E --> F["Implement safeguards"]
  F --> G["Collect evidence and verify"]
  G --> H["Monitor review and repeat"]
  H --> D
  H --> C
```

The diagram shows two loops. The main loop returns from review to assessment. The second loop returns to scope when the environment changes.

## Stage 1: establish context and version

Record the official version, which is v8.1 on 2026-11-27. Record the business context, the data sensitivity, and legal obligations. State why the program exists.

A short context document prevents later arguments about scope. It also helps new team members understand decisions.

## Stage 2: select an Implementation Group

Choose a starting group. IG1 contains 56 safeguards for essential cyber hygiene. Add safeguards from higher groups where risk requires it. Record the rationale. See [[07-Implementation-Groups]].

## Stage 3: define scope

For each safeguard, name the asset classes in scope. Use the classes from [[06-Safeguards-and-Asset-Types]]. State exclusions explicitly.

A scope statement might say that a log safeguard covers servers, network devices, and cloud control plane logs, but not mobile devices. Another safeguard may cover mobile devices. Scope should be specific enough to test.

## Stage 4: assess current state

Collect evidence and assign a status. Use the four-state model from [[08-CIS-Controls-Assessment]]. Record gaps with detail.

An assessment should not be a single number. A percentage hides which safeguards are missing. Keep the gap list.

## Stage 5: prioritize and plan

Rank gaps by risk and effort. Useful criteria include the following.

- Does the gap sit on a common attack path?
- Does the safeguard enable other safeguards?
- How many assets are affected?
- How much effort is required?
- Are there legal or contractual deadlines?

Inventory gaps usually rank high because they block other work.

## Stage 6: implement safeguards

Assign each selected safeguard an owner, a due date, and a work item. Implement in small batches. Test changes in a lab where possible.

A safeguard may need several work items. An inventory safeguard, for example, may need discovery tooling, a register, and an owner assignment.

## Stage 7: collect evidence and verify

Store evidence with a timestamp, scope, and owner. Verify the result independently. Keep status and verification separate.

Good evidence includes configuration exports, test reports, and dated review records. A policy document alone shows intent only.

## Stage 8: monitor, review, and repeat

Set a review schedule. Fast-changing areas may need monthly review. Stable areas may need quarterly review. Trigger an immediate review after a major change or incident.

```mermaid
flowchart TD
  A["Quarterly review"] --> B["New assets or services?"]
  B -->|"yes"| C["Update scope"]
  B -->|"no"| D["Refresh evidence"]
  C --> D
  D --> E["Reassess safeguards"]
  E --> F["Update gap list"]
  F --> G["Plan next cycle"]
```

The diagram shows a review cycle. New assets trigger a scope update before evidence is refreshed.

## Practical register model

The following Python example models a workflow record. It lists items due for review.

```python
#!/usr/bin/env python3
"""List synthetic CIS safeguards due for review."""
from typing import Dict, List

TODAY = "2026-11-27"

RECORDS: List[Dict[str, str]] = [
    {"theme": "asset inventory", "status": "verified", "review_due": "2026-12-15"},
    {"theme": "log review", "status": "implemented", "review_due": "2026-11-20"},
    {"theme": "backup test", "status": "partial", "review_due": "2027-01-10"},
]

def due(records, today):
    return [r for r in records if r["review_due"] <= today]

if __name__ == "__main__":
    for record in due(RECORDS, TODAY):
        print(f"DUE {record['theme']} ({record['status']})")
```

Purpose. The script finds records whose review date has passed. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. ISO-style date strings sort lexicographically, so a string comparison works. Execution. Save as `due_reviews.py` and run `python3 due_reviews.py`. Expected output. `DUE log review (implemented)`. Error handling. The example assumes valid dates. Security considerations. Synthetic data only. Limitations. Real programs need timezone-aware date handling. Validation. Change a review date to today and confirm it appears. Code status: NOT_TESTED.

## Metrics

A workflow should produce useful metrics.

- Safeguards by status.
- Age of open gaps.
- Percentage of evidence refreshed on schedule.
- Number of expired exceptions.
- Mean time to close a gap.

Use metrics to find bottlenecks. A rising number of stale evidence items means the review cycle is failing.

## Common mistakes

- Treating implementation as a one-time project.
- Skipping scope definition.
- Reporting status without evidence.
- Ignoring review dates.
- Adding safeguards without a plan.

## Limitations

The workflow is a general model. Regulated environments may need formal approval gates. Small teams can combine stages. The value lies in doing the steps, not in naming them.

## Related notes

Read [[01-CIS-Controls-Introduction]], [[07-Implementation-Groups]], [[08-CIS-Controls-Assessment]], [[33-Configuration-Drift-and-Exceptions]], and [[34-CIS-Implementation-Workflow]]. For labs see `CIS-Controls/Labs/Asset-Inventory-Lab.md` and `CIS-Controls/Labs/Configuration-Drift-Lab.md`.

## Running the workflow over time

### Governance cadence

A program needs a calendar. A practical one follows.

- Weekly: review new findings and urgent gaps.
- Monthly: refresh evidence for fast-changing safeguards.
- Quarterly: review scope, exceptions, and metrics.
- Semiannually: reassess Implementation Group selection.
- Annually: review the whole program and plan improvements.

The calendar should be assigned to roles, not to individuals who may leave. A role-based assignment survives staff changes.

### Register design

A register should hold the following fields per safeguard.

1. Control number and safeguard theme.
2. Selected group or added-by-risk flag.
3. Scope and asset classes.
4. Status and verification status.
5. Owner and reviewer.
6. Evidence link and date.
7. Exception reference.
8. Next review date.

A register with these fields supports both internal management and external evidence requests.

### Common workflow failures

Workflows fail when stages are skipped. Skipping scope produces false coverage. Skipping assessment produces a plan based on assumptions. Skipping verification produces unproven claims. Skipping review produces stale results.

A lightweight audit of the workflow asks for one artifact per stage. If a stage has no artifact, it probably did not happen.

### Coordination with other frameworks

An organization may run several programs. The Controls workflow can serve as the operational layer. Evidence collected here can feed NIST, ISO, or SOC 2 reporting through mapping. Store one artifact and link it to many requirements.

Be careful with dates. A framework report may need evidence from a specific period. A control register may hold older evidence. Check the reporting window before reusing an artifact.

### Scaling the workflow

A small team can run the workflow in a spreadsheet and a folder. A large organization needs a dedicated system. The principles stay the same. What changes is the volume of evidence and the number of owners.

Automation should enter at collection and comparison. Judgment stays with people. A fully automated program can report state but cannot decide whether the state is acceptable.

## References

- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls resources](https://www.cisecurity.org/controls/resources) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Assessment Specification](https://cas.docs.cisecurity.org/en/latest/) — Center for Internet Security. Accessed 2026-11-27.
- [Implementation Group 1](https://www.cisecurity.org/controls/implementation-groups/ig1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
