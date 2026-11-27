---
title: CSF Profiles and Tiers
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - cybersecurity-framework
  - profiles
  - tiers
  - gap-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.nist.gov/cyberframework/profiles
---

# CSF Profiles and Tiers

> [!info]+ Key idea
>
> A profile describes which framework outcomes an organization currently achieves and which it wants to achieve. A Tier describes how the organization uses the framework. Profiles drive gap analysis; Tiers describe approach, not security strength.

## What a profile is

A Cybersecurity Framework Profile is a selection of Functions, Categories, and Subcategories tailored to an organization's needs. The framework describes two main types for an organization. A Current Profile describes the state today. A Target Profile describes the desired state. NIST also supports Community Profiles, which are shared profiles developed for a sector, technology, or use case.

A profile is not a copy of the whole framework. An organization selects the subcategories that matter for its scope. It records a rating or status for each. It adds notes, evidence references, and reasons. The result is a compact description that leaders and engineers can both read.

The value of a profile comes from comparison. A Current Profile alone describes a snapshot. A Target Profile alone expresses ambition. Comparing the two reveals gaps. Those gaps become a prioritized plan. This is why profile work is practical rather than academic.

> [!important]+ Profile scope
>
> State the scope at the top of every profile. A profile for one service is easier to defend than a profile for an entire enterprise. Scope determines which subcategories are in and out.

## Current Profile

A Current Profile answers what the organization does today. Building one requires evidence, not memory. For each selected subcategory, the team asks what control exists, whether it operates, and what proof supports the answer.

A practical scale helps consistency. The Cybersecurity Framework does not prescribe a numeric rating. A team must define its own. A common four-level example is shown below.

| Level | Meaning | Evidence expectation |
|---|---|---|
| 0 | Not achieved | No evidence found |
| 1 | Partially achieved | Some ad hoc activity, limited coverage |
| 2 | Largely achieved | Defined process, most of scope covered, some evidence |
| 3 | Fully achieved | Consistent operation across scope, complete evidence |

Other teams use five levels or words such as absent, partial, and effective. Any scale works if it is written down and applied consistently.

A Current Profile should also record exclusions. If a subcategory is out of scope, write why. A reader who sees an empty row cannot tell whether the team forgot it or deliberately excluded it.

Evidence should be linked, not pasted. A short note such as "access review Q3 2026, record AR-14" is enough. The evidence register holds the detail.

## Target Profile

A Target Profile answers what the organization wants to achieve. It is a decision, not a wish list. Each selected subcategory needs a reason. Reasons include legal obligation, risk reduction, customer requirement, and business priority.

Targets should be realistic for a planning period. A target that assumes unlimited budget will never be met. A target that is too low will not reduce risk. Discuss trade-offs with the people who own the risk.

A Target Profile should include the same subcategories as the Current Profile where comparison matters. If the target uses a different set, the gap analysis becomes confusing. Keep the sets aligned and mark additions clearly.

Target ratings should have a date and an approver. A target set in 2024 may be obsolete in 2026. Review it on a schedule.

## Community Profiles

A Community Profile is developed by a group with shared interests. A sector can publish a profile that reflects common risks. A technology community can publish a profile for a specific environment. NIST's National Cybersecurity Center of Excellence hosts examples.

A Community Profile is a reference, not a requirement. An organization can use it to start its own profile. It should still adapt the profile to its scope and risk tolerance. Copying a sector profile without analysis is a common mistake.

## Tiers

Tiers describe how an organization applies the framework. Version 2.0 keeps four tiers.

| Tier | Name | Plain-language description |
|---|---|---|
| 1 | Partial | Cybersecurity risk management is ad hoc and reactive |
| 2 | Risk Informed | Risk management is approved but not consistently applied across the organization |
| 3 | Repeatable | Practices are defined, documented, and repeated |
| 4 | Adaptive | The organization learns and adapts practices continuously |

Tier 1 organizations respond to events as they arise. They may have strong individuals, but practices depend on those individuals. Tier 2 organizations have approved risk practices, but different teams apply them differently. Tier 3 organizations have documented processes that are followed consistently. Tier 4 organizations use feedback and lessons to adapt quickly.

A Tier is not a grade for security. An organization at Tier 3 can still have a serious gap. An organization at Tier 2 can have excellent controls in one area. The Tier describes the management system, not the outcome.

> [!warning]+ Do not market a Tier as a security score
>
> Say "we use framework practices in a repeatable way". Do not say "we are Tier 3 secure". The second claim is not supported by the framework.

## Profiles versus Tiers

Students often confuse these two concepts. The distinction is simple.

- A profile answers which outcomes are in scope and what state they are in.
- A Tier answers how the organization manages risk as a system.

A profile can change every quarter. A Tier usually changes over a longer period. A profile is specific to a scope. A Tier is often stated for the organization or a large part of it.

Both use the framework. Neither is a certificate. A useful analogy is a map and a driving style. The profile says where you are and where you want to go. The Tier says how you plan and repeat the journey.

## Framework diagram

The diagram below shows profile comparison and the separate Tier concept.

```mermaid
flowchart TD
  SCOPE["Define scope and context"] --> CUR["Build Current Profile with evidence"]
  SCOPE["Define scope and context"] --> TGT["Build Target Profile with rationale"]
  CUR["Build Current Profile with evidence"] --> CMP["Compare profiles"]
  TGT["Build Target Profile with rationale"] --> CMP["Compare profiles"]
  CMP["Compare profiles"] --> GAP["List gaps with priority"]
  GAP["List gaps with priority"] --> PLAN["Action plan with owners"]
  PLAN["Action plan with owners"] --> IMP["Implement changes"]
  IMP["Implement changes"] --> CUR["Build Current Profile with evidence"]
  TIER["Assess framework usage"] --> T1["Tier 1 Partial"]
  TIER["Assess framework usage"] --> T2["Tier 2 Risk Informed"]
  TIER["Assess framework usage"] --> T3["Tier 3 Repeatable"]
  TIER["Assess framework usage"] --> T4["Tier 4 Adaptive"]
  T4["Tier 4 Adaptive"] --> IMP["Implement changes"]
```

The upper path is the profile cycle. Scope produces a Current Profile and a Target Profile. Comparison produces gaps and an action plan. Implementation changes the current state, which is measured again. The lower path is the Tier view. It describes the management approach that supports the cycle.

## Practical work: gap analysis in Python

The example below compares synthetic current and target ratings and produces a prioritized gap list.

### Purpose

The script calculates gaps and combines them with a risk weight. It shows how a profile comparison can support decisions.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `profile_data.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("profile_data.json")

SAMPLE = [
    {"id": "GV.RM-01", "current": 1, "target": 3, "risk_weight": 5, "owner": "Risk lead"},
    {"id": "ID.AM-01", "current": 3, "target": 3, "risk_weight": 4, "owner": "Platform lead"},
    {"id": "PR.AA-01", "current": 2, "target": 3, "risk_weight": 5, "owner": "IAM lead"},
    {"id": "DE.CM-01", "current": 1, "target": 2, "risk_weight": 3, "owner": "SOC lead"},
    {"id": "RC.RP-01", "current": 0, "target": 3, "risk_weight": 4, "owner": "Ops lead"}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def gaps(records):
    result = []
    for rec in records:
        delta = max(0, rec["target"] - rec["current"])
        if delta:
            result.append({
                "id": rec["id"],
                "delta": delta,
                "priority": delta * rec["risk_weight"],
                "owner": rec["owner"]
            })
    result.sort(key=lambda item: item["priority"], reverse=True)
    return result

if __name__ == "__main__":
    rows = gaps(load(DATA))
    print("id, gap size, priority score, owner")
    for row in rows:
        print(f"{row['id']}, {row['delta']}, {row['priority']}, {row['owner']}")
```

### Explanation of the code

The `gaps` function computes a positive difference between target and current. It multiplies the difference by a local risk weight. Sorting descending puts the most important gaps first. The risk weight comes from the risk assessment, not from the script.

### Execution

Run `python profile_gap.py`. Replace the sample list with `profile_data.json` for lab work.

### Expected output format

Illustrative output, not tested here:

```text
id, gap size, priority score, owner
RC.RP-01, 3, 12, Ops lead
GV.RM-01, 2, 10, Risk lead
PR.AA-01, 1, 5, IAM lead
```

### Error handling and security considerations

The script assumes numeric fields. Add validation for real use. Keep profile data in a controlled repository. It describes organizational weaknesses and should not be shared widely.

### Limitations and testing method

A numeric priority is a decision aid. It does not capture dependencies or legal deadlines. A small gap with a regulatory deadline may be more urgent than a large gap without one. To test the script, add a record with no gap and confirm it is absent from the output. Code validation status: NOT_TESTED in this environment.

## Building a Current Profile in detail

A Current Profile is an evidence-based description. Building it takes several passes.

The first pass defines scope. Write one sentence naming the organization unit, the services, and the time period. A good scope is specific enough that a reader can tell whether a given asset belongs. A poor scope such as "our security program" leaves every decision open to debate.

The second pass selects subcategories. Start with all subcategories in the functions relevant to the scope. Remove only those that are clearly out of scope, and record why. Many teams keep more subcategories than they need. That is acceptable. A larger profile with honest ratings is better than a short profile that hides gaps.

The third pass assigns ratings. For each subcategory, ask three questions. Is there a practice in place? Does it cover the whole scope? Is there evidence that it operates? Record the answer with a short explanation. If evidence is missing, rate the practice lower rather than assuming it works.

The fourth pass reviews consistency. Two assessors can look at the same evidence and reach different ratings. A calibration session solves this. Read a few subcategories together and agree on what each level means. Write examples of each level so future reviewers can follow the same standard.

The fifth pass approves the profile. An owner and an approver should sign off. Approval does not mean that every rating is flattering. It means that the organization accepts the description as accurate.

Current Profiles decay. Systems change, staff change, and controls drift. Set a refresh schedule. A common choice is a full refresh once a year and an update after a major incident or reorganization.

## Setting a Target Profile in detail

A Target Profile is a decision about the future. It should be ambitious enough to matter and realistic enough to achieve.

Begin with obligations. Some outcomes are required by law, contract, or policy. These are not optional. Mark them as mandatory in the profile note.

Continue with risk. Use the risk assessment from Identify to find outcomes that reduce the most important risks. A risk with high impact and weak controls deserves attention.

Consider dependencies. Some outcomes depend on others. A recovery target is meaningless without asset records and backups. A detection target depends on logging. Record these dependencies so the action plan has a sensible order.

Consider capacity. A small team cannot implement fifty changes in one quarter. Choose a realistic number. A smaller target that is achieved builds credibility.

Record rationale for every target. The reason may be an obligation, a risk, a customer requirement, or a business goal. Without the reason, a future reviewer cannot tell whether the target still matters.

Set a review date. Business priorities change. A target that no longer fits should be changed deliberately, not ignored.

## Tier assessment in detail

A Tier assessment examines the management system. It asks how risk decisions are made and repeated.

Evidence for Tier 1 includes ad hoc decisions, undocumented practices, and strong dependence on individuals. Incident handling works when a particular person is present.

Evidence for Tier 2 includes approved risk policies and some consistent processes. Different departments may apply them differently. Management is aware of risk but does not have a complete view.

Evidence for Tier 3 includes documented processes that are followed across the organization. Staff receive training. Metrics are collected. Changes are controlled.

Evidence for Tier 4 includes continuous feedback. Lessons from incidents and exercises change the processes quickly. The organization monitors its own performance and adapts.

Assess the Tier for a defined scope. An organization can be at Tier 3 in one department and Tier 2 in another. State the scope in the assessment.

Use the Tier to plan improvement, not to compare organizations. The framework does not intend Tiers as a ranking for public relations. A move from Tier 1 to Tier 2 is meaningful when it comes with real process changes.

## Evidence and documentation

Profiles need a documentation system. A spreadsheet is fine for a small exercise. A dedicated tool is better for a large program. Whichever you choose, keep the same fields.

A useful profile record includes the subcategory identifier, a short statement, the current rating, the target rating, the evidence reference, the rationale, the owner, and the review date. Add a field for exclusions when a subcategory is deliberately out of scope.

Evidence references should point to a location that a reviewer can reach. A record identifier is better than a vague description. Keep the evidence register under access control because it describes organizational weaknesses.

Version the profile. A profile dated 2026-11-27 is different from one dated 2027-05-01. Keep both. Trends are only visible with history.

## Operational rhythm

A profile program needs regular activity.

- Quarterly: update current ratings for areas that changed.
- Quarterly: review the action plan and close completed items.
- Annually: rebuild the full Current Profile.
- Annually: review and approve the Target Profile.
- After a major incident: update affected ratings and add lessons.
- After a reorganization: check scope and ownership.

Measures should include the number of gaps closed, the age of open gaps, and the fraction of ratings with evidence. A measure that shows all gaps closed may indicate an unrealistic target rather than excellent security.

## Final perspective

Profiles turn framework language into decisions. A student should remember that the Current Profile is a claim about reality and the Target Profile is a claim about intent. Both need evidence and approval. The gap between them is the work.

## Prioritization methods

A gap list becomes useful when it is ranked. Several methods help.

A simple method uses three factors. Impact asks what happens if the gap remains. Effort asks how hard the change is. Obligation asks whether an external rule requires action. A team can score each factor from one to five and combine them.

A more formal method uses risk reduction. Estimate the current risk and the expected risk after the change. The difference is the benefit. Divide by effort to get a value ratio. This method requires a mature risk assessment.

A third method uses sequencing. Some gaps must be closed before others. Asset inventory comes before access review. Logging comes before detection tuning. A dependency-aware plan may start with a lower-scored gap because it unlocks several others.

All methods need a decision record. Write why a gap was ranked where it was. A ranking that cannot be explained will be questioned later.

Avoid two traps. The first trap is choosing only easy gaps. It produces visible progress without risk reduction. The second trap is choosing only the largest gaps. It produces a plan that never finishes. Combine quick wins with long-term work.

## Common profile defects

Several defects appear in real profiles.

An incomplete scope leaves critical services out. A reader assumes the profile covers the enterprise when it covers one application.

An unsupported rating gives a high level without evidence. This often happens when a control exists in policy but not in operation.

An inconsistent rating applies a level differently across subcategories. One team treats a documented process as level three. Another requires evidence of a full year of operation.

An unfinalized target changes every month. Progress cannot be measured against a moving target.

An unowned gap appears in the list but has no person responsible. It stays open indefinitely.

An unexplained exclusion removes an inconvenient subcategory without rationale. This weakens the whole profile.

A stale profile describes a system that no longer exists. This is common after cloud migrations.

Each defect has a simple remedy. State scope. Link evidence. Calibrate ratings. Freeze targets. Assign owners. Explain exclusions. Refresh on a schedule.

## Linking profiles to controls

A profile describes outcomes. Implementation requires controls. NIST publishes informative references that connect subcategories to documents such as SP 800-53. A team can use these relationships to find controls that support a target.

The process has several steps. Select a target subcategory. Find the related controls. Check each control against the current system. Tailor the control for the environment. Assign an owner. Record evidence when it operates.

Do not assume that one control covers one subcategory. A control can support several outcomes. Several controls may be needed for one outcome. The relationship is a graph, not a table of equals.

The catalog from SP 800-53 is large. Baselines from SP 800-53B reduce the selection work. Tailoring adapts the baseline. Those topics are developed in [[18-SP-800-53-Baselines-and-Tailoring]].

## Worked gap analysis

A fictional company reviews two subcategories. For risk strategy, the Current Profile is level one because risk tolerance was never written. The Target Profile is level three. The gap is two levels. The risk weight is high because governance affects all other decisions. The action is to approve a written risk strategy with a tolerance statement.

For recovery plan execution, the Current Profile is zero and the target is three. No restore test has ever occurred. The action is to schedule a test for the critical service. Even though the gap is larger, the risk weight is slightly lower than governance. The plan assigns both actions in the same quarter.

This example shows why a gap list needs more than a size. The team records a rationale for priority. It names an owner. It sets a date. A gap without these fields is not an action plan. The team also records how each current rating was measured. A reviewer can then trace the decision from evidence to target to action. That trace is the main value of profile work.

## Common mistakes and misconceptions

- Copying the entire framework into a profile.
- Using ratings without a written scale.
- Building a Current Profile from opinion.
- Setting a Target Profile with no rationale.
- Treating a Tier as a security grade.
- Ignoring exclusions.
- Using a sector Community Profile without adaptation.

## Links to later notes

A full exercise appears in [[11-CSF-Current-and-Target-Profile-Exercise]]. Function detail is in [[04-CSF-Govern-Function]] through [[09-CSF-Recover-Function]]. System-level process is in [[12-NIST-RMF-Overview]].

## Evidence that supports profile work

An assessor or reviewer expects to see a scope statement, a rating scale, a Current Profile, a Target Profile, evidence links, a gap list, and an action plan with owners. The strongest evidence set also includes approval records and version history.

A profile without evidence links is a collection of opinions. A gap list without owners is a wish list. An action plan without dates is not a plan. These are simple checks that a student can apply to any profile document.

## Closing perspective

Profiles and Tiers serve different needs. A profile is a decision about outcomes and evidence. A Tier is a description of how the organization manages risk. Both are useful when they stay honest. A profile that hides gaps and a Tier that is used as a marketing score distort the framework. Keep scope explicit, keep ratings evidence based, and keep the gap list short enough to act on.

## Self-check questions

1. What is the difference between a Current and a Target Profile?
2. Why must a rating scale be written down?
3. What is a Community Profile?
4. Name the four Tiers.
5. Why is a Tier not a security score?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Quick Start Guides](https://www.nist.gov/cyberframework/quick-start-guides) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Tool](https://csrc.nist.gov/Projects/cybersecurity-framework/Filters) — NIST. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
