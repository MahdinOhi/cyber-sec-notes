---
title: Master Cross-Framework Matrix
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - master-matrix
  - false-equivalence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.nist.gov/cyberframework
  - https://www.iso.org/standard/27001
  - https://www.pcisecuritystandards.org/document_library/
  - https://owasp.org/www-project-application-security-verification-standard/
  - https://attack.mitre.org/resources/versions/
---

# Master Cross-Framework Matrix

This note is the master index for the 14 cross-framework pair comparisons in this module. It gives a single view of where the frameworks overlap, where they differ, and where no equivalent exists. It also states the rules for using the matrix. All relationship labels are analytical. The fictional Meridian DataWorks example is invented.

> [!info]+ Key idea
>
> The master matrix is a navigation tool, not an equivalence table. Every cell links two frameworks by theme and states a relationship label. No cell transfers compliance from one framework to another.

## Scope of the matrix

The matrix covers 13 pair notes and this master view. The pairs are:

1. [[36-CIS-vs-NIST-CSF]] — CIS Controls v8.1 to NIST CSF 2.0.
2. [[37-CIS-vs-ISO-27001]] — CIS Controls v8.1 to ISO/IEC 27001.
3. [[38-CIS-vs-NIST-SP-800-53]] — CIS Controls v8.1 to NIST SP 800-53 Rev. 5.
4. [[39-ISO-27001-vs-NIST-CSF]] — ISO/IEC 27001 to NIST CSF 2.0.
5. [[40-ISO-27001-vs-SOC-2]] — ISO/IEC 27001 to SOC 2.
6. [[41-NIST-CSF-vs-SOC-2]] — NIST CSF 2.0 to SOC 2.
7. [[42-SP-800-53-vs-ISO-27001]] — NIST SP 800-53 Rev. 5 to ISO/IEC 27001.
8. [[43-OWASP-ASVS-vs-ISO-27001]] — OWASP ASVS 5.0.0 to ISO/IEC 27001.
9. [[44-OWASP-ASVS-vs-SP-800-53]] — OWASP ASVS 5.0.0 to NIST SP 800-53 Rev. 5.
10. [[45-PCI-DSS-vs-ISO-27001]] — PCI DSS v4.0.1 to ISO/IEC 27001.
11. [[46-PCI-DSS-vs-SP-800-53]] — PCI DSS v4.0.1 to NIST SP 800-53 Rev. 5.
12. [[47-ATT-CK-vs-NIST-CSF]] — MITRE ATT&CK v20.1 to NIST CSF 2.0.
13. [[48-ATT-CK-vs-CIS-Controls]] — MITRE ATT&CK v20.1 to CIS Controls v8.1.

The principles are in [[35-Mapping-Principles-and-Limitations]]. The fictional program that uses the matrix is in [[31-Fictional-Organization-Case-Study]] and [[32-Control-Mapping-Case-Study]].

## Verified versions

| Framework | Version | Verification status on 2026-11-27 |
|---|---|---|
| CIS Controls | v8.1 | Verified from official CIS page |
| NIST CSF | 2.0 | Verified from official NIST page |
| NIST SP 800-53 | Rev. 5 with Update 1 | Verified from NIST CSRC page |
| PCI DSS | v4.0.1 | Verified from PCI SSC document library |
| OWASP ASVS | 5.0.0, published 30 May 2025 | Verified from official ASVS page |
| MITRE ATT&CK | v20.1, released 2026-10-13 | Verified from MITRE version history |
| ISO/IEC 27001 | Edition not asserted | ISO page returned HTTP 403; manual verification required |
| SOC 2 criteria | Revision not asserted | AICPA article paths returned HTTP 404; manual verification required |

## The relationship vocabulary

The five labels are analytical. They are defined in [[35-Mapping-Principles-and-Limitations]].

| Label | Short meaning |
|---|---|
| Direct overlap | Same safeguard at similar detail |
| Substantive overlap | Same intent, different detail or scope |
| Partial overlap | Only a slice is covered |
| Contextual link | Related topic, not the same obligation |
| No equivalent | No matching item found |

Every row also carries a confidence value and a scope note. A row without a scope note is incomplete.

## Why a master matrix is useful

1. One place to check. A control owner can see which frameworks a control touches without opening thirteen notes.
2. Duplicate work detection. If the same gap appears in several pairs, fix the cause once.
3. Scope conversations. The matrix shows where boundaries differ, such as CDE versus ISMS scope.
4. Audit preparation. A team can see which frameworks share evidence and which need separate artifacts.
5. Governance. The board can see that one control program serves several obligations without believing the obligations are identical.

## The master view

The table below is a thematic summary. Each cell gives the dominant relationship for that theme based on the pair notes. It is analytical and fictional in its wording. It is not a substitute for the detailed pair notes.

| Theme | CIS / CSF | CIS / ISO | CIS / 800-53 | ISO / CSF | ISO / SOC 2 | CSF / SOC 2 | ASVS / ISO | PCI / ISO | ATT&CK / CSF |
|---|---|---|---|---|---|---|---|---|---|
| Asset inventory | Substantive | Substantive | Substantive | Substantive | Contextual | Substantive | Contextual | Contextual | Contextual |
| Access control | Direct | Direct | Direct | Direct | Substantive | Direct | Substantive | Direct | Substantive |
| Logging and monitoring | Substantive | Substantive | Substantive | Substantive | Substantive | Substantive | Substantive | Substantive | Substantive |
| Vulnerability management | Substantive | Substantive | Substantive | Substantive | Substantive | Substantive | Contextual | Substantive | Contextual |
| Incident response | Substantive | Substantive | Substantive | Substantive | Substantive | Substantive | Contextual | Substantive | Substantive |
| Recovery and continuity | Partial | Partial | Substantive | Partial | Partial | Partial | Contextual | Substantive | Substantive |
| Supplier and supply chain | Substantive | Substantive | Substantive | Substantive | Substantive | Substantive | Contextual | Substantive | Contextual |
| Governance and risk | Substantive | Substantive | Contextual | Substantive | Substantive | Substantive | Contextual | Contextual | No equivalent |
| Application verification | Partial | Contextual | Substantive | Contextual | Contextual | Contextual | Substantive | Contextual | Contextual |
| Payment card scope | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent |
| Profiles, tiers, or groups | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent | No equivalent |
| Adversary techniques | Contextual | Contextual | Contextual | Contextual | Contextual | Contextual | No equivalent | No equivalent | Substantive |

The table shows a consistent pattern. Technical control themes overlap broadly. Management constructs and domain-specific validation mechanisms do not.

> [!warning]+ The matrix is not an equivalence table
>
> A "Direct overlap" cell is a navigation shortcut. It does not mean the two requirements impose the same obligation, use the same test, or accept the same evidence. Read the pair note before acting.

## Mapping diagram

The diagram shows the master network of relationships. It is simplified and analytical.

```mermaid
flowchart TD
  CIS["CIS Controls v8.1"] --> CSF["NIST CSF 2.0"]
  CIS --> ISO["ISO IEC 27001"]
  CIS --> SP["SP 800-53 Rev 5"]
  CSF --> ISO
  CSF --> SOC["SOC 2"]
  ISO --> SOC
  SP --> ISO
  ASVS["OWASP ASVS 5.0.0"] --> ISO
  ASVS --> SP
  PCI["PCI DSS v4.0.1"] --> ISO
  PCI --> SP
  ATT["ATT CK v20.1"] --> CSF
  ATT --> CIS
```

Each arrow is one pair note. Arrows are undirected in meaning. The direction in the note title is for reading order only.

A second diagram shows the two classes of content in the matrix.

```mermaid
flowchart LR
  A["Shared technical themes"] --> B["High overlap"]
  C["Management and domain-specific constructs"] --> D["No equivalent"]
  B --> E["Reuse evidence carefully"]
  D --> F["Build separate artifacts"]
```

This is the core lesson of the whole mapping set. Technical themes can share evidence. Management and domain-specific constructs need their own work.

## Overlapping areas across all pairs

The themes that recur with substantive overlap are:

- Access control and identity.
- Audit logging and monitoring.
- Configuration management.
- Vulnerability management.
- Incident response.
- Data protection and cryptography.
- Supplier and supply chain security.
- Network and boundary controls.
- Secure configuration of systems.
- Awareness and training.

These are the areas where one safeguard can support several frameworks. Meridian uses these overlaps to keep one control catalog.

## Differing requirements across all pairs

The recurring differences are:

- Prescriptive requirements versus outcome-based frameworks.
- Certifiable management systems versus voluntary guidance.
- Attestation reports versus certificates.
- Catalog selection, baselines, and tailoring versus fixed safeguard lists.
- Adversary behavior descriptions versus defensive controls.
- Application-level verification versus system-level controls.
- Payment-specific scope and validation artifacts.
- Version and identifier schemes that do not align.

## Requirements with no equivalent

The table below collects the unmatched constructs. Each one needs separate work.

| Construct | Framework that has it | No equivalent in |
|---|---|---|
| Implementation Groups IG1 IG2 IG3 | CIS Controls | ISO, SOC 2, ATT&CK, PCI, ASVS |
| Profiles and Tiers | NIST CSF 2.0 | ISO, SOC 2, CIS, ATT&CK |
| Statement of Applicability | ISO/IEC 27001 | SOC 2, SP 800-53, PCI, ASVS, CIS |
| Certification and surveillance | ISO/IEC 27001 | SOC 2, CSF, CIS, ATT&CK |
| Type I and Type II reports | SOC 2 | ISO, CSF, CIS |
| Availability, Processing Integrity, Privacy criteria | SOC 2 | ISO 27001, CSF |
| Service commitments and system description | SOC 2 | ISO, CSF |
| Baselines and tailoring | SP 800-53 | CIS, ISO, PCI, ASVS |
| RMF authorization decision | SP 800-53 | ISO, PCI, CIS |
| Privacy control family | SP 800-53 | CIS, ISO 27001 |
| CDE, SAQ, ROC, AOC, QSA, ASV | PCI DSS | ISO, CSF, CIS, ATT&CK, ASVS |
| Verification levels and version-tagged identifiers | OWASP ASVS | ISO, CSF, 800-53 |
| Tactics, techniques, and data components | ATT&CK | All defensive frameworks |
| Govern and Recover Functions | NIST CSF 2.0 | ATT&CK |

This list is analytical. Verify before formal use.

## Interpreting partial mappings

Apply the same five rules in every pair note.

1. Name the covered slice.
2. Name the uncovered slice.
3. State whether the gap matters for the organization's scope.
4. Assign an owner.
5. Set a target date or a risk acceptance decision.

Meridian used this rule on its PCI testing row. The internal scans covered part of Requirement 11. ASV scans and segmentation testing were missing. The row stayed partial until both artifacts existed.

## Maintaining the matrix

- Pin every version. The version table above is the current record.
- Check official sources on a quarterly schedule and when any publisher releases an update.
- Re-read the pair note affected by a change. Do not edit only the master table.
- Keep a change log with date, reason, rows changed, and reviewer.
- Set an annual full review with control owners and an independent reviewer.
- Remove a matrix row only when the underlying requirement no longer exists. Record the reason.

## False equivalence checklist

Before using a matrix row, ask:

- Did I read both requirements, not just their titles?
- Are the versions pinned?
- Is the direction stated?
- Is there a scope note?
- Is the relationship label the weakest honest label?
- Is any uncovered part named?
- Am I about to present this row as an audit opinion?
- Has the row been reviewed since the last framework update?

If any answer is no, stop and fix the row.

## Fictional example

Meridian used the master matrix for its 2026 readiness program. The matrix showed that access control evidence could be reused for CIS, ISO, SOC 2, and PCI. It also showed that the SoA, the SOC 2 report, and the PCI AOC needed separate artifacts. The team scheduled them separately.

One error was caught in review. The analyst had marked the master cell for ISO certification and SOC 2 as a direct overlap. The reviewer pointed to the "no equivalent" list. The cell was changed to a note that both are assurance products but issue different outputs. That correction prevented a misleading slide in the board pack.

## Practical: validating the master matrix

The script below checks fictional matrix rows for required fields and forbidden equivalence claims. It uses the standard library.

Purpose: keep the master matrix honest before publication. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# matrix_validate.py
# Fictional data. NOT_TESTED unless executed locally.
import json

LABELS = {"Direct overlap", "Substantive overlap",
          "Partial overlap", "Contextual link", "No equivalent"}


def check(rows):
    issues = []
    for row in rows:
        identifier = row.get("pair", "NO_PAIR")
        if row.get("label") not in LABELS:
            issues.append(f"{identifier}: invalid label")
        if not row.get("scope_note"):
            issues.append(f"{identifier}: missing scope note")
        if not row.get("versions"):
            issues.append(f"{identifier}: versions not pinned")
        text = str(row.get("scope_note", "")).lower()
        if "equivalent" in text and "no equivalent" not in text:
            issues.append(f"{identifier}: unapproved equivalence wording")
    return issues


if __name__ == "__main__":
    with open("master_matrix.json", encoding="utf-8") as handle:
        rows = json.load(handle)
    problems = check(rows)
    print("\n".join(problems) if problems else "OK")
```

Expected output format: one line per issue or `OK`. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: the script checks form, not truth. Testing method: add a row with `label` set to `equivalent` and confirm an issue line. Validation status: NOT_TESTED.

## Summary

The master matrix links 13 pair notes and the principles note. Technical themes overlap broadly across frameworks. Management systems, assurance products, domain-specific scope, and adversary behavior knowledge do not have equivalents. Use the vocabulary of overlap, never equivalence. Pin versions, require scope notes, review on change, and apply the false equivalence checklist. Start with [[35-Mapping-Principles-and-Limitations]] and go to a pair note for any real decision.

### How to read a master cell

A cell in the master table sums up many pair rows. It is a starting point, not a conclusion. Read it in four steps.

1. Find the cell that matches your theme.
2. Open the pair note named in the scope section.
3. Read the detailed rows and the scope notes for your actual requirement.
4. Check the version table before using any reference.

A cell that says substantive overlap may still hide a gap. The pair note names the gap. The master table exists to get the reader to the pair note quickly.

> [!important]+ Master table warning
>
> The master table is a map of a map. It is two steps removed from the source documents. Never cite it as an authority. Cite the official framework documents and the version date.

### The source hierarchy

Meridian uses a strict hierarchy when a question arises.

1. Official framework document, with edition and version.
2. Official mapping published by a framework owner.
3. Pair note in this module, with its scope notes.
4. Master matrix cell.
5. Community or vendor material, used only as a lead.

A lower source cannot overrule a higher one. If a master cell conflicts with an official document, the cell is wrong. Open a change log entry and fix it.

### Detailed fictional decision walkthrough

A customer asked Meridian whether its ISO work covered a SOC 2 Availability commitment. The analyst started at the master cell for Recovery and Continuity. It read partial. The analyst opened [[40-ISO-27001-vs-SOC-2]] and found the row for continuity and Availability. The scope note said that the ISO continuity theme did not cover contractual uptime promises. The analyst told the customer that a separate availability control and evidence set existed. The question was answered without claiming equivalence.

A second question asked whether CIS IG1 covered NIST CSF Tiers. The master cell for Profiles, tiers, or groups read no equivalent. The analyst opened [[36-CIS-vs-NIST-CSF]] and confirmed that IG1 is a safeguard subset and a Tier is a maturity scale. The answer was no, and both concepts kept their own documents.

### Maintenance across fourteen notes

A version change in one framework can affect several pair notes. The matrix lists which notes to check.

| Framework event | Pair notes to recheck |
|---|---|
| CIS Controls update | 36, 37, 38, 48 |
| NIST CSF update | 36, 39, 41, 47 |
| ISO edition confirmed | 37, 39, 40, 42, 43, 45 |
| SOC 2 guidance change | 40, 41 |
| SP 800-53 update | 38, 42, 44, 46 |
| ASVS release | 43, 44 |
| PCI DSS update | 45, 46 |
| ATT&CK release | 47, 48 |

A single event can touch six notes. Meridian tracks the review with a change log entry per affected note. A partial review creates an inconsistent matrix.

### Detailed practical: consistency scan

The script below checks fictional matrix cells for labels that conflict with pair notes. It uses the standard library.

```python
# consistency_scan.py
# Fictional data. NOT_TESTED unless executed locally.
matrix = {
    ("CIS", "CSF", "Access"): "Direct overlap",
    ("ISO", "SOC2", "Continuity"): "Partial overlap",
}


def conflict(cells, pairs):
    issues = []
    for key, master_label in cells.items():
        pair_label = pairs.get(key)
        if pair_label and pair_label != master_label:
            issues.append(f"{key}: master={master_label} pair={pair_label}")
    return issues


if __name__ == "__main__":
    pairs = {("CIS", "CSF", "Access"): "Direct overlap",
             ("ISO", "SOC2", "Continuity"): "Substantive overlap"}
    print(conflict(matrix, pairs))
```

Purpose: find master cells that drift from their pair notes. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a list of conflict lines. With the values above, the ISO and SOC 2 cell appears. This output is illustrative and was not produced by execution. Error handling: a missing pair entry is skipped. Security considerations: internal fictional data only. Limitations: the script compares labels, not reasoning. Testing method: align the two labels and confirm an empty list. Validation status: NOT_TESTED.

### Final checklist before using the matrix

- Is the question about navigation or about compliance? The matrix only answers the first.
- Are the versions pinned and current?
- Has the relevant pair note been read?
- Does the scope note cover the actual requirement?
- Is any uncovered part assigned to an owner?
- Has the row been reviewed since the last framework change?
- Are you about to call a partial mapping equivalent? Stop if yes.

If all seven answers are acceptable, the matrix has done its job. It pointed to the right place and did not overclaim.

### Background: what a master view can and cannot do

A master matrix compresses fourteen comparisons into one page. Compression is useful and lossy. The master cell records a dominant relationship for a theme. The pair note records the individual rows with scope notes. The source documents record the exact requirements.

A reader should treat the matrix as an index. It answers the question "which pair note should I open?" It does not answer "are we compliant?" That question needs a test, evidence, and an authorized opinion.

The matrix also reveals patterns that pair notes hide. A theme with substantive overlap in many pairs is a good candidate for a canonical control. A construct with no equivalent in every pair is a separate workstream. Meridian used both observations when designing its program.

### A second fictional decision

A supplier asked Meridian whether its SOC 2 report covered ISO certification. The analyst looked at the master cell for assurance products. It read no equivalent. The analyst opened [[40-ISO-27001-vs-SOC-2]] and found the explanation of certificates and reports. The answer was no, with a short explanation of each product. The supplier accepted the answer. A weaker mapping would have produced a misleading promise.

### A note on themes

The themes in the master table are analytical groupings. They are not official categories from any framework. They exist to make navigation possible. A reader who needs an exact requirement must use the pair note and then the source document. The matrix never cites a requirement identifier. That is deliberate.

### Maintenance discipline

Meridian reviews the matrix annually and after any framework update. The review has three passes. The first pass checks versions. The second pass checks that every cell still matches its pair note. The third pass asks control owners whether the themes still reflect their controls. A failed pass blocks publication of a new version.

The matrix is dated on every page. An undated matrix is unsafe because the frameworks change. A dated matrix can be retired when a new version appears.

### Quick reference and final checks

The matrix has thirteen pair notes and one principles note. Read the principles note first. Use the matrix only to find the right pair note. Never cite a master cell as an authority. Cite the official framework documents and the version date.

Five checks catch most errors. First, confirm that the version table matches the current verified versions. Second, confirm that each master cell still matches its pair note. Third, confirm that every no-equivalent construct has a separate workstream. Fourth, confirm that no row uses the word equivalent. Fifth, confirm that the recheck date has not passed.

The recurring pattern is simple. Technical themes overlap broadly. Management systems, assurance products, domain-specific scope, and adversary knowledge do not. A program should reuse evidence in the first group and build separate artifacts for the second. That is the whole practical lesson of the mapping set.

### A note on use in meetings

Meridian opens its quarterly mapping review with the master table. The table takes one slide. The discussion then moves to the pair notes for any cell that changed. This keeps meetings short. A meeting that starts with the source documents never finishes. A meeting that starts with the matrix and ends with the source documents gets both speed and accuracy.

### One last check

Confirm that the matrix is dated and that the recheck date has not passed. An undated matrix invites a reader to assume it is current. A dated matrix tells the reader exactly when it stopped being authoritative. That is the simplest maintenance control available.

### Closing sentence

An honest master matrix is dated, sourced, and modest. It points to pair notes and refuses to be cited as authority. That is its whole job.

### Reminder

Every cell is analytical. The master matrix is a navigation aid and must never be cited as an authority.

## References

- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27. Informative References section described as mappings.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [OWASP ASVS official page](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27. ASVS 5.0.0 confirmed.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE. Accessed 2026-11-27. ATT&CK v20.1 confirmed.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 Update 1](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
