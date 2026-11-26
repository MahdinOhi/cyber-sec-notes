---
title: Reflected XSS
aliases:
  - Non-Persistent XSS
  - Reflected Cross-Site Scripting
tags:
  - web-security
  - xss
  - reflected
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Reflected XSS

> [!info]+ Key idea
>
> Reflected XSS happens when a request value is written straight back into the response page. The attacker sends a victim a crafted link, and the victim's browser executes the injected code. The fix is context-aware output encoding at the point where the value is written.

## 1. Fundamentals

Reflected XSS is the simplest form of cross-site scripting. The attacker places data in a request. The application copies that data into the response. The browser parses the response and executes the data as code. Nothing is stored. The attack works only when the victim loads the crafted request.

The word "reflected" describes the path. The input bounces off the server and back to the browser in the same exchange. Search pages, error messages, and form confirmations are common places where this happens.

### 1.1 How the victim is reached

The attacker needs the victim to send the crafted request. A common method is a link in a message. A form that uses the GET method is easy because all values appear in the URL. A POST form needs a page that submits automatically. Both require the victim to visit an attacker-controlled page or follow a link.

### 1.2 A short history

Reflected XSS was documented in the late 1990s. Security researchers showed that a search engine which echoed the search term could run script from a URL. The term "cross-site scripting" was coined in that era. Early browsers had fewer defences, so a simple tag was enough. Modern browsers add layers such as Content Security Policy and Trusted Types, but the application still has to encode output.

### 1.3 Why it is still common

Reflected XSS remains common because echoing input is a natural feature. Developers build a search page and print the search term. They build an error page and print the invalid value. Each of these is a reflection point. Framework escaping helps, but a developer can disable it with a safe-mark function. Code review must find those exceptions.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not send crafted links to any person or system outside your lab.

### 1.4 Comparison with stored XSS

Reflected XSS is not saved. Each victim must load the crafted request. Stored XSS waits in the application and hits anyone who views the page. Reflected XSS is often easier to find and easier to fix because the path is short. See [[Stored-XSS]].

## 2. Technical internals

### 2.1 The reflection point

The reflection point is where the response contains the request value. It might be inside a paragraph, in an attribute, or inside a script block. The exact position determines the context. The context determines the encoding.

A value in HTML text needs entity encoding. A value in an attribute needs attribute encoding and quotes. A value inside a script block is dangerous and should be avoided. See [[Context-Sensitive-Output-Encoding]].

A reflected value may appear more than once. A search term might be shown in the page title, in a heading, and in a hidden field. Each occurrence has its own context. Fixing one leaves the others. Search the rendered page for the value and check every position.

The browser's parser also normalises input. An encoded value can become a different character after parsing. This is the basis of mutation XSS, described in [[Mutation-XSS-Concepts]]. Encoding rules must account for the parser's behaviour, not just the raw bytes.

### 2.2 Request and response flow

The attacker builds a URL. The victim opens it. The browser sends the request. The application writes the value into the page. The browser executes it.

```mermaid
flowchart TD
    A["Attacker crafts URL with value"] --> B["Victim follows link"]
    B --> C["Browser sends request"]
    C --> D["Application reflects value in page"]
    D --> E["Browser parses response"]
    E --> F["Injected code runs in victim session"]
    D -. "Injection point" .-> G["Missing output encoding"]
    G --> E
```

The injection point is the output step. The value must be encoded there.

### 2.3 Vulnerable and secure code in Flask

```python
# Label: deliberately vulnerable Flask reflection, lab use only.
from flask import Flask, request
from markupsafe import Markup

app = Flask(__name__)

@app.route("/search-vulnerable")
def search_vulnerable():
    term = request.args.get("q", "")
    return "<p>Results for: " + Markup(term) + "</p>"

# Label: secure Flask reflection with escaping.
from markupsafe import escape

@app.route("/search-safe")
def search_safe():
    term = request.args.get("q", "")
    return "<p>Results for: " + str(escape(term)) + "</p>"
```

The vulnerable handler marks the term as safe HTML. The secure handler escapes it. In production, use a template file with autoescaping enabled.

Look closely at `Markup(term)`. The `Markup` class tells the template engine that the value has already been checked and needs no escaping. This is correct for a small piece of trusted HTML written by a developer. It is wrong for any value that came from a request. Search for this pattern in a Flask application during review. The Django equivalent is `mark_safe`, and the React equivalent is `dangerouslySetInnerHTML`. Each disables a protection.

The `escape` function in the secure handler converts significant characters to entity references. The browser converts them back into visible characters after parsing. The user still sees the search term. The parser never sees a tag. This is the desired behaviour.

### 2.4 Django and Express examples

```python
# Label: deliberately vulnerable Django view, lab use only.
from django.http import HttpResponse
from django.utils.safestring import mark_safe

def vulnerable_search(request):
    term = request.GET.get("q", "")
    return HttpResponse("<p>" + mark_safe(term) + "</p>")

# Label: secure Django view with escaping.
from django.utils.html import escape

def safe_search(request):
    term = request.GET.get("q", "")
    return HttpResponse("<p>" + escape(term) + "</p>")
```

```javascript
// Label: deliberately vulnerable Express reflection, lab use only.
app.get("/search-vulnerable", (req, res) => {
  res.send("<p>Results for: " + req.query.q + "</p>");
});

// Label: secure Express reflection using a template engine.
app.get("/search-safe", (req, res) => {
  res.render("search", { term: String(req.query.q || "") });
});
```

The secure Express version assumes the template engine escapes values in HTML text context. Most do by default.

The vulnerable Express handler uses `res.send` with a string. Express sends the string as the response body. The browser parses it as HTML. There is no escaping step. This pattern appears in small utilities and examples. It should not appear in production code.

The secure version passes `term` to a template. The template writes it into an HTML text node. The engine escapes it. Confirm the engine's default settings in your project. Some engines allow escaping to be disabled globally. A single setting can undo the protection for every template.

## 3. Security analysis

### 3.1 Root cause

The root cause is writing a request value into a page without encoding it for the output context. The short lifetime of the value does not make it safer.

### 3.2 Affected component

The affected component is any handler that builds a response from request data. Search results, validation errors, and confirmation messages are typical. A value that appears in a page title is also in scope.

### 3.3 Prerequisites

The attacker needs a crafted request that the victim will send. The victim must have a session worth attacking. The page must reflect the value without encoding.

### 3.4 Impact

The impact includes session theft, unauthorized actions, and defacement. Script can read the page and make requests with the victim's credentials. It can also read a CSRF token from the page and use it. See [[CSRF-Fundamentals]].

Script can also change the page to show a fake login form. The victim types credentials into the form, and the script sends them to the attacker. This is phishing carried out inside a trusted page. It is more convincing than an email link because the address bar still shows the real site.

A second-order impact is worm-like spread. If the injected script posts content on behalf of the victim, other users who view that content may be attacked. This turns a reflected flaw into a stored one. The remediation must cover both the reflection point and the stored output.

### 3.5 Detection

Static analysis finds string-built HTML and disabling of escaping. Code review finds `mark_safe` and `Markup`. Dynamic testing sends a harmless marker and inspects the page source.

## 4. Prevention and mitigation

### 4.1 Primary control

Encode the value at the output boundary for its context. Prefer template autoescaping. Do not mark user data as safe.

### 4.2 Secondary controls

- Use a Content Security Policy. See [[XSS-Defense-with-CSP]].
- Set cookies HttpOnly.
- Avoid placing data in script blocks.
- Validate input shape as a supporting control.

### 4.3 Common mistakes

A common mistake is to think that GET is safer than POST. The method does not change the output risk. Another is to trust a value because it came from a header. Headers can be attacker-controlled.

A third mistake is to strip tags from the value. A parser can accept tags in many forms. A fourth is to encode only some characters. A value with a quote in an attribute can still break out. A fifth is to rely on the browser to filter the script. Browser filters are not complete and vary by vendor. The application must produce safe HTML on its own.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Flask on `127.0.0.1`. Use a dummy search term. Point a local browser at the loopback address.

```bash
curl -s "http://127.0.0.1:5000/search-safe?q=dummy"
```

Expected illustrative output:

```html
<p>Results for: dummy</p>
```

This output is illustrative. It was not captured from a live service.

### 5.2 Testing the reflection point

In your own lab, send a value containing an angle bracket to both handlers. Inspect the page source. The vulnerable handler creates markup. The secure handler shows escaped text. Record both.

### 5.3 Verification checklist

1. Confirm autoescaping is enabled.
2. Confirm no safe-mark filter is applied to request data.
3. Confirm a CSP is present.
4. Confirm cookies are HttpOnly.

### 5.4 Recording evidence

Record the framework version and the output context you tested. Write down the marker string and whether it appeared as text or as markup. State that output is illustrative if you did not capture it. Note any server errors. A short record supports a later remediation report.

### 5.5 Troubleshooting the lab

- If text shows entities, check for double encoding.
- If markup appears, check for a safe filter.
- If the page is cached, disable cache.

## 6. Advanced topics

### 6.1 Reflected XSS in APIs

An API that returns JSON is not automatically safe. If a client inserts a JSON value into the DOM with `innerHTML`, the flaw moves to the client. See [[DOM-Based-XSS]]. Both sides need review.

### 6.2 Self-XSS

Some reflected flaws only affect the person who submits the value. This is called self-XSS. It is lower severity but still a defect. A fix is still required because the context may change later.

### 6.3 Defense in depth summary

Output encoding is the primary control. CSP and HttpOnly cookies limit impact. Validation is secondary. Only encoding at the output boundary removes the root cause.

Reflected XSS belongs to the injection family in the OWASP Top 10 2025. Read [[XSS-Overview]] for the full family view. The stored form is covered in [[Stored-XSS]], and the client-side form in [[DOM-Based-XSS]]. The encoding rules are detailed in [[Context-Sensitive-Output-Encoding]].

### 6.4 Historical examples and evolution

Reflected XSS was one of the first web vulnerabilities to be widely demonstrated. Early discussion focused on script embedded in a query string that a search page printed back. The name came from that bounce. Over time the technique spread to headers, cookies, and form fields. The underlying pattern never changed. Attackers found new places where applications echo input.

The growth of single-page applications changed the picture. In a server-rendered page, the flaw appears in HTML text. In a client-rendered page, the server may return JSON and the browser writes it into the DOM. The flaw then appears in a DOM sink rather than in the HTML response. Both forms are reflected in the sense that a request value returns to the victim. See [[DOM-Based-XSS]] for the client-side form.

### 6.5 Contexts in detail

The output context decides the encoding.

In HTML text, an attacker can open a tag with a less-than sign. Encode the five significant characters. In an attribute, the attacker can end the value with a quote and add an event handler. Encode quotes and keep the value inside quotes. In a URL attribute, the attacker can change the scheme. Validate the scheme and percent-encode the value. In a script block, quotes and line breaks can break out of a string. Avoid this context entirely.

A value written into a comment can end the comment with a sequence of dashes. A value written into a style attribute can change the style. These contexts are easy to forget. Review every place where a request value appears in a response.

### 6.6 Delivery and victim interaction

Reflected XSS needs the victim to make the request. A link is the usual method. A POST form can be submitted by a page the attacker controls. A frame can load the URL without showing an obvious link. A redirect chain can hide the final address.

Security awareness training often tells users not to click strange links. That is useful but not a control. The application must be safe even when a user clicks. Treat the link as unavoidable.

### 6.7 Detection engineering

Log the output context and the length of reflected values. Alert when a value contains angle brackets or quotes in a context where those are not expected. Alert when a search page returns a body that differs sharply from the normal template. Combine these signals with request rates.

In a browser test, inspect both the page source and the DOM after scripts run. Some injections appear only after client code modifies the page. Developer tools show the final DOM. This is the most reliable place to confirm a reflected flaw.

A scanner can help but may miss context-specific cases. It might send a marker in a text node and never test an attribute. Manual review of every reflection point is still necessary. Maintain a list of endpoints that echo input and check each after a release.

### 6.8 Testing matrix

Use a small matrix when testing your own handlers.

| Context | Marker | Expected secure result |
|---|---|---|
| HTML text | Angle bracket | Escaped text |
| Attribute | Quote | Escaped inside quotes |
| URL attribute | Scheme marker | Rejected or encoded |
| Script block | Expression marker | Not evaluated |
| Comment | Comment end marker | Escaped or rejected |

Record whether the marker created an element or an attribute. A secure handler never lets the marker change the parse tree.

### 6.9 Remediation workflow

When a reflected flaw is found, follow a clear sequence. Identify the exact output context. Replace string building with a template that escapes by default. Remove any safe-mark call on request data. Add a regression test with a marker string. Deploy the fix. Add a CSP as a compensating layer. Review other handlers for the same pattern.

A single fix is rarely enough. The same mistake is often copied across handlers. Search the codebase for the pattern before closing the finding.

After deployment, verify with the original request that triggered the flaw. Confirm the marker appears as text. Confirm the CSP report endpoint shows no new violations from that page. Keep the regression test in the suite so the fix cannot be undone.

## 7. Summary

Reflected XSS bounces a request value into the response. The victim must follow a crafted request. Encode at the output boundary for the exact context. Use templates with autoescaping. Test only in a local lab.

> [!important]+ Key takeaway
>
> A value reflected into a page is untrusted. Encode it where it is written, not when it arrives.

## 8. Operational Notes

### 8.1 Reflection inventory

List every endpoint that echoes input. Include search pages, error pages, and form confirmations. Check each value in every context where it appears. A value can be reflected more than once on a page.

### 8.2 Link hygiene

A reflected flaw needs a crafted request. Users receive links in messages. Do not rely on user awareness as a control. Fix the output path. A safe application survives an accidental click.

### 8.3 Lab evidence

Record the framework version, the output context, and the marker string. State whether it appeared as text or markup. State that output is illustrative if you did not capture it.

## 9. Review and Response

### 9.1 Finding reflection points

Search templates for variables that came from the request. Search handlers for string concatenation into response bodies. Search client code for URL parameters written to the DOM. Each result is a reflection point. Check the context of each. A value reflected into a page title needs the same attention as one in the body.

### 9.2 Delivery assumptions

A reflected flaw needs a victim to send the crafted request. Many developers treat that as a mitigating factor. It is not. Users follow links from trusted contacts. Search engines index URLs. A message can hide the destination. Design the application as if every request were hostile.

### 9.3 Response sequence

Reproduce the flaw with a harmless marker. Identify the output context and the framework setting that failed. Replace string building with a template or a safe API. Add a marker regression test. Deploy a Content Security Policy. Review other endpoints that echo input. Close the finding when the marker appears as text everywhere.

### 9.4 Residual risk

A fix on one endpoint does not cover a second endpoint with the same pattern. Search for copies. A cached response may still serve the old HTML. Clear the cache. A client-side route may write the same value into a sink. Check the browser code. Residual risk usually lives in a copy of the original mistake.

## References

- [OWASP Reflected XSS](https://owasp.org/www-community/attacks/xss/#reflected-xss-attack) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Django templates: autoescaping](https://docs.djangoproject.com/en/5.1/ref/templates/language/#automatic-html-escaping) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [Express res.render documentation](https://expressjs.com/en/5x/api.html#res.render) — Express project. Version: 5.x. Accessed 2026-11-26.
- [MDN: innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) — Mozilla. Version: current. Accessed 2026-11-26.
