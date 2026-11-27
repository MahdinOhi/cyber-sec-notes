---
title: QSA and ASV
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - qsa
  - asv
  - assessors
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - PCI SSC assessor and scanning vendor programs
---

# QSA and ASV

> [!info]+ Key idea
>
> A Qualified Security Assessor performs onsite compliance assessments, and an Approved Scanning Vendor performs external vulnerability scans. Both are third parties authorized through PCI SSC programs, and their reports carry weight because of that authorization.

> [!warning]+ Copyright and scope note
>
> This note explains PCI SSC program concepts in original words. It does not reproduce program documents or standard text. Consult the official PCI SSC resources for current eligibility rules and lists.

## Introduction

Payment compliance relies partly on third parties. An organization can assess its own controls, but some validation requires an outside party with a recognized status. Two roles appear repeatedly: the Qualified Security Assessor (QSA) and the Approved Scanning Vendor (ASV). A QSA examines an environment and produces a Report on Compliance. An ASV runs external vulnerability scans and reports the result.

Understanding these roles helps an organization plan validation, select vendors, and interpret reports. It also clarifies what the reports do not prove. Neither role is a certification authority in the general sense. Their value comes from a defined program with requirements, training, and oversight.

This note connects to [[28-SAQ-ROC-and-AOC]] for the artifacts, [[30-Internal-and-External-Scanning]] for the scanning process, and [[26-Vulnerability-Management-PCI]] for remediation.

## Historical background

Card brands initially accepted assessments performed by the entities themselves or by general security consultants. Inconsistent quality led to a formal assessor program. The PCI Security Standards Council created the QSA program to train and authorize assessors who could perform onsite work consistently. It later created the ASV program to standardize external scanning, because merchants were producing inconclusive scan reports with unrelated tools.

The programs evolved with the standard. Assessor training was updated for each major version. Scanning requirements changed to reflect new vulnerability scoring systems and the need for authenticated internal scans. The underlying purpose remained the same: give acquirers a reliable basis for trusting validation artifacts.

## Core concepts

- QSA. A Qualified Security Assessor: a security professional or firm authorized by the PCI SSC to assess entities against PCI DSS and produce a Report on Compliance.
- ISA. An Internal Security Assessor: an employee of an entity who has completed PCI SSC training and can perform assessments within that entity under defined conditions.
- ASV. An Approved Scanning Vendor: a vendor authorized by the PCI SSC to perform external vulnerability scans and produce reports accepted for validation.
- ROC. The Report on Compliance produced by a QSA or qualified internal assessor.
- AOC. The Attestation of Compliance that summarizes a validation result.
- Acquirer. The bank that maintains the merchant or service provider relationship and receives validation submissions.
- Independence. The principle that an assessor should not be responsible for the controls being assessed.

> [!important]+ Different roles, different outputs
>
> A QSA produces an assessment report about controls. An ASV produces a scan report about externally visible vulnerabilities. One does not replace the other. An entity that needs both must engage both.

## The QSA role in detail

A QSA performs a structured examination. The work begins with scoping: the assessor reviews the cardholder data environment, the data flow diagram, and the asset inventory. A weak scope statement leads to a weak assessment, so the assessor challenges incomplete boundaries.

Next comes evidence review. The assessor reads policies, configuration standards, network diagrams, scan reports, access records, and training records. They check dates and applicability. Evidence that predates the assessment period or covers a different system does not support a finding.

Then comes fieldwork. The assessor interviews staff and samples systems. Interviews test whether procedures are understood and followed. Sampling tests whether configuration matches documentation. A claim that all CDE servers use a baseline is tested by examining several servers, not by accepting the claim.

Findings are recorded per requirement. The assessor distinguishes between a control that meets the requirement, one that does not, and one that is not applicable with a documented reason. Remediation may close a finding if evidence is supplied. The final report states the result and is accompanied by an AOC.

Selecting a QSA involves checking authorization status, experience with the entity's industry and technology, availability, and independence. A QSA who also designed the environment being assessed has a conflict. Ask for sample deliverables and confirm the current authorization through official PCI SSC channels.

## The ISA role in detail

An Internal Security Assessor is an employee trained to perform assessments. The ISA model reduces cost and keeps institutional knowledge inside the organization. It is available to entities that meet the program conditions, and it often applies to service providers assessing their own environments for submission to customers.

An ISA still needs independence. If the ISA built the control being tested, the assessment is weaker. Some organizations use an ISA from a different business unit or pair internal work with external review. The exact rules for when an ISA assessment is accepted belong in current program documents and should be confirmed with the acquirer.

ISA training must be kept current across standard versions. An ISA who trained on an older version may apply outdated testing procedures. Record training dates and refresh them when the standard changes.

## The ASV role in detail

An ASV runs external vulnerability scans against systems the entity designates. The scan observes the environment from outside, much as an attacker would. The ASV validates that the scan covered the declared systems and produces a report in a recognized format.

The typical process has several steps. The entity provides the list of externally accessible addresses and approves the testing window. The ASV performs the scan using its tooling. The entity reviews findings and remediates them. The ASV rescans until the report shows an acceptable result. The final report is submitted with the attestation.

Scan results depend on what the ASV can see. A system behind a firewall that blocks the scanner will appear clean even if it is vulnerable internally. This is why external scans must be paired with internal scans, which the entity performs itself. See [[30-Internal-and-External-Scanning]] for the distinction.

> [!note]+ Scan acceptance
>
> External scan acceptance is based on the absence of unacceptable findings under the program's rules. Scoring and acceptance criteria have changed across standard versions. Confirm the current criteria with the ASV and official documents. A common rule of thumb mentions a CVSS threshold, but do not treat an informal threshold as authoritative.

## How the roles interact

```mermaid
flowchart TD
    A["Entity defines scope"] --> B["QSA assesses controls"]
    A --> C["ASV scans external systems"]
    B --> D["ROC and AOC"]
    C --> E["ASV scan report"]
    D --> F["Submission to acquirer"]
    E --> F
    G["ISA may perform internal assessment"] --> D
    H["Internal scan team"] --> I["Internal scan report"]
    I --> F
```

The diagram shows two parallel lines of evidence. The QSA or ISA line produces an assessment report. The ASV line produces a scan report. Internal scanning adds a third artifact. All feed the submission to the acquirer. Neither line substitutes for the other.

## Evaluating and managing vendors

Treat assessors and scanning vendors as suppliers. Define the service in a contract: scope, deliverables, dates, confidentiality, and data handling. Require that test data be synthetic where possible and that any card data encountered be handled according to policy. Assessors will see sensitive information; the contract should state how it is protected and destroyed.

Ask about method. A QSA who only checks documents will miss configuration problems. An ASV who only runs a single default scan profile may miss issues. Ask how they validate coverage and how they handle false positives.

Track vendor performance. Record whether deliverables arrived on time, whether findings were explained clearly, and whether the acquirer accepted the submission. Use that record at renewal.

## Engagement lifecycle in detail

A QSA engagement usually spans several weeks. Understanding the phases helps the entity prepare and avoids delays.

- Kickoff. The parties agree on scope, requirements, timetable, and evidence format. The entity names a single point of contact.
- Readiness review. The assessor examines the scope statement and supporting diagrams. They may challenge a boundary that appears too narrow.
- Document review. Policies, standards, and records are examined. The assessor notes missing or stale artifacts.
- Fieldwork. Interviews and system sampling take place. The assessor tests whether practice matches documentation.
- Findings workshop. Preliminary gaps are discussed. The entity can provide additional evidence or correct factual errors.
- Remediation. The entity fixes gaps and supplies evidence. Some findings require retesting.
- Reporting. The final report and attestation are issued.

Each phase has a deliverable. A kickoff memo, an evidence request list, a fieldwork schedule, a findings register, and a final report form a clear chain. Keep them together. When an acquirer asks a question months later, the chain provides the answer.

## Independence and conflict management

Independence is a professional obligation. An assessor should not be placed in the position of judging their own work. If a consulting firm designed the segmentation and then assesses it, the result is naturally suspect. Some organizations accept this because of cost or familiarity, but the better practice is to separate the roles.

Internal assessors face the same problem. An ISA who administers the firewalls being tested cannot be objective about those rules. Assign the ISA role to someone outside the operations team, or pair the internal assessment with an external review of high-risk areas.

Conflicts also arise from commercial pressure. An entity may feel pressure to choose a vendor who will produce a favourable result. A QSA who is willing to overlook gaps is not protecting the entity. An acquirer or a breach investigation will eventually uncover the truth. Select assessors on method and reputation, not on the expected outcome.

## Anatomy of a scan report

An ASV report contains several parts that the entity should understand.

- Target list. The addresses that were scanned. Compare it to the declared list and to the public inventory.
- Scan dates and version. The time window and the tool or ruleset version used.
- Findings. Each finding has an identifier, a description, a severity, and an affected target.
- Validation notes. Explanations of how the vendor confirmed or dismissed a finding.
- Final status. A statement of whether the scan met the program's acceptance criteria.

Do not read only the final status. A passing report with an incomplete target list is not useful. A report with many suppressed findings deserves scrutiny. Ask the vendor how coverage was verified and what the acceptance criteria were at the time.

## Multi-entity and international considerations

Large organizations may contain several legal entities, regions, and acquirer relationships. Each may have a different validation obligation. Map each entity to its role, level, and acquirer before engaging vendors. A single QSA engagement may cover several entities if the scope statement is explicit, but the attestations may need to be separate.

Cross-border data handling adds another dimension. An assessor may need access to systems in multiple countries. Confirm that the engagement and evidence transfer comply with local rules. Keep assessor access time-limited and logged.

## Evidence the third parties produce

An assessor engagement should yield a scope statement, testing notes, a findings register, a final report, and an attestation. A scanning engagement should yield a scan report with target list, dates, findings with identifiers and scores, and a final passing report after remediation. Keep all versions, not only the passing one. The history shows that problems were found and fixed.

Validate the artifacts when they arrive. Check the target list against the external asset inventory. Check that dates cover the required period. Check that the standard version is current. Confirm that the signatory is authorized.

## Limitations and failure modes

- A ROC reflects a point in time, not continuous compliance.
- An ASV scan sees only externally reachable services.
- An assessor samples systems; unsampled systems may have gaps.
- An assessor who lacks domain knowledge may misunderstand a custom control.
- A vendor list may be current while the individual assigned is inexperienced.
- Entities may hide systems to shrink apparent scope.
- Passing a scan does not prove the absence of vulnerabilities.

## Worked example

A fictional service provider needs a ROC and quarterly external scans. It shortlists three QSA firms and asks each for a sample report, a description of the method, and the names of the assessors who would perform the work. It checks authorization through official channels and rejects a firm whose sample report contains no sampling detail.

For scanning, the provider lists its external addresses and confirms that each address belongs to it. It schedules scans in a low-traffic window and notifies operations. The first report shows several findings. The team remediates them using its normal vulnerability process and requests a rescan. The final passing report is stored with the earlier one. Both are included in the evidence pack.

## Common mistakes

- Assuming a scan report replaces an assessment.
- Selecting a vendor solely on price.
- Providing an incomplete external address list.
- Discarding failed scan reports.
- Letting assessors use production card data as examples.
- Treating a QSA as the owner of the organization's compliance.
- Forgetting to confirm current authorization.

## Questions to ask a prospective vendor

A short structured interview reveals more than a marketing brochure.

1. Which assessors will perform the work, and what is their experience with our technology?
2. How do you validate scope and challenge an incomplete boundary?
3. How do you sample systems and select evidence?
4. What does a sample report look like, with sensitive details removed?
5. How do you handle findings that the entity disputes?
6. How is sensitive information protected and destroyed after the engagement?
7. How do you keep your authorization and training current?
8. What happens if a key assessor leaves before the report is issued?

Record the answers. They become part of the vendor selection record and show diligence.

## Cost and contracting considerations

Assessor and scanning engagements are a budget item. Cost depends on scope size, environment complexity, travel, and urgency. A small merchant with a simple hosted payment integration needs far fewer assessor hours than a service provider with several data centers. Ask for a fixed-price proposal with a clear scope so the cost is predictable.

The contract should state what happens when the assessment takes longer than expected. Change orders are common when scope grows during fieldwork. Define how scope changes are approved and priced. Require written notice before additional work begins.

Confidentiality is essential. Assessors see architecture, credentials practices, and vulnerabilities. Require a non-disclosure agreement and state how evidence is stored and destroyed. Define the retention period for the assessor's copies.

## Common evidence mistakes with third parties

- Accepting a report whose scope does not match the entity's current environment.
- Keeping only the final scan report and discarding the failed ones.
- Failing to verify that the vendor's authorization is current.
- Giving the vendor an incomplete address list.
- Assuming the vendor will remediate findings for the entity.
- Not reading the report before submitting it to the acquirer.
- Losing the engagement records when the vendor relationship ends.

Assign a single owner for vendor artifacts. The owner checks each deliverable against a short checklist before it enters the evidence inventory.

## Relationship to the validation path

Whether an entity needs a QSA or an ISA depends on the validation path described in [[28-SAQ-ROC-and-AOC]]. A merchant eligible for a self-assessment may never engage a QSA, but still needs an ASV if external scanning applies. A service provider generally needs an assessor. An entity using the customized approach needs assessor involvement to validate the alternative controls.

This is another expression of the central rule: role, level, and applicable requirements drive the method. Do not engage an assessor or vendor until the path is understood.

## Preparing for an assessor visit

Preparation reduces fieldwork time and improves accuracy. Assign a single coordinator who owns the schedule and the evidence pack. Brief staff that interviews will happen and that answers should describe actual practice, not idealized procedure. An honest answer that reveals a gap is better than a polished answer that misleads.

Set up a controlled workspace for the assessor with access to the evidence inventory. Provide read-only access where possible. Log the assessor's account and revoke it at the end of the engagement. Confirm that any data shared is synthetic or descriptive rather than real cardholder data.

Schedule interviews with the people who operate controls, not only managers. The network engineer who writes firewall rules knows more than the person who signs the change record. Include a representative from operations, development, and support.

## Case: a service provider engagement

A fictional service provider processes payments for forty customers. It selects a QSA with experience in multi-tenant environments. The scope statement describes three data centers and one cloud region. The provider's ISA performs part of the evidence preparation, while the QSA validates the sampling and the customized control used for tenant isolation.

During fieldwork, the QSA samples five customer environments and finds that one tenant has broader database rights than the role definition allows. The provider corrects the role and resubmits the evidence. The final report includes the finding and the remediation. The provider sends the AOC to its customers, who in turn use it in their own vendor registers. The example shows how one assessment ripples through many downstream relationships.

## Glossary and common questions

An assessor is a person or firm that examines controls. A scanning vendor runs external scans. An internal assessor is an employee with assessor training. An attestation is the signed summary of a validation result. A report is the detailed document. A target list names the systems tested. A finding is a documented gap. An acceptance rule decides whether a scan passes. Keep a short glossary in the vendor management record so that reports from different providers are interpreted consistently.

A frequent question is whether an organization may use the same firm for consulting and assessment. The answer depends on independence and program rules. The safer practice is to separate the roles. Another question is whether a passing scan removes the need for an assessment. It does not; the artifacts answer different questions.

## Review questions with model answers

What is the difference between a QSA and an ASV? A QSA assesses controls and produces a report. An ASV produces accepted external scan reports. The outputs answer different questions.

Can an external scan replace a penetration test? No. A scan observes externally visible services. A penetration test applies human analysis and controlled exploitation.

Why should failed scan reports be kept? They document discovery and remediation. A final passing report without history is weak evidence.

Why does independence matter? An assessor who judged their own work cannot be objective. Separate design from assessment wherever possible.

What should a contract include? Scope, deliverables, dates, confidentiality, data handling, and the process for scope changes.

## A vendor register check

A small Python script can flag assessor or vendor records whose authorization date has passed. It is illustrative and NOT_TESTED.

```python
import csv
from datetime import date
from pathlib import Path

REGISTER = Path("synthetic_vendors.csv")
TODAY = date(2026, 11, 27)

with REGISTER.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        if date.fromisoformat(row["authorized_through"]) < TODAY:
            print(f"EXPIRED {row['vendor']}")
```

Purpose: find vendor records that need renewal. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: CSV with `vendor` and `authorized_through` columns using ISO dates. Execution: `python vendor_check.py` with the CSV present. Expected output: an `EXPIRED` line per outdated record. Error handling: malformed dates raise `ValueError`. Security considerations: keep the register access-controlled. Limitations: the script checks dates, not the official authorization list. Testing method: create one past and one future date and confirm only the past one prints.

## Study checklist

Confirm that you can explain the QSA, ISA, and ASV roles without looking them up. Describe one artifact each role produces. Name three questions to ask a prospective vendor. Explain why a passing scan does not remove the need for an assessment. State why failed scan reports are retained.

## Final notes

Third-party validation works only when the entity remains engaged. An assessor can examine records and sample systems, but only the organization knows whether a procedure is followed every day. Assign an internal owner who stays with the engagement from kickoff to submission. That owner answers questions, supplies evidence, and tracks findings to closure.

Keep the relationship professional and factual. Do not ask an assessor to change a finding without new evidence. Do not hide a system to improve the report. An accurate report with a finding is more useful than a favourable report that misrepresents the environment. A breach investigation will test the truth of the report, and the cost of a false statement is far higher than the cost of remediation.

Refresh vendor selection each year. Authorizations change, staff change, and the environment changes. A vendor who served the organization well during one assessment may lack experience with a new architecture. Keep the selection record with the current validation artifacts.

## Summary

A QSA assesses controls and produces a ROC with an AOC. An ASV produces accepted external scan reports. An ISA can perform internal assessment where permitted. Select authorized vendors, manage them as suppliers, keep all report versions, and remember that neither role proves continuous compliance.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC assessor and solutions information](https://www.pcisecuritystandards.org/assessors_and_solutions/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Approved Scanning Vendors](https://www.pcisecuritystandards.org/assessors_and_solutions/approved_scanning_vendors/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Qualified Security Assessors](https://www.pcisecuritystandards.org/assessors_and_solutions/qualified_security_assessors/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [FIRST CVSS v4.0](https://www.first.org/cvss/v4.0/) — Forum of Incident Response and Security Teams. Accessed 2026-11-27.
