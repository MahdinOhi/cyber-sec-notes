---
title: Web Security
aliases:
  - Web Security Domain
tags:
  - web-security
  - index
type: index
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Web Security

A detailed technical knowledge base about how web applications work and how they are attacked and defended. The series covers HTTP and TLS, browser internals, common vulnerabilities, the OWASP Top 10 2025, authentication, API security, browser security, and applied labs.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] for the roadmap and [[PROGRESS]] for live status. Begin with [[Internet-vs-World-Wide-Web]] and [[Browser-Request-Journey]].

> [!warning]+ Authorized testing only
>
> Every lab uses a local vulnerable application, a container, a virtual machine, or an authorized CTF target. Never test a public website or a system without written permission. Use dummy accounts and test databases only.

> [!important]+ Verified standards
>
> This module follows OWASP Top 10 2025 and OWASP API Security Top 10 2023. Both were verified against the official OWASP sites on 2026-11-26. Older articles that list SSRF as a standalone Top 10 category describe the 2021 release.

---

## Chapters

| Chapter | Directory | Notes | Focus |
|---|---|---:|---|
| 1 | `Web-Fundamentals/` | 77 | Architecture, HTTP, TLS, application layers, browser internals |
| 2 | `Common-Vulnerabilities/` | 99 | Injection, XSS, CSRF, SSRF, files, auth, access control, parsers |
| 3 | `OWASP-Top-10/` | 17 | Verified 2025 categories and OWASP resources |
| 4 | `Authentication-Security/` | 71 | Passwords, sessions, tokens, OAuth/OIDC, passkeys, testing |
| 5 | `API-Security/` | 71 | REST, GraphQL, API Top 10 2023, gateways, testing |
| 6 | `Browser-Security/` | 63 | Isolation, SOP, CORS, CSP, storage, attacks, headers |
| 7 | `Practical-Labs/` | 72 | Twelve lab categories |

---

## Study Paths

| Goal | Read in this order |
|---|---|
| Understand the web stack | Chapter 1, then Chapter 6 |
| Learn vulnerability analysis | Chapter 2, then Chapter 3 |
| Build secure authentication | Chapter 4, then `Practical-Labs/Session-Management/` |
| Secure an API | Chapter 5, then `Practical-Labs/API-Security/` |
| Prepare for a web assessment | Chapters 2, 3 and 5, then `Practical-Labs/OWASP-Testing/` and `Practical-Labs/Security-Testing/` |

---

## Related Domains

- [[LEARNING-PLAN]] — full roadmap and completion criteria.
- [[PROGRESS]] — status of all 470 notes.
- [[ISSUES]] — unresolved technical issues.
- `04-Cryptography/` — hashing, public-key cryptography, and certificates.
- `06-Operating-System-Security/` — access control and process internals.
- `08-Penetration-Testing/` — assessment methodology.
- `11-Identity-and-Access-Management/` — enterprise identity systems.
