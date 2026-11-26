---
title: Web Security Learning Plan
aliases:
  - Web Security Roadmap
tags:
  - web-security
  - learning-plan
type: index
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Web Security Learning Plan

This plan builds a complete web security textbook in `07-Web-Security/`. It starts with HTTP and browser fundamentals. It ends with defensive engineering, security testing, and applied labs.

> [!info]+ Key idea
>
> Web security is the study of trust boundaries. Data crosses from a browser, through a network, into a server, into a database, and back. Every boundary is a place where an attacker can try to cross without permission. This course explains each boundary, the attacks against it, and the controls that hold it.

> [!important]+ Verified standards
>
> The current official OWASP Top 10 is the 2025 release. It contains A01 Broken Access Control, A02 Security Misconfiguration, A03 Software Supply Chain Failures, A04 Cryptographic Failures, A05 Injection, A06 Insecure Design, A07 Authentication Failures, A08 Software or Data Integrity Failures, A09 Security Logging and Alerting Failures, and A10 Mishandling of Exceptional Conditions. Server-Side Request Forgery was folded into A01 in 2025. The current OWASP API Security Top 10 is the 2023 release. Both facts were checked against the official OWASP sites on 2026-11-26.

---

## 1. Learning Objectives

After completing this series, the reader can:

1. Explain how a browser request travels from DNS resolution to a rendered page.
2. Parse HTTP requests and responses and explain every important header.
3. Explain the TLS 1.2 and TLS 1.3 handshakes and certificate validation.
4. Describe the architecture of a modern web application and locate its trust boundaries.
5. Explain the root cause, mechanism, impact, detection, and prevention of major web vulnerabilities.
6. Write vulnerable and secure code side by side and explain the difference.
7. Apply the OWASP Top 10 2025 and OWASP API Security Top 10 2023 correctly.
8. Design secure authentication, session management, and token validation.
9. Describe OAuth 2.0, OpenID Connect, WebAuthn, and passkeys from first principles.
10. Secure REST and GraphQL APIs against object-level and function-level attacks.
11. Explain browser isolation, Same-Origin Policy, CORS, CSP, and security headers.
12. Run authorized labs in local environments and document evidence.
13. Build a security test plan and report findings with clear remediation.

---

## 2. Prerequisites

The reader should already know:

- HTML, CSS, and basic JavaScript.
- Python or another high-level language.
- SQL basics.
- HTTP basics and the client-server model.
- Basic networking: DNS, IP, TCP, TLS.
- Relational database concepts.
- Command-line use in Linux or Windows.

The reader does not need prior penetration testing experience. Every tool and technique is introduced from first principles.

---

## 3. Topic Hierarchy

Total planned notes: **470** plus this plan, `PROGRESS.md`, `ISSUES.md`, and `README.md`. The per-chapter counts in `PROGRESS.md` are authoritative.

| Chapter | Directory | Notes | Focus |
|---|---|---:|---|
| 1 | `Web-Fundamentals/` | 77 | Architecture, HTTP, TLS, application layers, browser internals |
| 2 | `Common-Vulnerabilities/` | 99 | Injection, XSS, CSRF, SSRF, files, auth, access control, parsers |
| 3 | `OWASP-Top-10/` | 17 | Verified 2025 categories, 2021 comparison, OWASP resources |
| 4 | `Authentication-Security/` | 71 | Passwords, sessions, tokens, OAuth/OIDC, passkeys, testing |
| 5 | `API-Security/` | 71 | REST, GraphQL, API Top 10 2023, gateways, testing |
| 6 | `Browser-Security/` | 63 | Process isolation, SOP, CORS, CSP, storage, attacks, headers |
| 7 | `Practical-Labs/` | 72 | Twelve lab categories across all major modules |

### 3.1 Web Fundamentals

Seven topic groups build the foundation. Internet versus Web, client-server architecture, browser and server architecture, proxies, load balancers, CDNs, DNS, and the full request journey. HTTP versions, methods, message structure, headers, status codes, caching, compression, redirects, cookies, and request smuggling concepts. HTTPS and TLS with certificate validation, HSTS, forward secrecy, downgrade protection, and misconfigurations. Application layers, middleware, serialization, file handling, background jobs, trust boundaries, and attack surface. Browser rendering, DOM, event loop, storage, and sandboxing.

### 3.2 Common Vulnerabilities

Nine topic groups cover root cause and defense. Injection includes SQL variants, NoSQL, OS commands, LDAP, XPath, XML, templates, headers, and logs. XSS covers reflected, stored, DOM-based, mutation concepts, sinks, context-sensitive encoding, CSP, and Trusted Types. CSRF covers cookie behavior, SameSite, tokens, origin checks, and API risks. SSRF covers URL parsing, address validation, DNS rebinding, metadata endpoints, and egress controls. File and path vulnerabilities cover traversal, inclusion, uploads, archives, links, and temporary files. Authentication and session flaws, access control flaws, deserialization and parser flaws, and other issues such as open redirects, smuggling, cache poisoning, clickjacking, business logic, WebSockets, and supply-chain risks.

### 3.3 OWASP Top 10

The module follows the verified 2025 release. Each category gets a dedicated note with definition, risk, root causes, attack scenarios, detection, secure coding, testing, mitigation, and references. A comparison note maps the 2021 release to 2025 and explains the two new categories, the consolidation of SSRF, and the two renames. Five notes explain ASVS, WSTG, the Cheat Sheet Series, SAMM, and the API Security Top 10 2023.

### 3.4 Authentication Security

Passwords, hashing with Argon2id, bcrypt, scrypt, and PBKDF2, salting and peppering, lockout, recovery, session lifecycle, secure cookie attributes, distributed session storage, JWT structure and verification, claims, revocation, opaque tokens, OAuth 2.0 flows, PKCE, OpenID Connect, JWKS, passkeys, WebAuthn, FIDO2, TOTP, and authentication testing.

### 3.5 API Security

REST fundamentals, OpenAPI, request validation, pagination, rate limiting, object-level and function-level authorization, mass assignment, the verified API Security Top 10 2023 categories, GraphQL schema and query controls, API gateways, service meshes, mutual TLS, secrets, inventory, and API security automation.

### 3.6 Browser Security

Browser processes, renderer isolation, site isolation, Same-Origin Policy, CORS preflight and misconfiguration, CSP directives and strict policies, cookies and storage, browser attacks and defenses, and the full set of security response headers.

### 3.7 Practical Labs

Twelve categories: Web Fundamentals, Injection, Cross-Site Scripting, CSRF, SSRF, Authentication, Session Management, API Security, Browser Security, OWASP Testing, Secure Coding, and Security Testing. Every lab has 20 required sections in exact order.

---

## 4. Module Dependency Map

```mermaid
flowchart TD
  A["Web Fundamentals"] --> B["Common Vulnerabilities"]
  A --> C["Browser Security"]
  B --> D["OWASP Top 10"]
  B --> E["Authentication Security"]
  A --> F["API Security"]
  E --> F
  C --> F
  D --> G["Practical Labs"]
  E --> G
  F --> G
  B --> G
  C --> G
  A --> G
```

Read Web Fundamentals first. Common Vulnerabilities and Browser Security come next. Authentication Security and API Security depend on both. OWASP Top 10 reorganizes what you already know. Labs come last because they assume the theory.

---

## 5. Detailed Topic Dependencies

```mermaid
flowchart TD
  DNS["DNS Resolution"] --> TCP["TCP Connection"]
  TCP --> TLS["TLS Handshake"]
  TLS --> HTTP["HTTP Request and Response"]
  HTTP --> SERVER["Server Routing and Middleware"]
  SERVER --> AUTH["Authentication and Authorization"]
  AUTH --> APP["Application Logic"]
  APP --> DB["Database Query"]
  DB --> RESP["Response Generation"]
  RESP --> BROWSER["Browser Parsing and Rendering"]
  BROWSER --> SOP["Same-Origin Policy"]
  SOP --> CORS["CORS Decisions"]
  HTTP --> INJ["Injection Class"]
  HTTP --> XSS["XSS Class"]
  HTTP --> CSRF["CSRF Class"]
  SERVER --> SSRF["SSRF Class"]
  AUTH --> SESS["Session Attacks"]
  APP --> ACL["Access Control Attacks"]
  BROWSER --> CSP["CSP Enforcement"]
```

---

## 6. Web Application Architecture

```mermaid
flowchart LR
  U["User Browser"] --> CDN["CDN and WAF"]
  CDN --> LB["Load Balancer"]
  LB --> GW["API Gateway"]
  GW --> FE["Frontend or SSR Layer"]
  FE --> BE["Backend Service"]
  BE --> AUTHZ["Auth and Authz Middleware"]
  AUTHZ --> API["Business Logic and APIs"]
  API --> CACHE["Cache Layer"]
  API --> DB["Database"]
  API --> QUEUE["Background Jobs"]
  BE --> LOG["Logging and Monitoring"]
```

Security controls belong at every hop. TLS protects transport. The gateway enforces rate limits. Middleware authenticates and authorizes. The database layer uses parameterized queries. Output encoding happens at the response boundary. Logging records decisions.

---

## 7. Vulnerabilities and Security Controls

```mermaid
flowchart TD
  V1["SQL Injection"] --> C1["Parameterized Queries"]
  V2["XSS"] --> C2["Context Output Encoding and CSP"]
  V3["CSRF"] --> C3["SameSite and Tokens"]
  V4["SSRF"] --> C4["Allowlists and Egress Filters"]
  V5["Path Traversal"] --> C5["Canonical Path Checks"]
  V6["IDOR and BOLA"] --> C6["Object Level Authorization"]
  V7["Weak Passwords"] --> C7["Argon2id and Rate Limits"]
  V8["Session Hijacking"] --> C8["Secure Cookies and Rotation"]
  V9["XXE"] --> C9["Safe Parser Configuration"]
  V10["Supply Chain"] --> C10["Pinning and Provenance"]
```

Every vulnerability note names its root cause and the control that removes that root cause.

---

## 8. Recommended Learning Sequence

1. Read all of Chapter 1 in order. Start with `Internet-vs-World-Wide-Web` and finish with `Browser-Request-Journey`.
2. Study Chapter 2 in this order: Injection, XSS, CSRF, SSRF, File and Path, Authentication and Session, Access Control, Deserialization, Other.
3. Read Chapter 3 after Chapter 2. Use the 2021-to-2025 comparison to resolve older articles you may have seen.
4. Study Chapter 4 before Chapter 5. API authorization assumes session and token knowledge.
5. Study Chapter 6 alongside Chapters 2 and 4. Browser controls explain why some server controls work.
6. Run Chapter 7 labs in the order listed in `PROGRESS.md`. Do not skip cleanup.

---

## 9. Required Tools

| Tool | Purpose |
|---|---|
| `curl` | Inspect raw HTTP requests and responses |
| Python 3.11+ | Scripts, requests library, local test servers |
| `requests`, FastAPI, Flask | Local applications and API tests |
| Django, Django REST Framework | Framework security features and examples |
| Node.js 20+, Express.js | JavaScript backend examples |
| React | Client-side rendering examples |
| PostgreSQL or SQLite | Local test databases |
| Burp Suite Community | HTTP interception and replay |
| OWASP ZAP | Automated scanning in a lab |
| Postman or Insomnia | API request testing |
| Docker | Isolated vulnerable applications |
| Browser developer tools | DOM, storage, network, and headers |
| `openssl` | Certificate inspection |
| npm audit, pip-audit | Dependency checks |

Install tools inside a lab VM or container. Do not install test tooling on a production host.

---

## 10. Development Environments

Use one or more of these isolated environments:

- A local Docker network with a vulnerable application and a test database.
- A virtual machine with a snapshot taken before each lab.
- A localhost development server bound to `127.0.0.1` only.
- A dedicated CTF platform when the lab says so.

Never point a scanner or exploit at a system you do not own or have written permission to test.

---

## 11. Practical Lab Requirements

Every lab must contain these 20 sections in exact order:

1. `## Title`
2. `## Objective`
3. `## Difficulty`
4. `## Learning Outcomes`
5. `## Prerequisites`
6. `## Required Tools`
7. `## Software Versions`
8. `## Lab Architecture`
9. `## Environment Setup`
10. `## Safety Requirements`
11. `## Step-by-Step Procedure`
12. `## Commands and Code`
13. `## Expected Output`
14. `## Technical Explanation`
15. `## Security Analysis`
16. `## Verification`
17. `## Troubleshooting`
18. `## Cleanup`
19. `## Review Questions`
20. `## References`

All labs use dummy data. All example output is labelled illustrative unless actually captured. Vulnerable code always has a secure alternative beside it.

---

## 12. Cross-Module Links

Use path text for other domains. Link with `[[...]]` only when the target note exists in this plan or in the same vault under an exact name.

- `01-Networking-Fundamentals/` for DNS, TCP, TLS, and HTTP protocol depth.
- `02-System-Security/` for hardening and configuration baselines.
- `03-Network-Security/` for network attacks, firewalls, and proxies.
- `04-Cryptography/` for hashing, public-key cryptography, and certificates.
- `05-Linux-and-Ethical-Hacking-Tools/` for tool mechanics.
- `06-Operating-System-Security/` for process, memory, and access-control internals.
- `08-Penetration-Testing/` for assessment methodology.
- `09-Digital-Forensics/` for evidence handling.
- `10-Malware-Analysis/` for malicious JavaScript and browser payload analysis.
- `11-Identity-and-Access-Management/` for enterprise identity.
- `12-Security-Standards-and-Frameworks/` for control catalogues.

Do not repeat complete explanations from those modules. Summarize and link.

---

## 13. Writing Conventions

- Use short, direct sentences and active voice.
- Use one idea per sentence.
- Explain each abbreviation at first use.
- Start every note with YAML frontmatter.
- Open every note with a `> [!info]+ Key idea` callout.
- Use callouts in the `> [!title]+` then `>` blank-line form.
- Do not use `==highlighting==`. Minimize bold text.
- Give every code block a language identifier and explain it.
- End every substantive note with `## References` and an access date.
- Use Mermaid node IDs with quoted labels. Never put semicolons in diagram text.
- Label all untested output as illustrative.

---

## 14. Completion Criteria

- [x] All 470 notes exist with non-empty content.
- [x] Every note has frontmatter, one H1, the key-idea callout, and References with an access date.
- [x] Every note covers the five depth levels where applicable.
- [x] Every lab has the 20 required sections in exact order.
- [x] Mermaid diagrams use node IDs, quoted labels, and no semicolons.
- [x] All internal links resolve to notes that exist.
- [x] All code blocks have language identifiers and explanations.
- [x] OWASP Top 10 2025 and API Security Top 10 2023 names match the official releases.
- [x] No vulnerable example lacks a secure alternative.
- [x] ISSUES.md records all unresolved items.
- [x] Local validation is recorded in LOG.md.

---

## 15. Final Assessment

1. Trace a request from DNS resolution to rendered HTML and name every security boundary.
2. Explain TLS 1.3 without looking at notes and validate a certificate chain with `openssl`.
3. For SQL injection, XSS, CSRF, and SSRF, state the root cause and the exact control that fixes it.
4. Map a finding to the correct OWASP Top 10 2025 category and explain why it is not a 2021 category.
5. Build a session flow with secure cookies and rotation.
6. Validate a JWT and explain every claim you check.
7. Draw the OAuth 2.0 Authorization Code flow with PKCE and name each validation step.
8. Secure a REST endpoint against BOLA and prove the fix with a local test.
9. Write a CSP that blocks inline scripts and explain report-only mode.
10. Complete selected labs, capture evidence, and write a remediation report.

---

## 16. References

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs](https://developer.mozilla.org/) — Mozilla. Accessed 2026-11-26.
