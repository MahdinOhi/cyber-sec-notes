---
title: Safeguards and Asset Types
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - safeguards
  - asset-classes
  - scope
  - cis-controls
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.cisecurity.org/controls/cis-controls-list
---

# Safeguards and Asset Types

This note explains the two building blocks of CIS Controls v8.1: safeguards and asset types. It shows how to use them to define scope, assign work, and avoid false claims of coverage.

> [!info]+ Key idea
>
> A safeguard is one actionable requirement inside a Control. An asset type says what the requirement applies to. Together they turn a broad security goal into a scoped task with an owner and a measurable result.

## Safeguards as atomic actions

A safeguard is the smallest unit of action in the CIS Controls. The official document gives each safeguard a short description and a numeric identifier. A Control may contain several safeguards.

The atomic nature matters. An atomic action is one that can be assigned to one owner and verified with one piece of evidence. If a task has several unrelated parts, it is usually several safeguards. This design helps a team track progress honestly.

> [!important]+ Identifier discipline
>
> This note explains safeguard themes in original words. It does not print numeric safeguard identifiers, because this vault does not reproduce the full official document. Use the official v8.1 download when identifiers are required.

### Anatomy of a safeguard

Most official safeguards contain four elements.

1. An action verb, such as establish, maintain, protect, monitor, or review.
2. An object, such as an inventory, a configuration, a log store, or a process.
3. A scope, such as enterprise assets, software assets, or data.
4. A frequency or condition, such as on a schedule, when a change occurs, or continuously.

A team can use these elements to turn a theme into a work item. For example, the theme "maintain an inventory" becomes a work item with an owner, a list of in-scope devices, a update trigger, and a stored record.

## Safeguard themes across Controls

Safeguards repeat common themes. Recognizing the theme helps a reader predict what evidence will be needed.

| Theme | Typical evidence | Failure mode |
|---|---|---|
| Establish | Document, inventory, policy | Exists once and is never updated |
| Maintain | Change log, timestamps | Becomes stale |
| Protect | Configuration export, rule set | Applied to only part of scope |
| Monitor | Alert records, dashboards | Collected but never reviewed |
| Review | Meeting notes, sign-off | Performed without follow-up |
| Remediate | Ticket closure, before and after state | Reappears after a change |

A program that stores only documents will overstate implementation. A program that stores monitoring evidence will better reflect reality.

## Asset types in v8.1

Version 8.1 revised asset classes and added mappings to safeguards. The classes below are described in original words based on public CIS material.

### Enterprise assets

Enterprise assets include end-user devices, servers, network devices, and non-computing or Internet of Things devices. End-user devices include portable and mobile devices. Assets may be physical, virtual, remote, or in a cloud environment.

This class is the target of Control 1. It also matters for many other Controls. A configuration safeguard must name which operating systems are in scope. A log safeguard must name which devices send logs.

### Software assets

Software assets include operating systems and applications. Control 2 covers them. Software may be installed locally, streamed, or delivered as a service. The class also includes libraries and components that arrive through a supply chain.

### Data

Data covers information the organization creates, stores, transmits, and processes. Control 3 covers classification and handling. Data is different from the asset that holds it. The same file may exist on a laptop, in a backup, and in a cloud bucket. Each location needs protection.

### Identities and accounts

Identities include user accounts, administrator accounts, and service accounts. Controls 5 and 6 cover them. An account is not an asset in the device sense, but it is a target for attackers and a source of evidence.

### Networks

Networks include the devices and paths that connect assets. Controls 12 and 13 cover network infrastructure and monitoring. Network scope is easy to understate. A single unmanaged switch can expose many assets.

### Service providers

Service providers are external organizations that hold sensitive data or run critical platforms or processes. Control 15 covers them. A provider may be a cloud host, a payroll service, or a software vendor.

```mermaid
flowchart TD
  A["Safeguard theme"] --> B["Choose asset classes"]
  B --> C["Assign an owner"]
  C --> D["Define the check"]
  D --> E["Store the evidence"]
  E --> F["Record status per class"]
```

The diagram shows the flow from theme to evidence. The last step is often skipped. Recording status per class prevents a single overall status from hiding gaps.

## Scope decisions

Scope is the boundary of a control. A team must decide which assets, software, data, and providers a safeguard covers. Poor scope is a leading cause of false assurance.

### Questions that define scope

1. Which locations are included? Offices, remote sites, cloud regions.
2. Which platforms are included? Windows, Linux, macOS, mobile, network gear.
3. Which lifecycle states are included? Build, test, production, backup.
4. Which owners are included? Employees, contractors, service accounts.
5. Which data types are included? Public, internal, sensitive, regulated.

A safeguard that says "all servers" is ambiguous if nobody has defined the server list. Scope depends on Control 1 and Control 2. This dependency is why inventory comes first.

### A worked scope example

Imagine a synthetic organization with 120 laptops, 30 servers, 20 cloud workloads, and 8 network devices. It uses one identity provider and two external providers. A team implementing a log safeguard might define scope as follows.

- Enterprise assets: laptops, servers, and network devices. Cloud workloads covered by cloud logging.
- Software assets: operating systems and the central business application.
- Identities: the identity provider and all local administrator accounts.
- Service providers: the two providers that hold sensitive data.

The team then records status for each class. If cloud logging is missing, the safeguard is partially implemented. A single "done" label would be wrong.

## Practical register model

The following Python example models safeguards with asset scope. It flags safeguards that omit a required class.

```python
#!/usr/bin/env python3
"""Check synthetic safeguard records for missing asset scope."""
from typing import Dict, List

REQUIRED_CLASSES = {"enterprise", "software", "data", "identity", "network", "provider"}

RECORDS: List[Dict[str, object]] = [
    {"theme": "collect logs", "scope": ["enterprise", "network"]},
    {"theme": "classify data", "scope": ["data", "enterprise"]},
]

def missing_scope(record):
    declared = set(record["scope"])
    return sorted(REQUIRED_CLASSES - declared)

if __name__ == "__main__":
    for record in RECORDS:
        gaps = missing_scope(record)
        print(f"{record['theme']}: missing {gaps}")
```

Purpose. The script makes implicit scope gaps visible. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. A set of required classes is compared with each record's declared scope. The difference shows missing classes. Execution. Save as `scope_check.py` and run `python3 scope_check.py`. Expected output. Two lines listing missing classes for each theme. Error handling. The example assumes a `scope` key exists. Production code should validate records. Security considerations. Synthetic data only. Limitations. Not every safeguard applies to every class. The script flags questions, not errors. Validation. Add all six classes to a record and confirm an empty list. Code status: NOT_TESTED.

## Mapping safeguards to work

A safeguard becomes useful when it is assigned. A work item should name the following.

- The Control and safeguard theme.
- The asset classes in scope.
- The owner.
- The implementation steps.
- The evidence to store.
- The review date.

This structure converts a standard into an operational plan. It also supports assessment, because an assessor can follow the evidence path.

### Ownership models

Ownership can sit with a central security team, an operations team, or a system owner. Each model has trade-offs.

- Central security ownership gives consistency but may lack system knowledge.
- Operations ownership gives technical detail but may vary in quality.
- System owner accountability keeps business context but may under-prioritize security.

A common pattern is shared responsibility. Security defines the requirement and checks it. Operations implements it. The system owner accepts residual risk. Record all three roles.

## Verification and evidence

Verification asks whether the safeguard works as intended. Evidence is the stored proof.

Good evidence has five properties. It is dated, scoped, reproducible, attributable, and protected from tampering. A screenshot without a date is weak. A configuration export with a timestamp and a host identifier is stronger.

Evidence should also show continuity. One export proves a setting at one moment. A monthly series of exports proves that the setting persisted. Continuous monitoring tools produce this series automatically.

> [!note]+ Evidence is not the control
>
> A perfect evidence file does not mean the control is effective. It only means the control was observed. Pair evidence with testing.

## Common mistakes

- Claiming a safeguard complete without naming scope.
- Using one piece of evidence for several unrelated safeguards.
- Assigning a safeguard to "the team" with no named owner.
- Ignoring cloud or mobile assets in scope.
- Confusing a policy with a technical setting.

## Limitations

The themes and scope classes in this note are analytical groupings. They help learning but do not replace the official document. The code sample treats every class as required, which is not true in practice. Always read the official safeguard text before making an assessment.

## Related notes

Read [[05-CIS-Controls-v8.1-Architecture]] for the architecture. Read [[07-Implementation-Groups]] for selection. Read [[08-CIS-Controls-Assessment]] for measurement. Read [[09-Control-01-Asset-Inventory]] and [[10-Control-02-Software-Inventory]] for the inventory Controls.

## Scope and evidence in depth

### Why atomic safeguards matter

An atomic safeguard can be assigned to one owner and verified with one type of evidence. This is not an administrative nicety. It changes how work is tracked. A task that mixes two unrelated actions produces ambiguous status. One part may be done while the other is not, and the team marks the whole task complete.

When a safeguard theme seems too broad, split it into work items while keeping one register entry. For example, the theme of maintaining an inventory may produce three work items: discovery, normalization, and publication. The register entry stays one line. The work breakdown lives in the project plan.

### Asset type boundaries

The classes overlap in practice. A cloud instance is an enterprise asset and runs software assets. A database is software and holds data. A service provider account is an identity and a provider dependency. A register entry should name the primary class and list secondary classes. This avoids double counting while preserving relationships.

A useful rule is to assign one primary owner per class. Infrastructure owns enterprise assets. Application teams own software. Data owners own data. Identity teams own accounts. Network teams own networks. Procurement owns provider relationships. When a safeguard touches several classes, several owners may need to act.

### Classifying data for control purposes

Data classification is not an end in itself. It determines which safeguards apply. A restricted data store needs encryption, strict access control, detailed logging, and careful disposal. A public web page needs none of those controls.

A practical classification exercise starts with a small number of levels and clear examples. One level might be "internal only" with examples such as employee contact lists. Another might be "restricted" with examples such as customer records. Each level maps to a handling rule.

The mapping should be written down. A classification label that nobody interprets has no effect.

### Evidence quality checklist

Before accepting an artifact as evidence, ask the following questions.

1. Does it name the systems or data in scope?
2. Does it carry a date or timestamp?
3. Can a second person reproduce it?
4. Does it show the actual state rather than a stated intention?
5. Is it protected from silent modification?
6. Does it relate to one safeguard theme?

A failed check does not make the artifact useless. It may still be supporting evidence. It should not be the primary proof for a technical safeguard.

### Handling disputed scope

Teams disagree about scope. One group considers a cloud function an asset. Another considers it software. The dispute blocks progress if it is not resolved.

A simple rule resolves most disputes: include the item if a threat could affect it and a safeguard could protect it. A cloud function can hold secrets and execute code. It belongs in scope. Recording the decision prevents the argument from returning.

## References

- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Assessment Specification](https://cas.docs.cisecurity.org/en/latest/) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls resources](https://www.cisecurity.org/controls/resources) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
