---
title: RMF Prepare and Categorize
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - rmf
  - prepare
  - categorize
  - fips-199
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/37/r2/final
  - https://csrc.nist.gov/pubs/fips/199/final
---

# RMF Prepare and Categorize

> [!info]+ Key idea
>
> Prepare creates the conditions for risk management. Categorize describes the system by the potential impact of losing confidentiality, integrity, or availability. Together they set the boundary and the impact level that drive control selection.

## Why preparation comes first

NIST SP 800-37 Revision 2 added Prepare as a full step. Earlier versions assumed that an organization was ready to manage risk. Practitioners found that many systems entered the process with unclear boundaries, no named owner, and no governance support. The result was paperwork that did not match reality.

Preparation happens at two levels. The organization prepares by setting strategy, governance, common controls, and training. The system team prepares by identifying stakeholders, defining the boundary, and gathering requirements. Both levels must work. A prepared system in an unprepared organization will struggle to get decisions made. Preparation also decides who will sign the records that later steps depend on.

> [!important]+ Preparation is not paperwork
>
> A prepared organization can answer who owns a system, who accepts risk, and which controls are inherited. If those answers are unknown, later steps will be guesses.

## Organizational preparation

Organizational preparation includes several activities.

- Establish a risk management strategy and risk tolerance.
- Assign roles and authorities, including an authorizing official.
- Establish a risk executive function.
- Identify and document common controls.
- Train personnel involved in the RMF.
- Maintain an inventory of systems.
- Define the process for authorization and monitoring.

The output is a environment where system teams can work. A risk strategy tells them what tolerance to apply. Common control documentation tells them what they inherit. An inventory tells them where the system fits.

## System preparation

System preparation focuses on one system.

- Identify the system owner and other stakeholders.
- Define the system boundary and authorization boundary.
- Identify the information and processes the system supports.
- Gather applicable requirements from law, policy, and contract.
- Identify dependencies and shared services.
- Determine where common controls apply.
- Establish a risk assessment approach.

The system boundary is a key output. It should include the people, processes, and technology that the RMF will cover. A boundary that excludes a shared service must still record the dependency.

## Categorization basics

Categorization uses FIPS 199. The standard asks for an impact level for three security objectives.

- Confidentiality concerns unauthorized disclosure of information.
- Integrity concerns unauthorized modification or destruction.
- Availability concerns disruption of access to or use of information or a system.

Impact levels are low, moderate, and high. FIPS 199 defines them in terms of the potential harm to organizational operations, assets, individuals, and other organizations.

The system categorization is written as a set of three pairs. For example, a system might be moderate for confidentiality, high for integrity, and moderate for availability. The highest value is often used to select the starting baseline, but the full record should be kept. A system can be high for integrity and low for confidentiality. Dropping that detail leads to poor tailoring decisions later.

> [!note]+ Categorization is not risk assessment
>
> Categorization describes potential impact if security objectives are compromised. Risk assessment estimates threats, vulnerabilities, likelihood, and consequences. They are different activities.

## How to categorize a system

A practical sequence helps.

1. Identify the information types the system processes.
2. Determine the highest potential impact for each security objective.
3. Consider the system as a whole, including connections to other systems.
4. Record the three impact levels with a rationale.
5. Review the result with the information owner and system owner.
6. Approve the categorization.

Information types matter. A system that processes public marketing material may have low confidentiality impact. A system that processes health records may have high confidentiality impact. A system can contain several information types. Use the highest applicable impact for each objective.

Connections matter. A low-impact system that connects to a high-impact system may inherit risk. The boundary note should record this. A review should also ask whether the connection gives the lower system access to data that raises its own impact level.

## Diagram

The diagram below shows the inputs and outputs of Prepare and Categorize.

```mermaid
flowchart TD
  ORG["Organization preparation"] --> STRAT["Risk strategy and roles"]
  STRAT["Risk strategy and roles"] --> SYS["System preparation"]
  SYS["System preparation"] --> BOUND["System boundary"]
  BOUND["System boundary"] --> INFO["Information types"]
  INFO["Information types"] --> CAT["FIPS 199 categorization"]
  CAT["FIPS 199 categorization"] --> C["Confidentiality impact"]
  CAT["FIPS 199 categorization"] --> I["Integrity impact"]
  CAT["FIPS 199 categorization"] --> A["Availability impact"]
  C["Confidentiality impact"] --> BASE["Select starting baseline"]
  I["Integrity impact"] --> BASE["Select starting baseline"]
  A["Availability impact"] --> BASE["Select starting baseline"]
  COMM["Common controls"] --> SYS["System preparation"]
```

The diagram shows that categorization depends on a defined boundary and known information types. The three impact levels feed the baseline in the Select step.

## Practical work: a categorization helper in Python

The example below computes impact levels from synthetic information types.

### Purpose

The script reads information type records and computes the highest impact for each security objective.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `info_types.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("info_types.json")
LEVELS = {"low": 1, "moderate": 2, "high": 3}
REVERSE = {value: key for key, value in LEVELS.items()}
OBJECTIVES = ["confidentiality", "integrity", "availability"]

SAMPLE = [
    {"name": "public schedules", "confidentiality": "low", "integrity": "moderate", "availability": "moderate"},
    {"name": "customer records", "confidentiality": "high", "integrity": "high", "availability": "moderate"},
    {"name": "audit logs", "confidentiality": "moderate", "integrity": "high", "availability": "low"}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def categorize(records):
    result = {}
    for objective in OBJECTIVES:
        values = []
        for rec in records:
            label = rec.get(objective)
            if label not in LEVELS:
                raise ValueError(f"bad impact level for {objective}: {label}")
            values.append(LEVELS[label])
        result[objective] = REVERSE[max(values)]
    return result

if __name__ == "__main__":
    try:
        outcome = categorize(load(DATA))
        for objective in OBJECTIVES:
            print(f"{objective}: {outcome[objective]}")
    except ValueError as exc:
        print(f"Input error: {exc}")
```

### Explanation of the code

The `LEVELS` dictionary maps words to numbers. The `categorize` function picks the highest value for each objective. Invalid labels raise an error. The output is a three-line categorization record.

### Execution

Run `python categorize.py`. Replace the sample with `info_types.json` for lab work.

### Expected output format

Illustrative output, not tested here:

```text
confidentiality: high
integrity: high
availability: moderate
```

### Error handling and security considerations

The script rejects an unknown impact level. It reads local synthetic data only. Real categorization is a decision that requires human approval. The script does not replace that decision.

### Limitations and testing method

The script does not consider dependencies or aggregated impact across connected systems. It is a calculation aid. To test it, add a record with an invalid level and confirm the error message. Code validation status: NOT_TESTED in this environment.

## Organizational preparation in depth

Organizational preparation sets the stage for every system. It is a program-level activity, not a project task.

The risk management strategy is the first output. It states how the organization identifies, assesses, and responds to risk. It defines risk tolerance. It names the roles that make decisions. It explains how risk information flows between levels. A strategy that exists only in a slide deck does not help a system team. Publish it where teams can find it.

The risk executive function coordinates risk across systems. It collects system-level information and presents a coherent view to leadership. It also sends decisions downward. Without this function, each system makes isolated trade-offs and the organization cannot see the combined risk.

Common controls are the next output. A common control is a safeguard that several systems inherit. An enterprise identity service, a central log platform, and a patch management service are typical examples. The common control provider documents the control and its effectiveness. System teams record inheritance in their plans. A system that inherits a control still needs evidence that the control operates for it.

Training prepares personnel. Different roles need different preparation. System owners need to understand authorization. Assessors need to understand evidence. Authorizing officials need to understand residual risk. A single generic training course does not serve all these needs.

The system inventory connects preparation to the real environment. An organization cannot prepare for systems it does not know about. The inventory should record owners, impact levels, and authorization status. It should be refreshed when systems are added or retired.

Policies and procedures complete the foundation. They define how categorization is performed, who approves it, and when it is reviewed. They define the same for selection, assessment, and authorization. Consistency comes from written process.

## System preparation in depth

System preparation turns organizational guidance into a specific plan.

Start with stakeholders. The system owner is accountable. The information owner decides how data is used. The system security officer handles day-to-day security. Users and support staff affect risk. External partners may also matter. List them by role and name a contact.

Define the boundary carefully. The authorization boundary includes the components and processes that operate under one authorization decision. It is not always the same as a network boundary. A cloud service can be inside the boundary even though it is physically elsewhere. A shared service can be outside the boundary but linked through inheritance.

Write the boundary statement in plain language. Name what is included and what is excluded. Name the external connections. A reviewer should be able to draw the system from the statement.

Gather requirements next. Requirements come from law, regulation, contract, policy, and business needs. A system that handles payment data has different requirements from one that hosts a public catalogue. Record each requirement with its source.

Identify dependencies. A system rarely works alone. It may depend on identity, DNS, time synchronization, storage, and network services. Each dependency is a possible point of failure and a source of inherited controls. Record it.

Choose a risk assessment approach. The approach should match the system's complexity. A small system can use a workshop. A large system may need several assessments at different tiers. Record the method and the people involved.

## Impact level reasoning

Categorization is a judgement about potential harm. It should be reasoned and repeatable.

Confidentiality impact asks what happens if information is disclosed without authorization. Consider the harm to individuals, the organization, and partners. A list of public opening hours has low confidentiality impact. A set of patient records has high confidentiality impact.

Integrity impact asks what happens if information is changed without authorization or is destroyed. A public brochure has moderate integrity impact if defacement would harm trust. A financial ledger has high integrity impact because incorrect values cause direct loss.

Availability impact asks what happens if access is disrupted. A service with a contractual uptime obligation may have high availability impact. An internal tool used once a month may have low availability impact.

Consider the combined effect. A system that processes several information types takes the highest impact for each objective. A system with a strong dependency may inherit impact from the connected system. Record these reasons.

Review with the information owner. The security team should not decide business impact alone. The owner understands the consequence of loss. Both parties should agree and sign the record.

Revisit categorization when the system changes. Adding a new data type can raise impact. Moving a service to a shared platform can change the boundary. A categorization that is never reviewed becomes wrong.

## Privacy categorization

Privacy considerations are integrated into the current RMF. A system that processes personally identifiable information needs privacy analysis alongside security categorization.

Privacy impact is not the same as security impact. A system with low security impact can still process sensitive personal data. A public-facing form that collects health information is a clear example.

Privacy risk asks how data handling could harm individuals. Harms can include embarrassment, discrimination, financial loss, and loss of control over personal information. The analysis considers the data, the purpose, the recipients, and the retention period.

The privacy baseline in SP 800-53B applies regardless of the security impact level. That rule prevents a low-impact system from skipping privacy controls.

Record privacy decisions in the system privacy plan. Name the data categories, the legal basis, the retention rule, and the sharing arrangements. Link the plan to the system security plan so that reviewers see one picture.

## Common control inheritance

Inheritance reduces duplicated effort. It also creates dependency that must be managed.

A system inherits a control when another provider operates it and the system relies on it. The system security plan should state which controls are inherited and from which provider. The provider's assessment evidence supports the system's assessment.

Inheritance needs communication. If the provider changes the control, the system may be affected. If the provider has an incident, dependent systems need to know. Establish a channel for change notices.

A system can also contribute to a common control. A shared logging platform may receive data from several systems. Each system must confirm that its data reaches the platform.

Hybrid controls combine system-specific and common elements. An access control may use an enterprise identity service plus a local authorization rule. Record both parts. An assessor needs to examine each.

## Operational considerations

Preparation and categorization need a regular rhythm.

- Review the risk strategy each year.
- Update the system inventory as systems change.
- Review categorization when data types or dependencies change.
- Refresh stakeholder contacts monthly.
- Review common control documentation after provider changes.
- Check that privacy plans remain accurate.

Measures include the percentage of systems with a current categorization, the age of boundary statements, and the number of systems without a named owner. Each measure should lead to an action.

## Final perspective

Prepare and Categorize set the direction for the rest of the RMF. A good result is a clear boundary, a reasoned impact record, and a prepared team. A poor result is a vague boundary and a number chosen without evidence. The later steps cannot fix a weak start.

## Information types and sources

Categorization begins with information types. An information type is a category of data with similar handling needs. Examples include public web content, customer records, employee records, configuration data, audit logs, and authentication secrets.

Several sources help identify information types. Data flow diagrams show where data moves. Application inventories show what systems exist. Interviews with owners reveal data that documentation misses. Database schemas show stored fields. Contracts and policies state obligations.

For each information type, record the owner, the purpose, the systems that hold it, the parties that receive it, and the retention rule. Then assign impact levels for confidentiality, integrity, and availability.

A common error is to categorize at the level of a single file. The impact level applies to the type across the system. A customer database may contain thousands of records. One record and the whole set share the type.

Another error is to ignore derived data. A report built from sensitive records is itself sensitive. An analytics cache can hold the same information as the source. Include derived stores in the inventory.

## Boundary exercises

Drawing the boundary is easier with a simple exercise. Ask the team to list three groups of items.

The first group contains components the team can change directly. These are clearly inside the boundary.

The second group contains services the team relies on but does not control. These are external dependencies. Some may be common controls that the system inherits.

The third group contains components that are uncertain. A shared database, a third-party API, or a cloud function often lands here. Discuss each uncertain item until the team can place it inside, outside as a dependency, or outside entirely.

Write the result as a boundary statement. Add a simple diagram if helpful. Keep the diagram with the system security plan.

Review the boundary with the authorizing official. The official accepts risk for a specific boundary. A boundary that changes without notice can invalidate the authorization.

## Approval and documentation

Categorization is a formal decision. It needs a record.

The record should include the system name, the boundary statement, the information types, the three impact levels, the rationale, the reviewer, the approver, and the date. Keep it under version control.

Approval should involve the system owner and the information owner. The security team facilitates. The authorizing official may also review the result before selection begins.

Document any disagreement. If the information owner wants a lower rating than the security team, write both positions and the decision. A silent compromise creates confusion later.

## Worked example

A fictional scheduling system processes three information types. Public schedules have low confidentiality, moderate integrity, and moderate availability impact. Customer records have high confidentiality, high integrity, and moderate availability impact. Audit logs have moderate confidentiality, high integrity, and low availability impact.

The system takes high confidentiality, high integrity, and moderate availability. The high value points to the high baseline as a starting point. The record notes that the system depends on an enterprise identity service. That service is a common control inherited by the system.

A review finds that a new export feature creates a derived copy of customer records. The export store is added to the information inventory. Its impact levels match the source. The categorization record is updated and reapproved.

## Tools and records

Teams often use a spreadsheet for preparation records. A dedicated governance tool is better at scale. The tool matters less than the fields.

A system record should hold the name, owner, purpose, boundary statement, impact levels, authorization status, and last review date. A common control record should hold the provider, the control identifiers, the scope, and the evidence location. A training record should hold the role, the course, the date, and the attendee.

Keep identifiers stable. A system renamed without a record update breaks the link between documents. Use a short code and keep the display name separate.

## Common mistakes and misconceptions

- Categorizing the entire organization as one system.
- Ignoring availability.
- Treating sensitivity as the same as impact.
- Using categorization as a substitute for risk assessment.
- Leaving shared services outside the boundary.
- Skipping the rationale.

## Links to later notes

Control selection continues in [[14-RMF-Select-and-Implement]]. The formal publication is described in [[21-SP-800-37-RMF]]. Categorization standards appear in [[32-FIPS-199-and-FIPS-200]]. Categorization examples are developed in [[36-System-Categorization-Example]].

## Evidence that supports these steps

Assessors expect a risk management strategy, role assignments, common control documentation, a system inventory, a boundary statement, an information type inventory, and an approved categorization record. Training records support organizational preparation.

The strongest evidence shows decisions over time. A categorization record with an approval date is good. A record that also shows a review after a system change is better. It demonstrates that the organization maintains the categorization rather than creating it once.

## Relationship to later steps

Select uses the impact levels to choose a baseline. Assess uses the boundary to define the scope of evidence. Authorize uses the categorization to understand residual risk. Monitor checks whether changes invalidate the categorization.

A weak categorization spreads errors through the whole process. A strong one makes later work easier. That is why this step deserves more attention than its short description suggests.

## Final perspective

Preparation and categorization are decisions about context. They convert a vague idea of a system into a defined object with an owner, a boundary, and an impact level. A student should practise writing a boundary statement and a three-line categorization record. These small artifacts carry a great deal of weight in the rest of the RMF.

## Closing perspective

The first two RMF steps decide what the rest of the process means. A boundary that is unclear produces controls in the wrong places. An impact level chosen without reasoning produces a baseline that either overburdens or undershoots the system. Spend time here. Write the boundary in plain language. Record why each impact level was chosen. The record will be used for years.

## Study note on impact levels

Impact levels describe consequences, not the value of a system to a team. A system can be technically interesting and still have low impact. A small service can have high impact because many people depend on it. When assigning a level, describe the harm in one sentence. What would happen if information were disclosed? What if it were changed? What if access were lost? The sentence should name the affected people or operations. A level without that sentence is a guess. Keep all three levels in the record. A high integrity value with a low confidentiality value tells adifferent story from three equal values. Tailoring later depends on that detail. Review the record when the system changes. New data types, new connections, and new purposes can change impact without anyone noticing.

## Self-check questions

1. Why did Revision 2 add Prepare as a step?
2. What are the two levels of preparation?
3. Name the three security objectives in FIPS 199.
4. Why is categorization not risk assessment?
5. What does a system boundary include?

## References

- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
- [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
