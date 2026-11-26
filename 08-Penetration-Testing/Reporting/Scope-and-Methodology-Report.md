---
title: Scope and Methodology in Reports
aliases:
  - Report Scope Section
  - Testing Methodology Section
tags:
  - penetration-testing
  - reporting
  - scope
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Scope and Methodology in Reports

> [!info]+ Key idea
>
> The scope and methodology sections define the boundary and the method of an assessment. They tell the reader exactly what was authorized, what was excluded, and how the work was performed. Without them, no finding can be judged fairly.

> [!warning]+ Authorization boundary
>
> Report only work covered by written permission. Every asset named in a report must match the agreed scope. All examples in this note are fictional. Do not list real addresses or systems that were not authorized for testing.

---

## 1. What scope and methodology mean in a report

Scope is the exact set of assets, networks, applications, data, and activities that the client authorized. Methodology is the set of phases, techniques, standards, and tools used during the assessment. These are two different things. Scope answers "what was allowed." Methodology answers "how the work was done."

A report must contain both. A finding without scope information leaves the reader unsure whether the tested system belonged to the client. A finding without methodology leaves the reader unsure whether the check was reliable. Both sections are usually placed near the beginning of the report, after the executive summary. See [[Executive-Summary]].

The scope section is derived from the rules of engagement (ROE), the written agreement that defines the assessment. It is not written from memory. A tester copies the agreed asset list, exclusions, windows, and constraints into the report. This prevents a mismatch between what was authorized and what is claimed. ROE practice is covered in Module 02 (`Rules-of-Engagement/`).

The methodology section describes the sequence of work. In a typical engagement, the tester performs reconnaissance, enumeration, vulnerability analysis, controlled exploitation, privilege and impact analysis, evidence collection, and reporting. The full lifecycle is described in [[Penetration-Testing-Lifecycle]]. See [[Report-Writing-Workflow]] for how the sections fit together.

> [!note]+ Terminology note
>
> An exclusion is an asset or activity that the client explicitly removed from scope. A constraint is a rule that limits how testing may happen, such as a rate limit or a testing window. Both must appear in the report, because both affect coverage. Exclusions and constraints are different from limitations, which describe what actually blocked work. See [[Testing-Limitations]].

---

## 2. Depth level 1: fundamentals in practice

A beginner can write these two sections by answering a small set of questions.

For scope:

1. Who authorized the work, and when?
2. Which assets were in scope?
3. Which assets and activities were excluded?
4. In which time window did testing occur?
5. What box model applied: black box, white box, or gray box?

For methodology:

1. Which phases were performed?
2. Which standards guided the work?
3. Which tool classes were used?
4. Was testing authenticated or unauthenticated?
5. How were findings verified?

Imagine a fictional engagement for a company called Northwind Labs. The authorization came from the security manager on 2026-11-01. In scope were one customer portal and one API service. Excluded were the finance network and all social engineering. Testing ran from 2026-11-09 to 2026-11-13. The box model was gray box. The tester performed enumeration, vulnerability analysis, and controlled validation, guided by NIST SP 800-115 and the OWASP Web Security Testing Guide. Findings were verified by reproducing them in the lab. That is a complete scope and methodology section at the fundamentals level.

Notice that the section is factual. It does not say "we tested everything." It names what was tested. It does not say "standard tools were used." It names the tool classes at a level the reader can evaluate.

A common beginner mistake is to mix scope with limitations. Scope is decided before testing. A limitation is discovered during testing. If credentials were never provided, that is a limitation, not an exclusion. Keeping them separate makes the report clear.

> [!important]+ Scope is a legal boundary
>
> An asset outside scope must not be tested, even if it appears related. A report that claims coverage of an out-of-scope asset creates legal and trust problems. State the boundary plainly.

---

## 3. Depth level 2: core theory and mechanisms

Scope and methodology exist to make a report interpretable. They provide the frame in which evidence has meaning.

```mermaid
flowchart TD
  A["Signed rules of engagement"] --> B["Scope statement"]
  B --> C["Asset list and exclusions"]
  C --> D["Testing window and constraints"]
  D --> E["Method selection"]
  E --> F["Phases executed"]
  F --> G["Evidence collected"]
  G --> H["Findings in report"]
  H --> I["Reader judges relevance"]
```

The diagram shows that the report frame begins with authorization, not with tools. The reader at the end judges relevance using the information at the start. If the chain is broken, the reader cannot tell whether a finding applies to them.

Three mechanisms support this. The first is authorization traceability. Every report should be able to point to a signed document or an approved request. The identifier of that document can appear in the scope section. The second is reproducibility of method. A second tester should be able to read the methodology and repeat the work under the same conditions. The third is coverage honesty. The methodology states what was not done as well as what was done.

Coverage honesty connects directly to limitations. Suppose the methodology says "web application testing" but the limitations say "no authenticated testing was possible." The reader then knows that only unauthenticated areas were covered. Both statements are needed. A methodology that silently implies full coverage is misleading.

The box model matters for interpretation. In black-box testing, the tester starts with no internal knowledge, so a clean result says little about internal flaws. In white-box testing, the tester has full knowledge and source access, so coverage is deeper. In gray-box testing, some knowledge is provided. The report must name the model. See [[Testing-Limitations]].

Standards provide a shared vocabulary. NIST SP 800-115 defines the assessment process. OWASP WSTG defines web testing areas. FIRST CVSS v4.0 defines scoring. When a report names these standards, a reader can map the work to known practice. See [[CVSS-Scoring-in-Reports]].

> [!note]+ Do not repeat full methodology textbooks
>
> The methodology section is a summary, not a manual. It states which phases ran and why. It does not explain every tool flag. Link to the relevant notes instead: Module 01 (`Methodology/`) for phases and Module 05 (`05-Linux-and-Ethical-Hacking-Tools/`) for tools.

---

## 4. Depth level 3: technical internals

The scope and methodology sections contain details that must be exact.

Asset identifiers. Use stable identifiers that match the ROE. A fictional lab report might use LAB-WEB-01 and LAB-API-01. In a real report, use the hostname or address agreed in scope. Do not change the identifier between sections. A mismatch makes traceability fail.

Network zones. State the zone for each asset, such as "internal lab network" or "internet-facing perimeter." This affects the interpretation of Attack Vector in CVSS scoring. CVSS v4.0 defines Attack Vector as Network, Adjacent, Local, or Physical. An internal asset may still be scored Network, but the environmental metric can reflect segmentation. See [[CVSS-Scoring-in-Reports]].

Time window and rate limits. Record the agreed testing window and any rate limits. This matters for two reasons: it explains when evidence was captured, and it shows that the tester respected operational constraints. A report that ignores the window may be challenged by operations staff.

Tool classes. Name the classes rather than every product: network scanner, web proxy, vulnerability scanner, protocol client, and evidence tool. If a specific tool produced a key result, name it in the finding rather than in the summary. Full tool documentation stays in Module 05 (`05-Linux-and-Ethical-Hacking-Tools/`).

Verification method. State how a candidate weakness became a confirmed finding. Common methods include manual request replay, controlled payload in a lab, configuration review, and comparison with vendor documentation. A report that says "scanner reported it" has not documented verification. See [[Reproduction-Steps]] and [[Proof-of-Concept]].

Exclusions. List them explicitly. Examples include denial-of-service testing, social engineering, physical testing, and third-party systems. Saying what was not done is as important as saying what was done. Prohibited activities are defined in Module 02 (`Rules-of-Engagement/`).

> [!warning]+ Never fabricate a methodology claim
>
> Do not write "authenticated scanning was performed" if it was not. Do not claim a standard was followed if the work did not follow it. Misrepresenting method is a serious integrity problem. If you are unsure, write "not performed" or "not recorded."

---

## 5. Depth level 4: practical implementation

A tester can assemble these sections from the ROE and the activity log. The following fictional example is labeled illustrative and contains no real data.

```text
SCOPE AND METHODOLOGY - Fictional example only

Authorization: Northwind Labs security manager, request NL-2026-14,
approved 2026-11-01.

In scope:
- LAB-WEB-01, customer portal, internal lab network
- LAB-API-01, API service, internal lab network

Excluded:
- Finance network and all systems within it
- Social engineering and physical testing
- Denial-of-service activity

Testing window: 2026-11-09 through 2026-11-13, with a request rate
limit agreed with operations.

Box model: gray box. The tester received one low-privilege lab account
for LAB-WEB-01.

Method: service enumeration, version review, web and API testing, and
controlled validation of candidate weaknesses. Work followed NIST
SP 800-115 and the OWASP Web Security Testing Guide. Scoring used
CVSS v4.0 Base metrics with the CVSS-B nomenclature.

Verification: each confirmed finding was reproduced manually in the
lab and supported by captured evidence. Scanner results that could not
be reproduced were recorded as rejected observations.
```

The objective is clarity and traceability. There are no code dependencies. To use the format, replace fictional values with the agreed ROE data. Expected result: a reader can confirm that the report matches the authorization. A common error is to forget the box model; always state it. Limitation: the section cannot prove that the tester stayed inside scope, but it records the claim and allows review. Defensive relevance: operations teams can compare the stated window and tool classes with their logs.

A small checklist can verify that no required field is missing.

```python
# Purpose: check that a scope section contains required fields.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path

REQUIRED = [
    "Authorization", "In scope", "Excluded", "Testing window",
    "Box model", "Method", "Verification",
]

text = Path("scope-section.md").read_text(encoding="utf-8")
missing = [field for field in REQUIRED if field not in text]
print("Missing fields:", missing if missing else "none")
```

The objective is to catch omissions before delivery. The dependency is the Python standard library. Run it in a folder containing `scope-section.md`. Expected output is an empty list when complete. A common error is a heading spelled differently; keep exact labels. Limitation: the check is textual and cannot verify truth. Security implication: keep the draft in an access-controlled folder.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed. Use your own files and record the real result.

---

## 6. Depth level 5: advanced practice

Mature organizations improve scope and methodology reporting in several ways.

Scope change records. If the client adds an asset mid-engagement, the report records the change, the date, and the approval. This keeps the final scope accurate. A scope change template is available in Module 02 (`Rules-of-Engagement/`).

Cloud-specific scope. Cloud environments add shared responsibility. The report states which layers the client owns and which the provider owns. It also records provider restrictions on testing, such as prohibited load tests. See [[Cloud-Provider-Restrictions]] in Module 02.

Third-party boundaries. Systems owned by other organizations are listed as excluded unless separate permission exists. This protects the tester and the client. See [[Third-Party-Infrastructure]] in Module 02.

Method versioning. If a standard has multiple editions, the report names the edition used. For example, OWASP Top 10 2025 and OWASP API Security Top 10 2023 are current editions. Naming the edition prevents confusion with older checklists.

Continuous validation. Some programs run tests repeatedly. The methodology section then describes the baseline and the delta from previous tests. This turns a single report into part of a trend.

Audit readiness. Because the scope and methodology sections record authorization and method, they are often the first sections requested in an audit. Clear writing here has long-term value beyond the engagement.

> [!important]+ The frame determines the conclusion
>
> A finding is only meaningful inside its scope and method. A tester who writes these sections carefully makes every later claim easier to evaluate. A tester who writes them casually undermines the whole report.

---

## 7. Common mistakes and how to avoid them

- Writing scope from memory instead of the ROE. Fix: copy from the signed agreement.
- Omitting exclusions. Fix: list every excluded asset and activity.
- Mixing limitations into scope. Fix: keep decisions before testing and obstacles during testing separate.
- Claiming standards without following them. Fix: name only the standards that shaped the work.
- Changing asset identifiers between sections. Fix: use one stable identifier set.
- Hiding the box model. Fix: state black, white, or gray box explicitly.
- Forgetting the testing window. Fix: record dates and agreed constraints.

---

## 8. How this note connects to the rest of Module 09

This note supports [[Executive-Summary]], [[Technical-Summary]], [[Testing-Limitations]], [[Findings-Structure]], and [[CVSS-Scoring-in-Reports]]. Process context is in [[Report-Writing-Workflow]] and [[Penetration-Testing-Lifecycle]]. ROE material is in Module 02 (`Rules-of-Engagement/`).

---

## 9. Worked example: from rules of engagement to report section

The following fictional scenario shows how a scope and methodology section is derived from an agreement. All values are fictional.

Northwind Labs sends a testing request to a lab instructor. The request names a customer portal and an order API on an isolated internal network. It excludes the finance network, all social engineering, physical testing, and any denial-of-service activity. It sets a five-day window from 2026-11-09 to 2026-11-13 and an agreed request rate. It provides one low-privilege lab account for the portal. The security manager approves the request on 2026-11-01 under reference NL-2026-14.

The tester copies these facts into the report skeleton before testing. The scope section states the authorization reference and approval date. It lists the two in-scope assets with their roles and environment. It lists the four exclusions. It states the window and the rate limit. It states the box model as gray box and names the account type provided. Nothing is invented.

The methodology section then describes the planned work. The tester will perform host discovery, TCP service enumeration, version review, web and API request analysis, and controlled validation of candidate weaknesses. Work will follow NIST SP 800-115 for assessment structure and the OWASP Web Security Testing Guide for web testing. Scoring will use CVSS v4.0 Base metrics with the CVSS-B label. Every verified finding will be reproduced manually and supported by captured evidence.

During the test, one obstacle appears. The web application firewall throttles automated requests. The tester reduces the rate and replays a representative set manually. This is not an exclusion because it was not agreed in advance. It becomes a limitation in the report, with the consequence that deep multi-step workflows were less thoroughly covered. See [[Testing-Limitations]].

After testing, the tester reviews the scope section against the activity log. Every asset that produced evidence is in the in-scope list. No excluded asset appears in a finding. The tester confirms that the dates in the evidence captions fall inside the testing window. This review protects the report from a claim that the tester worked outside the authorization.

The final section is short and factual. It contains no claim that the whole organization was tested. It says that two assets were tested under a gray-box model and that the finance network was not touched. A reader can judge the result correctly because the frame is explicit.

---

## 10. Scope changes and special environments

Engagements change. A mature report records the change rather than silently updating the scope.

Mid-engagement additions. If the client adds an asset on day three, the tester records the date, the approval, and the reason. The scope section then lists the original assets and the added asset with its approval date. Without this record, a reader cannot tell whether the new asset was authorized.

Cloud environments. Cloud testing involves shared responsibility. The scope section states which layers the client controls and which the provider controls. It records provider restrictions, such as a prohibition on load tests. It does not claim that the provider's systems were assessed. See [[Cloud-Provider-Restrictions]] in Module 02.

Third-party systems. A system owned by another organization stays out of scope unless separate permission exists. The report marks it as excluded even if it is reachable from an in-scope asset. See [[Third-Party-Infrastructure]] in Module 02.

Limited windows. A short window affects coverage. The methodology states the actual duration and the techniques completed. The limitations section states which techniques were reduced. A reader should never have to infer coverage from a finding list.

Standard editions. When a report names OWASP Top 10 2025 or OWASP API Security Top 10 2023, the edition matters because category names change. The methodology section names the edition used. FIRST CVSS v4.0 is named with its specification version when precision matters. See [[References-in-Reports]].

Method fidelity. A report should not claim to have followed a standard that shaped nothing. If NIST SP 800-115 provided the assessment structure, say so. If a framework was merely consulted, say that it informed terminology. Precision here protects the tester from an inaccurate assurance claim.

---

## 11. Quick reference for scope and methodology

Before delivery, confirm that the following statements are true. The authorization reference and approval date appear in the report. The in-scope assets match the rules of engagement exactly. Exclusions are listed. The testing window and any rate limits are stated. The box model is named. The phases performed are listed in order. The standards named in the report actually shaped the work. Verification is described. Limitations are cross-referenced.

A scope section that says only "the client network was tested" is too vague to support a finding. A methodology section that says "standard tools were used" is too vague to support a claim of coverage. Specificity is the difference between an assurance statement and a guess.

If a reader cannot tell whether a particular system was in scope, the section has failed. Add the asset list rather than a general description. See [[Testing-Limitations]] and [[Quality-Checklist]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2025 edition. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
