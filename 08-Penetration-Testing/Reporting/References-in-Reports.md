---
title: References in Reports
aliases:
  - Citing Sources in Reports
  - Report References
tags:
  - penetration-testing
  - reporting
  - research
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# References in Reports

> [!info]+ Key idea
>
> References in a report point to authoritative sources that support claims, scores, categories, and fixes. Real citations make a report verifiable. Invented citations destroy trust, so cite only sources you have checked.

> [!warning]+ Authorization boundary
>
> This note teaches citation practice. All examples are fictional unless attributed to a real standard. Do not cite a URL you have not visited, and never invent a CVE (Common Vulnerabilities and Exposures) identifier, standard, or vendor statement.

---

## 1. What references in a report are

References are the list of sources at the end of a report and the inline citations inside findings. They let a reader check where a claim came from. A reference may be a standard, a specification, a vendor advisory, a security framework, or a tool document.

Reports need references for several reasons. Severity scores come from the FIRST CVSS (Common Vulnerability Scoring System) specification. Weakness categories come from OWASP (Open Web Application Security Project) or MITRE (a nonprofit organization that maintains catalogs such as CVE and CWE). Fix advice often comes from vendor documentation. Testing method comes from NIST (National Institute of Standards and Technology) Special Publication 800-115 and the OWASP Web Security Testing Guide. See [[CVSS-Scoring-in-Reports]] and [[Scope-and-Methodology-Report]].

A report can contain two kinds of citations. A general reference appears in the references section and supports the whole engagement. An inline citation appears inside a finding and supports a specific statement, such as a category name or a fix recommendation. See [[Findings-Structure]].

References are not decoration. A list of impressive-looking links that the tester never opened is worse than no list. Accuracy matters more than quantity. This vault requires every substantive note to end with a references section using real sources and an access date. See [[Introduction-to-Penetration-Testing-Reports]].

> [!note]+ Terminology note
>
> CVE is a catalog entry for a specific publicly known vulnerability. CWE is a catalog entry for a class of software weakness. A tester must never invent either. If a weakness has no published CVE, say so or omit the identifier.

---

## 2. Depth level 1: fundamentals in practice

A beginner can follow four rules for references.

1. Cite the primary source when possible. Prefer the standard body or vendor over a blog that repeats it.
2. Name the edition or version when it matters. CVSS v4.0, OWASP Top 10 2025, and OWASP API Security Top 10 2023 are current editions.
3. Include the organization, title, URL (uniform resource locator), and access date.
4. Use inline citations only where a claim needs support.

A fictional finding about an API authorization flaw might cite the OWASP API Security Top 10 2023 entry for Broken Object Level Authorization. The inline sentence reads: "This matches the Broken Object Level Authorization category in the OWASP API Security Top 10 2023." The references section then lists the OWASP page with an access date.

A finding scored with CVSS v4.0 might cite the FIRST specification. The inline sentence reads: "Scoring used CVSS v4.0 Base metrics as defined by FIRST." The references section lists the specification document and the calculator.

A fix recommendation might cite vendor documentation. The inline sentence reads: "The vendor documents this setting in its hardening guide." Only write that sentence if you checked the guide.

A report might cite NIST SP 800-115 in the methodology section. The sentence reads: "Work followed the assessment structure described in NIST SP 800-115." The references section lists the NIST publication.

Notice that every citation is tied to a claim. A reference list with no connection to the text is not useful.

> [!important]+ Never invent a citation
>
> If you are unsure whether a CVE exists, do not write one. If you have not opened a URL, do not cite it. If you cannot verify a vendor statement, describe the control in general terms and cite the general standard.

---

## 3. Depth level 2: core theory and mechanisms

References work as a verification chain from claim to source.

```mermaid
flowchart TD
  A["Claim in report"] --> B["Source type needed"]
  B --> C["Primary source"]
  B --> D["Supporting source"]
  C --> E["Inline citation"]
  D --> E
  E --> F["References section"]
  F --> G["Reader verification"]
  G --> H["Trust"]
```

The diagram shows that a claim needs a source, the source needs an inline citation, and the citation needs a full entry in the references section. The chain ends with trust. A broken link in the chain leaves the reader unable to verify.

Three mechanisms matter. The first is source hierarchy. Official standards and vendor documentation outrank articles that repeat them. NIST, FIRST, CISA (Cybersecurity and Infrastructure Security Agency), OWASP, MITRE, and RFC Editor are preferred sources in this vault. The second is version control. Security guidance changes. OWASP Top 10 2025 is current; older editions remain useful historically but should be labeled. CVSS v4.0 replaced v3.1 for current scoring. The third is retrieval detail. An access date tells the reader when the source was checked, which matters for pages that change.

References also support reproducibility of scoring. A CVSS vector is only meaningful if the reader can find the specification that defines its metrics. A severity band comes from the same document. See [[Severity-Classification]].

A further mechanism is separation of fact and interpretation. A citation supports a factual claim about a standard. It does not prove the tester's interpretation of a client system. The report still needs evidence for that. See [[Evidence-and-Screenshots]].

> [!note]+ Data feeds change
>
> CISA KEV (Known Exploited Vulnerabilities catalog) changes daily, so never quote a fixed entry count. FIRST EPSS (Exploit Prediction Scoring System) values also change over time. Cite the source and the access date, not a snapshot number.

---

## 4. Depth level 3: technical internals

Different claims need different source types.

Scoring claims. Cite the FIRST CVSS v4.0 specification document and, where useful, the user guide and calculator. State that CVSS is owned and managed by FIRST. Use the exact nomenclature: CVSS-B, CVSS-BT, CVSS-BE, CVSS-BTE. If a published example is used for teaching, attribute it to FIRST and name the CVE.

Weakness categories. Cite OWASP Top 10 2025 for web categories and OWASP API Security Top 10 2023 for API categories. Cite MITRE CWE for weakness classes and MITRE CVE for specific published vulnerabilities. Do not treat a category name as a root cause. See [[Root-Cause-Analysis]].

Method claims. Cite NIST SP 800-115 for assessment structure and the OWASP Web Security Testing Guide for web testing areas. Cite PTES (Penetration Testing Execution Standard) only if the work actually followed it. See [[Scope-and-Methodology-Report]].

Threat intelligence claims. Cite CISA KEV for exploitation in the wild and FIRST EPSS for exploitation probability. State the access date because both sources change. Never quote a fixed KEV count.

Vendor fix claims. Cite the vendor's official advisory or hardening guide. Do not invent a setting name. If the vendor has no public guidance, say the recommendation is based on general control principles.

Tool claims. If a report explains what a tool output means, cite the official tool documentation. Full tool documentation in this vault lives in Module 05 (`05-Linux-and-Ethical-Hacking-Tools/`). Use path text rather than duplicating it.

Reference format. A consistent entry includes title, organization, version or date when relevant, URL, and `Accessed 2026-11-26` in this vault. In a client report, use the access date of the actual review. Never fabricate an access date for a source you did not check.

> [!warning]+ Avoid unreliable sources
>
> Do not cite unknown blogs, forum posts, or copied articles as primary evidence. They may be useful for background, but standards and official documentation should carry the claim. If a claim cannot be verified, state the uncertainty.

---

## 5. Depth level 4: practical implementation

A tester can manage references with a small table during the engagement. The following fictional example is labeled illustrative and lists real, verifiable sources used elsewhere in this vault.

```text
REFERENCE LOG - Fictional engagement, real sources

Claim: Scoring method
Source: CVSS v4.0 Specification Document
Organization: FIRST
Version: 1.2
URL: https://www.first.org/cvss/v4.0/specification-document
Accessed: 2026-11-26

Claim: API weakness category
Source: OWASP API Security Top 10 2023
Organization: OWASP
URL: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
Accessed: 2026-11-26

Claim: Assessment structure
Source: NIST Special Publication 800-115
Organization: NIST
URL: https://csrc.nist.gov/pubs/sp/800/115/final
Accessed: 2026-11-26

Claim: Exploitation intelligence
Source: CISA Known Exploited Vulnerabilities Catalog
Organization: CISA
URL: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
Accessed: 2026-11-26
```

The objective is a record that makes every citation traceable. There are no code dependencies. To use the format, log each source when you read it. Expected result: a references section that matches the claims in the report. A common error is listing a source that supports a different claim. Limitation: a log does not verify that the source was actually read. Defensive relevance: accurate references help a client verify the report independently.

A simple script can check that every reference has an access date.

```python
# Purpose: flag reference lines without an access date.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path

lines = Path("references.md").read_text(encoding="utf-8").splitlines()
for number, line in enumerate(lines, start=1):
    if line.startswith("- [") and "Accessed" not in line:
        print("Missing access date on line", number)
```

The objective is a style check, not source verification. The dependency is the Python standard library. Run it in a folder containing `references.md`. Expected output is empty when all entries are complete. A common error is a multi-line entry where the date is on the next line. Limitation: the check cannot confirm that a URL is real. Security implication: none.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature reporting teams manage references as knowledge assets.

Source registry. A shared registry holds approved sources with stable URLs and citation text. Testers copy entries instead of typing URLs, which reduces broken links.

Edition tracking. When a standard updates, the registry records the change date and the impact on existing reports. For example, a move from an older OWASP edition to OWASP Top 10 2025 changes category names. Reports should state which edition was used.

Attribution compliance. FIRST requires proper attribution when CVSS is used. A report that states "CVSS is owned and managed by FIRST and used with its scoring system" meets that expectation. See the FIRST specification.

Citation in retests. A retest report should keep the original references and add any new sources used. If a vendor advisory changed, cite the new version. See [[Retest-Report-Template]].

Inline versus end notes. Long reports can use numbered end notes to avoid repeating long URLs in findings. Each finding then carries a short note number. The full list stays at the end.

Evidence versus reference. Keep evidence files and references distinct. Evidence proves what happened in the test. References explain the standard or source behind a claim. Mixing them creates confusion. See [[Evidence-and-Screenshots]].

> [!important]+ A citation is a promise that the source exists
>
> Before you write a reference, open it. Before you write an inline citation, confirm that the source actually says what you claim. This simple habit separates professional reporting from copied text.

---

## 7. Common mistakes and how to avoid them

- Inventing a CVE or CWE identifier. Fix: omit it unless verified.
- Citing a blog as the primary source. Fix: find the standard or vendor page.
- Forgetting the access date. Fix: add it to every entry.
- Using an outdated edition without saying so. Fix: name the edition.
- Quoting a fixed KEV count. Fix: cite the catalog and its changing nature.
- Listing references that no claim uses. Fix: connect each source to a claim.
- Citing a URL you did not open. Fix: verify before writing.

---

## 8. How this note connects to the rest of Module 09

This note supports [[Findings-Structure]], [[CVSS-Scoring-in-Reports]], [[Severity-Classification]], [[Remediation-in-Reports]], [[Scope-and-Methodology-Report]], and [[Quality-Checklist]]. Source practice from other domains uses path text, including `12-Security-Standards-and-Frameworks/`.

---

## 9. Worked example: matching claims to sources

The following fictional scenario shows how a tester builds a references section from actual claims. All values are fictional.

The report contains six claims that need sources. The first claim is that scoring used CVSS v4.0 Base metrics. The tester cites the FIRST specification document, version 1.2, with an access date. The second claim is that an API finding matches Broken Object Level Authorization. The tester cites the OWASP API Security Top 10 2023 entry. The third claim is that testing followed a structured assessment process. The tester cites NIST SP 800-115. The fourth claim is that a web finding relates to a category in the current web edition. The tester cites OWASP Top 10 2025. The fifth claim is that exploitation intelligence was checked. The tester cites the CISA Known Exploited Vulnerabilities catalog and FIRST EPSS with an access date. The sixth claim is that a weakness class has a standard identifier. The tester cites MITRE CWE.

The tester then removes three entries from an earlier draft. One was a blog post repeating the OWASP category, which is inferior to the primary source. One was a CVE identifier that the tester could not verify, so it was removed rather than invented. One was a vendor page that had not been opened, so it was removed until checked.

Each inline citation is short. A finding says "This matches Broken Object Level Authorization in the OWASP API Security Top 10 2023." The references section then lists the full entry. The scoring note says "Scoring used CVSS v4.0 Base metrics as defined by FIRST." The references section lists the specification and the calculator. A reader can move from claim to source without guesswork.

The tester writes an access date for every entry. This matters because standards and feeds change. The CISA KEV catalog changes daily, so the report does not quote a fixed count. FIRST EPSS values change over time, so the report states the date checked rather than a snapshot number. See [[Risk-Prioritization-Report]].

---

## 10. Maintaining references over time

References decay. A link that worked at delivery may move. A standard may be superseded. A mature report process handles this.

Verify at writing. Open each source when you write the entry. Do not copy a URL from another report without checking it. If a page cannot be reached, say so in your working notes and find an alternative primary source.

Name editions. OWASP Top 10 2025 and OWASP API Security Top 10 2023 are current editions. Older editions remain historically useful but must be labeled. CVSS v4.0 replaced v3.1 for current scoring. A report that says "OWASP Top 10" without an edition leaves the reader guessing.

Attribute CVSS. FIRST requires proper attribution when CVSS is used. A report should state that CVSS is owned and managed by FIRST. This is both good practice and a condition of use. See [[CVSS-Scoring-in-Reports]].

Separate evidence from references. Evidence proves what happened in the test. References explain the standard or source behind a claim. A screenshot is not a reference. A standard is not evidence of a client system's behavior. Keep the two indexes separate.

Use consistent format. Each entry has a title, an organization, a version or date when relevant, a URL, and an access date. Consistency makes a long list readable.

Review the list. During final review, open every link again. Confirm that each source supports the claim it is attached to. Remove unused entries. A references section of ten real sources is better than twenty unverified ones. See [[Final-Report-Review]].

Handle retests. A retest report keeps the original references and adds new ones if guidance changed. If a vendor advisory was updated, cite the new version with a new access date. See [[Retest-Report-Template]].

These habits keep a report verifiable long after delivery. See [[Quality-Checklist]].

---

## 11. Quick reference for citations

A complete entry contains five parts. Name the source. Name the organization. Give the version or date when it matters. Give the URL. Give the access date. An entry missing any part is incomplete.

Use the right source for the claim. Scoring comes from FIRST. Web categories come from OWASP. Published vulnerabilities come from MITRE CVE or the vendor. Weakness classes come from MITRE CWE. Method structure comes from NIST. Exploitation intelligence comes from CISA and FIRST EPSS. Tool behavior comes from official tool documentation.

Never invent an identifier. If a CVE cannot be verified, omit it. If a CWE does not fit, omit it. A missing identifier is honest. An invented one is not.

Never quote a fixed count from a changing feed. CISA KEV changes daily. FIRST EPSS values change over time. State the source and the date checked. See [[Risk-Prioritization-Report]].

Cite only what you read. During final review, open every link again. Remove references that no claim uses. A short list of verified sources is more valuable than a long list of unchecked links. See [[Final-Report-Review]].

---

## Final reminder

A citation is a promise that the source exists and says what you claim. Open every source before citing it. Name the organization, the edition, the URL, and the access date. Do not invent an identifier. Do not quote a fixed count from a changing feed. Remove unused entries. A short list of verified sources is more valuable than a long list of unchecked links. See [[Final-Report-Review]].

---

## References

- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 User Guide](https://www.first.org/cvss/v4.0/user-guide) — FIRST. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2025 edition. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [MITRE CVE](https://www.cve.org/) — MITRE. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
