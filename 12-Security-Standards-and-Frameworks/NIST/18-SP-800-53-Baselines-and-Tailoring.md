---
title: SP 800-53 Baselines and Tailoring
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp800-53
  - baselines
  - tailoring
  - overlays
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# SP 800-53 Baselines and Tailoring

> [!info]+ Key idea
>
> SP 800-53B defines low, moderate, and high security baselines plus a privacy baseline. Tailoring adapts a baseline to one system through scoping, parameter selection, added controls, and compensating controls. The rationale is as important as the final list.

## Why baselines exist

The SP 800-53 catalog contains many controls. A team cannot apply all of them to every system. Baselines provide a reasonable starting set based on impact level.

NIST SP 800-53B is titled Control Baselines for Information Systems and Organizations. It was published in September 2020 with an update in December 2020. NIST issued Release 5.2.0 in August 2025. That release made no changes to the baselines but aligned the version number with related publications.

The publication defines three security baselines. It also defines a privacy baseline. It provides tailoring guidance and working assumptions. These explain how to adapt the baselines without losing their intent. It also explains how to develop overlays.

> [!important]+ Baseline is not a final answer
>
> A baseline reflects generic assumptions. Every system needs tailoring. A copied baseline without rationale is a weak control selection.

## The three security baselines

Baselines map to the impact levels in FIPS 199.

The low baseline suits systems where potential harm is limited. It is still a meaningful set of controls.

The moderate baseline adds controls for systems where harm would be serious. Many business systems use it.

The high baseline adds further controls and assurance for systems where harm would be severe.

The impact level comes from Categorize. The three values for confidentiality, integrity, and availability should all be recorded. The highest generally selects the starting baseline.

## The privacy baseline

The privacy baseline applies to systems that process personal data. It is applied regardless of the security impact level. A system with low security impact can still have significant privacy obligations.

The privacy baseline comes from the integrated control catalog in Revision 5. Earlier revisions listed privacy controls separately in an appendix. NIST published a mapping to help organizations transition.

A system can need both a security baseline and the privacy baseline. The system security plan and the privacy plan should agree on selection.

## Working assumptions

Baselines were developed under certain assumptions. Examples include assumptions about organizational structure, available personnel, and the presence of common controls.

A team should check these assumptions. A small organization may not have dedicated staff for some functions. A cloud service may change the physical control boundary. If an assumption does not hold, the team adjusts selection and records why.

Working assumptions prevent blind copying. They explain why a baseline looks the way it does.

## Tailoring activities

Tailoring has four main activities.

Scoping decides which controls apply to the system boundary. A control can be removed when it clearly does not apply. The reason must be written.

Parameter selection fills in organization-defined values. A control may require an organization-defined review interval. The system plan must state the value.

Adding controls addresses risks the baseline misses. A risk assessment can reveal a need outside the generic set.

Compensating controls address a baseline control that cannot be applied as written. The alternative must provide equivalent protection. It needs approval and a rationale.

## Overlays

An overlay is a tailored control set for a community of interest, a technology, or an environment. NIST provides guidance on developing overlays and hosts a repository.

Overlays reduce repeated work. A sector can define an overlay that reflects shared risks. A technology community can define one for a specific platform.

An overlay is not mandatory by itself. It becomes part of a system plan through a tailoring decision. The team must still review it for the system.

## Diagram

The diagram below shows how a baseline becomes a tailored control set.

```mermaid
flowchart TD
  IMPACT["FIPS 199 impact levels"] --> BASE["Choose baseline from SP 800-53B"]
  PRIV["Personal data in scope"] --> PB["Apply privacy baseline"]
  BASE["Choose baseline from SP 800-53B"] --> SCOPE["Scoping decisions"]
  PB["Apply privacy baseline"] --> SCOPE["Scoping decisions"]
  SCOPE["Scoping decisions"] --> PARAM["Parameter selection"]
  PARAM["Parameter selection"] --> ADD["Add controls from risk assessment"]
  ADD["Add controls from risk assessment"] --> COMP["Compensating controls"]
  COMP["Compensating controls"] --> ASSUME["Check working assumptions"]
  ASSUME["Check working assumptions"] --> PLAN["System security plan"]
  PLAN["System security plan"] --> ASSESS["Assessment"]
```

The diagram shows that tailoring is a sequence. Each step changes the control set and leaves a record.

## Practical work: a tailoring record in Python

The example below applies tailoring operations and produces a rationale log.

### Purpose

The script demonstrates how to track tailoring decisions in a structured way.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `tailor_input.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("tailor_input.json")

SAMPLE = {
    "baseline": ["AC-2", "AC-3", "AU-6", "MP-2", "PE-3"],
    "actions": [
        {"type": "scope_out", "control": "MP-2", "reason": "no removable media"},
        {"type": "inherit", "control": "PE-3", "reason": "cloud provider operates physical control", "provider": "CSP-1"},
        {"type": "add", "control": "SI-4", "reason": "risk assessment requires monitoring"},
        {"type": "compensate", "control": "AC-3", "reason": "legacy application uses manual approval", "owner": "App lead"}
    ],
    "parameters": {"AC-2": "review every 90 days"}
}

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def apply(data):
    selected = set(data["baseline"])
    log = []
    inherited = {}
    for action in data["actions"]:
        control = action["control"]
        kind = action["type"]
        if kind == "scope_out":
            selected.discard(control)
            log.append(f"scope out {control}: {action['reason']}")
        elif kind == "inherit":
            selected.discard(control)
            inherited[control] = action.get("provider", "unknown")
            log.append(f"inherit {control} from {inherited[control]}: {action['reason']}")
        elif kind == "add":
            selected.add(control)
            log.append(f"add {control}: {action['reason']}")
        elif kind == "compensate":
            log.append(f"compensate {control} by {action.get('owner','unknown')}: {action['reason']}")
        else:
            log.append(f"unknown action for {control}")
    return sorted(selected), inherited, log

if __name__ == "__main__":
    controls, inherited, log = apply(load(DATA))
    print("Selected controls:", ", ".join(controls))
    print("Inherited controls:", json.dumps(inherited, sort_keys=True))
    print("Rationale log:")
    for item in log:
        print(f"- {item}")
```

### Explanation of the code

The script applies four tailoring actions. Scope-out removes a control. Inherit records a provider. Add inserts a control. Compensate records a decision but keeps the base control in the set. Every action produces a rationale line.

### Execution

Run `python tailoring_record.py`. Replace the sample with `tailor_input.json` for lab work.

### Expected output format

Illustrative output, not tested here:

```text
Selected controls: AC-2, AC-3, AU-6, SI-4
Inherited controls: {"PE-3": "CSP-1"}
Rationale log:
- scope out MP-2: no removable media
- inherit PE-3 from CSP-1: cloud provider operates physical control
- add SI-4: risk assessment requires monitoring
- compensate AC-3 by App lead: legacy application uses manual approval
```

### Error handling and security considerations

An unknown action is logged rather than crashing the script. Real use should validate control identifiers against the official catalog. Do not invent identifiers in production records.

### Limitations and testing method

The script does not judge whether a reason is adequate. It only records it. To test it, add a scope-out action with an unknown control and confirm no error. Code validation status: NOT_TESTED in this environment.

## Baseline selection in depth

Selecting a baseline starts with the categorization record. The record should state impact levels for confidentiality, integrity, and availability. The highest level generally determines the security baseline.

A reader should not assume that the highest level is the only useful information. A system with high integrity and low confidentiality needs different emphasis from one with high confidentiality and low integrity. Both may select the high baseline. Tailoring should reflect the difference.

The privacy decision is separate. Ask whether the system processes personal data. If it does, the privacy baseline applies. Record the data categories in the privacy plan.

Baselines are subsets of the catalog. A high-impact system does not receive every control. A low-impact system still receives meaningful controls. The baseline is a floor, not a ceiling.

Record the catalog version with the baseline. Release 5.2.0 changed some controls and enhancements but not the baselines. A team must still know which release it uses.

## Scoping decisions in depth

Scoping asks a simple question. Does this control apply to this system boundary?

A control can be excluded when the condition it addresses does not exist. A media control may not apply to a fully managed service with no removable media. A physical control may be inherited from a provider.

A control can be limited to part of the system. A control about workstations may apply only to administrative workstations. Record that limitation.

A control can be outside the boundary but relevant as a dependency. An enterprise logging service used by the system is a common control. The system inherits it rather than implementing it separately.

Every scoping decision needs a reason. A reviewer should be able to test the reason against the boundary statement. A reason such as "not applicable" is not enough. Write what makes it not applicable.

Review scoping with the system owner. The owner understands the environment. A security team working alone may exclude a control that the owner relies on.

## Parameters in depth

Parameters turn general controls into specific rules. They are one of the most common sources of audit findings when left unset.

Time intervals are common parameters. A review interval, a retention period, or a rotation period must be stated. Choose a value that fits risk tolerance. Record the source.

Named roles are another common type. A control may require an organization-defined individual or role to approve an action. Use a role name rather than a person's name so the rule survives staff changes.

Lists are a third type. A control may require an approved list of tools or events. Maintain the list as a controlled document and link it from the plan.

Parameter values should be reviewed on a schedule. A ninety-day review interval may have been right when the system was designed. It may be wrong after the system begins processing more sensitive data.

## Compensating controls

A compensating control is used when a baseline control cannot be applied as written. It is not an exemption. It must provide equivalent protection.

Start by stating why the baseline control cannot be used. A legacy application may not support automatic account lockout. A managed service may not allow physical inspection.

Describe the alternative in detail. A manual lockout procedure with daily review may reduce risk. State who performs it and how often.

Assess equivalence. Does the alternative address the same threat? Does it cover the same scope? Does it produce evidence? A weaker alternative increases residual risk and needs formal acceptance.

Set a review date. A compensating control is often temporary. An expiry or review date prevents it from becoming permanent by default.

Record approval. The authorizing official or a designated authority should accept the compensating control and the residual risk.

## Overlay development

An overlay tailors the baseline for a specific context. NIST provides guidance on developing overlays.

Start with a statement of purpose. Name the community, technology, or environment. State which systems should use it.

Select the base baseline. An overlay usually starts with a standard baseline and applies modifications.

Apply tailoring. Remove controls that do not apply. Add controls for context-specific risks. Set parameters to values that fit the community.

Document rationale. Every modification should have a reason. A reviewer outside the community needs to understand it.

Review the overlay with the community. A overlay built by one team may not reflect the needs of others. Consensus improves adoption.

Maintain the overlay. A catalog update can change controls. A technology change can change risks. Set a review cycle.

## Common mistakes expanded

A frequent error is treating a compensating control as permission to skip a requirement. Without equivalence analysis, it is an unverified gap.

Another error is scoping out a control because it is difficult. Difficulty is not a reason. A reason must concern applicability.

A third error is leaving parameters to implementers. An implementer who chooses a value without authority creates an unapproved rule.

A fourth error is reusing an overlay without checking the working assumptions. A cloud overlay may not fit an on-premises system.

## Documentation requirements

Tailoring decisions belong in the system security plan. A reviewer should find four things.

First, a baseline statement naming the source, revision, and impact level.

Second, a control table with status values. Useful values include implemented, planned, inherited, not applicable, and compensating. Each status needs a definition.

Third, a rationale field for every tailoring decision. A scope-out, an inherit, an addition, and a compensating control all need reasons.

Fourth, a parameter table with values and sources.

A privacy plan should mirror these records where personal data is involved. Inconsistent entries between the two plans are a review flag.

Keep previous versions. A decision made under a previous baseline can be compared with the current one.

## Migration between versions

Catalog updates create migration work. A team cannot simply rename identifiers.

Build a comparison. List the controls in the old set and the new set. Identify additions, removals, and changed wording.

Assess impact. A new control may require a new safeguard. A changed control may require a different parameter.

Update the plan. Record the migration decision and its approval. Keep the old plan as evidence of the previous state.

Assess affected controls again. A migration can change the assessment scope. The authorizing official may need a new decision.

Do not migrate silently. An assessment report that refers to an old baseline while the plan refers to a new one is incoherent.

## Worked example

A fictional scheduling system is high for integrity and moderate for the other objectives. The team starts with the high baseline. It also applies the privacy baseline because customer records are in scope.

Scoping removes media controls because the service runs in a managed cloud environment with no removable media. Physical controls are inherited from the provider. The rationale names the provider and links to its evidence.

A parameter for account review is set to ninety days. The source is the access control policy approved by the CISO.

A risk assessment identifies bulk export as a gap. The team adds a monitoring control from the catalog. The reason is recorded.

A legacy reporting component cannot enforce automatic session lock. The team records a compensating control: a manual lock procedure with daily review. The authorizing official accepts the residual risk with a one-year review date.

Every decision appears in the system security plan. The privacy plan holds the matching privacy entries.

## Operational rhythm

A tailoring program needs regular review.

- Review the baseline after a catalog release.
- Review scoping after a boundary change.
- Review parameters annually.
- Review compensating controls before their expiry date.
- Review overlays on a defined cycle.

Measures include the number of tailoring decisions without rationale, the number of expired compensating controls, and the number of unset parameters. Each should be zero in a mature program.

## Final perspective

Baselines make control selection manageable. Tailoring makes it accurate. A student should remember that a baseline is a starting set and that every decision to change it needs a reason. The record of those reasons is what makes the selection defensible.

## Common control inheritance

Inheritance is a scoping decision. A control is inherited when another provider operates it for the system.

Record the provider, the control identifier, the scope, and the evidence location. The system plan should point to the provider's assessment report.

Check that the provider's scope covers the system. A control operated for one region may not cover a system in another region.

Manage changes. A provider that changes a control should notify dependent systems. A system owner should review the change for authorization impact.

Handle incidents. A compromise of a common control may affect many systems. Notification paths should be defined before an incident.

## Baseline comparison

The three baselines differ in breadth and assurance. They are not simply larger versions of the same list.

A low-impact system needs core controls that protect basic confidentiality, integrity, and availability. It does not need the full assurance set.

A moderate-impact system adds controls that address more complex threats and more formal processes.

A high-impact system adds further controls, including more emphasis on assurance and monitoring.

The privacy baseline overlaps with all three. A system with personal data needs it regardless of impact level.

A team should never infer exact control lists from a textbook. Use the official baseline files. The baselines can change with catalog releases.

## Evidence and approval

Tailoring is a decision that needs approval. The system owner usually approves the plan. The authorizing official reviews it as part of the authorization package.

Evidence of tailoring includes the baseline source record, the control table with statuses, the rationale log, and the parameter table. A reviewer should see who made each decision and when.

Approval should cover compensating controls. These carry residual risk. An unapproved compensating control is an unmanaged risk.

## Relationship to assessment

The assessor uses the tailored control set as scope. A control marked not applicable needs a rationale to verify. A control marked inherited needs provider evidence. A compensating control needs equivalence analysis.

A weak tailoring record makes assessment slower. The assessor must reconstruct decisions. A strong record makes the assessment focused.

Tailoring also affects monitoring. A compensating control with an expiry date should appear in the monitoring plan. A parameter that changes should trigger a review.

## Practical orientation exercise

A short exercise builds skill. Choose a system you know. State its impact levels. Select a baseline from the official file. Write three scoping decisions with reasons. Write two parameter values with sources. Write one compensating control with an equivalence argument.

Review the result against the working assumptions. Ask what would change if the system moved to a cloud provider or began processing personal data.

## Common mistakes and misconceptions

- Copying a baseline without tailoring.
- Excluding controls with no written reason.
- Treating a compensating control as equivalent without analysis.
- Forgetting the privacy baseline.
- Ignoring working assumptions.
- Using an overlay without review.

## Links to later notes

Control families are explained in [[17-SP-800-53-Control-Families]]. Assessment appears in [[19-SP-800-53A-Assessments]]. The RMF steps are in [[14-RMF-Select-and-Implement]].

## Working assumptions in practice

Working assumptions describe the environment assumed by the baselines. Common assumptions concern organizational roles, available personnel, and the presence of common controls.

A small organization may not have a dedicated security engineer. A control that assumes a dedicated role needs tailoring. The team can assign the duty to a named role and record the change.

A cloud service changes physical assumptions. Physical and environmental controls may be inherited from the provider. The system plan should record the inheritance and link to provider evidence.

A distributed organization may not have a single physical site. Controls that assume one facility need scoping decisions.

Check assumptions early. A team that discovers an assumption failure during assessment will need to redo parts of the selection.

## Evidence that supports tailoring

An assessor expects a baseline record, a control table, a rationale log, a parameter table, and approval records. Evidence of a compensating control should include the equivalence analysis and the acceptance decision.

A strong record shows change over time. A scope-out decision from last year with a current boundary check is stronger than an unexplained exclusion.

## Closing perspective

A baseline is a useful shortcut with a known limit. It reflects generic assumptions, not your system. Tailoring is where judgement enters. Scope controls to the boundary, set parameters with authority, add controls for real risks, and treat compensating controls as claims that need proof. Record every decision. A tailored set with reasons is defensible; an unexplained list is not.

## Study note on overlays

An overlay is a reusable tailoring decision. It is useful when many systems share a context. A sector overlay can express common regulatory needs. A technology overlay can address a platform shared by many teams. An environment overlay can reflect the loss of physical control in a cloud service. Read an overlay as a proposal, not a requirement. Its authors made assumptions that may not match your boundary. Check each exclusion and each parameter. Note where your system differs from the overlay scope. If you adopt an overlay, record the source and version. A tailoring decision that comes from an overlay still needs a rationale in your plan. Maintain the overlay when the catalog changes. An overlay built for an older revision may omit controls that now matter.

## Self-check questions

1. Which publication defines the baselines?
2. When does the privacy baseline apply?
3. What is scoping?
4. What is an overlay?
5. Why must tailoring leave a rationale?

## References

- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST. Accessed 2026-11-27.
