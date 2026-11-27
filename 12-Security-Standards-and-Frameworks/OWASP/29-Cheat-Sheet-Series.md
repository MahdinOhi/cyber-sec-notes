---
title: OWASP Cheat Sheet Series
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Beginner to Intermediate
tags:
  - owasp
  - cheat-sheets
  - secure-coding
  - implementation-guidance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/
  - https://github.com/OWASP/CheatSheetSeries
---

# OWASP Cheat Sheet Series

> [!info]+ Key idea
>
> The Cheat Sheet Series turns security standards into short, practical implementation guidance. Each cheat sheet focuses on one topic and gives rules that a developer can apply while writing code.

## Introduction

The OWASP Cheat Sheet Series is a collection of focused documents that explain how to implement specific security controls. It is maintained as a community project in the OWASP/CheatSheetSeries repository and published as a browsable website. The site provides several indexes: an alphabetical index, an index organized against [[27-ASVS]], an index against MASVS, an index against the Proactive Controls, and an index against the OWASP Top 10.

The series exists because standards are sometimes too abstract for the moment of coding. A developer writing a login form does not want to read a whole verification standard. They want to know how long a password should be, how to store it, how to handle a failed attempt, and what to log. A cheat sheet answers those questions in a compact form.

> [!note]+ Guidance, not a standard
>
> A cheat sheet is implementation guidance. It is not a normative requirement and it does not create compliance. Use it to decide how to satisfy a requirement from [[27-ASVS]] or a risk from [[04-OWASP-Top-10-2025-Overview]].

## Purpose and Intended Uses

The series serves several audiences at once.

1. Developers use a cheat sheet while implementing a control. The guidance is written as rules, which makes it easy to turn into code review comments.
2. Reviewers use a cheat sheet as a checklist during code review. If a change touches session cookies, the Session Management cheat sheet lists what to check.
3. Testers use a cheat sheet to understand what correct behaviour looks like. [[28-WSTG]] explains how to test; a cheat sheet explains what the tester should expect.
4. Trainers use cheat sheets as teaching material because each document is self-contained.

The project's index structure is itself useful. If your organization has adopted ASVS, the ASVS index lets you move from a requirement to the relevant implementation guidance. If you are working on a mobile application, the MASVS index serves the same purpose. This is a practical bridge between "what must be true" and "how do I build it".

## How the Series Is Organized

A cheat sheet normally concentrates on one subject. Examples visible in the official index include Authentication, Authentication Patterns, Authorization, Access Control, Session Management, Password Storage, Cross-Site Request Forgery Prevention, Cross Site Scripting Prevention, SQL Injection Prevention, Injection Prevention, Input Validation, Output Encoding, Content Security Policy, HTTP Headers, HTTP Strict Transport Security, Cryptographic Storage, File Upload, Error Handling, REST Security, GraphQL, Docker Security, and many others. The index also contains newer topics such as AI Agent Security and Bot Management, which shows that the series evolves with practice.

Each sheet typically follows a simple pattern.

- A short introduction states the problem and the scope.
- A set of rules states what to do and what to avoid. Rules are often written in positive form, such as "encode data for the output context".
- Code examples show the rule in one or more technologies.
- A reference list points to deeper material, including standards and research.

The strength of this format is speed. The weakness is that rules can be misapplied when the reader ignores the scope statement. A rule written for a browser context is not automatically correct for a mobile client or a server-to-server API.

```mermaid
flowchart TD
  A["Identify the control or risk"] --> B["Find the matching cheat sheet"]
  B --> C["Read scope andrules"]
  C --> D["Choose the rule that fits your context"]
  D --> E["Implement in application code"]
  E --> F["Verify with tests and review"]
  F --> G["Update implementation when guidance changes"]
```

The diagram shows the intended workflow. Start from a control or a risk, not from a random sheet. Read the scope before the rules. Implement, verify, and revisit when the guidance changes. The last step matters because web platform behaviour evolves.

> [!warning]+ One sheet is not a complete design
>
> A login page touches authentication, session management, password storage, error handling, logging, rate limiting, and transport security. Reading only the Authentication cheat sheet is not enough. Use the related sheets together.

## Core Guidance by Topic

This section summarizes the guidance themes that matter most for web applications. It explains the ideas in original words. For exact rules and current examples, read the official sheets.

### Authentication and Password Storage

Authentication guidance emphasizes strong credential storage, careful recovery flows, and resistance to automated guessing. Passwords must never be stored in plain text or with a fast general-purpose hash. Use a password hashing function designed for the purpose, such as Argon2id, with a unique salt per credential.

A secure authentication flow has several parts: a login endpoint that applies rate limiting, a credential verifier that uses a constant-time comparison, a session identifier that rotates after successful login, and a recovery flow that does not reveal whether an account exists. See [[35-Secure-Authentication-Example]] for a worked example with vulnerable and corrected code.

A common mistake is to treat multi-factor authentication as an optional enhancement. For privileged accounts it is a baseline control. Another mistake is to implement account lockout so aggressively that an attacker can deny service by locking many accounts. Use rate limiting with careful thresholds and monitor for abuse.

### Session Management

Session guidance covers identifier generation, transport, storage, lifetime, and invalidation. A session identifier must be unpredictable, transmitted only over HTTPS, protected from JavaScript where possible, and rotated at authentication and privilege changes. Cookies should use `Secure`, `HttpOnly`, and an appropriate `SameSite` value.

The important insight is that a session identifier is a bearer credential. Whoever holds it can act as the user. That is why rotation after login matters, and why logout must invalidate the identifier on the server, not just delete a cookie in the browser. See [[35-Secure-Authentication-Example]] for the corrected pattern.

### Input Validation and Output Encoding

These are two different controls that are often confused.

Input validation asks whether data is acceptable. Use an allowlist of expected types, lengths, and patterns. Reject unexpected values rather than trying to clean them. Canonicalize before validating, so that encoded forms cannot bypass a check.

Output encoding asks how acceptable data is represented safely in a destination context. HTML body, HTML attribute, JavaScript string, CSS, and URL each need a different encoding function. A single generic escape routine is not sufficient.

The following pair shows the problem and the fix.

```python
from flask import Flask, request, render_template_string

app = Flask(__name__)

@app.get("/search")
def search_vulnerable():
    term = request.args.get("term", "")
    template = "<html><body>Results for: " + term + "</body></html>"
    return render_template_string(template)
```

Vulnerable version explanation: the request parameter is concatenated directly into an HTML template. A value containing a script tag is rendered as markup. This is a reflected cross-site scripting flaw. The prerequisite for the example is a local Flask application; the dependency is Flask, installed in a virtual environment with `pip install flask`.

```python
from flask import Flask, request, render_template

app = Flask(__name__)

@app.get("/search")
def search_corrected():
    term = request.args.get("term", "")
    if len(term) > 100:
        return "invalid term", 400
    return render_template("search.html", term=term)
```

Corrected version explanation: the template engine applies contextual escaping when it inserts the variable. The length check is input validation; the escaping is output encoding. The two controls work together. Run this only in a local lab. Expected output format: an HTML page where special characters appear as text, not markup. Limitations: this example covers an HTML body context. Other contexts need other handling. Code status: NOT_TESTED in this environment. See [[36-Input-Validation-and-Output-Encoding]].

### SQL Injection Prevention

The rule is simple: use parameterized queries, also called prepared statements. A parameterized query sends the SQL structure and the data separately, so data can never be interpreted as SQL code. String concatenation with user input is the root cause of SQL injection.

```python
import sqlite3

def vulnerable_lookup(username: str):
    connection = sqlite3.connect("lab.db")
    cursor = connection.cursor()
    cursor.execute("SELECT id FROM users WHERE name = '" + username + "'")
    return cursor.fetchall()

def corrected_lookup(username: str):
    connection = sqlite3.connect("lab.db")
    cursor = connection.cursor()
    cursor.execute("SELECT id FROM users WHERE name = ?", (username,))
    return cursor.fetchall()
```

Explanation: the first function builds SQL from a string and is exploitable. The second function passes the value as a bound parameter. The question mark is a placeholder; the database driver sends the value separately. Prerequisites: Python and the standard `sqlite3` module, plus a local database file. Expected output format: a list of row tuples. Error handling in production should wrap connection management in a context manager and log failures without echoing the query. Code status: NOT_TESTED. See [[37-SQL-Parameterization]] and [[09-A05-2025-Injection]].

> [!important]+ Parameterization is not validation
>
> A parameterized query prevents SQL injection but still accepts values that your business logic may reject. Validate input for business rules, and parameterize for structural safety.

### Cross-Site Request Forgery Prevention

A cross-site request forgery (CSRF) attack makes a browser send a state-changing request from a page the user visited, using the user's existing session cookie. Prevention requires a value that the attacker cannot predict or read. The common approaches are a synchronizer token, a double-submit cookie, or a custom header combined with strict `SameSite` cookies.

For a state-changing endpoint, require a token in the request body or a custom header, and verify it on the server. Do not rely on the `Referer` header alone. Do not use GET requests for state changes. See [[38-CSRF-Protection]] for a full example.

### Security Headers and Content Security Policy

Response headers are a cheap defence-in-depth layer. Important headers include `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, and `Referrer-Policy`. A content security policy (CSP) restricts which sources may load scripts, styles, images, and other resources. A well-designed CSP makes cross-site scripting harder to exploit even when an encoding mistake exists.

Start with a report-only policy to learn what your application loads, then tighten it. Avoid `unsafe-inline` in the long term, because it weakens the protection. See [[39-Security-Headers-and-CSP]] for configuration examples and a verification script.

### API Security

API guidance focuses on authorization at every endpoint, schema validation, consistent error responses, and resource limits. An API must not trust that a request came from a trusted client. Every object identifier must be checked against the authenticated principal. Rate limiting protects authentication endpoints and expensive operations. See [[40-API-Authorization-and-Rate-Limiting]] and [[16-OWASP-API-Security-Top-10-2023-Overview]].

## Using the Indexes Effectively

The site offers indexes that map cheat sheets to other OWASP artefacts. Use them in two directions.

Forward direction: you have a requirement or a risk and you need implementation guidance. Find the requirement in [[27-ASVS]] or the risk in [[04-OWASP-Top-10-2025-Overview]], then use the corresponding index to find a sheet.

Reverse direction: you are reviewing an implementation and you want to know which requirements it affects. Start from the sheet and read its references. This helps when writing test cases for [[28-WSTG]].

> [!tip]+ Build a local index
>
> Keep a short table in your project that maps each control you implement to the cheat sheet you followed. This makes code review faster and helps you notice when guidance has changed.

## Practical Use: Checking a Local Set of References

The following Python script checks whether a small list of cheat sheet URLs is reachable. It is useful when you maintain a local reading list.

Purpose: test a list of cheat sheet URLs and report status codes.
Prerequisites: Python 3.9 or later and network access from your machine. Dependencies: standard library only. Installation: none.
Security considerations: the script performs HTTP GET requests to public OWASP pages. Run it from a normal user account and do not send credentials.

```python
from urllib.request import Request, urlopen
from urllib.error import URLError, HTTPError

URLS = [
    "https://cheatsheetseries.owasp.org/",
    "https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html",
    "https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html",
]

for url in URLS:
    try:
        request = Request(url, method="HEAD", headers={"User-Agent": "local-check/1.0"})
        with urlopen(request, timeout=10) as response:
            print(f"{response.status} {url}")
    except HTTPError as error:
        print(f"HTTP {error.code} {url}")
    except URLError as error:
        print(f"unreachable {url}: {error.reason}")
```

Explanation: the script sends a HEAD request so that it does not download full pages. `HTTPError` covers responses with error status codes. `URLError` covers connection failures such as DNS or timeout problems. The user agent identifies the check.

Expected output format: one line per URL with a status code and the address. This note does not print results, because reachability changes over time. A 200 status means the page responded at that moment; a 403 may mean the site blocks automated clients rather than that the page is gone. Error handling is built into the two `except` blocks. Limitations: a reachable URL does not prove that the content is current. Code status: NOT_TESTED in this environment.

Testing method: run the script once on your machine and compare the results with a browser. If a URL fails in the script but works in the browser, treat it as a client restriction, not a broken link.

## Limitations and Common Mistakes

The Cheat Sheet Series is valuable but bounded.

- Cheat sheets are summaries. They cannot explain every framework version or every platform quirk.
- Guidance changes. A rule that was correct in an earlier release of a framework may be unnecessary or wrong today.
- Some sheets overlap. Two sheets may give slightly different advice for the same problem. Read the scope and prefer the more specific sheet.
- A cheat sheet does not verify your code. You still need tests, review, and assessment.
- Copying examples without understanding them produces fragile security. Adapt examples to your language and context.

Common mistakes include applying a browser rule to a native mobile client, using one output encoding function for every context, treating `SameSite` cookies as a complete CSRF defence, and adding security headers without testing whether the application still works.

## Relationship to Other OWASP Projects

The series is the implementation layer of the OWASP ecosystem. [[27-ASVS]] provides the requirements. [[28-WSTG]] provides the tests. [[30-SAMM]] measures the process. [[31-Dependency-Check]] and [[32-ZAP]] automate part of the verification. [[33-Juice-Shop-and-WebGoat]] provides practice targets. [[34-Threat-Dragon-and-MASVS]] covers threat modeling and mobile requirements.

## Detailed Rules for Selected Sheets

A few topics deserve more explanation because they are frequently misunderstood. The examples below are illustrative and run only against a local application.

### CSRF Token Flow

A synchronizer token works as follows.

1. When a user requests a form, the server generates a random token, stores it in the session, and places it in the form.
2. The browser submits the form with the token in a hidden field or custom header.
3. The server compares the submitted token with the stored token using a constant-time comparison.
4. If they differ, the server rejects the request without performing the state change.

```http
POST /api/profile/email HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Cookie: session=<local-session-identifier>
X-CSRF-Token=<token-read-from-the-local-page>

{"email": "learner@example.test"}
```

The header value is a placeholder. Never place a real token in documentation. An attacker page on another origin cannot read this token because of the same-origin policy, so it cannot construct a valid request. The server must still verify the token; putting a value in a header is not a defence by itself.

Double-submit cookie is an alternative. The server sets a random cookie value and requires the same value in a request header. This avoids server-side token storage, but it needs careful cookie scope and strict transport security. `SameSite=Lax` or `SameSite=Strict` cookies add another layer, but they are not a complete replacement for tokens on all flows.

### Content Security Policy Example

A content security policy is delivered as a response header. It lists the origins from which the browser may load each resource type. The following header is a starting point for a simple local application that serves its own scripts and styles.

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

Explanation: `default-src 'self'` allows resources from the application's own origin and sets the fallback for types that are not listed. `script-src 'self'` prevents inline scripts and scripts from other origins. `object-src 'none'` blocks plug-in content. `base-uri 'self'` prevents an attacker from changing the base URL with injected markup. `frame-ancestors 'none'` prevents the page from being placed in a frame, which helps against clickjacking.

Expected result: the page loads normally if it uses only local scripts and styles. If the page relies on inline scripts or a content delivery network, those resources are blocked until the policy is adjusted or the code is refactored. A report-only header, `Content-Security-Policy-Report-Only`, lets you observe violations without breaking the application. Limitations: this is a simple policy. Applications with third-party integrations need a more detailed design.

### Security Headers at a Glance

| Header | Purpose | Key caution |
|---|---|---|
| Content-Security-Policy | Restricts resource sources and framing | Test in report-only mode first |
| Strict-Transport-Security | Requires HTTPS for future requests | Only send it over HTTPS and increase max-age gradually |
| X-Content-Type-Options | Stops MIME sniffing | Use the value `nosniff` |
| X-Frame-Options | Legacy clickjacking defence | Modern browsers prefer CSP frame-ancestors |
| Referrer-Policy | Limits referrer information in requests | Choose a value that fits analytics needs |
| Cache-Control | Controls caching of sensitive responses | Prevent caching of authenticated pages |

These headers are defence in depth. They reduce the impact of a mistake; they do not remove the mistake. For a full lab, see [[39-Security-Headers-and-CSP]] and [[Security-Headers-Lab]].

### Rate Limiting

Rate limiting restricts how many requests a client may make in a time window. It protects authentication endpoints from guessing, password reset endpoints from abuse, and expensive search endpoints from exhaustion. Keep counters by account and by source address, because an attacker may target one account from many addresses or many accounts from one address.

Return a consistent response when a limit is exceeded, and include `Retry-After` where appropriate. Do not leak whether an account exists through different limit behaviour. Log limit events for detection. See [[40-API-Authorization-and-Rate-Limiting]].

## Adopting the Series in a Team

A cheat sheet is most useful when a team treats it as shared knowledge rather than a document that one person read once. Three lightweight practices work well.

1. Link from your coding standards to the specific sheets that matter for your stack. A new contributor can then find the guidance at the point of need.
2. Add the sheet name to code review comments. A comment that says "see the Session Management cheat sheet on rotation" teaches the reason, not only the fix.
3. Revisit the index quarterly. The series adds and updates sheets, and a stale local link is a small but persistent source of bad advice.

> [!note]+ Keep a decision record
>
> When a cheat sheet offers several acceptable options, record which one you chose and why. For example, choose synchronizer tokens over double-submit cookies because your application already has server-side sessions. Six months later, nobody will remember the reasoning unless it is written down.

## Reading a Sheet Critically

Not every rule in a cheat sheet applies unchanged to every system. Read each sheet with three questions in mind.

1. What is the threat? A rule makes sense only when you know which attack it stops. If you cannot name the threat, you cannot judge whether the rule is complete.
2. What is the context? A browser application, a single-page application, a mobile client, and a server-to-server API have different trust boundaries. A rule written for one may need adaptation in another.
3. What does the framework already do? Modern frameworks provide built-in escaping, token handling, and session management. Using a framework feature correctly is usually safer than writing your own version from a snippet.

This habit prevents cargo-cult security. It also makes you a better reviewer, because you can explain why a change improves security instead of merely citing a rule.

## Final Note on Maintenance

The series is a living collection. New sheets appear as practice changes, and existing sheets are revised when frameworks or browsers change behaviour. When you adopt a rule, note the date and the sheet version or commit you consulted. This is especially important in fast-moving areas such as content security policy, cross-origin requests, and token handling. A short record turns a vague memory into an auditable decision, and it makes the next upgrade far less painful.

## Summary

The Cheat Sheet Series is the fastest way to move from a security concept to working code. Use it with an understanding of scope, verify its advice with tests, and keep a local record of which guidance you followed.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-27.
- [OWASP CheatSheetSeries GitHub Repository](https://github.com/OWASP/CheatSheetSeries) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Project](https://owasp.org/www-project-api-security/) — OWASP. Accessed 2026-11-27.
- [OWASP MASVS](https://mas.owasp.org/MASVS/) — OWASP Mobile Application Security. Accessed 2026-11-27.
