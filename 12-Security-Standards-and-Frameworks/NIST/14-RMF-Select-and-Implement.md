---
title: RMF Select and Implement
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - rmf
  - select
  - implement
  - tailoring
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/37/r2/final
  - https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final
---

# RMF Select and Implement

> [!info]+ Key idea
>
> Select chooses a tailored set of controls from SP 800-53 using a baseline as the starting point. Implement turns that set into working safeguards and records the evidence. Both steps must leave a clear audit trail.

## What Select does

Select begins with the impact levels from Categorize. The team chooses a baseline from SP 800-53B. It then tailors the baseline for the system. Tailoring removes controls that do not apply, fills in organization-defined values, adds controls for specific risks, and records compensating controls.

The result is a control set that fits the system. It is documented in the system security plan. The same set becomes the scope of the later assessment. Where personal data is involved, a privacy plan records privacy decisions.

> [!important]+ A baseline is a starting point
>
> Copying a low, moderate, or high baseline without tailoring produces a plan that is both too broad and too narrow. Some controls will not apply. Some risks will be unaddressed.

## Baselines

SP 800-53B defines three security baselines. Each corresponds to an impact level from FIPS 199.

- The low baseline contains controls for low-impact systems.
- The moderate baseline contains controls for moderate-impact systems.
- The high baseline contains controls for high-impact systems.

SP 800-53B also defines a privacy baseline. It applies to systems that process personal data regardless of impact level.

The baselines are subsets of the SP 800-53 catalog. They are not complete lists. A high-impact system does not receive every control in the catalog.

## Scoping and tailoring

Tailoring has several activities.

Scoping decides which controls apply to the system boundary. A control about physical access may not apply to a fully managed cloud service. A control about media handling may not apply if no removable media is used. Record the reason for each exclusion.

Parameter selection fills in values that the catalog leaves to the organization. A control may say that records are retained for an organization-defined period. The system plan must state the period.

Compensating controls address a situation where the baseline control cannot be used as written. A compensating control must provide equivalent protection. It needs a rationale and approval.

Overlays provide a tailored control set for a community of interest, a technology, or an environment. NIST publishes guidance on overlays and hosts a repository. An overlay can reduce repeated tailoring work.

Adding controls is also part of tailoring. A risk assessment may identify a need that the baseline does not cover. The team adds a control from the catalog or writes a system-specific control.

## Implementation

Implementation turns the plan into reality. It is the longest step for most teams because it involves real configuration, testing, and coordination.

- Assign each control to an owner.
- Configure the system to meet the control.
- Record how the control is implemented.
- Collect evidence that it operates.
- Record gaps in the plan of action and milestones.
- Manage changes through configuration management.

The system security plan is the central record. It states the boundary, the impact level, the selected controls, the implementation status, and the owner for each control. It should be updated when the system changes.

The plan of action and milestones, shortened to POA&M, lists weaknesses. Each entry needs a description, a risk rating, an owner, a planned completion date, and a status. An entry that never closes needs review.

## Diagram

The diagram below shows the selection and implementation flow.

```mermaid
flowchart TD
  IMPACT["Impact levels from Categorize"] --> BASE["Choose SP 800-53B baseline"]
  BASE["Choose SP 800-53B baseline"] --> SCOPE["Scope to system boundary"]
  SCOPE["Scope to system boundary"] --> PARAM["Set organization-defined parameters"]
  PARAM["Set organization-defined parameters"] --> ADD["Add controls from risk assessment"]
  ADD["Add controls from risk assessment"] --> COMP["Record compensating controls"]
  COMP["Record compensating controls"] --> SSP["System security plan"]
  SSP["System security plan"] --> OWN["Assign owners"]
  OWN["Assign owners"] --> DEP["Implement controls"]
  DEP["Implement controls"] --> EVID["Collect evidence"]
  DEP["Implement controls"] --> POAM["Record gaps in POA&M"]
  EVID["Collect evidence"] --> ASSESS["Assess step"]
  POAM["Record gaps in POA&M"] --> ASSESS["Assess step"]
```

The diagram shows that tailoring is a sequence of decisions. Each decision leaves a record. The final output feeds the Assess step.

## Practical work: applying tailoring in Python

The example below applies simple tailoring operations to a synthetic baseline.

### Purpose

The script applies include, exclude, and parameter operations to a control list. It produces a tailored set with a rationale log.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `baseline.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("baseline.json")

BASELINE = [
    {"id": "AC-2", "title": "Account Management"},
    {"id": "AC-17", "title": "Remote Access"},
    {"id": "MP-2", "title": "Media Access"},
    {"id": "PE-3", "title": "Physical Access Control"}
]

OPERATIONS = [
    {"action": "exclude", "id": "MP-2", "reason": "no removable media in boundary"},
    {"action": "exclude", "id": "PE-3", "reason": "provider inherits physical control"},
    {"action": "add", "id": "AC-2(1)", "reason": "automated account management required"}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return BASELINE

def tailor(controls, operations):
    items = {item["id"]: dict(item) for item in controls}
    log = []
    for op in operations:
        if op["action"] == "exclude" and op["id"] in items:
            del items[op["id"]]
            log.append(f"excluded {op['id']}: {op['reason']}")
        elif op["action"] == "add" and op["id"] not in items:
            items[op["id"]] = {"id": op["id"], "title": "added control"}
            log.append(f"added {op['id']}: {op['reason']}")
    return list(items.values()), log

if __name__ == "__main__":
    final, log = tailor(load(DATA), OPERATIONS)
    print("Tailored controls:")
    for item in sorted(final, key=lambda row: row["id"]):
        print(f"- {item['id']}: {item['title']}")
    print("Rationale log:")
    for entry in log:
        print(f"- {entry}")
```

### Explanation of the code

The script stores controls in a dictionary by identifier. Exclude operations remove items. Add operations insert a synthetic item. Each operation writes a rationale line. Real tailoring needs more detail, but the principle is the same.

### Execution

Run `python tailor_baseline.py`. Replace the sample with `baseline.json` for a lab exercise.

### Expected output format

Illustrative output, not tested here:

```text
Tailored controls:
- AC-2: Account Management
- AC-2(1): added control
- AC-17: Remote Access
Rationale log:
- excluded MP-2: no removable media in boundary
- excluded PE-3: provider inherits physical control
- added AC-2(1): automated account management required
```

### Error handling and security considerations

The script ignores duplicate identifiers on add. Real work should validate identifiers against the official catalog. Do not invent control identifiers in production records.

### Limitations and testing method

The example does not check whether an exclusion is justified. It only records the stated reason. To test it, add an exclude operation with an unknown identifier and confirm that nothing changes. Code validation status: NOT_TESTED in this environment.

## Baselines in depth

A baseline solves a practical problem. The SP 800-53 catalog is large. A team cannot apply every control to every system. The baselines provide a reasonable starting set based on impact.

The low baseline suits systems where loss of confidentiality, integrity, or availability would have limited impact. It still contains a meaningful set of controls. A low-impact system is not an unsecured system.

The moderate baseline adds controls for environments where harm would be serious. Many business systems fall here.

The high baseline adds further controls for systems where harm would be severe. It includes more assurance-oriented controls. Assurance means evidence that provides confidence, not just a statement that a function exists.

The privacy baseline applies to systems that process personal data. It sits alongside the security baseline. A system can need both.

Baselines change when NIST updates the catalog. A team that reused a baseline from an older revision without review may be missing new controls. Record the catalog revision and release in the system plan.

Working assumptions accompany the baselines. These describe conditions assumed during baseline development. If a system violates an assumption, the team should adjust the selection. A cloud service may violate an assumption about physical control. A small organization may violate an assumption about dedicated staff.

## Tailoring decisions in depth

Tailoring is a decision process. Each decision should be traceable.

Scoping asks whether a control applies to the boundary. A control about media protection does not apply when the system has no removable media. A control about physical access may be inherited from a cloud provider. A control about client-side devices may be out of scope if the boundary ends at the server.

Parameter selection fills in blanks. The catalog uses assignment statements for values that only the organization can set. Examples include the frequency of review, the list of approved tools, and the retention period. Leaving a parameter unset means the control is incomplete.

Compensation addresses a control that cannot be applied as written. A legacy system may not support a required automatic lock. A compensating control might use a manual procedure plus monitoring. It must provide equivalent protection. It needs approval from an authority and a clear expiry or review date.

Addition raises the bar. A risk assessment can reveal a need that the baseline misses. A system that handles a unique data type may need extra protection. Add a control from the catalog where possible. Write a system-specific control only when nothing in the catalog fits.

Tailoring also needs review. A second person should check that exclusions are justified. A common review question is whether the same exclusion appears in every system plan. If so, the baseline may be wrong for the environment, or the team may be copying plans.

## Overlays and communities

An overlay is a set of tailored controls for a specific context. It can be built for a technology, a sector, an environment, or a community of interest.

The value of an overlay is reuse. Many systems in the same domain face similar conditions. A industrial control overlay can address safety and availability. A cloud overlay can address shared responsibility. A health overlay can address sensitive data.

NIST provides guidance on developing overlays. The Security Control Overlay Repository hosts community contributions. An organization can use an existing overlay as a starting point. It must still review the overlay for its own boundary.

An overlay is not a new standard. It does not add mandatory controls by itself. It becomes part of the system plan through the tailoring decision.

## Implementation management

Implementation is where plans meet systems. Good implementation management has several practices.

Assign owners by name or role. A control without an owner is unlikely to be implemented.

Record implementation status consistently. Useful values include implemented, partially implemented, planned, inherited, and not applicable. Each value needs a definition.

Collect evidence as work happens. A configuration export, a ticket, a training record, or a test result becomes evidence. Store it with a date and a scope.

Manage change. A new requirement or a system change can alter the control set. Update the plan and reassess the impact.

Track gaps in the POA&M. A gap is not a failure if it is known and managed. It becomes a failure when it is hidden or never reviewed.

Coordinate with common control providers. If a system inherits a control, it still depends on the provider's evidence. Establish a regular update.

## Worked example

A fictional scheduling system is categorized high for integrity. The team selects the high baseline. It reviews each control.

Physical access controls are inherited from the cloud provider. The plan records inheritance and links to the provider's evidence. Removable media controls are scoped out because the service runs in a managed environment with no local media. The rationale is written.

A parameter for account review is set to ninety days. The catalog leaves the period to the organization. The value comes from policy.

A risk assessment finds that the system allows bulk export of customer records. The baseline does not address this specific risk. The team adds a control from the catalog that limits data export and monitors large transfers.

The plan records all decisions. Implementation assigns owners. Two gaps go into the POA&M: the export monitoring rule is not yet deployed, and a restore test is pending. Both have dates and owners.

## System security plan structure

The system security plan is the primary record of Select and Implement. A useful plan contains the following sections.

- System identification and purpose.
- Boundary statement and diagram.
- Impact levels and categorization rationale.
- Information types and data flows.
- Selected controls with implementation status.
- Parameter values and tailoring rationale.
- Common control inheritance.
- Control owners.
- POA&M summary.
- Evidence references.
- Review and approval records.

Write status entries in plain language. A row that says "implemented" without detail is weak. A row that says "MFA enforced for all administrators through the enterprise identity service, evidence IAM-03" is useful.

The plan is a living document. Update it when a control changes, when a parameter changes, or when the boundary changes. Keep previous versions with dates.

## Privacy plan

A system privacy plan records decisions about personal data. It complements the system security plan.

The plan should name the data categories, the purpose of processing, the legal basis, the retention rule, the recipients, and the privacy controls selected. It should describe how individuals exercise rights where applicable.

Privacy controls from the integrated catalog may appear in both plans. Keep the entries consistent. A control that is marked implemented in one plan and not applicable in the other is a review flag.

The privacy lead should approve the plan. The authorizing official should see it as part of the authorization package.

## Evidence lifecycle

Evidence for this step follows a lifecycle.

Create evidence during implementation. A configuration export taken at deployment is more reliable than one reconstructed later.

Label each item with a date, a scope, and an owner. An undated screenshot is almost useless to an assessor.

Store evidence in a controlled register. Limit access because the register describes system weaknesses and internal structure.

Review evidence freshness. A configuration export from last year may not describe today's system. Set a refresh interval by control type.

Retire old evidence by moving it to an archive. Keep the index clear so that a reviewer sees the current set first.

## Operational rhythm

A mature program reviews selection and implementation regularly.

- Review the control set after a catalog update.
- Review tailoring after a major system change.
- Review the POA&M monthly.
- Review evidence freshness quarterly.
- Review the plan before each assessment.

Measures include the percentage of controls with current evidence, the number of open POA&M items by age, and the number of exclusions without a rationale. Each measure should have an owner.

## Final perspective

Select and Implement convert risk decisions into safeguards. A student should remember that the baseline is only a starting point. Tailoring decisions need reasons. Implementation needs evidence. The system security plan ties both together.

## Parameter management

Many controls contain assignment statements. These are blanks that the organization must fill. A control may require records to be kept for an organization-defined time. Another may require an organization-defined list of individuals to be notified.

Parameter management has three rules. First, every parameter must have a value. A blank value means the control is incomplete. Second, every value must have a source. The source may be policy, a risk decision, or a legal requirement. Third, every value must be reviewed. A review interval of ninety days set five years ago may no longer fit.

Keep parameters in a separate table inside the system plan. A reviewer can then see them at a glance. Link each one to the control that uses it.

A common error is to copy parameter values from another system without checking. Two systems in different environments may need different values. A high-impact system may require shorter review intervals than a low-impact one.

## Control ownership

Ownership is a practical control. A control with no owner will drift.

Assign ownership at the level where work happens. A network control belongs to the network team. An access review belongs to the system owner. A training control belongs to the training team.

Distinguish ownership from responsibility for evidence. One person may implement a control. Another may collect the evidence. Both names should appear in the record.

Review ownership after reorganizations. Staff changes are a common cause of orphaned controls. An orphaned control may still operate for a while, but nobody notices when it stops.

## Common control coordination

Inherited controls create a relationship between provider and system. Manage the relationship.

The provider publishes a list of controls it operates and the scope of each. The system records which controls it inherits. The provider supplies evidence for assessment.

Changes need notice. A provider that changes a logging platform may affect every dependent system. A change notice allows system owners to update their plans.

Incidents need notice. A compromise of a common control can affect many systems. Define the notification path before an incident.

Shared responsibility should be written down. A cloud provider may secure the physical host. The customer secures the guest operating system and data. A boundary that assumes the provider does more than it does creates gaps.

## Risk-based additions

The baseline reflects generic assumptions. A system can have specific risks that the baseline misses.

Additions come from several sources. A risk assessment may identify a threat with no matching control. An incident review may reveal a missing safeguard. A contract may require a specific practice. A new technology may create a new attack surface.

Before adding a control, check the catalog. A suitable control often exists. Using a catalog control keeps mappings and assessments consistent.

Write a system-specific control only when no catalog control fits. Give it a local identifier and a clear statement. Record why the catalog did not cover the need.

## Traceability

Traceability is the ability to follow a decision from its source to its result. A mature system plan supports three traces.

The first trace runs from a requirement to a control. A contract clause about data retention should point to the control that implements it.

The second trace runs from a control to an implementation record. A control about account review should point to the procedure, the tool, and the review records.

The third trace runs from implementation to evidence. A review record should be linked from the control entry.

When all three traces exist, an assessor can verify the system without guesswork. When one is missing, the reviewer must infer a connection. Inference is where audit findings begin.

A traceability matrix can be simple. A table with requirement, control, implementation, and evidence columns is enough for a small system. Larger programs use dedicated tools.

## Common mistakes and misconceptions

- Copying a baseline without tailoring.
- Excluding controls without a written reason.
- Using a compensating control that provides less protection.
- Leaving parameters unset.
- Treating the system security plan as a one-time document.
- Allowing POA&M items to remain open without review.

## Links to later notes

Catalog structure is explained in [[17-SP-800-53-Control-Families]]. Baselines and overlays are developed in [[18-SP-800-53-Baselines-and-Tailoring]]. Assessment follows in [[15-RMF-Assess-and-Authorize]].

## Relationship to assessment

The Assess step uses the system security plan as its main input. A plan with clear status, owners, and evidence makes assessment straightforward. A vague plan forces the assessor to reconstruct the system.

Select and Implement also determine the scope of assessment. Controls marked inherited need provider evidence. Controls marked not applicable need a rationale. Controls in the POA&M need a risk decision. Each status changes what the assessor examines.

## Closing perspective

Selection and implementation turn a risk decision into a working system. A baseline saves time, but tailoring makes it correct. Each exclusion, parameter, addition, and compensating control needs a reason and an owner. Implementation then has to prove that the control operates. The system security plan holds the whole chain. A plan that is current and honest makes assessment straightforward.

## Study note on rationale

Rationale is the most valuable field in a tailored control list. An identifier says what was selected. A rationale says why. A reviewer can challenge a decision only when the reason is visible. Write reasons that can be tested against the boundary. A scope-out based on no removable media can be checked against the inventory. A scope-out based on not applicable cannot. Parameter values also need reasons. A ninety-day review interval may come from policy or from risk tolerance. State which. Compensating controls need the strongest rationale because they replace a baseline expectation. Describe the threat addressed, the alternative safeguard, and the residual risk. Record who approved it. A plan with complete rationale takes longer to write and much less time to assess.

## Self-check questions

1. Which publication provides the baselines?
2. What is scoping?
3. What is a compensating control?
4. What does a POA&M record?
5. Why must tailoring leave a rationale?

## References

- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-27.
