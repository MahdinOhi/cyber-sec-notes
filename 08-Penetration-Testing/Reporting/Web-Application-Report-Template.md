---
title: Web Application Report Template
aliases:
  - Web App PT Report Template
tags:
  - penetration-testing
  - reporting
  - template
  - web
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Web Application Report Template

> [!info]+ Key idea
>
> This template structures a report for a web application assessment. It records HTTP (Hypertext Transfer Protocol) endpoints, authentication context, validated weaknesses, and fixes tied to application components. All content is reusable; the example is fictional.

> [!warning]+ Authorization boundary
>
> Use only for authorized web applications or local vulnerable labs. The example is fictional. Never include real session cookies, personal data, or production URLs that were not in scope.

---

## How to use this template

1. Copy the reusable structure and fill scope from the rules of engagement.
2. Record the tested roles and authentication context, because web findings often depend on the logged-in identity.
3. List endpoints in a compact inventory and link each to a finding or a reviewed status.
4. Insert one full finding per validated weakness.
5. Write the executive summary last and cross-check counts.
6. Apply [[Quality-Checklist]] before delivery.

Web testing method is in `07-Web-Security/` and [[Web-Application-Penetration-Testing]] in Module 01. Finding structure is in [[Vulnerability-Finding-Template]].

---

## Reusable report structure

```text
[TITLE] Web Application Penetration Test Report
Client: [organization]
Application: [name and environment label]
Box model: [black / white / gray]
Report version: [draft / final]
Date: [YYYY-MM-DD]

EXECUTIVE SUMMARY
[Plain-language section. State the business function of the application,
the highest severity found, the main organizational consequence, and
the top actions. Name top findings by identifier. Note coverage gaps.]

RESULTS AT A GLANCE
Total confirmed findings: [number]
Critical: [n]  High: [n]  Medium: [n]  Low: [n]
Highest severity: [band and finding ID]

SCOPE AND METHODOLOGY
Authorization: [request reference and approval date]
In scope: [application hostname, paths, environments, and roles]
Excluded: [third-party services, admin portals, or functions not allowed]
Testing window: [dates and agreed constraints]
Authentication context: [anonymous, low-privilege role, privileged role]
Method: [endpoint discovery, request analysis, input handling review,
authentication and access control validation, controlled web testing]
Standards: [NIST SP 800-115, OWASP Web Security Testing Guide,
OWASP Top 10 2025 where relevant]
Verification: [manual replay of requests and captured responses]

ENDPOINT AND FUNCTION INVENTORY
| Endpoint or function | Method | Role tested | Disposition |
[Keep this compact. Link each relevant row to a finding identifier.]

TESTING LIMITATIONS
1. [Missing account, blocked function, or unavailable role and its effect.]
2. [Second limitation.]

FINDINGS
[Insert one full finding per validated weakness. For web findings, name
the endpoint, parameter, role, and context such as HTML body or attribute
where relevant. Include a vector and label for every score.]

ROOT CAUSE THEMES
[Group findings by shared cause, for example missing server-side
authorization or absent output encoding. Reference finding identifiers.]

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason | Suggested owner |

APPENDICES
A. Evidence index with identifiers and captions.
B. Tool classes used, such as an intercepting proxy or browser tooling.
C. References with real sources and access dates.
```

---

## Section guidance

Executive summary. Write for decision makers. Describe the application's business function and the plausible consequence. Do not discuss HTTP parameters here. See [[Executive-Summary]].

Endpoint inventory. A table is appropriate. Each row names the endpoint, method, role, and disposition. Do not paste every request. A reviewed endpoint with no issue is still useful information because it shows coverage.

Authentication context. Web findings change with role. State which roles were tested and which were not. A finding found as an anonymous user differs from one found as an administrator. See [[Scope-and-Methodology-Report]].

Findings. Name the endpoint, parameter, and role. For injection findings, explain the context into which input is placed. For access control findings, name the identity and the object. Keep reproduction steps exact and harmless. See [[Reproduction-Steps]] and [[Proof-of-Concept]].

Root cause themes. Web assessments often reveal repeated causes. Grouping them helps the client fix a shared middleware or validation layer. See [[Root-Cause-Analysis]].

Categories. The OWASP Top 10 2025 is the current web edition. Server-Side Request Forgery (SSRF) sits inside A01:2025 rather than as a standalone category in that edition. Use category names as supporting context, not as root causes. See [[References-in-Reports]].

Impact. Cover both the browser-side or application-side technical effect and the organizational consequence. Bound claims to what was demonstrated. See [[Technical-Impact]] and [[Business-Impact]].

---

## Fictional example — not a real report

The following excerpt shows the intended style. All values are fictional.

```text
TITLE: Web Application Penetration Test Report - Northwind Portal (lab)
Client: Northwind Labs (fictional)
Application: LAB-WEB-01, customer portal, lab environment
Box model: gray
Report version: final 1.0
Date: 2026-11-14

EXECUTIVE SUMMARY
Northwind Labs commissioned a test of a fictional lab customer portal.
The portal supports self-service order viewing. Testing confirmed four
findings, with two rated Medium and two rated Low. The most important
finding was a stored script in a feedback field that could run in a
lab user's browser. The recommended first action is to add output
encoding for that field. Only the lab environment was tested.

RESULTS AT A GLANCE
Total confirmed findings: 4
Critical: 0  High: 0  Medium: 2  Low: 2
Highest severity: Medium, PT-2026-002

SCOPE AND METHODOLOGY
Authorization: request NL-2026-15, approved 2026-11-01.
In scope: LAB-WEB-01 over HTTP on the internal lab network; anonymous
and low-privilege lab roles.
Excluded: external payment provider, administrative console, and any
denial-of-service activity.
Testing window: 2026-11-09 to 2026-11-13.
Authentication context: anonymous and one low-privilege lab account.
Method: endpoint mapping, request review, input handling validation,
and controlled browser-side proofs with harmless markers.
Standards: NIST SP 800-115, OWASP Web Security Testing Guide,
OWASP Top 10 2025.
Verification: each candidate result was replayed manually and captured.

ENDPOINT AND FUNCTION INVENTORY (excerpt)
| Endpoint | Method | Role | Disposition |
|----------|--------|------|-------------|
| /login | POST | anonymous | Reviewed; no confirmed issue |
| /feedback | POST | low privilege | PT-2026-002 |
| /search | GET | anonymous | PT-2026-003 |
| /profile | GET | low privilege | Reviewed; no confirmed issue |

TESTING LIMITATIONS
1. No privileged role was provided. Consequence: administrator-only
   functions were not tested.
2. The external payment provider was out of scope. Consequence: no
   conclusion is offered about that integration.

FINDINGS
[PT-2026-002: stored script in the feedback field.
 PT-2026-003: reflected input in the search page.
 PT-2026-004: missing response headers.
 PT-2026-005: verbose error page.]

ROOT CAUSE THEMES
- Missing context-aware output encoding affected PT-2026-002 and
  PT-2026-003. A shared encoding helper would close both.
- Insecure default configuration affected PT-2026-004 and PT-2026-005.

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason |
|------|------------|----------|--------|
| 1 | PT-2026-002 | Medium | Affects other lab users who view feedback |
| 2 | PT-2026-003 | Medium | Reachable by anonymous users |
| 3 | PT-2026-004 | Low | Defence in depth improvement |
| 4 | PT-2026-005 | Low | Information disclosure only |

APPENDICES
A. Evidence index with captions and controlled storage location.
B. Tool classes: intercepting proxy, browser tooling, evidence capture.
C. References: OWASP WSTG, OWASP Top 10 2025, FIRST CVSS v4.0,
   NIST SP 800-115. Accessed 2026-11-26.
```

Explain the example in the text: the inventory shows coverage, the root cause theme groups two findings, and the summary stays free of parameter-level detail. No real data appears.

---

## Common mistakes

- Listing a scanner alert as a confirmed web finding.
- Omitting the role used for a test.
- Confusing a category name with a root cause.
- Pasting live session cookies into evidence.
- Claiming impact on other users without a demonstration.
- Using an outdated OWASP edition without saying so.
- Forgetting limitations for untested roles.

---

## Customizing this template

Web applications differ in shape. A small application may have a dozen endpoints and one role. A large application may have hundreds of routes and several privilege levels. The template scales by moving detail into appendices. The main report keeps the role summary, the finding index, the full findings, and the root cause themes. The complete endpoint inventory goes into an appendix when it grows long.

The authentication context section is essential for web reports. A finding found as an anonymous user is different from one found as a privileged user. State each role used and the capabilities it had. If a role was not provided, say so in limitations. A reader cannot interpret a web finding without knowing who was testing.

Root cause themes are especially useful in web reporting. Input-handling issues often repeat across endpoints because the same helper or middleware is responsible. Grouping them tells the client to fix one shared component. Configuration issues often repeat because an insecure default was copied across services. Grouping by control rather than by category prevents a shallow fix. See [[Root-Cause-Analysis]].

## Walkthrough of the fictional excerpt

The fictional report lists four findings. The executive summary mentions the stored script issue first because it affects other lab users who view feedback. It does not mention parameter names or response codes. The results table shows the severity distribution. The scope section names the application, the roles, and the exclusions.

The endpoint inventory shows four rows with dispositions. Two rows link to findings and two are marked reviewed. This is the right level of detail: enough to show coverage without reproducing the whole request log. The limitations section states that no privileged role was provided and that an external provider was out of scope.

The root cause themes group two input-handling findings under missing encoding and two configuration findings under insecure defaults. The priority table ranks the stored script first because it reaches other users. The evidence index gives identifiers and controlled storage rather than raw content. A reviewer can follow the chain from summary to evidence. See [[Final-Report-Review]].

## Final reminder

Fill every field from verified work. If a URL was not tested, do not list it. If a role was not available, state that in limitations. Redact tokens and personal data in captures. Label untested material as illustrative in training notes, and never present a fabricated response as captured evidence. See [[Evidence-and-Screenshots]] and [[Quality-Checklist]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2025 edition. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
