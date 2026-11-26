---
title: Browser Processes
aliases:
  - Browser Process Architecture
  - Multi-Process Browser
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

# Browser Processes

A modern browser is not one program. It is a collection of cooperating processes with separated duties and privileges. This design is the foundation of browser security. Understanding it explains why a malicious web page usually cannot read your files or your other tabs. This note describes the process model, the role of each process, how they communicate, and what the separation does and does not protect.

> [!info]+ Key idea
>
> A browser splits work into processes so that a compromise in one does not automatically compromise the whole browser. The browser process keeps privileges, while renderer processes handle untrusted web content with limited authority.

## Fundamentals

### What a process is

A process is an instance of a program running with its own memory space and operating system identity. Memory isolation means one process cannot directly read another process's memory. The operating system enforces this boundary. A crash in one process does not necessarily crash another.

This matters for browsers because web content is untrusted. A page can contain JavaScript from an unknown source. If that script ran in the same process as the browser's saved passwords, a single flaw could expose everything. By placing page content in a separate process, the browser limits the damage.

### Why browsers moved to multiple processes

Early browsers processed everything in one process. A slow page froze the whole browser. A crash in a page closed every tab. A security flaw in the rendering engine gave an attacker the privileges of the entire browser. Multi-process architecture addressed all three problems: stability, responsiveness, and security.

Chromium popularized the model. Chrome, Edge, Brave, and Opera use Chromium. Firefox uses a similar multi-process design called Electrolysis and later site isolation work. Safari uses process separation with its own model. Details differ, but the principle is shared.

> [!note+] Scope of this note
>
> Examples use Chromium terminology because it is widely deployed and documented. The concepts apply to other engines with different names. This note describes architecture; detailed sandbox mechanics are in [[Browser-Sandboxing]] and renderer duties in [[Renderer-Processes]].

### Terminology

- Browser process (the main privileged process that coordinates the browser).
- Renderer process (a process that parses and renders web content and runs JavaScript).
- Network service (a process that handles network requests).
- GPU process (a process that handles graphics acceleration).
- Utility process (a process for isolated tasks such as decoding media).
- Extension process (a process hosting browser extension code).
- Inter-process communication, or IPC (the mechanism processes use to exchange messages).
- Site isolation (a policy that places different sites in different renderer processes; see [[Site-Isolation]]).

## Technical internals

### The main process types

The table below summarizes the processes in a Chromium-based browser.

| Process | Main duty | Trust level | What it can access |
|---|---|---|---|
| Browser process | Coordinates windows, tabs, navigation, and storage | High | Profile data, cookies, permissions |
| Renderer process | Parses HTML, runs JavaScript, lays out and paints pages | Low | Its own assigned documents |
| Network service | Performs HTTP requests and manages cookies and cache | Medium | Network sockets and cookie store |
| GPU process | Accelerates graphics and compositing | Low to medium | Graphics device interfaces |
| Utility process | Decodes media, parses fonts, or handles other tasks | Low | Only assigned data |
| Extension process | Runs extension background scripts | Medium | Extension-granted permissions |

The browser process is the trusted core. It owns the user profile, which includes cookies, bookmarks, history, and saved settings. It makes decisions about permissions such as camera access. It decides which renderer gets which document.

Renderer processes are deliberately untrusted. They receive web content and produce rendered output. They request resources through the browser process rather than reading files directly. This arrangement lets the browser enforce policy at a central point.

### Process model and allocation

Chromium can allocate renderer processes in several ways. The default model places documents from the same site in the same process, with important exceptions for site isolation. A site is defined by scheme and registrable domain, ignoring port and subdomain. Thus `https://www.example.com` and `https://shop.example.com` are the same site but different origins. The distinction matters; see [[Origin-Definition]] and [[Site-Isolation]].

The diagram below shows a typical process layout.

```mermaid
flowchart TD
  Browser["Browser process"] --> Net["Network service"]
  Browser --> GPU["GPU process"]
  Browser --> R1["Renderer process A"]
  Browser --> R2["Renderer process B"]
  Browser --> Ext["Extension process"]
  R1 --> Frame1["example.com top frame"]
  R1 --> Frame2["sub.example.com iframe"]
  R2 --> Frame3["other-site.com iframe"]
  R1 --> IPC["IPC channel"]
  R2 --> IPC
  IPC --> Browser
  Browser --> Cookie["Cookie store"]
  Browser --> Perm["Permission manager"]
```

Read the diagram as a privilege map. Renderer A holds two documents from one site. Renderer B holds a document from a different site because site isolation separates them. All renderers talk to the browser process through IPC. The browser process owns the cookie store and permission manager. A renderer cannot reach those stores directly.

### Inter-process communication

Processes exchange typed messages over IPC channels. A renderer may ask the browser process to navigate, to open a file picker, or to make a network request. The browser process validates each request against policy. Validation is essential because the renderer may be compromised.

For example, a page cannot read `file:///etc/passwd` by asking the renderer to fetch it. The browser process enforces navigation and network rules. A compromised renderer can still send malicious IPC messages, so the browser process treats every message as potentially hostile. This is a classic trust boundary.

### Memory and resource limits

Each process has its own address space. The operating system maps virtual memory to physical memory. The browser can set limits on renderer memory and kill a process that exceeds them. Killing a renderer loses one tab but preserves the browser. Modern browsers show an "out of memory" or "Aw, Snap" page when this happens.

### Lifecycle of a renderer

1. The browser process decides to navigate to a URL.
2. It selects or creates a renderer process based on the site and isolation policy.
3. It transfers the document data and establishes an IPC channel.
4. The renderer parses HTML, builds the Document Object Model (DOM), runs scripts, and paints.
5. The renderer sends compositing output to the GPU process through the browser process.
6. Navigation away destroys the old document and may reuse or terminate the process.

Security checks occur at steps one and three. The browser process decides which origin the renderer may represent. That decision drives later origin checks.

## Security analysis

### Trust boundaries

The primary boundary sits between the browser process and each renderer. A second boundary sits between renderers holding different sites. A third boundary sits between the browser and the operating system through the sandbox. [[Browser-Sandboxing]] explains the third boundary in depth.

An attacker who achieves code execution in a renderer inherits only the renderer's authority. They can manipulate the documents in that process and send IPC messages. They cannot directly read the cookie store or other sites' memory. To go further, they need a sandbox escape or a flaw in the browser process. This is why modern exploit chains often need two bugs: a renderer bug and a sandbox escape.

### Threat model

The attacker controls web content in one renderer. Prerequisites are a vulnerable rendering engine or a script trick that crosses a boundary. Common targets include the HTML parser, the JavaScript engine, media decoders, and the IPC layer.

The attack surface is large. Browsers parse complex formats from untrusted sources. Each parser and decoder is a potential entry point. Process separation limits reach but does not remove bugs.

### Impact of a renderer compromise

- Reading and modifying documents in the same renderer process.
- Sending malicious IPC requests to the browser process.
- Using the renderer's network access through the browser process.
- Attempting a sandbox escape to reach the operating system.

Cross-site data is protected when separation works. This is the main security payoff of the model.

### Detection and observation

A security analyst can observe processes locally. Useful checks include listing browser processes, noting command-line flags that indicate process type, and watching for unexpected child processes. In an enterprise, endpoint tools can alert on unusual browser child processes, which may indicate exploitation.

> [!warning]+ Safety boundary
>
> Inspect only your own lab browser. Do not attach debuggers or inject code into browsers belonging to other people.

### Limitations of process separation

Process separation does not protect against flaws in the browser process. It does not stop phishing or malicious downloads that the user approves. It does not hide data that a page legitimately receives through cross-origin resource sharing (CORS). It does not prevent side-channel attacks between processes on the same hardware;Spectre-style research motivated stronger isolation, described in [[Site-Isolation]].

## Practical implementation

### Observing browser processes on Windows

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'chrome.exe'" |
  Select-Object ProcessId, ParentProcessId, CommandLine |
  Format-Table -Wrap
```

Purpose: the command lists running Chrome processes with identifiers and command lines. `Get-CimInstance` queries Windows Management Instrumentation. The command line reveals flags such as `--type=renderer` or `--type=gpu-process`. Prerequisites are Windows and a running Chromium-based browser in a lab. Expected output is a table of processes with different type flags. Security implication: seeing separate renderer processes confirms the model. A common error is assuming every `chrome.exe` entry is a separate browser window. Verify by opening two tabs from different sites and observing new renderer entries.

### Observing browser processes on Linux

```bash
ps -eo pid,ppid,args | grep '[c]hrome' | head -n 20
```

Purpose: the command prints process identifiers, parent identifiers, and arguments for Chrome processes. The bracket trick avoids matching the `grep` process itself. Prerequisites are Linux and a lab browser. Expected output is illustrative lines with `--type` flags. Security implication: parent and type flags show the hierarchy. A common error is interpreting all processes as equal. Verify that renderer processes have the browser process as an ancestor.

### A local page that demonstrates origin separation

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Lab origin page</title></head>
<body>
  <h1>Lab page</h1>
  <iframe id="other" src="http://127.0.0.1:8001/page.html"></iframe>
  <script>
    const frame = document.getElementById("other");
    try {
      console.log(frame.contentDocument.body.textContent);
    } catch (err) {
      console.log("Blocked by the Same-Origin Policy:", err.name);
    }
  </script>
</body>
</html>
```

Explain the code. The page loads an iframe from port 8001, which is a different origin from port 8000. JavaScript tries to read the iframe document. The Same-Origin Policy blocks it, so the catch block logs an error name. Prerequisites are two local servers on ports 8000 and 8001. Expected output is a console message naming a security error. Security implication: the browser enforces origin boundaries even when processes are separate. A common error is assuming same site means same origin. Verify by changing the iframe to the same origin and observing that access succeeds. See [[Origin-Comparison]] for the comparison rules.

### A message-passing example across processes

```javascript
// Parent page sends a message to a cross-origin iframe.
const frame = document.getElementById("other");
frame.postMessage({type: "ping", value: 1}, "http://127.0.0.1:8001");

// Code inside the iframe validates the sender before acting.
window.addEventListener("message", (event) => {
  if (event.origin !== "http://127.0.0.1:8000") return;
  if (event.data && event.data.type === "ping") {
    event.source.postMessage({type: "pong"}, event.origin);
  }
});
```

Purpose: `postMessage` is the controlled way for documents in different processes to exchange data. The parent targets a specific origin. The receiver checks `event.origin` before acting. Prerequisites are the two local pages above. Expected output is a `pong` message. Security implication: IPC between documents must validate origin; a receiver that ignores origin accepts messages from anyone. A common error is using `"*"` as the target origin. Verify by sending a message from an unrelated local port and confirming it is ignored.

## Advanced topics

### Historical evolution

Chromium's process model evolved from process-per-tab to more granular schemes. The introduction of site isolation changed allocation from site-agnostic sharing to strict site separation for many users. Spectre and Meltdown research in 2018 accelerated this work because timing attacks can read data across shared memory within a process. Out-of-process iframes let cross-origin frames live in separate processes while appearing in one page.

### Site isolation connection

Site isolation is a policy layered on the process model. It ensures that documents from different sites do not share a renderer process. The browser process becomes the router that decides placement. [[Site-Isolation]] explains the policy, its performance cost, and its threat model.

### Enterprise considerations

Enterprises can configure process-related policies, such as site isolation settings and renderer limits. Monitoring browser child processes helps detect exploitation. Extension management matters because extensions run with granted privileges; a malicious extension is a different threat from a compromised renderer.

### Trade-offs

More processes improve isolation but increase memory use. Each process has overhead for its own runtime and caches. Browsers therefore reuse processes where policy allows and discard them under memory pressure. This is a deliberate trade-off between security and resource use.

## Common mistakes and misconceptions

1. Believing that one tab always equals one process. Modern browsers may share or split processes based on site and isolation policy.
2. Assuming process separation enforces the Same-Origin Policy. The policies are related but distinct; SOP is enforced in the renderer and browser, while process separation limits memory access.
3. Treating the browser process as unbreakable. It is a large program and a high-value target.
4. Assuming a sandbox escape is required for all damage. A renderer can still perform actions allowed by its own documents.
5. Confusing site and origin. Site uses scheme and registrable domain; origin includes port and full host.

## Summary

A modern browser divides work among a privileged browser process and several lower-privilege processes. Renderers hold untrusted content, while the browser process owns storage and permissions. IPC is a validated trust boundary. Process separation limits the impact of a renderer compromise but does not remove the need for the Same-Origin Policy, sandboxing, or careful coding.


## Review questions with worked answers

Question one. Why does a browser use multiple processes? For stability, responsiveness, and security. A crash or compromise in one process does not automatically affect the others.

Question two. Which process holds the user profile? The browser process. It owns cookies, settings, history, and permission decisions.

Question three. What does a renderer process do? It parses HTML and CSS, builds the DOM, runs JavaScript, performs layout, and produces painted output.

Question four. How do processes communicate? Through inter-process communication messages. The browser process validates requests from renderers.

Question five. Does one tab always equal one process? No. Allocation follows site and isolation policy. Same-site documents may share a process.

Question six. What is the broker pattern? A more privileged helper performs specific validated operations on behalf of a restricted process.

## Extended scenario: observing a multi-site session

A user opens a page with three cross-site frames. The browser process selects renderer processes based on site. Two frames from the same site may share one renderer. A frame from another site gets a different renderer. The browser composes the visual page from all of them. From the user's view the page is one window. From the security view it is several isolated contexts.

An analyst lists the processes in a lab browser and sees several renderer entries with type flags. Opening another unrelated site adds another. Closing the tab may not immediately destroy the process because browsers reuse them. Compare process counts before and after with care.

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'chrome.exe'" |
  Where-Object { $_.CommandLine -match '--type=renderer' } |
  Select-Object ProcessId, CommandLine
```

Purpose: the command lists renderer processes on Windows. Prerequisites are Windows and a lab browser. Expected output is several entries with type flags. Security implication: separate entries confirm process separation. A common error is comparing counts without closing old tabs. Verify with a controlled sequence of page opens.

## Extended scenario: IPC as a trust boundary

A renderer asks the browser process to navigate to a URL. The browser process must validate the request. A compromised renderer can send arbitrary messages, so the message itself is untrusted input. The browser rechecks authority where possible. This is why the browser process is large and carefully reviewed.

A developer adding a new IPC message should ask what the renderer could gain by sending it maliciously. If the answer is sensitive data or privileged action, the browser side must validate. Never assume that a message came from trustworthy code just because it came from a renderer.

## Extended scenario: crash containment

A malformed image triggers a renderer crash. The browser displays an error page for that tab. Other tabs continue working. The browser process survives. This stability benefit was one of the original motivations for the multi-process model. The security benefit is analogous: the damage is contained to one process.

## Extended scenario: extensions

Extensions run with granted permissions and often in separate processes. A malicious extension is a different threat from a compromised renderer. It may legitimately read data the user granted. Enterprise policy should review extension installation. Process separation alone does not protect against a permission the user approved.

## Final notes

The browser process is privileged. Renderers are untrusted and separated by site. IPC is a validated boundary. Process separation limits the impact of a renderer compromise but does not replace the Same-Origin Policy, sandboxing, or site isolation.

## References

- [Chromium Browser Architecture](https://chromium.googlesource.com/chromium/src/+/main/docs/concepts/architecture.md) — Google. Accessed 2026-11-26.
- [Chromium Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/) — Google. Accessed 2026-11-26.
- [Chrome Developer Blog: Inside Chrome's multi-process architecture](https://developer.chrome.com/blog/inside-browser-part1) — Google. Accessed 2026-11-26.
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [WHATWG HTML Living Standard: Browsing contexts](https://html.spec.whatwg.org/multipage/browsers.html#browsing-contexts) — WHATWG. Accessed 2026-11-26.
- [Microsoft Edge security architecture](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-security-architecture) — Microsoft. Accessed 2026-11-26.
- [Firefox Electrolysis and site isolation](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases) — Mozilla. Accessed 2026-11-26.
- [OWASP Browser Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Browser_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
