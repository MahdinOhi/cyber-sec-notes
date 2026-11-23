---
title: Output Encoding
aliases:
  - Context-Aware Encoding
  - Output Escaping
tags:
  - system-security
  - application-security
  - encoding
  - xss
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Output Encoding

> [!info]+ Key idea
>
> Output encoding converts data into a safe form for the specific context where it will be displayed, so characters with special meaning cannot become code. The rule is to encode at the point of output, choose the encoding for the destination (HTML body, attribute, script, URL, or CSS), and rely on template autoescaping wherever possible.

> [!warning]+ Authorized-lab scope
>
> The vulnerable examples are for a local lab only. Use dummy data and an isolated browser or container. Never test injection payloads against a real site.

## Why validation is not enough

Input validation decides whether data is acceptable to store or process. But plenty of legitimate data contains characters that are dangerous in some output context. A user's name might contain an apostrophe, a product description might contain `<` as a mathematical symbol, and a URL might contain an ampersand. Rejecting all such characters would break the application.

The problem appears when that data is placed into a context where those characters have structural meaning. An angle bracket in HTML starts a tag. A quote in an HTML attribute ends the attribute. A line break in a JavaScript string literal can end the string. The fix is not to reject the characters but to transform them at output so they are interpreted as data, not structure.

This is why the golden rule is: encode at the last moment, for the exact context, using a vetted function. Encoding too early can double-encode or break other uses of the value, and encoding for the wrong context is often useless.

## Context-aware encoding

There is no single "encode" function. The correct transformation depends on where the value lands.

| Output context | Danger | Correct approach |
|---|---|---|
| HTML body text | `<` starts a tag, `&` starts an entity | HTML-encode `<`, `>`, `&`, `"`, `'` |
| HTML attribute | Quote ends the attribute, then new attributes or handlers can be added | Attribute-aware HTML encoding, and always quote the attribute |
| JavaScript string inside a script | Quote or newline ends the literal | JavaScript-encode, ideally avoid placing data in script at all |
| URL query parameter | `&` and `=` alter parameter structure | URL (percent) encoding |
| CSS value | Characters can inject style rules or expressions | CSS encoding, and avoid user input in styles |
| JSON response | Quotes and backslashes break structure | Use a JSON serialiser, never string concatenation |
| HTTP header | CRLF can inject headers | Reject or encode CR and LF; prefer framework header APIs |

A common failure is using HTML entity encoding for a value placed in a JavaScript context. HTML encoding turns `<` into `&lt;`, but inside a `<script>` block the browser does not decode HTML entities in the same way, so the protection fails. Context matters more than the mere presence of encoding.

> [!important]+ The safest context is no context
>
> Avoid putting user data into script blocks, inline event handlers, CSS, or raw HTML entirely. Pass data to JavaScript as a JSON object in a safe way or read it from `data-*` attributes. Fewer dangerous contexts mean fewer chances to encode incorrectly.

## Template autoescaping

Modern template engines escape by default when rendering variables into HTML. This removes the most common XSS path without developer effort. Examples include Django templates and Jinja2 with autoescape enabled, Twig, and most React/Vue/Angular rendering of text values.

The danger comes from escape hatches that disable this protection:

- Django's `|safe` filter and `mark_safe()` mark a value as trusted HTML.
- Jinja2's `|safe` filter and the `autoescape=False` setting.
- JavaScript's `innerHTML`, `outerHTML`, and `document.write`.
- React's `dangerouslySetInnerHTML`.

Each has legitimate uses, such as rendering markup produced by a trusted rich-text sanitiser, but each must be justified and reviewed. When markup is genuinely needed, use a maintained sanitiser with an allowlist of tags and attributes, not a hand-written regular expression.

## Worked example 1: Django template rendering

Vulnerable code:

```python
# VULNERABLE - lab demonstration only
from django.shortcuts import render

def search(request):
    term = request.GET.get("q", "")
    return render(request, "search.html", {"results_html": "<b>" + term + "</b>"})
```

Template:

```html
<!-- VULNERABLE: mark_safe disables HTML escaping -->
{{ results_html|safe }}
```

Why it is vulnerable, line by line:

- `term` comes from the request and is untrusted.
- `"<b>" + term + "</b>"` builds an HTML fragment by concatenation. If `term` contains markup, it becomes part of the page structure.
- `|safe` tells Django the value is already safe HTML, so the template engine skips encoding. An attacker can supply a payload that closes the `<b>` tag and injects a script or event handler, producing stored or reflected XSS.

Corrected code:

```python
# CORRECTED - let the template escape, pass plain data
from django.shortcuts import render

def search(request):
    term = request.GET.get("q", "")
    return render(request, "search.html", {"term": term, "results": find_results(term)})
```

Template:

```html
<!-- CORRECTED: autoescaping handles HTML body context -->
<p>Results for <strong>{{ term }}</strong></p>
<ul>
{% for item in results %}
  <li>{{ item.title }}</li>
{% endfor %}
</ul>
```

What changed:

- The view passes plain data, not an HTML fragment.
- The template places `{{ term }}` and `{{ item.title }}` in HTML body context, where Django autoescaping converts special characters into entities.
- No `|safe` filter is used, so the attacker's markup is displayed as text.

How to test: in the lab, request the search page with `?q=<script>alert(1)</script>`. Confirm the page displays the literal text and that no script executes. Then request a normal term and confirm results render. Automated tests can use Django's test client to assert that `<script>` appears escaped in the response body.

## Worked example 2: JavaScript DOM contexts

Vulnerable code:

```javascript
// VULNERABLE - lab demonstration only
const q = new URLSearchParams(location.search).get("q");
document.getElementById("out").innerHTML =
  "<a href='/search?q=" + q + "'>Search for " + q + "</a>";
```

Why it is vulnerable: the value is inserted into two dangerous contexts at once. In the link text it is HTML body content, so markup can break out. In the `href` attribute it is part of a URL, so a quote can terminate the attribute and add new attributes, and a `javascript:` scheme can be supplied directly. A single HTML-encoding pass would not correctly handle the URL context.

Corrected code:

```javascript
// CORRECTED - separate contexts, safe DOM APIs
const q = new URLSearchParams(location.search).get("q") || "";
const link = document.createElement("a");
link.href = "/search?q=" + encodeURIComponent(q); // URL context
link.textContent = "Search for " + q;              // HTML text context
document.getElementById("out").replaceChildren(link);
```

Line by line:

- `document.createElement("a")` builds an element through the DOM API instead of parsing an HTML string.
- `encodeURIComponent(q)` percent-encodes characters that have meaning in a URL, so ampersands and quotes cannot restructure the query.
- Setting `href` to a path beginning with `/search` prevents a supplied `javascript:` scheme from becoming the link target. If user input could control the whole URL, the scheme must be validated against an allowlist such as http and https.
- `link.textContent` writes the label as text, so markup in `q` cannot execute.
- `replaceChildren(link)` safely inserts the element.

How to test: open the page locally with `?q=%22onmouseover%3Dalert(1)%20x%3D%22` and inspect the DOM. Confirm the attribute remains a single well-formed `href` and no event handler appears. Load a normal query and confirm the link works.

## Content Security Policy as a second layer

A Content Security Policy (CSP) is an HTTP response header that tells the browser which sources of script and other content are allowed. It is a defence-in-depth control: even if an encoding mistake occurs, a well-designed CSP can prevent injected script from executing.

A simple restrictive policy for a lab application:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'
```

What each directive does:

- `default-src 'self'` allows resources only from the application's own origin unless a more specific directive overrides it.
- `script-src 'self'` allows scripts only from the same origin, blocking inline scripts and injected script tags.
- `object-src 'none'` disallows plugins such as Flash, which are an old XSS vector.
- `base-uri 'none'` prevents an injected `<base>` tag from changing how relative URLs resolve.

Because `script-src 'self'` blocks inline scripts, applications may be tempted to add `'unsafe-inline'`, which largely defeats the protection. Better patterns are to move scripts to external files, use nonces (unique per-response random values) or hashes for the few inline scripts that are necessary. CSP is not a replacement for encoding; it is a second barrier. Browser support and directive behaviour vary by version, so verify with current documentation and test in the lab.

## Common mistakes

- HTML-encoding data that is placed in a script or attribute context.
- Encoding once and then decoding elsewhere, undoing the protection.
- Using `|safe`, `mark_safe`, or `innerHTML` on any value that might contain user data.
- Hand-writing a sanitiser with regular expressions instead of using a vetted library.
- Assuming a JSON response is safe because it is not HTML. JSON must still be built with a serialiser, and browsers can be tricked into interpreting a poorly served JSON response as script; set the correct content type.
- Relying on CSP alone while leaving encoding bugs in place.

## Verification checklist

For each output point, identify the context, confirm the framework's default encoding applies there, and confirm no escape hatch is used. Write a test that supplies a distinctive payload containing angle brackets, quotes, and an ampersand, then assert that the response contains the encoded form and that no script node is created. Repeat for attribute, URL, and script contexts if the application uses them. Re-run after template or framework upgrades.

## Summary

Output encoding transforms data into a safe form for its destination context so that special characters cannot become code. HTML body, attribute, JavaScript, URL, CSS, JSON, and header contexts each need a different approach. Template engines that autoescape by default remove most of the burden, but escape hatches such as `|safe` and `innerHTML` reintroduce the risk and must be avoided. The Django example shows that passing plain data to an autoescaping template is safer than building HTML fragments; the JavaScript example shows how DOM APIs, `textContent`, and `encodeURIComponent` handle text and URL contexts correctly. CSP adds a second layer but does not replace encoding.

## References

- [OWASP Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [Django Documentation: Templates — automatic HTML escaping](https://docs.djangoproject.com/en/stable/ref/templates/language/#automatic-html-escaping) — Django Software Foundation, current. Accessed 2026-11-23.
- [MDN Web Docs: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — Mozilla, current. Accessed 2026-11-23.
