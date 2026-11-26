---
title: Network Penetration Test Report Template
aliases:
  - Network PT Report Template
tags:
  - penetration-testing
  - reporting
  - template
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Network Penetration Test Report Template

> [!info]+ Key idea
>
> This template structures a report for a network-focused assessment. It combines scope, service inventory, validated findings, and prioritized remediation. Copy the reusable sections and replace placeholders with authorized, verified facts.

> [!warning]+ Authorization boundary
>
> Use this template only for network testing inside written scope. The example is fictional. Do not include real addresses, credentials, or third-party systems that were not authorized.

---

## How to use this template

1. Copy the reusable structure into a new report file.
2. Fill scope from the signed rules of engagement, not from memory.
3. Build the service inventory from verified enumeration output.
4. Insert one complete finding per validated weakness using [[Vulnerability-Finding-Template]].
5. Write the executive summary last and check counts against the finding list.
6. Review with [[Quality-Checklist]] before delivery.

Method context is in [[Scope-and-Methodology-Report]] and [[Network-Penetration-Testing]] in Module 01. Evidence practice is in [[Evidence-and-Screenshots]].

---

## Reusable report structure

```text
[TITLE] Network Penetration Test Report
Client: [organization]
Assessment type: [external / internal / hybrid]
Box model: [black / white / gray]
Report version: [draft 0.1 / final 1.0]
Date: [YYYY-MM-DD]

EXECUTIVE SUMMARY
[Short plain-language section. State why the test was done, the highest
severity found, the main business consequence, and the top three
actions. Name the top findings by identifier. State any major coverage
gap. Keep this understandable by a non-technical reader.]

RESULTS AT A GLANCE
Total confirmed findings: [number]
Critical: [n]   High: [n]   Medium: [n]   Low: [n]
Highest severity: [band and finding ID]

SCOPE AND METHODOLOGY
Authorization: [request reference and approval date]
In-scope networks and hosts: [list]
Excluded assets and activities: [list]
Testing window: [dates and agreed constraints]
Method: [reconnaissance, host discovery, port scanning, service and
version enumeration, vulnerability analysis, controlled validation]
Standards: [NIST SP 800-115, OWASP WSTG where web services are involved]
Verification: [how candidate weaknesses were confirmed]

SERVICE INVENTORY
[Condensed table of hosts, ports, services, versions, and disposition.
Mark each entry as reviewed with no confirmed issue, or link it to a
finding identifier. Do not paste raw scan output here.]

TESTING LIMITATIONS
1. [What was blocked, why it matters, and what was done instead.]
2. [Second limitation.]

FINDINGS
[Insert one full finding block per validated weakness. Order by priority
and state the ordering rule. Use the Vulnerability Finding Template.]

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason | Suggested owner |
[Provide a short explanation of the ranking rule. Keep severity and
priority separate.]

APPENDICES
A. Evidence index: [artifact identifiers, captions, and storage location]
B. Tool classes used: [scanner, protocol client, proxy, evidence tool]
C. References: [real sources with access dates]
```

---

## Section guidance

Executive summary. Translate technical results into organizational consequences. State what was tested and what was not. Do not include raw commands. See [[Executive-Summary]].

Results at a glance. Generate counts from the finding list. Confirm that they match the executive summary and the findings section. See [[Technical-Summary]].

Scope and methodology. Copy asset names and exclusions from the rules of engagement. State the box model and testing window. Name standards only if the work followed them. See [[Scope-and-Methodology-Report]].

Service inventory. A table is appropriate here because it supports comparison. Keep entries short. An open port is not a finding. Link each relevant entry to a finding or mark it reviewed.

Limitations. Record obstacles discovered during testing, not pre-agreed exclusions. State the consequence of each. See [[Testing-Limitations]].

Findings. Use one block per weakness. A network finding should name the host, service, and configuration or version involved. Scores must include a vector and a label. See [[CVSS-Scoring-in-Reports]].

Prioritized remediation plan. Combine severity with exposure, asset value, and threat intelligence. Never quote a fixed CISA KEV count because the catalog changes daily. See [[Risk-Prioritization-Report]].

Appendices. Keep raw material out of the main narrative. The evidence index gives reviewers a path to each artifact. See [[Evidence-and-Screenshots]].

---

## Fictional example — not a real report

The following excerpt shows the style of a completed report. All values are fictional.

```text
TITLE: Network Penetration Test Report - Northwind Labs Lab Range
Client: Northwind Labs (fictional)
Assessment type: internal
Box model: gray
Report version: final 1.0
Date: 2026-11-14

EXECUTIVE SUMMARY
Northwind Labs commissioned an internal network assessment of two lab
hosts. Testing ran inside an agreed window on an isolated network. The
assessment confirmed three findings, with one rated High. The High
finding exposed a management service to the internal user network and
could allow an authenticated lab user to reach an administrative
function. The top action is to restrict that service to the management
network. The finance network was excluded and was not tested.

RESULTS AT A GLANCE
Total confirmed findings: 3
Critical: 0   High: 1   Medium: 1   Low: 1
Highest severity: High, PT-2026-001

SCOPE AND METHODOLOGY
Authorization: request NL-2026-14, approved 2026-11-01.
In scope: LAB-WEB-01, LAB-LINUX-01.
Excluded: finance network, social engineering, denial-of-service testing.
Testing window: 2026-11-09 to 2026-11-13.
Method: host discovery, TCP port enumeration, version review, service
configuration analysis, and controlled validation in the lab.
Standards: NIST SP 800-115.
Verification: each candidate weakness was reproduced manually. Scanner
results that could not be reproduced were recorded as rejected.

SERVICE INVENTORY (excerpt)
| Asset | Port | Service | Disposition |
|-------|------|---------|-------------|
| LAB-WEB-01 | 80 | HTTP | Reviewed; linked to PT-2026-002 |
| LAB-WEB-01 | 22 | SSH | Reviewed; no confirmed issue |
| LAB-LINUX-01 | 21 | FTP | Confirmed issue PT-2026-001 |

TESTING LIMITATIONS
1. LAB-LINUX-01 was unreachable for part of the window because of a
   scheduled maintenance restart. Consequence: validation was repeated
   after the host returned.
2. No credentialed scan was performed on LAB-WEB-01. Consequence:
   configuration weaknesses requiring authentication were not tested.

FINDINGS
[PT-2026-001: management service exposed to the user network.
 PT-2026-002: missing security headers on the web service.
 PT-2026-003: verbose banner on the file service.]

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason |
|------|------------|----------|--------|
| 1 | PT-2026-001 | High | Administrative function reachable from user network |
| 2 | PT-2026-002 | Medium | Public web service affected |
| 3 | PT-2026-003 | Low | Information disclosure only |

APPENDICES
A. Evidence index: PT-2026-001-evidence-01.txt and others, stored in the
   controlled lab evidence folder.
B. Tool classes: network scanner, protocol client, evidence capture tool.
C. References: NIST SP 800-115, FIRST CVSS v4.0, OWASP WSTG. All
   accessed 2026-11-26.
```

Explain the example in the text: it keeps the executive summary short, uses a table for the service inventory, and carries identifiers from the summary into the priority table. It contains no real addresses or secrets.

---

## Common mistakes

- Pasting full scanner output into the report.
- Treating an open port as a finding without validation.
- Omitting exclusions or limitations.
- Showing scores without vectors.
- Using real addresses in training material.
- Mixing remediation with severity.
- Forgetting to close limitations during retest.

---

## Customizing this template for different scopes

A network report changes shape with the engagement type. An external assessment emphasizes public exposure, provider restrictions, and third-party boundaries. An internal assessment emphasizes the starting position, segmentation, and privilege boundaries. A hybrid assessment contains both views and should label each finding with the position from which it was confirmed. The core fields stay the same. Only the context paragraphs change.

For a small lab with three hosts, the service inventory may be a short table. For a large range, the inventory becomes an appendix and the main section carries only a summary. The rule is the same in both cases: a reader must be able to tell which services were reviewed and which produced findings. A long list with no disposition is tool output, not a report.

Findings in a network report should name the host, the service, and the configuration or version involved. A finding that says "a vulnerability exists on the network" is too broad. A finding that says "the file service on LAB-LINUX-01 accepts anonymous read access" gives the reader a place to act. The CVSS (Common Vulnerability Scoring System) v4.0 vector must match the described conditions. If the attack was only possible from the internal segment, the Attack Vector and any environmental metrics should reflect that. See [[CVSS-Scoring-in-Reports]].

## Walkthrough of the fictional excerpt

The fictional excerpt earlier in this note follows a deliberate order. The executive summary gives the business view in a few sentences. The results table gives counts generated from the finding list. The scope section gives authorization, assets, exclusions, window, method, standards, and verification. The service inventory gives a compact disposition for each service. The limitations section names a maintenance restart and a missing credentialed scan, each with a consequence.

The findings section is intentionally abbreviated in the example. In a real report, each finding contains all fields from [[Vulnerability-Finding-Template]]. The priority table orders findings by severity and exposure, not by discovery time. The appendices hold the evidence index, tool classes, and references.

A reviewer can check the example quickly. The summary says three findings and the priority table has three. Every finding identifier appears in the inventory or the findings list. The exclusions appear in scope. The limitations have consequences. The references have access dates. These checks are the same ones applied to a real report. See [[Quality-Checklist]].

## Final reminder

This template is a starting point, not a contract. Remove sections that do not apply. Add a section when the engagement needs one, such as a segmentation diagram or a cloud responsibility note. Keep the finding fields intact, because they are what makes the report reproducible. Never fill the template with fabricated output. If a check was not performed, write that it was not performed. An honest gap is more useful than a false claim of coverage.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
