---
title: NIST SP 800-53 Security Controls
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp-800-53
  - security-controls
  - oscal
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# NIST SP 800-53 Security Controls

> [!info]+ Key idea
>
> NIST SP 800-53 Revision 5 is the catalog of security and privacy controls used to protect federal information systems and organizations. It provides a common vocabulary of controls that can be selected, tailored, implemented, and assessed through the Risk Management Framework.

> [!important]+ Verified publication status
>
> The current final publication is SP 800-53 Revision 5, published September 2020 and including updates as of December 10, 2020. NIST CSRC also records a minor release, SP 800-53 Release 5.2.0, issued August 27, 2025. No later final revision was listed on the CSRC page accessed 2026-11-27.

## Introduction

A control is a specific safeguard or countermeasure. It can be a technical setting, a management process, or an operational procedure. Organizations need a shared list of controls so that they can describe their defenses consistently and compare their coverage.

SP 800-53 provides that list. Its full title is *Security and Privacy Controls for Information Systems and Organizations*. Revision 5 merged security controls and privacy controls into a single catalog. Earlier revisions kept privacy controls in a separate appendix.

The catalog is not a checklist that every organization must complete. It is a menu. An organization selects controls based on the impact level of its systems, the threats it faces, legal obligations, and its risk appetite. The Risk Management Framework provides the process for making those selections, as described in [[21-SP-800-37-RMF]].

This note explains the publication as a catalog: how controls are organized, what information each control contains, how baselines and tailoring work, and how the catalog is represented in machine-readable form. The control families themselves are surveyed in [[17-SP-800-53-Control-Families]], and baseline tailoring is covered in [[18-SP-800-53-Baselines-and-Tailoring]]. This note focuses on catalog structure and use so that those notes are not duplicated.

## Why a control catalog exists

Without a catalog, every organization invents its own control names. One team's "access control" might be another team's "logical access policy." Mapping between programs becomes guesswork. Audits become arguments about terminology.

A catalog fixes the vocabulary. When a security plan lists AC-2, every assessor knows which control is meant. When a tool exports control identifiers, another tool can import them. When two frameworks are compared, the comparison starts from stable identifiers.

A catalog also separates what must be achieved from how it is achieved. AC-2, Account Management, states an objective. The organization decides whether to use a directory service, a manual approval process, or an automated identity platform. That separation makes the catalog usable across very different environments.

> [!note]+ Guidance versus requirement
>
> SP 800-53 is a guideline for federal agencies. It becomes mandatory when an agency adopts it through policy or contract. The publication itself does not create law. A control statement must be read together with the organization's applicable requirements.

## Structure of the catalog

The catalog groups controls into families. A family is a set of related controls that share a security objective. Each control has a stable identifier made of a family prefix and a number. An enhancement adds specificity to a base control and is identified with a number in parentheses.

For example, AC-2 is the base control for account management. AC-2(1) is an enhancement that adds automated system account management. The prefix AC identifies the Access Control family. The number 2 identifies the control within that family.

Enhancements are not separate controls to be selected independently. They are additional statements that apply only when the base control is selected. An organization selects a base control and then chooses which enhancements are needed.

The families recorded on the CSRC page for Revision 5 are:

| Prefix | Family |
|---|---|
| AC | Access Control |
| AT | Awareness and Training |
| AU | Audit and Accountability |
| CA | Assessment, Authorization and Monitoring |
| CM | Configuration Management |
| CP | Contingency Planning |
| IA | Identification and Authentication |
| IR | Incident Response |
| MA | Maintenance |
| MP | Media Protection |
| PE | Physical and Environmental Protection |
| PL | Planning |
| PM | Program Management |
| PS | Personnel Security |
| PT | PII Processing and Transparency |
| RA | Risk Assessment |
| SA | System and Services Acquisition |
| SC | System and Communications Protection |
| SI | System and Information Integrity |
| SR | Supply Chain Risk Management |

The presence of PT and SR shows how Revision 5 changed the catalog. PT covers transparency and processing of personally identifiable information. SR covers supply chain risk. Both reflect modern concerns that were less prominent in earlier revisions.

## What is inside a control

Each control entry contains several parts. Understanding these parts helps an assessor build accurate test procedures.

The control statement is the normative text. It describes what the organization shall do. Implementation guidance translates the statement into practical steps.

The discussion explains the purpose of the control and why it matters. It often describes threat scenarios and implementation considerations. The discussion is informative, not normative.

Related controls link the control to other controls in the catalog. These links help an organization avoid duplicating effort and reveal dependencies. For example, an incident response control relates to audit controls because investigation depends on logs.

References point to external sources such as other NIST publications or standards. They provide additional context. They do not add requirements.

Parameters are organization-defined values. A control might require that sessions terminate after a defined period of inactivity. The organization must choose the period and document it. These values are called organization-defined parameters, often shortened to ODPs. Unset ODPs are a common audit finding because the control cannot be implemented without a concrete value.

## Functionality and assurance

Revision 5 describes two perspectives on controls. The functionality perspective concerns the strength of the mechanism. A password policy that requires long unique passwords is stronger than one that requires six characters. The assurance perspective concerns the confidence that the control works as intended. Testing, evidence, and independent assessment increase assurance.

An organization can have strong functionality and weak assurance. A firewall may be configured correctly but never reviewed. It can also have weak functionality and strong assurance. A short password requirement can be measured perfectly and still be a poor control. Both perspectives matter.

This distinction explains why documentation is not the same as security. A well-written procedure with no operating evidence provides little assurance.

## Baselines and tailoring

A baseline is a pre-selected set of controls associated with an impact level. SP 800-53 provides baselines for low, moderate, and high impact systems. The impact level comes from FIPS 199 categorization, which is explained in [[32-FIPS-199-and-FIPS-200]].

A baseline is a starting point, not a final answer. Tailoring adjusts the baseline to the organization. Tailoring has three activities.

Scoping removes controls that are not applicable. A control might be irrelevant because the system does not have the feature in question. The rationale must explain why removal does not increase risk.

Parameter selection fills in organization-defined values. The chosen values should reflect the system's risk and operational needs.

Compensating controls replace a baseline control with an alternative. The alternative must provide equivalent protection. The rationale must be reviewed and approved.

Adding controls is also part of tailoring. An organization may face a threat that the baseline does not address adequately.

> [!warning]+ Tailoring is not a shortcut
>
> Removing controls to reduce work undermines the authorization decision. An assessor will examine the rationale. A defensible rationale names the specific reason the control does not apply and shows that the risk remains acceptable.

## Machine-readable representation

NIST provides the Revision 5 catalog in Open Security Controls Assessment Language, commonly shortened to OSCAL, formats. OSCAL is a set of structured data formats for controls, system plans, and assessment results. The official repository includes JSON, XML, and YAML versions.

A simplified control record in JSON might look like this. The example is illustrative and uses synthetic parameter values.

```json
{
  "control-id": "AC-2",
  "title": "Account Management",
  "class": "SP800-53",
  "params": [
    {
      "id": "ac-2_odp",
      "label": "Define account types subject to account management"
    }
  ],
  "parts": [
    {
      "name": "statement",
      "prose": "Define and document the types of accounts allowed and prohibit other account types."
    },
    {
      "name": "discussion",
      "prose": "Account management includes identifying account types and authorizing each account."
    }
  ]
}
```

Explanation of the example:

- `control-id` carries the stable identifier used across tools.
- `title` is the human-readable name.
- `params` holds organization-defined parameters that the organization must fill in.
- `parts` separates the normative statement from informative discussion. Software can retrieve only the statement when generating a plan.

This snippet is a teaching example, not a copy of an official OSCAL file. The authoritative data is available from the NIST OSCAL content repository linked in the References.

## Python catalog parsing example

The script below reads a local JSON file containing control records and reports missing parameters. It uses synthetic data.

Purpose: show how automation can find incomplete control definitions before implementation begins.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save the script as `check_controls.py`. Create a local `controls.json` file using the structure above, or use the embedded sample.

```python
# check_controls.py
# Illustrative control catalog check. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

import json
from typing import Any, Dict, List

SAMPLE = [
    {
        "control-id": "AC-2",
        "title": "Account Management",
        "params": [{"id": "ac-2_odp", "label": "Account types"}],
        "parts": [{"name": "statement", "prose": "Define account types."}]
    },
    {
        "control-id": "AU-2",
        "title": "Event Auditing",
        "params": [],
        "parts": [{"name": "statement", "prose": "Determine audited events."}]
    }
]

def find_controls_without_params(controls: List[Dict[str, Any]]) -> List[str]:
    """Return identifiers of controls that define no parameters."""
    return [c["control-id"] for c in controls if not c.get("params")]

def load_controls(path: str) -> List[Dict[str, Any]]:
    """Load a control list from a JSON file."""
    with open(path, "r", encoding="utf-8") as handle:
        data = json.load(handle)
    if not isinstance(data, list):
        raise ValueError("Expected a JSON list of control records")
    return data

if __name__ == "__main__":
    print("No parameters:", find_controls_without_params(SAMPLE))
```

Explanation:

- `SAMPLE` holds two synthetic control records. One has a parameter and one does not.
- `find_controls_without_params` returns identifiers where the parameter list is empty. In a real catalog, some controls legitimately have no parameters. The function is a starting point, not a final rule.
- `load_controls` reads a file and validates that the top-level value is a list. This prevents confusing a catalog object with a control list.
- The `__main__` block uses the embedded sample so the script runs without external files.

Execution: `python check_controls.py`. To use a real file, replace the sample call with `load_controls("controls.json")`.

Expected output format: a line containing `No parameters:` followed by a list of identifiers. The output is illustrative and was not executed.

Error handling: malformed JSON raises a `json.JSONDecodeError`. A missing file raises `FileNotFoundError`. A production script should report both with a clear message.

Security considerations: the script opens a local file and never contacts a network. Validate the file path if the script accepts user input.

Limitations: the script does not check whether parameters were assigned values in a system plan. It only checks whether parameters are defined in the catalog.

Testing method: pass an empty list, a list where every control has parameters, and a malformed JSON file.

## Common mistakes

The first mistake is treating the catalog as a checklist. Selecting every control produces an unmanageable program. The catalog is a menu organized by risk.

The second mistake is ignoring parameters. A control statement with an unset organization-defined value cannot be assessed consistently.

The third mistake is assuming that mapping tables prove equivalence. NIST explicitly warns that mappings and crosswalks are not always one-to-one and that relationship analysis can be subjective. A mapping from SP 800-53 to another framework is a starting point for analysis, not proof of identical coverage.

The fourth mistake is copying control text into a plan without documenting how it is implemented. A plan needs implementation detail and evidence references.

The fifth mistake is using an old revision. Revision 4 remains available on CSRC but has been superseded by Revision 5. Always confirm the current revision before starting work. [[33-Publication-Status-Register]] records the verified status.

## Advanced considerations

### Overlays

An overlay is a set of controls and parameters tailored for a specific environment or mission. NIST and other organizations publish overlays for contexts such as industrial control systems. An overlay does not replace the catalog. It refines the selection for a particular use case.

### Privacy integration

Revision 5 integrates privacy controls into the main catalog. This change means a single control selection process covers both security and privacy objectives. The PT family supports transparency about data processing. Organizations that process personally identifiable information should involve privacy professionals during tailoring.

### Supply chain focus

The SR family addresses supply chain risk management. It reflects the fact that a system can be compromised through a supplier rather than a direct attack. Controls in this family support vendor due diligence, provenance tracking, and protection of delivered components.

### Automation and evidence

OSCAL enables automated generation of assessment plans and results. Automation reduces transcription errors. It does not replace assessor judgment. An automated tool can report that a control has evidence attached. It cannot decide whether the evidence is convincing.

## Historical development and revision changes

The control catalog has evolved through several revisions. Understanding that history explains why some controls look the way they do.

Early versions of SP 800-53 were tied closely to FIPS 200 minimum requirements and to the certification and accreditation process. Controls were organized into families that mirrored federal security programs. Privacy controls were maintained separately in an appendix.

Revision 4 added a stronger emphasis on assurance and on the relationship between functionality and assurance. It also introduced a clearer treatment of control enhancements. Many organizations still have well-written procedures built around Revision 4 identifiers. Those procedures need review because the catalog changed.

Revision 5 merged security and privacy controls into a single catalog. That was a major structural change. The PII Processing and Transparency family was added. Supply chain risk management received its own family. The baseline structure was updated.

The CSRC page for Revision 5 contains a document history that records the final publication in September 2020 and updates as of December 10, 2020. It also records the Release 5.2.0 minor release from August 27, 2025. That release added specific controls and enhancements and made changes to discussions and related controls. A minor release is not a new revision. Teams should check the release notes before claiming that a control identifier is new or unchanged.

NIST also publishes comparison workbooks and mapping files. These help organizations understand changes between revisions and relationships to other frameworks. They are supplements. The catalog remains the authoritative source.

> [!note]+ Version discipline
>
> Write the revision on every control selection record. A control identifier without a revision is ambiguous. AC-2 in Revision 4 and AC-2 in Revision 5 may differ in discussion and parameters.

## Control identifiers, enhancements, and parameters in depth

Stable identifiers are the foundation of automation. A control identifier has three parts. The prefix identifies the family. The number identifies the control. An optional parenthesized number identifies an enhancement.

Consider AC-2(1). AC is the Access Control family. 2 is the base control. (1) is the first enhancement. The enhancement is not meaningful without the base control. A selection record that lists AC-2(1) but not AC-2 is incomplete.

Enhancements add specificity. An organization selects them when the base control alone does not adequately address risk. A high-impact system typically selects more enhancements than a low-impact system.

Parameters are different from enhancements. A parameter is a value the organization must choose. It is not optional. A control statement that requires a defined time period cannot be implemented until the organization chooses one. Parameters are recorded in the system security plan and should be consistent with organizational policy.

The three elements interact. A base control may be selected. Enhancements may be added. Parameters must then be resolved. Only after all three are settled can an assessor write a test procedure. An assessor who is told to "check AC-2" without knowing the selected enhancements and parameter values cannot produce a repeatable result.

A useful implementation record therefore contains the following fields: control identifier, selected enhancements, resolved parameters, implementation statement, evidence identifiers, and responsible owner. Adding these fields to a spreadsheet prevents most assessment ambiguity.

## Selecting controls in practice

Selection begins with the impact level from FIPS 199. That value determines the starting baseline. The baseline is a list of control identifiers, not a complete security program.

The team then reviews each control in the baseline. For each control, it asks four questions. Does the control apply to this system? Which parameters must be resolved? Are enhancements needed given the threats? Can the control be inherited from an organization-wide provider?

Inheritance deserves special attention. A control may be provided by a central identity service, a data center, or a logging platform. The system does not implement it directly. The system must still document the dependency and verify that the provider operates the control. An inherited control with no evidence from the provider is a common finding.

Adding controls is as important as removing them. A system with a public interface may need additional monitoring. A system handling regulated data may need additional transparency controls. The team records the threat or requirement that justifies each addition.

Scoping decisions remove controls that are genuinely not applicable. The record should name the condition that makes the control irrelevant. It should also state that the residual risk remains acceptable. Without that statement, a reviewer cannot tell whether the team considered the risk.

## Questions reviewers ask about a control set

Reviewers tend to focus on a small set of recurring questions.

Why was this baseline selected? The answer should trace to an approved categorization.

Which controls were removed, and why? The answer should include a specific rationale and an approver.

Which parameters were resolved, and who chose the values? The answer should point to a decision record.

Which controls are inherited, and how is the provider's performance verified? The answer should include evidence from the provider.

Which enhancements were added, and what threat do they address? The answer should reference the risk assessment.

Where is the evidence for implementation? The answer should be an evidence identifier, not a statement that evidence exists.

A control set that answers these questions is defensible. One that does not will likely require rework during assessment.

## Study path and next steps

Read this note after the RMF overview in [[21-SP-800-37-RMF]]. The catalog only makes sense when you know when controls are selected.

Next, study the families in [[17-SP-800-53-Control-Families]] and the baseline process in [[18-SP-800-53-Baselines-and-Tailoring]]. Assessment is explained in [[23-SP-800-53A-Assessments]]. The practical matrix in [[35-Security-Control-Matrix]] and the inventory in [[39-JSON-Control-Inventory]] show how control data is maintained.

A useful self-check is to decode an identifier such as AC-2(1). Name the family, the base control, and the enhancement. Explain why an enhancement cannot be selected without its base control.

A second check is to find an organization-defined parameter in a control description and explain what happens if the parameter is left unresolved. The answer should mention inconsistent implementation and assessment.

A third check is to explain why mapping to another framework does not prove equivalence. NIST warns that relationships are not always one-to-one and that analysis is subjective.

Finally, record the revision of the catalog you are using on every artifact. A control identifier without a revision is ambiguous. Confirm the current status in [[33-Publication-Status-Register]].

## Checklist before selecting controls

Use this short checklist before a control selection is approved.

Confirm the impact level has an approver and a date. Confirm the control catalog revision is written on the artifact. Confirm every selected enhancement has its base control. Confirm every organization-defined parameter has a value and an approver.

Confirm each removed control has a rationale that names the condition and states that residual risk remains acceptable. Confirm each added control names the threat or requirement it addresses. Confirm inherited controls have a named provider and evidence from that provider.

Confirm the selection matches the system security plan. A mismatch will be found during assessment.

## Summary

SP 800-53 Revision 5 is the current NIST catalog of security and privacy controls. It organizes controls into twenty families with stable identifiers and enhancements. Each control includes a statement, discussion, related controls, references, and parameters. Baselines provide starting sets by impact level, and tailoring adapts them to the organization. Machine-readable OSCAL formats support automation, but human judgment remains essential.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53B, Control Overlays](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST OSCAL content repository](https://github.com/usnistgov/oscal-content/tree/v1.4.0/src/nist.gov/SP800-53) — NIST GitHub. Accessed 2026-11-27.
- [NIST Open Security Controls Assessment Language](https://pages.nist.gov/OSCAL/) — NIST. Accessed 2026-11-27.
- [NIST CSRC Control Family topic page](https://csrc.nist.gov/Topics/Security-and-Privacy/Risk-Management/Controls) — NIST CSRC. Accessed 2026-11-27.
