---
title: NIST Compliance Mapping Script
module: Security Standards and Frameworks
category: NIST
difficulty: advanced
tags:
  - nist
  - mapping
  - python
  - crosswalk
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# NIST Compliance Mapping Script

> [!info]+ Key idea
>
> A compliance mapping script reads structured requirement and control data and reports coverage across frameworks. It automates the bookkeeping of a crosswalk while leaving interpretation to people.

## Introduction

Organizations rarely operate under one framework. A company may need NIST SP 800-53 controls, Cybersecurity Framework 2.0 outcomes, and contractual requirements at the same time. Implementing each separately wastes effort.

A crosswalk records relationships between frameworks. It helps a team see where one control satisfies several requirements and where no overlap exists. The value is visibility, not a claim that frameworks are identical.

NIST publishes mapping material between SP 800-53 Revision 5 and other frameworks. NIST also warns that mappings and crosswalks are not always one-to-one and that relationship analysis can be subjective. That warning should guide every script in this area.

This note explains a Python mapping script using synthetic data. It builds on the control matrix in [[35-Security-Control-Matrix]] and the gap assessment in [[34-CSF-Gap-Assessment]].

> [!warning]+ No false equivalence
>
> A mapping row is an analytical assertion. It does not prove that two requirements have the same effect. Every mapping should have a rationale and a reviewer.

## Mapping principles

A sound mapping follows several rules.

Relationships are many-to-many. One control may support several requirements. One requirement may need several controls.

Direction matters. A statement that control A supports outcome B is not the same as a statement that outcome B is fully covered by control A.

Scope matters. A framework may apply to an organization while another applies to a single system. A mapping that ignores scope misleads.

Version matters. Mappings built against SP 800-53 Revision 4 should not be reused unchanged for Revision 5. Confirm the publication status in [[33-Publication-Status-Register]].

Rationale matters. A mapping without a stated reason cannot be reviewed or updated.

## Data model

The script uses three synthetic JSON data sets.

A requirement set contains requirement identifiers, framework names, and short descriptions.

A control set contains control identifiers, names, and implementation status.

A mapping set contains pairs of requirement identifiers and control identifiers with a relationship strength. Relationship strength is an analytical label defined by the organization.

The following snippet shows the mapping structure.

```json
{
  "mappings": [
    {
      "requirement_id": "REQ-AC-01",
      "control_id": "AC-2",
      "strength": "direct",
      "rationale": "Both address formal account management"
    },
    {
      "requirement_id": "REQ-AU-02",
      "control_id": "AU-2",
      "strength": "partial",
      "rationale": "Control covers event selection but not retention"
    }
  ]
}
```

Explanation of the structure:

- `requirement_id` and `control_id` form the relationship pair.
- `strength` records whether the relationship is direct or partial. The vocabulary is synthetic.
- `rationale` explains the analyst's reasoning. This field is essential for review.

## Mapping workflow

The diagram shows how data becomes a coverage report.

```mermaid
flowchart TD
  A["Load requirements"] --> B["Load controls"]
  B --> C["Load mapping assertions"]
  C --> D["Validate identifiers"]
  D --> E["Compute coverage per requirement"]
  E --> F["Find requirements with no control"]
  F --> G["Find controls with no requirement"]
  G --> H["Produce review report"]
```

The diagram includes two kinds of gaps. A requirement with no control is a coverage gap. A control with no requirement may be extra protection or may indicate that a requirement was missed.

## Python mapping script

Purpose: read synthetic requirement, control, and mapping data and produce a coverage report.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `compliance_map.py`. The script uses embedded synthetic data so no external files are required.

```python
# compliance_map.py
# Illustrative compliance mapping analysis. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List, Set

@dataclass
class Requirement:
    req_id: str
    framework: str

@dataclass
class Control:
    control_id: str
    name: str
    implemented: bool

@dataclass
class Mapping:
    req_id: str
    control_id: str
    strength: str

REQUIREMENTS = [
    Requirement("REQ-AC-01", "Internal policy"),
    Requirement("REQ-AU-02", "Contract clause 7.4"),
    Requirement("REQ-IR-01", "Regulatory rule 12"),
    Requirement("REQ-UNMAPPED", "Internal policy"),
]

CONTROLS = [
    Control("AC-2", "Account Management", True),
    Control("AU-2", "Event Auditing", True),
    Control("IR-4", "Incident Handling", False),
    Control("PM-1", "Information Security Program Plan", True),
]

MAPPINGS = [
    Mapping("REQ-AC-01", "AC-2", "direct"),
    Mapping("REQ-AU-02", "AU-2", "partial"),
    Mapping("REQ-IR-01", "IR-4", "direct"),
]

def coverage(requirements: List[Requirement], mappings: List[Mapping]) -> Dict[str, List[str]]:
    """Return control identifiers mapped to each requirement."""
    result: Dict[str, List[str]] = {}
    for req in requirements:
        result[req.req_id] = [
            m.control_id for m in mappings if m.req_id == req.req_id
        ]
    return result

def unmapped_requirements(requirements: List[Requirement], mappings: List[Mapping]) -> List[str]:
    """Return requirements with no mapped control."""
    mapped: Set[str] = {m.req_id for m in mappings}
    return [r.req_id for r in requirements if r.req_id not in mapped]

def unmapped_controls(controls: List[Control], mappings: List[Mapping]) -> List[str]:
    """Return controls with no mapped requirement."""
    mapped: Set[str] = {m.control_id for m in mappings}
    return [c.control_id for c in controls if c.control_id not in mapped]

def validate_ids(requirements: List[Requirement], controls: List[Control], mappings: List[Mapping]) -> List[str]:
    """Return mapping rows that reference unknown identifiers."""
    req_ids = {r.req_id for r in requirements}
    ctrl_ids = {c.control_id for c in controls}
    problems: List[str] = []
    for index, mapping in enumerate(mappings):
        if mapping.req_id not in req_ids:
            problems.append("Mapping " + str(index) + " has unknown requirement")
        if mapping.control_id not in ctrl_ids:
            problems.append("Mapping " + str(index) + " has unknown control")
    return problems

if __name__ == "__main__":
    print("Coverage:", coverage(REQUIREMENTS, MAPPINGS))
    print("Unmapped requirements:", unmapped_requirements(REQUIREMENTS, MAPPINGS))
    print("Unmapped controls:", unmapped_controls(CONTROLS, MAPPINGS))
    print("Identifier problems:", validate_ids(REQUIREMENTS, CONTROLS, MAPPINGS))
```

Explanation of the code:

- `Requirement`, `Control`, and `Mapping` are simple data classes. They keep the script readable.
- `coverage` returns a list of control identifiers for each requirement. An empty list is a coverage gap.
- `unmapped_requirements` finds requirements with no control. In the sample this is REQ-UNMAPPED.
- `unmapped_controls` finds controls with no requirement. In the sample this is PM-1.
- `validate_ids` catches typos in mapping data. This is important because a misspelled identifier silently creates a false gap.
- The script does not compute a compliance percentage. A percentage would hide the difference between direct and partial mappings.

Execution: `python compliance_map.py`.

Expected output format: four lines containing a coverage dictionary and three lists. The output is illustrative and was not executed.

Error handling: the functions return problem lists rather than raising. A production script should also validate strength values against an approved vocabulary.

Security considerations: the script uses in-memory synthetic data. Real mapping data may describe compliance gaps and should be access controlled.

Limitations: the script reports relationships as recorded. It cannot judge whether a mapping is correct. It also does not consider implementation status when computing coverage, although the control records contain that field.

Testing method: test with an empty mapping set, a complete mapping set, and a mapping that references an unknown identifier.

## Interpreting the output

An unmapped requirement is not automatically a failure. The requirement might be met by a process that is not represented as a control. An analyst should investigate before assigning severity.

An unmapped control is not automatically waste. It may provide defense in depth. It may also indicate that the requirement inventory is incomplete.

A partial mapping needs review. It may require an additional control to close the requirement fully.

Implementation status matters. A mapped control that is not implemented does not satisfy the requirement in practice. The script records implemented status so that a report can filter on it.

> [!note]+ Human review is mandatory
>
> This script automates bookkeeping. It does not replace the analytical work described in official NIST mapping material. Always have a qualified reviewer approve the crosswalk.

## Common mistakes

The first mistake is treating a mapping as a one-to-one equality. Frameworks organize requirements differently.

The second mistake is copying a mapping from an old revision. Control identifiers and content change between revisions.

The third mistake is ignoring unmapped controls. They may reveal missing requirements or unnecessary work.

The fourth mistake is computing a single coverage percentage. It hides which requirements are weakly covered.

The fifth mistake is leaving rationale blank. A mapping without rationale cannot be defended in an audit.

## Advanced considerations

### Relationship strength

A richer vocabulary can distinguish direct support, partial support, and informative relationship. Define the vocabulary before mapping and train reviewers to apply it consistently.

### Version control

Store mapping files in version control. A change should include the author, the date, and the reason. This supports audit questions about when a mapping changed.

### Integration with the matrix

The control matrix in [[35-Security-Control-Matrix]] holds implementation and evidence data. The mapping script supplies requirement relationships. Combining them produces a complete traceability chain.

### Automation limits

Automated tools can read official mapping spreadsheets, but they cannot interpret nuance. NIST provides mapping workbooks for SP 800-53 Revision 5. Use them as inputs, not as final answers.

## Mapping governance and version control

A mapping is an analytical claim. Like any claim, it needs an owner and a review process.

Create the mapping file under version control. Each change should include the author, the date, and a short reason. Without that history, a reviewer cannot tell why a relationship was added or removed.

Define an approval role. A mapping built by one analyst should be reviewed by another person who understands both frameworks. Approval does not make the mapping correct, but it reduces individual bias.

Record framework versions in the file header. A mapping between SP 800-53 Revision 5 and CSF 2.0 is different from a mapping built against earlier versions. A reader should not have to guess.

Define the relationship vocabulary. Direct, partial, and informative are useful labels. The vocabulary should be documented so that different analysts apply it consistently.

Set a review trigger. A new framework revision, a contract change, or an incident that reveals a gap should trigger review.

Never delete an old mapping without a note. Removing a relationship may change a coverage report. The reason should be visible.

## Interpreting coverage carefully

Coverage reports are easy to misread. A requirement with a mapped control is not necessarily satisfied.

Implementation status matters. A mapped control that is planned or partial does not meet the requirement in practice. Include status in any report that will be used for decisions.

Assessment status matters. A control that was not tested has no evidence of effectiveness. A mapped but untested control is a candidate gap.

Relationship strength matters. A partial mapping leaves part of a requirement unaddressed. A report should not count partial and direct mappings as equal.

Unmapped controls need interpretation. They may provide defense in depth. They may indicate that the requirement list is incomplete. They may also indicate unnecessary work. An analyst should investigate each case.

A single coverage percentage hides all of these details. Use counts by category instead. Report the number of requirements with no mapping, the number with partial mappings, and the number whose controls are not implemented.

Mappings should never be used to claim that one framework is equivalent to another. They show relationships, not identity.

## Extending the script safely

The example script is deliberately small. Several extensions are useful, but each adds a need for validation.

Adding implementation status requires the control data to carry status. The coverage function should then report mapped controls that are not implemented.

Adding relationship strength requires a strength vocabulary and validation. An unknown strength should be an error.

Adding evidence references requires a controlled evidence store. The script should validate that identifiers resolve.

Adding a framework version field requires validation against approved versions. A typo should not silently produce a report.

Adding report output requires a defined format. Markdown is readable by people. CSV is easier for spreadsheets. Both need stable column names.

Every extension needs a test. Use synthetic fixtures with a known expected result. Do not test against real compliance data in a training environment.

Automation should never write mappings automatically from keywords. Text similarity is not analysis. It will produce confident but wrong relationships.

## Questions reviewers ask about a mapping

A reviewer examining a crosswalk will ask the following questions.

Which framework versions are mapped? The answer should name them.

Who approved each mapping? The answer should reference a review record.

Why is this relationship direct rather than partial? The answer should point to the rationale.

How are unmapped requirements handled? The answer should show a decision, not silence.

Does the mapping account for implementation status? The answer should distinguish a designed control from an operating one.

Where is the mapping stored and versioned? The answer should point to a controlled repository.

A crosswalk that answers these questions is a useful management tool. One that consists of a spreadsheet with no rationale is a liability.

## Checklist before a crosswalk is published

Confirm that framework versions are recorded. Confirm that every mapping has a rationale. Confirm that relationship strengths use the approved vocabulary. Confirm that identifiers were validated against both data sets. Confirm that unmapped requirements and controls were reviewed by a person.

Confirm that the crosswalk is stored in version control. Confirm that a reviewer approved it. Confirm that the report distinguishes direct, partial, and missing coverage. Confirm that no claim of equivalence is made.

The script in this note is a teaching example. It is not tested against production data and should not be used as the sole basis for a compliance decision. Mapping remains an analytical task that a qualified reviewer must approve.

Remember that a mapping is a relationship, not an equality. Two frameworks can organize the same concern in different ways. A crosswalk helps a person navigate both. It does not replace an analysis of whether the underlying risk is actually controlled.

A closing warning: automation makes a crosswalk look authoritative. A clean report with validated identifiers can still contain wrong analytical claims. The script checks data structure. It does not understand either framework. Keep the reviewer in the loop.

One more practical point: store the script beside the mapping data and under version control. A mapping file and the tool that interprets it should change together. A script that reads an old schema silently produces a wrong report.

Remember that the goal is a shared understanding between frameworks, not a single combined score. A useful crosswalk leaves the reader more informed about both sides than before.

## Summary

A compliance mapping script reads requirement, control, and mapping data and reports coverage gaps. It validates identifiers and highlights unmapped requirements and controls. It does not judge whether a mapping is correct. Sound mapping requires a defined vocabulary, recorded rationale, version awareness, and human review.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST CSF and Privacy Framework to SP 800-53 Rev. 5 mappings](https://csrc.nist.gov/files/pubs/sp/800/53/r5/upd1/final/docs/csf-pf-to-sp800-53r5-mappings.xlsx) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST OSCAL](https://pages.nist.gov/OSCAL/) — NIST. Accessed 2026-11-27.
