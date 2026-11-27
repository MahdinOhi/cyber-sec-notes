---
title: CIS Controls vs ISO 27001
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - cis-controls
  - iso-27001
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.iso.org/standard/27001
---

# CIS Controls vs ISO 27001

This note maps CIS Controls version 8.1 to ISO/IEC 27001. It explains the usefulness of the mapping, the overlapping themes, the differences, and the items with no equivalent. Every relationship label is analytical unless the text states an official source. The fictional Meridian DataWorks example is invented.

> [!info]+ Key idea
>
> CIS Controls v8.1 is a prioritized set of technical and operational safeguards. ISO/IEC 27001 is a certifiable management system standard. The two overlap on controls, but ISO adds management system requirements that have no CIS counterpart.

## Version and source limitations

CIS Controls v8.1 is verified from the official CIS page on 2026-11-27. The page states that the Controls are mapped to multiple frameworks and points to mapping resources. The ISO official page returned HTTP 403 during automated research on 2026-11-27. This note therefore does not assert a specific ISO edition, amendment, or Annex A control number. It uses theme names in original words and marks ISO-specific claims as requiring manual verification.

> [!warning]+ Edition caution
>
> ISO/IEC 27001 editions reorganize Annex A controls. Do not copy control numbers from one edition into another. Check the edition in your contract or certificate before using any numbered reference.

## Why this mapping is useful

1. Combining technical and management views. CIS tells an engineer what to configure. ISO requires a management system with scope, leadership, risk treatment, internal audit, and improvement.
2. Certification preparation. An organization using CIS as its technical baseline can reuse evidence for an ISMS, but it must add management system evidence.
3. Avoiding duplicate work. One access control test can support both a CIS safeguard and an ISO control theme.
4. Communicating with customers. Some buyers ask about ISO certification, while others ask about CIS implementation. A mapping explains the relationship.

Meridian uses CIS safeguards for technical work and maintains a separate ISMS layer for ISO. The mapping connects the two.

## Structure of each framework

CIS Controls v8.1 contains 18 Controls with safeguards. Implementation Groups IG1, IG2, and IG3 define subsets.

ISO/IEC 27001 defines requirements for establishing, implementing, maintaining, and continually improving an information security management system. Its clauses cover context, leadership, planning, support, operation, performance evaluation, and improvement. Annex A lists controls. The exact structure of Annex A depends on the edition and must be verified. The Statement of Applicability, abbreviated SoA, is a required document that lists included controls and the reasons for inclusion or exclusion.

> [!note]+ Management system versus control list
>
> A management system is a set of interrelated elements that set policy, assign roles, manage risk, and check results. A control list is a catalogue of safeguards. ISO is the former; CIS is closer to the latter.

## Mapping diagram

The diagram shows the relationship and the unmatched areas. It is analytical.

```mermaid
flowchart TD
  CIS["CIS Controls v8.1"] --> TECH["Technical and operational safeguards"]
  CIS --> IG["Implementation Groups"]
  ISO["ISO IEC 27001"] --> CLAUSES["Management system clauses"]
  ISO --> ANNEX["Annex A control themes"]
  ISO --> SOA["Statement of Applicability"]
  TECH --> ANNEX
  IG --> NONE1["No ISO equivalent found"]
  CLAUSES --> NONE2["No CIS equivalent found"]
  SOA --> NONE3["No CIS equivalent found"]
```

The diagram makes the asymmetry visible. CIS safeguards correspond largely to Annex A themes. ISO management clauses and the SoA have no CIS counterpart. Implementation Groups have no ISO counterpart.

A second diagram shows one control theme at two levels.

```mermaid
flowchart LR
  A["CIS access control safeguards"] --> B["ISO access control theme"]
  B --> C["Risk treatment and SoA decision"]
  C --> D["Management approval and review"]
```

The CIS side ends at the safeguard. The ISO side continues into risk treatment and governance.

## Overlapping themes

The following pairs overlap in intent. Labels are analytical.

| Theme | CIS side | ISO side | Label | Scope note |
|---|---|---|---|---|
| Asset inventory | Control 1 and Control 2 themes | Asset management theme | Substantive overlap | ISO expects defined ownership and handling |
| Access control | Control 5 and Control 6 themes | Access control theme | Direct overlap at theme level | ISO includes policy and review expectations |
| Cryptography | Control 3 and Control 10 themes | Cryptography theme | Substantive overlap | CIS gives concrete configuration guidance |
| Audit logging | Control 8 theme | Operations security theme | Substantive overlap | ISO also requires retention and protection of logs |
| Secure configuration | Control 4 theme | Operations and system acquisition themes | Substantive overlap | CIS references benchmarks |
| Incident management | Control 17 theme | Incident management theme | Substantive overlap | ISO adds management responsibilities |
| Continuity | Control 11 theme | Business continuity theme | Partial overlap | ISO expects a tested continuity process |
| Supplier security | Control 15 theme | Supplier relationships theme | Substantive overlap | ISO includes contractual and monitoring requirements |
| Awareness training | Control 14 theme | Human resource security theme | Substantive overlap | ISO covers onboarding and termination too |
| Compliance | Internal governance themes | Compliance theme | Contextual link | Different obligations and evidence |

## Differing requirements

1. Certifiability. ISO/IEC 27001 supports certification by an accredited body. CIS Controls have no certification scheme for the Controls themselves. CIS Benchmarks have separate conformance assessment tools, but that is a different program.
2. Risk treatment. ISO requires a risk assessment and a risk treatment process, with the SoA as a central record. CIS does not require a SoA.
3. Management system clauses. Context analysis, leadership, planning, support, internal audit, management review, and continual improvement have no direct CIS equivalent.
4. Statement of Applicability. This document records which Annex A controls apply and why. CIS has no equivalent document.
5. Scope definition. ISO requires a defined ISMS scope with boundaries and exclusions. CIS guidance addresses scope through Implementation Groups and asset classes, not through a formal ISMS boundary.
6. Prescription. CIS safeguards are more concrete. ISO control themes state what to achieve and leave implementation to the organization.
7. Evidence. ISO auditors look for management system records as well as control operation. A CIS assessment usually focuses on safeguard implementation.

## Requirements with no equivalent

- ISO management system clauses on context, leadership, planning, support, performance evaluation, and improvement have no CIS Control equivalent.
- The Statement of Applicability has no CIS equivalent.
- ISO certification and surveillance audits have no CIS counterpart.
- ISO internal audit and management review requirements have no direct CIS safeguard. See [[25-Internal-and-External-Audits]].
- CIS Implementation Groups IG1, IG2, and IG3 have no ISO equivalent.
- CIS safeguard identifiers and priority order have no ISO equivalent.
- CIS Benchmarks are a separate CIS program and are not part of ISO.

> [!important]+ Analytical statement
>
> These "no equivalent" findings are this note's analysis. Confirm them against the current official documents. ISO edition differences may change the Annex A structure.

## Interpreting partial mappings

Use three questions for each partial row.

1. Does the CIS safeguard cover the technical part of the ISO theme?
2. Which ISO expectations remain, such as ownership, documentation, or review?
3. Is the missing part evidenced elsewhere in the ISMS?

Meridian's continuity control is a good example. CIS Control 11 themes cover data recovery. The ISO continuity theme also expects a business continuity process with plans and tests. The technical backup job satisfied part of the theme. The documented continuity plan and test record were separate ISMS artifacts. The label stayed partial until those artifacts existed.

## Maintaining the mapping

- Pin the CIS version to v8.1. Pin the ISO edition after manual verification.
- Check the official CIS mapping resources when CIS publishes an update.
- Re-read the ISO standard when a new edition or amendment is confirmed.
- Review the SoA whenever a control changes. A mapping edit alone does not update the SoA.
- Set a recheck date. Meridian uses 2027-02-28 and earlier if either document changes.
- Keep a change log with reviewer and reason.

## False equivalence traps

- Claiming that implementing IG1 satisfies ISO certification. It does not. The management system is still required.
- Treating an ISO Annex A theme as identical to a CIS Control. Granularity and wording differ.
- Using an old edition's control numbers for the current certificate.
- Treating a CIS Benchmark scan as evidence of ISO conformity. It is only one input.
- Assuming that a mapped control needs no SoA entry. ISO still requires the decision record.

## Fictional example

In March 2026, Meridian's analyst mapped the internal control "backup jobs complete daily and restore is tested quarterly" to a CIS recovery theme and an ISO continuity theme. The label was partial. The scope note said that the technical job was covered but the business continuity plan and the test report were not. The SoA listed the control as included with a compensating measure.

The reviewer found a second issue. The ISO theme expected defined roles during a disruption. Meridian's runbook named a team, not a person. The team added named roles. The mapping remained partial because the annual test was still pending. That honest label helped the ISO stage 1 review focus on the real gap.

## Practical: mapping record with edition guard

The script below checks fictional mapping records for a pinned ISO edition and a non-empty scope note. It uses the standard library.

Purpose: prevent an ISO mapping from being used without a verified edition. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# iso_mapping_check.py
# Fictional data. NOT_TESTED unless executed locally.
import json

VERIFIED_EDITIONS = {"MANUAL_VERIFICATION_REQUIRED"}


def check(rows):
    issues = []
    for row in rows:
        identifier = row.get("mapping_id", "NO_ID")
        iso = row.get("iso", {})
        edition = str(iso.get("edition", ""))
        if edition not in VERIFIED_EDITIONS:
            issues.append(f"{identifier}: ISO edition not verified")
        if not row.get("scope_note"):
            issues.append(f"{identifier}: missing scope note")
        if row.get("claim") == "equivalent":
            issues.append(f"{identifier}: equivalence claim not allowed")
    return issues


if __name__ == "__main__":
    with open("cis_iso_mappings.json", encoding="utf-8") as handle:
        rows = json.load(handle)
    problems = check(rows)
    print("\n".join(problems) if problems else "OK")
```

Expected output format: one line per issue or `OK`. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: the script cannot judge mapping correctness. Testing method: add a row with `claim` set to `equivalent` and confirm an issue line. Validation status: NOT_TESTED.

## Summary

CIS Controls v8.1 and ISO/IEC 27001 overlap on technical control themes. ISO adds a certifiable management system with clauses, risk treatment, and a Statement of Applicability. CIS adds Implementation Groups and prioritized safeguards. Neither set of additions has a direct equivalent in the other. Use official CIS mapping resources as a starting point, verify the ISO edition manually, label analytical rows, and keep scope notes. Related comparisons are in [[39-ISO-27001-vs-NIST-CSF]] and [[37-CIS-vs-ISO-27001]] is part of the matrix in [[49-Master-Cross-Framework-Matrix]].

### Detailed worked mapping rows

The table below expands the themes into rows with scope notes. All rows are fictional and analytical. ISO references use theme names because the official page blocked automated fetches on 2026-11-27.

| Internal control | CIS v8.1 theme | ISO side | Label | Scope note |
|---|---|---|---|---|
| Asset inventory current | Control 1 | Asset management theme | Substantive | ISO expects ownership and handling rules |
| Software inventory current | Control 2 | Asset management theme | Substantive | CIS is more prescriptive about software |
| Data classified | Control 3 | Data handling theme | Substantive | ISO classification depends on risk assessment |
| Encryption at rest | Control 3 and 10 | Cryptography theme | Substantive | ISO leaves algorithm choice to the organization |
| MFA for administrators | Control 6 | Access control theme | Direct at theme level | Safeguard detail differs |
| Quarterly access review | Control 6 | Access control theme | Substantive | ISO also expects review records |
| Security awareness annual | Control 14 | Human resource theme | Substantive | ISO covers joining and leaving |
| Log retention and review | Control 8 | Operations security theme | Substantive | ISO expects log protection |
| Patch within 14 days | Control 7 | Operations security theme | Substantive | ISO does not set a cadence |
| Backup restore tested | Control 11 | Business continuity theme | Partial | ISO expects a full continuity plan |
| Vendor review annual | Control 15 | Supplier relationships theme | Substantive | ISO includes contract clauses |
| Incident timeline | Control 17 | Incident management theme | Substantive | ISO adds management roles |
| ISMS internal audit program | No equivalent | Performance evaluation clause | No equivalent | No CIS control requires an audit program |
| Statement of Applicability | No equivalent | Planning clause | No equivalent | CIS has no SoA concept |
| IG1 adoption | Implementation Group | No equivalent | No equivalent | Adoption subset only |

### What the official sources cover and what they do not

The CIS page states that the Controls are mapped to multiple frameworks and points to mapping resources. That supports the technical rows. It does not supply ISO management system evidence or a SoA.

The ISO official page returned HTTP 403 during research. No edition, amendment, or Annex A control number is asserted here. A team that needs exact references must buy or access the standard through its own channel and record the edition.

> [!warning]+ Copyright and access
>
> This note explains requirements in original words. It does not reproduce standard text. A full ISO standard is not publicly accessible through the official page used in this research.

### Five false equivalence scenarios for this pair

1. "IG1 implementation satisfies ISO certification." It does not. The management system clauses remain.
2. "A CIS safeguard is an Annex A control." The structures and levels differ.
3. "A CIS Benchmark scan proves ISO conformity." It is one technical input.
4. "A mapped control needs no SoA entry." ISO still requires the applicability decision.
5. "An old edition's control numbers are fine for a new certificate." Edition changes matter.

### Maintenance triggers for this pair

- A new CIS Controls version or revised mapping resource.
- Confirmation of an ISO edition or amendment after manual verification.
- A change to the ISMS scope.
- A change to the SoA.
- An internal audit finding that a mapped control did not operate.

A SoA change must trigger a mapping review. The reverse is not automatic. A mapping edit does not change the SoA.

### A fictional review dialogue

Reviewer: "You marked data classification as substantive overlap." Mapper: "CIS Control 3 addresses data classification and handling. ISO has a data handling theme." Reviewer: "Does ISO require the same classes?" Mapper: "No. It requires classification based on our risk assessment." Reviewer: "Keep substantive overlap and add that sentence to the scope note." The reviewer then challenged the ISMS internal audit row. The mapper had omitted it entirely. A missing management system element is a more serious mapping error than a wrong label.

### Detailed practical: SoA consistency check

The script below compares fictional mapping rows with a Statement of Applicability list. It uses the standard library.

```python
# soa_check.py
# Fictional data. NOT_TESTED unless executed locally.
import json


def check(rows, soa_included):
    issues = []
    included = set(soa_included)
    for row in rows:
        if row.get("iso_theme") and row.get("label") in {
            "Direct overlap", "Substantive overlap", "Partial overlap"
        }:
            if row["iso_theme"] not in included:
                issues.append(f"{row['control_id']}: theme not in SoA")
    return issues


if __name__ == "__main__":
    with open("iso_check.json", encoding="utf-8") as handle:
        data = json.load(handle)
    problems = check(data["rows"], data["soa_included"])
    print("\n".join(problems) if problems else "OK")
```

Purpose: find controls mapped to ISO themes that are missing from the SoA. Prerequisites: Python 3.8 or later and `iso_check.json`. Dependencies: none. No secrets. Expected output format: one line per issue or `OK`. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: a theme name match is not proof of SoA correctness. Testing method: remove a theme from the SoA list and confirm an issue line. Validation status: NOT_TESTED.

### Cross-pair consistency

An ISO theme mapped from CIS should appear consistently in [[39-ISO-27001-vs-NIST-CSF]], [[40-ISO-27001-vs-SOC-2]], [[42-SP-800-53-vs-ISO-27001]], [[43-OWASP-ASVS-vs-ISO-27001]], and [[45-PCI-DSS-vs-ISO-27001]]. If one note calls a theme a direct overlap and another calls it contextual, the master matrix in [[49-Master-Cross-Framework-Matrix]] will show the inconsistency. Meridian resolves such conflicts by reading both texts again and choosing the weaker label.

### Background: implementation guidance and management systems

CIS Controls are designed to be actionable. A safeguard can often be turned into a configuration check. ISO/IEC 27001 is designed to be certifiable. A clause requires evidence of a process, such as a review meeting or a risk assessment record. The two are complementary. A team cannot become certified by implementing safeguards alone, and it cannot secure systems by holding meetings alone.

This distinction is the source of most mapping errors. A technical safeguard mapped to a management clause will look similar at the title level. At the evidence level they are different objects. An auditor of the management system asks for minutes and decisions. An assessor of a safeguard asks for a setting and a test result.

### Worked example: supplier security

Meridian's supplier control has three facets. Vendors are assessed before onboarding. Contracts include security obligations. Vendor performance is reviewed annually. The CIS theme covers service provider management. The ISO supplier theme covers the same general area. The mapping is substantive overlap.

The ISO side expects the risk treatment decision to appear in the SoA. The CIS side does not. That is a separate record. The scope note names it. The team keeps the SoA entry even though the technical control passes.

A second facet, contract clauses, maps to the ISO theme but not to a specific CIS safeguard. The mapping row for contracts is partial. The owner is the legal lead, not the platform lead. This is a practical example of a facet changing the owner.

### Worked example: internal audit

Meridian runs internal audits for ISO. There is no CIS safeguard that says "run an internal audit." The row is no equivalent. The team records it so that a reader does not assume the CIS catalog covers it.

The audit also tests CIS safeguards. That is a use of the audit, not a mapping to it. A mapping row describes a requirement relationship. It does not describe how one work product can be used for another. Keeping those separate prevents confusion.

### Common questions

"Can we implement ISO Annex A controls without a management system?" A certification audit will not accept that. The clauses are required. The controls are selected through the SoA. Both are needed.

"Does CIS use a Statement of Applicability?" No. CIS uses Implementation Groups and asset classes to help an organization choose safeguards. That is a different decision mechanism.

"How do we handle edition uncertainty?" Use theme names, mark the row for manual verification, and do not assert a number. That is what this note does for ISO.

### Operational use

Meridian uses the mapping when preparing the SoA. For each Annex A theme, the team looks at the CIS-linked controls. If a theme has no linked control, the team either creates one or records why the theme is out of scope. The SoA then cites the reason. This uses the mapping as a design aid.

The mapping is also used in the internal audit plan. The auditor checks CIS safeguards and ISO management clauses separately. A finding in a mapped area is written once but tagged with both requirements. That reduces duplicate findings.

### Quick reference and final checks

Use the CIS side for technical safeguards. Use the ISO side for the management system. The official CIS page points to mapping resources. The ISO page could not be fetched during research, so edition claims are left for manual verification. Pin CIS to v8.1. Do not assert an ISO edition without verification.

Four checks catch most errors. First, confirm that a mapped ISO theme appears in the SoA. Second, confirm that every management clause has a no-equivalent or contextual row. Third, confirm that no Implementation Group has been mapped to an ISO control. Fourth, confirm that every row says analytical unless the publisher stated the link.

The pair is strongest for access, logging, configuration, incident, and supplier themes. It is weakest for clauses, the SoA, and certification. Those weak areas are the ones an auditor will ask about. A mapping that hides them creates a bad surprise. A mapping that names them turns the audit into a known conversation. See [[49-Master-Cross-Framework-Matrix]] for the aggregate view.

### One last check

Confirm that the mapping document states which CIS version and which ISO edition were used. If the ISO edition is not verified, say so on the first page. A reader who misses that statement may treat a theme name as an exact reference. That is the most common error in this pair.

## References

- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27. Official page states that the Controls are mapped to multiple frameworks and points to mapping resources.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition requires manual verification. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
