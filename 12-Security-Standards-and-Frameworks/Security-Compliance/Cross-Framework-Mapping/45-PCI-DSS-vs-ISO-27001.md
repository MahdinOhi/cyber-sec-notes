---
title: PCI DSS vs ISO 27001
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - pci-dss
  - iso-27001
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.pcisecuritystandards.org/document_library/
  - https://www.iso.org/standard/27001
---

# PCI DSS vs ISO 27001

This note maps PCI DSS version 4.0.1 to ISO/IEC 27001. It explains why the mapping helps, the overlapping areas, the differences, the gaps, and the rules for partial rows. Labels are analytical. The fictional Meridian DataWorks case is invented.

> [!info]+ Key idea
>
> PCI DSS v4.0.1 is a prescriptive standard for protecting payment card data. ISO/IEC 27001 is a certifiable management system for all information security. They overlap on security controls, but CDE scope, SAQ, ROC, AOC, and QSA have no ISO equivalent, and ISMS clauses have no PCI equivalent.

## Verified versions and source limits

PCI DSS v4.0.1 is current in the PCI SSC document library, verified on 2026-11-27. The ISO official page returned HTTP 403 on the same date. This note does not assert an ISO edition, amendment, or Annex A control number. ISO references use theme names in original words. PCI requirement numbers and short names are used without reproducing text. Full standards are not reproduced.

> [!note]+ Official mapping status
>
> No official PCI-to-ISO mapping was verified during research. Every row in this note is analytical. Check PCI SSC resources for any published crosswalk before formal use.

## Why this mapping is useful

1. Avoiding two programs. A merchant or service provider may need PCI validation and ISO certification. One control set can serve both if mapped.
2. Scope clarity. PCI scope is the cardholder data environment, abbreviated CDE. ISO scope is the ISMS boundary. A mapping shows where the boundaries differ.
3. Evidence reuse. Access reviews, logging, and vulnerability scans support both.
4. Communication. Security teams can explain to payment stakeholders how ISMS controls support PCI requirements.

Meridian has a small CDE for 12 customers. It maintains an ISMS for the wider company. The mapping keeps the two aligned.

## Structure of each framework

PCI DSS v4.0.1 has 12 requirements. Common short names include network security controls, secure configurations, protection of stored account data, encryption in transit, anti-malware, secure systems and software, access restriction, identification and authentication, physical access, logging and monitoring, security testing, and information security policy. Validation uses a Self-Assessment Questionnaire, abbreviated SAQ, or a Report on Compliance, abbreviated ROC, with an Attestation of Compliance, abbreviated AOC. A Qualified Security Assessor, abbreviated QSA, performs assessments for many entities. An Approved Scanning Vendor, abbreviated ASV, performs external scans. Exact eligibility rules must be read in current PCI SSC material.

ISO/IEC 27001 requires an information security management system. Clauses cover context, leadership, planning, support, operation, performance evaluation, and improvement. Annex A lists control themes. The Statement of Applicability, abbreviated SoA, records applicability. Certification is by an accredited body.

## Mapping diagram

```mermaid
flowchart TD
  PCI["PCI DSS v4.0.1"] --> R1["Requirements 1 to 12"]
  PCI --> CDE["CDE and segmentation"]
  PCI --> VAL["SAQ ROC AOC QSA ASV"]
  ISO["ISO IEC 27001"] --> CLAUSES["Management system clauses"]
  ISO --> ANNEX["Annex A control themes"]
  ISO --> SOA["Statement of Applicability"]
  ISO --> CERT["Certification"]
  R1 --> ANNEX
  CDE --> N1["No ISO equivalent"]
  VAL --> N2["No ISO equivalent"]
  CLAUSES --> N3["No PCI equivalent"]
  SOA --> N4["No PCI equivalent"]
  CERT --> N5["No PCI equivalent"]
```

The diagram shows that requirements overlap with Annex A themes. Scope and validation mechanisms do not cross.

A second diagram shows the two scopes.

```mermaid
flowchart LR
  A["Whole company ISMS scope"] --> B["Annex A themes"]
  C["Cardholder data environment"] --> D["PCI requirements"]
  B --> E["Shared controls: access, logging, vulnerability"]
  D --> E
```

The shared controls sit in the overlap. A control outside the CDE may matter to ISO but not to PCI.

## Overlapping areas

| Theme | PCI side | ISO side | Label | Scope note |
|---|---|---|---|---|
| Network controls | Requirement 1 | Communications and operations themes | Substantive overlap | PCI is prescriptive about rules and reviews |
| Secure configuration | Requirement 2 | Operations security theme | Substantive overlap | PCI expects standards for all components |
| Stored data protection | Requirement 3 | Data protection and cryptography themes | Substantive overlap | PCI defines cardholder data specifically |
| Encryption in transit | Requirement 4 | Cryptography and communications themes | Substantive overlap | PCI names accepted protocols |
| Anti-malware | Requirement 5 | Operations security theme | Substantive overlap | PCI expects active scanning |
| Secure development | Requirement 6 | System acquisition theme | Substantive overlap | PCI includes patch timelines |
| Access restriction | Requirement 7 | Access control theme | Direct overlap at theme level | PCI defines need-to-know rules |
| Identification and authentication | Requirement 8 | Access control theme | Substantive overlap | PCI sets authentication detail |
| Physical access | Requirement 9 | Physical and environmental theme | Substantive overlap | PCI is specific about card data areas |
| Logging and monitoring | Requirement 10 | Operations security theme | Substantive overlap | PCI sets retention expectations |
| Security testing | Requirement 11 | Operations and acquisition themes | Partial overlap | PCI requires scans and segmentation tests |
| Security policy | Requirement 12 | Policy and leadership clauses | Substantive overlap | ISO also requires a management system |

## Differing requirements

1. Scope. PCI applies to the CDE and connected systems. ISO applies to the ISMS scope chosen by the organization.
2. Prescription. PCI requirements are specific and testable. ISO Annex A themes are higher level.
3. Validation. PCI uses SAQ, ROC, AOC, QSA, and ASV. ISO uses certification audits by an accredited body.
4. Data focus. PCI protects account data. ISO protects all information in scope based on risk.
5. Management system. ISO requires clauses, the SoA, internal audit, and management review. PCI requires a policy and program but not an ISMS.
6. Segmentation. PCI includes segmentation and segmentation testing expectations. ISO has no equivalent concept.
7. Card brand and contract obligations. PCI obligations arise from contracts with payment brands and acquirers. ISO obligations arise from adoption and certification.

## Requirements with no equivalent

- PCI CDE definition and segmentation testing have no ISO equivalent.
- SAQ, ROC, AOC, QSA, and ASV have no ISO equivalent.
- PCI-specific data elements such as sensitive authentication data have no ISO counterpart.
- ISO management system clauses have no PCI equivalent.
- The ISO Statement of Applicability has no PCI equivalent.
- ISO certification and surveillance audits have no PCI equivalent.
- ISO internal audit and management review have no PCI equivalent. See [[25-Internal-and-External-Audits]].
- ISO risk-based control selection has no direct PCI equivalent. PCI requirements are mostly mandatory within scope.

> [!important]+ Analytical statement
>
> These findings are this note's analysis. Verify with current PCI SSC material and the ISO standard before formal use.

## Interpreting partial mappings

A partial row names the missing part. Example: Meridian mapped PCI Requirement 11 security testing to ISO operations themes. The internal vulnerability scans and penetration tests matched. PCI also required external ASV scans and segmentation testing for the CDE. Those were separate PCI artifacts. The label stayed partial and the scope note named them.

Requirement 3 stored data protection overlapped with ISO cryptography themes. The encryption matched. PCI also defined which data elements must be protected and rules for sensitive authentication data. Those definitions were PCI-specific. The scope note recorded that.

## Maintaining the mapping

- Pin PCI to v4.0.1. Pin the ISO edition after manual verification.
- Check the PCI SSC document library for updates and new guidance.
- Re-read ISO material when a new edition is confirmed.
- Update the mapping when the CDE scope changes. A new in-scope system can change PCI obligations.
- Keep a recheck date. Meridian uses 2027-02-28 and sooner if either changes.
- Record reviewer and reason for every row change.

## False equivalence traps

- Claiming ISO certification satisfies PCI DSS. It does not. PCI validation is still required for in-scope entities.
- Treating a PCI requirement as identical to an ISO theme. Scope and detail differ.
- Assuming ISO controls outside the CDE count for PCI. They do not.
- Using an old PCI version in a mapping row.
- Treating an ASV scan as proof of ISO conformity. It is a PCI artifact.

## Fictional example

Meridian's CDE is a separate cloud account for 12 customers. The analyst mapped PCI requirements to ISO themes. The access and logging rows were substantive overlaps. The scope note said that the evidence came from the CDE account and that the ISMS covered the whole company.

One row was corrected. The analyst had marked security testing as a direct overlap. The reviewer noted that the internal penetration test covered the analytics platform but not the CDE segmentation. The label changed to partial. The team then commissioned a segmentation test as a separate PCI artifact. This was recorded in the fictional case in [[31-Fictional-Organization-Case-Study]].

## Practical: scope overlap check

The script below compares fictional system lists for the ISMS and the CDE. It uses the standard library.

Purpose: identify systems that are in both scopes and systems unique to each. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# pci_scope.py
# Fictional data. NOT_TESTED unless executed locally.
import json


def compare(path):
    with open(path, encoding="utf-8") as handle:
        data = json.load(handle)
    isms = set(data["isms_scope"])
    cde = set(data["cde_scope"])
    return {"shared": sorted(isms & cde),
            "isms_only": sorted(isms - cde),
            "cde_only": sorted(cde - isms)}


if __name__ == "__main__":
    print(compare("scopes.json"))
```

Example fictional file:

```json
{
  "isms_scope": ["analytics-platform", "support-system", "cde-account"],
  "cde_scope": ["cde-account", "payment-gateway"]
}
```

Expected output format: a dictionary with three sorted lists. With this file, `shared` contains `cde-account`, `isms_only` contains two systems, and `cde_only` contains `payment-gateway`. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: the script compares names, not risk. Testing method: add `payment-gateway` to the ISMS list and confirm it moves to `shared`. Validation status: NOT_TESTED.

## Summary

PCI DSS v4.0.1 and ISO/IEC 27001 overlap on control themes but differ in scope, prescription, validation, and management system requirements. CDE, SAQ, ROC, AOC, QSA, and ASV have no ISO equivalent. ISMS clauses, the SoA, and certification have no PCI equivalent. Pin versions, verify ISO editions manually, label analytical rows, and name missing PCI artifacts in partial rows. Related notes are [[46-PCI-DSS-vs-SP-800-53]] and [[49-Master-Cross-Framework-Matrix]].

### Detailed worked mapping rows

The table below expands the pair into rows with scope notes. PCI references use requirement numbers and short names. ISO themes are used because the edition requires manual verification. All labels are analytical.

| PCI v4.0.1 | ISO side | Label | Scope note |
|---|---|---|---|
| Requirement 1 network controls | Communications and operations themes | Substantive | PCI is prescriptive about rules |
| Requirement 2 secure configuration | Operations security theme | Substantive | PCI covers all CDE components |
| Requirement 3 stored account data | Data and cryptography themes | Substantive | PCI defines card data elements |
| Requirement 4 encryption in transit | Cryptography theme | Substantive | PCI names accepted protocols |
| Requirement 5 anti-malware | Operations security theme | Substantive | PCI expects active scanning |
| Requirement 6 secure software | System acquisition theme | Substantive | PCI includes patch timelines |
| Requirement 7 access restriction | Access control theme | Direct at theme level | PCI defines need-to-know |
| Requirement 8 identify and authenticate | Access control theme | Substantive | PCI sets authentication detail |
| Requirement 9 physical access | Physical and environmental theme | Substantive | PCI is specific to card data areas |
| Requirement 10 log and monitor | Operations security theme | Substantive | PCI sets retention expectations |
| Requirement 11 test security | Operations theme | Partial | ASV and segmentation tests are PCI-specific |
| Requirement 12 security policy | Policy and leadership clauses | Substantive | ISO adds the management system |
| CDE and segmentation | No ISO equivalent | No equivalent | Payment scope concept |
| SAQ ROC AOC QSA ASV | No ISO equivalent | No equivalent | Payment validation artifacts |
| No PCI equivalent | Statement of Applicability | No equivalent | No PCI applicability document |
| No PCI equivalent | Certification and surveillance | No equivalent | Different assurance product |
| No PCI equivalent | Internal audit and management review | No equivalent | PCI does not require an ISMS |

### What the official sources cover and what they do not

PCI DSS v4.0.1 is verified in the PCI SSC document library. The library supplies requirement structure and testing procedures. It does not supply an ISO crosswalk. The ISO page returned HTTP 403, so no edition claim is made.

No official PCI-to-ISO mapping was verified. A service provider or consultant may publish one. Treat it as a lead and verify against the official documents.

### Five false equivalence scenarios for this pair

1. "ISO certification satisfies PCI DSS." PCI validation for in-scope entities is still required.
2. "A PCI requirement equals an ISO theme." Scope and detail differ.
3. "ISO controls outside the CDE count for PCI." They do not.
4. "An old PCI version is fine for a current mapping." Version drift matters.
5. "An ASV scan proves ISO conformity." It is a PCI artifact.

### Maintenance triggers for this pair

- PCI publishes a new version or guidance.
- An ISO edition or amendment is confirmed.
- The CDE scope changes.
- The ISMS scope changes.
- A ROC or SAQ raises a finding in a mapped area.
- A new payment integration is added.

The CDE trigger is the most important. A new payment flow can bring a system into PCI scope without changing the ISMS.

### A fictional review dialogue

Reviewer: "You mapped Requirement 11 as direct overlap." Mapper: "Both cover security testing." Reviewer: "Did we run the ASV scan and the segmentation test?" Mapper: "The internal scan yes, the segmentation test no." Reviewer: "Partial. Name both artifacts in the scope note." The reviewer then asked about the SAQ and ROC. The mapper had not listed them. "No equivalent is a valid row. Payment validation is not ISO certification."

### Detailed practical: artifact presence check

The script below checks fictional artifacts for both frameworks. It uses the standard library.

```python
# artifact_presence.py
# Fictional data. NOT_TESTED unless executed locally.
PCI = ["saq", "aoc", "asv_scan", "segmentation_test"]
ISO = ["scope_statement", "soa", "internal_audit", "management_review"]


def missing(group, present):
    return [item for item in group if item not in present]


if __name__ == "__main__":
    present = ["saq", "aoc", "asv_scan", "scope_statement", "soa"]
    print("PCI missing:", missing(PCI, present))
    print("ISO missing:", missing(ISO, present))
```

Purpose: show that assurance artifacts do not transfer between frameworks. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: two lists. With the values above, PCI is missing `segmentation_test` and ISO is missing two records. This output is illustrative and was not produced by execution. Error handling: an empty present list returns all items. Security considerations: internal fictional data only. Limitations: presence is not validity. Testing method: add `segmentation_test` and confirm it disappears. Validation status: NOT_TESTED.

### Background: a data-driven standard and a management system

PCI DSS is written around a specific kind of data. Its requirements apply to account data and the systems that store, process, or transmit it. ISO/IEC 27001 is written around risk to all information in an ISMS scope. One is narrow and deep. The other is broad and risk-based.

This explains why the overlap is strongest in general controls such as access, logging, and configuration. It is weakest in scope and validation. A CDE boundary has no ISMS equivalent. A SoA has no PCI equivalent. A team that understands this will not try to force those concepts together.

### Worked example: requirement 10 in detail

Meridian's logging work has four facets. Events are collected from CDE systems. They are retained for one year. They are protected from alteration. They are reviewed daily. All four facets map to Requirement 10. They also map to an ISO operations theme as substantive overlap.

The ISO theme additionally expects logs to be defined by a policy and reviewed as part of management oversight. Those records existed in the ISMS. The scope note named them. The mapping row stayed substantive because the core intents matched. The additional records were tracked separately.

### Worked example: requirement 11 in detail

Requirement 11 includes internal scans, external ASV scans, and segmentation testing. Meridian performed internal scans. It had not performed a segmentation test after a network change. The mapping row was partial because the ISO operations theme did not require the PCI artifacts. The scope note named the missing test. The gap became a follow-up item in the fictional assessment.

### Common questions

"Does the ISMS scope have to match the CDE?" No. They are defined differently. The difference must be documented so that neither side overclaims.

"Can ISO evidence be used in a PCI assessment?" Some records can, such as access reviews. The QSA decides what is acceptable. A mapping is not approval.

"What about compensating controls?" PCI has a formal compensating control concept. ISO uses risk treatment. They are related but not identical.

### Operational use

Meridian uses the mapping in its readiness pack. The pack shows which PCI requirements have supporting ISMS evidence and which need payment-specific artifacts. The QSA received the pack and used it as a map. The audit opinion remained independent.

### Additional operational detail

Meridian uses this pair to plan the annual assessment cycle. The compliance lead lists the PCI requirements that support ISMS controls. Those requirements get evidence from the shared register. The payment-specific artifacts get separate tasks. In the fictional 2026 plan, the shared list included access reviews, logs, change records, and vulnerability scans. The separate list included the SAQ, the AOC, the ASV scan, and the segmentation test.

The plan was reviewed by the QSA during readiness. The QSA did not accept the mapping as proof. The QSA used it as a map. That distinction is stated on the first page of the readiness pack.

### Ten questions to ask about a row

1. Which PCI requirement is meant?
2. Which ISO clause or theme is meant?
3. Is PCI version pinned to v4.0.1?
4. Is the ISO edition verified?
5. Is the label the weakest honest label?
6. Is there a scope note?
7. Is the system inside the CDE?
8. Is the artifact payment-specific?
9. Is the row marked analytical?
10. When was it last reviewed?

The seventh question is decisive. A control outside the CDE may support ISO but not PCI. The eighth question finds the artifacts that cannot be reused.

### A note on segmentation

Segmentation limits the CDE boundary. It is a PCI mechanism with no ISO equivalent. A good segmentation design reduces the amount of the environment in PCI scope. It does not change the ISMS scope. Meridian reviewed its segmentation after a network change in 2026. That was the trigger for a mapping recheck.

### A note on validation

PCI validation uses a QSA, an SAQ, a ROC, an AOC, and an ASV. ISO uses certification by an accredited body. A merchant or service provider can hold both. It cannot describe one as the other. The readiness pack states both products clearly.

### Closing interpretation

The pair overlaps on security controls and diverges on scope and validation. CDE, SAQ, ROC, AOC, QSA, ASV, the SoA, certification, internal audit, and management review have no cross-equivalent. Those ten items are separate workstreams. A good mapping makes them visible instead of hiding them.

### Quick reference and final checks

Use PCI DSS v4.0.1 for cardholder data protection and payment validation. Use ISO/IEC 27001 for the management system. Pin PCI to v4.0.1. Verify the ISO edition manually. No official crosswalk was verified, so all rows are analytical.

Five checks catch most errors. First, confirm that CDE, SAQ, ROC, AOC, QSA, and ASV have no ISO equivalent. Second, confirm that the SoA, certification, internal audit, and management review have no PCI equivalent. Third, confirm that the evidence comes from inside the CDE where PCI is claimed. Fourth, confirm that payment-specific artifacts are listed separately. Fifth, confirm that no row describes ISO certification as PCI validation.

The strongest overlap is in access, logging, configuration, cryptography, incident, and policy themes. The weakest areas are scope and validation. A customer that asks whether the ISO certificate covers PCI should receive a written no. The fictional assessment in [[31-Fictional-Organization-Case-Study]] shows how the two workstreams were scheduled separately.

### A note on scope changes

A new payment integration can move a system into the CDE. It does not automatically change the ISMS scope. A mapping review is triggered by the CDE change. Meridian's fictional review after a network change found a stale segmentation test. The mapping row stayed partial until the new test existed.

### A note on shared evidence

Access review records and change tickets can serve both frameworks. The evidence register tags each item with both requirements. One test produces one record with two links. That is efficient and honest. It does not reduce the number of obligations.

### One last check

Confirm that the mapping states which systems are inside the CDE. A control outside that boundary may support ISO but not PCI. The sentence belongs near the top of the document. It prevents a reader from treating a shared control as automatic PCI coverage.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27. PCI DSS v4.0.1 current status confirmed.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
