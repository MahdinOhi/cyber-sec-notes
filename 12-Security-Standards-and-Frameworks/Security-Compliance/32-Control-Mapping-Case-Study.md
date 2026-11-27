---
title: Control Mapping Case Study
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - control-mapping
  - case-study
  - crosswalk
  - canonical-controls
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.nist.gov/cyberframework
  - https://www.pcisecuritystandards.org/document_library/
---

# Control Mapping Case Study

This note follows the fictional Meridian DataWorks team as it builds a control crosswalk. It explains the steps, the relationship labels, the review process, and the errors the team found. All data is fictional. The mapping method is analytical and is labelled as such.

> [!info]+ Key idea
>
> Meridian wrote one internal control catalog and mapped it to several frameworks. The catalog became the single place to implement and test a safeguard. Mappings were labeled by strength, not treated as equal. Every mapping recorded the framework version.

## The problem the team faced

Meridian needed SOC 2, ISO/IEC 27001, and PCI DSS v4.0.1, and it used NIST CSF 2.0 and CIS Controls v8.1 as internal guides. Writing separate control sets for each framework would create five programs. Each would need its own owners, tests, and evidence. The team expected drift between them within months.

Daniel Okafor proposed a canonical catalog. A canonical control is one internal statement of a safeguard in the organization's own words. External requirements link to it. One test then produces evidence for several requirements.

> [!warning]+ Mapping is not equivalence
>
> A canonical control can overlap several requirements. That does not make the requirements identical. A mapping is a navigation aid. It is not a claim that two frameworks demand the same thing. See [[35-Mapping-Principles-and-Limitations]].

## Step 1: define the canonical catalog

The team wrote 38 controls. Each entry had six fields: identifier, title, theme, owner, test method, and evidence requirement. The eight themes are governance and risk, assets, identity, data, configuration, monitoring, vendors, and continuity.

Writing the catalog came before mapping. The team found that starting from a framework produced catalog entries that were copies of external text. Starting from its own operations produced controls that staff recognized.

Example fictional entry:

```json
{
  "control_id": "C-LOG-02",
  "title": "Security events are retained and reviewable for the audit period",
  "theme": "Logging and monitoring",
  "owner": "Security operations lead",
  "test_method": "Query log platform for retention setting and sample events",
  "evidence_requirement": "Retention configuration export plus sampled events"
}
```

Fictional data. The title is written in the team's words. No external text is copied.

## Step 2: choose relationship labels

The team needed a vocabulary that did not imply equality. It adopted five labels. The labels are analytical definitions created for this vault.

| Label | Meaning | Rule for use |
|---|---|---|
| Direct overlap | Both texts address the same safeguard at a similar level | Use only after reading both texts |
| Substantive overlap | The intent is the same but detail or scope differs | Most mappings fall here |
| Partial overlap | Only a slice of one requirement is covered | State the uncovered slice |
| Contextual link | Related topic but not the same obligation | Use for orientation only |
| No equivalent | No matching requirement was found | State the gap explicitly |

> [!important]+ Analytical classification
>
> These five labels are this vault's own tool. No framework publishes them. Do not present a label as an official classification.

The team also recorded a confidence value: high, medium, or low. Low confidence meant that the mapper had not read the authoritative text and needed a review.

## Step 3: gather official sources

Meridian used official material where it existed.

- CIS Controls v8.1. The official page states that the Controls are mapped to and referenced by multiple frameworks and that v8.1 realigned mappings to NIST CSF 2.0. The team downloaded the official package and used its mapping tables. Exact safeguard identifiers were checked in that document, not guessed.
- NIST CSF 2.0. The NIST page provides an Informative References section described as mappings. The team used the current reference tables and recorded the version.
- PCI DSS v4.0.1. The team used the document library for requirement structure and testing procedures. It did not reproduce the text.
- OWASP ASVS. The official project page confirms that requirements have versioned identifiers in the form v<version>-<chapter>.<section>.<requirement>. The team used version-tagged references.
- ISO/IEC 27001 and AICPA material. Official pages blocked automated fetches on 2026-11-27. The team recorded its ISO and SOC 2 mappings as analytical pending manual verification.

## Step 4: build the crosswalk

The crosswalk is a table with one row per canonical control and one column per framework. Cells contain a requirement reference and a relationship label.

Illustrative fictional rows:

| Control | CIS v8.1 | NIST CSF 2.0 | ISO 27001 | SOC 2 TSC | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| C-ACC-04 Leaver access removed | Control 5 and Control 6 themes | Protect function, identity and access outcomes | Access control topic, edition pending | Common Criteria access area | Requirement 8 theme |
| C-LOG-02 Events retained | Control 8 theme | Detect function, monitoring outcomes | Operations security topic, edition pending | Common Criteria monitoring area | Requirement 10 |
| C-DAT-03 Encryption at rest | Control 3 theme | Protect function, data security outcomes | Cryptography topic, edition pending | Confidentiality criterion | Requirement 3 |
| C-VEN-01 Vendor review | Control 15 theme | Govern function, supply chain outcomes | Supplier relationships topic, edition pending | Common Criteria vendor area | Requirement 12 |

Fictional crosswalk. Framework cells use themes and function names rather than guessed identifiers. Edition-specific detail for ISO and AICPA is pending manual verification. No cell claims equivalence.

## Step 5: analyze overlap and gaps

The team counted cells by label. The fictional result:

- Direct overlap: 12 cells.
- Substantive overlap: 96 cells.
- Partial overlap: 47 cells.
- Contextual link: 21 cells.
- No equivalent: 14 cells.

The count was a prompt for discussion, not a score. The team asked why each "no equivalent" cell existed. Four cases stood out.

1. CIS Implementation Groups, abbreviated IG1, IG2, and IG3, have no exact equivalent in ISO or SOC 2. They are adoption tiers for the Controls.
2. SOC 2 Availability, Processing Integrity, and Privacy criteria have no direct ISO/IEC 27001 Annex A equivalent. ISO 27001 is a security management system standard.
3. PCI DSS scope concepts such as the cardholder data environment, abbreviated CDE, SAQ, ROC, and ASV have no equivalent in the ISO ISMS or NIST CSF. They are payment-specific validation mechanisms.
4. MITRE ATT&CK tactics and techniques describe adversary behavior. They have no governance or policy equivalent in the other frameworks.

The analysis is documented in [[33-Gap-Assessment-Case-Study]] and in the individual mapping notes from [[36-CIS-vs-NIST-CSF]] through [[48-ATT-CK-vs-CIS-Controls]].

## The mapping workflow diagram

```mermaid
flowchart TD
  A["Write canonical controls"] --> B["Gather official framework sources"]
  B --> C["Record framework versions"]
  C --> D["Draft cell mappings"]
  D --> E["Assign relationship label"]
  E --> F["Mark confidence and reviewer"]
  F --> G["Review with control owners"]
  G --> H["Resolve disagreements"]
  H --> I["Validate against official mapping sources"]
  I --> J["Publish crosswalk with version date"]
  J --> K["Schedule recheck on framework update"]
```

The loop back is implicit. Any framework update restarts the review at step B. A crosswalk without a version date is a stale document.

## Step 6: review with owners

A mapper can misread a requirement. Meridian sent each canonical control to its owner for confirmation. Owners answered three questions:

1. Is the control description accurate?
2. Does the mapped requirement actually apply to us?
3. What part of the requirement is not covered?

The review found two errors. A SOC 2 criterion had been linked to a control that only covered part of it. A PCI DSS requirement had been marked as a direct overlap when the company's compensating control meant the implementation differed. Both were corrected before the crosswalk was published.

> [!note]+ Owner review is not auditor approval
>
> An owner confirms operational truth. An auditor may still disagree. Meridian recorded both views in the crosswalk notes.

## Step 7: validate against official mappings

Where an official mapping existed, the team compared its crosswalk with it. Differences were not automatically errors. Official mappings often work at a different granularity. A difference triggered a note explaining the choice.

For CIS to NIST CSF, the official CIS material was the starting point. For NIST CSF Informative References, the NIST tables were the starting point. For pairs with no official mapping verified, the team labeled every row analytical.

## Common errors the team made

- Copying framework text into the catalog. Fixed by rewriting in the team's words.
- Treating a high-level theme as a full requirement. Fixed by recording partial overlap.
- Ignoring versions. Fixed by adding a version field to every cell.
- Mapping to a framework the company did not use. Fixed by narrowing the scope.
- No expiry on the mapping. Fixed by a scheduled recheck.
- Using the crosswalk as an audit report. Fixed by a warning on the document cover.

## Practical: a crosswalk validator

The script below checks a fictional crosswalk CSV for missing labels and missing versions. It uses the standard library.

Purpose: catch incomplete mapping rows before review. Prerequisites: Python 3.8 or later and a CSV file. Dependencies: none. No secrets are used.

```python
# crosswalk_check.py
# Fictional data. NOT_TESTED unless executed locally.
import csv

ALLOWED = {"Direct overlap", "Substantive overlap",
           "Partial overlap", "Contextual link", "No equivalent"}


def check(path):
    problems = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            if row["label"] not in ALLOWED:
                problems.append(f"{row['control_id']}: bad label")
            if not row["version"]:
                problems.append(f"{row['control_id']}: missing version")
            if row["confidence"] not in {"high", "medium", "low"}:
                problems.append(f"{row['control_id']}: bad confidence")
    return problems


if __name__ == "__main__":
    issues = check("crosswalk.csv")
    print("\n".join(issues) if issues else "OK")
```

Example `crosswalk.csv` with fictional rows:

```csv
control_id,framework,reference,label,version,confidence
C-ACC-04,CIS v8.1,Identity and access theme,Substantive overlap,v8.1,medium
C-LOG-02,SOC 2 TSC,Monitoring area,Partial overlap,manual check required,low
C-DAT-03,PCI DSS v4.0.1,Requirement 3,Direct overlap,v4.0.1,high
```

Expected output format: one line per problem, or `OK`. With these rows, the second row has low confidence but a version string, so the output is `OK` if all fields are present. This output is illustrative and was not produced by execution. Error handling: a missing file raises `FileNotFoundError`. A missing column raises `KeyError` in the row access. A production version should validate headers. Security considerations: the file is internal and contains no secrets. Limitations: the script cannot judge whether a mapping is correct. Testing method: add a row with an invalid label and confirm a problem line. Validation status: NOT_TESTED.

## Governance of the crosswalk

Meridian treats the crosswalk as a controlled document.

- Owner: compliance lead.
- Reviewers: control owners and the internal auditor.
- Version: date plus framework versions.
- Change rule: any framework update triggers review.
- Distribution: internal, with a read-only published copy.
- Warning: mappings are navigation aids, not equivalence claims.

## Summary

Meridian built one canonical control catalog and mapped it to five framework views. It used relationship labels instead of equality claims, recorded versions, reviewed with owners, and validated against official sources where they existed. Gaps were listed explicitly. The crosswalk became a maintenance task, not a one-time deliverable. The master view in [[49-Master-Cross-Framework-Matrix]] aggregates this work across all pairs.

### Rules for writing canonical controls

The team adopted five writing rules for the catalog.

1. State one outcome per control. A control that does two things cannot be tested with one method.
2. Use the company's own words. Copying external text creates copyright risk and hides whether the team understands the control.
3. Name a person, not a department.
4. State the test method and the evidence requirement in the same record.
5. Record the framework versions separately from the control text.

Rule 4 changed the team's habit. Previously, evidence was decided during the audit. That led to scramble and to evidence that did not match the control. With the evidence requirement written in the catalog, the control owner knew what to produce all year.

### Anatomy of a mapping cell

A mapping cell is more than a reference. The team used six fields.

| Field | Example |
|---|---|
| Source reference | Internal control C-ACC-04 |
| Target reference | SOC 2 Common Criteria access area |
| Direction | Internal to SOC 2 |
| Label | Substantive overlap |
| Confidence | Medium |
| Scope note | Internal control covers staff, not contractors |

A cell without a scope note is rejected at review. The scope note is where honesty lives. A cell that says direct overlap with no note is usually a guess.

The target reference uses a theme name in this case because AICPA article paths returned HTTP 404 during research on 2026-11-27. The team did not invent a criterion number. It recorded the name and a manual verification task.

### Official versus analytical decision rule

The team applied a simple decision rule.

- If the framework publisher states the exact link, mark the row `official` and cite the source.
- If the link comes from a vendor or community page, mark it `analytical` and cite nothing as official.
- If the link comes from the team's reading, mark it `analytical` and name the reviewer.

An official starting point does not make derived rows official. CIS publishes mappings to other frameworks, and NIST publishes Informative References. Those sources cover specific pairs and versions. A team that extends them creates analytical work.

> [!important]+ Version trap
>
> CIS Controls v8.1 realigned mappings to NIST CSF 2.0. A mapping built for CSF 1.1 must not be reused for 2.0 without review. The team found two stale rows in its first draft.

### An expanded fictional crosswalk

The table below shows sixteen canonical controls and their framework links. It is fictional and uses theme names, not guessed identifiers.

| Control | Theme | CIS v8.1 | CSF 2.0 | ISO | SOC 2 | PCI v4.0.1 |
|---|---|---|---|---|---|---|
| C-GOV-01 Risk register maintained | Governance | Governance theme | Govern | Planning clause | Risk criteria | Requirement 12 |
| C-GOV-02 Policies approved annually | Governance | Governance theme | Govern | Leadership clause | Control environment | Requirement 12 |
| C-AST-01 Asset inventory current | Assets | Control 1 | Identify | Asset theme | Security criteria | Requirement 2 |
| C-AST-02 Software inventory current | Assets | Control 2 | Identify | Asset theme | Security criteria | Requirement 2 |
| C-ACC-01 Joiner process defined | Identity | Control 5 | Protect | Access theme | Access criteria | Requirement 8 |
| C-ACC-04 Leaver removal in five days | Identity | Control 5 and 6 | Protect | Access theme | Access criteria | Requirement 8 |
| C-ACC-05 Quarterly access review | Identity | Control 6 | Protect | Access theme | Access criteria | Requirement 7 |
| C-DAT-01 Data classified | Data | Control 3 | Identify | Data theme | Confidentiality | Requirement 3 |
| C-DAT-03 Encryption at rest | Data | Control 3 | Protect | Cryptography | Confidentiality | Requirement 3 |
| C-CHG-01 Change evaluated | Configuration | Control 4 | Protect | Operations theme | Change criteria | Requirement 6 |
| C-CHG-02 Approval recorded | Configuration | Control 4 | Protect | Operations theme | Change criteria | Requirement 12 |
| C-LOG-01 Logs collected | Logging | Control 8 | Detect | Operations theme | Monitoring criteria | Requirement 10 |
| C-LOG-02 Logs retained and reviewed | Logging | Control 8 | Detect | Operations theme | Monitoring criteria | Requirement 10 |
| C-VEN-01 Vendor reviewed | Vendors | Control 15 | Govern | Supplier theme | Vendor criteria | Requirement 12 |
| C-BCP-01 Restore tested | Continuity | Control 11 | Recover | Continuity theme | Availability | Requirement 11 |
| C-IR-01 Incident timeline kept | Monitoring | Control 17 | Respond | Incident theme | Incident criteria | Requirement 12 |

Every cell is a navigation link. None claims equivalence. The PCI column uses requirement numbers and short names from the official structure. ISO and SOC 2 cells use themes because editions need manual verification.

### Review checklist

Before a crosswalk is published, the reviewer answers twelve questions.

1. Is every canonical control owned?
2. Is every target reference traceable to an official source?
3. Are versions pinned?
4. Does every cell have a relationship label?
5. Does every cell have a scope note?
6. Are all "no equivalent" cells listed?
7. Has at least one official mapping been consulted where one exists?
8. Are analytical rows marked as analytical?
9. Has each owner confirmed the control description?
10. Have disagreements been recorded?
11. Is there a recheck date?
12. Does the document carry the warning that it is not an audit opinion?

A failed question blocks publication. Meridian failed question 8 on its first draft. Six rows were relabeled.

### Maintenance calendar

| When | Action | Owner |
|---|---|---|
| Monthly | Check publisher news for version changes | Compliance lead |
| Quarterly | Review exception and waiver changes against mappings | Control owners |
| Semi-annually | Compare with official mapping tables | Internal auditor |
| Annually | Full review and re-approval | Steering committee |
| On incident | Check whether the mapping overstated coverage | Compliance lead |

The "on incident" trigger is often forgotten. If a control failed, the mapping may have claimed more coverage than existed. The mapping must be corrected, not just the control. This links to [[27-Audit-Findings-and-Corrective-Actions]].

### Detailed practical: exporting the crosswalk

The script below exports a fictional crosswalk to CSV. It uses the standard library.

```python
# export_crosswalk.py
# Fictional data. NOT_TESTED unless executed locally.
import csv
import json

FIELDS = ["control_id", "framework", "reference", "label", "confidence",
          "scope_note", "version"]


def export(path_in, path_out):
    with open(path_in, encoding="utf-8") as handle:
        rows = json.load(handle)["links"]
    with open(path_out, "w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=FIELDS, extrasaction="ignore")
        writer.writeheader()
        writer.writerows(rows)


if __name__ == "__main__":
    export("crosswalk.json", "crosswalk.csv")
    print("Exported")
```

Purpose: produce a reviewable CSV from a structured crosswalk. Prerequisites: Python 3.8 or later and `crosswalk.json`. Dependencies: none. No secrets. Expected output format: a CSV with seven columns and the terminal line `Exported`. This output is illustrative and was not produced by execution. Error handling: a missing file raises `FileNotFoundError`. Invalid JSON raises `JSONDecodeError`. Security considerations: the crosswalk is internal. Limitations: the export does not validate row correctness. Testing method: add a row and confirm it appears in the CSV. Validation status: NOT_TESTED.

### How the crosswalk was used in the audit

The external auditor received a copy during readiness. The auditor used it to find evidence quickly but did not accept it as proof. For one SOC 2 criterion, the auditor asked for evidence from a control that the crosswalk marked as partial. The scope note named the missing part. The team already had a plan for it. That is the practical value of an honest scope note. It turns an audit question into a known answer.

### How the team handled disagreement

Two kinds of disagreement appeared during the review. The first was factual. An owner said the control covered contractors; the evidence showed it covered employees only. The mapping was changed to partial and a separate control was created. The second was interpretive. The analyst read an ISO theme broadly; the auditor read it narrowly. The team could not resolve it from memory, so it raised a manual verification task against the official standard. The row was marked low confidence until verification.

Low confidence is not failure. It is an honest state that forces future work. A high-confidence claim that is wrong is worse than a low-confidence flag that is visible.

### Reusing the crosswalk in a new audit

When the PCI assessment arrived in August 2026, the team did not rebuild the crosswalk. It filtered the existing matrix to PCI-relevant rows. The filter showed fourteen canonical controls with PCI links and three with no equivalent. The three were management system controls that had no PCI counterpart. That fact was stated in the readiness pack rather than treated as a gap.

A mapping used in two audits must stay versioned. The PCI row set was copied with a version stamp of 2026-08. The SOC 2 row set kept 2026-03. The two copies differ because framework versions and scope differed. Copying without a version stamp would have created a false single view.

### A closing caveat

The crosswalk in this case is fictional. It uses theme names where edition detail was not verified. A real crosswalk must use exact requirement identifiers from the versions in force for the organization. The method is transferable. The cell contents are not. Copy the process of defining canonical controls, labeling relationships, recording scope notes, and reviewing with owners. Do not copy the fictional references into a real audit.

### Questions the case is designed to answer

What problem did a canonical catalog solve? Why did writing the catalog come before mapping? Which five relationship labels did the team use? Why did the team record confidence? What did the owner review find? Which official sources were used as starting points? Why were ISO and SOC 2 rows left unnamed? What happens when a framework updates? A reader who can answer these questions can apply the method to a new organization.

The crosswalk itself is fictional. Its value is the process. Copy the process, not the cell contents.

## References

- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27. Official page states that v8.1 realigned NIST CSF mappings and that mappings are available as resources.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27. Informative References section described as mappings.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [OWASP ASVS official page](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27. Version-tagged requirement format confirmed.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
