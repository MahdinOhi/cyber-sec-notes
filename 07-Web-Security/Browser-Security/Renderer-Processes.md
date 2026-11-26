---
title: Renderer Processes
aliases:
  - Renderer Process
  - Web Content Process
tags:
  - web-security
  - browser
  - architecture
  - processes
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Renderer Processes

A renderer process is the browser component that turns web content into pixels and runs page scripts. It is the process most exposed to attack because it parses HTML, Cascading Style Sheets (CSS), JavaScript, images, and other formats from untrusted sources. This note describes what a renderer does, how it is structured, how it is isolated, and what happens when it is compromised.

> [!info]+ Key idea
>
> Renderer processes handle untrusted content with limited privileges. They build and execute the Document Object Model (DOM) but rely on the browser process for storage, permissions, and network policy. A renderer compromise is contained by sandboxing and site isolation.

## Fundamentals

### What a renderer does

When a browser navigates to a page, a renderer receives the response body. It parses HTML into a Document Object Model, which is a tree of objects representing the page. It parses CSS into style rules and computes how each element should look. It runs JavaScript through an engine such as V8. It performs layout, which calculates positions and sizes. It paints the result into compositing layers that the graphics process draws.

The renderer also maintains browsing contexts. A browsing context is the environment in which a document is displayed, such as a tab, a window, or an iframe. Each frame in a page has its own document and browsing context. See [[Document-Isolation]] for frame boundaries.

> [!note+] Engine terminology
>
> Chromium uses Blink for layout and DOM and V8 for JavaScript. Firefox uses Gecko and SpiderMonkey. WebKit uses WebCore and JavaScriptCore. The security principles are similar across engines.

### Why renderers are untrusted

A renderer processes bytes controlled by a potentially hostile site. A single malformed image or a clever JavaScript pattern can trigger a memory error. If that error leads to code execution, the attacker runs inside the renderer. The browser assumes this will happen eventually and limits what the process can do. See [[Browser-Sandboxing]].

### Terminology

- Blink (the rendering engine used by Chromium).
- V8 (the JavaScript engine used by Chromium).
- DOM (Document Object Model, the programmatic representation of a page).
- Layout (the calculation of element geometry).
- Paint (the generation of drawing instructions).
- Compositing (combining layers into a final image).
- Browsing context (the environment that hosts a document).
- Out-of-process iframe (a frame hosted in a different renderer process).

## Technical internals

### Internal structure

A renderer contains several subsystems that work in sequence. The diagram below shows the pipeline and the trust boundary around it.

```mermaid
flowchart TD
  Bytes["Untrusted bytes"] --> Parser["HTML parser"]
  Parser --> DOM["DOM tree"]
  CSS["CSS bytes"] --> Style["Style engine"]
  Style --> Layout["Layout engine"]
  DOM --> Layout
  Layout --> Paint["Paint and layers"]
  JS["JavaScript source"] --> V8["V8 engine"]
  V8 --> DOM
  Paint --> GPU["GPU process via browser"]
  DOM --> SOP["Same-Origin Policy checks"]
  V8 --> SOP
  SOP --> IPC["IPC requests to browser"]
```

Read the diagram as a pipeline with a security gate. Parsing and script execution produce state in the DOM. The Same-Origin Policy checks decide whether script may read or modify objects from another origin. Requests to the browser process pass through IPC. The GPU process receives drawing data but not sensitive storage.

### Script execution and the event loop

JavaScript runs on a main thread with an event loop. The event loop processes tasks such as script execution, user input, and network callbacks. Long-running scripts block rendering, which is why browsers moved expensive work to worker threads. Web Workers run scripts in separate threads within the same renderer and have no direct DOM access. Service Workers run separately and can intercept network requests for an origin.

The event loop matters for security because some attacks depend on timing. Race conditions in web applications can be triggered by carefully scheduled requests. Browser isolation does not fix those server-side design issues.

### Memory management

Renderers use garbage collection for JavaScript objects. The engine reclaims objects that are no longer reachable. Memory safety bugs in the engine can still occur, especially in just-in-time compilation. Just-in-time compilation translates JavaScript into machine code for speed and has historically been a rich source of vulnerabilities. Sandboxing limits the consequences.

### Process allocation

Chromium chooses a renderer for each document based on site and isolation policy. Under site isolation, documents from different sites go to different processes. The same-site subdomains may share a process unless stricter policies apply. A cross-origin iframe can be placed out of process. [[Site-Isolation]] explains the policy in detail.

A renderer can host multiple documents from the same site. Those documents share a process and therefore share more resources. If one document triggers a renderer compromise, the others in that process are at risk. This is why the definition of site matters so much.

### Communication with the browser process

A renderer cannot read cookies or settings directly. It sends IPC messages. Examples include navigation requests, cookie access mediated by rules, permission queries, and compositing submission. The browser process validates each request. A compromised renderer can lie in these messages, so the browser process rechecks authority where possible.

## Security analysis

### Threat model

The attacker controls some content rendered by the process. This could be a page, an iframe, an image, a font, or a media stream. Prerequisites for full code execution are a memory safety or logic flaw in a parser or engine. Prerequisites for page-level attacks are much lower; malicious JavaScript is enough.

The attack surface includes every parser, the DOM implementation, the JavaScript engine, media decoders, and the IPC surface.

### Impact of page-level script execution

- Reading and modifying the document and same-origin documents.
- Sending requests to the page's origin with the user's cookies.
- Accessing storage scoped to the origin, such as localStorage.
- Attempting cross-origin reads, which the Same-Origin Policy blocks unless CORS allows them.

### Impact of native code execution in the renderer

- Full control of that renderer's documents.
- Malicious IPC requests to the browser process.
- Attempts to escape the sandbox.
- Side-channel observation of data in shared hardware state.

### Detection

Defenders observe renderer behaviour locally. Useful signals include unexpected child processes, high memory use, crashes, and unusual IPC patterns. In a lab, a researcher can attach a debugger to study a controlled crash. Never attach to a browser holding real user data.

> [!warning]+ Safety boundary
>
> All exploit or crash testing belongs in a disposable lab browser with dummy profiles. Do not attach debuggers to production browsers.

### Prevention principles

1. Keep browsers patched because engine bugs are common.
2. Rely on sandboxing and site isolation as containment layers.
3. Avoid exposing sensitive data to page script through careless APIs.
4. Validate IPC messages in the browser process.
5. Treat same-site documents as sharing a process and therefore a fate.

## Practical implementation

### Observing renderer count in a lab

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'chrome.exe'" |
  Where-Object { $_.CommandLine -match '--type=renderer' } |
  Measure-Object
```

Purpose: the command counts renderer processes in a local Chromium browser. `Where-Object` filters by the renderer type flag, and `Measure-Object` counts the results. Prerequisites are Windows and a lab browser. Expected output is a count. Security implication: more renderers generally indicate stronger separation. A common error is counting all browser processes. Verify by opening a cross-origin iframe and observing the count change when isolation applies.

### Demonstrating DOM scope within one process

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Lab renderer page</title></head>
<body>
  <iframe id="same" src="/same.html"></iframe>
  <script>
    const f = document.getElementById("same");
    console.log(f.contentDocument.title); // Allowed for the same origin.
  </script>
</body>
</html>
```

Explain the code. The parent page and iframe share an origin, so the script can read the iframe document. Prerequisites are a local server and a `same.html` file. Expected output is the iframe title in the console. Security implication: same-origin documents share access rights and may share a process, so a renderer compromise affects all of them. A common error is assuming iframes are always isolated. Verify by changing the iframe to another origin and observing the block.

### A worker with no DOM access

```javascript
// Lab worker script hosted at /worker.js.
self.onmessage = (event) => {
  const value = Number(event.data);
  self.postMessage(value * 2);
};

// Page code that starts the worker.
const worker = new Worker("/worker.js");
worker.onmessage = (e) => console.log("result", e.data);
worker.postMessage(21);
```

Purpose: the worker performs computation off the main thread. It has no `document` object, so script there cannot manipulate the page directly. Dependencies are a browser and two local files. Expected output is `result 42`. Security implication: workers reduce main-thread blocking and narrow the interface to messages. A common error is assuming workers are a security boundary between origins; they are scoped to the originating origin. Verify by trying to access `document` inside the worker and observing an error.

### Safe DOM update with textContent

```javascript
// Vulnerable illustrative pattern in a local lab.
document.getElementById("out").innerHTML = location.hash.slice(1);

// Secure alternative.
document.getElementById("out").textContent = location.hash.slice(1);
```

Explain the code. The vulnerable version writes URL fragment data into `innerHTML`, allowing markup injection. The secure version uses `textContent`, which treats it as text. Dependencies are a local page. Expected output is literal text in the secure version. Security implication: the renderer will execute whatever markup the page creates, so safe sinks matter. A common error is trusting the URL fragment because it is not sent to the server. Verify with a crafted fragment in your own lab.

## Advanced topics

### History and evolution

Early browsers used one process for all pages. Stability and security drove the move to process-per-tab, then process-per-site, then site isolation. The addition of out-of-process iframes let a single page contain frames from separate renderer processes. These changes increased memory use but reduced cross-site risk.

### Speculative execution impact

Research into speculative execution showed that code in one context could observe data from another through timing. Because renderers could share process memory, site data was at risk. Browsers responded with stronger process separation, which is why renderer allocation is now a security control rather than only a performance choice.

### Enterprise and developer implications

Developers should assume that page script will run and that the renderer will be treated as hostile. Sensitive decisions belong on the server. Security headers such as Content Security Policy reduce what injected script can do. Enterprises can patch centrally and monitor renderer crashes as an indicator of exploitation attempts.

### Relationship to other categories

Renderer processes are a browser concept, not a Top 10 category. They are relevant to [[A05-2025-Injection]] because cross-site scripting executes inside a renderer, and to [[A01-2025-Broken-Access-Control]] because process isolation limits what a compromised page can reach. See [[Same-Origin-Policy]] for the rule that governs cross-document access.

## Common mistakes and misconceptions

1. Assuming one renderer per tab. Allocation follows site and isolation policy.
2. Believing the renderer can read cookies directly. The browser process mediates access.
3. Treating Web Workers as cross-origin isolation. They share the page's origin.
4. Assuming site isolation removes the need for the Same-Origin Policy. Both are required.
5. Thinking a renderer crash always indicates an attack. Bugs and memory pressure also cause crashes.

## Summary

Renderer processes parse and execute web content and produce the rendered page. They contain the Document Object Model, style engine, layout engine, and JavaScript engine. Because they handle untrusted input, they run with limited privileges and are separated by site. A renderer compromise is contained by the sandbox and by isolation, but page-level script can still affect same-origin data.


## Review questions with worked answers

Question one. What engines does a Chromium renderer use? Blink for layout and DOM, and V8 for JavaScript.

Question two. What is a browsing context? The environment that hosts a document, such as a tab, window, or iframe.

Question three. What can script do after a page-level compromise? Read and change its own document, send requests to its origin, and access origin-scoped storage.

Question four. What additional power does native code execution in a renderer give? Control of that process, malicious IPC, sandbox escape attempts, and side-channel observation.

Question five. Do Web Workers provide cross-origin isolation? No. They are scoped to the page's origin and have no DOM access.

Question six. Why is just-in-time compilation interesting to attackers? It translates JavaScript into machine code and has historically produced memory safety bugs.

## Extended scenario: a page-level injection

A page writes a URL fragment into innerHTML. Script in the fragment executes inside the renderer. It can read the document and send requests to the page's origin with cookies. It cannot read a cross-origin frame's document. It cannot read local files because the renderer has no such access.

The fix is a safe sink. Use textContent for text. Add a Content Security Policy as a second layer. The browser boundary still helps by limiting what the injected script can reach outside the page.

```javascript
// Vulnerable and secure alternatives for a local lab.
const value = location.hash.slice(1);
document.getElementById("a").innerHTML = value;
document.getElementById("b").textContent = value;
```

Explain the code. The first assignment parses markup. The second creates a text node. Dependencies are a local page. Expected output differs only for crafted input. Security implication: the renderer executes what the page asks. A common error is trusting URL fragments. Verify with a harmless marker in the lab.

## Extended scenario: same-site documents in one process

Two subdomains of one registrable domain may share a renderer process. Each has a different origin, so the Same-Origin Policy blocks direct reads between them. They still share process memory. A native compromise of that renderer exposes both. This is why site isolation is a complement rather than a replacement for origin rules.

## Extended scenario: worker threads

A page offloads computation to a Web Worker. The worker has no DOM and communicates by messages. This improves responsiveness and narrows the interface. It does not create a new origin or a cross-origin boundary. Validate messages in both directions as untrusted input.

## Extended scenario: memory pressure

A page allocates large objects. The browser may terminate the renderer to protect the system. The tab shows an error and other tabs continue. This is stability through isolation. A defender should not treat every renderer crash as an attack; memory pressure and bugs also cause them.

## Extended scenario: observing allocation

An analyst opens pages from two different sites and lists renderer processes. The count increases. Opening a cross-site iframe may add another process when isolation applies. The exact behavior depends on platform and configuration. Record the observed behavior rather than assuming a fixed model.

## Final notes

Renderer processes hold untrusted content and run the DOM, style, layout, and script engines. They are separated by site and restricted by the sandbox. Page-level script can affect its own origin; native compromise is contained. Use safe sinks and security headers because process boundaries do not fix application flaws.


## Final review notes

The renderer is where web content becomes a page. It contains the parser, the DOM, the style engine, layout, paint, and the JavaScript engine. Each of these has historically produced security bugs. The browser assumes that some will be found and limits the process with sandboxing and site isolation.

A page-level script attack is different from native code execution in the renderer. The first affects the page and its origin. The second affects the whole process and can attempt a sandbox escape. Reports should state which level was demonstrated. Evidence for the first is a script effect; evidence for the second usually requires a controlled crash or exploit in a lab.

Same-site documents may share a process even when their origins differ. The Same-Origin Policy still blocks reads between them. Do not treat process boundaries as a replacement for origin rules. Keep safe DOM sinks, a Content Security Policy, and server-side authorization in place.


## Final note on renderer evidence

The renderer holds the DOM, style engine, layout engine, and JavaScript engine. It is the process most exposed to untrusted content. A page-level script attack affects its documents and origin-scoped storage. Native code execution in the process can attempt malicious inter-process communication and a sandbox escape. State which level a test demonstrated.

Same-site documents may share a renderer even when their origins differ. The Same-Origin Policy still blocks reads between them. Do not treat process boundaries as a substitute for origin rules. Keep safe DOM sinks, a Content Security Policy, and server-side authorization. Cite the Chromium architecture documentation, MDN for Web Workers, and the OWASP DOM-based XSS cheat sheet, and record the access date for each.


## Closing paragraph

A renderer is a privileged place for untrusted content. It builds the DOM, executes script, and produces painted output. Assuming that it will be compromised leads to better design. Use safe sinks so injected script has less to work with. Keep sensitive decisions on the server. Rely on sandboxing and site isolation to contain a native compromise. When you write a report, state whether you demonstrated page-level script execution or native code execution in the process, because the impact and remediation differ. Record the access date for every browser and OWASP reference cited above.


## Last note on the renderer threat model

A renderer is untrusted by design. It receives bytes from a site and turns them into a live document. That translation involves parsers for HTML, CSS, JavaScript, images, fonts, and media. Each parser is a potential source of memory safety bugs. The browser assumes that some of these bugs will be found and places the renderer inside a sandbox. Site isolation further limits which documents share that process.

When you assess a browser issue, state the level you demonstrated. Script execution in a page can read the page's own document and origin-scoped storage. Native code execution in the renderer can send malicious inter-process communication and attempt a sandbox escape. These are not the same finding. The first points to a web application flaw such as cross-site scripting. The second points to an engine flaw and a browser patch.

Do not rely on process boundaries to protect an application. Keep safe DOM sinks, a Content Security Policy, and server-side authorization. Same-site documents may share a renderer even though they are different origins. The Same-Origin Policy still blocks reads between them, so both layers are required. Cite the Chromium architecture documentation, MDN for Web Workers, and the OWASP DOM-based XSS cheat sheet. Record the access date for each source in the references above.

## References

- [Chromium renderer process documentation](https://chromium.googlesource.com/chromium/src/+/main/docs/concepts/architecture.md) — Google. Accessed 2026-11-26.
- [Chromium Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/) — Google. Accessed 2026-11-26.
- [MDN: Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) — Mozilla. Accessed 2026-11-26.
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [WHATWG DOM Standard](https://dom.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [V8 documentation](https://v8.dev/docs) — Google. Accessed 2026-11-26.
- [Chrome Developer Blog: Inside the browser](https://developer.chrome.com/blog/inside-browser-part2) — Google. Accessed 2026-11-26.
- [OWASP DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
