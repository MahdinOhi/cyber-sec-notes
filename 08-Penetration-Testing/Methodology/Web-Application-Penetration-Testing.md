---
title: Web Application Penetration Testing
aliases:
  - Web Application Pen Test
  - Web App Testing
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Web Application Penetration Testing

> [!info]+ Key idea
>
> Web application penetration testing assesses applications reached through a browser to find flaws in authentication, authorization, input handling, and business logic. The OWASP Web Security Testing Guide and OWASP Top 10 provide the structure, while safe labs provide the practice.

> [!warning]+ Authorization boundary
>
> Test only applications you own or have written permission to assess. Use deliberately vulnerable applications such as OWASP Juice Shop, OWASP WebGoat, or DVWA in an isolated network. Never test a public website without explicit written authorization.

---

## 1. Definition and scope

Web application penetration testing evaluates a web application and its supporting components. It targets the application layer, not the network layer, although both are related.

A typical engagement covers:

- Information gathering about the application and its technologies.
- Authentication and session management testing.
- Authorization and access control testing.
- Input validation testing, including injection flaws.
- Business logic testing.
- Client-side testing.
- Configuration and error handling review.

The main reference is the OWASP Web Security Testing Guide (WSTG), a structured methodology for testing web applications. The OWASP Top 10 lists the ten most critical web application security risks. The current edition is the 2025 edition.

> [!note]+ Current standards
>
> This vault uses OWASP Top 10 2025. Server-Side Request Forgery (SSRF, an attack where the server makes requests to unintended locations) is included inside A01:2025 rather than as a separate category. Older notes that list SSRF as A10 may be outdated.

---

## 2. Why web testing exists

Web applications are the most common way organizations expose functionality to users. They also receive untrusted input constantly. That combination creates many flaws.

Network testing cannot find a broken authorization check because the network sees only a connection. Web testing examines what the application does with requests. It answers: can one user access another user's data, can input change a database query, can a session be reused?

Web testing also validates business logic, which automated scanners handle poorly. A discount that can be applied twice, an order that can be submitted with a negative quantity, or a password reset that trusts a client-side flag are logic flaws. They require human reasoning.

---

## 3. The web testing process

```mermaid
flowchart TD
  A["Authorized application and accounts"] --> B["Map the application"]
  B --> C["Identify entry points"]
  C --> D["Test authentication and sessions"]
  D --> E["Test authorization"]
  E --> F["Test input handling"]
  F --> G["Test business logic"]
  G --> H["Review configuration"]
  H --> I["Verify and document findings"]
```

The diagram follows the WSTG structure. Mapping comes first because the tester must know what exists before testing it.

Inputs and outputs:

- Input: application address, test accounts, written scope.
- Mapping output: a list of pages, parameters, and functions.
- Test output: verified findings grouped by category.
- Final output: evidence, severity, and remediation.

Dependencies: a stable lab application, test accounts with different privilege levels, and a safe method to capture requests. Decision points include which functions are high risk and whether a proof is safe to run.

---

## 4. Depth level 1: fundamentals

A beginner should understand the HTTP request first. A typical request contains a method, a path, headers, and a body.

```http
GET /profile?id=1001 HTTP/1.1
Host: lab-app.local
Cookie: session=LAB_TEST_SESSION
User-Agent: lab-browser
```

Objective: request a user profile in the lab application. Structure: the method is GET, the path includes a parameter `id`, and a session cookie identifies the user. Expected output: an HTML page or JSON response. Interpretation: the `id` parameter is an entry point to test. Limitation: the request may be protected by a web application firewall. Security implication: if changing `id` reveals another user's data, an insecure direct object reference exists.

A safe lab exercise with a deliberately vulnerable application:

```bash
# Purpose: fetch the lab application homepage and inspect headers.
curl -s -I http://192.168.80.20
```

Expected output: status line and headers. Interpretation: headers reveal server and framework hints. Common errors: connection refused. Defensive relevance: headers should not expose unnecessary version details.

---

## 5. Depth level 2: core theory

Web testing rests on several core ideas.

Trust boundaries. The client is untrusted. Every value from a request — parameters, headers, cookies, uploaded files — can be controlled by an attacker. Server-side code must validate all of it.

Sessions. HTTP is stateless, so applications use sessions to remember users. A session identifier stored in a cookie acts as a temporary credential. Testing whether identifiers are predictable, reusable, or stealable is central.

Authorization. Authentication answers who the user is. Authorization answers what the user may do. A common flaw is broken access control, where the application authenticates correctly but fails to check permissions on each action.

Injection. When input is concatenated into a query, command, or interpreted structure, the input can change the meaning of that structure. SQL injection and command injection are examples.

Business logic. Applications encode rules such as pricing and workflow. Logic flaws abuse these rules without breaking syntax. They are hard to detect automatically.

---

## 6. Depth level 3: technical internals

Several internals matter in web testing.

SQL injection occurs when a database query is built from untrusted text. The database parses the combined string, so attacker input becomes commands. A safe proof uses a harmless input that changes the query result in a visible way. The fix is parameterized queries.

Cross-site scripting (XSS, injection of scripts into pages viewed by other users) occurs when the application includes untrusted input in a page without proper encoding. The browser executes the script in another user's context. Types include reflected, stored, and document object model based XSS.

Insecure direct object reference (IDOR) occurs when an application uses a client-supplied identifier to access an object without checking ownership. The mechanism is a missing authorization check.

Server-side request forgery (SSRF) occurs when a server fetches a URL supplied by the user without restrictions. The attacker can make the server contact internal systems. In OWASP Top 10 2025, SSRF is part of A01:2025 Broken Access Control.

Authentication flaws include weak passwords, credential stuffing (reusing leaked credentials), missing multi-factor authentication, and flawed session expiry.

Cross-site request forgery (CSRF, forcing a user's browser to submit an unwanted request) occurs when state-changing actions do not require an unpredictable token.

---

## 7. Depth level 4: practical implementation in a lab

Use a local vulnerable application in an isolated network. The following steps show the pattern.

Step 1, map the application with a browser or an intercepting proxy such as OWASP ZAP running locally. Record each request and response.

Step 2, test authorization with two test accounts of different privilege. Request a resource with the lower-privileged account and observe whether access is denied.

```bash
# Purpose: check access control on a lab resource with a low-privilege session.
curl -s -i -b "session=LAB_LOW_PRIV_SESSION" \
  http://192.168.80.20/admin-panel
```

Expected output: either a denial or the admin page. Interpretation: a denial is correct; an admin page indicates broken access control. Common errors: session expiry. Limitation: one endpoint does not prove all endpoints are safe. Defensive relevance: server-side authorization must be enforced on every request.

Step 3, test input handling with harmless values. For a search field, submit a value that would change a query if concatenated. Observe whether the response differs in a way that indicates interpretation. Do not use destructive payloads.

Step 4, document each verified finding with the request, the response, the account used, and the fix. Mark untested examples as illustrative.

> [!important]+ Safe proof rule
>
> Use only harmless proofs in the lab. Read a known test value, show a denial, or display a controlled message. Do not delete data, modify real records, or affect other users.

---

## 8. Depth level 5: advanced practice

At an advanced level, web testing integrates with source code and APIs.

Single-page applications (SPAs) move logic to the browser and communicate through APIs. Testing must include both the client bundle and the API. See [[API-Penetration-Testing]].

Authentication systems using JSON Web Tokens (JWT, a signed token format) require checking signature validation, algorithm handling, and expiry. A tester verifies these in a lab with controlled tokens.

Web application firewalls can block obvious payloads. A tester may need subtler, still harmless inputs to confirm a flaw. This must stay within the rules of engagement.

Automation helps with crawling and repeated requests, but human review decides which behavior is a real flaw. Scanners produce false positives.

Reporting maps findings to OWASP Top 10 2025 categories and, where useful, to Common Weakness Enumeration (CWE) identifiers. Severity uses CVSS version 4.0. Business impact is explained separately.

---

## 9. Common mistakes, decision points, and completion criteria

Common mistakes:

- Testing a public site without authorization.
- Relying only on a scanner.
- Testing with a single account, missing authorization flaws.
- Using destructive payloads in a lab when a harmless one works.
- Assuming client-side validation protects the server.
- Forgetting to test APIs used by the application.

Decision points:

- Which accounts are needed?
- Which functions are high risk?
- Is a proof safe in the current environment?
- Is source code available for white-box confirmation?

Completion criteria for this note:

1. Name the main WSTG test categories.
2. Explain authorization versus authentication.
3. Describe three injection types and their fixes.
4. Run a safe lab test with two accounts and interpret the result.

---

## 10. Connection to Module 01

This note is the web target view from [[Types-of-Penetration-Testing]]. It connects to [[API-Penetration-Testing]], [[White-Box-Testing]], [[Threat-Modeling-for-Penetration-Testers]], and [[Vulnerability-Discovery]]. Full HTTP and vulnerability detail is in `07-Web-Security/`.

---

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) — OWASP, 2025. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP ZAP User Guide](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-26.
