---
title: Implementation Groups
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Beginner
tags:
  - implementation-groups
  - ig1
  - prioritization
  - cyber-hygiene
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/implementation-groups/ig1
  - https://www.cisecurity.org/controls/implementation-groups/ig2
  - https://www.cisecurity.org/controls/implementation-groups/ig3
---

# Implementation Groups

This note explains the three CIS Implementation Groups, how to select one, and how to use the selection to plan work. It uses CIS Controls v8.1, verified as current on 2026-11-27.

> [!info]+ Key idea
>
> Implementation Groups are recommended subsets of safeguards. IG1 is essential cyber hygiene with 56 safeguards. IG2 and IG3 add safeguards for more complex environments and more determined threats.

## The prioritization problem

A security team rarely lacks a list of things to do. It lacks time. The CIS Controls contain many safeguards across 18 Controls. A small team cannot implement all of them at once. Without guidance, teams choose based on habit or vendor pressure.

Implementation Groups solve this. They group safeguards by the type of organization and threat. A team selects a group as a starting point, then adjusts using its own risk assessment.

### What a group is not

An Implementation Group is not a maturity level. A maturity level says how good an organization is. A group says which safeguards are recommended. An organization can implement all IG1 safeguards and still have weak security if the implementation is shallow.

A group is also not a certification. CIS describes IG1 as an emerging minimum standard, not a certificate issued by CIS.

## IG1: essential cyber hygiene

CIS defines IG1 as essential cyber hygiene and an emerging minimum standard of information security for all enterprises. It contains 56 safeguards. The official page describes the typical IG1 enterprise.

- Small to medium size.
- Limited IT and cybersecurity expertise.
- Limited tolerance for downtime.
- Low sensitivity of data, principally employee and financial information.

Safeguards in IG1 should be implementable with limited expertise. They aim to stop general, non-targeted attacks. They typically work with small or home office commercial off-the-shelf hardware and software.

> [!note]+ Every enterprise should start here
>
> CIS presents IG1 as the on-ramp to the Controls. A large organization can still use IG1 as its first phase. Size alone does not exclude an organization from IG1.

### What IG1 emphasizes

IG1 focuses on defenses against common attack paths. These include phishing, credential theft, unpatched software, and exposed services. The selected safeguards tend to be foundational.

Examples of IG1 themes include the following.

- Know which devices and software exist.
- Inventory and protect sensitive data.
- Manage accounts and privileges.
- Apply secure configurations.
- Patch known vulnerabilities.
- Collect and review audit logs.
- Filter malicious email and web content.
- Use malware defenses.
- Maintain backups and test recovery.
- Train users.
- Prepare an incident response capability.

The list above is a theme summary, not an official safeguard list.

## IG2: expanded protection

IG2 addresses organizations with more resources and more complex needs. CIS describes IG2 as a set of safeguards for enterprises with more IT and security staff and a wider range of technology.

Typical IG2 characteristics include the following.

- Multiple departments or locations.
- More diverse endpoints and operating systems.
- Higher sensitivity of data.
- A requirement to protect against targeted attacks.
- Some dedicated security staff.

IG2 adds safeguards that depend on better tooling. For example, centralized log analysis and automated configuration management become practical at this scale.

## IG3: advanced protection

IG3 addresses mature programs. It assumes that the organization has significant security capability and faces targeted threats.

Typical IG3 characteristics include the following.

- High sensitivity of data or regulated information.
- Sophisticated adversaries.
- Dedicated security functions.
- Mature automation and measurement.

IG3 safeguards often require integration between tools. They may include advanced detection engineering, threat hunting, and detailed supply chain assessment.

## Comparison table

| Property | IG1 | IG2 | IG3 |
|---|---|---|---|
| Main purpose | Essential hygiene | Expanded protection | Advanced protection |
| Typical size | Small to medium | Medium to large | Large or high risk |
| Security staff | Limited | Some dedicated | Mature function |
| Data sensitivity | Low | Moderate | High |
| Threat focus | Non-targeted | Broader | Targeted |
| Tooling | Simple, off-the-shelf | Centralized | Integrated and automated |

The table is a summary. It does not state official safeguard counts for IG2 and IG3. Check the official Implementation Group files in the v8.1 download for exact assignments.

## Selecting a group

Selection is a decision with consequences. A practical process follows.

1. Inventory assets and data.
2. Estimate data sensitivity.
3. Identify likely threats.
4. Assess available staff and budget.
5. Select a starting group.
6. Add safeguards from higher groups where risk requires it.
7. Record the rationale.

The last step matters for audit. A reviewer may ask why a safeguard is out of scope. A written rationale answers the question.

```mermaid
flowchart TD
  A["Inventory assets"] --> B["Estimate data sensitivity"]
  B --> C["Identify likely threats"]
  C --> D["Assess staff and budget"]
  D --> E["Select starting group"]
  E --> F["Add safeguards for local risk"]
  F --> G["Record rationale"]
```

The diagram shows that selection follows evidence. Choosing a group before inventory is guesswork.

## A worked example

Consider a synthetic organization with 40 employees, one office, a cloud file service, and no dedicated security staff. It handles employee and financial data. It has no regulated data.

The risk assessment points to IG1. The team records that conclusion. It then adds two IG2 safeguards because the cloud file service holds sensitive employee records and the team has a contract requirement for annual access review. The register shows 56 IG1 safeguards plus two added items, each with a rationale.

This approach is honest. The team does not claim IG2 as a whole. It claims a specific set of safeguards.

## Practical group planner

The following Python script builds a synthetic plan from a selected group and added safeguards.

```python
#!/usr/bin/env python3
"""Build a synthetic CIS Implementation Group plan."""
from typing import Dict, List

BASE = {"IG1": 56, "IG2": 75, "IG3": 85}

def build_plan(group: str, added: int) -> Dict[str, object]:
    if group not in BASE:
        raise ValueError(f"unknown group: {group}")
    return {
        "selected": group,
        "base_safeguards": BASE[group],
        "added_safeguards": added,
        "total": BASE[group] + added,
    }

if __name__ == "__main__":
    plan = build_plan("IG1", 2)
    print(f"selected {plan['selected']} with {plan['total']} safeguards in scope")
```

Purpose. The script turns a group choice into a plan summary. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. `BASE` holds synthetic counts for illustration. `build_plan` checks the group name and returns a dictionary. Execution. Save as `group_plan.py` and run `python3 group_plan.py`. Expected output. `selected IG1 with 58 safeguards in scope`. Error handling. An unknown group raises `ValueError`. Security considerations. No external data. Limitations. Only IG1 has a verified public count of 56. The other counts are illustrative and not official. Do not reuse them in a report. Validation. Pass `IG9` and confirm the error. Code status: NOT_TESTED.

> [!warning]+ Synthetic counts
>
> The IG2 and IG3 numbers in the code are placeholders for learning. They are not official CIS counts. The only count stated here as verified is IG1 with 56 safeguards.

## Measurement and progress

Progress should be measured per safeguard, not per group. A group is a selection. A safeguard has a status.

Useful statuses include not started, in progress, implemented, and verified. "Implemented" means the work is done. "Verified" means someone checked the result. Keeping the two separate prevents premature claims.

A register should also record the last review date. A safeguard verified 18 months ago may no longer hold. A refresh interval of 90 days is common for fast-changing areas.

## Common mistakes

- Treating IG1 as a ceiling.
- Selecting IG3 because it sounds more secure.
- Adding safeguards without recording why.
- Counting safeguards instead of outcomes.
- Assuming all safeguards in a group apply to every asset class.

## Advanced considerations

Large programs often run different groups for different business units. A subsidiary with low sensitivity may use IG1. A division handling regulated data may use IG2 or IG3. This is valid if scope is explicit. Each unit needs its own register and evidence.

Another advanced issue is group migration. Moving from IG1 to IG2 should be a project with a baseline assessment. A team should not simply relabel existing work. The new safeguards need owners and evidence.

## Limitations

The Implementation Group files are part of the official download. Public summary pages describe IG1 in detail but show only images for the full grid. This note therefore states only the verified IG1 count. Readers should consult the official files for per-Control assignments.

## Related notes

Read [[01-CIS-Controls-Introduction]] for the purpose of the Controls. Read [[05-CIS-Controls-v8.1-Architecture]] for the architecture. Read [[06-Safeguards-and-Asset-Types]] for the building blocks. Read [[08-CIS-Controls-Assessment]] for measurement. Read [[34-CIS-Implementation-Workflow]] for the workflow.

## Selecting and using a group in practice

### Questions that reveal the right starting point

A team choosing a group should answer a few practical questions. How many people manage security? How many locations exist? What data does the organization hold? Are there contractual obligations? How much downtime can the business tolerate?

The answers usually point to IG1. The official description of an IG1 enterprise includes limited expertise, limited downtime tolerance, and low data sensitivity. Most small organizations match that description even if they believe they are special.

A large organization may also start at IG1. It can then add safeguards for its own risks. This is cleaner than pretending to implement all of IG2 on day one. An honest partial program is easier to improve than an inflated one.

### Recording additions

A register should distinguish between safeguards selected because of the group and safeguards added because of local risk. The distinction matters during review. If a local addition proves too costly, the team can reconsider it without appearing to abandon the group.

A synthetic addition record follows.

```json
{
  "safeguard_theme": "annual access review",
  "source": "contractual requirement",
  "group": "added-to-IG1",
  "rationale": "customer agreement requires annual review of privileged access",
  "owner": "identity-team",
  "review_due": "2027-02-27"
}
```

Values are synthetic. Use real contract references in an actual register.

### Metrics that show progress

A group is not a score. Useful metrics include the following.

- Number of selected safeguards with a named owner.
- Number with current evidence.
- Number verified independently.
- Age of open gaps.
- Number of exceptions past review date.

A program can report these per group and per asset class. A high percentage of owned safeguards is a good early sign. A high percentage of fresh evidence is a better later sign.

### Revisiting the selection

Selection should change when the organization changes. A merger adds assets and data. A new product adds a platform. A regulatory contract raises data sensitivity. Each event should trigger a scope review and possibly a group change.

A simple trigger list helps.

- More than a twenty percent change in asset count.
- A new regulated data type.
- A new cloud or mobile platform.
- A significant incident.
- A change in contractual obligations.

### Common confusion about groups

Implementation Groups are sometimes described as levels of maturity. That description is misleading. A group selects safeguards. Maturity describes how well they are performed. An organization can implement all IG1 safeguards poorly. It can also implement some IG2 safeguards excellently.

The second confusion is that IG1 is only for small companies. CIS presents IG1 as essential cyber hygiene for every enterprise. Size affects how quickly a team can implement it, not whether it should.

## References

- [Implementation Group 1](https://www.cisecurity.org/controls/implementation-groups/ig1) — Center for Internet Security. Accessed 2026-11-27.
- [Implementation Group 2](https://www.cisecurity.org/controls/implementation-groups/ig2) — Center for Internet Security. Accessed 2026-11-27.
- [Implementation Group 3](https://www.cisecurity.org/controls/implementation-groups/ig3) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls FAQ](https://www.cisecurity.org/controls/cis-controls-faq) — Center for Internet Security. Accessed 2026-11-27.
