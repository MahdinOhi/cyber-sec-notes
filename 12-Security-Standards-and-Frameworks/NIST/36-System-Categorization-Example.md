---
title: NIST System Categorization Example
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - fips-199
  - categorization
  - worked-example
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/fips/199/final
---

# NIST System Categorization Example

> [!info]+ Key idea
>
> This note walks through a complete FIPS 199 categorization for a fictional system. It shows how information types, security objectives, impact levels, and a defined boundary produce a system categorization and a control baseline.

## Introduction

Categorization is easy to describe and difficult to do well. The rules are short. The hard part is applying them honestly to a real system with mixed information and competing stakeholders.

This note presents a worked example for Northwind Labs, a fictional organization. All data is synthetic. The example is educational and does not create an authorized categorization for any real system.

The standards behind the example are FIPS 199 and FIPS 200, explained in [[32-FIPS-199-and-FIPS-200]]. The categorization feeds the Categorize step of the Risk Management Framework in [[21-SP-800-37-RMF]].

> [!note]+ Why a worked example matters
>
> A person can memorize the three impact levels and still assign them inconsistently. A worked example shows where judgment enters and what a reviewer will ask.

## Step 1. Describe the system and its boundary

The first task is to define what is being categorized. Northwind Labs operates a customer portal named Northwind Portal. The portal lets customers view orders, download invoices, and submit support requests.

The system boundary includes the following components.

- The public web application and its application programming interface.
- The application server and its configuration files.
- The customer database and its backups.
- The authentication service used only by the portal.
- The log collector that receives portal audit records.
- The network devices that connect these components inside the boundary.

The boundary excludes the corporate email system, the human resources database, and the general corporate identity platform. Those systems are separate or shared systems with their own categorization.

The boundary should be documented with a diagram and a component list. A reviewer needs to understand why a component is inside or outside.

## Step 2. Identify information types

Within the boundary, Northwind Labs identifies four information types.

Customer account data includes names, contact details, and account identifiers. Invoice data includes purchase amounts and transaction history. Support ticket data includes customer messages and attachments. Authentication data includes passwords or derived credentials and multifactor settings.

Each information type should have an owner. The owner is the person who can explain the value of the information and the harm from losing confidentiality, integrity, or availability.

## Step 3. Assess impact for each objective

For each information type, the team assesses the potential impact of a loss of confidentiality, integrity, or availability. The standard levels are low, moderate, and high.

The table below records the fictional assessment with rationale.

| Information type | Confidentiality | Integrity | Availability | Rationale summary |
|---|---|---|---|---|
| Customer account data | Moderate | Moderate | Moderate | Exposure harms customers and the organization; inaccurate records cause service errors; outage blocks access |
| Invoice data | Moderate | High | Moderate | Incorrect invoices cause financial and legal harm; exposure is moderate |
| Support ticket data | Low | Moderate | Low | Useful but limited sensitivity; incorrect content can mislead support |
| Authentication data | High | High | Moderate | Exposure enables account takeover; alteration undermines all access decisions |

The rationale is more important than the label. A reviewer will ask why invoice integrity is high while invoice confidentiality is moderate. The team explains that an altered invoice can cause incorrect payment and dispute, while invoice details are already known to both parties.

Authentication data receives high confidentiality and high integrity. Exposure of credentials enables account takeover. Alteration of authentication settings can grant unauthorized access.

Availability is moderate for most types. An outage causes customer inconvenience and lost orders but not a severe safety impact. In a different organization, an outage might be high impact.

> [!warning]+ The highest value wins
>
> The system categorization uses the highest impact value across all information types and objectives. One high value makes the system high impact. A team cannot average the values or discard an inconvenient high rating.

## Step 4. Determine the system categorization

The highest value in the table is high. The system categorization for Northwind Portal is therefore high impact.

This result may surprise a team that thinks of a customer portal as ordinary. It shows why categorization must be evidence based. The presence of authentication data with high confidentiality and integrity drives the result.

An alternative design could change the categorization. If authentication were moved to a separate shared service outside the boundary, the portal might become moderate impact. That change would require a new boundary, a new categorization, and an assessment of the shared service.

## Step 5. Link categorization to control baseline

Under the Risk Management Framework, the impact level informs the initial control baseline. A high-impact system starts from the high baseline in SP 800-53. The team then tailors the baseline.

Tailoring in this example includes the following decisions.

- Select organization-defined parameter values for session timeout and audit retention.
- Add controls for authentication assurance because the portal handles credentials.
- Remove a control that applies only to mobile device management because the portal has no managed mobile fleet. The rationale is recorded.
- Add a control for web application firewall logging because the portal is internet facing.

Tailoring decisions are recorded in the system security plan. The record must show who approved each decision.

## Categorization workflow

The diagram shows the flow from system description to approved baseline.

```mermaid
flowchart TD
  A["Define system boundary"] --> B["Identify information types"]
  B --> C["Assign impact per objective"]
  C --> D["Record rationale"]
  D --> E["Select highest impact value"]
  E --> F["Obtain approval"]
  F --> G["Choose initial baseline"]
  G --> H["Tailor with rationale"]
```

Each arrow represents a documented step. A reviewer should be able to follow the chain from baseline back to an information type and its rationale.

## Python categorization worksheet

The script below builds a categorization worksheet from synthetic records. It applies the high-water mark rule and reports missing rationale.

Purpose: demonstrate a repeatable worksheet with built-in checks.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `categorization_worksheet.py`.

```python
# categorization_worksheet.py
# Illustrative FIPS 199 style worksheet. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List

LEVELS = {"low": 0, "moderate": 1, "high": 2}
NAMES = {value: key for key, value in LEVELS.items()}

@dataclass
class InfoType:
    name: str
    confidentiality: str
    integrity: str
    availability: str
    rationale: str

def categorize(types: List[InfoType]) -> str:
    """Return the highest impact value across the worksheet."""
    if not types:
        raise ValueError("Worksheet has no information types")
    highest = -1
    for item in types:
        for value in (item.confidentiality, item.integrity, item.availability):
            if value not in LEVELS:
                raise ValueError("Unknown impact level for " + item.name)
            highest = max(highest, LEVELS[value])
    return NAMES[highest]

def missing_rationale(types: List[InfoType]) -> List[str]:
    """Return names of information types without rationale."""
    return [item.name for item in types if not item.rationale.strip()]

def per_type_summary(types: List[InfoType]) -> Dict[str, str]:
    """Return the highest impact value for each information type."""
    result: Dict[str, str] = {}
    for item in types:
        values = [LEVELS[item.confidentiality], LEVELS[item.integrity], LEVELS[item.availability]]
        result[item.name] = NAMES[max(values)]
    return result

if __name__ == "__main__":
    sample = [
        InfoType("Customer account data", "moderate", "moderate", "moderate", "Customer harm and service errors"),
        InfoType("Invoice data", "moderate", "high", "moderate", "Incorrect invoices cause financial harm"),
        InfoType("Support tickets", "low", "moderate", "low", "Limited sensitivity"),
        InfoType("Authentication data", "high", "high", "moderate", "Credential exposure enables takeover"),
    ]
    print("System impact:", categorize(sample))
    print("Per type:", per_type_summary(sample))
    print("Missing rationale:", missing_rationale(sample))
```

Explanation:

- `LEVELS` and `NAMES` map impact words to order and back.
- `InfoType` includes a rationale field. A categorization without rationale is not defensible.
- `categorize` applies the high-water mark rule.
- `missing_rationale` finds rows that need work before approval.
- `per_type_summary` shows the highest value for each information type, which helps reviewers see what drives the result.

Execution: `python categorization_worksheet.py`.

Expected output format: a system impact line, a per-type dictionary, and a missing rationale list. The output is illustrative and was not executed.

Error handling: empty input and unknown levels raise `ValueError`.

Security considerations: the script uses in-memory synthetic data. Real categorization data may describe sensitive systems.

Limitations: the script cannot judge whether an impact level or rationale is correct.

Testing method: test a single low type, a mixed set with one high value, and a row with blank rationale.

## Common mistakes

The first mistake is categorizing a system by its technology. A web server is not inherently high impact. The information it handles determines impact.

The second mistake is averaging impact values. The standard uses the highest value.

The third mistake is omitting rationale. A reviewer cannot evaluate a label without reasoning.

The fourth mistake is changing the boundary after categorization to avoid a high result. That is a governance failure, not a technical solution.

The fifth mistake is treating categorization as a one-time task. A new information type can change the result.

## Advanced considerations

### Aggregation

Combining information can raise impact. Individually low records may become high impact when assembled into a complete profile. The team should consider the data as it exists in the system, not only as isolated fields.

### Shared services

A system may depend on shared services that are outside its boundary. Those services need their own categorization. The relationship should be documented so that assessment can verify inherited controls.

### Privacy

A system may have a high privacy risk even when its FIPS 199 categorization is moderate. Privacy controls in SP 800-53 Revision 5 help address that gap. The categorization process should involve privacy staff.

### Approval

Categorization should be approved by an authorized official. The approval record should name the approver, the date, and the resulting impact level.

## Alternative categorizations and sensitivity analysis

A categorization depends on the boundary and the information types. Changing either can change the result. A good exercise is to test how sensitive the result is to those choices.

In the Northwind Portal example, the high impact comes from authentication data. If the authentication service were a shared service outside the boundary, the portal might be moderate. The shared service would then need its own high categorization. The total risk would not disappear. It would move to a different system.

If support ticket data were removed from the boundary, the result would not change. That information type was low to moderate. Removing it would not be a useful way to reduce the categorization.

If invoice integrity were rated moderate instead of high, the result would still be high because authentication data remains high. This shows why the high-water mark is robust to small changes in other values.

If authentication data were rated moderate for confidentiality, the result might become moderate, depending on integrity. That would require a strong justification. Credential exposure usually enables unauthorized access, so a moderate rating would be hard to defend.

Sensitivity analysis is not a way to find a preferred answer. It is a way to understand which assumptions drive the result. The assumptions that matter most deserve the most careful review.

> [!warning]+ Boundary manipulation
>
> Moving a component out of the boundary solely to lower the impact level is a governance failure. The component still exists and still affects risk. It must be categorized and protected somewhere.

## Documenting the categorization decision

The categorization record should be complete enough for a reviewer who was not present.

It should include the system description and boundary diagram. It should list the information types with their owners. It should show the impact values for all three objectives with a rationale for each.

It should state the aggregation rule. In this example, the highest value becomes the system impact. That rule should be written, not assumed.

It should name the approver and the date. Approval is meaningful only when the approver has authority.

It should record dissenting views. If an information owner disagreed with an impact value, the disagreement should be documented and resolved.

It should state the review trigger. A new information type, a new connection, or a significant change should trigger a new review.

It should link to the resulting baseline and tailoring decisions. The chain from information value to control selection should be visible.

## Reviewer questions for a categorization

A reviewer examining a categorization will ask the following questions.

Which information types are in scope? The answer should be a list with owners.

Why is confidentiality high for this type? The answer should describe harm.

Why is availability only moderate? The answer should explain tolerable outage duration.

What is the system boundary, and who approved it? The answer should include a diagram and a name.

How was the system impact derived? The answer should show the high-water mark.

When will the categorization be reviewed? The answer should name a trigger or a date.

A categorization that answers these questions is defensible. One that only states "high" without rationale is not.

## Teaching points to remember

This example illustrates several lessons.

Categorization is about information, not hardware. A powerful server may support low-impact data. A small database may hold high-impact data.

Multiple objectives must be considered. Availability is often overlooked. For operational systems it may be the highest value.

One high value sets the system level. Averaging is not allowed.

Rationale is the most important part of the worksheet. A number without a reason cannot be reviewed.

The boundary drives everything. Define it before assigning values.

Categorization is not static. New information types and new connections change the result.

Approval matters. A categorization produced by a single analyst without review does not support an authorization decision.

## Checklist before approval

Confirm the boundary is documented. Confirm each information type has an owner. Confirm all three impact values have rationale. Confirm the high-water mark was applied. Confirm the approver is named. Confirm the baseline follows from the result. Confirm tailoring decisions are recorded.

Remember that the numbers in this example are illustrative. A real categorization depends on real information owners and real harm analysis.

## Summary

This worked example categorizes a fictional customer portal as high impact because its authentication data has high confidentiality and integrity impact. The process defines a boundary, identifies information types, assigns impact values with rationale, applies the high-water mark rule, obtains approval, and selects a baseline for tailoring. The artifacts produced are a boundary diagram, an impact worksheet, an approval record, and a tailored control set.

## References

- [NIST FIPS 199, Standards for Security Categorization of Federal Information and Information Systems](https://csrc.nist.gov/pubs/fips/199/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST FIPS 200, Minimum Security Requirements for Federal Information and Information Systems](https://csrc.nist.gov/pubs/fips/200/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-60 Vol. 1 Rev. 1, Guide for Mapping Types of Information and Information Systems to Security Categories](https://csrc.nist.gov/pubs/sp/800/60/v1/r1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
