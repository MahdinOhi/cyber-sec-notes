---
title: XSS Overview
aliases:
  - Cross-Site Scripting Overview
  - XSS
tags:
  - web-security
  - xss
  - browser
  - injection
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# XSS Overview

> [!info]+ Key idea
>
> Cross-site scripting happens when untrusted data is placed into a page so that the browser treats it as code. The attacker's script runs in the victim's session. The fix is context-aware output encoding, safe DOM APIs, and a strong Content Security Policy.

## 1. Fundamentals

Cross-site scripting, shortened to XSS, is a vulnerability in the output path of a web application. The application receives data from a request, stores it or reflects it, and writes it into a page. If the data is written without correct encoding for the page context, the browser parses part of it as markup or script. The attacker's code then runs with the privileges of the site.

The name is historical. Early examples involved loading script from another site. Modern examples often need no external site at all. The essential idea is that data becomes code in the browser.

### 1.1 Comparison of server and client injection

| Property | SQL injection | XSS |
|---|---|---|
| Interpreter | Database parser | Browser HTML and script parser |
| Where code runs | Database server | Victim's browser |
| Typical goal | Read or change data | Act as the victim |
| Primary fix | Bound parameters | Context-aware output encoding |

The table shows why both matter. A fix in one layer does not protect the other.

### 1.2 Why XSS matters

A browser trusts the pages it loads from a site. Script on those pages can read cookies that are not HttpOnly, read page content, make requests to the same site, and change the document. If a victim is logged in, the script acts as that victim. This can lead to account takeover, data theft, and unauthorized actions.

XSS differs from [[SQL-Injection]], which targets the server. XSS targets the client. The server may be perfectly correct and still produce a vulnerable page if it writes data without encoding.

### 1.3 The three main families

The classic families are reflected, stored, and DOM-based.

- Reflected XSS: the payload arrives in a request and appears in the response. See [[Reflected-XSS]].
- Stored XSS: the payload is saved and appears later to other users. See [[Stored-XSS]].
- DOM-based XSS: the bug is in client-side code that writes data into a dangerous sink. See [[DOM-Based-XSS]].

A fourth concept, mutation XSS, concerns changes that the browser's parser makes to HTML. See [[Mutation-XSS-Concepts]]. All families share one root cause: data is written into a code context.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test XSS against any system you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 How the browser parses a page

The server sends HTML text. The browser tokenises it into tags, attributes, and text. It builds a document object model, often shortened to DOM. The DOM is a tree of objects that script can change. Script can also create new elements and set attributes.

An injection occurs when data is placed where the parser expects markup. A value containing an opening tag can create an element. A value containing quotes can break out of an attribute. A value in a script block can become code. The parser has no concept of where the value came from.

### 2.2 Contexts

The correct defence depends on where the value is written. This place is called the context.

| Context | Risk | Correct defence |
|---|---|---|
| HTML text | A tag can be opened | HTML entity encoding |
| Attribute value | Attribute can be escaped | Attribute encoding and quotes |
| Script block | Code can be injected | Avoid, or JSON encode safely |
| URL attribute | Scheme can be changed | URL validation and encoding |
| CSS value | Style or expression injection | Avoid user data in CSS |

Using the wrong encoding leaves a gap. This is the subject of [[Context-Sensitive-Output-Encoding]].

The same value can move between contexts. A comment stored in a database may be shown in a table cell, in a title attribute, and in a confirmation email. Each output needs its own encoding. Encode once per output, not once at input. This rule is the most common source of mistakes in real applications.

### 2.3 Request and response flow

The attacker sends a value. The application writes it into a page. The browser parses the page and executes the injected code.

```mermaid
flowchart TD
    A["Attacker sends value"] --> B["Application stores or reflects value"]
    B --> C["Value written into response"]
    C --> D["Browser parses HTML"]
    D --> E["Attacker code becomes script"]
    E --> F["Script runs in victim session"]
    B -. "Injection point" .-> G["Missing context encoding"]
    G --> D
```

The injection point is the output step. Input validation alone cannot fix it. The same value can be safe in one context and dangerous in another.

### 2.4 Sources and sinks

A source is where untrusted data enters client-side code. Examples include the URL, cookies, and message events. A sink is an API that treats data as code or markup. Examples include `innerHTML` and `eval`. A DOM-based flaw exists when data flows from a source to a sink. See [[DOM-Sinks]] and [[Dangerous-JavaScript-APIs]].

Tracing a flow means following the value through variables and function calls. A value may pass through several helpers before reaching a sink. A sanitizer may be applied on one path but not another. Code review should ask whether every path from source to sink is protected. Automated taint analysis can help.

Sources are not limited to the URL. A value from local storage, a postMessage event, or a third-party script can be untrusted. Treat any data that crosses a boundary as untrusted. This includes data from your own server if it originated from a user.

### 2.5 Vulnerable and secure examples

The Flask example shows a reflected value written into a page.

```python
# Label: deliberately vulnerable Flask template usage, lab use only.
from flask import Flask, request
from markupsafe import Markup

app = Flask(__name__)

@app.route("/welcome-vulnerable")
def welcome_vulnerable():
    name = request.args.get("name", "")
    # Mistake: Markup tells Jinja2 to skip escaping.
    return "<h1>Welcome " + Markup(name) + "</h1>"

# Label: secure Flask rendering with autoescaping.
@app.route("/welcome-safe")
def welcome_safe():
    name = request.args.get("name", "")
    from markupsafe import escape
    return "<h1>Welcome " + str(escape(name)) + "</h1>"
```

The vulnerable version marks the value as safe HTML. The secure version escapes it. In a real application, use a template file and let Jinja2 autoescape by default.

The JavaScript example shows a DOM sink.

```javascript
// Label: deliberately vulnerable DOM write, lab use only.
const name = new URLSearchParams(location.search).get("name");
document.getElementById("greeting").innerHTML = "Hello " + name;

// Label: safe DOM write using textContent.
const safeName = new URLSearchParams(location.search).get("name") || "";
document.getElementById("greeting").textContent = "Hello " + safeName;
```

`innerHTML` parses its value as HTML. `textContent` writes text only. This one API change removes the sink.

### 2.6 Node.js and Express example

An Express handler that builds HTML by string concatenation is vulnerable.

```javascript
// Label: deliberately vulnerable Express HTML build, lab use only.
app.get("/profile-vulnerable", (req, res) => {
  res.send("<div>Hello " + req.query.name + "</div>");
});

// Label: secure Express output using a template with escaping.
app.get("/profile-safe", (req, res) => {
  const name = String(req.query.name || "");
  // A template engine escapes values in HTML text context.
  res.send(renderProfileTemplate({ name: name }));
});
```

Use a maintained template engine and avoid disabling escaping. Print the value in a text context.

## 3. Security analysis

### 3.1 Root cause

The root cause is placing untrusted data into a code context without correct encoding. The context determines the encoding. A single universal escape does not exist.

### 3.2 Affected component

The affected component is the output layer. This includes server-side templates, client-side rendering, and any code that builds markup. APIs that return JSON are less exposed when the client inserts values with text APIs.

### 3.3 Prerequisites

The attacker needs input that is reflected or stored and later rendered. The victim must load the affected page. For stored XSS, no direct link to the victim is needed. For reflected XSS, the victim usually follows a crafted link.

### 3.4 Impact

The impact includes session theft, account takeover, defacement, phishing, and unauthorized actions. Script can read page data and send it to an attacker. It can make requests to the site with the victim's credentials. It can also chain with CSRF defences by reading tokens from the page.

### 3.5 Detection

Static analysis finds unsafe sinks and disabled escaping. Code review finds string-built HTML. Dynamic testing sends a harmless marker and checks whether it appears as text or as markup. Browser developer tools show the DOM after parsing.

> [!note]+ Illustrative marker
>
> Lab tests use a harmless marker string, never a real payload against a real system.

## 4. Prevention and mitigation

### 4.1 Primary control

Encode output for the context where it is written. Prefer template engines with autoescaping. In the browser, prefer `textContent` over `innerHTML`. Avoid placing data in script or CSS contexts.

### 4.2 Secondary controls

- Use a Content Security Policy to limit script execution. See [[XSS-Defense-with-CSP]].
- Use Trusted Types to block dangerous DOM sinks. See [[Trusted-Types-and-Sanitization]].
- Set cookies with HttpOnly so script cannot read them.
- Sanitize HTML when rich text is genuinely required.
- Keep frameworks patched.

### 4.3 Common mistakes

A common mistake is to encode on input. Encoding too early can double-encode and break display. It also fails when the same data is used in a different context. Encode at the output boundary. Another mistake is to trust data from the database. Stored data is still untrusted when it is rendered.

A third mistake is to rely on a blacklist of tags. A browser parser accepts many variations. A fourth is to strip script tags but leave event handler attributes. A fifth is to use a sanitiser that allows a tag with a dangerous attribute. Prefer encoding for plain text and a trusted sanitiser only for rich text.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a Flask app on `127.0.0.1` with a dummy template. Use a browser pointed at the loopback address. Use harmless marker strings. Record framework versions.

```python
# Label: local lab demonstration call.
print(welcome_safe(name="dummy"))
```

Expected illustrative output:

```html
<h1>Welcome dummy</h1>
```

This output is illustrative. It was not captured from a live service.

### 5.2 Testing the output boundary

In your own lab, pass a value containing an angle bracket to both handlers. Inspect the page source. The vulnerable handler should create markup. The secure handler should show escaped text. Record the difference.

### 5.3 Verification checklist

1. Confirm autoescaping is on in templates.
2. Confirm no `Markup` or `safe` filter bypasses it.
3. Confirm client code uses `textContent` for text.
4. Confirm a CSP is present.
5. Confirm cookies are HttpOnly.

### 5.4 Recording evidence

Record the framework version and the exact output context you tested. Note the marker string and whether it was escaped. State that page output is illustrative if you did not capture it. A clear record helps when you write a remediation report.

### 5.5 Troubleshooting the lab

- If escaped text shows entities, check for double encoding.
- If markup still appears, check for a `safe` filter.
- If the browser caches the page, disable cache in developer tools.

## 6. Advanced topics

### 6.1 Sanitization

When an application must accept rich text, use a well-maintained sanitizer. A sanitizer removes dangerous tags and attributes. It is harder than encoding and more error prone. Avoid it unless the feature requires it. See [[Trusted-Types-and-Sanitization]].

### 6.2 Framework escaping

Modern frameworks escape by default. The risk appears when a developer opts out. Search for `safe`, `raw`, `dangerouslySetInnerHTML`, and `v-html`. Each of these disables a protection.

### 6.3 Relationship to other vulnerabilities

Stored XSS can be used to steal CSRF tokens. See [[CSRF-Fundamentals]]. XSS can also lead to SSRF-like effects when script makes requests from the victim's browser, but the trust context is different. Read [[Browser-Cookie-Behavior-CSRF]] for cookie behaviour.

### 6.4 Secure development practices

Add template linting. Add tests that pass marker strings to every render path. Use a CSP in report-only mode first, then enforce it. Train reviewers to identify output contexts.

### 6.5 Defense in depth summary

Context-aware encoding is the primary control. CSP and Trusted Types limit damage. HttpOnly cookies reduce session theft. Only encoding at the output boundary removes the root cause.

### 6.6 Browser parsing and the DOM

The browser receives HTML bytes and decodes them into characters. It tokenises the characters into tags, attribute names, attribute values, and text. It builds a tree. Tags become elements. Text becomes text nodes. The DOM is that tree exposed to script.

An injected value is dangerous when it changes the token stream. A less-than sign can start a tag. A quote can end an attribute. An ampersand can start a character reference. Encoding replaces these characters with entity references so the parser treats them as text. The browser converts them back after parsing, so the user sees the original characters.

The DOM can also be changed after parsing. Script can set `innerHTML`, which invokes the parser again on the new string. This is a second parsing moment and a common source of DOM XSS. Setting `textContent` does not invoke the parser.

### 6.7 Encoding rules by context

HTML text context requires encoding of the five significant characters. Attribute context needs the same encoding plus careful quoting. URL context requires percent encoding and scheme validation. JavaScript context requires careful JSON encoding and is best avoided. CSS context requires strict allowlists.

A single encoder cannot serve all contexts. A value encoded for HTML text may still be dangerous in a URL attribute. For example, a `javascript:` scheme is unaffected by HTML entity encoding. This is why a library that understands context is valuable. OWASP publishes detailed rules for each context.

### 6.8 Session impact in detail

Script running on a page can access `document.cookie` unless the cookie is HttpOnly. It can read local storage and session storage. It can read elements that contain CSRF tokens. It can make requests with `fetch` and include credentials. All of these are reasons XSS is often treated as a severe finding.

HttpOnly cookies reduce one path. They do not stop script from making requests. The browser attaches the cookie automatically. A CSP can limit where script sends data. Trusted Types can block the sinks that create script. Combine controls.

### 6.9 Testing matrix

Use a small matrix when testing your own render paths.

| Context | Input | Expected secure result |
|---|---|---|
| HTML text | Angle bracket marker | Escaped text |
| Attribute | Quote marker | Escaped inside attribute |
| URL attribute | Scheme marker | Rejected or encoded |
| Script block | Expression marker | Not evaluated |
| Client sink | Markup marker | Rendered as text |

Record the page source and the DOM after parsing. A secure handler never creates an element from the marker.

### 6.10 Incident response considerations

When XSS is reported, find the output path first. Identify where the value is stored or reflected. Check every place that renders it. Fix the encoding at the output boundary. Then review the DOM sinks in client code. Add a CSP to limit impact while the fix is deployed. Preserve the page and the request as evidence.

## 7. Summary

XSS turns data into code in the browser. The three families differ in how the data reaches the page. The root cause is always a missing context-aware encoding step. Use autoescaping, safe DOM APIs, CSP, and HttpOnly cookies. Test only in a local lab.

XSS appears across several categories of the OWASP Top 10 2025 because it can enable access control and session flaws. Read [[OWASP-Top-10-2025-Overview]] for the category mapping. The detailed families follow in [[Reflected-XSS]], [[Stored-XSS]], and [[DOM-Based-XSS]].

> [!important]+ Key takeaway
>
> Encode at the output boundary for the exact context. Input validation is not an XSS fix.

## 8. Operational Notes

### 8.1 Output inventory

List every place where a request value is written into a page. Include templates, client render functions, and error pages. A single missed output point can expose the whole application. Review the list after each release.

### 8.2 Browser testing

Test in a real browser. Inspect both the page source and the DOM after script runs. Some injections appear only after client code executes. Developer tools show the final tree. A static scanner cannot see that stage.

### 8.3 Incident response

An XSS report needs a fast response. Identify the output path. Disable the affected feature if needed. Add encoding at the boundary. Deploy a Content Security Policy as a bridge. Preserve the page and the request as evidence.

## 9. Review and Response

### 9.1 Code review questions

Ask these questions at every review. Does the response write a request value? Which context does it land in? Does the framework escape that context by default? Has anyone disabled escaping with a safe filter? Does client code later write the value into a markup sink? A short list of questions catches most defects. It is easier to apply than a long checklist.

### 9.2 Defence responsibilities

Server developers own output encoding for rendered pages. Client developers own sink selection for browser code. Security engineers own the Content Security Policy and Trusted Types configuration. Everyone owns incident response. A defect in any area can defeat the others. Define the ownership clearly in the team.

### 9.3 Response sequence

When a report arrives, reproduce it in a lab first. Identify the exact output context. Apply encoding at that point. Remove any safe-mark call. Add a regression test. Deploy the fix. Add or tighten a Content Security Policy while the fix rolls out. Review similar output paths across the codebase. Close the finding only after the test passes.

### 9.4 Common misunderstandings

A firewall does not fix XSS. A web application firewall can match known payloads but varies in coverage. The browser does not filter arbitrary script. Browser filters are partial and differ by vendor. A Content Security Policy is not a fix. It limits damage. Only correct handling of data at the output boundary removes the root cause.

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Cross Site Scripting](https://owasp.org/www-community/attacks/xss/) — OWASP. Version: current. Accessed 2026-11-26.
- [MDN: Cross-site scripting](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting) — Mozilla. Version: current. Accessed 2026-11-26.
- [PortSwigger Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Django templates: automatic HTML escaping](https://docs.djangoproject.com/en/5.1/ref/templates/language/#automatic-html-escaping) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
