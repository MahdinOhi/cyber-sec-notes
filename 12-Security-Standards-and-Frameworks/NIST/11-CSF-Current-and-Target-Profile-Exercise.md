---
title: CSF Current and Target Profile Exercise
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - cybersecurity-framework
  - profiles
  - gap-analysis
  - exercise
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.nist.gov/cyberframework/profiles
---

# CSF Current and Target Profile Exercise

> [!info]+ Key idea
>
> This exercise builds a Current Profile and a Target Profile for a fictional organization, compares them, and produces a prioritized action plan. The framework does not define a rating scale, so the exercise defines one explicitly.

## Purpose of the exercise

A profile exercise turns framework language into a decision. It forces a team to state what it does, what it wants to do, and why the difference matters. This note uses a fictional organization called Northwind Labs. All data is synthetic. No real system is examined.

Northwind Labs runs a customer portal for laboratory scheduling. It has thirty employees. It uses a cloud provider for hosting, an external identity service, and a managed database. Leadership has asked for a cybersecurity improvement plan.

The exercise follows a sequence. Define scope. Define a rating scale. Gather evidence. Build the Current Profile. Assess risk. Build the Target Profile. Compare the two. Prioritize gaps. Assign owners. Plan reassessment.

> [!note]+ Synthetic data only
>
> Every identifier, rating, and evidence record in this exercise is invented. Do not treat the numbers as benchmarks. The purpose is to practise the method.

## Step 1: define scope

The scope statement is short.

> This profile covers the customer portal service at Northwind Labs, including the application, its managed database, the identity integration, and the support process. It covers the period from 1 October 2026 to 31 December 2026.

The statement names the service, the components, the process, and the period. It also implies exclusions. Internal finance systems are out of scope. The corporate laptop fleet is out of scope except for staff who support the portal.

Write exclusions explicitly. A reviewer should see that finance was excluded deliberately. Add a note with the reason and the person who approved it.

## Step 2: define a rating scale

The framework does not prescribe ratings. Northwind adopts a four-level scale.

| Level | Label | Definition |
|---|---|---|
| 0 | Absent | No practice found and no evidence |
| 1 | Initial | Ad hoc activity exists in part of the scope |
| 2 | Defined | A documented process covers most of the scope with some evidence |
| 3 | Managed | Consistent operation across the scope with complete evidence |

Each level needs examples. For an access review, level one means that some managers review access when they remember. Level two means a policy requires quarterly review and most teams comply. Level three means every team performs the review on schedule and stores signed records.

Write the scale into the profile document. A rating is meaningless without the definition behind it.

## Step 3: gather evidence

Evidence comes from several places.

- Policy and procedure documents.
- Configuration exports and cloud console settings.
- Access review records.
- Training completion records.
- Alert and case records.
- Restore test results.
- Incident and exercise reports.
- Interviews with owners.

Evidence should be recorded in a register. A register entry includes an identifier, a title, a date, an owner, a scope, and a location. The profile refers to the identifier rather than repeating the evidence.

Interviews are useful but weak on their own. A statement that a process exists should be confirmed by a record. If no record exists, the rating should reflect that.

## Step 4: build the Current Profile

Northwind selects twelve subcategories across the six functions. The table shows a subset with ratings and evidence.

| Subcategory | Current | Evidence | Note |
|---|---:|---|---|
| GV.OC-01 | 2 | CTX-01 | Context statement exists but omits supplier dependencies |
| GV.RM-01 | 1 | none | Risk tolerance discussed but not written |
| GV.RR-01 | 2 | ROLES-01 | Roles named, decision rights partly unclear |
| GV.SC-01 | 1 | SUP-02 | Supplier list incomplete |
| ID.AM-01 | 2 | INV-04 | Inventory covers compute, not data stores |
| ID.RA-01 | 2 | RA-07 | Risk register exists, reviews irregular |
| PR.AA-01 | 2 | IAM-03 | MFA on admin accounts, not all staff |
| PR.AT-01 | 1 | TRN-01 | Training done once at hire |
| PR.DS-01 | 2 | CRYPT-01 | TLS enabled, certificate checks inconsistent |
| DE.CM-01 | 1 | LOG-02 | Some servers log, no central review |
| RS.MA-01 | 1 | IRP-01 | Plan exists, never exercised |
| RC.RP-01 | 0 | none | No restore test performed |

Notice that no rating is based solely on a plan. A plan without operation is level one at most.

## Step 5: assess risk

The team reviews the risk register. Three risks stand out.

- A compromised administrator account could reach production data. Likelihood medium, impact high.
- A database failure would stop the portal. Likelihood low, impact high.
- A supplier incident could interrupt sign-on. Likelihood medium, impact medium.

The risk assessment gives context to the ratings. A gap in access control affects the first risk directly. A gap in recovery affects the second.

## Step 6: build the Target Profile

Northwind sets targets for a two-quarter planning period.

| Subcategory | Target | Reason |
|---|---:|---|
| GV.OC-01 | 3 | Required for risk decisions |
| GV.RM-01 | 3 | Written tolerance needed for approvals |
| GV.RR-01 | 3 | Decision rights must be clear |
| GV.SC-01 | 2 | Supplier list can be completed first |
| ID.AM-01 | 3 | Full inventory needed for controls |
| ID.RA-01 | 3 | Regular reviews required by policy |
| PR.AA-01 | 3 | MFA for all staff reduces account risk |
| PR.AT-01 | 2 | Annual refresher is realistic this period |
| PR.DS-01 | 3 | Certificate validation must be consistent |
| DE.CM-01 | 2 | Central review is a two-quarter goal |
| RS.MA-01 | 2 | One exercise is achievable |
| RC.RP-01 | 2 | One restore test is achievable |

Each target has a reason. The team avoids choosing level three everywhere. Some outcomes need time.

## Step 7: compare profiles

The comparison produces a gap list. A gap exists when the target exceeds the current rating.

```mermaid
flowchart TD
  A["Scope and rating scale"] --> B["Gather evidence"]
  B["Gather evidence"] --> C["Current Profile"]
  A["Scope and rating scale"] --> D["Risk assessment"]
  D["Risk assessment"] --> E["Target Profile"]
  C["Current Profile"] --> F["Compare and list gaps"]
  E["Target Profile"] --> F["Compare and list gaps"]
  F["Compare and list gaps"] --> G["Score with risk weight and effort"]
  G["Score with risk weight and effort"] --> H["Action plan with owners and dates"]
  H["Action plan with owners and dates"] --> I["Implement and collect evidence"]
  I["Implement and collect evidence"] --> C["Current Profile"]
```

The diagram shows the full loop. The Current Profile is updated after implementation. That makes the exercise repeatable.

## Practical work: generating the gap report in Python

The script below uses the exercise data to produce a ranked gap report.

### Purpose

The script combines current ratings, target ratings, risk weight, and effort. It produces a priority score and an action list.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `northwind_profile.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("northwind_profile.json")

SAMPLE = [
    {"id": "GV.RM-01", "current": 1, "target": 3, "risk": 5, "effort": 2, "owner": "CISO"},
    {"id": "GV.SC-01", "current": 1, "target": 2, "risk": 4, "effort": 1, "owner": "Procurement lead"},
    {"id": "ID.AM-01", "current": 2, "target": 3, "risk": 4, "effort": 3, "owner": "Platform lead"},
    {"id": "PR.AA-01", "current": 2, "target": 3, "risk": 5, "effort": 3, "owner": "IAM lead"},
    {"id": "DE.CM-01", "current": 1, "target": 2, "risk": 4, "effort": 4, "owner": "SOC lead"},
    {"id": "RC.RP-01", "current": 0, "target": 2, "risk": 5, "effort": 4, "owner": "Ops lead"}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def build_report(records):
    report = []
    for item in records:
        delta = item["target"] - item["current"]
        if delta <= 0:
            continue
        score = round((delta * item["risk"]) / item["effort"], 2)
        report.append({
            "id": item["id"],
            "gap": delta,
            "score": score,
            "owner": item["owner"]
        })
    report.sort(key=lambda row: row["score"], reverse=True)
    return report

if __name__ == "__main__":
    rows = build_report(load(DATA))
    print("Priority,id,gap,score,owner")
    for position, row in enumerate(rows, start=1):
        print(f"{position},{row['id']},{row['gap']},{row['score']},{row['owner']}")
```

### Explanation of the code

The script computes a positive gap. It multiplies the gap by the risk weight and divides by effort. A high score means important and relatively easy. The effort value is a local estimate in staff-days. The score is a decision aid, not a truth.

### Execution

Run `python gap_report.py`. Replace the sample with a JSON file for a lab exercise.

### Expected output format

Illustrative output, not tested here:

```text
Priority,id,gap,score,owner
1,GV.RM-01,2,5.0,CISO
2,GV.SC-01,1,4.0,Procurement lead
3,PR.AA-01,1,1.67,IAM lead
```

### Error handling and security considerations

The script assumes numeric fields. Add validation for real use. Profile data describes weaknesses. Store it in a controlled repository.

### Limitations and testing method

Dividing by effort favours easy work. It can hide an urgent but difficult gap. Add a mandatory flag for legal obligations. To test the script, add a record with no gap and confirm it is absent. Code validation status: NOT_TESTED in this environment.

## Step 8: prioritize and assign owners

The report ranks governance first. That result makes sense. A written risk strategy unlocks decisions across the program. The supplier list is quick and cheap. It also goes early.

The team adds a manual override. The restore test has a low score because it is difficult. Leadership marks it mandatory because the portal supports a contractual service level. This override is recorded with a reason.

Each action gets an owner, a due date, and an evidence requirement. An action is not complete until the evidence exists.

## Step 9: reassess

Northwind schedules a refresh after two quarters. It will repeat the evidence step, update the Current Profile, and compare again. If a target was not met, the team records why. The reason may be capacity, a change in priority, or an unexpected incident.

## Evidence register design

The evidence register is the backbone of the exercise. A profile rating without a register entry is an assertion. Design the register before collecting evidence.

A useful register has the following fields.

- Evidence identifier, such as INV-04.
- Title and short description.
- Type, such as policy, configuration export, record, or interview note.
- Date of creation or observation.
- Owner and approver.
- Scope, naming the systems or teams covered.
- Location where the reviewer can find it.
- Retention period and access class.
- Link to one or more profile subcategories.

Keep descriptions short. A reviewer should not need to open a large file to understand what the evidence shows. If a single record supports several subcategories, list all of them.

Classify evidence quality. A configuration export from a production system is stronger than a screenshot of a test environment. A signed review record is stronger than a verbal statement. Record a quality note such as direct observation, documented record, or interview only.

Handle gaps honestly. If a subcategory has no evidence, write "no evidence found" rather than leaving the field blank. A blank field can mean either missing evidence or a forgotten row.

Protect the register. It describes weaknesses and locations. Limit access to people who need it. Do not store passwords, tokens, or personal data in evidence descriptions.

## Calibration and consistency

Two people rating the same subcategory can disagree. Calibration reduces the disagreement.

Start by reading the scale together. Discuss each level and write one example from Northwind for each. A level two rating for access control means a policy exists and most teams comply. A level three means all teams comply and records exist.

Rate a small set together. Choose three subcategories from different functions. Ask each person to rate independently, then compare. Discuss the reasons for differences. Update the scale definitions if the disagreement comes from ambiguity.

Apply the same rule across functions. A team that is strict in Govern and generous in Recover produces a misleading profile. Consistency matters more than severity.

Record who performed the assessment. A reviewer may want to ask a question later. Names or role titles in the record make that possible.

## Writing the action plan

A gap report is not an action plan. An action plan adds decisions.

Each action should include the following.

- A short title that describes the change.
- The subcategory identifier it addresses.
- A description of the work in plain language.
- An owner with authority to complete it.
- A due date.
- The evidence that will prove completion.
- Dependencies on other actions.
- A status field.

Write the description so that a new person can start the work. "Improve monitoring" is too vague. "Enable central collection of authentication logs for all portal servers and review alerts daily" is clear.

Dependencies shape the order. A risk strategy should be written before targets are approved. An inventory should exist before a control is assigned to every asset. Record dependencies explicitly so that owners know when to start.

Set a realistic number of concurrent actions. A small team cannot deliver twelve major changes in one quarter. Sequence the work.

Define completion. An action is complete when the evidence exists and a reviewer accepts it. A document that was drafted but never approved is not complete.

## Reporting to leadership

Leaders need a short report. A full profile table is too detailed. A useful report contains five parts.

- A one-paragraph summary of scope and purpose.
- The current overall picture, stated in plain language.
- The top five gaps with reasons.
- The actions taking this quarter with owners and dates.
- Decisions required from leadership.

State uncertainty. If evidence is weak for a subcategory, say so. A leader who believes a rating is certain will make a different decision from one who knows it is uncertain.

Avoid reducing the profile to a single score. A single number hides the distribution. A program can have excellent governance and no recovery test. The average will not show that.

Use trends across cycles. A second profile exercise is far more informative than the first. Show which gaps closed and which opened.

## Advanced: multiple scopes

An organization may need several profiles. A profile for a customer service is different from a profile for an internal laboratory. Each has its own scope, evidence, and targets.

Keep a common rating scale across profiles. Otherwise comparisons are meaningless.

Record relationships between profiles. A shared identity service may appear in both. A control implemented for one service may support the other. Note these overlaps to avoid duplicated work.

Aggregate carefully. A combined profile should be built from evidence, not by averaging ratings. A gap in one service may be critical even if another service is strong.

## Worked evidence entries

Three sample entries show the level of detail needed.

Entry CTX-01 is the organizational context statement. It was approved by leadership on 12 October 2026. It covers the customer portal. It names customers and the regulator as stakeholders. It omits supplier dependencies, which is why GV.OC-01 receives level two rather than level three.

Entry IAM-03 is an export from the identity service showing multi-factor authentication settings. It shows that all administrator accounts require a second factor. It also shows that standard staff accounts do not. The export is dated 11 November 2026 and stored in the evidence register. PR.AA-01 receives level two.

Entry LOG-02 is a configuration excerpt from four portal servers. Two servers forward logs to a central store. Two do not. No daily review record exists. DE.CM-01 receives level one. The evidence note says that no review record was found.

These entries show a pattern. The rating follows the evidence. Where coverage is partial, the rating is partial. Where no record exists, the rating is low.

## Risk-based target setting

Targets should be derived from risk. Northwind uses a simple rule. A subcategory that supports a high risk receives a higher target. A subcategory with low risk can wait.

Apply the rule carefully. A high target is not always feasible. The team checks capacity before approving it. When capacity is limited, it records the decision and keeps the target lower for this period.

Obligations override risk scoring. A contract that requires a restore test makes RC.RP-01 mandatory even when its priority score is low. The override is written in the profile with a date and an approver.

Targets also need a sunset rule. If a target is not met within two planning periods, the team reviews it. The target may be unrealistic. The underlying assumption may be wrong. Keeping an unreachable target damages credibility.

## Common evidence failures

Several evidence patterns weaken a profile.

A policy with no implementation record shows intent only. Rate it low.

A screenshot with no date cannot be placed in a time period. Add a date and an owner.

A log export from a test system does not prove production operation. Mark the environment.

An interview statement with no supporting record is a claim. Use it to find evidence, not as evidence itself.

A record that covers one team in a multi-team scope supports partial coverage only. Rate accordingly.

An evidence file stored on a personal device may be lost. Move it to the controlled register.

## Final perspective

This exercise demonstrates a method, not a set of answers. The numbers are invented. The discipline is real. State scope, define a scale, collect evidence, set targets with reasons, compare, prioritize, assign owners, and reassess. A team that follows these steps can use the framework to make decisions rather than to produce a document.

## Facilitation tips

A profile exercise is a group activity. A facilitator keeps it moving.

Invite people who own evidence, not only people who like frameworks. A system owner, an identity administrator, an incident lead, and an operations engineer will each see a different part of the picture.

Time-box the rating discussion. A team can spend an hour on one subcategory. Set a limit and record unresolved questions. Return to them in a second pass.

Separate facts from debate. Write observed evidence first. Discuss interpretation second. This prevents a confident opinion from replacing a missing record.

Keep a parking list for issues that are important but out of scope. Review the list at the next cycle. Some items may become new scope.

End each session with decisions. Confirm ratings, owners, and next steps before people leave.

## Reassessment checklist

At the next cycle, work through a short checklist.

- Confirm that the scope is still correct.
- Confirm that the rating scale has not changed.
- Collect fresh evidence for each subcategory.
- Compare new ratings with the previous cycle.
- Record gaps that closed and gaps that opened.
- Check whether target dates were met.
- Reapprove the Target Profile or revise it with reasons.
- Publish a short report.

A reassessment that changes nothing may indicate that the first exercise was inaccurate. That is a finding, not a failure.

## Common mistakes and misconceptions

- Choosing ratings before finding evidence.
- Using a scale that nobody can explain.
- Setting every target at the maximum level.
- Treating the priority score as an objective fact.
- Marking an action complete when the document exists but the control does not operate.
- Skipping the reassessment.

## Links to later notes

Profile concepts are explained in [[10-CSF-Profiles-and-Tiers]]. Function detail is in [[04-CSF-Govern-Function]] and the other function notes. A system-level gap process appears in [[12-NIST-RMF-Overview]].

## Applying the method elsewhere

The same method works for any scope. Replace the portal with a factory network, a payment service, or a research environment. Keep the steps. Change the evidence sources and the risk context.

Students can practise with a small personal lab. Pick one service, define a scope, write a scale, and collect three pieces of evidence. Build a Current Profile with four subcategories. Write a Target Profile with reasons. Produce one gap and one action. The exercise takes an hour and teaches more than reading a description.

## Closing perspective

The value of an exercise is the method, not the invented numbers. A team that learns to state scope, define a scale, find evidence, set reasoned targets, and revisit decisions can apply the approach to any service. A single profile exercise is a starting point. Repeated exercises create a trend, and a trend is what shows whether risk is actually falling.

## Self-check questions

1. Why must the rating scale be written down?
2. Why is a plan alone not enough for a high rating?
3. How does risk weight change a gap list?
4. Why did Northwind override the ranking for the restore test?
5. What happens during reassessment?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Quick Start Guides](https://www.nist.gov/cyberframework/quick-start-guides) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-27.
