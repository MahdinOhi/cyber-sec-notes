---
title: External Infrastructure Report Template
aliases:
  - External Network Assessment Report Template
tags:
  - penetration-testing
  - reporting
  - template
  - external
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# External Infrastructure Report Template

> [!info]+ Key idea
>
> This template structures a report for an assessment of internet-facing assets. It records public exposure, externally reachable services, and validated findings without touching third-party systems. The reusable text is generic; the example is fictional.

> [!warning]+ Authorization boundary
>
> Test only assets the client owns or is authorized to assess. The example is fictional. Do not scan or report third-party or shared infrastructure without separate written permission. Do not include real addresses in training material.

---

## How to use this template

1. Copy the reusable structure into a new report file.
2. Fill scope with the exact public assets and any provider restrictions.
3. Record external exposure in a compact inventory.
4. Insert one full finding per validated weakness.
5. Write summaries last and check counts.
6. Review with [[Quality-Checklist]] before delivery.

External testing context is in [[Internal-vs-External-Penetration-Testing]] in Module 01. Cloud restrictions are covered in [[Cloud-Provider-Restrictions]] in Module 02.

---

## Reusable report structure

```text
[TITLE] External Infrastructure Penetration Test Report
Client: [organization]
Engagement: [external assessment]
Box model: [black / white / gray]
Report version: [draft / final]
Date: [YYYY-MM-DD]

EXECUTIVE SUMMARY
[Plain-language section. State which public assets were assessed, the
highest severity found, the organizational consequence, and top actions.
Name findings by identifier. State coverage gaps.]

RESULTS AT A GLANCE
Total confirmed findings: [number]
Critical: [n]  High: [n]  Medium: [n]  Low: [n]
Highest severity: [band and finding ID]

SCOPE AND METHODOLOGY
Authorization: [request reference and approval date]
In-scope public assets: [hostnames, addresses, and domains]
Excluded assets: [third-party services, shared infrastructure, and
assets without written permission]
Testing window: [dates and agreed constraints]
Provider restrictions: [any cloud or hosting provider limits]
Method: [passive surface mapping, host discovery, port and service
enumeration, version review, and controlled validation]
Standards: [NIST SP 800-115 and other standards actually used]
Verification: [how each candidate was reproduced safely]

EXTERNAL EXPOSURE INVENTORY
| Asset | Service | Exposure | Disposition |
[Keep this compact. Mark third-party assets as excluded, not tested.]

TESTING LIMITATIONS
1. [Provider restriction, excluded host, or blocked traffic and effect.]
2. [Second limitation.]

FINDINGS
[Insert one full finding per validated weakness. Name the public asset
and the specific service or configuration. Include a CVSS v4.0 vector
and label for every score.]

THREAT CONTEXT
[Note any CISA KEV or FIRST EPSS information used, with an access date.
Never quote a fixed KEV count because the catalog changes daily.]

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason | Suggested owner |

APPENDICES
A. Evidence index with identifiers and captions.
B. Tool classes used.
C. References with real sources and access dates.
```

---

## Section guidance

Scope precision. External scope is a legal boundary. List only assets the client owns or controls. Mark third-party and shared systems as excluded even if they appear related. See [[Scope-and-Methodology-Report]].

Provider restrictions. Cloud and hosting providers often restrict certain activities. Record those rules and how they were followed. See [[Cloud-Provider-Restrictions]] in Module 02.

Exposure inventory. A table is appropriate. Each row names the asset, service, exposure, and disposition. An exposed service is not automatically a finding.

Findings. Name the exact public asset and service. Keep proofs non-disruptive. Do not perform denial-of-service validation unless the rules of engagement explicitly allow it, and even then use an isolated lab. See [[Denial-of-Service-Restrictions]] in Module 02.

Threat context. External findings often involve published vulnerabilities. CISA KEV is authoritative for exploitation in the wild. FIRST EPSS estimates exploitation probability. Cite both with an access date and never quote a fixed catalog count. See [[References-in-Reports]].

Impact. State what was observed from an external position. Do not claim internal access that was not demonstrated. See [[Technical-Impact]].

Responsible disclosure. If a finding involves a third-party product, coordinate privately before any public release. See [[Responsible-Disclosure]].

---

## Fictional example — not a real report

The following excerpt shows the intended style. All values are fictional.

```text
TITLE: External Infrastructure Penetration Test Report - Northwind Labs
Client: Northwind Labs (fictional)
Engagement: external assessment
Box model: black
Report version: final 1.0
Date: 2026-11-14

EXECUTIVE SUMMARY
Northwind Labs commissioned a black-box assessment of two fictional
public lab assets. The assessment confirmed three findings, with one
rated High. The High finding exposed an administrative interface on a
public service and could allow password guessing from the internet.
The first action is to remove public access to that interface. The
hosting provider restricted active testing, so coverage was limited to
the agreed assets.

RESULTS AT A GLANCE
Total confirmed findings: 3
Critical: 0  High: 1  Medium: 1  Low: 1
Highest severity: High, PT-2026-001

SCOPE AND METHODOLOGY
Authorization: request NL-2026-17, approved 2026-11-01.
In scope: two fictional lab hostnames owned by Northwind Labs.
Excluded: all third-party services, the payment provider, and the
internal network.
Testing window: 2026-11-09 to 2026-11-13.
Provider restrictions: no load testing and no scanning of shared
infrastructure.
Method: passive mapping, host discovery, service enumeration, version
review, and controlled validation of externally reachable services.
Standards: NIST SP 800-115.
Verification: each candidate was reproduced manually with captured
responses. No disruptive action was taken.

EXTERNAL EXPOSURE INVENTORY (excerpt)
| Asset | Service | Exposure | Disposition |
|-------|---------|----------|-------------|
| lab-portal.example | HTTP | public | PT-2026-002 |
| lab-admin.example | admin interface | public | PT-2026-001 |
| payment.example | third party | public | Excluded; not tested |

TESTING LIMITATIONS
1. The provider prohibited load testing. Consequence: availability
   under load was not assessed.
2. Black-box conditions applied. Consequence: internal configuration
   context was unavailable.

FINDINGS
[PT-2026-001: administrative interface exposed publicly.
 PT-2026-002: missing transport security header on the public service.
 PT-2026-003: verbose server banner.]

THREAT CONTEXT
CISA KEV and FIRST EPSS were checked on 2026-11-26 for the affected
components. No fixed catalog count is quoted because the KEV catalog
changes daily. No contribution to the findings was made by external
actors during the test.

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason |
|------|------------|----------|--------|
| 1 | PT-2026-001 | High | Public administrative interface |
| 2 | PT-2026-002 | Medium | Public service configuration |
| 3 | PT-2026-003 | Low | Information disclosure only |

APPENDICES
A. Evidence index with captions and controlled storage.
B. Tool classes: discovery tooling, protocol client, evidence capture.
C. References: NIST SP 800-115, FIRST CVSS v4.0, CISA KEV, FIRST EPSS.
   Accessed 2026-11-26.
```

Explain the example in the text: the exposure inventory marks the third-party service as excluded, the provider restrictions are explicit, and the threat context avoids a fixed KEV count.

---

## Common mistakes

- Scanning or reporting third-party assets as in scope.
- Ignoring cloud provider restrictions.
- Performing disruptive checks against public services.
- Quoting a fixed KEV count.
- Including real public addresses in training material.
- Claiming internal access from an external test without evidence.
- Publishing a third-party flaw without coordination.

---

## Customizing this template

External scope is a legal boundary, so this template asks for more precision than most. List every public asset the client owns or controls. Mark third-party and shared systems as excluded, even when they are reachable from an in-scope asset. If a hostname resolves to a provider service, confirm ownership before testing. A mistake here can become a legal problem.

Provider restrictions belong in the report. Cloud and hosting providers commonly prohibit load tests, scanning of shared infrastructure, and some forms of automated traffic. Record the rule and the way it was followed. The limitations section then explains what could not be assessed. A reader who sees "no load testing" in both places understands the coverage boundary. See [[Cloud-Provider-Restrictions]] in Module 02.

The threat context section is where external reports often go wrong. CISA KEV is authoritative for exploitation in the wild and changes daily. FIRST EPSS estimates exploitation probability and also changes. Cite both with an access date. Never quote a fixed catalog count. Never claim exploitation without a source. See [[References-in-Reports]].

## Walkthrough of the fictional excerpt

The fictional report uses a black-box model with two fictional public assets. The executive summary states that one High finding exposed an administrative interface. The first action is to remove public access. The summary also says the provider restricted active testing, which frames the coverage.

The scope section lists the two owned assets and excludes the payment provider and internal network. The exposure inventory marks the third-party service as excluded and not tested. The limitations section names the load-testing restriction and the black-box condition. The findings are abbreviated in the example; in a real report they contain all required fields.

The threat context section states that CISA KEV and FIRST EPSS were checked and that no fixed count is quoted. The priority table orders findings by exposure. The evidence index and references complete the report. A reviewer can confirm that no third-party asset was touched and that no unsupported threat claim appears. See [[Quality-Checklist]].

## Final reminder

Never perform disruptive checks against a public service unless the rules of engagement explicitly allow them, and even then prefer an isolated lab. Do not publish a third-party flaw before coordination. Provide a minimal harmless proof and give the vendor a private channel first. See [[Responsible-Disclosure]] and [[Proof-of-Concept]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [FIRST Guidelines for Multi-Party Vulnerability Coordination and Disclosure](https://www.first.org/global/sigs/vulnerability-coordination/multiparty/guidelines) — FIRST. Accessed 2026-11-26.
