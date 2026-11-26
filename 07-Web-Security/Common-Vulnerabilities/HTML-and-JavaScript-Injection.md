---
title: HTML and JavaScript Injection
aliases:
  - HTML Injection
  - JavaScript Injection
tags:
  - web-security
  - xss
  - html
  - javascript
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTML and JavaScript Injection

> [!info]+ Key idea
>
> HTML injection adds markup to a page, while JavaScript injection adds executable script. Both happen when untrusted data is written into a code context. The fix is context-aware encoding and safe DOM APIs.

## 1. Fundamentals

HTML injection is the insertion of markup into a page through untrusted input. JavaScript injection is the insertion of script that the browser executes. The two are closely related. Markup injection can become script injection when the markup contains a script element or an event handler.

The general term cross-site scripting covers both. This note explains the mechanics of the two output forms. The defence is the same as for the other XSS families: encode data for the context where it is written.

### 1.1 Markup versus script

HTML markup describes the structure of a page. Tags create elements. Attributes change element behaviour. Script is a program that the browser runs. A markup injection that adds a harmless paragraph is still a defect. It can break the layout or forge content. A markup injection that adds a script element becomes a full XSS flaw.

Event handler attributes are a bridge. An attribute such as `onclick` contains JavaScript. If an attacker can add such an attribute to an element, the browser runs it. This is why attribute contexts need careful encoding.

### 1.2 Comparison of the two forms

| Property | HTML injection | JavaScript injection |
|---|---|---|
| What is added | Markup | Executable code |
| Minimum effect | Changed layout or forged content | Full script execution |
| Common path | Tag in a text context | Event handler or script element |
| Primary fix | HTML encoding | Avoid script contexts, safe APIs |

A markup injection is still a defect even when it does not execute script. It can forge content that users trust.

### 1.3 A short history

Early web applications often built pages by concatenating strings. A form field echoed into a page could add any markup. Developers learned to strip script tags, then learnt that event handlers worked too. The history shows why blacklists fail. The right fix is to treat data as data in every context.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not inject markup into any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 HTML contexts

A value can be written into several HTML contexts.

- Text between tags.
- A quoted attribute value.
- An unquoted attribute value.
- A URL attribute such as `href` or `src`.
- A script block.
- A style block.

Each context has different rules. A single escape function cannot handle all of them. See [[Context-Sensitive-Output-Encoding]].

The same value may appear in more than one context. A title can be shown in a heading and in a page metadata attribute. Each output needs its own encoding. Encode at output time, not at input time. This rule prevents both double encoding and context mismatch.

A value written into a comment has different rules again. An attacker can end a comment with a sequence of dashes. A value written into a script block can end a string with a quote. These contexts are best avoided entirely.

### 2.2 How script execution happens

A script executes when the browser creates a script element with code content, when an event handler attribute fires, or when a URL with a script scheme is navigated. A value written into a script block can break out of a string literal and add code. A value written into an attribute can add an event handler.

The browser does not know whether the markup came from a developer or an attacker. It follows the grammar. This is why output encoding matters.

### 2.3 Request and response flow

The attacker sends a value. The application writes it into a page. The browser parses the page and runs any script.

```mermaid
flowchart TD
    A["Attacker sends value"] --> B["Application writes value into page"]
    B --> C["Browser tokenises HTML"]
    C --> D["Parser creates element or attribute"]
    D --> E{"Is code created?"}
    E -- "Yes" --> F["Script runs"]
    E -- "No" --> G["Markup displayed as text"]
    B -. "Injection point" .-> H["Missing context encoding"]
    H --> C
```

The injection point is the write step. Encoding keeps the value in the text branch.

### 2.4 Vulnerable and secure code in Flask

```python
# Label: deliberately vulnerable HTML build, lab use only.
from flask import Flask, request

app = Flask(__name__)

@app.route("/render-vulnerable")
def render_vulnerable():
    title = request.args.get("title", "")
    return "<h2>" + title + "</h2><div>Static content</div>"

# Label: secure HTML build with escaping.
from markupsafe import escape

@app.route("/render-safe")
def render_safe():
    title = request.args.get("title", "")
    return "<h2>" + str(escape(title)) + "</h2><div>Static content</div>"
```

The vulnerable handler lets the title add elements. The secure handler escapes it. A template file with autoescaping is better than either.

The static content in the response shows why context matters. Only the title is dynamic. A developer might focus on the dynamic part and forget that the surrounding markup defines its context. The title sits in HTML text between an opening and closing heading tag. That context needs entity encoding.

If the title were placed inside an attribute instead, the same escape would not be enough. Quotes would need attention. If it were placed inside a script, entity encoding would not help at all. The first question in review is always: where does this value land?

### 2.5 JavaScript context example

Writing data into a script block is risky.

```javascript
// Label: deliberately vulnerable JavaScript context, lab use only.
const value = new URLSearchParams(location.search).get("v");
const script = document.createElement("script");
script.textContent = "var x = '" + value + "';";
document.body.appendChild(script);

// Label: secure approach avoiding the script context entirely.
const safeValue = new URLSearchParams(location.search).get("v") || "";
const dataElement = document.createElement("span");
dataElement.textContent = safeValue;
document.body.appendChild(dataElement);
```

The vulnerable version builds script text. A quote in the value can change the code. The secure version writes the value into a text node. No script is created.

If data must be passed to script, use a JSON encoder and insert it into a non-executing element. Read it from that element. Avoid inline script generation.

A `data-` attribute is a good place to store a value. Script can read it with the dataset API. The value is written with a safe API. It is never parsed as code. This pattern removes the script-generation step entirely.

Some libraries offer a safe JSON script tag with a non-executable type. The browser ignores it. Script reads its text content and parses the JSON. This is safe if the encoder escapes characters that could close the tag. Prefer the data attribute pattern for simplicity.

### 2.6 Django and Express examples

```python
# Label: deliberately vulnerable Django view, lab use only.
from django.http import HttpResponse

def vulnerable_view(request):
    title = request.GET.get("title", "")
    return HttpResponse("<h2>" + title + "</h2>")

# Label: secure Django view with a template.
from django.shortcuts import render

def safe_view(request):
    return render(request, "page.html", {"title": request.GET.get("title", "")})
```

```javascript
// Label: deliberately vulnerable Express route, lab use only.
app.get("/render-vulnerable", (req, res) => {
  res.send("<h2>" + req.query.title + "</h2>");
});

// Label: secure Express route with a template engine.
app.get("/render-safe", (req, res) => {
  res.render("page", { title: String(req.query.title || "") });
});
```

## 3. Security analysis

### 3.1 Root cause

The root cause is writing untrusted data into a code context. Markup and script are both code from the browser's perspective.

### 3.2 Affected component

The affected component is the output layer. Templates, client-side rendering, and string-built HTML are all involved.

### 3.3 Prerequisites

The attacker needs input that reaches a page. The page must write it without correct encoding. The victim must load the page.

### 3.4 Impact

HTML injection can forge page content and enable phishing. JavaScript injection can act as the victim. Both damage trust and can lead to account compromise.

HTML injection without script can still be serious. An attacker can add a fake login form to a trusted page. The form posts to a server the attacker controls. Users trust the address bar and submit credentials. This is phishing hosted on a legitimate domain.

A markup injection can also break a page so that a security control is not rendered. If a CSP is delivered as a meta tag in the page body, injected markup may displace it. Prefer HTTP response headers for security policies.

### 3.5 Detection

Static analysis finds string-built HTML and script. Code review finds disabled escaping. Dynamic testing uses a harmless marker and checks the page source and DOM.

## 4. Prevention and mitigation

### 4.1 Primary control

Encode for the context. Use template autoescaping. Avoid script contexts. Use `textContent` for text.

### 4.2 Secondary controls

- Use a Content Security Policy.
- Enable Trusted Types.
- Set cookies HttpOnly.
- Sanitize rich text with a trusted library.

### 4.3 Common mistakes

A common mistake is to strip script tags. Event handlers still work. Another is to encode only angle brackets. Quotes can break attributes. A third is to trust data from an API. The client still writes it into the DOM. A fourth is to use a template engine but disable escaping for one field. A fifth is to build a script tag from a string. Each of these bypasses a protection that the team thought was active.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Flask on `127.0.0.1`. Use a dummy title. Open the page in a local browser.

```bash
curl -s "http://127.0.0.1:5000/render-safe?title=dummy"
```

Expected illustrative output:

```html
<h2>dummy</h2><div>Static content</div>
```

This output is illustrative. It was not captured from a live service.

### 5.2 Testing the output context

In your own lab, pass a marker containing a tag to both handlers. Inspect the source and the DOM. The vulnerable handler creates an element. The secure handler shows text. Record both.

### 5.3 Verification checklist

1. Confirm templates escape by default.
2. Confirm no safe-mark filter on request data.
3. Confirm client code avoids script generation.
4. Confirm a CSP is present.

### 5.4 Recording evidence

Record the framework version and the output context you tested. Write down the marker string and whether it became markup or text. State that output is illustrative if you did not capture it. Note any CSP violation reports. A precise record supports remediation.

### 5.5 Troubleshooting the lab

- If text shows entities, check for double encoding.
- If markup appears, check for a safe filter.
- If script is blocked, check the CSP report.

## 6. Advanced topics

### 6.1 Event handlers

Event handler attributes are a common injection goal. Encoding quotes prevents an attacker from leaving an attribute. Avoid placing user data in attributes where possible. If an attribute value is needed, use a dedicated API such as `setAttribute`.

### 6.2 URL schemes

A value in an `href` attribute can use a script scheme. Validate that the scheme is `http` or `https` for external links. Use an allowlist. See [[Open-Redirects]].

### 6.3 Relationship to other XSS notes

This note covers the output forms. The families are in [[Reflected-XSS]], [[Stored-XSS]], and [[DOM-Based-XSS]]. The encoding rules are in [[Context-Sensitive-Output-Encoding]].

### 6.4 Secure development practices

Add lint rules for string-built HTML. Use framework templates. Write tests with marker strings. Review every `innerHTML` and `document.write`.

### 6.5 Defense in depth summary

Context-aware encoding is the primary control. CSP and Trusted Types limit impact. Only encoding removes the root cause.

This note is part of the XSS family in the OWASP Top 10 2025. See [[XSS-Overview]] for the family view. The encoding rules are in [[Context-Sensitive-Output-Encoding]], and sink details are in [[DOM-Sinks]].

### 6.6 Encoding rules for each context

In HTML text, encode the ampersand, less-than, greater-than, double quote, and single quote. The browser converts them back to visible characters after parsing. In a quoted attribute, encode the same characters and keep the value inside quotes. In an unquoted attribute, add whitespace and punctuation to the list, or better, always quote the value.

In a URL attribute, first validate the scheme. Then percent-encode characters that have meaning in a URL. HTML encoding alone does not stop a script scheme. In a script block, avoid user data entirely. If it is unavoidable, encode the value as JSON and place it in a non-executing element. Read it from there.

In a style block, avoid user data. CSS has its own parsing rules and can trigger network requests. A strict allowlist is the only safe approach. These rules are collected in [[Context-Sensitive-Output-Encoding]].

### 6.7 Event handler mechanics

An event handler attribute holds a small program. The browser runs it when the event fires. Common events include click, load, error, and mouse over. An attacker who can add an attribute can add a handler. A handler can also be added by changing an existing attribute value.

The `onerror` attribute on an image element is often used because it fires when loading fails. An attacker does not need a working image. The failure is enough. This is why a sanitiser must remove event handler attributes, not just script tags.

### 6.8 Script scheme navigation

A URL beginning with `javascript:` executes code when followed. A link whose `href` is built from user input can become dangerous. Validate the scheme with an allowlist. Accept only `http`, `https`, and relative paths. Reject anything else. Encoding does not change the scheme.

A relative path that begins with a single slash is safe for internal navigation. A path with two slashes can be interpreted as a host. A backslash can be treated as a slash by some browsers. Validate carefully.

### 6.9 Detection engineering

Log the contexts in which request values are written. Alert when a value contains markup characters in a text context. Alert when an attribute contains an event handler name. Use browser-based tests to inspect the DOM after script runs.

A static scanner may miss a client-side write. Include lint rules for `innerHTML`, `document.write`, and framework escape hatches. Combine server and client testing.

### 6.10 Testing matrix

Use a small matrix when testing your own render paths.

| Context | Marker | Expected secure result |
|---|---|---|
| HTML text | Tag marker | Escaped text |
| Quoted attribute | Quote marker | Escaped inside quotes |
| URL attribute | Scheme marker | Rejected by allowlist |
| Script block | Expression marker | Not evaluated |
| Style block | Expression marker | Rejected |

Record the final DOM. A secure result never creates an executable element.

### 6.11 Remediation workflow

Identify the exact context. Replace string building with a template or a safe DOM API. Remove any safe-mark call. Validate URL schemes with an allowlist. Add regression tests with markers. Deploy a CSP. Review other output paths for the same pattern.

## 7. Summary

HTML injection adds markup and JavaScript injection adds code. Both come from writing data into a code context. Encode for the context and use safe DOM APIs. Test only in a local lab.

> [!important]+ Key takeaway
>
> Escaping angle brackets is not enough. Quotes, schemes, and script contexts all need their own handling.

## 8. Operational Notes

### 8.1 Context map

Create a map of values to output contexts. A title may appear in a heading and in a metadata attribute. Each location needs its own encoding. The map prevents a fix in one place from leaving another open.

### 8.2 URL handling

Validate schemes for every link built from a value. Accept only expected schemes. Reject script and data schemes. Encoding does not change the scheme. A link check belongs beside the output encoding step.

### 8.3 Lab evidence

Record the framework version and each context you tested. State whether the marker became markup or text. State that output is illustrative if you did not capture it.

## 9. Review and Response

### 9.1 Markup risk without script

A markup injection that adds no script is still a finding. An attacker can forge a notice or a form. Users trust the page because the address is correct. The impact is phishing on a legitimate domain. Treat every markup injection as a defect even when script execution seems impossible.

### 9.2 Script generation risk

Generating script from data is fragile. A quote can end a string. A line break can change a statement. An escaped value can be decoded later. Avoid the pattern entirely. Put data in a text node or a data attribute. Read it from the DOM. The code is longer but safe.

### 9.3 Response sequence

Identify the output context. Apply the matching encoder. Remove any raw HTML path. Validate URL schemes. Add a marker test. Deploy a Content Security Policy. Review the rest of the page for the same value in another context.

### 9.4 Residual risk

The same value often appears in several places. A fix in the heading may leave the metadata attribute open. Search the rendered page for the marker. Check every occurrence. Residual risk lives in the second and third occurrences.

## 9. Deployment Checklist

1. Confirm templates escape values by default in HTML text context.
2. Confirm no safe-mark filter is applied to request data.
3. Confirm attribute values are quoted and encoded.
4. Confirm URL attributes have their schemes validated against an allowlist.
5. Confirm user data is not written into a script block.
6. Confirm data for script is placed in a data attribute and read from the DOM.
7. Confirm user data is not written into a style block.
8. Confirm event handler attributes never contain request values.
9. Confirm client code uses text APIs rather than markup APIs.
10. Confirm a marker test covers each context on every page.
11. Confirm the test inspects both page source and final DOM.
12. Confirm a Content Security Policy forbids unsafe inline script.
13. Confirm a marker containing a tag never creates an element.
14. Confirm a marker with a quote never breaks an attribute.
15. Confirm the lab records the framework version and each context tested.
16. Confirm output is labelled illustrative if it was not captured.
17. Confirm error pages follow the same encoding rules.
18. Confirm review covers the second and third occurrence of a value.

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [WHATWG HTML Standard](https://html.spec.whatwg.org/multipage/) — WHATWG. Version: current. Accessed 2026-11-26.
- [MDN: Element.innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) — Mozilla. Version: current. Accessed 2026-11-26.
- [Django templates: autoescaping](https://docs.djangoproject.com/en/5.1/ref/templates/language/#automatic-html-escaping) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [Express res.render documentation](https://expressjs.com/en/5x/api.html#res.render) — Express project. Version: 5.x. Accessed 2026-11-26.
- [PortSwigger XSS cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet) — PortSwigger. Version: current. Accessed 2026-11-26.
