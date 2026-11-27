---
title: NIST CSF Gap Assessment
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - csf
  - gap-assessment
  - profile
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
---

# NIST CSF Gap Assessment

> [!info]+ Key idea
>
> A CSF gap assessment compares an organization's current cybersecurity outcomes with its target outcomes. The difference between the two profiles becomes a prioritized action plan with owners, effort, and due dates.

## Introduction

A framework tells an organization what outcomes are possible. It does not tell the organization which outcomes it already achieves. A gap assessment answers that question.

In the Cybersecurity Framework 2.0, described in [[03-NIST-CSF-2.0-Overview]], an organization expresses its desired outcomes in a Target Profile. It describes its present state in a Current Profile. The gap assessment is the structured comparison of the two.

The output is not a score that can be compared across organizations. It is a list of specific differences with decisions attached. Some differences are urgent. Some can wait. Some are not worth closing.

This note explains a practical gap assessment method using synthetic data for a fictional organization, Northwind Labs. A hands-on exercise is available in [[CSF-Gap-Analysis-Lab]]. Profile construction is covered in [[10-CSF-Profiles-and-Tiers]] and the labs [[CSF-Current-Profile-Lab]] and [[CSF-Target-Profile-Lab]].

> [!note]+ Profiles are not certifications
>
> A Current Profile is a self-assessment unless an independent party validates it. A Target Profile is a plan, not a promise. Both should be dated and owned.

## Terms and definitions

A Current Profile describes the outcomes an organization achieves now. It is based on evidence, not aspiration.

A Target Profile describes the outcomes the organization wants to achieve. It reflects risk appetite, legal obligations, business needs, and available resources.

A gap is any difference between the current state and the target state. A gap may be positive, meaning the organization exceeds the target. It may be negative, meaning the organization falls short.

A gap register is the artifact that records each gap, its priority, its owner, and its treatment.

Treatment is the decision about a gap. Common treatments are remediate, accept, transfer, or defer.

## The assessment process

The process has six steps. Each step produces an artifact that the next step uses.

```mermaid
flowchart TD
  A["Define scope and scope statement"] --> B["Build the Current Profile"]
  B --> C["Build the Target Profile"]
  C --> D["Compare outcomes"]
  D --> E["Rate and prioritize gaps"]
  E --> F["Assign treatment and owner"]
  F --> G["Track action plan"]
```

The diagram shows that scope comes first. A gap assessment without a defined scope tends to expand endlessly because the CSF covers a broad set of outcomes.

### Step 1. Define the scope

Scope defines which part of the organization is assessed. It might be a single system, a business unit, or the whole enterprise. It names the people interviewed, the evidence sources used, and the time period.

Scope also records exclusions. An exclusion should have a reason. An excluded system may be assessed in a separate exercise.

### Step 2. Build the Current Profile

The Current Profile records what exists today. Evidence is essential. Interview statements alone are weak. Useful evidence includes policies, diagrams, configuration records, monitoring reports, and incident records.

Each outcome should be rated on a defined scale. The scale is an organizational choice. CSF itself does not mandate a numeric scoring method for profiles.

### Step 3. Build the Target Profile

The Target Profile records what the organization wants. It should be approved by someone with authority to allocate resources. A target created by a security team alone may not reflect business reality.

Targets should consider legal and contractual obligations, risk appetite, and the cost of implementation.

### Step 4. Compare outcomes

Comparison identifies differences. An outcome rated higher than target is over-delivery. An outcome rated lower than target is a gap.

Comparison should preserve context. Two outcomes with the same numeric gap may have very different risk significance.

### Step 5. Rate and prioritize gaps

Priority combines impact, urgency, effort, and dependencies. A small gap in a critical area may outrank a large gap in a low-value area.

Dependencies matter. Some outcomes cannot be achieved until foundational work is complete. An organization cannot measure control effectiveness without an asset inventory.

### Step 6. Assign treatment and owner

Every gap needs a decision. Remediate means the organization will close the gap. Accept means leadership agrees to live with it. Transfer means another party takes the risk, such as through a contract. Defer means the gap is recognized but not scheduled.

Every gap needs an owner who can make things happen. An owner without authority creates stalled actions.

## An illustrative scoring scale

The following scale is synthetic and is not an official CSF scoring method. It is included to show how a consistent scale works.

| Rating | Label | Meaning for this exercise |
|---|---|---|
| 0 | Not established | No evidence of the outcome |
| 1 | Initial | Ad hoc activity, limited coverage |
| 2 | Developing | Defined process, partial coverage |
| 3 | Managed | Consistent process, evidence available |
| 4 | Optimized | Measured and continuously improved |

A target rating is chosen for each outcome. A gap score is the target minus the current. A negative result means the current state exceeds the target.

> [!warning]+ Do not compare scores between organizations
>
> Scoring scales are locally defined. One organization's 3 may be another's 2. Use scores for internal tracking, not for external ranking.

## Worked gap register

The following table uses synthetic data for Northwind Labs. Only a few outcomes are shown for illustration.

| Outcome | Function | Current | Target | Gap | Priority | Treatment | Owner |
|---|---|---:|---:|---:|---|---|---|
| Asset inventory maintained | Identify | 1 | 3 | 2 | High | Remediate | IT manager |
| Vulnerability remediation tracked | Identify | 2 | 3 | 1 | High | Remediate | Platform lead |
| Multifactor authentication enforced | Protect | 2 | 4 | 2 | High | Remediate | IAM lead |
| Security awareness training | Protect | 3 | 3 | 0 | Medium | Maintain | HR lead |
| Log alerting coverage | Detect | 1 | 3 | 2 | High | Remediate | SOC lead |
| Incident playbooks exercised | Respond | 1 | 3 | 2 | Medium | Remediate | IR lead |
| Backup restoration tested | Recover | 2 | 3 | 1 | Medium | Remediate | Infrastructure lead |
| Third-party risk reviews | Govern | 0 | 2 | 2 | Low | Defer | Procurement lead |

The register shows why raw gap size is not enough. Third-party risk has a gap of two but is deferred. Asset inventory has the same gap and is high priority because many other outcomes depend on it.

## Python gap scoring example

The script below computes gap scores and sorts gaps by priority. It uses synthetic data.

Purpose: demonstrate repeatable calculation and prioritization of CSF gaps.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `csf_gaps.py`.

```python
# csf_gaps.py
# Illustrative CSF gap analysis. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import List

PRIORITY_RANK = {"High": 0, "Medium": 1, "Low": 2}

@dataclass
class Outcome:
    name: str
    function: str
    current: int
    target: int
    priority: str

def gap_score(item: Outcome) -> int:
    """Return target minus current rating."""
    if not 0 <= item.current <= 4 or not 0 <= item.target <= 4:
        raise ValueError("Ratings must be between 0 and 4")
    return item.target - item.current

def prioritized(items: List[Outcome]) -> List[Outcome]:
    """Return outcomes with a positive gap, highest priority first."""
    open_items = [item for item in items if gap_score(item) > 0]
    return sorted(open_items, key=lambda x: (PRIORITY_RANK[x.priority], -gap_score(x)))

if __name__ == "__main__":
    sample = [
        Outcome("Asset inventory", "Identify", 1, 3, "High"),
        Outcome("Training", "Protect", 3, 3, "Medium"),
        Outcome("Log alerting", "Detect", 1, 3, "High"),
        Outcome("Vendor reviews", "Govern", 0, 2, "Low"),
    ]
    for item in prioritized(sample):
        print(item.name, gap_score(item), item.priority)
```

Explanation:

- `PRIORITY_RANK` defines the order used for sorting. Lower numbers sort first.
- `Outcome` records a named outcome, its CSF function, ratings, and priority.
- `gap_score` validates the rating range and subtracts current from target.
- `prioritized` filters out closed or over-delivered outcomes and sorts the rest by priority and then by gap size.

Execution: `python csf_gaps.py`.

Expected output format: one line per open gap containing the outcome name, gap score, and priority. The output is illustrative and was not executed.

Error handling: invalid ratings raise `ValueError`. An unknown priority raises `KeyError` during sorting. A production version should validate all fields up front.

Security considerations: the script uses synthetic in-memory data. Real profile data may describe security weaknesses and should be access controlled.

Limitations: the script does not consider effort or dependencies. Those require human judgment.

Testing method: test an empty list, a set with no gaps, and a rating outside the defined range.

## Common mistakes

The first mistake is building the Target Profile from the Current Profile by simply adding one point everywhere. A target should reflect risk, not arithmetic.

The second mistake is treating every gap as equally urgent. Prioritization is the value of the exercise.

The third mistake is using evidence-free ratings. A Current Profile based on opinion will not survive review.

The fourth mistake is forgetting positive gaps. Over-delivery may indicate wasted effort or an opportunity to reduce cost.

The fifth mistake is producing a register with no owners. A gap without an owner is an observation, not a plan.

## Advanced considerations

### Linking to risk

A gap assessment identifies differences. A risk assessment explains why they matter. Feed high-priority gaps into [[20-SP-800-30-Risk-Assessments]] for impact and likelihood analysis.

### Control mapping

Once a gap is prioritized, map it to specific controls. The matrix in [[35-Security-Control-Matrix]] provides a structure. Avoid assuming that a single control closes a gap completely.

### Reassessment intervals

Profiles decay. Reassess after major changes and on a regular schedule, commonly annually. A continuous monitoring program provides updated evidence between formal reassessments. See [[28-SP-800-137-Continuous-Monitoring]].

### Governance

The Govern function should own the gap register. Leadership reviews progress and changes targets when risk appetite changes. A security team that owns both the target and the assessment has a conflict of interest.

## Evidence quality and profile defensibility

A profile is only as strong as the evidence behind it. The same rating can be strong or weak depending on what supports it.

Strong evidence is relevant to the outcome. An inventory export supports an asset outcome. A training attendance list supports an awareness outcome. A document about a different system does not support either.

Strong evidence is attributable. It names the system, the date, and the source. A screenshot without context is weak.

Strong evidence is current. A policy from three years ago may still be in force, but a configuration export from three years ago probably is not.

Strong evidence is corroborated. A policy plus an interview plus a configuration export is stronger than any one of them. An interview alone is the weakest form because it records a statement rather than a fact.

A defensible profile records the evidence period. If evidence was collected over two months, say so. A reader should know whether the profile describes a stable state or a transitional one.

Assessors should also record disagreements. Two stakeholders may describe the same process differently. That disagreement is information. It often reveals that a process exists on paper but not in practice.

> [!warning]+ Ratings without evidence are opinions
>
> A Current Profile built from opinions can still be useful as a starting conversation. It should not be used for an authorization decision until evidence is attached.

## Prioritization methods

Prioritization decides which gaps receive resources first. Several methods work.

The simplest method uses priority labels assigned by stakeholders. High, medium, and low are common. The labels must come from a risk discussion, not from the size of the gap.

A second method considers impact and urgency separately. Impact asks what harm the gap causes. Urgency asks how soon harm could occur. A gap with high impact and high urgency outranks a gap with high impact and low urgency.

A third method considers effort. A small gap that can be closed quickly may be done first to build momentum. This is useful but should not override serious risk.

Dependencies should modify all three methods. A gap that blocks several other gaps should move earlier. A gap that cannot start until another is complete should move later.

Leadership should approve the method before ratings are applied. Changing the method after seeing the results invites bias.

The gap register should show the priority reason in one short sentence. A reader should be able to see why a low-scored gap was treated as high priority.

## Governance and approval

A gap assessment has two governance questions. Who owns the Current Profile, and who approves the Target Profile?

The Current Profile should be owned by an assessor or a team that is independent of the outcomes being rated. A system owner who rates their own controls may be optimistic.

The Target Profile should be approved by leadership. A target commits resources and sets expectations. A security team that approves its own target may set goals that the business cannot meet.

The gap register should be reviewed by both groups. The assessor confirms that the current ratings are accurate. Leadership confirms that the priorities and treatments are acceptable.

Accepted gaps need explicit approval. A gap marked accepted without an approver is simply ignored. Acceptance should name the person, the date, and the rationale.

Review cadence should be defined. Reassess after major changes and at least annually. A gap register that is never reviewed becomes a historical document.

## Questions reviewers ask about a gap assessment

A reviewer examining a gap assessment will ask the following questions.

Which evidence supports the Current Profile? The answer should reference specific artefacts.

Who approved the Target Profile? The answer should name a leader with authority.

Why is this gap high priority? The answer should give a reason, not a number.

Which gaps were accepted, and by whom? The answer should name the approver.

What changed since the last assessment? The answer should reference profile versions.

How does the action plan relate to the risk register? The answer should show a link to risk analysis.

A gap assessment that answers these questions is a management tool. One that only produces a colored chart is decoration.

## Checklist before publishing a gap register

Confirm that the Current Profile has an evidence period. Confirm that every rating has a rationale. Confirm that the Target Profile has an approver. Confirm that every gap has a treatment, an owner, and a review date. Confirm that accepted gaps name the person who accepted them.

Confirm that priority was assigned before the action plan was written. Confirm that dependencies are recorded. Confirm that the highest-impact gaps appear in the first phase. Confirm that the plan links to the risk register.

## Summary

A CSF gap assessment compares a Current Profile with a Target Profile and converts the differences into a prioritized action plan. The method requires a defined scope, evidence-based ratings, an approved target, explicit prioritization, and assigned owners. Scores are local tools, not external benchmarks.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 publication](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) — NIST. Accessed 2026-11-27.
- [NIST CSF Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
