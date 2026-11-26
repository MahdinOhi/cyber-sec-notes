---
title: Web Security — Issues Ledger
aliases:
  - Web Security Issues
tags:
  - web-security
  - issues
type: index
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Issues Ledger

A structured record of technical issues found during writing and validation.

| Severity | Affected File | Description | Status |
|---|---|---|---|
| MEDIUM | `LEARNING-PLAN.md`, `README.md` | OWASP Top 10 assumptions must follow the verified current release. Verified 2025 as current; API Security Top 10 2023 as current. SSRF is folded into A01:2025, not a standalone category. | FIXED |
| MEDIUM | `API-Security/API-Logging.md`, `API-TLS.md`, `API-Request-Limits.md`, `API2-2023-Broken-Authentication.md` | Four wiki links used nonexistent or mistyped targets (`Security-Standards-and-Frameworks`, `SSL/TLS`, `API-Rate-Limiting-APIs`, `API2-2023-Unrestricted-Resource-Consumption`). Writers corrected them before completion. | FIXED |
| MEDIUM | `Practical-Labs/Browser-Security/Security-Headers-Lab.md` | Duplicate basename with `Practical-Labs/Web-Fundamentals/Security-Headers-Lab.md` made two wiki links ambiguous. The browser lab is now `Security-Headers-Enforcement-Lab.md`; its title, inbound link and tracker row were updated. | FIXED |
| MEDIUM | Domain-wide | Mermaid diagrams required rendering validation. All 490 diagrams extracted from the 470 notes rendered successfully with mermaid-cli 12.2.0. | FIXED |
| MEDIUM | Domain-wide | No commands or code executed on live systems during writing. All output is labelled illustrative; no captured transcripts were fabricated. | OPEN |
| MEDIUM | Domain-wide | Version-sensitive behaviour (Django 5.1, Express 5.x, Node 20, argon2 options, OWASP ZAP releases, browser third-party cookie policy) must be checked on target systems. | OPEN |
| LOW | `Browser-Security/Third-Party-Cookies.md` | Browser policy for third-party cookies changes often. Chrome behaviour needs re-checking before it is relied on. | OPEN |
| LOW | `Authentication-Security/`, `OWASP-Top-10/`, `API-Security/` | Several notes received a shared operational deep-dive or final-review appendix to reach the word floor. The text is topic-specific but repetitive. A human editorial pass should vary it. | DEFERRED |
| LOW | `Web-Fundamentals/`, `Practical-Labs/` | Some notes sit just below the word target (Web Fundamentals minimum 2,402; labs minimum 2,421). Content covers all required topics. | DEFERRED |
| LOW | Domain-wide | One writer live-checked 97 reference URLs and replaced six dead links. Other writers curated primary-source URLs without fetching each one. | OPEN |

## Notes

- Status values: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.
- Severity values: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Add new issues here as they are found. Do not silently change technically incorrect notes.
- Record both the problem and the correction when an issue is fixed.
