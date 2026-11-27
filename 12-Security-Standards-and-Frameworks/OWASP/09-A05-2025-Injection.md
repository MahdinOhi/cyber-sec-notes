---
title: A05 2025 Injection
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - top-10
  - injection
  - sql
  - xss
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A05_2025-Injection/
  - https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
  - https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html
---

# A05:2025 Injection

> [!info]+ Key idea
>
> Injection happens when untrusted input reaches an interpreter and is treated as commands. The 2025 category keeps SQL injection, cross-site scripting, command injection, and related flaws together because the root cause is the same: data and instructions are not kept separate.

## Position and Data

A05 fell from third in 2021 to fifth in 2025. It remains one of the most tested categories, with 100% of applications tested for some form of injection. OWASP maps 37 Common Weakness Enumerations (CWEs) to it and reports more than 62,000 related common vulnerabilities and exposures (CVEs), the largest number of any category. The average incidence rate is 3.08% and the maximum is 13.77%. The average weighted exploit score is 7.15 and the average impact score is 4.32.

The CVE count is driven largely by cross-site scripting (XSS), which appears in more than 30,000 CVEs. XSS has high frequency and lower impact. SQL injection appears in more than 14,000 CVEs and has lower frequency but higher impact. The mix lowers the category's average impact score.

Notable CWEs include CWE-89 SQL Injection, CWE-79 Cross-site Scripting, CWE-78 OS Command Injection, CWE-90 LDAP Injection, CWE-91 XML Injection, and CWE-94 Code Injection.

## Definition

An injection vulnerability is an application flaw that lets untrusted user input reach an interpreter and be executed as part of a command or query. The interpreter may be a database, a browser, an operating system shell, a directory service, an expression engine, or a template engine.

The concept is identical across interpreters. The application builds a command from a fixed template plus user data. If the data contains characters that are meaningful to the interpreter, those characters change the command's structure. The interpreter cannot distinguish the developer's intent from the attacker's input.

Injection is not one bug with many names. It is one root cause expressed in many languages. That is why OWASP groups these weaknesses.

> [!note]+ Prompt injection
>
> A related class appears in large language models, where untrusted text can override instructions. OWASP handles it in the LLM Top 10 as LLM01:2025 Prompt Injection. It is discussed separately, not as part of A05.

## Root Cause

The root cause is concatenation of untrusted data into a command or query without separation.

Consider a query built by joining a fixed string with a request parameter. If the parameter contains a quote and a logical operator, the database parses the added text as part of the query. The application intended the parameter as data. The interpreter sees it as structure.

The same happens in other contexts. A shell command built from user input treats semicolons and pipe characters as command separators. An HTML page that inserts user text without encoding lets the browser treat the text as script. An LDAP filter built from input lets an attacker change the filter logic. An expression language statement that evaluates user text lets an attacker call methods.

A second cause is false confidence in frameworks. Object relational mapping (ORM) tools reduce risk but do not eliminate it. A query written in Hibernate Query Language can still be vulnerable if user input is concatenated. Stored procedures can still be vulnerable if they build SQL dynamically inside the procedure.

A third cause is relying on validation alone. Positive input validation helps, but many applications must accept special characters. A text field may legitimately contain quotes, angle brackets, and semicolons. The correct defense depends on the destination context.

## Attack Surface

Every input that reaches an interpreter is part of the attack surface.

- URL query parameters and path segments.
- Form fields and JSON request bodies.
- HTTP headers, including cookies and referrer values.
- Uploaded file names and contents.
- Data read from a database and later rendered in a page.
- Data from external APIs and third-party integrations.
- Log messages that are later displayed in an administrative interface.
- Template names and expression strings selected by user input.
- Command-line arguments passed to operating system tools.

Detection is best achieved with a combination of source review and automated testing of all inputs, including headers, cookies, JSON, XML, and form data. Static analysis, dynamic analysis, and interactive analysis all contribute.

## Technical Mechanism

The diagram below shows the path from input to impact for two forms of injection.

```mermaid
flowchart TD
  U["Untrusted input"] --> APP["Application builds command"]
  APP --> Q["SQL query with concatenated data"]
  Q --> DB["Database executes altered logic"]
  DB --> LEAK["Unauthorized records or data loss"]
  APP --> H["HTML page with raw data"]
  H --> BROWSER["Browser executes injected script"]
  BROWSER --> STEAL["Session theft or defacement"]
  P["Parameterized query"] --> SAFE["Data kept separate from structure"]
  E["Context-aware encoding"] --> SAFEH["Script treated as text"]
```

The upper path shows a concatenated query reaching a database and a raw value reaching a browser. The lower path shows the two defenses. A parameterized query sends the structure and the data separately to the database. Context-aware encoding ensures the browser treats a value as text rather than code.

Parameterization works because the database driver sends the query template and the values in separate channels. The database parses the template once. Values are bound afterwards and cannot change the structure. Table names and column names cannot be parameterized, so user-supplied structure names remain dangerous.

## Vulnerable Local Example

The following Python example uses an in-memory dictionary to simulate a database. It shows both SQL-style concatenation and XSS rendering.

Purpose: demonstrate injection patterns in a local script. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
USERS = {"alice": "synthetic-secret-a", "bob": "synthetic-secret-b"}

def find_user(name):
    query = "SELECT secret FROM users WHERE name = '" + name + "'"
    print("Executing:", query)
    return USERS.get(name)

def render_comment(text):
    return "<div>" + text + "</div>"

print(find_user("alice' OR '1'='1"))
print(render_comment("<script>alert(1)</script>"))
```

`find_user` prints a query whose meaning changes when the input contains a quote. A real database would return every row. `render_comment` inserts text directly into HTML, so a browser would execute the script tag.

Expected output format: a printed query string, the value from the dictionary, and an HTML string containing a script tag. Error handling is not needed. Security considerations: use synthetic values only. Limitations: the example simulates a database and does not execute a real query. Testing method: run the script and confirm that the printed query contains the injected operator.

## Secure Local Example

The corrected version uses a simulated parameterized lookup and HTML escaping.

```python
from html import escape

USERS = {"alice": "synthetic-secret-a", "bob": "synthetic-secret-b"}

def find_user(name):
    template = "SELECT secret FROM users WHERE name = ?"
    params = (name,)
    print("Executing:", template, "with", params)
    return USERS.get(name)

def render_comment(text):
    return "<div>" + escape(text, quote=True) + "</div>"

print(find_user("alice' OR '1'='1"))
print(render_comment("<script>alert(1)</script>"))
```

The query template no longer contains user data. The value is passed separately as a parameter, so the database would treat it strictly as a value. The comment renderer escapes angle brackets, quotes, and ampersands. The browser then displays the text rather than executing it.

Expected output format: a query template with a question mark placeholder and a tuple of parameters, plus a div containing escaped entities. Limitations: HTML escaping is context-specific. A value placed inside a JavaScript block, a URL attribute, or a style attribute needs different encoding. Testing method: run the script and confirm that the script tag appears as escaped text.

## Detection

Detection combines review and testing.

In code review, search for string concatenation near query execution, shell execution, and HTML rendering. Search for dynamic evaluation functions. Look for ORM queries built from strings. Check whether output encoding matches the destination context.

Automated tools contribute at three levels. Static analysis reads code and finds dangerous patterns. Dynamic analysis sends crafted inputs to a running application. Interactive analysis observes data flow inside the application. [[32-ZAP|ZAP]] is a useful dynamic tool for local testing.

Fuzzing is especially effective for injection. A fuzzer sends many unusual values and watches for errors, delays, or changed behavior. A slow response may indicate a time-based blind SQL injection. A changed error message may indicate that the input reached a parser.

## Testing in a Local Lab

1. Send a single quote in each text input and inspect the response for an error.
2. Try a tautology such as `' OR '1'='1` in a local login form.
3. Use a time-based payload in a local test database and measure the response delay.
4. Submit a script tag in every field that is later displayed.
5. Submit the same script inside an attribute and inside a URL parameter.
6. Try a command separator in a field that invokes a local tool.
7. Send malformed XML with an external entity to a local parser.
8. Confirm that each attack either fails or is rendered harmlessly.

Test only a local application or one with explicit permission. [[33-Juice-Shop-and-WebGoat|Juice Shop and WebGoat]] provide safe exercises. [[37-SQL-Parameterization|SQL parameterization]] and [[36-Input-Validation-and-Output-Encoding|input validation and output encoding]] give implementation detail.

## Mitigation and Controls

The primary control is to keep data separate from commands and queries.

- Use a safe application programming interface (API) that avoids the interpreter, provides parameterized queries, or uses an ORM correctly.
- Remember that stored procedures can still be vulnerable if they concatenate internally.
- Use positive server-side input validation as an additional layer, not the only defense.
- Escape special characters only for the exact interpreter and context involved.
- Never allow user input to select table names, column names, or other structural elements.
- Use context-aware output encoding for HTML, attributes, JavaScript, URLs, and styles.
- Add a Content-Security-Policy as defense in depth against XSS.
- Add static, dynamic, and interactive testing to the pipeline.

Escaping is error-prone. It requires parsing complex strings and depends on the underlying system. Parameterization is preferred whenever the interpreter supports it.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-20 | Improper input validation | Positive validation at trust boundary |
| CWE-74 | Improper neutralization for downstream component | Context-aware handling |
| CWE-78 | OS command injection | Avoid shell calls and use argument arrays |
| CWE-79 | Cross-site scripting | Context-aware output encoding and CSP |
| CWE-89 | SQL injection | Parameterized queries |
| CWE-90 | LDAP injection | LDAP escaping and filters |
| CWE-94 | Code injection | Remove dynamic evaluation |
| CWE-917 | Expression language injection | Avoid evaluating user text |

These weaknesses map to ASVS V5 Input Validation and Encoding; see [[27-ASVS|ASVS]].

## SQL Injection Variants

SQL injection has several forms. Understanding them helps a tester choose the right probe.

In-band injection returns results directly. A tautology changes a WHERE clause so all rows match. A union query appends a second query whose columns match the original. Error-based injection causes the database to include data in an error message.

Blind injection returns no direct result. The attacker asks a question whose answer changes behavior. In a boolean-based attack, a true condition produces a normal page and a false condition produces a different page. In a time-based attack, a true condition causes a deliberate delay. A tester measures the delay to infer the answer, one bit at a time.

Out-of-band injection uses a different channel, such as a DNS lookup, to carry data out. It applies when the application cannot return results but can make network requests. Second-order injection stores a payload now and executes it later when another function reads the stored value. A tester who only checks immediate responses will miss this case.

Ordered by clause injection appears when user input selects a sort column. Because column names cannot be parameterized, the application must map user choices to a fixed list. The same applies to table names in report builders. A numeric parameter that controls a LIMIT clause should be validated as an integer.

## Cross-Site Scripting Variants

XSS also has several forms. Reflected XSS occurs when a request contains a payload that is immediately included in the response. Stored XSS occurs when the payload is saved and later displayed to other users. Stored XSS is usually more serious because it does not require the victim to click a crafted link. Document Object Model (DOM) XSS occurs entirely in client-side script when a page writes untrusted data into a dangerous sink.

Context determines the correct defense. Text inserted between HTML tags needs HTML entity encoding. Text inserted into an attribute needs attribute-aware encoding and quoting. Text placed inside a script block needs JavaScript encoding, and often needs to be avoided entirely. A URL parameter needs percent encoding. A style value needs CSS encoding. A single escaping function cannot cover all of these.

CSP provides a second layer. A policy that forbids inline script and restricts script sources can block many XSS payloads. A nonce or hash allows specific approved scripts. The policy must be tested, because an overly strict policy breaks the application and an overly loose policy provides little protection.

Session cookies should carry the HttpOnly attribute so script cannot read them. The SameSite attribute reduces cross-site request forgery. These measures reduce impact but do not remove the need for output encoding.

## Command and Template Injection

OS command injection occurs when user input becomes part of a shell command. The safest fix is to avoid the shell. Most runtimes can execute a program with an argument array, so separators in an argument have no special meaning. If a shell is unavoidable, the input must be strictly validated against an allow-list.

Argument injection is a related flaw. An attacker inserts a flag rather than a command separator. For example, a file name that begins with a dash may be interpreted as an option. Passing an explicit option terminator or using absolute paths helps.

Template injection occurs when user input becomes part of a template that is evaluated. Server-side template injection can lead to code execution in the template engine. Client-side template injection can lead to script execution in the browser. The fix is to pass user data as template variables rather than concatenating it into the template source.

Expression language injection appears when an application evaluates a user-supplied expression. Frameworks sometimes evaluate expressions from request parameters. If that feature is not essential, disable it. If it is essential, restrict evaluation to a small, safe grammar.

## Designing Safe APIs

Prevention is easier when the application programming interface (API) is designed for it. A data access layer that exposes only parameterized methods makes concatenation hard. A rendering layer that escapes by default makes raw HTML insertion an explicit, reviewable act. A command runner that accepts argument arrays makes shell injection impossible.

This is the paved road idea from [[02-Secure-Development-Lifecycle|the secure development lifecycle]]. The safe path should be the shortest path. If a developer must write three extra lines to be safe, some will choose the unsafe shortcut. Review should treat any bypass of the paved road as a finding.

A local test suite should include injection cases as regression tests. Once a flaw is fixed, the payload that found it should become a permanent test. This prevents reintroduction during refactoring. [[36-Input-Validation-and-Output-Encoding|Input validation and output encoding]] and [[37-SQL-Parameterization|SQL parameterization]] show concrete implementations.

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, injection is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of injection commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[36-Input-Validation-and-Output-Encoding|Validation and encoding]], [[37-SQL-Parameterization|SQL parameterization]].

## Common Mistakes

- Believing an ORM makes injection impossible.
- Escaping once at input instead of encoding for each output context.
- Allowing user input to choose a column or table name.
- Using a block-list of dangerous characters. Attackers find equivalent encodings.
- Treating a single quote in input as proof of a vulnerability without inspecting behavior.
- Relying only on a scanner, which may miss second-order injection stored in the database.
- Sanitizing by removing the word script, which fails for event handlers and encoded forms.

## Relationship to Other Notes

A05 connects to [[10-A06-2025-Insecure-Design|A06]] when the design allows untrusted data into an interpreter by default. It connects to [[06-A02-2025-Security-Misconfiguration|A02]] through XML parser settings and to [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]] through error messages that reveal parser details. API-specific cases appear in [[26-API10-Unsafe-Consumption-of-APIs|API10]] when third-party data reaches an interpreter.

A final practical note: injection tests belong in the regression suite. When a payload is found during testing, keep it as a named test case. Run it after every change to the affected code path. Payloads that once worked will often work again after a refactor, and a permanent test is the cheapest way to notice.

## Summary

Injection remains heavily tested because the root cause is simple and the variants are many. The durable defense is separation of data from commands through parameterized queries and context-aware output encoding. Validation and escaping are supporting layers, not replacements.

## References

- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide: Input Validation Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Proactive Controls: Secure Database Access](https://top10proactive.owasp.org/archive/2024/the-top-10/c3-secure-database/) — OWASP Foundation. Accessed 2026-11-27.
- [CWE-89 SQL Injection](https://cwe.mitre.org/data/definitions/89.html) — MITRE. Accessed 2026-11-27.
- [CWE-79 Cross-site Scripting](https://cwe.mitre.org/data/definitions/79.html) — MITRE. Accessed 2026-11-27.
