---
title: Input Validation and Output Encoding
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - input-validation
  - output-encoding
  - xss
  - secure-code
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
  - https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
---

# Input Validation and Output Encoding

> [!info]+ Key idea
>
> Input validation decides whether data is acceptable. Output encoding decides how acceptable data is displayed safely. They solve different problems and both are needed.

## Introduction

Applications receive data from browsers, APIs, files, and other services. That data is untrusted. Two controls keep it from becoming a security problem.

Input validation asks a question at the boundary: does this data match what the application expects? A date field should contain a date. A numeric identifier should be a number. A country code should come from an allowed set.

Output encoding asks a different question at the point of use: how must this data be represented so that the destination interprets it as data and not as instructions? A name placed in an HTML body needs HTML escaping. The same name placed inside a JavaScript string needs JavaScript escaping. A URL parameter needs percent encoding.

> [!important]+ Validation is not encoding and encoding is not validation
>
> Validation reduces bad input. Encoding prevents good or bad input from changing the meaning of output. Blocking a `<` character at input does not remove the need to encode output, because data can come from a database or a third party.

## Threats Addressed

### Cross-Site Scripting

Cross-site scripting (XSS) happens when attacker-controlled data is rendered as executable code in a browser. Three forms are commonly distinguished.

- Reflected XSS: the malicious value is in the request and appears in the response immediately.
- Stored XSS: the malicious value is saved and later displayed to other users.
- DOM-based XSS: client-side JavaScript writes untrusted data into a dangerous part of the page without a server round trip.

The impact includes session theft, forced actions, and defacement. With `HttpOnly` cookies, direct cookie theft is limited, but an attacker can still act as the user through the browser.

### Injection Through Input

SQL injection, command injection, and template injection arise when untrusted data changes the structure of a query, an operating system command, or a template. Output encoding is not the fix for these. Use parameterized queries, allowlisted commands, and safe template APIs. See [[37-SQL-Parameterization]].

### Canonicalization Problems

Canonicalization means converting data to a single standard form before making a decision. If you validate before canonicalizing, an attacker can use an alternate encoding to bypass the check. For example, a path containing encoded characters may be accepted by validation and then decoded by the file system into a traversal path.

The rule is simple: decode and normalize once, then validate, then use the normalized value consistently. Do not decode again after validation.

## How Validation Works

A strong validation strategy has five properties.

1. Use an allowlist. Define what is permitted and reject everything else. A denylist of bad characters always misses something.
2. Validate at the boundary. Check data as soon as it enters the application.
3. Validate types, lengths, ranges, and formats. A string that looks like a number still needs a numeric conversion and range check.
4. Reject invalid data with a generic error. Do not silently repair it. Repair changes meaning and can hide attacks.
5. Validate again at trust boundaries inside the system. A message queue, a background job, or a third-party callback is a new boundary.

```mermaid
flowchart TD
  A["Untrusted input"] --> B["Decode and normalize once"]
  B --> C["Validate against allowlist"]
  C --> D{"Valid?"}
  D -->|no| E["Reject with generic error"]
  D -->|yes| F["Use normalized value"]
  F --> G["Encode for destination context"]
  G --> H["Render or transmit"]
```

The diagram shows the order. Normalization comes before validation. Encoding comes at the end, at the destination. Putting encoding at the input boundary is a common mistake because the destination context is not yet known.

## Validation Example

The following Python code validates a synthetic profile form. It uses only the standard library.

Purpose: validate a local form submission against strict rules.
Prerequisites: Python 3.9 or later. Dependencies: standard library only. Installation: none.

```python
import re
from dataclasses import dataclass

USERNAME = re.compile(r"^[a-z0-9_]{3,32}$")
DISPLAY_NAME = re.compile(r"^[\w \-]{1,80}$", re.UNICODE)

@dataclass(frozen=True)
class Profile:
    username: str
    display_name: str
    age: int

def validate_profile(raw: dict) -> Profile:
    username = raw.get("username", "")
    display = raw.get("display_name", "")
    age_text = raw.get("age", "")

    if not USERNAME.fullmatch(username):
        raise ValueError("invalid username")
    if not DISPLAY_NAME.fullmatch(display):
        raise ValueError("invalid display name")
    if not age_text.isdigit() or not (1 <= int(age_text) <= 120):
        raise ValueError("invalid age")
    return Profile(username=username, display_name=display, age=int(age_text))
```

Explanation: `fullmatch` requires the entire string to match, unlike `search`. The username pattern is an allowlist of lowercase letters, digits, and underscore with a length range. The display name allows letters, digits, underscore, space, and hyphen. The age must be digits within a range.

Expected output format: a `Profile` instance on success. On failure, `ValueError` with a generic message. Error handling: the caller should catch `ValueError` and return a generic 400 response. Limitations: the Unicode word class is broad; a real application should define the exact character set it supports. Code status: NOT_TESTED.

Testing method: call the function with valid values and with values containing `<script>`, a newline, and a very long string. Confirm that only the valid input returns a profile.

## Output Encoding Contexts

A single escaping function cannot serve every context. The following table shows why.

| Context | Danger | Correct approach |
|---|---|---|
| HTML body | Markup injection | HTML entity encoding |
| HTML attribute | Breaking out of a quoted attribute | HTML attribute encoding and always quote attributes |
| JavaScript string | Breaking out of a string literal | JavaScript encoding, not just HTML encoding |
| CSS value | Changing style or loading a URL | CSS encoding and avoid user-controlled CSS |
| URL query | Parameter injection | Percent encoding |
| HTTP header | Header injection | Reject newlines and encode safely |
| JSON | Structure change | Use a JSON library, never string concatenation |

The reason is that each context has different syntax characters. HTML encoding turns `<` into `&lt;`. That is correct in an HTML body but does not protect a JavaScript string, where a backslash or a line separator can change the meaning.

### Python Encoding Examples

```python
from html import escape
from urllib.parse import quote
import json

value = "<script>alert(1)</script>"

html_body = escape(value, quote=True)
url_part = quote(value, safe="")
json_text = json.dumps({"note": value})

print(html_body)
print(url_part)
print(json_text)
```

Explanation: `html.escape` handles the HTML body and attribute contexts when attributes are quoted. `urllib.parse.quote` with `safe=""` percent-encodes characters for a URL component. `json.dumps` produces valid JSON structure rather than a string built by concatenation.

Expected output format: three strings where the original characters are represented safely. This note does not print the exact strings because the example was not executed. Error handling: these functions rarely fail on strings; invalid Unicode can still cause errors in a wider pipeline. Limitations: `html.escape` does not handle JavaScript or CSS contexts. Code status: NOT_TESTED.

## Vulnerable and Corrected Web Example

Purpose: show reflected cross-site scripting and its correction.
Prerequisites: Python 3.9 or later and a local working directory. Dependencies: Flask. Installation: `pip install flask` in a virtual environment.

```python
from flask import Flask, request

app = Flask(__name__)

@app.get("/search")
def search_vulnerable():
    term = request.args.get("term", "")
    return "<html><body><p>Results for: " + term + "</p></body></html>"
```

Vulnerable version explanation: the request value is concatenated into HTML. A value containing markup is interpreted as markup by the browser. This is reflected XSS. Code status: NOT_TESTED.

```python
from flask import Flask, request, render_template

app = Flask(__name__)

@app.get("/search")
def search_corrected():
    term = request.args.get("term", "")
    if len(term) > 100:
        return "invalid input", 400
    return render_template("search.html", term=term)
```

Corrected version explanation: a template file uses `{{ term }}`, and Jinja2 autoescaping converts special characters for the HTML context. The length check is validation; the template is encoding. Keep autoescaping enabled. Do not wrap values with a `safe` filter unless you control the content completely.

```html
<!doctype html>
<html>
<head><title>Search</title></head>
<body>
  <p>Results for: {{ term }}</p>
</body>
</html>
```

Expected output format: an HTML page where `<` appears as text. Error handling: an overlong term returns a 400 response. Limitations: this covers an HTML body context only. Code status: NOT_TESTED. See [[05-A01-2025-Broken-Access-Control]] for access control and [[09-A05-2025-Injection]] for the broader injection class.

> [!warning]+ Never disable autoescaping globally
>
> A template engine's autoescaping is a strong default. Turning it off to fix a rendering problem usually creates cross-site scripting. Fix the template design instead.

## DOM-Based XSS

DOM-based XSS happens entirely in the browser. The server may never see the malicious value. The following vulnerable JavaScript writes a URL fragment into the page.

```javascript
const fragment = window.location.hash.substring(1);
document.getElementById("greeting").innerHTML = "Hello " + fragment;
```

Explanation: `innerHTML` parses its input as HTML. A fragment containing markup executes in the page. The corrected version uses `textContent`, which treats the value as text.

```javascript
const fragment = window.location.hash.substring(1);
document.getElementById("greeting").textContent = "Hello " + fragment;
```

Explanation: `textContent` does not parse markup. This is the right choice when the destination is a text node. If you genuinely need to insert HTML, sanitize it with a maintained library that implements an allowlist of elements and attributes. Do not write your own sanitizer with regular expressions. Code status: NOT_TESTED.

## Framework Notes

- Django templates autoescape by default. Use `{{ value }}` and avoid `|safe` on user content.
- Jinja2 autoescaping depends on configuration in some setups. Enable it for HTML templates.
- React escapes values placed in JSX by default. `dangerouslySetInnerHTML` removes that protection and needs a sanitizer.
- Angular treats interpolated values as text by default. Bypassing security with `bypassSecurityTrustHtml` requires a strong justification.
- PHP applications should use context-specific escaping functions such as `htmlspecialchars` with the correct flags.

## Verification Script

The following script checks that a local application encodes a synthetic test string in its response. It uses `requests`.

Purpose: verify basic output encoding on a local endpoint.
Prerequisites: Python 3.9 or later and a local application. Dependencies: `requests`. Installation: `pip install requests`.
Security considerations: send only synthetic values to a local lab target.

```python
import requests

BASE = "http://127.0.0.1:5000"
PAYLOAD = "<lab-marker>"

response = requests.get(f"{BASE}/search", params={"term": PAYLOAD}, timeout=5)
body = response.text
print(f"status: {response.status_code}")
print(f"raw marker present: {PAYLOAD in body}")
print(f"encoded marker present: {'&lt;lab-marker&gt;' in body}")
```

Explanation: the script sends a harmless marker rather than an actual script. If output encoding works, the raw marker is absent and the encoded form is present. A real script tag is unnecessary for this check.

Expected output format: three lines with a status code and two boolean results. This note does not print results because it was not executed. Error handling: connection errors raise exceptions. Limitations: the check covers one HTML body context. Code status: NOT_TESTED.

Testing method: run the script against the vulnerable version and the corrected version. The vulnerable version should show the raw marker; the corrected version should show the encoded marker.

## Common Mistakes

1. Stripping tags at input instead of encoding at output. Data can come from other sources.
2. Using HTML encoding for a JavaScript context.
3. Leaving attributes unquoted, which makes attribute encoding ineffective.
4. Double-encoding values, which displays escaped text to users and can create new bypasses.
5. Trusting a value because it came from your own database. Databases can contain data inserted during a previous breach.
6. Using a denylist of characters instead of an allowlist of types.
7. Calling a sanitizer after encoding, or encoding after sanitizing, without a clear model.

## Mapping to Standards

| Topic | ASVS area | WSTG area | Risk |
|---|---|---|---|
| Allowlist validation | Encoding and sanitization | Input validation tests | [[09-A05-2025-Injection]] |
| Contextual encoding | Encoding and sanitization | Cross-site scripting tests | Injection |
| DOM safety | Client-side requirements | Client-side tests | [[10-A06-2025-Insecure-Design]] |
| Canonicalization | Input validation | Input validation tests | Path traversal |

## Encoding in Depth: Attribute, JavaScript, CSS, and URL

The HTML body context is the simplest case. Other contexts need different handling and different mistakes.

### HTML Attribute Context

An attribute value is quoted. Data placed inside it must be encoded so that it cannot close the quote. Always quote attributes with single or double quotes. An unquoted attribute can be terminated by a space or several other characters, which makes encoding much harder.

```html
<p title="{{ display_name }}">Profile</p>
```

With autoescaping enabled, the template engine encodes characters that would close the attribute. Do not build attributes by string concatenation.

### JavaScript Context

When data is embedded in a script block, it must be encoded for the JavaScript parser and then for the HTML parser if it appears inside a `<script>` element. An even safer design is to avoid embedding data in scripts entirely. Put the value in a `data-` attribute and read it with JavaScript, or fetch it from an API.

If embedding is unavoidable, serialize with a JSON library and escape the characters that can end the script element. Never place untrusted data directly into a JavaScript string with concatenation.

### CSS Context

User-controlled CSS values can change styling or load external resources. Prefer mapping user choices to a fixed set of CSS classes. If a value such as a colour must be accepted, validate it against a strict pattern such as a six-digit hexadecimal colour and discard anything else.

### URL Context

When data becomes part of a URL, encode it with percent encoding for the specific component. A path segment and a query parameter have different rules. Use your language's URL library rather than manual replacement. Reject values that contain control characters or newlines.

## Validation at Internal Trust Boundaries

Validation is not only for the HTTP request. Data crosses boundaries throughout an application.

- A message placed on a queue may be consumed by a different service with different assumptions.
- A file read from storage may have been written by an older version of the application.
- A webhook from a partner may be well formed but semantically unexpected.
- A value cached from a database may predate a security fix.

Apply the same allowlist rules at each boundary, using the schema that the receiving component expects. This is sometimes called positive validation at every trust boundary. It is more work than validating once, but it prevents a flaw in one component from spreading.

A schema library is useful here. It lets you declare types and constraints once and validate structured data automatically. Whatever tool you choose, keep the schema close to the code that consumes the data.

## File Upload Validation

File uploads are a common source of both validation and encoding mistakes. A safe upload path has several controls.

1. Validate the file type from content, not only from the file name or the declared content type.
2. Enforce a size limit before reading the whole file.
3. Store the file outside the web root with a generated name.
4. Serve the file with a safe content type and `X-Content-Type-Options: nosniff`.
5. Do not allow the user to choose the storage path.
6. Scan or transform the file if your application accepts formats that can contain active content.

```python
from pathlib import Path

ALLOWED_SUFFIXES = {".png", ".jpg", ".jpeg"}
MAX_BYTES = 5 * 1024 * 1024

def safe_upload(data: bytes, suffix: str) -> Path:
    if suffix.lower() not in ALLOWED_SUFFIXES:
        raise ValueError("unsupported file type")
    if len(data) > MAX_BYTES:
        raise ValueError("file too large")
    name = "upload-" + str(abs(hash(data))) + suffix.lower()
    target = Path("/lab-storage") / name
    target.write_bytes(data)
    return target
```

Explanation: the function checks an allowlist of extensions and a size limit, then writes with a generated name. Prerequisites: a writable local directory. Limitations: extension checking alone is not enough in production; verify the file signature with a library. The hash-based name is for a lab demonstration, not a collision-safe production identifier. Code status: NOT_TESTED. See [[29-Cheat-Sheet-Series]] for the File Upload cheat sheet and [[28-WSTG]] for upload tests.

## Full Worked Example: A Comment Form

A comment form combines storage and display, so it demonstrates stored cross-site scripting. The vulnerable version stores raw text and displays it raw.

```python
@app.post("/comment")
def comment_vulnerable():
    text = request.form.get("text", "")
    COMMENTS.append(text)
    return "<ul>" + "".join("<li>" + item + "</li>" for item in COMMENTS) + "</ul>"
```

Explanation: the stored value is concatenated into HTML when the page is rendered. A malicious comment executes for every later visitor. This is stored XSS.

```python
@app.post("/comment")
def comment_corrected():
    text = request.form.get("text", "")
    if not text or len(text) > 500:
        return "invalid comment", 400
    COMMENTS.append(text)
    return render_template("comments.html", comments=COMMENTS)
```

```html
<ul>
{% for item in comments %}
  <li>{{ item }}</li>
{% endfor %}
</ul>
```

Explanation: the corrected version validates length at input and relies on template autoescaping at output. Stored data stays raw in storage and is encoded for the browser at display time. This separation is deliberate: storage should preserve data, and rendering should make it safe. Expected output format: an HTML list where special characters appear as text. Code status: NOT_TESTED.

## Sanitization, Encoding, and Validation

These three terms are often mixed. Keeping them separate improves design.

Validation answers whether data is acceptable. It ends in accept or reject. It does not transform the data for display.

Encoding changes the representation of data for a specific destination. It does not change the meaning of the data. The original value can be recovered by decoding.

Sanitization changes the data itself, usually by removing or rewriting parts that are dangerous. HTML sanitization, for example, removes script elements and event handlers while keeping safe markup. Sanitization is needed only when you intentionally allow some markup, such as in a rich text editor. It must be done with a maintained library and an allowlist of elements and attributes.

> [!important]+ Sanitization is easy to get wrong
>
> A regular expression cannot reliably sanitize HTML. HTML parsing has many edge cases, including malformed markup and entity decoding. Use a parser-based sanitizer from a trusted library, and keep its rules narrow.

## Investigation Workflow

When you suspect an encoding problem, follow a short workflow.

1. Identify where the value enters the application.
2. Identify where it leaves the application and which context it enters.
3. Determine which transformations happen in between, including decoding in proxies and frameworks.
4. Submit a harmless marker such as `<lab-marker>` and inspect the raw response body.
5. Check whether the marker appears raw, encoded, stripped, or transformed.
6. Repeat for every context the value reaches.
7. Record the finding with the exact parameter and the exact output location.

This workflow works for both manual testing and scripted checks. It avoids using a real exploit payload during routine verification, which reduces the chance of unintended side effects.

## Handling Data from Multiple Sources

A value displayed on a page may come from a form, a database, a message queue, a file, or a partner API. Each source has a different trust level, but none is automatically safe. The correct question is always the same: which context will this value enter when it is rendered?

When a value comes from an internal service, resist the assumption that it was validated there. That service may have changed, or it may have received the value from a third party. Apply encoding at the point of output regardless of origin. Validation may be repeated at each boundary.

> [!tip]+ Keep raw data raw
>
> Store the original value in the database. Encode it only when rendering. If you store encoded text, you cannot reuse it in a different context, and you may accidentally double-encode it later.

## Documenting Contexts

A development team should maintain a short table of output contexts used by its application. For each context, name the function or template pattern that is safe. This prevents a developer from guessing which escape to use.

Include HTML body, HTML attribute, JavaScript, CSS, URL, JSON, and HTTP header contexts in the table. Add the framework helper that handles each one. When a new framework is adopted, update the table before writing new views.

> [!tip]+ Prefer templates to manual escaping
>
> A template engine that autoescapes by default handles most HTML contexts correctly. Manual escaping is easy to forget in one branch of a conditional. Use the framework feature unless you have a documented reason not to.

## Summary

Validation and encoding are complementary. Validate against an allowlist at the boundary, normalize before validating, and encode at the destination context. Template engines and framework helpers do most of the work when you leave their protections enabled.

## References

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [Python html documentation](https://docs.python.org/3/library/html.html) — Python Software Foundation. Accessed 2026-11-27.
