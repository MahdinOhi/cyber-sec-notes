---
title: NIST FIPS 199 and FIPS 200
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - fips-199
  - fips-200
  - categorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/fips/199/final
  - https://csrc.nist.gov/pubs/fips/200/final
---

# NIST FIPS 199 and FIPS 200

> [!info]+ Key idea
>
> FIPS 199 tells an organization how to categorize information and systems by impact for confidentiality, integrity, and availability. FIPS 200 states minimum security requirements and the risk-based process for selecting controls to meet them.

> [!important]+ Verified publication status
>
> FIPS 199, *Standards for Security Categorization of Federal Information and Information Systems*, was published February 2004. FIPS 200, *Minimum Security Requirements for Federal Information and Information Systems*, was published March 2006 and supersedes SP 800-26. Neither has a later revision listed on NIST CSRC accessed 2026-11-27.

## Introduction

The Federal Information Security Management Act, commonly shortened to FISMA, tasked NIST with developing security standards for the federal government. FIPS 199 and FIPS 200 are the two standards mandated by that legislation.

They answer different questions. FIPS 199 asks how important the information and system are. FIPS 200 asks what minimum protection is required and how to choose controls.

Together they form the foundation for the Categorize and Select steps of the Risk Management Framework. SP 800-37 describes the framework in [[21-SP-800-37-RMF]]. SP 800-53 provides the control catalog used during selection in [[22-SP-800-53-Security-Controls]].

This note explains both standards in original words and does not reproduce their text. A fully worked fictional categorization appears in [[36-System-Categorization-Example]].

## FIPS 199: security categorization

Categorization is the process of assigning impact values to information and systems. It is not a technical scan and not a compliance score. It expresses the organization's level of concern if the information were compromised.

The three security objectives are confidentiality, integrity, and availability. Confidentiality concerns unauthorized disclosure. Integrity concerns unauthorized modification or destruction. Availability concerns interruption of access or use.

For each objective, the organization assigns an impact level of low, moderate, or high. The impact level reflects the potential harm to organizational operations, organizational assets, individuals, other organizations, and the nation.

The potential impact definitions can be summarized as follows. A low impact means that loss of confidentiality, integrity, or availability could be expected to have a limited adverse effect. A moderate impact means a serious adverse effect. A high impact means a severe or catastrophic adverse effect.

These words must be interpreted in context. A one-hour outage of an internal tool may be low impact. A one-hour outage of an emergency service may be high impact. The same technical event has different consequences.

The overall categorization of an information system is the highest impact value among the three objectives. This is sometimes called the high-water mark. A system with low confidentiality, high integrity, and moderate availability is a high-impact system.

### The categorization process

The publication describes a structured process.

First, identify the information types contained in the system. An information type is a category of information such as personnel records, financial data, or operational plans.

Second, determine the potential impact for each security objective for each information type. This step requires input from information owners and mission owners.

Third, determine the system impact level. The highest impact value across all information types and objectives becomes the system categorization.

Fourth, document the results and obtain approval. An authorizing official or designated representative should approve the categorization because it drives control selection.

```mermaid
flowchart TD
  A["Identify information types"] --> B["Assess confidentiality impact"]
  B --> C["Assess integrity impact"]
  C --> D["Assess availability impact"]
  D --> E["Select highest impact value"]
  E --> F["Document and approve categorization"]
  F --> G["Use impact level for control baseline"]
```

The diagram shows that the baseline comes from the approved categorization. A categorization performed after control selection is out of order and indicates a weak process.

### Aggregation considerations

Systems are composed of components and connect to other systems. Impact values can propagate. A low-impact component that processes data for a high-impact system may inherit the higher concern.

Aggregation also applies to information. A collection of individually low-impact records can become high impact when combined. An organization should consider the assembled data set, not only individual records.

> [!note]+ Boundary matters
>
> Categorization applies to an explicit system boundary. Changing the boundary can change the categorization. Define the boundary before assessing impact.

## FIPS 200: minimum security requirements

FIPS 200 establishes minimum security requirements for federal information and information systems. It also specifies a risk-based process for selecting the security controls needed to satisfy those requirements.

The standard is intentionally not a control catalog. It states what must be achieved at a high level. SP 800-53 provides the controls that can achieve it.

The minimum requirements are organized into seventeen areas. These areas include access control, awareness and training, audit and accountability, configuration management, contingency planning, identification and authentication, incident response, maintenance, media protection, physical and environmental protection, planning, personnel security, risk assessment, system and services acquisition, system and communications protection, system and information integrity, and program management.

FIPS 200 requires organizations to select controls based on risk. The process considers the categorization from FIPS 199, the applicable baseline, the specific threats, and the organization's risk tolerance. Tailoring is expected.

The standard also addresses controls that are inherited from an organization-wide program. These are called common controls. A system can inherit a control when another provider operates it and the system depends on it.

### The relationship between the two standards

The sequence is logical. FIPS 199 determines the impact level. FIPS 200 states that minimum requirements apply and that controls must be selected through a risk-based process. SP 800-53 supplies the controls. SP 800-53A supplies assessment procedures. SP 800-37 ties the steps together.

A common error is treating FIPS 200 as a list of settings. It is not. It is a standard that establishes minimum requirements and a selection process.

> [!warning]+ Federal scope
>
> FIPS 199 and FIPS 200 are federal standards. Private organizations may adopt them voluntarily or because of contract terms. Do not assume they apply universally by law.

## Python impact calculator

The script below computes a system impact level from synthetic information types. It implements the high-water mark rule.

Purpose: demonstrate consistent aggregation of impact values.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `fips199_calc.py`.

```python
# fips199_calc.py
# Illustrative FIPS 199 style impact calculation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List

LEVELS = {"low": 0, "moderate": 1, "high": 2}
NAMES = {value: key for key, value in LEVELS.items()}

@dataclass
class InformationType:
    name: str
    confidentiality: str
    integrity: str
    availability: str

def system_impact(types: List[InformationType]) -> str:
    """Return the highest impact value across all types and objectives."""
    if not types:
        raise ValueError("No information types supplied")
    highest = -1
    for item in types:
        for value in (item.confidentiality, item.integrity, item.availability):
            if value not in LEVELS:
                raise ValueError("Unknown impact level: " + value)
            highest = max(highest, LEVELS[value])
    return NAMES[highest]

if __name__ == "__main__":
    sample = [
        InformationType("Public notices", "low", "low", "low"),
        InformationType("Customer records", "moderate", "high", "moderate"),
        InformationType("Internal metrics", "low", "moderate", "low"),
    ]
    print("System impact:", system_impact(sample))
```

Explanation:

- `LEVELS` converts impact words into ordered numbers. The scale is defined once.
- `InformationType` records one information type and its three impact values.
- `system_impact` validates inputs and returns the highest value. This implements the high-water mark rule.
- The sample contains one high integrity value, so the system impact is high.

Execution: `python fips199_calc.py`.

Expected output format: one line containing `System impact:` and a level. The output is illustrative and was not executed.

Error handling: empty input and unknown levels raise `ValueError`. A production version should identify which record caused the error.

Security considerations: the script uses in-memory synthetic data. Real categorization data may be sensitive.

Limitations: the script cannot judge whether an impact value is correct. It only aggregates values supplied by people.

Testing method: test a single low information type, a mixed set, and an invalid impact value.

## Common mistakes

The first mistake is categorizing the technology rather than the information. The question is not how powerful the server is. It is what harm would follow if the information were exposed, changed, or unavailable.

The second mistake is assigning the same impact level to every system. That saves time but destroys the value of categorization.

The third mistake is forgetting availability. Teams often focus on confidentiality and integrity. For operational systems, availability may drive the highest impact.

The fourth mistake is selecting controls before categorization. That produces a baseline that does not match the risk.

The fifth mistake is treating FIPS 200 minimum requirements as the complete set of controls. Tailoring can add controls when risk requires them.

## Advanced considerations

### Impact and authorization boundary

The authorization boundary defines which components are part of the system. Categorization should cover the whole boundary. Components outside the boundary may still affect risk through connections.

### Common control inheritance

A system may inherit controls such as physical security, organization-wide logging, or centralized identity. The categorization of the system does not change because of inheritance. The control selection accounts for it.

### Privacy considerations

Privacy risk is related to but distinct from the FIPS 199 impact levels. A system may have a moderate security categorization and a significant privacy risk. SP 800-53 Revision 5 integrates privacy controls, which helps address both.

### Relation to the Cybersecurity Framework

CSF 2.0 Profiles can record outcomes that support the same objectives. A CSF Profile does not replace FIPS categorization for federal systems. See [[03-NIST-CSF-2.0-Overview]].

## The FISMA context

Both standards come from the Federal Information Security Management Act of 2002. Title III of the E-Government Act assigned NIST responsibility for developing security standards and guidelines for federal agencies.

FIPS 199 was the first standard. It answers how to categorize information and systems. FIPS 200 was the second. It answers what minimum security requirements apply and how to select controls.

The standards are different from special publications. A FIPS is a standard. Agencies are expected to follow it. A special publication is guidance unless an organization adopts it. That difference explains why categorization and minimum requirements are formal while control selection has more flexibility.

FIPS 200 supersedes SP 800-26, an older security self-assessment guide. The change shows a shift from checking controls to selecting them through a risk-based process.

Both pages carry planning notes from 2023 directing inquiries to a NIST email address. That does not indicate a revision. It shows that NIST still maintains the documents.

## Impact levels in practice

The three impact levels are easy to name and hard to apply. The following guidance is analytical and uses synthetic examples.

Low impact applies when a loss would have a limited adverse effect. An internal team site with non-sensitive schedules might be low for confidentiality. A short outage might be tolerable.

Moderate impact applies when a loss would have a serious adverse effect. Customer contact data usually fits here. An outage that blocks service for a day may be serious.

High impact applies when a loss would have severe or catastrophic consequences. Credential stores, safety-related data, and financial settlement systems often fit here.

The level is assigned per objective. A system can be low for confidentiality and high for availability. A public website that publishes already public information has low confidentiality concern. If the organization depends on it for emergency communication, availability may be high.

Impact should be tied to harm, not to the difficulty of restoring a service. A server that is easy to rebuild can still support a high-impact function.

Information owners should provide the impact values. Security staff can facilitate the process but should not invent values for data they do not own.

The high-water mark rule then produces the system impact. One high value among several information types sets the system level. Teams sometimes try to argue that a single high value is an outlier. If the data is real, it is not an outlier.

## From categorization to baseline

Categorization is not an end in itself. It determines the starting point for control selection.

A low-impact system starts from the low baseline. That baseline still includes core controls. Low impact does not mean no controls.

A moderate-impact system starts from the moderate baseline. It includes more controls and more enhancements than the low baseline.

A high-impact system starts from the high baseline. It includes the broadest set. It still requires tailoring because not every control applies to every system.

Tailoring follows categorization. The team applies scoping, resolves parameters, and adds controls for specific threats. Any tailoring decision should trace back to the impact rationale or the risk assessment.

A common sequencing error is to select controls first and categorize later. That produces a baseline that does not match the impact level. If the categorization later increases, the control set must be revisited.

Categorization should also be revisited when the system changes. A new information type can raise the impact level. A new connection can expand the boundary.

## Questions a reviewer is likely to ask

A reviewer examining a categorization and minimum requirements package will ask the following questions.

Which information types are in the system? The answer should be a list with owners.

Who assigned the impact values? The answer should name information owners.

Why is one objective higher than the others? The answer should describe harm.

How was the system impact level derived? The answer should show the high-water mark.

Which baseline was selected, and why? The answer should trace to the impact level.

Which minimum requirement areas are addressed by inherited controls? The answer should identify the providers.

A package that answers these questions is defensible. One that lists levels without rationale will require rework.

## A contrasting moderate-impact example

A second example shows how a different system produces a different result. Northwind Labs operates an internal time and attendance application.

### Information types

The application holds employee identifiers, working hours, and leave balances. It does not hold customer data, credentials, or financial settlement records.

### Impact values

Employee identifiers receive moderate confidentiality because exposure could harm individuals. Integrity receives moderate because incorrect hours affect payroll. Availability receives low because the organization can use manual time sheets for a short period.

The highest value across the three objectives is moderate. The system is therefore moderate impact.

### Baseline implications

The moderate baseline is selected. The team then tailors it. It removes a control for high-impact cryptographic protection after documenting that the data does not require that level. It adds a control for backup verification because payroll depends on the records.

### Contrast with the high-impact example

The customer portal in [[36-System-Categorization-Example]] is high impact because of authentication data. The time application is moderate because no high value is present. The difference is driven by information, not by the size of the user base or the technology stack.

Two moderate systems can still face different threats. A public-facing application may need additional monitoring even without a high categorization. Tailoring addresses that difference.

### Review trigger

The time application would be recategorized if it began storing health information or banking details for payroll. A new information type can raise the impact level. The change should be detected during normal change management.

### Minimum requirements

FIPS 200 minimum requirements still apply. The categorization affects the baseline, not the existence of requirements. The organization must select controls through a risk-based process for both systems.

This example shows why categorization should not be a single organization-wide value. Different systems hold different information and deserve different treatment.

## Categorization governance

Categorization affects control selection and authorization. It therefore needs governance.

The process should be owned by an organization-level function. A central team defines the methodology, the impact scale, and the approval workflow. Individual system owners apply the methodology to their systems.

Consistency is the reason for central ownership. Two systems holding similar data should receive similar impact values. Without a common scale, one team may rate customer data low while another rates it high. A central review catches that difference.

Information owners should provide values. They understand the harm from loss. Security staff can challenge a value that seems too low, but they should not assign it without consultation.

Approval should be recorded. The approver should be an authorizing official or a delegated representative. The record should name the system, the impact values, the date, and the approver.

Review triggers should be defined. A new information type, a new connection, a significant change in use, or an incident can invalidate a categorization. The change management process should detect these events.

Documentation should be retained. An auditor may ask what the categorization was at the time of an authorization decision. The record should make that answer possible.

Common governance problems include a methodology that exists only in a training slide, values assigned by a security team without owner input, approvals with no name, and no review after major change.

> [!note]+ Privacy review
>
> A categorization that is correct for security objectives may still miss privacy risk. Include privacy staff in the review when personally identifiable information is present.

## Study path and next steps

Read the Risk Management Framework note in [[21-SP-800-37-RMF]] to see where categorization occurs. The worked example in [[36-System-Categorization-Example]] applies these standards to a fictional portal. Risk analysis is in [[20-SP-800-30-Risk-Assessments]]. Control selection is in [[22-SP-800-53-Security-Controls]].

A useful self-check is to categorize a fictional system with three information types. Assign values for confidentiality, integrity, and availability, write a rationale for each, and apply the high-water mark rule.

A second check is to explain why the same outage can be low impact for one organization and high impact for another. The answer should refer to mission and harm, not technology.

A third check is to explain the division of responsibility between the two standards. FIPS 199 categorizes. FIPS 200 states minimum requirements and the selection process.

Finally, explain why FIPS 200 is not a control catalog. The answer should name SP 800-53 as the source of controls.

## Checklist before approval

Use this checklist before a categorization is approved.

Confirm the boundary is defined and agreed. Confirm every information type has an owner. Confirm impact values exist for all three objectives. Confirm each value has a written rationale. Confirm the high-water mark rule was applied. Confirm the approver is named and authorized.

Confirm the resulting baseline is recorded. Confirm tailoring decisions reference the impact rationale or the risk assessment. Confirm a review trigger is defined.

A categorization that fails these checks will be challenged during authorization. It is cheaper to fix the record now than to rebuild the control selection later.

## One-page recap

FIPS 199 categorizes information and systems by the potential impact of a loss of confidentiality, integrity, or availability. Values are low, moderate, or high. The highest value sets the system impact.

FIPS 200 states minimum security requirements and a risk-based process for selecting controls. It is not a control catalog. SP 800-53 supplies controls.

Categorization requires an information inventory, owner input, written rationale, approval, and a review trigger. It drives the control baseline.

Tailoring follows categorization. Scoping, parameters, and added controls all need a rationale.

Both standards are federal. Private organizations may adopt them voluntarily or by contract.

The two standards were published in 2004 and 2006. Neither has a later revision on CSRC as of 2026-11-27. Their age does not reduce their role in federal categorization and minimum requirements.

A final practical note: the impact level is a property of information and mission, not of the technology that holds it. Revisit the categorization whenever the information changes.

A closing warning: a low impact level is not a permission to ignore controls. Both standards still apply. A low system receives the low baseline, not no baseline. Tailoring may remove controls, but only with a recorded reason and an acceptable residual risk. Teams sometimes treat low impact as a way to avoid work. That interpretation is not supported by FIPS 200.

## Summary

FIPS 199 provides the standard for categorizing information and systems by the potential impact of a loss of confidentiality, integrity, or availability. FIPS 200 establishes minimum security requirements and a risk-based process for selecting controls. Together they drive the Categorize and Select steps of the Risk Management Framework. A full fictional example is provided in [[36-System-Categorization-Example]].

## References

- [NIST FIPS 199, Standards for Security Categorization of Federal Information and Information Systems](https://csrc.nist.gov/pubs/fips/199/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST FIPS 200, Minimum Security Requirements for Federal Information and Information Systems](https://csrc.nist.gov/pubs/fips/200/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-60 Volume 1, Guide for Mapping Types of Information and Information Systems to Security Categories](https://csrc.nist.gov/pubs/sp/800/60/v1/r1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST IR 7435, The Common Vulnerability Scoring System and its Applicability to Federal Agency Systems](https://csrc.nist.gov/pubs/ir/7435/final) — NIST CSRC. Accessed 2026-11-27.
