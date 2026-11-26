---
title: Browser Architecture
aliases:
  - Web Browser Architecture
  - Chrome Architecture
tags:
  - web-security
  - web-fundamentals
  - browser
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Architecture

> [!info]+ Key idea
>
> A modern browser is not one program but a collection of cooperating processes with strict boundaries. The browser process manages the user interface and storage, renderer processes turn HTML into pages, and a network process handles requests. Security depends on keeping untrusted web content inside a sandboxed renderer that cannot reach the operating system or other sites.

## What a Browser Is and Why Its Architecture Matters

A web browser is an application that retrieves resources from the Web and presents them to a user. Its visible job is to display pages. Its hidden job is to run untrusted code safely. A page you visit can contain HTML, Cascading Style Sheets (CSS), and JavaScript that came from a stranger. The browser must execute that code while protecting your files, your other tabs, and your accounts.

This tension explains browser architecture. If a browser ran all page code in one process with full privileges, a single malicious page could read every open tab and access the file system. Modern browsers avoid this by splitting work into separate processes and by running page code inside a sandbox. A sandbox is a restricted execution environment that limits what a process can do, such as blocking access to files or the network beyond what the browser allows.

> [!note]+ Terminology
>
> A process is an instance of a running program with its own memory space. A thread is a smaller unit of work inside a process that shares that memory. Separating work into processes gives stronger isolation because the operating system enforces boundaries between them.

## History and Evolution

Early browsers were single-process applications. The user interface, the network code, the HTML parser, and the JavaScript engine all shared one address space. This was simple but fragile. A bug in a page could crash the whole browser, and a successful exploit could take full control.

The shift toward multi-process architecture began with research browsers and was popularized by Chrome around 2008. The key idea was to give each tab, or each site, its own renderer process. When a renderer failed, only one tab closed. More importantly, a renderer compromise did not automatically grant access to other tabs or the operating system.

Over time, browsers refined this model. Microsoft Edge and Chrome adopted site isolation, which assigns a separate renderer process to each site, including cross-site iframes. Firefox introduced a similar project called Site Isolation with process-per-site. Safari uses a different arrangement but keeps web content in sandboxed processes. The direction across all vendors is the same: isolate untrusted content and minimize the privileges of each component.

## High-Level Component Architecture

The diagram below shows the main processes in a representative Chromium-based browser. Chromium is the open-source project that underlies Chrome and Edge.

```mermaid
flowchart TD
    UI["Browser process and user interface"]
    NET["Network process"]
    R1["Renderer process for site A"]
    R2["Renderer process for site B"]
    GPU["GPU process"]
    ST["Storage and cookie service"]
    EXT["Extension process"]
    UI --> NET
    UI --> R1
    UI --> R2
    UI --> GPU
    UI --> ST
    UI --> EXT
    R1 --> NET
    R2 --> NET
    R1 --> GPU
    R2 --> GPU
    R1 --> ST
    R2 --> ST
```

The browser process sits at the center. It owns the address bar, tabs, and menus, and it coordinates the other processes. Renderer processes handle web content. The network process owns sockets and performs requests on behalf of renderers. The graphics processing unit (GPU) process handles compositing and acceleration. The storage service manages cookies and local storage. Extension processes run browser extensions under separate policies.

Notice that renderer processes do not open network sockets directly. They ask the network process. This design lets the browser enforce rules such as the Same-Origin Policy (SOP) in one place. SOP is a browser rule that blocks a page from reading content from a different origin. An origin is the combination of scheme, host, and port. See [[Same-Origin-Policy-Overview]].

## Key Components in Detail

### Browser Process

The browser process starts the other processes and owns privileged operations. It controls navigation, downloads, and permission prompts. When a page requests access to the camera, the browser process displays the permission dialog and grants or denies access. Renderer processes cannot grant their own permissions. This is a classic privilege separation design: the component that runs untrusted code is not the component that makes trusted decisions.

### Renderer Process

A renderer process parses HTML, builds the Document Object Model (DOM), computes styles, lays out elements, paints, and executes JavaScript. The DOM is a tree representation of an HTML document that scripts can inspect and change. The renderer also runs the JavaScript engine, such as V8 in Chromium. Because it executes attacker-supplied code, the renderer is the most exposed component. Browsers harden it with a sandbox and with exploit mitigations such as control-flow integrity.

The renderer also enforces the Same-Origin Policy for most reads. It asks the browser process before navigating to a new site and before storing certain data. This division is why some browser bugs are classified as either renderer bugs or browser-process bugs, depending on which boundary they cross.

### Network Process

The network process handles DNS resolution, TCP connections, TLS handshakes, and HTTP requests. It maintains the HTTP cache and the cookie store in modern designs. Centralizing network work lets the browser apply consistent rules for cookies, caching, and mixed content. Mixed content occurs when an HTTPS page loads a resource over plain HTTP, weakening confidentiality and integrity.

### GPU Process

The GPU process performs compositing, which is the combination of painted layers into the final image. Graphics drivers are complex and have historically contained many bugs, so browsers isolate GPU work in its own process. A GPU crash usually causes a visual glitch rather than a full browser compromise.

### Storage and Extension Processes

The storage service manages cookies, the HTTP cache, IndexedDB, and local storage. Cookies are small pieces of data that a server asks the browser to store and send back with later requests. IndexedDB is a browser database for structured data. Extension processes run add-ons with permissions that the user grants. Because extensions can be powerful, browsers increasingly isolate them and require explicit permission for sensitive actions.

## The Rendering Pipeline in Brief

The renderer converts a stream of bytes into pixels through a pipeline. It parses HTML into the DOM, parses CSS into the CSS Object Model (CSSOM), combines them into a render tree, computes layout, paints layers, and composites them. JavaScript can interrupt this pipeline at several points, which is why performance and security both depend on careful script timing. The full pipeline is explained in [[Browser-Rendering-Pipeline]], [[HTML-Parsing-and-DOM]], and [[CSSOM-and-Styling]].

A security-relevant detail is that parsing is speculative. When the HTML parser meets a script tag, it may pause to execute the script because the script can change the DOM. Attackers use this behavior in mutation-based cross-site scripting (XSS), where a page changes after it loads. Defenses such as Trusted Types and Content Security Policy limit what scripts can do. See [[Content-Security-Policy-Overview]] and [[JavaScript-Execution]].

## Security Analysis

Browser security is an exercise in containment. The threat model assumes that web content is hostile and that the renderer will eventually be compromised. Controls are layered so that one failure does not lead to total compromise.

Threats include the following:

- Memory corruption in the renderer: a bug in the HTML parser or JavaScript engine can let an attacker run code in the renderer process.
- Sandbox escape: the attacker uses a flaw in the operating system interface to break out of the renderer sandbox.
- Cross-site data theft: a page from one site tries to read data from another site, such as cookies or DOM content.
- UI deception: a page imitates browser chrome, such as the address bar or a permission prompt, to trick the user.
- Malicious extensions: an installed extension abuses its permissions.

Prerequisites for a renderer exploit usually include a vulnerable browser version and a crafted page. For cross-site data theft, the attacker needs the victim to visit a page under attacker control. For UI deception, no software bug is required; the attacker relies on human error.

Impact can include stolen credentials, session hijacking, and installation of further malware. Detection at the browser level includes crash reports, sandbox violation logs, and security updates that reference specific vulnerabilities. For a learner, the practical detection step is to keep a browser updated and to review permission prompts carefully.

Prevention and mitigation include the following:

- Keep the browser patched. Many exploits target known bugs that updates fix.
- Rely on process isolation and site isolation rather than on a single security check.
- Use Content Security Policy to limit which scripts can run.
- Use HttpOnly, Secure, and SameSite cookie attributes to reduce cookie theft and cross-site request forgery. These attributes are covered in [[Cookies-and-Sessions-HTTP]].
- Avoid unnecessary extensions and review their permissions.

> [!warning]+ Sandboxes reduce damage, not risk to zero
>
> A sandbox limits what a compromised renderer can do. It does not prevent the original bug. Defense in depth means combining the sandbox with fast patching, exploit mitigations, and web application controls.

Limitations are real. Site isolation increases memory use, because each site needs its own process. Browsers must balance security against resource consumption, and mobile browsers often use tighter limits. Some web features, such as cross-window scripting between related sites, complicate isolation.

## Practical Examples

These examples let you observe browser behavior without attacking any system. Use a lab machine and a localhost page.

### Example 1: Start a minimal local page and inspect it with curl

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Purpose: this starts a simple static file server on the loopback address. The `--bind 127.0.0.1` flag prevents other machines from reaching it. Open `http://127.0.0.1:8000/` in a browser to load a local page.

Prerequisites: Python 3.11 or later. No extra packages are needed.

Expected output is illustrative: the terminal prints `Serving HTTP on 127.0.0.1 port 8000` and logs each request.

Security implications: never bind a test server to `0.0.0.0` on a shared network, because it exposes your files. Stop the server when finished with Ctrl+C.

Verification: in a second terminal, run `curl -I http://127.0.0.1:8000/` and confirm a 200 status.

### Example 2: Inspect response headers with Python requests

```python
import requests

response = requests.get("http://127.0.0.1:8000/", timeout=5)
for name in ("Content-Type", "Cache-Control", "X-Content-Type-Options", "Content-Security-Policy"):
    print(name, "=", response.headers.get(name, "not set"))
```

Purpose: the script fetches a local page and prints selected response headers. Security headers such as `X-Content-Type-Options` and `Content-Security-Policy` tell the browser to behave more safely. `X-Content-Type-Options: nosniff` stops the browser from guessing a content type that differs from the declared one.

Prerequisites: Python 3.11, requests, and the local server from Example 1.

Expected output is illustrative: `Content-Type = text/html` and `Content-Security-Policy = not set` for the default Python server.

Security implications: a missing security header is not a vulnerability by itself, but it removes a useful defense layer. Add headers deliberately in production.

Common errors: a `ConnectionError` means the local server is not running.

Verification: open the browser developer tools, select the Network tab, reload the page, and compare the headers shown with the script output.

## Advanced Topics

Site isolation goes further than process-per-tab. It ensures that documents from different sites never share a renderer process, even when they appear in iframes. An iframe is an inline frame that embeds one document inside another. With out-of-process iframes, a cross-site frame runs in a different process, and the parent can only communicate through messages. This design blocks a class of attacks where a malicious frame reads its parent's memory.

Browser vendors also use a technique called the renderer sandbox with a broker. The broker is a small privileged component that checks requests from the sandboxed renderer. The renderer cannot open a file or a socket without asking the broker, which applies a policy. This is an example of the principle of least privilege, which says a component should have only the permissions it needs.

Fuzzing is a major research and engineering practice. A fuzzer generates malformed inputs, such as broken HTML or strange JavaScript, and feeds them to a parser to find crashes. Browser teams run fuzzers continuously. Many security bugs are found this way before attackers find them.

There are trade-offs. Stricter isolation consumes more memory and can slow cross-site navigation. Permission prompts can cause fatigue, so users may click allow without reading. Security research therefore studies not only mechanisms but also how people interact with them.

## Common Misconceptions

- Misconception: each tab is always a separate process. Correction: modern browsers usually isolate by site, and some related pages may share a process depending on configuration and resources.
- Misconception: the sandbox makes browsing completely safe. Correction: the sandbox limits damage; patching and application security are still required.
- Misconception: JavaScript can read any cookie. Correction: HttpOnly cookies are hidden from JavaScript, and SOP restricts cross-origin reads.
- Misconception: a browser crash means an attack happened. Correction: crashes are often caused by bugs or resource limits, not malicious input.

## Worked Scenario: A Malicious Page Tries to Read Another Tab

Imagine a user with two tabs open. Tab A shows a lab banking application. Tab B shows a page from an attacker-controlled host. Both pages run JavaScript in renderer processes. The script in tab B tries to read the document object of tab A, hoping to find an account number.

The attempt fails for several independent reasons. First, site isolation places the two sites in different renderer processes, so there is no shared memory to read. Second, the Same-Origin Policy blocks a script from one origin from reading the document of another origin, even if the processes were shared. Third, the renderer running tab B is sandboxed, so even a memory corruption bug that gives the attacker code execution in that renderer does not grant access to the file system or to tab A's process.

Now change the scenario. The attacker convinces the user to click a link from tab B that navigates tab A to an attacker page. Navigation is allowed because a page can request a top-level navigation. The browser process enforces this and shows the new address in the address bar. The user may notice the change, which is why browser warnings about unexpected navigation matter.

Change it again. The attacker registers a service worker for their own origin and tries to intercept requests from the banking origin. The browser blocks this because service workers are scoped to their own origin. Each of these outcomes comes from a different component: the renderer for execution, the browser process for navigation and permissions, the network process for requests, and the origin rules for data access. Understanding which component made a decision is essential when investigating a browser bug or a security report.

## Summary

A browser is a set of isolated processes. The browser process makes privileged decisions, renderer processes run untrusted page code in a sandbox, and a network process centralizes requests. This structure limits the damage from a successful attack and enforces rules such as the Same-Origin Policy in one place. Security depends on isolation, patching, and web application controls working together. The next note examines the server side of the exchange.

## References

- [The Chromium Projects: Site Isolation](https://www.chromium.org/developers/design-documents/site-isolation/) — The Chromium Authors, Google. Accessed 2026-11-26.
- [Chrome Browser Security Technical Overview](https://www.chromium.org/developers/design-documents/browser-security/) — The Chromium Authors, Google. Accessed 2026-11-26.
- [Chromium Sandbox](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md) — The Chromium Authors, Google. Accessed 2026-11-26.
- [MDN Web Docs: Browser architecture and rendering](https://developer.mozilla.org/en-US/docs/Web/Performance/How_browsers_work) — Mozilla. Accessed 2026-11-26.
- [Firefox: Site Isolation](https://hacks.mozilla.org/2021/05/introducing-firefox-new-site-isolation-security-architecture/) — Mozilla. Accessed 2026-11-26.
- [WebKit: An overview of WebKit](https://webkit.org/architecture/) — Apple and the WebKit contributors. Accessed 2026-11-26.
- [Same-Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
