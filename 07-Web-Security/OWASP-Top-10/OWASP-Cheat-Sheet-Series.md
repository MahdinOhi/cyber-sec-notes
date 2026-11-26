---
title: OWASP Cheat Sheet Series
aliases:
  - OWASP Cheat Sheets
  - Cheat Sheet Series
tags:
  - web-security
  - owasp
  - guidance
  - secure-coding
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP Cheat Sheet Series

The OWASP Cheat Sheet Series is a collection of short, focused documents that give practical secure development guidance. Each cheat sheet targets one topic, such as password storage, cross-site scripting prevention, or cross-origin resource sharing. This note explains what the series is, how it fits with the other OWASP projects, and how to use it without treating it as a substitute for design work.

> [!info]+ Key idea
>
> Cheat sheets turn security principles into concrete actions for developers. Use them while writing code and reviewing it. They are implementation guidance, not requirements or test procedures.

## Fundamentals

### What the series provides

A cheat sheet is a compact reference. It states a problem, lists recommended controls, and often shows code or configuration. The goal is to help a developer make a safe choice at the moment of implementation. The series covers many topics, including:

- Authentication and password storage.
- Session management.
- Authorization and access control.
- Cross-site scripting prevention.
- SQL injection prevention.
- Cross-site request forgery prevention.
- Content Security Policy.
- Cryptographic storage and transport.
- Error handling and logging.
- Input validation and output encoding.
- Deserialization and file upload.
- Cross-origin resource sharing.
- HTML5 security and clickjacking defense.

Each document is maintained by volunteers and reviewed by the OWASP community. The series is openly licensed.

> [!note+] Where it fits
>
> The Top 10 prioritizes risks. [[OWASP-ASVS]] defines requirements. [[OWASP-WSTG]] defines tests. The Cheat Sheet Series shows how to implement controls. [[OWASP-SAMM]] measures program maturity. Use all five at different points in the lifecycle.

### Why focused guidance works

Developers context-switch constantly. A long standard is hard to consult while writing a function. A one-page cheat sheet with a clear recommendation is easy to apply. The series also reduces the chance that a developer invents a control incorrectly. For example, the password storage cheat sheet states which functions to use and which to avoid.

### Terminology

- Control (a measure that reduces risk, such as output encoding).
- Sink (an application programming interface, or API, that can be dangerous with untrusted input).
- Source (a place where untrusted input enters the application).
- Defense in depth (multiple layers of controls so one failure is not fatal).
- Context-aware encoding (encoding chosen for the exact destination of data).

## Technical internals

### Anatomy of a cheat sheet

A typical cheat sheet has a short introduction, a statement of the risk, a list of recommended controls, and examples. Many include a summary box with the most important rules. The recommendation is deliberately prescriptive. This is useful because ambiguity leads to weak implementations.

A cheat sheet usually distinguishes primary controls from secondary ones. For cross-site scripting, primary controls are safe sinks and context-aware output encoding. A Content Security Policy is a secondary layer. Understanding that hierarchy prevents a team from relying on the wrong control.

### Mapping cheat sheets to the 2025 categories

The table below connects common cheat sheets to current categories.

| Cheat sheet topic | Relevant category |
|---|---|
| Authorization | A01 Broken Access Control |
| Cross-Site Request Forgery Prevention | A01 Broken Access Control |
| Configuration and Node.js security | A02 Security Misconfiguration |
| Dependency and build guidance | A03 Software Supply Chain Failures |
| Cryptographic Storage and Transport Layer Security | A04 Cryptographic Failures |
| SQL Injection Prevention and XSS Prevention | A05 Injection |
| Threat modeling and transaction authorization | A06 Insecure Design |
| Authentication and Session Management | A07 Authentication Failures |
| Deserialization and Digital Signature | A08 Software or Data Integrity Failures |
| Logging and Logging Vocabulary | A09 Security Logging and Alerting Failures |
| Error Handling | A10 Mishandling of Exceptional Conditions |

Use the table to find guidance while implementing a fix. The category names are the verified 2025 names.

### From guidance to code

The workflow below shows how a cheat sheet recommendation becomes verified code.

```mermaid
flowchart TD
  Risk["Identify the risk"] --> Sheet["Read the relevant cheat sheet"]
  Sheet --> Choose["Choose the recommended control"]
  Choose --> Implement["Implement with a vetted library"]
  Implement --> Review["Code review against the cheat sheet"]
  Review --> Test["Test with WSTG cases"]
  Test --> Verify["Verify with ASVS requirements"]
```

The diagram places the cheat sheet between risk identification and implementation. It does not replace review or testing. A recommendation applied without verification can still be wrong.

### Common recommendations summarized

- Store passwords with Argon2id, bcrypt, scrypt, or PBKDF2. Never use fast general-purpose hashes.
- Use parameterized queries for all SQL data values.
- Prefer safe Document Object Model (DOM) sinks such as `textContent` over `innerHTML`.
- Apply CSRF tokens and SameSite cookies for cookie-authenticated state changes.
- Set a Content Security Policy and begin in report-only mode.
- Validate certificates in all server-to-server calls.
- Log security events without secrets and sanitize user input in log messages.
- Fail closed on error paths.
- Keep sensitive state on the server and reference it with opaque identifiers.

## Security analysis

### Strengths

The series is practical and easy to read. It reflects broad community review. It is technology-neutral in many topics but includes stack-specific sheets where needed. It is short enough to use during implementation. It points to further reading for depth.

### Limitations

1. A cheat sheet is not a standard. It does not define compliance levels.
2. Recommendations can be outdated if a topic is not actively maintained. Record the access date and check the current page.
3. A cheat sheet cannot understand your threat model. You still need design decisions.
4. Copying sample code without understanding it can introduce flaws.
5. A checklist of controls can create false confidence.

> [!warning]+ Avoid this mistake
>
> Do not implement cryptography from a copied snippet without using a maintained library. Cheat sheets recommend vetted libraries precisely because custom crypto is error-prone.

### Choosing the right guidance

Start from the risk or the requirement. A finding from [[OWASP-WSTG]] tells you what failed. The relevant cheat sheet tells you how to fix it. [[OWASP-ASVS]] tells you how to verify the fix. This three-step pattern keeps work focused and evidence-based.

## Practical implementation

### Applying the XSS cheat sheet

```javascript
// Vulnerable illustrative rendering for a local lab only.
document.getElementById("profile").innerHTML = userInput;
```

```javascript
// Secure alternative recommended by the XSS cheat sheet.
document.getElementById("profile").textContent = userInput;
```

Explain the code. The vulnerable version treats input as markup and allows script execution. The secure version uses a safe sink that writes text. Dependencies are a browser and a local page. Expected output is literal text in both cases for harmless input, with script blocked in the secure version for crafted input. Security implication: choosing a safe sink removes the need for complex escaping in this context. A common error is sanitizing with an incomplete filter. Verify in your own lab page.

### Applying the password storage cheat sheet

```python
# Secure password hashing following OWASP guidance.
from argon2 import PasswordHasher

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=4)

def register(password: str) -> str:
    return ph.hash(password)

def check(stored: str, candidate: str) -> bool:
    try:
        return ph.verify(stored, candidate)
    except Exception:
        return False
```

Explain the code. `PasswordHasher` from `argon2-cffi` uses Argon2id by default. The parameters tune cost and memory. The hash string stores the parameters and salt. The check function uses library verification. Dependencies are Python 3.11 and `argon2-cffi`. Expected output is an encoded hash and a boolean. Security implication: use reviewed parameters and a maintained library. A common error is storing a plain SHA-256 digest. Verify by hashing the same password twice and confirming distinct outputs that both verify.

### Applying the logging cheat sheet

```json
{
  "timestamp": "2026-11-26T00:00:00Z",
  "event": "authorization_denied",
  "subject": "lab-user-1",
  "object": "invoice-1002",
  "result": "denied",
  "correlation_id": "lab-abc-123"
}
```

Explain the record. It uses named fields, a standard timestamp, and a correlation identifier. It contains no secrets and no sensitive personal data. Prerequisites are a local structured logger. Expected output is one JSON line. Security implication: structured fields make detection rules reliable. A common error is logging a free-form message with user input. Verify that a crafted newline cannot create a second line.

## Advanced topics

### Contributing and staying current

The series is open source. Corrections and new sheets are proposed through its repository. When a recommendation changes, update internal guidance and code templates together. Record the access date for each sheet you rely on, because security guidance evolves.

### Combining the series with a secure development lifecycle

Embed cheat sheet rules into linters, code templates, and review checklists. A rule that lives only in a document is easy to forget. A linter rule that blocks `innerHTML` assignments makes the guidance immediate. Pair this with training so developers understand why the rule exists.

### Relationship to other categories

Cheat sheets map to every Top 10 category. They are most useful for implementation-heavy categories such as [[A05-2025-Injection]], [[A04-2025-Cryptographic-Failures]], and [[A07-2025-Authentication-Failures]]. For design-heavy categories, pair them with threat modeling.

## Summary

The OWASP Cheat Sheet Series gives short, practical secure coding guidance for many topics. Use it during implementation and code review. It complements ASVS requirements and WSTG tests but does not replace design work or verification. Always check the current version and record the access date.


## Review questions with worked answers

Question one. What is a cheat sheet in this series? A short, focused document that gives practical secure development guidance for one topic.

Question two. Which project defines requirements? ASVS. The cheat sheet series shows how to implement controls, not what to verify.

Question three. Which project defines tests? WSTG. The cheat sheet series is used during implementation and code review.

Question four. Why prefer safe sinks over sanitizers? A safe sink such as textContent treats data as data. A sanitizer must correctly parse and transform markup, which is error-prone.

Question five. What is defense in depth in this context? Multiple layers, such as output encoding plus a Content Security Policy, so one failure is not fatal.

Question six. Should a cheat sheet be treated as a standard? No. It is guidance. Record the access date because recommendations change.

## Extended scenario: applying guidance during a code review

A developer adds a feature that displays a user-supplied display name. The reviewer consults the cross-site scripting cheat sheet. The recommendation is to use a safe sink. The code uses innerHTML. The reviewer asks for textContent. The developer asks whether an escaping function would be enough. The reviewer explains that context matters and that a safe sink removes the parse step entirely.

The same review touches authentication. The new registration handler stores a SHA-256 digest. The password storage cheat sheet recommends Argon2id. The reviewer asks for a vetted library with a salt and reviewed parameters. The developer adds a library and a test that verifies two hashes of the same password differ.

```python
# Illustrative library-based password hashing for a local lab.
from argon2 import PasswordHasher

ph = PasswordHasher()

def register(password):
    encoded = ph.hash(password)
    return encoded

def verify(encoded, candidate):
    return ph.verify(encoded, candidate)
```

Explain the code. The library encodes parameters and salt in the output. Verification uses the library rather than string comparison. Dependencies are Python 3.11 and argon2-cffi. Expected output is an encoded hash and a boolean. Security implication: using a maintained library avoids custom crypto. A common error is storing a fast general-purpose hash. Verify with two hashes of one password in the lab.

## Extended scenario: turning guidance into linters

A team wants cheat sheet rules applied consistently. Add a lint rule that flags assignments to innerHTML. Add a dependency check that flags known vulnerable versions. Add a test that asserts session cookies carry Secure and HttpOnly. Each rule turns a document recommendation into an immediate signal. Pair the rule with training so developers understand the reason.

Rules must be maintained. A new framework may introduce a safe alternative that the lint rule should prefer. Review the rule set when dependencies change.

## Extended scenario: logging guidance in practice

The logging cheat sheet recommends structured events without secrets. A service logs raw request bodies. The team changes it to emit named fields. A crafted username with a newline no longer creates a forged entry. Detection rules can now group by event type and subject. The result improves both security and operations.

## Extended scenario: avoiding common misuse

A developer copies a code sample from a cheat sheet without reading the surrounding explanation. The sample assumes a trusted context that does not apply. The fix is to understand the recommendation before applying it. Cheat sheets are short, so the explanation is usually a few sentences. Read them.

A second misuse is applying a control from the wrong category. A Content Security Policy helps against script injection but does not fix broken authorization. Choose the guidance that matches the root cause.

## Extended scenario: mapping to the Top 10

Use the verified 2025 names when you map a fix to a category. Password storage guidance supports A07 Authentication Failures and A04 Cryptographic Failures. Output encoding supports A05 Injection. Logging guidance supports A09 Security Logging and Alerting Failures. Error handling guidance supports A10 Mishandling of Exceptional Conditions. State which category the finding used and why.

## Final notes

The cheat sheet series is practical implementation guidance. Read it during coding and review. It complements ASVS, WSTG, and SAMM but does not replace design work or verification. Check the current version and record the access date in your notes.


## Extended questions and practical notes

Question seven. Which cheat sheet helps with password storage? The Password Storage Cheat Sheet. It recommends vetted functions and warns against fast general-purpose hashes.

Question eight. Which cheat sheet helps with cross-origin configuration? The Cross-Origin Resource Sharing guidance on the OWASP site and the browser documentation. Cheat sheets are implementation guidance, not standards.

Question nine. Why is a safe sink preferred over a filter? A safe sink removes the parse step. A filter must anticipate every parser quirk.

Question ten. Should cheat sheet code be copied directly? Only after understanding the assumptions. Adapt it to your context and verify with tests.

## Extended scenario: a secure coding checklist

A team turns cheat sheet recommendations into a checklist for code review. The list includes parameterized queries, safe DOM sinks, Argon2id password storage, protected cookies, generic errors, structured logs without secrets, and least privilege. Each item has a short reason. Reviewers use the list on every change.

The list is versioned and reviewed when OWASP updates the series. A new framework may change the recommended API. The checklist points to the current cheat sheet rather than embedding a stale code sample. This keeps guidance useful over time.

## Extended scenario: applying the error handling sheet

A handler returns the raw exception to the client. The reviewer points to the error handling guidance. The developer changes it to log details internally and return a generic message with a reference identifier. A test triggers an error and asserts that no path or version appears. The finding maps to A10:2025 when the root cause is the error path, or A02 when it is a debug setting.

## Extended scenario: applying the logging sheet

A service logs request bodies. The reviewer points to the logging guidance. The developer replaces it with structured events containing named fields and no credentials. A newline in a username no longer creates a forged line. Detection rules become reliable because fields are consistent.

## Extended scenario: training with cheat sheets

New developers read one cheat sheet per week and apply it to the lab application. They write a short note explaining the recommendation and the code change. This active approach works better than reading a list. Pair it with the Top 10 overview so they understand why the topic matters.

## Extended scenario: limitations in practice

A cheat sheet cannot know your threat model. A recommendation that fits one application may be excessive or insufficient for another. Use design review to decide which controls apply. Verification through ASVS and WSTG then confirms that the chosen controls work.

## Final notes (continued)

The cheat sheet series provides short, practical guidance for implementation. Use it during coding and review, check the current version, record the access date, and pair it with design work and verification. It complements but does not replace the other OWASP projects.


## Final verification note

Cheat sheets are implementation guidance. Use them while coding and reviewing, check the current version, and record the access date. A control that fits one application may not fit another, so apply design judgment. Verification through ASVS and WSTG confirms the result.

The series complements the four other OWASP resources in this chapter. Together they cover awareness, requirements, testing, guidance, and program maturity. Keep that map in mind when someone asks which OWASP resource to use. The answer depends on which question they are asking.


## Final note on the five resources

The cheat sheet series is the implementation guidance among five OWASP resources. The Top 10 sets priorities. ASVS defines verification requirements. WSTG provides tests. Cheat sheets show how to implement controls. SAMM measures program maturity. Each answers a different question, and a team needs all five for a complete program.

A cheat sheet is short by design. Read the few sentences around a recommendation before applying code. Check the current version and record the access date. Use design review to decide which controls apply and verification to confirm they work. Cite the OWASP series and the repository in the references. This completes the set of resource notes in this chapter.

## References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series GitHub repository](https://github.com/OWASP/CheatSheetSeries) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP SAMM](https://owasp.org/www-project-samm/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs](https://developer.mozilla.org/) — Mozilla. Accessed 2026-11-26.
- [Python argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — Authors. Accessed 2026-11-26.
