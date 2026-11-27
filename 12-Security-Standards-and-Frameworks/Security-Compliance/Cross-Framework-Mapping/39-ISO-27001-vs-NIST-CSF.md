---
title: ISO 27001 vs NIST CSF
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - iso-27001
  - nist-csf
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/27001
  - https://www.nist.gov/cyberframework
---

# ISO 27001 vs NIST CSF

This note maps ISO/IEC 27001 to NIST Cybersecurity Framework version 2.0. It covers why the mapping helps, where the documents overlap, where requirements differ, and which items have no equivalent. Labels are analytical unless an official source is named. The Meridian DataWorks example is fictional.

> [!info]+ Key idea
>
> ISO/IEC 27001 is a certifiable management system standard. NIST CSF 2.0 is a voluntary framework of outcomes. They overlap on security objectives, but ISO adds clauses, risk treatment, and certification, while CSF adds Profiles and Tiers.

## Version and source limitations

NIST CSF 2.0 is verified from the official NIST page on 2026-11-27. The page provides an Informative References section described as mappings between NIST resources and other frameworks. The ISO official page returned HTTP 403 during automated research on the same date. This note therefore does not assert an ISO edition or amendment. ISO-side references use theme names in original words and require manual verification.

> [!note]+ Use of NIST Informative References
>
> The NIST Informative References are the correct official starting point for this pair. They show how NIST resources overlap with other publications. They are not a substitute for reading ISO/IEC 27001.

## Why this mapping is useful

1. Two-way communication. ISO speaks the language of management systems and certification. CSF speaks the language of risk outcomes. A mapping lets both communities discuss one program.
2. Designing an ISMS with outcomes. An organization can use CSF Functions to structure its risk treatment and ISO clauses to govern the system.
3. Reducing duplicate assessments. A control test can support an ISO Annex A theme and a CSF outcome.
4. Board reporting. CSF Functions are intuitive for non-specialists. ISO clauses are familiar to auditors. A mapping translates between them.

Meridian uses ISO clauses for its management system and CSF Functions for board reporting. The mapping keeps the two consistent.

## Structure of each framework

ISO/IEC 27001 requires an information security management system. Its clauses cover context of the organization, leadership, planning, support, operation, performance evaluation, and improvement. Annex A lists control themes. The Statement of Applicability, abbreviated SoA, records which controls apply and why. Internal audit and management review are part of the system.

NIST CSF 2.0 has six Functions: Govern, Identify, Protect, Detect, Respond, and Recover. Functions contain Categories and Subcategories. Profiles are selected outcomes for a context. Tiers describe risk management maturity.

> [!important]+ Certification versus voluntary use
>
> ISO/IEC 27001 supports certification by an accredited certification body. NIST CSF 2.0 is voluntary guidance. A CSF Profile is not a certificate. Do not describe a CSF assessment as certification.

## Mapping diagram

The diagram shows the two structures and the unmatched areas. It is analytical.

```mermaid
flowchart TD
  ISO["ISO IEC 27001"] --> CLAUSES["Clauses 4 to 10"]
  ISO --> ANNEX["Annex A control themes"]
  ISO --> SOA["Statement of Applicability"]
  ISO --> CERT["Certification and surveillance"]
  CSF["NIST CSF 2.0"] --> GOV["Govern"]
  CSF --> ID["Identify"]
  CSF --> PR["Protect"]
  CSF --> DE["Detect"]
  CSF --> RS["Respond"]
  CSF --> RC["Recover"]
  CSF --> PROFILE["Profiles and Tiers"]
  CLAUSES --> GOV
  ANNEX --> PR
  ANNEX --> DE
  ANNEX --> RS
  SOA --> N1["No CSF equivalent"]
  CERT --> N2["No CSF equivalent"]
  PROFILE --> N3["No ISO equivalent"]
```

The diagram shows that ISO management clauses align mainly with Govern, while Annex A themes align with Protect, Detect, Respond, and Recover. The SoA, certification, Profiles, and Tiers sit outside the overlap.

A second diagram shows the risk loop in both frameworks.

```mermaid
flowchart LR
  A["ISO context and leadership"] --> B["ISO risk assessment and treatment"]
  B --> C["ISO Annex A controls"]
  C --> D["ISO internal audit and review"]
  D --> A
  E["CSF Govern outcomes"] --> F["CSF Identify and Protect outcomes"]
  F --> G["CSF Detect Respond Recover outcomes"]
  G --> E
```

Both are loops, but the ISO loop is a management system with required records. The CSF loop is a risk management model.

## Overlapping themes

| Theme | ISO side | CSF side | Label | Scope note |
|---|---|---|---|---|
| Risk management | Planning clauses | Govern and Identify outcomes | Substantive overlap | ISO defines a formal process and records |
| Asset management | Asset management theme | Identify asset outcomes | Substantive overlap | ISO expects ownership and handling rules |
| Access control | Access control theme | Protect identity and access outcomes | Direct overlap at theme level | Detail differs |
| Cryptography | Cryptography theme | Protect data security outcomes | Substantive overlap | CSF is outcome-based |
| Logging | Operations security theme | Detect monitoring outcomes | Substantive overlap | ISO also requires log protection |
| Incident management | Incident management theme | Respond and Recover functions | Substantive overlap | CSF separates response and recovery |
| Continuity | Business continuity theme | Recover outcomes | Partial overlap | ISO expects plans and tests |
| Supplier security | Supplier relationships theme | Govern supply chain outcomes | Substantive overlap | CSF 2.0 added supply chain emphasis |
| Awareness | Human resource security theme | Protect awareness outcomes | Substantive overlap | ISO covers the full employment lifecycle |
| Compliance | Compliance theme | Govern outcomes | Partial overlap | Obligations differ by jurisdiction |

The pairings are analytical navigational aids.

## Differing requirements

1. Certifiable management system. ISO requires documented clauses, audits, management reviews, and improvement. CSF has no such requirements.
2. Statement of Applicability. ISO requires a SoA. CSF has no equivalent document.
3. Internal audit. ISO requires a planned internal audit program. CSF recommends evaluation but does not require an audit function.
4. Profiles. CSF Profiles select outcomes for a specific context. ISO has no profile concept.
5. Tiers. CSF Tiers describe maturity of risk management practice. ISO has no maturity scale.
6. Normative versus voluntary. ISO requirements are normative for certification. CSF outcomes are voluntary unless adopted by contract or regulation.
7. Control detail. ISO Annex A themes are high level in some editions. CSF Subcategories are also outcomes. Both leave implementation to the organization. CIS or 800-53 often supply the detail.

## Requirements with no equivalent

- ISO clauses and the SoA have no CSF equivalent.
- ISO certification, surveillance audits, and accreditation have no CSF equivalent.
- ISO internal audit and management review requirements have no CSF equivalent. See [[25-Internal-and-External-Audits]].
- CSF Profiles have no ISO equivalent.
- CSF Tiers have no ISO equivalent.
- The CSF Govern Function as a named Function has no exact ISO clause counterpart, although several ISO clauses address governance topics.
- ISO's requirement for a documented scope with boundaries and exclusions has no direct CSF equivalent. A CSF Profile can describe scope, but it is not a required ISMS boundary.

> [!important]+ Analytical statement
>
> These findings are this note's analysis. ISO edition differences may change the Annex A structure. Verify with the current standard before formal use.

## Interpreting partial mappings

A partial mapping requires the scope note to name the missing piece. Example: Meridian mapped its incident response control to an ISO incident theme and a CSF Respond outcome. The technical detection and escalation steps matched. The ISO theme also expected documented roles, legal reporting considerations, and a post-incident review. Those were separate ISMS documents. The label remained partial.

Use this test: if the ISO-side expectation requires a management record that does not appear in the CSF outcome, the mapping cannot be direct. Name the record.

## Maintaining the mapping

- Pin CSF to 2.0. Pin the ISO edition after manual verification.
- Consult the NIST Informative References when NIST updates them.
- Re-read ISO material when a new edition or amendment is confirmed.
- Review the SoA when the mapping changes. A mapping edit does not update the SoA.
- Keep a recheck date. Meridian uses 2027-02-28 and earlier if either publisher changes.
- Track reviewer and change reason.

## False equivalence traps

- Claiming that a CSF Profile equals ISO certification. It does not.
- Treating ISO clauses as CSF Categories. The structures differ.
- Assuming NIST Informative References prove ISO conformity. They show overlap only.
- Using an unverified ISO edition in a mapping row.
- Saying that an organization "is CSF compliant." CSF is a framework of outcomes; describe the Profile and use instead.

## Fictional example

Meridian's board asked how the ISMS related to the NIST CSF profile it used internally. The analyst produced a one-page comparison. It showed ISO clauses mapped to Govern, Annex A themes mapped to Protect, Detect, Respond, and Recover, and four items with no equivalent: SoA, certification, Profiles, and Tiers. The board understood that certification and the profile were different things.

One reviewer objected to a row that marked the ISO compliance theme as a direct overlap with a CSF Govern outcome. The scope note was empty. The analyst added a note that ISO compliance obligations are jurisdiction-specific and that the CSF outcome covers risk management communication generally. The label changed to contextual link.

## Practical: a profile versus SoA comparison

The script below reads fictional data and reports which framework elements are missing from each side. It uses the standard library.

Purpose: make the unmatched elements explicit in a review. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# iso_csf_gap.py
# Fictional data. NOT_TESTED unless executed locally.
import json

ISO_ONLY = ["Statement of Applicability", "Certification", "Internal audit program"]
CSF_ONLY = ["Profile", "Tier"]


def compare(iso_elements, csf_elements):
    return {
        "iso_only": [x for x in ISO_ONLY if x not in iso_elements],
        "csf_only": [x for x in CSF_ONLY if x not in csf_elements],
    }


if __name__ == "__main__":
    with open("framework_elements.json", encoding="utf-8") as handle:
        data = json.load(handle)
    print(compare(data["iso"], data["csf"]))
```

Expected output format: a dictionary with two lists. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: the lists are hardcoded for this teaching example. Testing method: add `Profile` to the CSF list and confirm it disappears from `csf_only`. Validation status: NOT_TESTED.

## Summary

ISO/IEC 27001 and NIST CSF 2.0 overlap on security objectives but have different purposes. ISO is a certifiable management system with clauses, a SoA, and audits. CSF is a voluntary outcome framework with Profiles and Tiers. Use NIST Informative References as the official starting point, verify ISO editions manually, label analytical rows, and state every unmatched element. Related notes are [[37-CIS-vs-ISO-27001]], [[41-NIST-CSF-vs-SOC-2]], and [[49-Master-Cross-Framework-Matrix]].

### Detailed worked mapping rows

The table below expands the pair into rows with scope notes. ISO references use theme names because the edition requires manual verification. All labels are analytical.

| ISO side | CSF 2.0 area | Label | Scope note |
|---|---|---|---|
| Context of the organization clause | Govern outcomes | Substantive | ISO requires documented boundaries |
| Leadership clause | Govern outcomes | Substantive | ISO assigns management responsibilities |
| Planning clause | Govern and Identify outcomes | Substantive | ISO requires a formal risk process |
| Support clause | Protect awareness outcomes | Contextual | ISO covers resources and competence |
| Operation clause | Protect and Detect outcomes | Substantive | Operational planning differs in detail |
| Performance evaluation clause | Evaluation in Govern and Detect | Contextual | ISO requires internal audit and review |
| Improvement clause | Govern outcomes | Partial | CSF does not require a formal improvement process |
| Asset management theme | Identify asset outcomes | Substantive | CSF is outcome-based |
| Access control theme | Protect identity and access outcomes | Direct at theme level | Detail differs |
| Cryptography theme | Protect data security outcomes | Substantive | ISO leaves implementation open |
| Operations security theme | Detect monitoring outcomes | Substantive | ISO includes log protection |
| Incident management theme | Respond outcomes | Substantive | ISO adds governance roles |
| Business continuity theme | Recover outcomes | Partial | ISO expects plans and tests |
| Supplier relationships theme | Govern supply chain outcomes | Substantive | CSF 2.0 added governance emphasis |
| Statement of Applicability | No equivalent | No equivalent | No CSF document of this type |
| No ISO equivalent | Profile | No equivalent | Profile is a CSF construct |
| No ISO equivalent | Tier | No equivalent | Tier is a maturity model |

### What the official sources cover and what they do not

The NIST CSF page explicitly offers Informative References described as mappings. Those references help a reader find related NIST and other publications. They are informative. They do not create ISO requirements.

The ISO page returned HTTP 403 on 2026-11-27. No edition or amendment is asserted. A mapping row that uses a theme name is deliberately less precise than one using a numbered control. Precision must wait for verification.

### Five false equivalence scenarios for this pair

1. "A CSF Profile equals ISO certification." One is a selected outcome set; the other is an audit result.
2. "ISO clauses are CSF Categories." They are different structures.
3. "An Informative Reference proves ISO conformity." It shows overlap only.
4. "An unverified ISO edition number is safe to use." Edition changes alter control structure.
5. "A CSF Tier describes ISMS maturity." Tiers are a CSF concept with no ISO scale.

### Maintenance triggers for this pair

- NIST updates CSF material or Informative References.
- An ISO edition or amendment is confirmed.
- The organization publishes a new Target Profile.
- The ISMS scope changes.
- A surveillance audit raises a nonconformity in a mapped area.

A nonconformity matters. If the ISMS fails in an area mapped to a CSF outcome, the mapping may have overstated coverage.

### A fictional review dialogue

Reviewer: "You mapped the improvement clause to a Govern outcome as substantive." Mapper: "Both address continual improvement." Reviewer: "Does CSF require a documented improvement process with records?" Mapper: "No. It describes outcomes." Reviewer: "Change to partial and state that the ISO records are separate." The reviewer also asked why no row existed for Tiers. "No equivalent is a valid row. Write it down so readers do not assume you forgot."

### Detailed practical: management record check

The script below checks whether fictional ISO management records exist for mapped areas. It uses the standard library.

```python
# management_records.py
# Fictional data. NOT_TESTED unless executed locally.
NEEDED = ["scope_statement", "risk_assessment", "soa",
          "internal_audit_plan", "management_review_minutes"]


def missing(present):
    return [item for item in NEEDED if item not in present]


if __name__ == "__main__":
    present = ["scope_statement", "risk_assessment", "internal_audit_plan"]
    print(missing(present))
```

Purpose: reveal management system artifacts with no CSF counterpart. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a list of missing records. With the values above, `soa` and `management_review_minutes` appear. This output is illustrative and was not produced by execution. Error handling: an empty list means all fictional records are present. Security considerations: internal fictional data only. Limitations: the script checks names, not quality. Testing method: add `soa` to the list and confirm it disappears. Validation status: NOT_TESTED.

### Background: management system and outcome framework

ISO/IEC 27001 and NIST CSF 2.0 are often described as similar. That description is only half true. They cover similar security topics. They are different kinds of documents. ISO is a standard against which an organization can be certified. CSF is a framework an organization uses to understand and improve risk management.

The practical consequence appears in evidence. For ISO, an auditor asks for a scope statement, a risk assessment, a treatment decision, internal audit results, and management review minutes. For CSF, an assessor asks which outcomes are achieved and which profile was selected. The first requires management records. The second requires an outcome assessment. One cannot be substituted for the other.

### Worked example: access control at two levels

Meridian's access control work includes a policy, a joiner process, a leaver process, quarterly reviews, and MFA. Each facet maps differently. The policy maps to an ISO access control theme and a leadership clause. The leaver process maps to the access theme and a Protect outcome. The review maps to the access theme and a Protect outcome. MFA maps to cryptography and access themes and an identity outcome.

Four rows, each with a scope note. The ISO side also expects the control to appear in the SoA. The CSF side does not. The scope note records that difference. A single "access control maps to Protect" row would have hidden the SoA requirement.

### Worked example: internal audit revisited

ISO requires an internal audit program. The NIST CSF has no equivalent requirement. The team records a no-equivalent row. The internal audit still tests controls that map to CSF outcomes. That is a use of the audit, not a mapping. A reader who understands the distinction will not claim that the CSF requires an audit function.

See [[25-Internal-and-External-Audits]] for how Meridian runs the program.

### Common questions

"Is CSF a lighter version of ISO?" No. It is a different kind of document. A lightweight ISMS is not the same as a CSF profile.

"Can a CSF profile become an ISMS scope?" The profile can inform the risk assessment. It is not a scope statement. The scope needs boundaries and exclusions.

"Do Informative References prove anything?" They show how NIST resources overlap with other publications. They are informative, not normative.

### Operational use

Meridian uses the ISO clauses to govern and the CSF Functions to explain. The board sees the Functions. The certification body sees the clauses and the SoA. The mapping lets the same control be described in both places without changing its meaning. It does not let one report replace the other.

### Additional operational detail

Meridian uses this pair in two recurring activities. The first is the annual management review. The review asks whether the ISMS achieved its objectives. The CSF profile provides a second view of the same outcomes. The two views are placed side by side. Differences are discussed rather than reconciled by editing one document.

The second activity is customer due diligence. A customer asks for the organization's CSF profile and its ISO certificate. The mapping explains that the profile is an internal selection of outcomes and the certificate is an external opinion about a management system. Showing both is useful. Describing one as proof of the other is not.

### Ten questions to ask about a row

1. Which ISO clause or Annex A theme is meant?
2. Which CSF Function and Category are meant?
3. Is the ISO edition verified?
4. Is the CSF version pinned to 2.0?
5. Is the label the weakest honest label?
6. Is there a scope note?
7. Does the ISO side require a record that the CSF side does not?
8. Is the CSF outcome an internal target or a contract term?
9. Is the row marked analytical?
10. When was it last reviewed?

A row that fails any question is flagged. The most common failure is the seventh question. ISO often requires a record where CSF states an outcome. The team must name that record in the scope note.

### A note on profiles

A current profile describes where the organization is. A target profile describes where it wants to be. Neither is a certificate. A team can publish a profile internally. It cannot issue one to a customer as an assurance product. Meridian labels its profile as internal and dates it.

### A note on certification

Certification covers the management system within a scope. It does not cover every CSF outcome. A certification body may test controls that overlap with CSF outcomes. That overlap does not turn the certificate into a CSF assessment. The two remain separate.

### Closing interpretation

The pair is strongest for security objectives and weakest for management system elements and CSF-specific constructs. The SoA, certification, internal audit, and management review have no CSF equivalent. Profiles and Tiers have no ISO equivalent. Those gaps are stable. A change in ISO edition could change Annex A structure. A change in CSF material could change outcome wording. Both events trigger a review.

### Quick reference and final checks

Use ISO for the management system and certification. Use CSF for outcomes and profiles. Pin CSF to 2.0. Verify the ISO edition manually. Use NIST Informative References as a starting point. Never call a Profile a certificate. Never map the SoA to a CSF outcome. Never treat a Tier as an ISO maturity level.

Four checks catch most errors. First, confirm every Annex A theme in scope appears in the SoA. Second, confirm that management clauses have a no-equivalent or contextual row. Third, confirm that Profile and Tier have no ISO equivalent. Fourth, confirm that every row says analytical unless a publisher stated the link.

The pair is strongest for access, asset, log, incident, and supplier themes. It is weakest for the clause structure, the SoA, certification, Profiles, and Tiers. Those five gaps are separate workstreams. See [[40-ISO-27001-vs-SOC-2]] for the comparison with an attestation report.

### One last check

Confirm that the mapping states which side is voluntary and which side supports certification. A reader who misses that distinction may describe a CSF profile as a certificate. The sentence belongs on the cover of the mapping document, not in a footnote.

### Closing sentence

An honest mapping states what it cannot do. It cannot turn a profile into a certificate, or a certificate into a profile. Keep both documents and let each speak for itself.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27. Informative References section described as mappings.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
