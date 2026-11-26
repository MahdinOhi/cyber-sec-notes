---
title: API Report Template
aliases:
  - API Penetration Test Report Template
tags:
  - penetration-testing
  - reporting
  - template
  - api
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# API Report Template

> [!info]+ Key idea
>
> This template structures a report for an application programming interface (API, a way for software systems to communicate) assessment. It records routes, methods, authentication, authorization context, and validated findings. The reusable text is generic; the example is fictional.

> [!warning]+ Authorization boundary
>
> Use only for APIs you own or are authorized to test. The example is fictional. Never include real tokens, keys, customer records, or third-party endpoints in the report.

---

## How to use this template

1. Copy the reusable structure into a new report file.
2. Fill scope from the rules of engagement, including which hosts, versions, and roles are allowed.
3. Build a route inventory with method, path, required role, and disposition.
4. Insert one full finding per validated weakness using [[Vulnerability-Finding-Template]].
5. Write summaries last and verify counts.
6. Review with [[Quality-Checklist]] before delivery.

API testing method is in [[API-Penetration-Testing]] in Module 01 and `07-Web-Security/`. API weakness categories come from OWASP API Security Top 10 2023. See [[References-in-Reports]].

---

## Reusable report structure

```text
[TITLE] API Penetration Test Report
Client: [organization]
API: [name, version, and environment label]
Box model: [black / white / gray]
Report version: [draft / final]
Date: [YYYY-MM-DD]

EXECUTIVE SUMMARY
[Plain-language section. State what the API does for the business, the
highest severity found, the organizational consequence, and top actions.
Name findings by identifier. Note major coverage gaps.]

RESULTS AT A GLANCE
Total confirmed findings: [number]
Critical: [n]  High: [n]  Medium: [n]  Low: [n]
Highest severity: [band and finding ID]

SCOPE AND METHODOLOGY
Authorization: [request reference and approval date]
In scope: [base URL or host, API version, routes, roles, and environments]
Excluded: [third-party APIs, administrative endpoints, or rate-limited
functions not allowed by the rules of engagement]
Testing window: [dates and agreed request rate limits]
Authentication context: [anonymous, user role, partner role, service role]
Method: [documentation review, route discovery, request and response
analysis, object-level authorization tests, authentication tests, rate
limit checks, and controlled validation]
Standards: [NIST SP 800-115, OWASP WSTG, OWASP API Security Top 10 2023]
Verification: [manual request replay with captured responses]

ROUTE INVENTORY
| Method | Path | Role tested | Disposition |
[Keep the table compact. Link relevant rows to finding identifiers.]

TESTING LIMITATIONS
1. [Missing token, excluded endpoint, or rate limit and its effect.]
2. [Second limitation.]

FINDINGS
[Insert one full finding per validated weakness. For API findings, name
the method, path, parameter or object identifier, and role. Include a
CVSS v4.0 vector and label for every score.]

AUTHORIZATION MATRIX
| Role | Route | Expected access | Observed access | Finding ID |
[Use this when several roles and objects interact. It makes broken
object-level authorization visible.]

ROOT CAUSE THEMES
[Group findings by shared cause, for example missing centralized object
authorization or excessive data exposure in serializers.]

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason | Suggested owner |

APPENDICES
A. Evidence index with identifiers and captions.
B. Tool classes used, such as an intercepting proxy or API client.
C. References with real sources and access dates.
```

---

## Section guidance

Executive summary. Describe the API's business role. Avoid route paths and parameter names. State what the organization should do first. See [[Executive-Summary]].

Route inventory. Record the routes actually tested. A route marked reviewed without a finding is evidence of coverage. Do not list routes that were outside scope.

Authentication and role context. API findings depend heavily on the caller identity. State each role used. If a service token was used, describe it generically and never include its value.

Findings. Broken object level authorization is a common API issue. It belongs in A01:2025 of the OWASP Top 10 and in API1:2023 of the OWASP API Security Top 10. Name the exact route and how the object identifier was changed. Keep the proof to one object. See [[Proof-of-Concept]].

Authorization matrix. A table is useful when several roles interact with several objects. It shows expected versus observed access and points to the finding. Keep it short.

Impact. Separate the system effect from the organizational consequence. State whether the effect stayed inside the API or reached a downstream system. This maps to Vulnerable System and Subsequent System impact in CVSS v4.0. See [[Technical-Impact]] and [[CVSS-Scoring-in-Reports]].

Rate limits. If the rules of engagement set a request rate, state it in methodology. If rate limiting behavior was tested, describe the observed result without flooding the service. See [[Denial-of-Service-Restrictions]] in Module 02.

---

## Fictional example — not a real report

The following excerpt shows the intended style. All values are fictional.

```text
TITLE: API Penetration Test Report - Northwind Orders API (lab)
Client: Northwind Labs (fictional)
API: LAB-API-01, v1, lab environment
Box model: gray
Report version: final 1.0
Date: 2026-11-14

EXECUTIVE SUMMARY
Northwind Labs commissioned a test of a fictional lab orders API used
by its customer portal. Testing confirmed three findings, with one
rated High. The High finding allowed a low-privilege lab user to view
an order belonging to another lab user. This creates a privacy exposure
if the same flaw exists in production. The recommended first action is
to enforce object-level authorization in the order handler. Only the
lab environment was tested.

RESULTS AT A GLANCE
Total confirmed findings: 3
Critical: 0  High: 1  Medium: 1  Low: 1
Highest severity: High, PT-2026-001

SCOPE AND METHODOLOGY
Authorization: request NL-2026-14, approved 2026-11-01.
In scope: LAB-API-01 v1 routes for orders and customers; low-privilege
lab user role.
Excluded: administrative routes, the external payment provider, and
any load or denial-of-service testing.
Testing window: 2026-11-09 to 2026-11-13, with an agreed request rate.
Authentication context: one low-privilege lab account.
Method: documentation review, route inventory, request replay, object
identifier changes, authentication review, and controlled validation.
Standards: NIST SP 800-115, OWASP WSTG, OWASP API Security Top 10 2023.
Verification: each result was replayed manually with captured responses.

ROUTE INVENTORY (excerpt)
| Method | Path | Role | Disposition |
|--------|------|------|-------------|
| GET | /v1/orders/{id} | low privilege | PT-2026-001 |
| GET | /v1/customers/{id} | low privilege | Reviewed; no issue |
| POST | /v1/orders | low privilege | Reviewed; no issue |

TESTING LIMITATIONS
1. No partner role token was supplied. Consequence: partner-scoped
   routes were not tested.
2. Administrative routes were excluded. Consequence: no conclusion is
   offered about those functions.

FINDINGS
[PT-2026-001: cross-customer record access in the order endpoint.
 PT-2026-002: verbose error response on an invalid object identifier.
 PT-2026-003: missing rate limit response headers.]

AUTHORIZATION MATRIX (excerpt)
| Role | Route | Expected | Observed | Finding |
|------|-------|----------|----------|---------|
| low privilege | /v1/orders/1002 | denied | own-style record returned | PT-2026-001 |
| low privilege | /v1/customers/1002 | denied | denied | none |

ROOT CAUSE THEMES
- Missing centralized object ownership check affected PT-2026-001.
- Insecure default error handling affected PT-2026-002.

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason |
|------|------------|----------|--------|
| 1 | PT-2026-001 | High | Customer data exposure on a reachable route |
| 2 | PT-2026-002 | Medium | Internal detail in responses |
| 3 | PT-2026-003 | Low | Defence in depth improvement |

APPENDICES
A. Evidence index with redacted captures and controlled storage.
B. Tool classes: intercepting proxy and API client.
C. References: OWASP API Security Top 10 2023, FIRST CVSS v4.0,
   NIST SP 800-115. Accessed 2026-11-26.
```

Explain the example in the text: the authorization matrix makes the access difference visible, and the evidence appendix stores redacted captures. No real token or customer data appears.

---

## Common mistakes

- Including a live API key in a request example.
- Testing routes outside the agreed scope.
- Reporting a category name instead of a root cause.
- Claiming bulk exposure after reading one object.
- Omitting the role used in a test.
- Ignoring downstream impact in scoring.
- Forgetting to state request rate limits.

---

## Customizing this template

API reports differ from web reports in three ways. Routes and methods replace pages. Roles and tokens replace browser sessions. Object identifiers replace visible links. The template reflects this through the route inventory and the authorization matrix. Keep both when several roles interact with several objects. Drop the matrix when a single role tested a small set of routes, but keep the role statement in scope.

The authorization matrix deserves care. Each row states the role, the route, expected access, observed access, and finding identifier. A row where expected and observed access differ is the clearest way to show a broken object-level authorization flaw. It also helps the developer see which combinations were checked. Do not fill the matrix with guessed results. Only include rows that were actually tested.

For GraphQL (a query language for APIs) or other structured APIs, the route inventory may list operations rather than paths. The same fields apply. Name the operation, the role, and the disposition. If introspection was enabled, state that as a configuration observation with its own evidence. See [[Evidence-and-Screenshots]].

## Walkthrough of the fictional excerpt

The fictional report names one high-severity finding and two lower ones. The executive summary describes the business role of the API and the consequence of the authorization flaw. It does not include route paths. The scope section lists the version, roles, exclusions, window, and rate limit. The route inventory has three rows, two with dispositions and one reviewed.

The authorization matrix compares a request that should be denied with one that was denied. This shows that the tester established a baseline before testing the failing case. The root cause theme points to a missing centralized object ownership check. The priority table orders findings by data exposure. The evidence appendix holds redacted captures. See [[References-in-Reports]].

## Final reminder

Never include a live token in a request example. Use placeholders and keep the token out of version control. Do not test routes outside the agreed version or host. Do not claim bulk exposure after reading one object. Keep proofs to a single request. If a third-party API is involved, coordinate through the responsible disclosure process before any public statement. See [[Responsible-Disclosure]] and [[Quality-Checklist]].

---

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
