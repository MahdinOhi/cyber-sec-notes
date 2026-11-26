---
title: Dangerous JavaScript APIs
aliases:
  - Unsafe JavaScript APIs
  - eval Dangers
tags:
  - web-security
  - xss
  - javascript
  - dom
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Dangerous JavaScript APIs

> [!info]+ Key idea
>
> Some JavaScript APIs treat a string as code or markup. Passing untrusted data to them creates injection flaws. The fix is to use APIs that take data and functions instead of strings.

## 1. Fundamentals

JavaScript gives developers powerful tools. Some of those tools compile strings into code or parse strings into HTML. They are useful in limited cases. They are dangerous when a value from a request reaches them.

This note explains the language-level APIs that create risk. [[DOM-Sinks]] catalogues the browser sinks. The two notes overlap but serve different purposes. This one explains how each API behaves.

### 1.1 Code as data

A program normally treats data as data. An evaluation API crosses that line. It takes a string and runs it. If an attacker controls part of the string, they control part of the program. This is the same trust-boundary failure seen in [[SQL-Injection]] and [[Server-Side-Template-Injection]], but inside the browser.

### 1.2 A short history

`eval` has been part of JavaScript since the beginning. Developers used it for dynamic expressions and JSON parsing before a safe JSON parser existed. Security research showed that it enabled XSS. Modern guidance avoids it. Similarly, `innerHTML` was widely used for rendering before safe DOM APIs became standard.

### 1.3 Comparison of API families

| Family | What it does | Safe replacement |
|---|---|---|
| Evaluation | Compiles code | Function or lookup table |
| Markup | Parses HTML | textContent or createElement |
| Navigation | Changes URL | Validated URL object |
| Messaging | Sends data | Origin check and typed data |

The table is a quick reference. The common theme is that safe APIs take data, not source code.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test these APIs on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 eval and Function

`eval` runs a string in the current scope. It can read and change local variables. The `Function` constructor builds a function from a string. It runs in the global scope. Both compile code at run time.

Both APIs disable many optimisations in a JavaScript engine. The engine cannot know what the string contains. This is a performance cost in addition to the security risk. Avoiding them improves speed as well as safety.

A value containing code can change behaviour. A quote can end a string literal. A semicolon can add a statement. Neither API provides a data channel. Everything in the string is code.

A safe API has a fixed structure. Its parameters are values. A function call passes a function object, not text. A text API creates a text node. The browser never compiles a new program. This distinction is the whole defence.

### 2.2 Timers with strings

`setTimeout` and `setInterval` accept a function or a string. When given a string, they compile it like `eval`. Many developers do not know this. A value passed to a timer can become code. Pass a function instead.

The string form is a historical feature. It was useful before closures were common. There is no reason to use it now. A function can capture any values it needs. The values stay data. The function body stays fixed.

### 2.3 Markup APIs

`innerHTML`, `outerHTML`, and `insertAdjacentHTML` parse HTML. `document.write` writes into the document stream. These APIs create elements and attributes from a string. An attacker can add an event handler. See [[DOM-Sinks]].

The parser invoked by these APIs follows the same rules as the initial page parse. It creates a new tree fragment. Any markup in the string is interpreted. This is why a string that looks like text can become an element.

### 2.4 Request and response flow

A value arrives from a source. Script passes it to a dangerous API. The browser compiles or parses it. Code runs.

```mermaid
flowchart TD
    A["Untrusted value from source"] --> B["String built with concatenation"]
    B --> C["Dangerous API"]
    C --> D["Browser compiles or parses"]
    D --> E["Code executes"]
    B -. "Review point" .-> F["Use a function or text API"]
    F --> G["Value stays data"]
```

The review point is the choice of API. A different API removes the interpretation step.

### 2.5 Vulnerable and secure code

```javascript
// Label: deliberately vulnerable eval usage, lab use only.
const raw = new URLSearchParams(location.search).get("calc");
const result = eval(raw);

// Label: secure replacement using a lookup table.
const key = new URLSearchParams(location.search).get("calc") || "";
const operations = {
  double: (n) => Number(n) * 2,
  square: (n) => Number(n) * Number(n),
};
const operation = operations[key];
const safeResult = operation ? operation(2) : null;
```

The secure version maps a key to a function. The user chooses a key, not code. An unknown key produces no result. This is a common safe pattern.

Look at the `operations` object. Its keys are fixed strings. Its values are functions written by the developer. The user cannot add a key. The `Number` conversion handles a numeric argument safely. If the argument is not a number, the result is `NaN`, which is harmless.

```javascript
// Label: deliberately vulnerable string timer, lab use only.
const delay = new URLSearchParams(location.search).get("msg");
setTimeout("console.log('" + delay + "')", 100);

// Label: secure timer with a function and captured data.
const message = new URLSearchParams(location.search).get("msg") || "";
setTimeout(() => console.log(message), 100);
```

```javascript
// Label: deliberately vulnerable markup rendering, lab use only.
const name = new URLSearchParams(location.search).get("name");
document.getElementById("out").innerHTML = "Hello " + name;

// Label: secure markup rendering with a text node.
const safeName = new URLSearchParams(location.search).get("name") || "";
document.getElementById("out").textContent = "Hello " + safeName;
```

### 2.6 Django and Express context

Server-side code in Django and Express should never emit a script that calls these APIs with request data. Render values into text nodes. If client code needs data, place it in a data attribute. Read it with `dataset`. See [[Context-Sensitive-Output-Encoding]].

## 3. Security analysis

### 3.1 Root cause

The root cause is a string-to-code transformation. An API that compiles or parses a string gives attacker data a path to execution.

### 3.2 Affected component

The affected component is client-side JavaScript. Legacy code and small utilities are common sources. A single call can expose the whole page.

### 3.3 Prerequisites

The attacker needs input that reaches one of these APIs. The victim must load the page. No server-side storage is required.

### 3.4 Impact

The impact is XSS. `eval` and string timers run code directly. Markup APIs can create script elements or event handlers. The script acts in the victim's session.

An evaluation API can expose application internals. Script running in page scope can read variables that were meant to be private. It can call functions with attacker-chosen arguments. This is more flexible than a markup injection and therefore more dangerous.

A markup API can be used for defacement even when script is blocked by a CSP. An attacker can still change what the page says. They can add a form that collects credentials. A CSP is a mitigation, not a complete fix.

### 3.5 Detection

Search the codebase for the API names. Trace each use backwards. Browser testing confirms the result. A Content Security Policy without `unsafe-eval` blocks `eval`, which is a useful detection signal.

## 4. Prevention and mitigation

### 4.1 Primary control

Replace string-based APIs. Use function references for timers. Use a lookup table instead of `eval`. Use `textContent` for text. Use a sanitiser only when markup is required.

### 4.2 Secondary controls

- Use a CSP that forbids `unsafe-eval`.
- Enable Trusted Types.
- Avoid `unsafe-inline` in CSP.
- Keep libraries patched.

### 4.3 Common mistakes

A common mistake is to think `new Function` is safer than `eval`. It still compiles code. Another is to escape a value and pass it to `eval`. Escaping does not change the fact that the string is code. A third is to use a string timer because it is convenient.

A fourth mistake is to rely on framework escaping and then call a raw sink. A fifth is to pass a value through a sanitiser and then concatenate it into a script. A sixth is to assume that a value from local storage is safe. Storage can be poisoned by an earlier flaw.

## 5. Practical implementation in the lab

### 5.1 Environment

Serve a static HTML page on `127.0.0.1` with the handlers above. Open it in a browser with developer tools. Use dummy values.

```html
<!-- Label: local lab page skeleton. -->
<div id="out"></div>
```

This markup provides an output container. Use it only in the local lab.

### 5.2 Testing the APIs

In your own lab, pass a harmless marker to both handlers. Observe whether code runs or text appears. The vulnerable handler evaluates or parses. The secure handler treats the value as data. Record both.

### 5.3 Verification checklist

1. Confirm no `eval` or `Function` with request data.
2. Confirm timers receive functions.
3. Confirm text APIs are used.
4. Confirm CSP forbids `unsafe-eval`.

### 5.4 Recording evidence

Record the browser version and the API you tested. Write down the marker and the observed result. State that output is illustrative if you did not capture it. Note any CSP violation reports. A precise record supports a later code review.

### 5.5 Troubleshooting the lab

- If code is blocked, check the CSP report.
- If text appears in both handlers, check which function is called.
- If the page is cached, disable cache.

## 6. Advanced topics

### 6.1 CSP interaction

A Content Security Policy without `unsafe-eval` causes `eval` to throw an error. This is a strong secondary control. It also breaks libraries that rely on `eval`. Test before deployment. A policy without `unsafe-inline` blocks inline script and event handlers.

Test the policy in report-only mode first. A strict policy can break an application that uses inline script. The reports show which pages depend on it. Fix those pages by moving script to external files. Then enforce the policy. A policy that forbids `eval` and inline script removes two entire classes of sink.

### 6.2 JSON parsing

Modern browsers provide `JSON.parse`. Use it instead of `eval` for data. `JSON.parse` accepts only JSON syntax. It cannot execute code. This was one of the original reasons developers used `eval`.

### 6.3 Server-rendered pages and data attributes

A server-rendered page can pass data to client code safely. Render the value into a `data-` attribute with normal HTML escaping. Read it with `element.dataset`. The browser treats the attribute as data. Script reads a string. No code is generated.

This pattern avoids inline script entirely. It also works with a strict CSP. A page with no inline script can use `'strict-dynamic'` or a nonce-based policy more easily. Keep the data small. Sensitive values should not be placed in the DOM at all.

### 6.4 Relationship to other notes

This note is the API view of [[DOM-Based-XSS]]. Sinks are catalogued in [[DOM-Sinks]]. Browser enforcement is in [[Trusted-Types-and-Sanitization]] and [[XSS-Defense-with-CSP]].

### 6.5 Secure development practices

Add lint rules for these APIs. Use a lookup table pattern. Write tests with markers. Review third-party libraries for string compilation.

### 6.6 Defense in depth summary

Replacing the API is the primary control. CSP and Trusted Types limit damage. Only removing string compilation removes the root cause.

Dangerous JavaScript APIs are part of the XSS family in the OWASP Top 10 2025. See [[XSS-Overview]] for the family view. The sink catalogue is in [[DOM-Sinks]], and output rules are in [[Context-Sensitive-Output-Encoding]].

### 6.7 A full list of risky APIs

The following APIs deserve review.

- `eval` and indirect eval.
- `Function` constructor.
- `setTimeout` and `setInterval` with a string argument.
- `innerHTML`, `outerHTML`, and `insertAdjacentHTML`.
- `document.write` and `document.writeln`.
- `location` assignment, `location.replace`, and `window.open` with a value.
- `jQuery.html`, `jQuery.append`, and similar methods with a string.
- Framework escape hatches such as `dangerouslySetInnerHTML` and `v-html`.
- `postMessage` with an unchecked target origin.
- Worker and message handlers that evaluate received strings.

Each has a safe alternative. A markup sink becomes a text API. An execution sink becomes a function. A navigation sink becomes a validated URL.

### 6.8 Why lookup tables work

A lookup table separates choice from code. The user chooses a key. The application maps the key to a function it wrote. The function body is fixed. No user text is compiled.

This pattern is useful in many features. A calculator maps operation names to functions. A theme switcher maps theme names to stylesheet files. A command handler maps command names to handlers. In each case, validate the key against the table. Reject unknown keys. The table is an allowlist of behaviour.

### 6.9 Indirect eval and scope

Calling `eval` through a reference can change its scope. An indirect call runs in the global scope. This can expose global objects to the code. It does not make the call safer. It can make the impact worse.

The `Function` constructor always runs in the global scope. It cannot see local variables. An attacker who controls its string can still reach global APIs. Avoid both.

### 6.10 Detection engineering

Add lint rules for every API in the list. Configure the rule to fail the build on new usage. Review existing uses and document exceptions. Add tests that pass marker strings to client functions. Inspect the DOM and the console.

Deploy a CSP without `unsafe-eval` in report-only mode. Violation reports identify `eval` calls in production traffic. Combine that with static analysis. The two views complement each other.

### 6.11 Testing matrix

Use a small matrix when testing your own client code.

| API | Marker | Expected secure result |
|---|---|---|
| eval | Expression | Not used |
| Function | Expression | Not used |
| setTimeout | Expression string | Function reference used |
| innerHTML | Tag | textContent used |
| location | Script scheme | Rejected by validation |

Record whether code ran or text appeared. A secure result never executes the marker.

### 6.12 Remediation workflow

Find each risky API. Replace it with a safe alternative. Add a regression test with a marker. Enable CSP restrictions. Deploy Trusted Types where supported. Review third-party libraries. Document any exception with a clear reason.

## 7. Summary

Dangerous JavaScript APIs compile strings into code or markup. Untrusted input reaching them becomes XSS. Use functions, lookup tables, and text APIs. Add a CSP. Test only in a local lab.

> [!important]+ Key takeaway
>
> If an API accepts a string and interprets it, never pass request data to it.

## 8. Operational Notes

### 8.1 Safe API catalogue

Provide developers with safe alternatives. A lookup table replaces dynamic code. A text node replaces markup. A function reference replaces a string timer. A validated URL object replaces a raw assignment. A catalogue makes the right choice obvious.

### 8.2 Continuous integration checks

Add lint rules for every dangerous API. Run them on every commit. Add browser tests with marker strings. A check that fails the build is stronger than a guideline in a document.

### 8.3 Lab evidence

Record the browser version and the API. Note whether code ran or text appeared. State that output is illustrative if you did not capture it. Note any Content Security Policy reports.

## 9. Review and Response

### 9.1 Refactoring guidance

When you find `eval`, ask what problem it solves. Most cases are a lookup or a JSON parse. A lookup table solves the first. `JSON.parse` solves the second. When you find a string timer, pass a function. When you find `innerHTML`, use a text API. The refactor is usually short.

### 9.2 Testing guidance

Add a marker test for each client function that renders data. Pass a value with markup characters. Confirm no element is created. Pass a value with code syntax. Confirm nothing is evaluated. Run the tests in a real browser. A static test cannot observe parsing.

### 9.3 Response sequence

Replace the API. Add a regression test. Enable a Content Security Policy that forbids unsafe keywords. Enable Trusted Types where supported. Review third-party libraries for string compilation. Close the finding when the marker appears as text.

### 9.4 Residual risk

A library may compile strings internally. A template engine may expose a raw API. A build tool may inject inline script. Review the whole pipeline. Residual risk lives in generated code as much as in handwritten code.

## 9. Deployment Checklist

1. Confirm `eval` is absent from the codebase.
2. Confirm the `Function` constructor is absent from the codebase.
3. Confirm timers never receive a string argument.
4. Confirm markup APIs are not used with request data.
5. Confirm a lookup table handles dynamic behaviour choices.
6. Confirm `JSON.parse` handles data instead of code evaluation.
7. Confirm data is passed to script through attributes or text nodes.
8. Confirm inline script generation is avoided.
9. Confirm a lint rule flags each dangerous API.
10. Confirm a browser test passes markers to client render functions.
11. Confirm a Content Security Policy forbids unsafe eval.
12. Confirm Trusted Types are enabled where the browser supports them.
13. Confirm third-party libraries do not compile strings internally.
14. Confirm the lab records the browser version and the API tested.
15. Confirm any exception is documented with a clear reason.
16. Confirm output is labelled illustrative if it was not captured.
17. Confirm a fallback path is safe in browsers without enforcement.
18. Confirm review happens after any build tool or framework upgrade.

## References

- [OWASP DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [MDN: eval](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval) — Mozilla. Version: current. Accessed 2026-11-26.
- [MDN: setTimeout](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout) — Mozilla. Version: current. Accessed 2026-11-26.
- [MDN: JSON.parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) — Mozilla. Version: current. Accessed 2026-11-26.
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — Mozilla. Version: current. Accessed 2026-11-26.
- [PortSwigger DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) — PortSwigger. Version: current. Accessed 2026-11-26.
