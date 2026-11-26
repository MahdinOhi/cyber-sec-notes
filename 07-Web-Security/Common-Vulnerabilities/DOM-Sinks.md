---
title: DOM Sinks
aliases:
  - DOM XSS Sinks
  - Dangerous DOM Sinks
tags:
  - web-security
  - xss
  - dom
  - javascript
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# DOM Sinks

> [!info]+ Key idea
>
> A DOM sink is a browser API that gives a string special meaning. If untrusted data reaches a sink, it can become markup, code, or a navigation. The fix is to catalog the sinks and replace them with safe APIs.

## 1. Fundamentals

A sink is the destination of untrusted data. In the browser, some APIs interpret their string argument. They parse HTML, execute JavaScript, or navigate to a URL. These are DOM sinks. [[DOM-Based-XSS]] happens when a source flows into one.

The concept is useful because it gives reviewers a finite list to check. Rather than reading every line of client code, start with the sinks. For each sink, trace the value backwards. If it comes from a source, check the protection.

### 1.1 Categories of sinks

Sinks fall into groups.

- Markup sinks parse HTML.
- Execution sinks run script.
- Navigation sinks change the page URL.
- Storage sinks write content that is later rendered.
- Message sinks send data to other frames or workers.

Each group needs a different safe alternative. See [[Dangerous-JavaScript-APIs]] for the language-level view.

### 1.2 Why a sink list is useful

A source list can be long. A URL, a header, a cookie, a message, and a storage value are all sources. A sink list is shorter. Most applications use only a handful of dangerous APIs. Reviewing those first gives good coverage with less effort.

The list approach has a limit. A value can pass through a helper that hides the sink. A library may wrap `innerHTML` in a method with a benign name. Review the libraries you use, not only your own source.

### 1.3 Safe by default

Safe APIs treat data as data. `textContent` creates a text node. `createElement` creates an element with a fixed tag name. `setAttribute` sets a value without parsing markup. These APIs cannot create new syntax from a string. This is why they are the default choice.

### 1.4 A short history

DOM sinks were catalogued after researchers found client-side XSS. Security projects published lists of dangerous APIs. Browser vendors added protections such as Trusted Types for a subset of sinks. The list remains the basis of client-side review.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test sinks on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Markup sinks

The `innerHTML` property parses its value as HTML. The `outerHTML` property does the same for the element itself. `insertAdjacentHTML` inserts parsed markup at a position. `document.write` writes into the document stream. jQuery's `html()` method sets `innerHTML`.

The safe alternatives are `textContent`, `createTextNode`, and DOM creation methods. When markup is required, sanitize with a trusted library.

Setting `textContent` removes any existing children and creates a single text node. It does not invoke the HTML parser. Setting `createTextNode` builds a node that can be appended. Both are safe for any string. This makes them the default choice for dynamic text.

Markup sinks are dangerous even when the value looks harmless. An attribute can carry an event handler. A tag can load a resource. The parser interprets everything. That is why a sanitiser must model the parser.

### 2.2 Execution sinks

`eval` executes a string as JavaScript. The `Function` constructor compiles a string. `setTimeout` and `setInterval` execute a string argument when given one. These sinks should never receive untrusted data. Use functions and data structures instead of generated code.

### 2.3 Navigation sinks

Assigning to `location.href` or calling `window.open` with untrusted data can navigate to a script scheme. Validate the scheme with an allowlist. Use URL construction APIs and check the protocol.

### 2.4 Storage and message sinks

Writing a value into local storage is not dangerous by itself. It becomes dangerous when the value is later read and sent to a markup sink. Treat stored values as sources. A `postMessage` call sends data to another frame. Validate the target origin and the data shape.

### 2.5 Request and response flow

The attacker controls a source. Script moves the value to a sink. The browser interprets it.

```mermaid
flowchart TD
    A["Source such as location.search"] --> B["Variable or function"]
    B --> C["Sink such as innerHTML"]
    C --> D["Browser parses or executes"]
    B -. "Review point" .-> E["Is there a safe transformation?"]
    E -- "No" --> C
```

The review point is the path between source and sink. A safe transformation breaks the path.

### 2.6 Vulnerable and secure code

```javascript
// Label: deliberately vulnerable markup sinks, lab use only.
const q = new URLSearchParams(location.search).get("q");
document.getElementById("a").innerHTML = q;
document.getElementById("b").insertAdjacentHTML("beforeend", q);

// Label: secure replacements using text APIs.
const safeQ = new URLSearchParams(location.search).get("q") || "";
document.getElementById("a").textContent = safeQ;
document.getElementById("b").appendChild(document.createTextNode(safeQ));
```

```javascript
// Label: deliberately vulnerable execution sink, lab use only.
const expr = new URLSearchParams(location.search).get("expr");
setTimeout(expr, 100);

// Label: secure replacement using a function reference.
const label = new URLSearchParams(location.search).get("label") || "";
setTimeout(() => console.log(label), 100);
```

The safe `setTimeout` passes a function. The value is data inside the function. It is never compiled as code.

```javascript
// Label: deliberately vulnerable navigation sink, lab use only.
const target = new URLSearchParams(location.search).get("next");
location.href = target;

// Label: secure navigation with scheme validation.
const input = new URLSearchParams(location.search).get("next") || "";
const url = new URL(input, location.origin);
if (url.origin !== location.origin) throw new Error("external navigation rejected");
location.href = url.href;
```

The safe version restricts navigation to the same origin. This is a strong allowlist for internal links.

The `URL` constructor resolves a relative value against the current origin. The origin check then rejects an absolute external URL. A scheme such as `javascript:` produces an origin of "null". The check rejects it. This pattern is simpler than a list of forbidden schemes.

A navigation sink can also appear in a form action. Validate it the same way. An attacker who can change a form action can send credentials elsewhere.

### 2.7 A jQuery example

```javascript
// Label: deliberately vulnerable jQuery sink, lab use only.
$("#output").html(value);

// Label: secure jQuery replacement.
$("#output").text(value);
```

The `text` method writes text. It does not parse markup.

## 3. Security analysis

### 3.1 Root cause

The root cause is an interpreter API receiving attacker data. The sink is where interpretation happens.

### 3.2 Affected component

The affected component is client-side JavaScript. Legacy applications and jQuery-heavy code are common. Single-page frameworks provide safe defaults but have escape hatches.

### 3.3 Prerequisites

The attacker needs a source they control and a path to a sink. The victim must load the page.

### 3.4 Impact

The impact is XSS. Markup sinks can become script sinks. Execution sinks run code directly. Navigation sinks can load a hostile page.

A navigation sink can be used for phishing. The attacker sends the victim to a page that looks like the real site. The address bar may show a similar host. A scheme check helps only when the application controls the destination. An open redirect on a trusted domain makes the attack more convincing.

An execution sink can expose server data. Script running in the page can call APIs with the victim's credentials. It can read tokens from the DOM. The browser treats those requests as legitimate.

### 3.5 Detection

Search the codebase for sink names. Trace each usage backwards. Static analysis can automate part of this. Browser testing confirms the final DOM.

## 4. Prevention and mitigation

### 4.1 Primary control

Replace sinks with safe APIs. Use `textContent` for text. Use DOM creation methods for elements. Use functions instead of string code. Validate URLs.

### 4.2 Sanitization

When markup is required, use a trusted sanitiser. See [[Trusted-Types-and-Sanitization]]. Sanitization is a second choice.

### 4.3 Secondary controls

- Enable Trusted Types.
- Use a Content Security Policy.
- Review third-party scripts.
- Keep libraries patched.

### 4.4 Common mistakes

A common mistake is to look only at server code. Another is to assume a framework default protects a raw sink. A third is to sanitize a value and then pass it to `eval`. Sanitization does not make code safe.

A fourth mistake is to validate a URL after navigation has started. Validation must happen before the sink. A fifth is to use a denylist of schemes. New schemes and encodings can bypass it. Use an allowlist. A sixth is to trust a value that came from a sanitiser and then change it. Revalidate after any transformation.

## 5. Practical implementation in the lab

### 5.1 Environment

Serve a static HTML page on `127.0.0.1` with the handlers above. Open it in a browser with developer tools. Use dummy markers.

```html
<!-- Label: local lab page skeleton. -->
<div id="a"></div>
<div id="b"></div>
```

This markup provides two containers for the test. Use it only in the local lab.

### 5.2 Testing the sinks

In your own lab, pass a marker with a tag to both handlers. Inspect the DOM. The vulnerable handler creates an element. The secure handler shows text. Record both.

### 5.3 Verification checklist

1. Confirm no markup sink receives request data.
2. Confirm text APIs are used.
3. Confirm execution sinks receive functions.
4. Confirm navigation URLs are validated.

### 5.4 Recording evidence

Record the browser version and the sink you tested. Write down the marker and the resulting DOM. State that output is illustrative if you did not capture it. Note any Trusted Types violation reports. This record supports a later code review.

### 5.5 Troubleshooting the lab

- If markup appears in both handlers, check which function is called.
- If navigation is blocked, check the origin comparison.
- If the page is cached, disable cache.

## 6. Advanced topics

### 6.1 Sink catalogues

Maintain a project list of forbidden APIs. Include `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`, `Function`, string `setTimeout`, and unvalidated navigation. Add framework-specific entries such as `dangerouslySetInnerHTML` and `v-html`.

### 6.2 Reviewing third-party code

Third-party scripts run on your pages with the same privileges as your code. A sink in a library can create a flaw in your application. Review the libraries you load. Check their release history and security advisories. Limit the number of third parties. Use subresource integrity where possible. A compromise in a third-party script becomes an XSS flaw under your domain.

### 6.3 Trusted Types

Trusted Types can block markup sinks at the browser level. A policy must create a trusted value before a sink accepts it. This turns a silent flaw into a visible violation. See [[Trusted-Types-and-Sanitization]].

### 6.4 Relationship to other notes

DOM sinks are the mechanism behind [[DOM-Based-XSS]]. Safe APIs are part of [[Context-Sensitive-Output-Encoding]]. The full XSS family is in [[XSS-Overview]].

### 6.5 Secure development practices

Add lint rules for sinks. Use Trusted Types. Write tests that pass markers to client render functions. Review third-party code.

### 6.6 Defense in depth summary

Safe API replacement is the primary control. Trusted Types and CSP limit damage. Only removing the sink from the data path fixes the flaw.

DOM sinks are part of the XSS family in the OWASP Top 10 2025. See [[XSS-Overview]] for the family view. The mechanism is in [[DOM-Based-XSS]], and the API catalogue is in [[Dangerous-JavaScript-APIs]].

### 6.7 Full sink catalogue with safe replacements

Markup sinks include `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `document.writeln`, and framework methods such as `html()`. Replace them with `textContent`, `createTextNode`, `createElement`, and `appendChild`. When markup is genuinely required, sanitize with a trusted library before the sink.

Execution sinks include `eval`, `Function`, `setTimeout` with a string, `setInterval` with a string, and `execScript` in older browsers. Replace them with function references or data lookups. A common safe pattern is a map from an allowed key to a function. Validate the key against the map.

Passing a function to `setTimeout` is safe because the function is already compiled. The browser does not parse a string. A data value can be captured in a closure. This is the recommended pattern for dynamic delays.

Navigation sinks include `location.href`, `location.assign`, `location.replace`, `window.open`, and form action assignment. Construct a URL object and validate the origin or scheme. Prefer relative paths within the application.

Storage sinks include local storage and session storage writes. They are not dangerous alone but create future sources. Sanitize on read. Message sinks include `postMessage` and worker messaging. Validate the origin and the data shape.

### 6.8 Framework escape hatches

Modern frameworks escape by default. Each has an opt-out. React has `dangerouslySetInnerHTML`. Vue has `v-html`. Angular has `bypassSecurityTrustHtml`. Svelte has `{@html}`. Django has the `safe` filter and `mark_safe`. Jinja2 has the `safe` filter. Each of these should be treated as a sink.

Search for these names in code review. Ask whether the value is trusted. A value from a request is never trusted. A value from a database may be attacker-controlled. A value from a constant written by a developer is trusted.

### 6.9 Taint tracking in practice

Taint tracking follows a value from source to sink. Start at a sink and work backwards. Note each variable and function the value passes through. Look for transformations. Some transformations preserve danger, such as string concatenation. Others remove it, such as encoding or a strict allowlist.

Automated tools can find simple flows. They struggle with complex applications. Manual review of high-value sinks is still required. Prioritise sinks that appear in pages where users are authenticated.

### 6.10 Detection engineering

Add lint rules that flag sink usage. Configure the rule to allow a small set of reviewed cases. Report new uses in code review. Add tests that pass a marker to each client render function. Inspect the DOM in a real browser.

Enable Trusted Types in report-only mode. Violation reports show where a sink received a string. This is a practical way to find sinks in a large application.

### 6.11 Testing matrix

Use a small matrix when testing your own client code.

| Sink | Marker | Expected secure result |
|---|---|---|
| innerHTML | Tag | Not used for request data |
| insertAdjacentHTML | Tag | Not used for request data |
| setTimeout | Expression | Function reference used |
| location.href | Script scheme | Rejected by validation |
| jQuery html | Tag | Replaced with text |

Record the DOM after each test. A secure result never creates an executable element.

### 6.12 Remediation workflow

Find every sink. Replace each with a safe API. Add sanitization only where markup is required. Add regression tests. Enable Trusted Types. Deploy a CSP. Review third-party scripts for the same sinks.

## 7. Summary

A DOM sink interprets a string. Untrusted data reaching a sink becomes XSS. Catalog the sinks and replace them with safe APIs. Validate URLs and avoid generated code. Test only in a local lab.

> [!important]+ Key takeaway
>
> Search for sinks first. If a request value reaches one, trace the path and break it.

## 8. Operational Notes

### 8.1 Forbidden API list

Maintain a project list of forbidden APIs. Include markup sinks, execution sinks, and unvalidated navigation. Add framework escape hatches. Configure a lint rule to fail on new usage. Document any exception.

### 8.2 Trusted Types rollout

Enable Trusted Types in report-only mode. Collect violations from real traffic. Fix the modules with the most violations. Enforce when the count is low. Keep reporting on after enforcement.

### 8.3 Lab evidence

Record the browser version and the sink you tested. Note whether a raw string was accepted. State that output is illustrative if you did not capture it.

## 9. Review and Response

### 9.1 Sink inventory

Maintain an inventory of every sink in the application. Record the file, the API, and the source that reaches it. Mark each as safe or reviewed. The inventory gives reviewers a starting point. It also shows progress as sinks are replaced.

### 9.2 Safe replacement patterns

Text APIs cover most needs. `textContent` replaces `innerHTML`. `createElement` builds a fixed element. `setAttribute` sets a value without parsing. A function reference replaces a string timer. A URL object with an origin check replaces raw navigation. Each replacement is small.

### 9.3 Response sequence

Find the sink. Trace the source. Replace the sink with a safe API. Add a marker test in a browser. Enable Trusted Types. Deploy a Content Security Policy. Search for the same sink elsewhere. Close the finding when all copies are fixed.

### 9.4 Residual risk

A library can hide a sink behind a friendly method name. Review the libraries you load. A third-party script can introduce a sink without changing your code. Limit third parties and use integrity checks. Residual risk often comes from outside your source tree.

## 9. Deployment Checklist

1. Confirm a forbidden API list exists in the project documentation.
2. Confirm the list includes markup, execution, and navigation sinks.
3. Confirm framework escape hatches are included in the list.
4. Confirm a lint rule fails new uses of a sink.
5. Confirm every existing sink has a recorded review result.
6. Confirm text APIs are used for dynamic text.
7. Confirm DOM creation methods are used for elements.
8. Confirm function references are used for timers.
9. Confirm navigation URLs are validated against the current origin.
10. Confirm postMessage handlers validate origin and data shape.
11. Confirm Trusted Types run in report-only mode before enforcement.
12. Confirm violation reports are reviewed and triaged.
13. Confirm a browser test passes a marker to every client render function.
14. Confirm third-party libraries are reviewed for hidden sinks.
15. Confirm subresource integrity is used where possible.
16. Confirm the lab records the browser version and the tested sink.
17. Confirm a Content Security Policy limits execution as a second layer.
18. Confirm any remaining sink has a reviewed and documented reason.

## References

- [OWASP DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger DOM XSS sinks](https://portswigger.net/web-security/cross-site-scripting/dom-based) — PortSwigger. Version: current. Accessed 2026-11-26.
- [MDN: innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) — Mozilla. Version: current. Accessed 2026-11-26.
- [MDN: setTimeout](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout) — Mozilla. Version: current. Accessed 2026-11-26.
- [W3C Trusted Types specification](https://w3c.github.io/trusted-types/dist/spec/) — W3C. Version: current. Accessed 2026-11-26.
- [jQuery: .html() and .text()](https://api.jquery.com/html/) — jQuery project. Version: current. Accessed 2026-11-26.
