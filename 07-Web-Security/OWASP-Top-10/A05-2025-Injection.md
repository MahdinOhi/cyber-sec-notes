---
title: A05 2025 Injection
aliases:
  - A05 Injection
  - Injection
tags:
  - web-security
  - owasp
  - injection
  - xss
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A05:2025 Injection

Injection fell from third place in 2021 to fifth in 2025. It remains one of the most tested categories, with 38 Common Weakness Enumerations (CWEs) and the greatest number of associated CVEs. OWASP notes that the category spans high-frequency, low-impact issues such as cross-site scripting (XSS) and low-frequency, high-impact issues such as SQL injection. This note explains the shared root cause and the defenses that apply across the family.

> [!info]+ Key idea
>
> Injection happens when untrusted data is placed into an interpreter as code or a command. The interpreter cannot tell data from instructions, so attacker input changes the meaning of the operation. The fix is to keep data and code separate with parameterized queries, safe APIs, and context-aware encoding.

## Fundamentals

### The root cause

An interpreter is a program that executes instructions in a language, such as a database engine, a shell, or a browser's JavaScript engine. Injection occurs when an application builds an instruction string from untrusted input. The interpreter then parses the combined string. Because data and instructions share one channel, attacker-controlled data can become instructions.

A classic example is a SQL query built by string concatenation. If a login form places a username directly into a query, the input can close the string literal and add new conditions. The database executes the changed query. The same pattern appears in shell commands, LDAP filters, XML parsers, templates, and HTML pages.

> [!note]+ Two outcomes, one cause
>
> XSS is part of Injection in the 2021 and 2025 editions. In XSS, the interpreter is the browser and the language is HTML or JavaScript. In SQL injection, the interpreter is the database and the language is SQL. The root cause is the same: untrusted data enters a code context.

### The injection family

- SQL injection (CWE-89) and its variants: blind, boolean-based, time-based, union-based, and error-based.
- NoSQL injection, where attacker input changes a query document.
- OS command injection (CWE-78), where input becomes part of a shell command.
- LDAP injection, where input changes a directory filter.
- XPath injection, where input changes an XML query.
- XML injection and XML external entity (XXE) abuse.
- Server-side template injection, where input becomes template code.
- Header and CRLF injection, where input adds headers or splits a response.
- Log injection, where input forges log lines.
- XSS (CWE-79), where input becomes script or markup in a page.

Each variant has its own deep note in the Common Vulnerabilities folder. This note gives the common model and points to those notes.

### Why this category stays high

Injection is easy to introduce and easy to detect with the right tooling. It appears in many languages and frameworks. The impact ranges from nuisance to full system compromise. SQL injection can dump a database. Command injection can give a shell. XSS can steal sessions. That range explains why OWASP reports both high frequency and high CVE counts.

## Technical internals

### Trust boundaries and contexts

An injection flaw crosses a trust boundary. Data enters from an untrusted source such as an HTTP parameter, a header, a cookie, or a file. It crosses into a sensitive context such as a SQL statement, a shell command, or an HTML document. The security rule is simple: transform the data for that context, or avoid placing it there at all.

The diagram below shows common contexts and the matching defense.

```mermaid
flowchart TD
  Input["Untrusted input"] --> SQL{"Destination"}
  SQL -->|SQL query| Param["Parameterized query"]
  SQL -->|Shell command| Args["Argument array, no shell"]
  SQL -->|HTML body| Encode["Context-aware output encoding"]
  SQL -->|HTML attribute| Attr["Attribute encoding"]
  SQL -->|URL| UrlEnc["URL encoding"]
  SQL -->|Template| Data["Pass as data, not template text"]
  Param --> DB["Database"]
  Args --> OS["Operating system"]
  Encode --> Browser["Browser"]
  Attr --> Browser
  UrlEnc --> Browser
  Data --> Render["Renderer"]
```

Read the diagram as a map from destination to defense. Each context has its own encoding or safe API. A single escape function does not work everywhere because each parser has different rules. This is why context-aware encoding matters.

### Parameterized queries

A parameterized query sends the SQL statement and the data separately. The database parses the statement first, then binds the data as values. Attacker input can never change the statement structure. Most database drivers support placeholders such as `%s` in Python DB-API, `$1` in PostgreSQL drivers, or `?` in many libraries.

Parameterization must cover every value, including values in `WHERE`, `INSERT`, `UPDATE`, and `ORDER BY` clauses. Identifiers such as table names cannot be parameterized in many drivers. For identifiers, use an allowlist of known names rather than raw input.

### Safe command execution

To run an operating system command safely, avoid a shell and pass an argument array directly to the process. A shell interprets metacharacters such as semicolons and pipes. An argument array does not. If a shell is unavoidable, escape each argument with a vetted library function and constrain inputs with an allowlist.

### Output encoding and XSS

Output encoding converts characters into safe representations for the destination context. In an HTML text node, `<` becomes `&lt;`. In an HTML attribute, quotes need encoding. In a JavaScript string, different rules apply. Use a maintained encoding library and apply it at the output boundary, not at input time. Input validation is useful but does not replace output encoding because the same data may be used in several contexts.

Content Security Policy adds a second layer. It can block inline scripts and restrict script sources. It is a defense in depth, not a replacement for encoding. See [[A02-2025-Security-Misconfiguration]] for CSP as configuration.

## Security analysis

### Threat model

The attacker controls some input that reaches an interpreter. Sources include query parameters, form fields, headers, cookies, uploaded file names, and data loaded from other systems. Prerequisites are low. Many injection flaws are reachable without authentication.

The attack surface is every place where the application builds a query, a command, a template, a header, or a page from input.

### Impact

- Reading or modifying arbitrary database rows.
- Bypassing authentication and authorization.
- Executing operating system commands.
- Stealing session cookies or tokens through XSS.
- Defacing pages or redirecting users.
- Corrupting logs and hiding evidence.

### Detection

1. Review code for string concatenation into interpreters.
2. Search for shell invocation functions and check how arguments are built.
3. Use a local static analysis tool for your language.
4. Test inputs with special characters in a lab and observe how the application responds.
5. Check that output encoding uses the correct context.
6. Confirm that a CSP is present and report-only mode is used before enforcement.

> [!warning]+ Safety boundary
>
> Practice injection only on local intentionally vulnerable applications or authorized labs. Never send injection payloads to public sites.

### Prevention principles

1. Use parameterized queries for all data values.
2. Prefer safe APIs that separate code from data.
3. Avoid shells; pass argument arrays to processes.
4. Encode output for the exact context where it lands.
5. Validate input with allowlists where the set of valid values is known.
6. Use a CSP as a second layer against XSS.
7. Configure parsers safely, such as disabling external entities in XML.
8. Keep database accounts least-privileged so a flaw has limited reach.

## Practical implementation

### Vulnerable and secure SQL query

```python
# Vulnerable illustrative SQL query for a local lab only.
def find_user_vulnerable(username):
    sql = "SELECT id FROM users WHERE name = '" + username + "'"
    cursor.execute(sql)  # Input becomes part of the statement.
    return cursor.fetchone()
```

```python
# Secure alternative using a parameterized query.
def find_user_secure(username):
    sql = "SELECT id FROM users WHERE name = %s"
    cursor.execute(sql, (username,))  # Data is bound after parsing.
    return cursor.fetchone()
```

Explain the code. The vulnerable version concatenates the username into the statement. An input such as `' OR '1'='1` changes the condition. The secure version uses a placeholder and passes the value as a tuple. The driver sends statement and data separately. Dependencies are Python 3.11 and a database driver that supports placeholders. Expected output for a normal username is the same row in both versions. The security implication is that structure and data stay separate. A common error is interpolating a value into the placeholder syntax itself. Verify in the lab that an injection string returns no rows in the secure version.

### Vulnerable and secure shell command

```python
# Vulnerable illustrative command execution for a local lab only.
import os

def ping_vulnerable(host):
    os.system("ping -c 1 " + host)  # Shell interprets metacharacters.
```

```python
# Secure alternative without a shell.
import subprocess

def ping_secure(host):
    if not host.replace(".", "").isdigit() and "." not in host:
        raise ValueError("invalid host")
    return subprocess.run(
        ["ping", "-c", "1", host],
        check=False,
        capture_output=True,
        text=True,
    )
```

Explain the code. The vulnerable version passes a built string to `os.system`, which invokes a shell. Metacharacters can add commands. The secure version passes an argument list to `subprocess.run`, so no shell parses the arguments. A simple input check adds an allowlist style guard; in real code use a proper hostname validator. Dependencies are Python 3.11 and a local `ping` binary. Expected output is the command result captured in the return object. Security implication: removing the shell removes the command-injection class. A common error is setting `shell=True`. Verify by passing a string containing a semicolon and confirming no extra command runs.

### Vulnerable and secure HTML rendering

```javascript
// Vulnerable illustrative rendering for a local lab only.
function renderVulnerable(name) {
  document.getElementById("out").innerHTML = "Hello " + name;
}
```

```javascript
// Secure alternative using textContent.
function renderSecure(name) {
  document.getElementById("out").textContent = "Hello " + name;
}
```

Explain the code. The vulnerable version assigns to `innerHTML`, so markup in `name` becomes live Document Object Model (DOM) nodes and script can execute. The secure version uses `textContent`, which treats the value as text. Dependencies are a browser and a local page. Expected output is the literal text in both cases for a normal name, but the vulnerable version executes markup for a crafted name. Security implication: choose a safe sink whenever possible. A common error is using `innerHTML` with a sanitizer that has a bypass. Verify by entering `<img src=x onerror=alert(1)>` in your own lab page and confirming the secure version shows it as text. Do not run this against any system you do not own.

## Advanced topics

### Lingering issues and blind variants

Some injections do not return data directly. Blind SQL injection extracts information through true or false responses or through timing. The defense is unchanged: parameterized queries. Detection may require careful lab testing with controlled delays.

### Parser differentials

Two systems may parse the same input differently. A web application firewall may see one interpretation while the database sees another. This is a parser differential. It is a reason to fix the root cause in the application rather than relying on a filter at the edge.

### Automation and secure coding standards

Static application security testing tools can find many concatenation patterns. Dynamic scanners can find reflected injection. Software composition analysis does not help much here because the flaw is in first-party code. Combine tools with code review. Use the ASVS verification requirements to define what "fixed" means, and use the [[OWASP-WSTG]] for test cases.

### Relationship to other categories

Injection overlaps with A01 when an identifier reaches a query without authorization, with A03 when a vulnerable parser library is the cause, and with A10 when an error in an interpreter exposes a stack trace. Map to A05 when the root cause is untrusted data entering a code context.

## Summary

A05:2025 Injection covers any case where untrusted data becomes interpreter instructions. SQL injection and XSS are both in this category. The durable defenses are parameterized queries, safe process APIs, context-aware output encoding, safe parser configuration, and a Content Security Policy as a second layer. Fix the boundary where data enters the interpreter, not only the symptom.


## Review questions with worked answers

Question one. Why are XSS and SQL injection in the same category? Both place untrusted data into an interpreter. The interpreter is the browser in one case and the database in the other. The root cause is shared.

Question two. Which edition merged XSS into Injection? The 2021 edition. The 2025 edition keeps that structure.

Question three. Why does output encoding depend on context? HTML text, HTML attributes, JavaScript strings, and URLs have different parsing rules. A single escape function cannot be correct in every context.

Question four. What is a parser differential? Two systems interpret the same input differently. A filter may see a harmless value while the database sees a query change. Fix the root cause in the application.

Question five. Can input validation replace output encoding? No. The same data may be used in several contexts, and validation cannot know the destination. Encode at the output boundary.

Question six. Is a Content Security Policy a replacement for encoding? No. It is a second layer that limits what injected script can do.

## Extended scenario: a search endpoint

A search endpoint concatenates a query term into a SQL statement. A tester supplies a quote and a boolean expression. The returned row set changes. This is SQL injection, CWE-89, and maps to A05:2025. The fix uses a parameterized query for every data value. Identifiers such as column names cannot be parameterized in many drivers, so use an allowlist.

A second tester supplies HTML markup to the results page. It renders as live elements and executes a handler. That is cross-site scripting, also in A05. The fix uses a safe sink such as textContent or context-aware encoding. Apply a Content Security Policy as a second layer.

```python
# Illustrative safe search implementation for a local lab.
SORT_COLUMNS = {"name", "created"}

def search(term, sort):
    if sort not in SORT_COLUMNS:
        raise ValueError("invalid sort column")
    sql = "SELECT id, name FROM items WHERE name LIKE %s ORDER BY " + sort
    cursor.execute(sql, ("%" + term + "%",))
    return cursor.fetchall()
```

Explain the code. The data value is bound as a parameter. The identifier is chosen from an allowlist before concatenation. Dependencies are Python 3.11 and a database driver. Expected output is a row list. Security implication: structure and data stay separate. A common error is interpolating the sort value directly. Verify with a crafted term in the lab.

## Extended scenario: command execution in a utility

A utility builds a shell command from a filename. A user supplies a name containing a semicolon and another command. The shell executes both. The fix avoids the shell and passes an argument array to the process API. Validate the filename against an allowlist of characters where possible.

If a shell is unavoidable, use a vetted quoting function and constrain input. Never rely on a simple blacklist of metacharacters. Different shells interpret different characters.

## Extended scenario: template injection

A server renders a template string that includes user input. The template engine evaluates expressions, so the input can call methods. Treat template source as code. Load templates from trusted files and pass user data as variables. Never build a template from a request body. The finding maps to A05 because the template interpreter receives attacker instructions.

## Extended scenario: detection strategy

Use static analysis to find string concatenation into interpreters. Use dynamic testing to confirm behavior in a local lab. Use code review for context-sensitive issues such as output encoding. Combine all three. Automated scanners find many injection instances but can miss encoded variants and logic-dependent paths. Record what was not tested.

## Extended scenario: overlapping categories

An identifier reaches a query without an ownership check. The query is parameterized, so there is no injection. The finding is A01 Broken Access Control, not A05. A verbose database error reveals table names. The root cause is error handling, so consider A02 or A10. Map to the cause, not the symptom.

## Final notes

Injection persists because it is easy to introduce. Use parameterized queries, safe process APIs, context-aware encoding, safe parser configuration, and a Content Security Policy. Keep the fix at the boundary where data enters the interpreter.


## Closing review points

Injection is a family of flaws with one cause: untrusted data placed into an interpreter. Identify the interpreter in each finding. A database call needs parameterization. A shell call needs an argument array. A page response needs a safe sink or context-aware encoding. A template needs trusted source and data variables. A parser needs a safe configuration.

Record the destination context and the chosen control in the report. A generic recommendation to sanitize input is not actionable. Keep the fix at the boundary where data enters the interpreter and add a regression test with a harmless marker value. XSS belongs here, so do not use an older category label that treated it separately.


## Final verification note

Every injection finding names an interpreter and the boundary where data entered it. A database needs parameterization. A shell needs an argument array. A page needs a safe sink or context-aware encoding. A template needs trusted source and data variables. XSS is part of this category in 2025, so do not use an older label that separated it.

Keep a regression test with a harmless marker for each fix. Label any sample output as illustrative. Cite the OWASP 2025 category page and the cheat sheet that matches the fix. The access date for each source belongs in the references section.

## References

- [OWASP Top 10:2025 A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN: innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) — Mozilla. Accessed 2026-11-26.
- [Python subprocess documentation](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation. Accessed 2026-11-26.
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html) — MITRE. Accessed 2026-11-26.
