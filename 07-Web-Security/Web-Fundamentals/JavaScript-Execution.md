---
title: JavaScript Execution
aliases:
  - JavaScript Execution Model
  - Browser JavaScript Runtime
tags:
  - web-security
  - web-fundamentals
  - browser
  - javascript
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JavaScript Execution

> [!info]+ Key idea
>
> JavaScript runs in an execution context with a scope chain, a heap, and a call stack. The browser gives it powerful APIs but confines it to an origin and a sandbox. Understanding what script can and cannot do explains both the impact of cross-site scripting and the limits of browser defenses.

## 1. Introduction and Fundamentals

JavaScript is the programming language of the browser. It can manipulate the DOM, make network requests, store data locally, and respond to user events. It runs inside a sandboxed environment provided by the browser rather than directly on the operating system.

When a script runs, the engine creates an execution context. The context contains the variables in scope, the call stack, and a reference to the global object. Functions create their own contexts. The set of nested contexts forms the call stack.

The language is single-threaded within a page, meaning one piece of JavaScript runs at a time. Asynchronous operations such as timers and network responses are scheduled and run later through the event loop, which is covered in `[[JavaScript-Event-Loop]]`.

Key terms include execution context (the environment in which code runs), scope chain (the ordered list of places the engine looks for a name), heap (the area of memory holding objects), call stack (the structure tracking active function calls), global object (the object holding global properties, usually `window` in a browser), and sandbox (a restricted execution environment).

## 2. How Script Runs

The following diagram shows the relationship between source text, the engine, and the browser environment.

```mermaid
flowchart TD
  A["Script source"] --> B["Parser creates abstract syntax tree"]
  B --> C["Compiler produces bytecode"]
  C --> D["Execution context created"]
  D --> E["Call stack tracks function calls"]
  E --> F["Heap holds objects"]
  D --> G["Web APIs available through window"]
  G --> H["DOM, fetch, storage, timers"]
  H --> I["Browser enforces origin and permissions"]
```

In the diagram, source text is parsed into an abstract syntax tree and compiled to bytecode. The engine creates an execution context and runs code. Web APIs give access to DOM, network, storage, and timers. The browser enforces origin rules and permissions around those APIs.

### 2.1 Parsing and Compilation

The engine parses source into a syntax tree, then compiles it to bytecode. Compilation may happen just before execution. Syntax errors are detected before any code in that script runs.

### 2.2 Execution Contexts and Scope

A global context is created for the script. Each function call creates a new context. Each context has a lexical environment, which is the set of names visible to it. The scope chain links environments so an inner function can read outer variables.

### 2.3 The Heap and Garbage Collection

Objects live in the heap. The engine reclaims memory automatically through garbage collection, which removes objects no longer reachable. A reference cycle that is no longer reachable is still collected by modern engines.

### 2.4 Host APIs

JavaScript itself does not include networking or DOM access. The browser provides these as host APIs. The boundary between the language and host APIs is where security checks occur, such as the Same-Origin Policy for network responses.

## 3. Technical Internals

### 3.1 Script Loading Modes

A classic script without `async` or `defer` blocks HTML parsing while it downloads and runs. A `defer` script runs after parsing completes and preserves order. An `async` script runs as soon as it is ready, which may be out of order. Module scripts are deferred by default and have their own scope.

### 3.2 Strict Mode

Strict mode changes error handling, such as turning silent failures into exceptions and preventing assignments to undeclared variables. It reduces surprising behavior that can hide bugs.

### 3.3 Dynamic Code Execution

Functions such as `eval`, `new Function`, and string arguments to timers can compile and run new code. These are dangerous with untrusted input because they turn data into program text. A strict Content Security Policy blocks them.

### 3.4 Prototypes

Objects inherit properties from a prototype. Adding a property to a prototype affects all objects that inherit from it. Attackers exploit this in prototype pollution, where a parser allows input to write to `__proto__` and changes behavior across the application.

## 4. Security Analysis

### 4.1 Threat Model

The attacker aims to run script in the victim's origin. Success gives access to that origin's DOM, storage, and cookies that are not HttpOnly. The browser sandbox limits access to the operating system, but the damage within the origin can be severe.

### 4.2 Impact of Script Execution

Injected script can read page data, send requests with the user's credentials, modify the DOM, capture keystrokes within the page, and read non-HttpOnly cookies. It cannot read cookies marked HttpOnly, cannot bypass the Same-Origin Policy directly, and cannot access arbitrary files. These limits explain why HttpOnly cookies and origin separation are valuable.

### 4.3 Detection and Prevention

Detection includes Content Security Policy reports, DOM mutation observation, and monitoring for unexpected outbound requests. Prevention uses output encoding, Trusted Types, a strict CSP that blocks inline script and `eval`, and HttpOnly cookies for session identifiers.

## 5. Practical Implementation

### 5.1 A Vulnerable and Secure Dynamic Call

The vulnerable example builds code from a string.

```javascript
eval("var total = " + userInput + ";");
```

The secure example parses the value as data.

```javascript
const total = Number(userInput);
if (!Number.isFinite(total)) throw new Error('invalid number');
```

Purpose: avoid turning input into executable source. `eval` runs the concatenated string as a program. `Number` converts the value to a number and rejects invalid input. Dependencies: a browser. Expected behavior: a crafted string is rejected rather than executed. Security implication: a CSP that disallows `unsafe-eval` blocks the vulnerable pattern. Verification: pass a string containing a function call and confirm rejection.

### 5.2 A Strict Content Security Policy

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'
```

Purpose: allow only same-origin external scripts. The policy blocks inline scripts, `eval`, and scripts from other origins. `base-uri` prevents a base tag from redirecting relative script URLs. Dependencies: a server that sends the header. Expected behavior: an injected inline script is blocked. Verification: check the console and CSP report endpoint.

### 5.3 Prototype Pollution Demonstration

```javascript
function merge(target, source) {
  for (const key of Object.keys(source)) {
    target[key] = source[key];
  }
}

const payload = JSON.parse('{"__proto__":{"polluted":"yes"}}');
merge({}, payload);
console.log({}.polluted);
```

Purpose: show how a naive merge can alter a prototype. Assigning `__proto__` on a plain object changes its prototype. Dependencies: a JavaScript runtime. Expected behavior in the vulnerable pattern: the property appears on other objects. Security implication: reject dangerous keys or create objects with a null prototype. Verification: confirm the fix blocks the key. The secure version checks `if (key === '__proto__') continue;`.

### 5.4 Reading Cookies

```javascript
console.log(document.cookie);
```

Purpose: show what script can access. Only cookies without the HttpOnly attribute appear. Dependencies: a browser with cookies set. Expected behavior: a session cookie marked HttpOnly is absent. Security implication: mark session cookies HttpOnly so injected script cannot read them. Verification: set one cookie with HttpOnly and one without, then compare.

## 6. Advanced Topics

### 6.1 Web Workers

A Web Worker runs script on a separate thread. It has no direct DOM access and communicates through messages. Workers allow heavy computation without blocking the page. Security boundaries still follow the origin.

### 6.2 Just-in-Time Compilation

Engines optimize hot code with just-in-time compilation. Security researchers study JIT behavior because some vulnerabilities arise from optimization assumptions. Browser vendors patch such issues regularly, which is why keeping browsers updated matters.

### 6.3 Module Scripts and Imports

ES modules load with their own scope and strict mode by default. Import maps control module resolution. A strict CSP with `script-src` applies to modules as well, so third-party module hosts must be allowed explicitly.

## 7. Common Mistakes and Misconceptions

Believing the browser sandbox makes injected script harmless is wrong. It has broad access to its origin.

Assuming HttpOnly blocks all cookie misuse is incorrect. The browser still sends the cookie with requests, so CSRF remains possible.

Using `eval` for quick parsing creates a direct code injection path.

Thinking CSS or HTML cannot lead to script ignores parser interactions.

## 8. Worked Example: Reviewing a Script Integration

### 8.1 The Scenario

A page loads a third-party analytics script and passes configuration data through an inline script. The review asks how a strict CSP would affect it.

### 8.2 The Secure Pattern

```html
<script src="https://analytics.example.com/v1.js" integrity="sha384-lab-value"></script>
<script src="/app.js" defer></script>
<div id="config" data-key="lab-value"></div>
```

Purpose: load scripts from allowed origins and pass configuration through data attributes. `integrity` pins the expected hash so a modified file is rejected. `defer` runs the app script after parsing. Dependencies: a host that sends the correct CSP and CORS headers for subresource integrity. Expected behavior: the app reads configuration from the DOM. Security implication: the third-party script still runs in the origin; treat third-party code as trusted with care. Verification: inspect CSP reports and network requests.

### 8.3 Review Checklist

- Are inline scripts eliminated or nonce-protected?
- Is `unsafe-eval` absent from the policy?
- Are third-party scripts necessary and pinned?
- Are session cookies HttpOnly?
- Is user data kept out of script generation?

> [!important+] Script in the page is trusted code
>
> Once script runs in an origin, origin-based defenses no longer distinguish it from legitimate application code.

## 9. Applied Execution Analysis

### 9.1 Observing the Call Stack

```javascript
function third() { console.trace('inside third'); }
function second() { third(); }
function first() { second(); }
first();
```

Purpose: print the call stack at a point in execution. `console.trace` shows the chain of calls that led to it. Dependencies: a browser console. Expected output lists `third`, `second`, `first`, and the top-level call. Security implication: stack traces are useful in logs but must not be returned to users. Verification: run the snippet in a lab page.

### 9.2 Scope and Shadowing

```javascript
const value = 'outer';
function read() {
  const value = 'inner';
  return value;
}
console.log(value, read());
```

Purpose: demonstrate lexical scope. The inner variable shadows the outer one. Dependencies: a JavaScript runtime. Expected output is `outer inner`. Security implication: code that assumes a global value may read a shadowed variable instead, which can break security checks. Verification: rename the inner variable and compare.

### 9.3 Sinks to Audit

| Sink | Risk |
|---|---|
| eval and new Function | Turns strings into code |
| innerHTML | Invokes the HTML parser |
| setTimeout with string argument | Compiles a string as code |
| document.write | Injects markup during parsing |
| location assignment from input | Open redirect |

### 9.4 Hardening with Trusted Types

```javascript
if (window.TrustedTypes) {
  TrustedTypes.createPolicy('app', {
    createHTML: value => DOMPurify.sanitize(value),
    createScriptURL: value => {
      if (!value.startsWith('/assets/')) throw new Error('blocked');
      return value;
    }
  });
}
```

Purpose: define a policy that sanitizes HTML and restricts script URLs. `createHTML` routes HTML sinks through a sanitizer. `createScriptURL` allows only local asset paths. Dependencies: a browser with Trusted Types and DOMPurify. Expected behavior: script URLs outside the prefix are rejected. Verification: run in report-only mode first and review violations.

### 9.5 Worker Isolation

```javascript
const worker = new Worker('/worker.js');
worker.postMessage({ numbers: [1, 2, 3] });
worker.onmessage = event => console.log(event.data);
```

Purpose: move heavy computation to a worker. `postMessage` sends data without sharing memory. Dependencies: a worker script file. Expected behavior: the main thread stays responsive. Security implication: workers have no DOM access, which limits the impact of code running there. Verification: confirm a DOM call inside the worker fails.

> [!important+] Execution context determines capability
>
> Code in the main context can reach the DOM; code in a worker cannot. Choose the narrowest context that can do the job.

## 10. Cross-Cutting Considerations

### 10.1 Script as a Trust Boundary Crossing

When script executes in an origin, it inherits that origin's privileges. The browser cannot tell whether the code came from the application or from an injected tag. This is the fundamental reason cross-site scripting is serious. Defenses must prevent unauthorized script from being created, not merely observe it after creation.

### 10.2 Third-Party Script Risk

A third-party script runs with the same privileges as first-party code. It can read the DOM, make requests, and access non-HttpOnly storage. Every third-party script therefore expands the trust boundary. Reduce the number of such scripts, load them with integrity hashes where supported, and isolate them in frames when possible.

### 10.3 Memory and Lifecycle

Objects in the heap remain until they are unreachable. Event listeners that are never removed keep references alive, which can grow memory over time. A long-lived single-page application should clean up listeners when components are removed. Attackers who can create many listeners may exhaust memory.

### 10.4 Sandbox Interaction

The JavaScript sandbox limits operating system access, but it does not limit access within the origin. HttpOnly cookies, Same-Origin Policy, and Permissions Policy narrow what injected script can reach. Each control removes one capability, which is why layering matters.

### 10.5 Review Checklist

- Are inline scripts eliminated or nonce-protected?
- Is unsafe-eval absent from CSP?
- Are dynamic code APIs absent from application code?
- Are third-party scripts necessary and pinned?
- Are session cookies HttpOnly?
- Are permission grants minimal?

| Capability | Blocked by |
|---|---|
| Reading session cookie | HttpOnly |
| Reading cross-origin response | Same-Origin Policy |
| Running injected inline script | Strict CSP |
| Arbitrary file access | Browser sandbox |

> [!important+] Script execution is the prize
>
> Most browser attacks aim to run code in the wrong origin. Reduce both the chance of injection and the value of success.

### 10.6 Closing Notes

Execution context is the unit of privilege in the browser. Code in the main context can reach the DOM and everything the origin can reach. Code in a worker has a narrower set of capabilities. Choosing the narrowest context that can complete a task is a useful security habit, even when the task is not obviously security-related.

Reviewing script execution also means reviewing how code is loaded. Static files with integrity checks are easier to reason about than generated inline blocks. A strict policy turns unexpected script into a visible failure rather than silent execution. Together these practices reduce both the chance of injection and the value of a successful one.

## 11. Summary

JavaScript runs in execution contexts with a call stack, heap, and scope chain, using host APIs guarded by browser security rules. Injected script can act within the origin but is limited by the sandbox, HttpOnly cookies, and the Same-Origin Policy. Avoid dynamic code execution, use a strict Content Security Policy, and pin third-party scripts.

## References

- [ECMAScript Language Specification](https://tc39.es/ecma262/) — ECMA International. Accessed 2026-11-26.
- [MDN: Execution context](https://developer.mozilla.org/en-US/docs/Glossary/Execution_Context) — Mozilla. Accessed 2026-11-26.
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) — Mozilla. Accessed 2026-11-26.
- [OWASP DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
