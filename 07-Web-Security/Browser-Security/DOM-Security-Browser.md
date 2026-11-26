---
title: DOM Security Browser
aliases:
  - Browser DOM Security
  - DOM Security
tags:
  - web-security
  - browser
  - dom
  - xss
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# DOM Security Browser

The Document Object Model (DOM) is the programmatic interface between a web page and the script that manipulates it. It is also a major attack surface. This note explains how the browser exposes the DOM, which interfaces are dangerous with untrusted input, how DOM clobbering works, and how Trusted Types and safe sinks reduce risk.

> [!info]+ Key idea
>
> Script can turn data into live page structure through the DOM. When untrusted data reaches a dangerous sink such as `innerHTML`, markup becomes executable. Prefer safe sinks such as `textContent` and enforce Trusted Types where possible.

## Fundamentals

### What the DOM is

The DOM is a tree of objects representing a document. Each element, attribute, and text node has an object with properties and methods. JavaScript uses the DOM to read and change the page. The browser builds the DOM from HTML, then script can modify it dynamically.

The DOM is a security boundary because it holds both data and executable structure. Writing a string into certain properties causes the browser to parse it as markup or code. That parse step is where injection happens.

> [!note+] Related notes
>
> [[Document-Isolation]] covers boundaries between documents. [[Same-Origin-Policy]] covers which documents can access each other. [[A05-2025-Injection]] covers the vulnerability class at the Top 10 level.

### Sources and sinks

A source is a place where untrusted data enters a script. Common sources include `location.hash`, `location.search`, `document.referrer`, message events, cookies, and data loaded from an application programming interface (API).

A sink is an interface that interprets data in a meaningful way. Dangerous DOM sinks include `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`, `Function`, `setTimeout` with a string, and URL-bearing properties such as `location.href` when assigned attacker text.

The rule is simple: never let untrusted data reach a dangerous sink without context-appropriate transformation, and prefer sinks that treat data as data.

### Terminology

- Sink (an interface that gives data meaning, often by parsing it).
- Source (an input that may contain attacker-controlled data).
- DOM-based XSS (a cross-site scripting flaw where the flaw is in client-side script rather than server output).
- DOM clobbering (using element names or identifiers to overwrite expected global properties).
- Trusted Type (a browser-enforced wrapper that marks strings as safe for a specific sink).
- Sanitizer (a library that removes dangerous markup from HTML).

## Technical internals

### How dangerous sinks work

When script assigns a string to `innerHTML`, the browser parses the string as HTML and creates nodes. Event handler attributes such as `onerror` become active. A `script` element inserted this way may execute depending on how it is inserted. This is why a string that looks like data can become code.

By contrast, `textContent` creates a text node. The string is displayed literally. No parsing occurs. This is the preferred sink when the goal is to show text.

The diagram below shows the flow from source to sink and the points where defenses apply.

```mermaid
flowchart TD
  Src["Untrusted source"] --> JS["JavaScript variable"]
  JS --> Danger["Dangerous sink innerHTML"]
  JS --> Safe["Safe sink textContent"]
  JS --> Enc["Context encoding"]
  Danger --> Parse["HTML parser creates nodes"]
  Parse --> Exec["Script can execute"]
  Safe --> Text["Literal text node"]
  Enc --> Sink["Context appropriate sink"]
  Policy["Trusted Types policy"] --> Danger
  Policy --> Block["Reject raw string"]
```

Read the diagram as two paths. The dangerous path ends with parsing and possible execution. The safe path ends with a text node. Trusted Types can block raw strings at the dangerous sink.

### Common dangerous sinks

- `element.innerHTML = value` and `element.outerHTML = value`.
- `element.insertAdjacentHTML(position, value)`.
- `document.write(value)` and `document.writeln(value)`.
- `eval(value)` and `new Function(value)`.
- `setTimeout(value, delay)` and `setInterval(value, delay)` when the first argument is a string.
- `location.assign(value)`, `location.href = value`, and `window.open(value)` with untrusted values.
- `element.setAttribute("href", value)` with a `javascript:` URL.

Each sink has a safe alternative. Use `textContent` for text, `createElement` and `setAttribute` with validated values for structure, JSON parsing for data, and allowlists for URLs.

### DOM clobbering

Browsers expose named elements as properties on the document and window objects. An element with `id="config"` can create `window.config` pointing to that element. If a script expects `window.config` to be a data object, an attacker who can inject markup can replace it with an element. Subsequent code may read attributes from the element instead of the expected object.

This is a logic-level DOM attack. It does not require script execution by itself, but it can change program behaviour. Defenses include avoiding reliance on global names, checking that an object has the expected type, and using `Object.create(null)` for maps.

### Trusted Types

Trusted Types is a browser feature that requires certain sinks to receive a wrapped value instead of a raw string. A policy creates the wrapper only after the application validates or sanitizes the content. If attacker data reaches the sink as a plain string, the browser throws an error.

The Content Security Policy directive `require-trusted-types-for 'script'` enables enforcement. A companion directive `trusted-types` names allowed policy names. Start in report-only mode to learn where raw strings are used.

## Security analysis

### Threat model

The attacker controls a source such as a URL fragment, a message, or data from an API. The goal is to reach a sink with crafted content. Prerequisites are a page that uses a dangerous sink with that data.

The attack surface is the client-side code of the page. Server-side output encoding does not help when the data comes from the URL fragment or from a message, because those never touch the server.

### Impact

- Execution of attacker script in the page origin.
- Theft of cookies or tokens accessible to script.
- Actions performed with the user's session.
- Defacement or redirection.
- Manipulation of program state through DOM clobbering.

### Detection

1. Search client code for dangerous sinks.
2. Trace data from each source to each sink.
3. Test with harmless marker strings in a local lab.
4. Enable Trusted Types in report-only mode and review violations.
5. Check that URL handling rejects `javascript:` schemes.

> [!warning]+ Safety boundary
>
> Test DOM injection only in local pages with dummy data. Do not run payloads against real sites.

### Prevention principles

1. Prefer safe sinks such as `textContent`.
2. Validate and encode for the exact destination context.
3. Use a maintained sanitizer when HTML is genuinely required.
4. Enable Trusted Types with a small policy.
5. Avoid global names that can be clobbered.
6. Use allowlists for URLs and schemes.
7. Apply a Content Security Policy as a second layer.

## Practical implementation

### Vulnerable and secure DOM rendering

```javascript
// Vulnerable illustrative DOM code for a local lab.
const name = location.hash.slice(1);
document.getElementById("greeting").innerHTML = "Hello " + name;
```

```javascript
// Secure alternative using a safe sink.
const name = location.hash.slice(1);
document.getElementById("greeting").textContent = "Hello " + name;
```

Explain the code. The vulnerable version parses attacker text as markup. The secure version writes a text node. Dependencies are a browser and a local page. Expected output is literal text for both with harmless input, with script execution blocked in the secure version for crafted input. Security implication: sink choice often removes the problem entirely. A common error is escaping HTML manually and missing an attribute context. Verify with a crafted fragment in your own lab.

### A Trusted Types policy

```javascript
// Enable via Content-Security-Policy: require-trusted-types-for 'script'
if (window.trustedTypes && trustedTypes.createPolicy) {
  const policy = trustedTypes.createPolicy("labPolicy", {
    createHTML: (input) => {
      if (/[<>]/.test(input)) throw new Error("markup not allowed");
      return input;
    },
  });
  document.getElementById("out").innerHTML = policy.createHTML("safe text");
}
```

Explain the code. The policy named `labPolicy` creates a Trusted HTML value only after a check. Assigning a raw string to `innerHTML` would throw when enforcement is on. Prerequisites are a browser supporting Trusted Types and a page with the Content Security Policy header. Expected output is rendered text. Security implication: enforcement converts a coding mistake into a visible failure instead of a vulnerability. A common error is creating a policy that returns input unchanged. Verify by attempting a raw assignment in the lab and observing the error.

### Avoiding DOM clobbering

```javascript
// Vulnerable pattern relying on a global name.
const config = window.appConfig;
console.log(config.admin);

// Secure pattern with an explicit local object and type check.
const config = Object.freeze({admin: false, theme: "light"});
if (typeof config.admin !== "boolean") throw new Error("invalid config");
console.log(config.admin);
```

Explain the code. The vulnerable version reads a global that an injected element could shadow. The secure version uses a locally defined frozen object and validates the type. Dependencies are a browser. Expected output is a boolean. Security implication: avoid relying on named element globals for security decisions. A common error is assuming `window` properties are immutable. Verify by injecting an element with a matching `id` in the lab and observing no change.

## Advanced topics

### Mutation XSS

Some sanitizers change markup in ways that create new execution paths when the browser reparses the result. This is called mutation XSS. It is a reason to use a well-maintained sanitizer rather than a hand-written filter. Browser parsing is complex and context-dependent.

### Frameworks and automatic escaping

Modern frameworks escape by default in templates. Risks appear when developers bypass escaping with raw HTML features or use dangerous framework-specific APIs. Understand the framework's rules rather than assuming safety.

### Relationship to browser isolation

Process isolation and the Same-Origin Policy limit where script can read. They do not stop script from abusing its own DOM. DOM security is therefore a separate layer. [[Renderer-Processes]] explains where script runs; this note explains what it can do there.

## Common mistakes and misconceptions

1. Believing `innerHTML` is safe after a single replace call. Contexts differ.
2. Assuming URL fragments are harmless because they are not sent to the server.
3. Treating Trusted Types as a sanitizer. It is an enforcement mechanism; the policy must do the validation.
4. Ignoring DOM clobbering because it does not run script directly.
5. Relying only on a Content Security Policy when the root cause is a dangerous sink.

## Summary

DOM security is about controlling how script turns strings into structure and code. Dangerous sinks such as `innerHTML` parse attacker data; safe sinks such as `textContent` do not. Sources include URLs, messages, and API data. Trusted Types add enforcement, while DOM clobbering shows that named elements can alter program state. Prefer safe sinks and validate at the boundary.


## Review questions with worked answers

Question one. What is a source? A place where untrusted data enters a script, such as a URL fragment or message.

Question two. What is a sink? An interface that gives data meaning, such as innerHTML or eval.

Question three. Why is textContent safer than innerHTML? It creates a text node without parsing markup.

Question four. What is DOM clobbering? Using named elements to shadow expected global properties and change program behavior.

Question five. What do Trusted Types do? They require certain sinks to receive a wrapped value created by a validating policy.

Question six. Why use a maintained sanitizer? Browser parsing is complex, and hand-written filters have bypasses.

## Extended scenario: a profile page

A profile page reads a display name from the URL fragment and writes it to the DOM. The original code uses innerHTML. A crafted fragment injects markup and runs a handler. The fix uses textContent. A reviewer adds a Content Security Policy as a second layer. The test uses a harmless marker string and confirms it appears as literal text.

```javascript
// Lab demonstration of a safe rendering path.
const name = new URLSearchParams(location.hash.slice(1)).get("name") || "";
const node = document.getElementById("name");
if (name.length <= 80) {
  node.textContent = name;
}
```

Explain the code. The value is parsed from the fragment, length-limited, and written as text. Dependencies are a browser. Expected output is literal text. Security implication: safe sinks and bounds together reduce risk. A common error is trusting the fragment because it is client-side only. Verify with a crafted fragment in your own lab.

## Extended scenario: URL schemes

A script assigns a user-supplied string to location.href. The string begins with javascript:. The browser executes it in the page context. The fix uses an allowlist of schemes such as http and https, and parses with the URL API before use. Reject anything else.

## Extended scenario: enabling Trusted Types

A team enables require-trusted-types-for script in report-only mode. Violations show where raw strings reach dangerous sinks. The team updates those sites to use a policy. After the violation count reaches zero, they switch to enforcement. A new raw assignment now fails visibly. This turns a silent vulnerability into a build or test failure.

## Extended scenario: mutation XSS

A sanitizer removes a tag, and the browser reparses the result differently. New markup becomes active. This is mutation XSS. The defense is a maintained sanitizer that accounts for parser behavior. Do not write a custom filter for HTML.

## Extended scenario: framework safety

A framework escapes template output by default. A developer uses a raw HTML feature to render rich text. That feature becomes an injection path. Review each bypass of default escaping. Prefer framework APIs that build nodes from data.

## Extended scenario: mapping the finding

A DOM injection that executes script maps to A05 Injection in the 2025 Top 10. A failure that admits a null origin through messaging is a configuration problem elsewhere. Keep the cause precise. The browser mechanism is described here; the vulnerability class is in the Common Vulnerabilities folder.

## Final notes

DOM security is about controlling how strings become structure and code. Prefer safe sinks, encode for the destination context, validate URL schemes, use Trusted Types, and avoid global names that can be clobbered. Process isolation does not fix a page that injects its own script.


## Final review notes

The DOM is both data and structure. A sink that parses markup or code turns a string into active content. A safe sink writes text. Choosing the safe sink removes the injection path for that location. Context-aware encoding is needed when a safe sink is not available.

Sources include URL fragments, message events, cookies, and API responses. None of these are trusted just because they came from the client's own browser. Validate at the boundary where data reaches the sink. Use a maintained sanitizer when rich markup is genuinely required.

Trusted Types convert a mistake into a visible failure. Start in report-only mode, fix the reported sites, then enforce. DOM clobbering is a separate logic issue caused by named elements shadowing globals. Avoid global names for security decisions. Process isolation does not fix a page that injects its own script.


## Extended Q&A for DOM sinks and sources

Which sinks are dangerous with untrusted data? innerHTML, outerHTML, insertAdjacentHTML, document.write, eval, Function, string forms of setTimeout, and URL assigning properties such as location.href.

Why is eval dangerous? It parses and executes a string as JavaScript. There is no boundary between data and code. Use JSON.parse for data and direct function calls for behavior.

Why is a string passed to setTimeout dangerous? The browser can evaluate it as code. Pass a function instead. The function form is safe because the code is already parsed.

What is a safe alternative to innerHTML? textContent for text and createElement with setAttribute for structure. Both avoid reparsing attacker strings as markup.

Can a sanitizer make innerHTML safe? A maintained sanitizer can, but it must account for browser parsing quirks. Prefer a safe sink whenever the content is plain text. Use a sanitizer only for genuinely rich content.

What is DOM clobbering? Named elements become properties on document and window. Script that reads a global name may receive an element instead of the expected object. Check types and avoid globals for security decisions.

What does Object.create(null) help with? It creates an object without a prototype, so keys such as __proto__ cannot change a shared prototype. Use it for maps built from untrusted keys.

When should Trusted Types be enforced? After report-only mode shows no remaining raw-string uses. Create policies that validate content, then enforce. A new raw assignment becomes a visible failure instead of a silent vulnerability.

## Extended scenario: a URL handling review

A page reads a redirect target from a query parameter and assigns it to location.href. The value can be a javascript: URL. The fix parses the value with the URL API and allows only http and https schemes. It also rejects values whose host is not in an allowlist when the redirect is meant to stay internal. The test uses a harmless marker URL.

A second page writes a query value into an anchor href attribute. The safe approach builds the URL with URLSearchParams and sets the attribute through the DOM API. Avoid string concatenation into markup. These two changes remove two common DOM injection paths.


## Final note on the DOM boundary

The DOM turns strings into live structure and code. Dangerous sinks such as innerHTML parse attacker data. Safe sinks such as textContent treat it as text. Sources include URL fragments, message events, cookies, and API responses. Trusted Types make a raw string reaching a dangerous sink fail visibly. DOM clobbering shows that named elements can alter program state without executing script.

Process isolation and the Same-Origin Policy limit where script can read. They do not stop script from abusing its own DOM. Keep server authorization independent of every browser layer. Cite MDN for sinks and Trusted Types, the W3C Trusted Types specification, the WHATWG DOM Standard, and OWASP cheat sheets, and record the access date for each.

## References

- [MDN: innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) — Mozilla. Accessed 2026-11-26.
- [MDN: Trusted Types](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) — Mozilla. Accessed 2026-11-26.
- [W3C Trusted Types specification](https://w3c.github.io/trusted-types/dist/spec/) — W3C. Accessed 2026-11-26.
- [WHATWG DOM Standard](https://dom.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [OWASP DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [DOMPurify sanitizer](https://github.com/cure53/DOMPurify) — Cure53. Accessed 2026-11-26.
- [PortSwigger: DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) — PortSwigger. Accessed 2026-11-26.
