---
title: Browser Sandboxing Overview
aliases:
  - Browser Sandbox
  - Site Isolation and Process Sandboxing
tags:
  - web-security
  - web-fundamentals
  - browser
  - sandbox
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Sandboxing Overview

> [!info]+ Key idea
>
> A browser sandbox confines page code so that a compromise in one renderer process does not give access to the operating system or to other sites. Process isolation, site isolation, and operating system restrictions work together to turn a browser bug into a contained failure rather than a full system compromise.

## 1. Introduction and Fundamentals

A browser runs untrusted code from the internet. That code is complex and bugs are inevitable. Sandboxing is the strategy of limiting what a compromised component can reach. The browser splits itself into processes with different privileges and gives renderer processes only the minimum access they need.

A renderer process parses HTML, runs JavaScript, and lays out pages. It has no direct permission to write arbitrary files or spawn processes. When it needs a privileged operation, it asks a broker process through a controlled interface. The broker checks the request and performs it on the renderer's behalf.

Site isolation goes further by separating documents from different sites into different renderer processes. This makes it much harder for one site to read another site's memory, even when a bug exists.

Key terms include sandbox (a restricted execution environment), renderer process (the process that runs page code), browser process (the privileged coordinator), broker (an interface for privileged requests), site isolation (separating sites into processes), and capability (a specific permission granted to a process).

## 2. The Process Model

The following diagram shows a simplified browser architecture.

```mermaid
flowchart TD
  A["Browser process with high privileges"] --> B["Network service process"]
  A --> C["GPU process"]
  A --> D["Renderer process for site A"]
  A --> E["Renderer process for site B"]
  D --> F["JavaScript and DOM for site A"]
  E --> G["JavaScript and DOM for site B"]
  D --> H["Broker interface for privileged calls"]
  H --> A
```

In the diagram, the browser process coordinates. Renderer processes for different sites are separate. Each renderer holds its own page state. Privileged operations go through a broker interface instead of direct system calls.

### 2.1 Why Separation Matters

If all pages shared one renderer, a bug in one site's JavaScript could read another site's data in memory. With site isolation, the attacker would need to escape the process boundary as well. That requires a second vulnerability, which raises the cost of an attack.

### 2.2 Operating System Controls

Sandboxing relies on operating system features. On Linux this may involve namespaces and seccomp filters. On Windows it may involve restricted tokens and job objects. On macOS it uses sandbox profiles. These mechanisms limit file, network, and process access.

### 2.3 The Broker

A renderer that needs to open a file for upload does not call the operating system directly. It sends a request to the browser process. The broker checks the request against the user's intent, such as a file chosen in a dialog, and performs the operation. This prevents a compromised renderer from reading arbitrary files.

### 2.4 Out-of-Process iframe

Some browsers place cross-site iframes in a separate process from their parent. This is called out-of-process iframes. It extends isolation to embedded content.

## 3. Technical Internals

### 3.1 Process Boundaries and Origin Boundaries

An origin is a web security concept; a process is an operating system concept. Browsers try to align them, but one process may host several same-site documents. Site isolation uses the registrable domain and scheme to decide when a new process is required.

### 3.2 Exploit Mitigations

Browsers also use compiler and runtime mitigations such as control-flow integrity, stack protection, and strict memory allocation. These make memory corruption bugs harder to exploit. Sandboxing is the last layer when other mitigations fail.

### 3.3 Renderer Recycle

After a renderer is compromised, the browser may terminate and replace it. This limits the lifetime of any foothold. Recovery behavior differs across browsers.

### 3.4 Extension Processes

Extensions run with their own permissions and processes. A malicious extension has more access than a web page, so browser vendors review extension behavior and restrict APIs.

## 4. Security Analysis

### 4.1 Threat Model

The attacker exploits a memory corruption or logic bug in the renderer to run code there. Without a sandbox, they would access the user's files and credentials. With a sandbox, they must first escape the process restrictions.

### 4.2 What Sandboxing Does Not Stop

Sandboxing does not prevent cross-site scripting, because script execution is allowed inside the renderer. It does not prevent phishing, because the user may still be deceived. It does not make extension permissions safe. It is one layer in a defense strategy.

### 4.3 Detection and Prevention

Browser vendors monitor crashes and sandbox violations. Users keep browsers updated so mitigations stay current. Web developers contribute by avoiding patterns that require broad permissions, such as excessive use of native messaging.

## 5. Practical Implementation

### 5.1 Observing Processes

On a lab Linux machine, process listings show browser processes.

```bash
ps -eo pid,comm,args | grep -i chrome | head -20
```

Purpose: list browser-related processes and their command lines. `ps` reports process information. `grep` filters for the browser. `head` limits output. Dependencies: Chrome running in a lab Linux environment. Expected output shows a main process and several renderer processes with type flags. This output is illustrative. Security implication: distinct renderer types indicate isolation in effect. Verification: open two different sites and observe additional renderer processes.

### 5.2 Checking Site Isolation Settings

Chrome exposes site isolation status internally.

```text
Open chrome://settings/security in the lab browser and review "Use secure DNS" and isolation-related options.
```

Purpose: locate browser security settings related to isolation. This is an illustrative instruction rather than a command. Dependencies: a lab browser. Expected behavior: the settings page opens. Security implication: enterprise policies may change defaults; review them. Verification: compare with organizational policy documentation.

### 5.3 Testing Frame Isolation

```javascript
try {
  const doc = document.querySelector('iframe').contentDocument;
  console.log(doc.body.innerHTML);
} catch (e) {
  console.log('cross-origin frame is opaque');
}
```

Purpose: confirm that a cross-origin frame cannot be read from the parent. Dependencies: a page with a cross-origin iframe. Expected behavior: an error is logged. Security implication: this is the Same-Origin Policy in action, reinforced by process separation. Verification: compare with a same-origin frame.

### 5.4 A Vulnerable and Secure Permission Attitude

A page that requests broad permissions increases the impact of a renderer compromise.

```javascript
Notification.requestPermission();
```

The secure approach requests only what is needed, at the moment it is needed.

```javascript
async function enableNotifications() {
  const result = await Notification.requestPermission();
  if (result === 'granted') startNotifications();
}
```

Purpose: tie permission requests to a user action. Dependencies: a browser with the Notifications API. Expected behavior: the prompt appears after the user clicks. Security implication: unsolicited prompts train users to accept. Verification: confirm the prompt does not appear on page load.

## 6. Advanced Topics

### 6.1 Renderer Exploitation and Chains

A realistic attack often chains a renderer bug with a sandbox escape. Defenses are layered so that each stage requires a new vulnerability. This is why browser vendors treat sandbox escapes as high-severity findings.

### 6.2 Memory Safety

Many renderer bugs stem from memory-unsafe code. Rewriting components in memory-safe languages reduces the bug class. This is a long-term effort across major browsers.

### 6.3 Speculative Execution

Sandbox boundaries are logical, but hardware behavior such as speculative execution can leak data across them. Browser isolation settings respond to these findings by separating more content into processes.

## 7. Common Mistakes and Misconceptions

Believing sandboxing stops XSS is wrong. XSS runs inside the allowed renderer.

Assuming all sites share one process is outdated in modern browsers.

Treating permissions as harmless ignores their role after a compromise.

Thinking a sandbox removes the need for patching is incorrect.

## 8. Worked Example: Reviewing a Browser Deployment

### 8.1 The Checklist

| Item | Question |
|---|---|
| Browser version | Is it current and patched? |
| Site isolation | Is it enabled by policy? |
| Extensions | Are they approved and minimal? |
| Permissions | Are grants limited to need? |
| Enterprise policy | Does it weaken isolation? |

### 8.2 A Policy Check in a Lab

```bash
grep -R "SitePerProcess\|BrowserGuard" /etc/opt/chrome/policies/ 2>/dev/null
```

Purpose: look for enterprise browser policies that affect isolation. `grep` searches policy files. Dependencies: a lab Linux machine with Chrome policies. Expected output is illustrative. Security implication: a policy that disables isolation increases risk. Verification: confirm the effective policy in the browser's policy page.

### 8.3 Defense Layers

- Same-Origin Policy limits reading between sites.
- Site separation limits shared memory.
- Renderer sandbox limits operating system access.
- Exploit mitigations raise the cost of memory bugs.
- Updates close known gaps.

> [!important+] Sandboxing contains failure, it does not prevent it
>
> Web application security still matters because script execution inside the sandbox is often enough to harm users.

## 9. Applied Sandbox Analysis

### 9.1 Observing Process Types in Chromium

```text
chrome.exe --type=renderer
chrome.exe --type=gpu-process
chrome.exe --type=network-service
```

Purpose: illustrate process command lines that indicate separate roles. This is illustrative output, not captured data. Dependencies: a lab browser and a process viewer. Security implication: distinct renderer processes show that isolation is active. Verification: open two different sites and observe new renderer processes.

### 9.2 iframe Sandbox Values

```html
<iframe src="/widget.html" sandbox="allow-scripts"></iframe>
```

Purpose: allow script in a frame while blocking other capabilities. Without `allow-same-origin`, the framed document receives an opaque origin even if it is served from the same host. Dependencies: an HTML page. Expected behavior: the frame can run script but cannot access the parent's storage. Verification: attempt a same-origin read from the frame and confirm it fails.

### 9.3 Sandbox Flags and Effects

| Flag | Grants |
|---|---|
| allow-scripts | JavaScript execution |
| allow-same-origin | Keeps the document's origin |
| allow-forms | Form submission |
| allow-popups | Opening new windows |
| allow-top-navigation | Navigating the parent |

Combining `allow-scripts` and `allow-same-origin` for a same-origin frame can let the frame remove its own sandbox attribute, so it requires careful review.

### 9.4 Process Boundary versus Origin Boundary

A process boundary is enforced by the operating system. An origin boundary is enforced by the browser. Site isolation tries to align them. When they do not align, a bug in the browser may be needed to cross from one site to another. This layered cost is the point of the design.

### 9.5 Keeping Browsers Current

Sandbox escapes are high-value findings and are patched quickly. Users should enable automatic updates. Enterprises should track browser versions and deploy patches on a short cycle. A patched browser with a working sandbox is a strong baseline defense.

> [!note+] Sandboxing does not fix application bugs
>
> XSS still runs inside the sandbox. Continue to encode output and configure CSP.

## 10. Cross-Cutting Considerations

### 10.1 Defense in Depth Layers

Sandboxing is one layer among several. Output encoding prevents injected script from being created. CSP limits what script can load. Same-Origin Policy limits what script can read. Process isolation limits what a compromised renderer can reach. A failure in one layer does not automatically defeat the others, which is the purpose of the design.

### 10.2 Cost and Compatibility

Stronger isolation uses more processes and memory. Browser vendors balance security with resource use, so a small same-site site may share a process while a high-value site gets its own. Users with limited memory may see different behavior. This is a trade-off, not a flaw in the model.

### 10.3 Enterprise Configuration

Organizations can set browser policies that affect isolation and extension behavior. A policy that weakens defaults increases risk for every user. Security teams should review browser policies alongside server configurations, because a hardened application can still be undermined by a weakened client.

### 10.4 Research and Updates

Sandbox escapes are studied by researchers and rewarded by browser vendors. When one is found, the vendor patches it and often adds a new mitigation. Users benefit only when updates are applied. Automatic updates are therefore part of the security posture.

### 10.5 Review Checklist

- Are browsers patched automatically?
- Are sandbox-related policies at their defaults?
- Are extensions limited to approved ones?
- Are permission grants minimal?
- Is sensitive content kept out of embedded frames where possible?

| Layer | Failure it contains |
|---|---|
| Output encoding | Injected script creation |
| CSP | Injected script execution |
| Same-Origin Policy | Cross-site reading |
| Renderer sandbox | Operating system access |

> [!important+] Containment is not prevention
>
> A sandbox limits the damage from a bug. It does not remove the bug from the web application.

### 10.6 Worked Scenario: Reviewing a Browser Fleet

An organization wants to confirm that its managed browsers are configured safely. The review covers three areas.

1. Version currency. Every browser must be on a supported release with automatic updates enabled.
2. Isolation policy. Enterprise settings must not disable site isolation or force all sites into one process.
3. Extension inventory. Only approved extensions are installed, and each has the minimum permission set.

```text
Policy check: SitePerProcess enabled, no legacy Enterprise mode, extension allowlist enforced.
```

Purpose: summarize the intended configuration in a form that can be compared with actual settings. This is illustrative text, not captured output. Dependencies: an enterprise management console. Expected behavior: every managed device matches the baseline. Verification: sample devices and compare with the policy report.

### 10.7 Interpreting the Results

A device that fails the version check is exposed to known sandbox escapes. A device with altered isolation policy may place unrelated sites in the same process. An unapproved extension may have permissions that bypass the protections the browser provides. Each finding has a different owner, so the review should produce separate remediation items.

The broader lesson is that browser security is partly an endpoint management problem. Web developers cannot control the browser version or policies of every user, but they can avoid patterns that depend on weak configurations. Keeping permission requests minimal and avoiding unnecessary embedded content reduces the impact when a user's browser is not ideal.

Treat browser configuration as part of the security baseline, alongside server settings and application code. A hardened server cannot compensate for a browser with isolation disabled or with an unapproved extension that reads every page. Conversely, a well-configured browser reduces the damage when a web application has a flaw. Both sides of the boundary deserve attention in a security review.

## 11. Summary

Browser sandboxing confines page code in low-privilege renderer processes. A broker mediates privileged operations, and site isolation separates different sites into processes. Operating system controls enforce the boundaries. Sandboxing does not stop XSS or phishing, so it complements rather than replaces application security. Keep browsers updated and avoid unnecessary permissions.

## References

- [Chromium site isolation documentation](https://www.chromium.org/developers/design-documents/site-isolation/) — Chromium Project. Accessed 2026-11-26.
- [Chromium sandbox design](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md) — Chromium Project. Accessed 2026-11-26.
- [MDN: Browser security](https://developer.mozilla.org/en-US/docs/Web/Security) — Mozilla. Accessed 2026-11-26.
- [Microsoft Edge security guide](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-security) — Microsoft. Accessed 2026-11-26.
