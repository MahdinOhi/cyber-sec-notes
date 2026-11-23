---
title: Cross-Site Scripting Fundamentals
aliases:
  - XSS
  - Cross-Site Scripting Root Cause and Fix
tags:
  - application-security
  - xss
  - encoding
  - owasp
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Cross-Site Scripting Fundamentals

> [!info]+ Key idea
>
> Cross-site scripting (XSS) happens when an application places untrusted text into a page in a context where the browser treats it as code instead of text. The fix is context-aware output encoding: neutralise the data for the exact place it will land, and use framework protections such as autoescaping and a Content Security Policy as additional layers.

## What XSS is

A browser renders HTML pages by parsing a mixture of markup, text, attributes, and scripts. If an application takes user input and writes it into the page without encoding it for that location, the browser may interpret the input as markup or script. An attacker can then run JavaScript in the victim's browser, in the security context of your site.

That JavaScript can steal cookies that are not `HttpOnly`, issue requests as the victim (because the browser attaches their cookies), deface the page, capture keystrokes, or redirect the user. The impact depends on what the victim can do and what the page can reach, which is why XSS on an administrative page is especially severe.

XSS is CWE-79 and appears in OWASP Top 10 A03:2021 Injection. It is distinct from SQL injection: SQL injection targets the server's database; XSS targets other users' browsers.

> [!warning]+ Authorized-lab boundary
>
> All payloads below are for an authorized lab: a local VM running OWASP Juice Shop, DVWA, or your own deliberately vulnerable app, on a host-only network. Take a snapshot first. Never test XSS against a site you do not own or have written permission to assess. Use dummy accounts and dummy data only.

> [!note]+ Relationship to other notes
>
> [[Output-Encoding]] explains encoding as a general technique; this note applies it to XSS. HttpOnly cookies in [[Session-Management]] limit token theft but do not fix XSS. Web-specific exploitation and browser internals belong in `07-Web-Security/`. [[Security-Misconfiguration]] covers the headers that support a Content Security Policy.

---

## Level 1: the three types of XSS

### Reflected XSS

The malicious input is part of the request and is immediately reflected in the response. A typical example is a search page that prints the search term:

```text
https://lab.example/search?q=<script>alert(1)</script>
```

If the server echoes `q` into the HTML without encoding, the script runs. The attacker must get the victim to click the crafted link, usually through phishing. The payload is not stored on the server.

### Stored XSS

The malicious input is saved on the server, for example in a comment, profile field, or support ticket, and later displayed to other users. A comment containing `<img src=x onerror=alert(1)>` executes for everyone who views the page. Stored XSS is more dangerous than reflected XSS because the victim need only visit a normal page, and the payload persists.

### DOM-based XSS

The flaw is entirely in client-side JavaScript. The server's response is clean, but a script reads attacker-controlled data from a source such as `location.hash`, `location.search`, or `document.referrer` and writes it to a dangerous sink such as `innerHTML` or `document.write`:

```javascript
// VULNERABLE - DOM XSS in a lab page
const name = location.hash.substring(1);
document.getElementById("greeting").innerHTML = "Hello " + name;
// Visiting https://lab.example/page#<img src=x onerror=alert(1)> executes the handler.
```

Here the server never sees the payload, so server-side output encoding cannot help. The fix is to use a safe sink such as `textContent`, which treats the value as text.

```javascript
// CORRECTED - textContent cannot create markup
const name = location.hash.substring(1);
document.getElementById("greeting").textContent = "Hello " + name;
```

> [!tip]+ Quick mnemonic
>
> Reflected: in the request, out in the response. Stored: in the request, into storage, out later. DOM: from a browser source straight to a browser sink, with no server round trip needed for the flaw.

## Level 2: context-aware output encoding

There is no single "escape everything" function. The correct encoding depends on where the value lands in the page:

| Context | Danger | Correct handling |
|---|---|---|
| HTML text body | `<`, `>`, `&` create markup. | HTML-encode to `&lt;`, `&gt;`, `&amp;`. |
| HTML attribute | Quotes break out of the attribute. | HTML-encode quotes and all special characters; keep values quoted. |
| JavaScript string | Quotes, backslashes, and newlines break the string. | JavaScript-encode; better, place data in a `data-*` attribute and read it. |
| URL query parameter | `&` and `#` alter the URL. | URL-encode with percent encoding. |
| CSS value | `url()`, `expression()` can execute. | Avoid user input in CSS; otherwise CSS-encode strictly. |

Framework autoescaping covers the HTML body and attribute contexts when you use templates correctly. It does not automatically handle JavaScript, URL, or CSS contexts inside a template, so those need explicit filters or, better, redesign.

A useful data-flow diagram:

```mermaid
flowchart TD
    S["Untrusted input"] --> C{Where does it land?}
    C -->|HTML text| H["HTML-encode"]
    C -->|HTML attribute| A["Attribute-encode + quotes"]
    C -->|JavaScript| J["JS-encode or data attribute"]
    C -->|URL| U["Percent-encode"]
    C -->|CSS| Z["Avoid or CSS-encode"]
    C -->|DOM sink| D["Use textContent, not innerHTML"]
    H --> O["Browser renders it as text"]
    A --> O
    J --> O
    U --> O
    Z --> O
    D --> O
```

## Level 2: Django template autoescaping

Django templates autoescape by default: variables are HTML-encoded when rendered, so a value like `<script>alert(1)</script>` becomes harmless text. Problems arise when a developer disables this protection.

```python
# VULNERABLE LAB EXAMPLE - Django view
from django.shortcuts import render
from django.utils.safestring import mark_safe

def profile(request):
    bio = request.GET.get("bio", "")
    # FLAW: mark_safe tells Django the data is trusted when it is not.
    return render(request, "profile.html", {"bio": mark_safe(bio)})
```

```html
<!-- VULNERABLE TEMPLATE -->
<p>{{ bio|safe }}</p>   <!-- FLAW: the safe filter disables autoescaping -->
{% autoescape off %} {{ bio }} {% endautoescape %}  <!-- FLAW: same effect -->
```

```python
# CORRECTED - let autoescaping do its job
from django.shortcuts import render

def profile(request):
    bio = request.GET.get("bio", "")
    return render(request, "profile.html", {"bio": bio})
```

```html
<!-- CORRECTED TEMPLATE -->
<p>{{ bio }}</p>
```

Line by line: `request.GET.get("bio", "")` reads untrusted input. In the vulnerable version, `mark_safe()` or the `safe` filter marks it as already-safe HTML, so Django skips encoding and the browser parses the injected tags. In the corrected version, no marking occurs, so Django renders `<script>` as the visible text `&lt;script&gt;`. Rule of thumb: never mark user-controlled data safe; reserve `safe` for content your own code generated and fully controls.

Flask's Jinja2 templates also autoescape by default for `.html` templates. The equivalent mistakes are the `|safe` filter and ` Markup(...)` in Python. Avoid them with untrusted values.

## Level 2: Content Security Policy

A Content Security Policy (CSP) is an HTTP response header that tells the browser which sources of script, style, images, and other resources are allowed. It is defence in depth: a well-crafted CSP can stop an injected script from executing even if an encoding bug exists, by refusing to run inline scripts or scripts from unapproved domains.

A strong baseline policy:

```text
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-rAnD0mL@Bvalue'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

Meaning of each directive:

- `default-src 'self'`: allow resources only from the same origin by default.
- `script-src 'self' 'nonce-...'`: allow external scripts from the site and inline scripts that carry the matching nonce. Generate a fresh random nonce per response.
- `object-src 'none'`: block plugins such as Flash.
- `base-uri 'self'`: prevent injection of a `<base>` tag that would rewrite relative URLs.
- `frame-ancestors 'none'`: prevent clickjacking by disallowing embedding in frames.

Avoid `unsafe-inline` and `unsafe-eval` in `script-src` whenever possible, because they undo much of the protection. CSP is not a substitute for correct encoding; it raises the bar and provides detection through violation reports.

## Level 3: impact and detection

XSS impact ranges from nuisance to account takeover:

- Session theft if a session cookie lacks `HttpOnly`.
- CSRF-like actions performed as the victim, including changing settings or transferring funds.
- Credential harvesting through fake login forms injected into the page.
- Browser-based attacks against internal networks reachable from the victim's machine.

Detection includes SAST rules that flag dangerous sinks (see [[Static-Application-Security-Testing]]), DAST scanners that inject payloads ([[Dynamic-Application-Security-Testing]]), and browser-side observation in manual testing. In production, CSP violation reports and logs of rejected input can reveal attempts ([[Logging-Security]]).

## Level 4: verifying the fix in the lab

For each type of XSS, use a harmless proof of concept such as `alert(1)` or an element with an `onerror` handler that shows text, never a real data-stealing payload.

1. Reflected: submit `q=<script>alert(1)</script>` to a search field in the vulnerable lab app and observe the dialog. Apply encoding, then confirm the text appears literally with no dialog.
2. Stored: post a comment containing `<img src=x onerror=alert(1)>` and view it as another lab user. After the fix, confirm the comment displays as text.
3. DOM: load the page with the hash fragment payload shown earlier. After switching to `textContent`, confirm no handler runs.
4. Django: toggle `mark_safe`/`safe` off and confirm the same input is rendered as escaped text. Inspect the page source to see `&lt;script&gt;`.
5. CSP: add the header and confirm an injected inline script is blocked; check the browser console for the CSP violation message.

Each test must be run only against your local, isolated app.

## Level 5: advanced considerations

- Sanitisation versus encoding. Encoding is right when you display plain text. If you genuinely need to accept limited HTML (for example a rich-text editor), use a vetted sanitiser with an allowlist of tags and attributes, such as Bleach or DOMPurify. Never write a regex sanitiser yourself.
- Framework nuances. Autoescaping covers templates, but JSON APIs that return HTML strings later inserted with `innerHTML` are a common source of DOM XSS. Keep data as data through the whole pipeline.
- Trusted Types. A browser feature that replaces dangerous DOM sinks with typed objects, making DOM XSS much harder. Consider it alongside CSP for modern applications.
- Context-aware libraries. Use OWASP Java Encoder, the Python `markupsafe` library, or framework helpers rather than hand-written escape functions.
- Testing automation. Add regression tests that submit classic payloads to every input and assert the output contains encoded text. Keep a payload corpus and update it as new bypasses are discovered.
- CSP rollout. Start in report-only mode (`Content-Security-Policy-Report-Only`) to collect violations without breaking the site, then enforce once the policy is tuned.

---

## References

- [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [OWASP Top 10: A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/) — OWASP, 2021. Accessed 2026-11-23.
- [CWE-79: Improper Neutralization of Input During Web Page Generation](https://cwe.mitre.org/data/definitions/79.html) — MITRE, current version. Accessed 2026-11-23.
- [Django documentation: Automatic HTML escaping](https://docs.djangoproject.com/en/stable/ref/templates/language/#automatic-html-escaping) — Django Software Foundation, current stable version. Accessed 2026-11-23.
