---
title: SAQ ROC and AOC
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - validation
  - saq
  - roc
  - aoc
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - PCI SSC validation resources
---

# SAQ ROC and AOC

> [!info]+ Key idea
>
> PCI DSS validation produces evidence in defined forms: a Self-Assessment Questionnaire for eligible entities, a Report on Compliance for assessed entities, and an Attestation of Compliance that summarizes the result. The accepted method depends on the entity's role, its transaction level, and which requirements apply.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce questionnaire or report templates. Consult the official PCI SSC documents for exact forms, eligibility criteria, and current rules.

## Introduction

Compliance work ends with a question: what artifact must the organization produce? The answer is not the same for every entity. A small merchant who uses a hosted payment page submits a short questionnaire. A large service provider undergoes an onsite assessment and receives a detailed report. Both are validating the same standard, but they travel different paths.

This note explains the three artifacts that appear most often: the Self-Assessment Questionnaire (SAQ), the Report on Compliance (ROC), and the Attestation of Compliance (AOC). It explains how an entity chooses among them and how the choice follows from role, transaction volume, and applicable requirements. It connects to [[21-Cardholder-Data-Environment]] for scope, [[29-QSA-and-ASV]] for the assessors, and [[36-Compliance-Evidence-Inventory]] for the supporting evidence.

## Historical background

Payment card brands originally ran separate compliance programs with separate forms. The creation of the PCI Security Standards Council unified the standard and introduced a common set of validation documents. Self-assessment questionnaires were designed for entities with simpler environments. Onsite assessments were reserved for entities with large or complex cardholder data environments.

Over time the forms multiplied. Different SAQ types were created for different payment channels because a mail-order merchant and an e-commerce merchant face different risks. Service providers received their own forms. Version 4.0 added support for the customized approach, which changed how assessors document objective-based validation. The principle remained stable: match the validation method to the entity and the requirements that apply.

## Core concepts

- Merchant. An entity that accepts payment cards from cardholders in exchange for goods or services.
- Service provider. An entity that stores, processes, or transmits card data on behalf of other entities. A processor, gateway, or managed hosting provider is a service provider.
- Level. A category assigned by card brand programs, usually based on transaction volume or risk. Levels determine accepted validation artifacts.
- SAQ. A self-assessment questionnaire: a structured set of questions an entity answers about its own environment.
- ROC. A Report on Compliance: a detailed document completed by an assessor after testing controls.
- AOC. An Attestation of Compliance: a signed summary stating whether the entity was validated as compliant.
- QSA. A Qualified Security Assessor, an assessor authorized by the PCI SSC to perform onsite assessments.
- ISA. An Internal Security Assessor, an employee of the entity trained to perform assessments.
- Acquirer. The bank that processes payment transactions for a merchant and tracks compliance submissions.

> [!important]+ Role, level, and requirements interact
>
> Validation method depends on three things together: the entity's role in the payment ecosystem, its level under the relevant card brand program, and which PCI DSS requirements apply to its environment. Changing any one of them can change the accepted artifact. Confirm the current rules with the acquirer and official program documents.

## Why the method depends on role and requirements

Start with the entity's role. A merchant accepts cards from customers. A service provider handles card data for other organizations. The same company can be both: a retailer with its own checkout is a merchant, and a platform that processes payments for other retailers is a service provider. Each role carries different obligations and different validation documents.

Next consider the environment. A merchant who never touches card data on its own systems because a provider hosts the payment page has a small cardholder data environment. Fewer requirements apply. A merchant who stores primary account numbers in its own database faces more requirements. The scope determines which questions are relevant.

Then consider level. Card brand programs assign levels using annual transaction counts and risk criteria. Higher-volume entities generally need more rigorous validation. The acquirer tracks the entity's level and tells it what to submit.

Finally consider how requirements are met. The defined approach follows specific controls. The customized approach allows an entity to meet a requirement objective with alternative controls, documented and validated by an assessor. A customized approach generally requires assessor involvement, which affects the artifact.

The practical consequence is that no organization should guess its validation path. Determine the role, confirm the level with the acquirer, document the scope, identify applicable requirements, and then select the form.

## The Self-Assessment Questionnaire

An SAQ is a structured set of yes-or-no questions with provisions for explanations and exceptions. The entity completes it and signs an attestation. SAQs exist in several types, each aligned with a payment channel and environment.

| SAQ type | Typical environment | Card data on entity systems |
|---|---|---|
| A | Card-not-present with all payment handling outsourced to a compliant provider | No |
| A-EP | E-commerce where the merchant page can affect the security of the payment page | No full PAN, but integration code matters |
| B | Imprint or standalone dial-out terminals | No electronic storage |
| B-IP | Standalone point-of-sale terminals connected by internet protocol | No server-side storage |
| C | Payment applications connected to the internet | No card data on servers |
| C-VT | Virtual terminal entered through a browser | No electronic storage on merchant systems |
| D for merchants | All other merchant environments | Yes |
| D for service providers | Service provider environments | Yes |

The exact eligibility criteria and the current set of SAQ types belong in the official PCI SSC documents. Use the table as a mental model, not as a substitute for the current form. Selecting the wrong SAQ is a common and serious mistake.

Completing an SAQ is not a paperwork exercise. Each answer should trace to evidence. A "yes" backed by a configuration export and a review record is strong. A "yes" backed by memory is weak. Maintain the evidence register described in [[36-Compliance-Evidence-Inventory]] so each answer has a supporting artifact.

## SAQ eligibility in detail

Eligibility is about what the entity does and where card data goes. Work through the questions in order.

1. Does the entity store any cardholder data on systems it controls? If yes, the simpler forms are usually unavailable.
2. Does the entity accept cards in person, over the telephone, by mail, or over the internet? Each channel has different forms.
3. Are payment terminals standalone, or are they connected to a broader network and application environment?
4. Is the payment page hosted by the entity or by a provider? If hosted by a provider, does the entity's page include scripts or redirects that could affect it?
5. Does the entity use a virtual terminal entered through a browser?
6. Is the entity a service provider handling data for others? Service providers use a distinct form.

Answer each question with evidence. A network diagram and a data flow diagram settle most disputes. When an answer is unclear, choose the more comprehensive form rather than the shorter one. An acquirer can always require a different artifact, but submitting a form that does not match the environment creates a correction cycle.

Completing the SAQ requires honesty about exceptions. If a practice does not meet a requirement, record it and remediate it. A "yes" that hides a known gap defeats the purpose of validation and may be discovered during a breach investigation.

## The Report on Compliance

A ROC is a detailed report produced after an assessor tests controls. It records the assessor's findings for each applicable requirement, the testing performed, and the resulting status. It includes an executive summary and an attestation.

A ROC is typically required for higher-level merchants and for service providers. It is completed by a QSA or by an ISA in cases where internal assessment is accepted. The assessor interviews staff, reviews configuration, samples systems, and examines evidence. Findings that do not meet a requirement are recorded and may require remediation and a reassessment.

The ROC is not the same as a certificate. It is a report of testing at a point in time. Its value depends on the accuracy of the scope statement and the sampling. An entity that hides systems from the assessor obtains a report that does not reflect reality.

## The Attestation of Compliance

An AOC is a signed document that summarizes validation. It states the entity name, the standard version, the validation date, the validation method, and whether the entity is compliant. Separate AOC forms exist for merchants and service providers, because the attested responsibilities differ.

The AOC is what the entity usually submits to the acquirer. The ROC may be requested but is not always submitted routinely. The SAQ often includes an AOC section rather than using a separate document. This is why practitioners sometimes speak of "submitting the SAQ" when they mean submitting the SAQ with its attestation.

An AOC must be accurate. Signing an attestation that does not match reality creates contractual and legal exposure. The signer should be an authorized representative who has reviewed the underlying evidence.

## Choosing the path

```mermaid
flowchart TD
    A["Identify entity role"] --> B{"Merchant or service provider"}
    B -->|"Merchant"| C["Confirm level with acquirer"]
    B -->|"Service provider"| D["Confirm program obligations"]
    C --> E["Document CDE scope"]
    D --> E
    E --> F["Identify applicable requirements"]
    F --> G{"Eligible for self-assessment"}
    G -->|"Yes"| H["Select the matching SAQ type"]
    G -->|"No"| I["Engage an assessor for a ROC"]
    H --> J["Complete SAQ and attestation"]
    I --> K["Assessment, findings, remediation"]
    K --> L["Issue ROC and AOC"]
    J --> M["Submit AOC to acquirer"]
    L --> M
```

The diagram gives the decision sequence. Role comes first, then level, then scope, then applicable requirements, then the choice of self-assessment or assessed validation. Both paths end with an attestation submitted to the acquirer. Notice that scope and requirements precede the artifact choice; choosing a form before understanding scope leads to the wrong form.

## The assessment lifecycle

For an entity that needs a ROC, the lifecycle has several stages.

1. Scoping. Define the cardholder data environment and identify applicable requirements.
2. Readiness. Perform a gap assessment and remediate obvious issues before the assessor arrives.
3. Evidence preparation. Collect configurations, logs, policies, training records, and test results.
4. Fieldwork. The assessor interviews staff, observes processes, and samples systems.
5. Findings. The assessor records gaps and the entity proposes remediation.
6. Remediation. The entity fixes gaps and provides evidence. Some findings require a new test.
7. Reporting. The assessor issues the ROC and the AOC.
8. Submission. The entity submits the required artifacts to the acquirer.

Each stage produces records that belong in the evidence inventory. A readiness gap assessment is not a compliance assessment, but it reduces surprises.

## Evidence preparation

Prepare evidence by requirement rather than by system. For each applicable requirement, list the control, the owner, the artifact that proves it, the location of that artifact, and the date it was last verified. This mapping is the backbone of assessment readiness.

Common artifacts include network diagrams, data flow diagrams, firewall exports, configuration standards, scan reports, penetration test reports, access review records, training records, incident response records, and policy documents. Each artifact should be readable, dated, and attributable to an owner. Screenshots without context are weak.

Test the evidence pack before fieldwork. Ask a colleague who was not involved in building it to locate a specific artifact using only the index. If they cannot, the index needs work.

## Customized approach and validation

The customized approach lets an entity meet a requirement objective with controls that differ from the defined approach. It requires a documented rationale, defined testing procedures, and assessor validation. It is not a way to avoid a requirement. It is a way to achieve the same objective differently.

The approach affects validation because an assessor must validate the custom control. Entities using it generally need assessor involvement even if their environment would otherwise qualify for a short self-assessment. Document each custom control in a register with the objective, the alternative control, the evidence, and the validation result.

## Service providers and outsourcing

Service providers face additional questions about how they meet requirements for the services they deliver. They may use a ROC and AOC specific to their services. Merchants who outsource payment functions still retain responsibility for selecting and monitoring providers. An attestation from a provider does not automatically cover the merchant's remaining environment.

Maintain a register of service providers with the services they deliver, the card data they handle, the compliance evidence they supply, and the contract that governs the relationship. Review the register annually and whenever a provider changes.

## Assessor fieldwork in detail

Fieldwork is a structured examination, not a casual walkthrough. The assessor begins with the scope statement and the list of applicable requirements. They interview the compliance owner, the network owner, the application owner, and operational staff. Interviews test whether written procedures match what people actually do.

Next they sample systems. A sample might include a CDE server, a network device, a workstation with administrative access, and a service account. For each sample they review configuration, check patch levels, inspect access lists, and examine logs. They trace one card transaction through the environment to confirm the data flow diagram.

Then they examine evidence artifacts: scan reports, penetration test results, access review records, training records, incident reports, and policy documents. They compare dates to confirm the evidence covers the assessment period. An old training record or a scan from a different scope is weak.

Findings are discussed with the entity. Some are factual errors that can be corrected immediately. Others need remediation and retesting. The assessor records the final status for each requirement. The entity should treat fieldwork as a chance to verify the program, not as an adversary to be managed.

## Common submission errors

- Submitting an AOC signed by someone without authority.
- Using last year's evidence without checking dates or scope.
- Choosing an SAQ form because it is shorter.
- Forgetting a service provider relationship in the scope.
- Submitting an AOC while known critical findings are open and undocumented.
- Failing to update the acquirer after a significant change.
- Treating the customized approach as an exemption.
- Losing the evidence pack when the compliance owner leaves.

Each error is preventable with a checklist and a named owner. Maintain a submission calendar with the due date, the required artifact, the signer, and the evidence location. Review it monthly.

## Failure modes and limitations

- Selecting an SAQ type by convenience rather than eligibility.
- Submitting an AOC that overstates the environment's state.
- Treating a ROC as a permanent certificate.
- Preparing evidence only after fieldwork begins.
- Hiding systems from the assessor to reduce apparent scope.
- Ignoring the customized approach consequences.
- Forgetting that the merchant remains responsible for outsourced functions.

Validation is point-in-time. It does not prove continuous compliance. Card brands and acquirers may request updated attestations when a significant change occurs. Treat compliance as an ongoing program with an annual validation event.

## A practical validation tracker

The following Python script reads a synthetic register of requirements and reports which ones lack evidence. It is illustrative and NOT_TESTED.

```python
import csv
from pathlib import Path

# Synthetic validation tracker.
REGISTER = Path("synthetic_validation_register.csv")

missing = []
with REGISTER.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        if row["applicable"].strip().lower() == "yes" and not row["evidence_ref"].strip():
            missing.append(row["requirement"])

print("requirements without evidence:", ", ".join(missing) or "none")
```

Purpose: find applicable requirements that have no evidence reference. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: CSV with columns `requirement`, `applicable`, and `evidence_ref`. Execution: `python validation_tracker.py` with the CSV present. Expected output: a comma-separated list of requirement identifiers, or `none`. Error handling: a missing file raises `FileNotFoundError`; add explicit handling in production. Security considerations: the register describes the control environment and should be access-controlled. Limitations: the script checks presence, not quality. Testing method: create a synthetic CSV with one applicable row missing evidence and confirm it appears.

## Worked example: choosing a path

A fictional online retailer processes 60,000 card-not-present transactions a year. It uses a hosted payment page from a certified provider. The retailer's web server embeds the provider's form through an iframe and receives only a transaction result. No primary account number touches the retailer's servers.

The retailer starts by identifying its role: merchant. It confirms its level with the acquirer. It documents a cardholder data environment that contains the web server, the integration code, and the systems that administer them. It identifies applicable requirements, including those concerning web application security and third-party relationships. Because no card data is stored on its systems and payment handling is outsourced, it is likely eligible for a short self-assessment form designed for hosted payment pages.

The compliance owner verifies eligibility against the current official criteria rather than relying on the table in this note. They answer each question with evidence from the evidence inventory. They sign the attestation through an authorized executive and submit it to the acquirer. They keep the evidence pack for the next cycle.

Now change one fact. The retailer adds a custom checkout script that can redirect the payment page. That script can affect the security of the payment page, so the eligibility assessment changes. The compliance owner consults the acquirer and selects a form that accounts for the integration risk. The example shows why role, scope, and requirements must be revisited whenever the architecture changes.

## Maintaining compliance between cycles

Validation is an event; compliance is a state. After submitting an artifact, the organization should keep operating the controls and collecting evidence. Schedule periodic checks of scope, segmentation, scanning, access, and logging. Record any change that might alter the validation path, such as a new payment channel or a new service provider.

Notify the acquirer of significant changes where the program requires it. Management reviews should include compliance status. An organization that only looks at compliance during the annual cycle will discover gaps too late.

## Record keeping and retention

Keep the validation artifacts, the evidence pack, and the submission record together in a controlled location. Record the standard version, the assessment date, the scope statement, the signer, and the acquirer acknowledgement. Retain records according to policy and contractual obligations. A well-indexed archive makes the next cycle faster and helps answer questions from partners.

## Glossary for validation

An entity is the organization being validated. A role is merchant or service provider. A level is the category assigned under a card brand program. An acquirer maintains the relationship and receives submissions. A questionnaire is a structured set of questions answered by the entity. A report is the assessor's detailed document. An attestation is the signed summary. A scope statement defines the boundary being validated. An exception is a documented deviation with an owner and a date. Use these terms consistently in validation records.

## Review questions with model answers

Why does role matter? A merchant accepts cards from customers; a service provider handles data for others. The obligations and accepted artifacts differ.

Why must scope come before form selection? The scope determines which requirements apply. Choosing a form first often produces a form that does not match the environment.

What does an AOC prove? It is a signed summary of a validation result at a point in time. It is not a permanent certificate of security.

## Study checklist

Before moving on, confirm that you can define merchant, service provider, level, SAQ, ROC, and AOC in your own words. Explain why scope comes before form selection. Describe one situation in which a change to the payment page changes the validation path.

## Summary

Validation method depends on entity role, level, and applicable requirements. Eligible entities complete an SAQ; others undergo an assessed validation producing a ROC. An AOC summarizes the result and is usually submitted to the acquirer. Choose the path deliberately, support every answer with evidence, and treat validation as a recurring event.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC validation resources](https://www.pcisecuritystandards.org/merchants/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC assessment and assessor information](https://www.pcisecuritystandards.org/assessors_and_solutions/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-137, Information Security Continuous Monitoring](https://csrc.nist.gov/pubs/sp/800/137/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
