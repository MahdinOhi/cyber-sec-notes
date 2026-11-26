---
title: DOM-Based XSS
aliases:
  - DOM XSS
  - Client-Side XSS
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

# DOM-Based XSS

> [!info]+ Key idea
>
> DOM-based XSS happens when client-side JavaScript reads untrusted data and writes it into a dangerous browser API. The server may never see the payload. The fix is to use safe DOM APIs such as `textContent` and to avoid dangerous sinks.

## 1. Fundamentals

DOM-based XSS is a flaw in client-side code. The browser receives a page. JavaScript in that page reads data from a source such as the URL fragment. It writes the data into a sink such as `innerHTML`. The browser parses the value as markup and executes code.

The distinctive feature is where the flaw lives. In [[Reflected-XSS]] and [[Stored-XSS]], the server writes the value into HTML. In DOM-based XSS, the server may send a perfectly safe page. The browser creates the dangerous output later.

The DOM, or document object model, is the tree of objects that represents the page. Script can read and change it. A sink is an API that interprets a string as code or markup. See [[DOM-Sinks]].

### 1.1 Comparison with server-side XSS

| Property | Server-side XSS | DOM-based XSS |
|---|---|---|
| Where output is created | Server template | Client script |
| Visible in response body | Yes | Often no |
| Visible in server logs | Often yes | Often no |
| Primary fix | Output encoding | Safe DOM APIs |

Both families can appear in the same application. A complete review covers both.

### 1.2 Why the server may not see it

A URL fragment, the part after the hash sign, is not sent to the server. Client-side code can read it with `location.hash`. If that value reaches a sink, injection occurs entirely in the browser. A web application firewall on the server sees nothing. This is why server-side scanning can miss DOM XSS.

### 1.3 A short history

DOM-based XSS was identified in the mid-2000s. Researchers showed that script could create a vulnerability without any server involvement. The discovery changed how testers approached web applications. Browser developer tools became essential because the flaw appears only after script runs.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test DOM behaviour on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Sources

A source is a property that can contain attacker-controlled data. Source is a term of art in taint analysis. A tainted value is one that may have been influenced by an attacker. Taint tracking follows such values through the program.

- `location.hash` and `location.search` from the URL.
- `document.referrer` from the previous page.
- `document.cookie` values.
- Messages received through `postMessage`.
- Local storage and session storage.
- Values read from the DOM that came from a request.

Any value crossing a boundary is a candidate source. Treat third-party data as a source too.

### 2.2 Sinks

A sink is an API that gives a string special meaning.

- `innerHTML` and `outerHTML` parse markup.
- `insertAdjacentHTML` parses markup.
- `eval` and `Function` execute script.
- `setTimeout` and `setInterval` execute a string argument.
- `document.write` writes markup into the document.
- `location` assignment can navigate to a URL.

See [[Dangerous-JavaScript-APIs]] for details. See [[DOM-Sinks]] for a fuller list.

### 2.3 Request and response flow

The attacker crafts a URL. The victim opens it. The server sends a static page. Script reads the source and writes to the sink. The browser executes the result.

```mermaid
flowchart TD
    A["Attacker crafts URL with value"] --> B["Victim opens page"]
    B --> C["Server sends static page"]
    C --> D["Client script reads source"]
    D --> E["Value passed to sink"]
    E --> F["Browser parses and executes"]
    D -. "Injection point" .-> G["Unsafe sink"]
    G --> F
```

The injection point is the sink. The server never sees the value in some cases.

### 2.4 Vulnerable and secure code

```javascript
// Label: deliberately vulnerable DOM write, lab use only.
const param = new URLSearchParams(location.search).get("q");
document.getElementById("output").innerHTML = "Search: " + param;

// Label: secure DOM write using textContent.
const safeParam = new URLSearchParams(location.search).get("q") || "";
document.getElementById("output").textContent = "Search: " + safeParam;
```

`innerHTML` invokes the HTML parser. `textContent` writes a text node. The safe version cannot create an element. This one-line change removes the sink.

The `URLSearchParams` constructor parses the query string. It returns decoded values. Decoding happens before the value reaches the sink. This is why output encoding cannot be applied by the server here. The value is assembled in the browser at run time.

The empty-string fallback handles a missing parameter. It also converts `null` into a safe value. A `null` written into `textContent` would become the text "null". The fallback avoids that.

```javascript
// Label: deliberately vulnerable use of a URL source, lab use only.
const frag = location.hash.slice(1);
document.write("<div>" + frag + "</div>");

// Label: secure use of the same source.
const safeFrag = location.hash.slice(1);
document.getElementById("output").textContent = safeFrag;
```

`document.write` injects markup into the document stream. Avoid it. Write into an existing element with `textContent`.

`document.write` has another problem. If it runs after the document has finished loading, it can wipe the existing page. This makes it both a security and a reliability risk. Modern applications have no need for it.

### 2.5 A React example

React escapes values inserted with braces by default. The risk appears when a developer opts out.

```javascript
// Label: deliberately vulnerable React pattern, lab use only.
function VulnerableGreeting({ name }) {
  return <div dangerouslySetInnerHTML={{ __html: "Hello " + name }} />;
}

// Label: secure React pattern using default escaping.
function SafeGreeting({ name }) {
  return <div>Hello {name}</div>;
}
```

The name `dangerouslySetInnerHTML` is a warning. Avoid it for user data. The secure version uses JSX text interpolation, which escapes the value.

React escapes text and attribute values by default. It does not sanitize HTML passed to the dangerous prop. A developer who wants rich text must use a sanitiser explicitly. Framework defaults are helpful but not absolute. Review every opt-out.

The Vue example follows the same rule. Interpolation with double braces escapes. The `v-html` directive writes raw HTML. Avoid it for untrusted content.

### 2.6 A Vue example

Vue escapes interpolated values. The `v-html` directive disables that protection.

```html
<!-- Label: deliberately vulnerable Vue binding, lab use only. -->
<div v-html="userContent"></div>

<!-- Label: secure Vue binding using interpolation. -->
<div>{{ userContent }}</div>
```

Avoid `v-html` for untrusted content.

## 3. Security analysis

### 3.1 Root cause

The root cause is passing untrusted data to an API that interprets it as code or markup. The fix is to choose an API that treats the value as data.

### 3.2 Affected component

The affected component is client-side JavaScript. Single-page applications are common. Legacy jQuery code is also common because it uses `html()` as a sink.

### 3.3 Prerequisites

The attacker needs a source they can influence and a path to a sink. The victim must load the vulnerable page. No server-side storage is required.

### 3.4 Impact

The impact matches other XSS families. Script runs in the victim's session. It can read page data, call APIs, and change the document. It can read tokens from the DOM.

A DOM flaw can be harder to detect in production because it leaves no trace on the server. A web application firewall cannot see a fragment. Investigators must rely on browser telemetry and endpoint logs. This asymmetry is a reason to prioritise client-side review.

A secondary impact is supply chain risk. A third-party script with a sink can turn a benign page into a vulnerable one. The flaw appears in your users' browsers under your domain. Responsibility still falls on the site owner.

### 3.5 Detection

Code review traces flows from sources to sinks. Static analysis tools can do taint tracking. Dynamic testing uses a browser and inspects the DOM after script runs. Server-side scanners may miss the flaw entirely.

## 4. Prevention and mitigation

### 4.1 Primary control

Use safe DOM APIs. Prefer `textContent`, `createTextNode`, and framework interpolation. Avoid `innerHTML`, `document.write`, and string-based execution.

### 4.2 Sanitization

When markup is required, sanitize with a trusted library such as DOMPurify. Sanitization is a second choice because it is harder than using a text API. See [[Trusted-Types-and-Sanitization]].

### 4.3 Secondary controls

- Use a Content Security Policy.
- Enable Trusted Types.
- Avoid storing raw markup.
- Review third-party scripts.
- Keep libraries patched.

### 4.4 Common mistakes

A common mistake is to rely on server-side escaping for a value written by client script. The server never wrote it. Another is to assume a fragment is harmless because the server does not see it. The browser still sees it.

A third mistake is to sanitize a value and then later modify it. A sanitiser may allow a string that becomes dangerous after a code transformation. A fourth is to use a template string with `innerHTML`. Template strings make concatenation look clean but change nothing about the risk. A fifth is to trust a value from local storage. Storage can be poisoned by an earlier flaw.

## 5. Practical implementation in the lab

### 5.1 Environment

Create a static HTML page served from `127.0.0.1`. Include both handlers in script tags. Open it in a local browser with developer tools.

```html
<!-- Label: local lab page skeleton. -->
<input id="entry" />
<button onclick="test()">Test</button>
<div id="output"></div>
```

This markup provides an input field and an output element. Use it only in the local lab.

### 5.2 Testing the sink

In your own lab, type a harmless marker containing an angle bracket into the input. Call both handlers. Inspect the page source and the DOM. The vulnerable handler creates markup. The secure handler shows text. Record both.

### 5.3 Verification checklist

1. Confirm no source flows into `innerHTML` or `document.write`.
2. Confirm text APIs are used for text.
3. Confirm a CSP is present.
4. Confirm Trusted Types are enabled where supported.

### 5.4 Recording evidence

Record the browser and version. Note the exact source you used and the sink you observed. State that any DOM output is illustrative if you did not capture it. Include a screenshot description if useful. A precise record helps a reviewer reproduce the test.

### 5.5 Troubleshooting the lab

- If markup appears in both handlers, check which function is called.
- If the page is cached, disable cache in developer tools.
- If the fragment is empty, check the URL construction.

## 6. Advanced topics

### 6.1 Framework defaults

Modern frameworks escape by default. The risk comes from escape hatches. Search for `dangerouslySetInnerHTML`, `v-html`, `html()`, and `bypassSecurityTrustHtml`. Each opts out of a protection. A code review checklist should include them.

### 6.2 Third-party scripts

An analytics script or a tag manager can introduce sinks. Review the code that runs on your pages, not just your own source. A compromised third-party script can create a DOM XSS flaw without changing your code. Limit the number of third parties and use SRI where possible.

### 6.3 Relationship to other XSS families

A DOM flaw can also be reflected if the value comes from the query string. It can be stored if the value comes from a database response. The classification describes where the output happens, not where the value came from. See [[XSS-Overview]].

### 6.4 Secure development practices

Add a lint rule for dangerous sinks. Use Trusted Types in a browser that supports them. Write tests that pass marker strings to client render functions. Train reviewers to trace sources to sinks.

### 6.5 Defense in depth summary

Safe DOM APIs are the primary control. CSP and Trusted Types limit impact. Only replacing the sink removes the root cause.

DOM-based XSS is part of the XSS family in the OWASP Top 10 2025. See [[XSS-Overview]] for the family view. The sink catalogue is in [[DOM-Sinks]], and the API catalogue is in [[Dangerous-JavaScript-APIs]]. Output rules are in [[Context-Sensitive-Output-Encoding]].

### 6.6 Source-to-sink tracing in practice

Tracing starts at the sink. Open the browser developer tools and search the loaded scripts for dangerous APIs. For each sink, follow the value backwards. It may pass through several functions. It may be stored in a variable or an object property. Continue until you reach a source. If you reach a source that an attacker can control, you have a candidate flaw.

Then confirm that no sanitizer sits on the path. A sanitizer may be applied in one branch only. A value may take a different route on a different page. Check every branch. Automated taint analysis can help but is not complete. Manual review remains the standard.

### 6.7 The fragment in detail

A URL fragment begins with a hash sign. The browser does not send it to the server. Single-page applications use it for client-side routing. An attacker can place arbitrary text there. Script that reads `location.hash` and writes it to a sink creates a pure client-side flaw.

The fragment is often overlooked in security reviews because it never appears in server logs. Testers must include it in their checks. Developer tools show the final DOM, which reveals the result. A static page can still be vulnerable.

### 6.8 postMessage and cross-origin data

The `postMessage` API lets frames exchange messages. A handler that accepts a message and writes a field into the DOM can be attacked. Always validate the origin of the message. Use a strict allowlist of expected origins. Validate the shape of the data. Then write it with a safe API.

A message handler that accepts any origin is dangerous. An attacker can embed your page in a frame and send a message. The handler then processes attacker data. Origin checks reduce the source set but do not replace safe sinks.

### 6.9 Detection engineering

Add client-side tests that pass marker strings to every render function. Run them in a real browser so that parsing behaviour is realistic. Inspect the DOM, not just the source string. Use a Content Security Policy in report-only mode to collect violation reports. A report that shows an inline script from a marker is strong evidence.

### 6.10 Testing matrix

Use a small matrix when testing your own client code.

| Source | Sink | Expected secure result |
|---|---|---|
| Query string | innerHTML | Not used, textContent instead |
| Fragment | document.write | Not used |
| postMessage | innerHTML | Origin checked, text API used |
| Local storage | eval | Not used |
| DOM value | html() | Not used |

Record the DOM after each test. A secure result never creates an element from the marker.

### 6.11 Remediation workflow

Find the sink and replace it with a safe API. If markup is required, add a trusted sanitizer. Add a regression test that passes a marker through the source. Enable Trusted Types where the browser supports them. Deploy a CSP to limit impact. Review the rest of the client code for the same sink.

## 7. Summary

DOM-based XSS is created in the browser by client-side code. The server may never see the payload. Replace dangerous sinks with text APIs. Sanitize only when markup is required. Test only in a local lab.

> [!important]+ Key takeaway
>
> Trace every value from a source to a sink. If the sink parses markup or executes code, replace it.

## 8. Operational Notes

### 8.1 Sink search

Search the client bundle for dangerous APIs. A build step can hide them in a library. Review the libraries you load. A third-party script with a sink becomes your flaw. Limit the number of third parties.

### 8.2 Developer tools workflow

Open the page with a harmless marker in the URL. Inspect the final DOM. Follow the value through script if needed. Confirm whether a text API or a markup API was used. This workflow finds client-side flaws that server scanners miss.

### 8.3 Lab evidence

Record the browser version, the source, and the sink. State that DOM output is illustrative if you did not capture it. Note any Content Security Policy reports.

## 9. Review and Response

### 9.1 Review workflow

Start with a list of sources. Then list sinks. Connect them through code. Follow each value through helpers and callbacks. Mark the point where a transformation occurs. Decide whether that transformation removes the danger. A value that passes through string concatenation is still dangerous. A value written with a text API is safe.

### 9.2 Framework defaults

Modern frameworks escape interpolated values. The risk comes from opt-out APIs. Search for each opt-out by name. Review the surrounding code. Ask why raw HTML was needed. If the feature only displays text, replace the opt-out with interpolation.

### 9.3 Response sequence

Replace the sink with a safe API. If markup is required, add a sanitiser. Add a browser test that passes a marker through the source. Enable Trusted Types to catch future sink writes. Deploy a Content Security Policy. Review other sources that reach the same sink.

### 9.4 Residual risk

A fragment never reaches the server, so server logs cannot help. Browser telemetry and error reports are the main evidence. Keep client-side tests in the build. A regression that reintroduces a sink should fail before release.

## 9. Deployment Checklist

1. Confirm client code uses text APIs for all dynamic text.
2. Confirm no request value is written to an HTML parsing sink.
3. Confirm no string is passed to a code execution sink.
4. Confirm timers receive function references rather than strings.
5. Confirm navigation targets are built with a URL object and checked.
6. Confirm postMessage handlers validate the origin of every message.
7. Confirm message data is validated before use.
8. Confirm values from local storage are treated as untrusted sources.
9. Confirm framework escape hatches are absent or documented.
10. Confirm third-party scripts are reviewed for dangerous sinks.
11. Confirm Trusted Types run in report-only mode before enforcement.
12. Confirm violation reports are collected and triaged.
13. Confirm a browser-based test passes a marker through every source.
14. Confirm the test inspects the final DOM after script execution.
15. Confirm the lab records the browser version and the source and sink.
16. Confirm a Content Security Policy limits script execution.
17. Confirm a fallback path exists for browsers without Trusted Types.
18. Confirm any remaining sink has a documented and reviewed reason.

## References

- [OWASP DOM Based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) — PortSwigger. Version: current. Accessed 2026-11-26.
- [MDN: Element.innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) — Mozilla. Version: current. Accessed 2026-11-26.
- [MDN: Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) — Mozilla. Version: current. Accessed 2026-11-26.
- [React: dangerouslySetInnerHTML](https://react.dev/reference/react-dom/components/common#dangerouslysetting-the-inner-html) — React team. Version: current. Accessed 2026-11-26.
- [Vue: v-html directive](https://vuejs.org/api/built-in-directives.html#v-html) — Vue team. Version: current. Accessed 2026-11-26.
