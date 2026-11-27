---
title: NIST JSON Control Inventory
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - json
  - inventory
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://pages.nist.gov/OSCAL/
---

# NIST JSON Control Inventory

> [!info]+ Key idea
>
> A JSON control inventory stores control selections, owners, implementation status, and evidence references in a format that tools can read. It turns a static matrix into data that can be validated, queried, and updated.

## Introduction

A control matrix in a spreadsheet is readable by people. It is awkward for automation. A JSON inventory uses the same information in a structured form that scripts can validate and query.

NIST publishes control data in Open Security Controls Assessment Language, commonly shortened to OSCAL, including JSON formats. Organizations can build their own inventory that references those identifiers. This note teaches the principles with a simplified synthetic structure. It is not a replacement for OSCAL.

The inventory described here supports the control matrix in [[35-Security-Control-Matrix]] and the mapping script in [[38-Compliance-Mapping-Script]]. It can feed the assessment report in [[40-Example-Security-Assessment-Report]].

> [!note]+ Keep it simple
>
> A small, well-validated JSON file is more useful than a large schema nobody maintains. Add fields only when a decision depends on them.

## Design goals

A good inventory has four properties.

It is stable. Identifiers do not change when a name changes.

It is verifiable. A script can check that every required field is present and that values come from an approved set.

It is queryable. A manager can ask which controls are partial, which are owned by a person, or which lack evidence.

It is attributable. Every record has a last review date and a source.

## Inventory structure

The example below uses synthetic data for Northwind Labs. It contains an inventory header, a list of systems, and a list of control records.

```json
{
  "inventory_version": "1.0",
  "generated_on": "2026-11-27",
  "source_framework": "SP 800-53 Rev. 5",
  "systems": [
    {
      "system_id": "SYS-PORTAL",
      "name": "Northwind Portal",
      "impact_level": "high",
      "owner": "System Owner A"
    },
    {
      "system_id": "SYS-FILES",
      "name": "Internal File Service",
      "impact_level": "moderate",
      "owner": "System Owner B"
    }
  ],
  "controls": [
    {
      "control_id": "AC-2",
      "name": "Account Management",
      "system_id": "SYS-PORTAL",
      "owner": "IAM Lead",
      "status": "implemented",
      "evidence_ids": ["EV-AC-2-01"],
      "assessment": "satisfied",
      "last_reviewed": "2026-11-01"
    },
    {
      "control_id": "AC-6",
      "name": "Least Privilege",
      "system_id": "SYS-PORTAL",
      "owner": "Platform Lead",
      "status": "partial",
      "evidence_ids": ["EV-AC-6-01"],
      "assessment": "partial",
      "last_reviewed": "2026-10-15"
    },
    {
      "control_id": "AU-2",
      "name": "Event Auditing",
      "system_id": "SYS-FILES",
      "owner": "SOC Lead",
      "status": "implemented",
      "evidence_ids": [],
      "assessment": "not-tested",
      "last_reviewed": "2026-09-30"
    }
  ]
}
```

Explanation of the fields:

- `inventory_version` and `generated_on` identify the snapshot.
- `source_framework` records which revision the identifiers come from. Without this field, a reader cannot tell whether the inventory matches the current catalog.
- `systems` holds the systems in scope and their impact levels.
- `controls` holds one record per control and system pair. A control implemented in two systems appears twice. That is intentional because status and evidence can differ.
- `evidence_ids` is a list because a control may have several pieces of evidence. An empty list is a signal to investigate.
- `assessment` records the latest result using a controlled vocabulary.
- `last_reviewed` prevents stale records from appearing current.

This structure is illustrative. It is not the official OSCAL schema.

## Relationships in the inventory

The following diagram shows how the parts connect.

```mermaid
flowchart TD
  A["Inventory header"] --> B["System records"]
  B --> C["Control records"]
  C --> D["Owner field"]
  C --> E["Status field"]
  C --> F["Evidence identifiers"]
  F --> G["Evidence store"]
  C --> H["Assessment result"]
  H --> I["Assessment report"]
```

The diagram shows that a control record is the hub. It connects a system to an owner, a status, evidence, and an assessment result. A reviewer can follow any path.

## Validation rules

A validation script should enforce a small set of rules.

Every system identifier must be unique. Every control record must reference an existing system. Status values must come from an approved list. Assessment values must come from an approved list. Evidence identifiers must not be empty for a control marked implemented. Review dates must be present and not implausibly old.

> [!warning]+ Do not validate semantics with a script
>
> A script can check that a status is one of the allowed words. It cannot check that the status is true. Evidence review remains a human task.

## Python inventory validator

Purpose: validate and query a synthetic JSON control inventory.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `inventory_check.py`. Save the JSON example above as `inventory.json` in the same directory, or use the embedded sample.

```python
# inventory_check.py
# Illustrative JSON control inventory validation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

import json
from pathlib import Path
from typing import Dict, List

VALID_STATUS = {"planned", "partial", "implemented", "not-applicable"}
VALID_ASSESSMENT = {"not-tested", "satisfied", "partial", "not-satisfied"}

SAMPLE: Dict[str, object] = {
    "inventory_version": "1.0",
    "generated_on": "2026-11-27",
    "source_framework": "SP 800-53 Rev. 5",
    "systems": [
        {"system_id": "SYS-PORTAL", "name": "Northwind Portal", "impact_level": "high", "owner": "System Owner A"}
    ],
    "controls": [
        {
            "control_id": "AC-2",
            "system_id": "SYS-PORTAL",
            "owner": "IAM Lead",
            "status": "implemented",
            "evidence_ids": ["EV-001"],
            "assessment": "satisfied",
            "last_reviewed": "2026-11-01"
        },
        {
            "control_id": "AU-2",
            "system_id": "SYS-PORTAL",
            "owner": "SOC Lead",
            "status": "implemented",
            "evidence_ids": [],
            "assessment": "not-tested",
            "last_reviewed": "2026-09-30"
        }
    ],
}

def validate(data: Dict[str, object]) -> List[str]:
    """Return a list of validation problems."""
    problems: List[str] = []
    systems = data.get("systems", [])
    controls = data.get("controls", [])
    if not isinstance(systems, list) or not isinstance(controls, list):
        return ["systems or controls is not a list"]

    system_ids = [s.get("system_id") for s in systems]
    if len(system_ids) != len(set(system_ids)):
        problems.append("Duplicate system identifier")
    known = set(system_ids)

    for index, control in enumerate(controls):
        label = "Control " + str(index)
        if control.get("system_id") not in known:
            problems.append(label + " references unknown system")
        if control.get("status") not in VALID_STATUS:
            problems.append(label + " has invalid status")
        if control.get("assessment") not in VALID_ASSESSMENT:
            problems.append(label + " has invalid assessment")
        if control.get("status") == "implemented" and not control.get("evidence_ids"):
            problems.append(label + " is implemented without evidence")
        if not control.get("last_reviewed"):
            problems.append(label + " has no review date")
    return problems

def missing_evidence(data: Dict[str, object]) -> List[str]:
    """Return identifiers of implemented controls without evidence."""
    return [
        c.get("control_id", "unknown") for c in data.get("controls", [])
        if c.get("status") == "implemented" and not c.get("evidence_ids")
    ]

def load(path: str) -> Dict[str, object]:
    """Load an inventory from a JSON file."""
    return json.loads(Path(path).read_text(encoding="utf-8"))

if __name__ == "__main__":
    for problem in validate(SAMPLE):
        print("PROBLEM:", problem)
    print("Missing evidence:", missing_evidence(SAMPLE))
```

Explanation:

- `VALID_STATUS` and `VALID_ASSESSMENT` define controlled vocabularies. A typo in a status becomes an error.
- `validate` checks structure, references, vocabularies, evidence presence, and review dates.
- `missing_evidence` is a focused query that managers often need.
- `load` reads a file for real use. The `__main__` block uses the embedded sample.

Execution: `python inventory_check.py`. To use a file, call `load("inventory.json")`.

Expected output format: problem lines followed by a list of controls with missing evidence. The sample should report one implemented control with no evidence. The output is illustrative and was not executed.

Error handling: malformed JSON raises `json.JSONDecodeError`. A missing file raises `FileNotFoundError`. A production tool should report both clearly.

Security considerations: the file contains internal security status. Restrict permissions and do not place secrets in it.

Limitations: the validator does not check evidence quality, date realism, or control applicability.

Testing method: test a clean inventory, a duplicate system identifier, an invalid status, and an implemented control with no evidence.

## Query examples

Common questions can be answered with small changes to the script.

Which controls are owned by one person? Filter the control list by the owner field.

Which controls are partial? Filter by status.

Which systems have high impact? Filter the system list by impact level.

Which controls were reviewed before a given date? Compare the review date string to a cutoff. This works because the sample uses ISO formatted dates.

## Common mistakes

The first mistake is storing one control record without a system identifier. Status and evidence differ between systems.

The second mistake is using free-text status values. One team writes "implemented" and another writes "Implemented". Validation fails or reports false gaps.

The third mistake is storing evidence as a single string when several pieces exist.

The fourth mistake is omitting the source framework revision. A record from an old revision becomes ambiguous.

The fifth mistake is editing the JSON by hand without validation. A single missing comma breaks the file.

## Advanced considerations

### OSCAL alignment

Official OSCAL JSON carries control definitions, implementation statements, and assessment results in a defined schema. An organization that needs interoperability should use OSCAL rather than a custom format. A custom inventory can reference OSCAL identifiers.

### Versioning

Store the inventory in version control. Each change should record the author and reason. The `generated_on` field should match the version tag.

### Automation sources

Inventory data can be populated from configuration databases, identity platforms, and assessment tools. Automation reduces errors, but every automated field needs an owner who validates it.

### Privacy and access

An inventory reveals weaknesses. Access should be limited to people who need it. Do not publish it on a shared drive open to everyone.

## Schema evolution and compatibility

An inventory schema will change over time. A new field may be needed when a question arises that the current data cannot answer. The change should be controlled.

Keep a schema version field in the inventory. The example uses `inventory_version`. When a field is added, increment the version and record the change.

Add fields rather than renaming them. A rename breaks every script that reads the old name. If a name must change, support both for a transition period.

Do not remove a field without checking all consumers. A script that expects a missing field may fail silently or produce wrong results.

Validate old files after schema changes. A validator can support more than one version by branching on the version field.

Document the meaning of each field. A field named `status` is ambiguous unless the allowed values are listed. Controlled vocabularies should be part of the schema documentation.

Record the source framework revision. A control identifier means different things in different revisions. The inventory should state which catalog was used.

Keep the schema small. Every added field must be maintained. Add a field only when a decision depends on it.

## Query patterns for common questions

The value of structured data is in the questions it answers quickly. The following patterns are useful.

Find all controls for one system. Filter the controls list by system identifier. This shows the system's control set.

Find all controls owned by one person. Filter by owner. This supports workload reviews when someone leaves.

Find implemented controls without evidence. Filter by status and an empty evidence list. This is the most common data quality issue.

Find controls with a partial assessment. Filter by assessment value. These are candidates for follow-up testing.

Find systems with a given impact level. Filter the systems list. This supports baseline comparison.

Find records not reviewed within a period. Compare the review date to a cutoff. ISO formatted dates make string comparison reliable.

Find a control across all systems. Filter by control identifier. This shows whether implementation differs between systems.

Each query should produce a short report with identifiers and a count. A report without identifiers cannot be acted upon.

## Integrating with assessment and mapping data

An inventory is most useful when connected to other artifacts.

The assessment report in [[40-Example-Security-Assessment-Report]] provides findings. A finding should reference a control identifier that exists in the inventory. Validation should catch a finding that references an unknown control.

The mapping data in [[38-Compliance-Mapping-Script]] provides requirement relationships. A mapped control should exist in the inventory. A mapping that references an unknown control indicates a data error.

The control matrix in [[35-Security-Control-Matrix]] can be generated from the inventory. The inventory holds the structured fields. The matrix presents them in a form people read.

The risk register in [[20-SP-800-30-Risk-Assessments]] links residual risk to controls. A risk that depends on a control should reference its identifier.

Cross-artifact validation is powerful. A single script can check that every identifier used in a finding, mapping, or risk record exists in the inventory. This catches typos that would otherwise create false gaps.

> [!note]+
>
> Interoperability. OSCAL provides official structured formats for control data. An organization that needs to exchange data with other tools should evaluate OSCAL rather than inventing a custom schema. The simple inventory in this note is for learning.

## Questions reviewers ask about an inventory

A reviewer examining a control inventory will ask the following questions.

Which catalog revision does the inventory reference? The answer should be in the header.

When was the inventory generated? The answer should be a recent date.

How are duplicate system identifiers prevented? The answer should describe validation.

How are status values controlled? The answer should list the allowed values.

Can an implemented control exist without evidence? The answer should be no, enforced by validation.

How does the inventory relate to the system security plan? The answer should describe a link, not duplication.

A structured inventory that answers these questions saves substantial effort during assessment.

## Checklist before an inventory is published

Confirm the schema version and generation date. Confirm the source framework revision. Confirm system identifiers are unique. Confirm every control references an existing system. Confirm status and assessment values are from the approved lists. Confirm implemented controls have evidence. Confirm every record has a review date.

Confirm the validator passes. Confirm access to the file is restricted because it reveals internal status. Confirm the inventory agrees with the system security plan.

The example schema is deliberately small. Production programs that need to exchange control data should evaluate OSCAL. A custom schema is acceptable only when its fields and vocabularies are documented and validated.

Remember that structured data does not create truth. A validator can confirm that fields are present. Only an assessor can confirm that the status they describe is real.

A closing warning: an inventory is a snapshot. A control marked implemented today may be changed tomorrow. The review date and the version field exist to remind readers that the data has a lifespan. A program that updates the inventory only before an audit has missed the point.

One more practical point: export a human-readable view from the inventory on a regular basis. A structured file is excellent for tools and poor for a quick conversation. A simple generated table keeps people involved in review.

## Summary

A JSON control inventory stores structured control status, ownership, evidence, and assessment data. A small schema with controlled vocabularies and validation rules supports automation without sacrificing clarity. The example in this note is simplified; production programs that need interoperability should use OSCAL.

## References

- [NIST Open Security Controls Assessment Language](https://pages.nist.gov/OSCAL/) — NIST. Accessed 2026-11-27.
- [NIST OSCAL content repository](https://github.com/usnistgov/oscal-content/tree/v1.4.0/src/nist.gov/SP800-53) — NIST GitHub. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST CSRC. Accessed 2026-11-27.
- [JSON official documentation](https://www.json.org/json-en.html) — JSON.org. Accessed 2026-11-27.
