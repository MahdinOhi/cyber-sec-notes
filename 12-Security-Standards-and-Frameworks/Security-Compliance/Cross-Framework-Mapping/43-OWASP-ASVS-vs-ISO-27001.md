---
title: OWASP ASVS vs ISO 27001
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - owasp-asvs
  - iso-27001
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-application-security-verification-standard/
  - https://www.iso.org/standard/27001
---

# OWASP ASVS vs ISO 27001

This note maps the OWASP Application Security Verification Standard, abbreviated ASVS, to ISO/IEC 27001. It explains why the mapping helps, where the documents overlap, where they differ, and which elements have no equivalent. The relationship labels are analytical. The Meridian DataWorks example is fictional.

> [!info]+ Key idea
>
> ASVS 5.0.0 is a detailed set of verification requirements for web applications. ISO/IEC 27001 is a certifiable management system. ASVS supplies application-level detail that ISO themes leave open. Certification and management clauses have no ASVS equivalent.

## Verified versions and source limits

The OWASP ASVS project page was fetched successfully on 2026-11-27. It identifies ASVS 5.0.0, published 30 May 2025, as the stable release. It also confirms that requirement identifiers use the form v<version>-<chapter>.<section>.<requirement>, and it recommends the version prefix in references. This note uses version-tagged form where it names an identifier and does not reproduce requirement text.

The ISO official page returned HTTP 403 on 2026-11-27. This note does not assert an ISO edition, amendment, or Annex A control number. ISO references use theme names in original words.

> [!note]+ Official mapping status
>
> Some editions of ASVS include mapping appendices. No edition-specific appendix was verified during this research. Treat every row in this note as analytical and check the downloaded ASVS package for an official appendix before formal use.

## Why this mapping is useful

1. Filling application detail. ISO themes say what to achieve. ASVS states how to verify an application control.
2. Secure development programs. A team can use ISO for governance and ASVS for application testing.
3. Procurement. ASVS can specify verification requirements in contracts for software suppliers. ISO can govern the supplier relationship.
4. Evidence. An ASVS test report supports the ISO themes for system acquisition and operations.

Meridian uses ASVS for its analytics platform and ISO for the ISMS. The mapping connects application tests to management system records.

## Structure of each framework

ASVS 5.0.0 organizes requirements into chapters and sections. Examples of themes include encoding and sanitization, injection prevention, authentication, session management, access control, cryptography, error handling, data protection, and configuration. Each requirement has a versioned identifier. ASVS defines verification levels so that a team can choose a depth appropriate to the application. Exact level definitions must be read in the official document.

ISO/IEC 27001 requires an information security management system with clauses for context, leadership, planning, support, operation, performance evaluation, and improvement. Annex A lists control themes. The Statement of Applicability, abbreviated SoA, records which controls apply. Certification is performed by an accredited body.

## Mapping diagram

```mermaid
flowchart TD
  ASVS["OWASP ASVS 5.0.0"] --> APP["Application verification requirements"]
  ASVS --> LEVELS["Verification levels"]
  ASVS --> TEST["Test procedures"]
  ISO["ISO IEC 27001"] --> CLAUSES["Management system clauses"]
  ISO --> ANNEX["Annex A control themes"]
  ISO --> SOA["Statement of Applicability"]
  ISO --> CERT["Certification"]
  APP --> ANNEX
  TEST --> CLAUSES
  LEVELS --> N1["No ISO equivalent"]
  SOA --> N2["No ASVS equivalent"]
  CERT --> N3["No ASVS equivalent"]
```

The diagram shows that ASVS requirements feed Annex A themes and test records feed the operation clause. Verification levels, the SoA, and certification have no counterpart.

A second diagram shows one application control at two levels.

```mermaid
flowchart LR
  A["ASVS authentication requirement"] --> B["Test result in application pipeline"]
  B --> C["ISO access control theme"]
  C --> D["Risk treatment and SoA entry"]
```

The ASVS side ends at a test result. The ISO side continues into risk treatment and governance.

## Overlapping areas

| Theme | ASVS side | ISO side | Label | Scope note |
|---|---|---|---|---|
| Authentication | Authentication requirements | Access control theme | Substantive overlap | ASVS states verification detail |
| Authorization | Access control requirements | Access control theme | Substantive overlap | ISO is higher level |
| Injection prevention | Encoding and injection requirements | Secure development theme | Substantive overlap | ASVS is testable and specific |
| Cryptography | Cryptography requirements | Cryptography theme | Substantive overlap | ASVS covers algorithm use and key handling |
| Session management | Session requirements | Access control theme | Partial overlap | ISO themes are broader |
| Error handling | Error and logging requirements | Operations security theme | Substantive overlap | ISO also requires log protection |
| Data protection | Data protection requirements | Data handling themes | Substantive overlap | Scope differs by data type |
| Configuration | Configuration requirements | Operations security theme | Substantive overlap | ASVS focuses on application settings |
| Secure development lifecycle | Verification across the build | System acquisition theme | Partial overlap | ISO covers the full lifecycle |
| Supplier software | Verification of third-party components | Supplier relationships theme | Contextual link | Different mechanisms |

## Differing requirements

1. Scope. ASVS applies to web applications and web services. ISO/IEC 27001 applies to an organization's information security management system.
2. Normative status. ISO is a certifiable standard. ASVS is an open standard used for verification and procurement, not certification of a management system.
3. Granularity. ASVS requirements are testable statements. ISO themes and clauses set objectives and processes.
4. Verification levels. ASVS lets a team select a level. ISO has no level concept for individual requirements.
5. Management system. ISO requires leadership, planning, internal audit, management review, and improvement. ASVS has none of these.
6. Statement of Applicability. ISO requires a SoA. ASVS has no equivalent.
7. Identifier format. ASVS uses version-prefixed numeric identifiers. ISO control numbering depends on edition.

## Requirements with no equivalent

- ASVS verification levels have no ISO equivalent.
- ASVS test procedures have no direct ISO equivalent, although they can serve as evidence.
- The ASVS version-tagged requirement identifiers have no ISO counterpart.
- ISO management system clauses have no ASVS equivalent.
- The Statement of Applicability has no ASVS equivalent.
- ISO certification and surveillance audits have no ASVS equivalent.
- ISO internal audit and management review have no ASVS equivalent. See [[25-Internal-and-External-Audits]].
- ISO risk treatment and the ISMS scope have no ASVS equivalent.

> [!important]+ Analytical statement
>
> These findings are this note's analysis. Check the ASVS package for an official mapping appendix and verify the ISO edition manually before formal use.

## Interpreting partial mappings

A partial row names the missing part. Example: Meridian mapped an ASVS session management requirement to an ISO access control theme. The application test confirmed session expiry. The ISO theme also expected a policy for access granted to third parties and periodic review. Those were ISMS documents, not application tests. The label stayed partial.

The secure development lifecycle row was partial because ASVS verification covered the built application. The ISO system acquisition theme also expected requirements definition, supplier agreements, and acceptance criteria. Meridian had those in a separate process.

## Maintaining the mapping

- Pin ASVS to 5.0.0. Record the version prefix in every identifier reference.
- Verify the ISO edition manually and pin it.
- Check the official ASVS downloads when OWASP publishes a new release. Requirement identifiers can change between versions.
- Re-read ISO material when a new edition is confirmed.
- Keep a recheck date. Meridian uses 2027-02-28 and sooner if either document changes.
- Record reviewer and reason for every row change.

## False equivalence traps

- Claiming that passing ASVS Level 2 satisfies ISO certification. It does not.
- Treating an ASVS identifier as an ISO control number. The schemes are unrelated.
- Using an ASVS mapping appendix from an older version with ASVS 5.0.0.
- Assuming application tests satisfy the ISO risk treatment process. They are evidence, not governance.
- Ignoring management system clauses because application tests look complete.

## Fictional example

In May 2026, Meridian ran an ASVS verification on its analytics platform. The team produced a report with version-tagged identifiers. The analyst mapped the authentication and access control results to ISO access control themes. The label was substantive overlap. The scope note said that the ASVS tests covered the application, while the ISO theme also covered identity governance for staff.

A second row involved cryptography. The ASVS tests covered transport protection and storage encryption. The ISO cryptography theme also expected key management policy. Meridian had a key management procedure but no evidence of annual review. The label stayed partial. The reviewer assigned the review to the platform lead. This is the same pattern seen in [[33-Gap-Assessment-Case-Study]].

## Practical: version-tagged reference check

The script below checks fictional ASVS references for the version prefix recommended by OWASP. It uses the standard library.

Purpose: prevent identifiers from an older ASVS version being used with 5.0.0. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# asvs_ref_check.py
# Fictional data. NOT_TESTED unless executed locally.
import json

PREFIX = "v5.0.0-"


def check(rows):
    issues = []
    for row in rows:
        reference = str(row.get("asvs_reference", ""))
        if not reference.startswith(PREFIX):
            issues.append(f"{row.get('mapping_id', 'NO_ID')}: missing ASVS version prefix")
    return issues


if __name__ == "__main__":
    with open("asvs_iso.json", encoding="utf-8") as handle:
        rows = json.load(handle)
    problems = check(rows)
    print("\n".join(problems) if problems else "OK")
```

Expected output format: one line per issue or `OK`. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: the script does not verify that the identifier exists in ASVS 5.0.0. Testing method: add a reference without the prefix and confirm an issue line. Validation status: NOT_TESTED.

## Summary

ASVS 5.0.0 and ISO/IEC 27001 overlap on application security themes but differ in scope, status, granularity, and governance. Verification levels, test procedures, the SoA, certification, and management clauses have no equivalent across the pair. Pin both versions, use version-tagged ASVS references, verify ISO editions manually, and label analytical rows. Related notes are [[44-OWASP-ASVS-vs-SP-800-53]] and [[49-Master-Cross-Framework-Matrix]].

### Detailed worked mapping rows

The table below expands the pair into rows with scope notes. ASVS 5.0.0 identifiers are shown in version-tagged form where a theme is clear. Exact identifiers must be confirmed in the official document. All labels are analytical.

| ASVS theme | ISO side | Label | Scope note |
|---|---|---|---|
| Authentication requirements | Access control theme | Substantive | ISO is higher level |
| Session management | Access control theme | Partial | ISO does not specify session mechanics |
| Authorization | Access control theme | Substantive | Granularity differs |
| Encoding and injection | System acquisition theme | Substantive | ASVS is testable |
| Cryptography use | Cryptography theme | Substantive | Key management policy is separate |
| Error handling and logging | Operations security theme | Substantive | ISO expects log protection |
| Data protection | Data handling themes | Substantive | Scope differs by data type |
| Configuration | Operations security theme | Substantive | ASVS focuses on applications |
| Dependency verification | Supplier relationships theme | Contextual | Different mechanisms |
| Verification levels | No ISO equivalent | No equivalent | No ISO level scheme |
| Version-tagged identifiers | No ISO equivalent | No equivalent | Different identifier systems |
| No ASVS equivalent | Management clauses | No equivalent | ASVS has no governance system |
| No ASVS equivalent | Statement of Applicability | No equivalent | No ASVS applicability record |
| No ASVS equivalent | Certification | No equivalent | ASVS is not a management system certificate |

### What the official sources cover and what they do not

The OWASP ASVS page confirms ASVS 5.0.0 and the version-tagged requirement format. It also confirms that some editions provide CSV and JSON requirement lists. A mapping appendix may exist in a downloaded package. None was verified during this research.

The ISO page returned HTTP 403. No edition is asserted. Rows use theme names and require manual verification before formal use.

### Five false equivalence scenarios for this pair

1. "Passing an ASVS level satisfies ISO certification." It does not.
2. "An ASVS identifier is an ISO control number." The schemes are unrelated.
3. "Application tests satisfy the risk treatment process." They are evidence, not governance.
4. "An older ASVS mapping appendix works with 5.0.0." Requirement identifiers change between versions.
5. "ISO management clauses are covered because the application is secure." Governance is separate.

### Maintenance triggers for this pair

- OWASP publishes a new ASVS release.
- An ISO edition or amendment is confirmed.
- The application architecture changes.
- The verification level changes.
- A test result reveals a gap in an ISO-relevant area.

The verification-level trigger is specific to this pair. Moving from one level to another changes which requirements are in scope. A mapping built for one level may not apply to another.

### A fictional review dialogue

Reviewer: "You mapped session management as substantive." Mapper: "ASVS verifies session expiry and reuse rules. ISO has an access control theme." Reviewer: "Does the theme specify session handling?" Mapper: "No, it states the access objective." Reviewer: "Then partial. Name the uncovered mechanics." The reviewer also asked why the management clauses had no row. The mapper said they were out of scope. "Out of scope for ASVS, yes. But the matrix needs the row marked no equivalent so readers do not assume coverage."

### Detailed practical: verification-level scope

The script below lists fictional ASVS requirements included at different levels. It uses the standard library.

```python
# asvs_levels.py
# Fictional data. NOT_TESTED unless executed locally.
requirements = [
    {"id": "v5.0.0-1.2.5", "level": 1},
    {"id": "v5.0.0-2.1.1", "level": 2},
    {"id": "v5.0.0-3.1.1", "level": 1},
]


def at_level(items, level):
    return [item["id"] for item in items if item["level"] <= level]


if __name__ == "__main__":
    print(at_level(requirements, 1))
```

Purpose: show how a verification level changes the requirement set. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a list of requirement identifiers. With the values above, two identifiers appear. This output is illustrative and was not produced by execution. The identifiers are fictional examples of the format, not verified requirement content. Error handling: a missing `level` raises `KeyError`. Security considerations: internal fictional data only. Limitations: the sample is not a real ASVS list. Testing method: change the level to 2 and confirm three identifiers. Validation status: NOT_TESTED.

### Background: verification detail and governance

ASVS is a testable standard for web applications. ISO/IEC 27001 is a governance standard for an organization. A team can use both without conflict. ASVS answers the question "does this application meet verification requirements?" ISO answers "does the organization manage information security risk?"

The most useful combination is in procurement. A contract can cite a verification level from ASVS and a management system from ISO. The supplier then knows both what to build and how its organization should be governed. Neither statement replaces the other.

### Worked example: authentication in detail

Meridian's application authentication has four facets. Passwords meet length rules. MFA is available. Sessions expire after inactivity. Failed logins are logged. Each facet maps to an ASVS theme. The password and MFA facets map to the ISO access control theme. The session facet maps partially because ISO does not specify session mechanics. The logging facet maps to the operations theme.

The team wrote four rows. The session row stayed partial. The scope note named the uncovered mechanics. The ISO SoA entry for access control referenced all four facets but noted that session details come from ASVS. That is a clean division of detail.

### Worked example: the SoA entry

A reviewer asked why the team mapped a verification level to ISO. The answer was that it had not. The row was no equivalent. The verification level is an ASVS construct. It helps the team choose depth. It does not appear in the ISMS.

The SoA records that application security controls are included. It does not record an ASVS level. Keeping the level out of the SoA avoids a false claim about ISO requirements.

### Common questions

"Does ASVS replace secure development procedures?" No. It provides requirements and verification. The organization still needs a development process.

"Which ASVS level should be used?" That is a risk decision based on the application. It is not an ISO decision.

"How do version tags help?" They prevent an identifier from an older release being used with a new one. OWASP recommends the v<version> prefix. This note follows that advice.

### Operational use

Meridian links ASVS test results to its canonical control catalog. A passing test produces evidence for one control. The control maps to an ISO theme. The evidence record keeps the ASVS version. A reviewer can trace from an ISO theme to a test result and back.

### Additional operational detail

Meridian uses this pair in its software procurement process. A supplier is asked for two things. The first is an ASVS verification report at an agreed level. The second is evidence of an information security management system. The mapping lets the procurement team check that the two requests do not overlap in a confusing way. They cover different objects. One tests an application. The other describes a management system.

The fictional 2026 procurement questionnaire had six questions about application verification and eight about governance. No question asked for the same evidence twice. That was a deliberate design choice based on the mapping.

### Ten questions to ask about a row

1. Which ASVS version and requirement are meant?
2. Which ISO clause or theme is meant?
3. Is the ISO edition verified?
4. Is the verification level stated?
5. Is the label the weakest honest label?
6. Is there a scope note?
7. Does the ISO side require a management record?
8. Does the ASVS test cover the whole application in scope?
9. Is the row marked analytical?
10. When was it last reviewed?

The eighth question matters because an application can have several components. Meridian's analytics platform had a web interface and an API. The ASVS report covered the web interface. The API was covered by a separate test. The mapping row named both artifacts.

### A note on verification levels

A verification level is a statement about how deeply an application was tested. It is not a level of certification. It is not an ISO maturity level. A supplier that says "ASVS Level 2 certified" is using the wrong words. The correct statement is that the application was verified against ASVS at a stated level.

### A note on identifiers

OWASP recommends a lowercase v prefix with the version. This note follows that rule. An identifier without a version prefix is ambiguous once a new ASVS release appears. Meridian's evidence store rejects unversioned identifiers. That simple rule prevented two stale rows in 2026.

### Closing interpretation

The pair overlaps on application security themes and diverges on governance. Verification levels, version-tagged identifiers, the SoA, certification, and management clauses have no cross-equivalent. Use the pair to connect test results to governance records. Do not use it to claim that a test result is a management system opinion.

### Quick reference and final checks

Use ASVS 5.0.0 to verify web application controls. Use ISO/IEC 27001 to govern the organization. Pin ASVS to 5.0.0 and use version-prefixed identifiers. Verify the ISO edition manually. Check the downloaded ASVS package for an official mapping appendix before claiming any row is official.

Five checks catch most errors. First, confirm that verification levels have no ISO equivalent. Second, confirm that the SoA and management clauses have no ASVS equivalent. Third, confirm that the ASVS test covers every component in scope. Fourth, confirm that every identifier carries a version prefix. Fifth, confirm that no test result is described as certification.

The strongest overlap is in authentication, access, injection, cryptography, logging, and configuration. The weakest areas are governance and assurance. A supplier that presents an ASVS report and an ISO certificate should be told that they answer different questions. Meridian's procurement process used exactly that distinction in the fictional case.

### A note on application scope

An application can have several components. A verification report may cover only one. Meridian's fictional analytics platform had a web interface and an API. The ASVS report covered both in separate test runs. The mapping row named both artifacts. A reader who assumes one report covers the whole platform will overstate coverage.

### A note on development

ASVS is most useful when requirements are written into the development lifecycle. A test performed only before release gives a snapshot. A test performed in the pipeline gives a history. Both are valid. The evidence record must state when the test ran and which version of the requirement was used.

### One last check

Confirm that every ASVS identifier in the mapping carries the v5.0.0 prefix. An unversioned identifier could belong to an older release. The cost of adding the prefix is one line of text. The cost of a wrong identifier in a customer report is much higher.

### Closing sentence

An honest pair separates application verification from organizational governance. A passing test is not a certificate. A certificate is not a test. The mapping helps a reader hold both facts at once.

### Reminder

ASVS 5.0.0 was verified from the official project page. The ISO edition was not verified. State both facts whenever this mapping is shared.

## References

- [OWASP ASVS official page](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27. ASVS 5.0.0 and version-tagged identifier format confirmed.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
- [OWASP home page](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
