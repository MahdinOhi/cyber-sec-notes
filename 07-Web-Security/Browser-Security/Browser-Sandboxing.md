---
title: Browser Sandboxing
aliases:
  - Browser Sandbox
  - Renderer Sandbox
tags:
  - web-security
  - browser
  - sandboxing
  - isolation
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Sandboxing

A browser sandbox is a set of operating system restrictions applied to processes that handle untrusted web content. The goal is to make a compromised renderer unable to reach the file system, the network at will, or other processes. Sandboxing is the second barrier after process separation. This note explains how sandboxes work, which mechanisms they use, what they block, and where they are weak.

> [!info]+ Key idea
>
> Sandboxing reduces the privileges of untrusted processes so that a successful browser exploit cannot immediately take over the machine. A full compromise usually needs both a renderer weakness and a sandbox escape.

## Fundamentals

### What a sandbox is

A sandbox is a restricted execution environment. The operating system decides what the process inside may do. Restrictions can cover file access, network access, process creation, system calls, and memory. The browser configures these restrictions before it hands web content to the process.

The important idea is least privilege. A renderer needs to parse HTML, run JavaScript, and send drawing commands. It does not need to write to the user's home directory or open arbitrary network sockets. Removing those abilities reduces the value of a compromise.

> [!note+] Relationship to other notes
>
> Process separation is described in [[Browser-Processes]]. Renderer duties are in [[Renderer-Processes]]. Site isolation is in [[Site-Isolation]]. Sandboxing is the operating-system layer that supports all three.

### Which mechanisms are used

Different platforms provide different tools.

- Windows uses integrity levels, restricted tokens, and AppContainer. A low-integrity process cannot write to higher-integrity objects.
- Linux uses namespaces, seccomp-bpf, and capabilities. Namespaces isolate views of system resources. Seccomp-bpf filters system calls. Capabilities split root privileges into small units.
- macOS uses the sandbox framework based on Seatbelt, with profiles that deny file and network operations.
- Android uses application sandboxing and a permission model, with Chromium applying additional restrictions.

A browser may combine several mechanisms. The goal is always the same: deny by default and grant only what the process needs.

### Terminology

- System call (a request from a program to the operating system kernel).
- Seccomp (secure computing mode, a Linux facility that filters system calls).
- Namespace (a Linux feature that isolates a resource view, such as mount or network).
- Capability (a specific privileged operation that can be granted independently).
- Integrity level (a Windows label that marks the trust level of a process or object).
- Sandbox escape (an exploit that breaks out of sandbox restrictions).

## Technical internals

### The sandbox boundary

The diagram below shows where the sandbox sits relative to web content and the operating system.

```mermaid
flowchart TD
  Web["Untrusted web content"] --> Renderer["Renderer process"]
  Renderer --> Sandbox["Sandbox policy layer"]
  Sandbox --> Syscall["Filtered system calls"]
  Syscall --> Kernel["Operating system kernel"]
  Sandbox --> IPC["Allowed IPC to browser process"]
  IPC --> Browser["Privileged browser process"]
  Browser --> File["Profile and cookies"]
  Sandbox --> Deny["Denied: file write, raw socket"]
  Renderer --> Net["Network via browser process"]
  Net --> Browser
```

Read the diagram as a chokepoint. The renderer's requests pass through a policy layer. Allowed operations reach the kernel or the browser process through controlled channels. Dangerous operations are denied. The renderer reaches the network through the browser process rather than by opening sockets itself.

### System call filtering

On Linux, seccomp-bpf attaches a filter to a process. The filter inspects each system call and its arguments. Calls that are not on the allowlist are blocked or cause the process to terminate. This is powerful because most exploits need specific system calls to install a payload or persist.

A browser starts with a broad filter during startup, then applies a stricter filter after setup. This two-phase approach is needed because initialization needs more privileges than steady-state rendering. The transition is a sensitive point in the design.

### Namespaces and capabilities

Namespaces give a process a restricted view of the system. A mount namespace can hide most of the file system. A network namespace can remove network interfaces. A PID namespace can hide other processes. Capabilities remove abilities such as changing file ownership or loading kernel modules.

Together, these controls mean that even if attacker code runs in the renderer, it sees a narrow world. There are few files to read and few interfaces to use.

### Windows integrity levels

Windows assigns integrity levels to processes and objects. A low-integrity process cannot write to a medium-integrity object by default. Chromium launches renderers at low integrity. This blocks writes to user documents and most registry locations. AppContainer adds a further application-specific restriction.

### Broker pattern

Many sandboxes use a broker. The broker is a more privileged helper that performs specific operations on behalf of the sandboxed process. The renderer asks for a resource; the broker validates the request and performs it. This keeps policy decisions in a small, auditable component.

The browser process often acts as the broker. It decides whether a navigation is allowed and performs the network request. It can also broker file access for features such as file uploads, where the user explicitly grants a file.

## Security analysis

### Threat model

The attacker has code execution inside a renderer. This is a realistic assumption because browsers parse huge amounts of untrusted input. The attacker wants to read local files, install software, or access other sites' data. Prerequisites for deeper impact are a flaw in the sandbox policy or in the broker.

The attack surface includes the filter configuration, the broker interface, and shared kernel attack surface. Kernel bugs matter because system calls reach the kernel even after filtering.

### Impact without a sandbox

Without a sandbox, a renderer compromise would inherit the user's privileges. The attacker could read saved passwords, cookies, SSH keys, and documents. They could install persistence. The sandbox turns that catastrophic outcome into a contained one.

### Impact with a working sandbox

- The attacker can manipulate documents in the renderer.
- The attacker can send allowed IPC messages.
- The attacker cannot read arbitrary files or open raw sockets.
- The attacker cannot spawn persistent processes outside the sandbox.

### Detection and testing

Security researchers test sandboxes with controlled exploits in isolated virtual machines. Defenders can check that browser processes carry the expected flags and integrity levels. Endpoint tools can alert on a renderer attempting to spawn unusual child processes.

> [!warning]+ Safety boundary
>
> Sandbox testing must occur in disposable virtual machines with no real user data. Never test escapes on a production host.

### Prevention principles

1. Apply the strictest policy compatible with the process function.
2. Use a narrow broker interface with strict validation.
3. Deny by default in system call filters.
4. Tighten the filter after initialization.
5. Keep the kernel patched because the sandbox shares it.
6. Combine sandboxing with site isolation and process separation.

## Practical implementation

### Inspecting seccomp state on Linux

```bash
grep -E "Seccomp|NoNewPrivs" /proc/$PID/status
```

Purpose: the command reads process status fields that describe seccomp and no-new-privileges settings. Replace `PID` with a renderer process identifier from a local lab. Prerequisites are Linux and a lab browser. Expected output is illustrative lines such as `Seccomp: 2` and `NoNewPrivs: 1`. Security implication: these fields confirm that restrictions are active. A common error is inspecting the browser process instead of a renderer. Verify by comparing the browser process and a renderer; the renderer should have stricter values.

### Inspecting integrity level on Windows

```powershell
Get-Process -Name chrome | Select-Object Id, @{Name="Integrity";Expression={ "see Process Explorer" }}
```

Purpose: the command lists Chrome process identifiers. Windows does not expose integrity level directly through this cmdlet, so an analyst usually views it in Process Explorer or `whoami /groups` within a process context. Prerequisites are Windows and a lab browser. Expected output is a list of process identifiers. Security implication: low integrity on renderers indicates the sandbox is active. A common error is assuming all entries share a level. Verify with a dedicated tool in the lab.

### A broker-style request validator

```python
# Illustrative broker validation for a local lab.
ALLOWED_RESOURCES = {"logo.png", "style.css"}

def broker_open(name: str, base: str = "/lab/assets/"):
    if name not in ALLOWED_RESOURCES:
        raise PermissionError("resource not allowed")
    path = base + name
    if ".." in path or path.startswith("/") is False:
        raise PermissionError("invalid path")
    return open(path, "rb")
```

Explain the code. The broker allows only names in an allowlist. It rejects path traversal with `..` and verifies an absolute lab path. The untrusted renderer can ask for a resource but cannot open arbitrary files. Dependencies are Python 3.11. Expected output is a file object for allowed names and an error otherwise. Security implication: a small broker with an allowlist is easier to audit than broad file access. A common error is joining user input to a path before validation. Verify by requesting `../../etc/passwd` in the lab and confirming rejection.

### JavaScript cannot escape the sandbox by itself

```javascript
// Lab demonstration: script has no direct file access.
fetch("file:///C:/Users/lab/secret.txt")
  .then((r) => console.log(r.status))
  .catch((err) => console.log("Blocked:", err.name));
```

Explain the code. The page attempts to fetch a local file. Browsers block `file:` access from web origins, and the sandbox restricts file access at the process level. Expected output is a rejected promise or blocked request. Prerequisites are a local page loaded over HTTP. Security implication: multiple layers block the same action. A common error is assuming a single check is enough. Verify in the lab and record the console message.

## Advanced topics

### Sandbox escapes and exploit chains

A sandbox escape typically abuses a flaw in the broker, the filter configuration, or the kernel. Historically, some escapes used Windows kernel vulnerabilities reachable from low-integrity processes. Others used misconfigured IPC handlers that performed privileged actions on request. These examples show why the broker interface must be minimal and why kernel patching matters.

### Spectre and side channels

Speculative execution attacks showed that isolation is not only about explicit reads. Timing and shared caches can leak information across contexts. Browsers responded with site isolation, process separation, and changes to shared memory and timers. Sandboxing alone does not solve side channels; the defenses are layered.

### Mobile and embedded browsers

Mobile platforms already sandbox applications. Embedded webviews may have weaker or different policies. Developers must check the webview configuration and avoid granting broad file or JavaScript interfaces. A webview that exposes a native bridge to untrusted content creates a powerful escape path.

### Relationship to other categories

Sandboxing is a browser defense, not a Top 10 category. It reduces the impact of [[A05-2025-Injection]] when injection leads to script execution in a page, and it complements [[A01-2025-Broken-Access-Control]] by limiting what a compromised renderer can reach. It does not fix server-side flaws.

## Common mistakes and misconceptions

1. Believing that the sandbox stops all malicious JavaScript. It limits operating system access; page-level attacks still work.
2. Assuming all browser processes have identical restrictions. Renderers are stricter than the browser process.
3. Treating the kernel as trusted without patching. Sandboxed processes still call the kernel.
4. Confusing sandboxing with site isolation. Sandboxing restricts privileges; site isolation separates sites into processes.
5. Assuming a sandbox escape is the only goal. Attackers can cause harm within the renderer, such as stealing data the page already holds.

## Summary

Browser sandboxing applies operating system restrictions to processes handling untrusted content. Mechanisms include seccomp-bpf, namespaces, capabilities, integrity levels, and broker patterns. The sandbox limits file and network access and turns a renderer compromise into a contained event. It works best with process separation and site isolation, and it depends on a patched kernel.


## Review questions with worked answers

Question one. What is the goal of a sandbox? To reduce the privileges of untrusted processes so that a compromise cannot reach the file system, arbitrary network, or other processes.

Question two. Which Linux mechanisms are used? Namespaces, seccomp-bpf, and capabilities.

Question three. Which Windows mechanisms are used? Integrity levels, restricted tokens, and AppContainer.

Question four. What is a broker? A privileged helper that performs specific validated operations for a sandboxed process.

Question five. Does a sandbox stop malicious JavaScript? No. It limits operating system access. Page-level attacks still work.

Question six. Why is kernel patching relevant? Sandboxed processes still make system calls that reach the kernel. A kernel bug can be a sandbox escape.

## Extended scenario: understanding a containment outcome

A malicious page exploits a memory error in the JavaScript engine and gains code execution in the renderer. The attacker tries to read the user's documents. The sandbox denies file access. The attacker tries to open a socket to an internal service. The sandbox denies raw socket use. The attacker can still manipulate the documents in that renderer and send allowed IPC messages.

To go further, the attacker needs a sandbox escape. That usually requires a flaw in the broker, the filter configuration, or the kernel. This two-step model explains why modern exploit chains are complex and why browsers invest in both renderer hardening and sandbox hardening.

## Extended scenario: the two-phase filter

At startup a renderer needs to load libraries and initialize state. After startup it only needs a small set of operations. Browsers apply a broad filter first and a strict filter after initialization. The transition is a sensitive point. An attacker who can act during startup may have more freedom. Designers minimise that window and reduce privileges as soon as possible.

## Extended scenario: platform differences

On Windows, a low integrity process cannot write to higher integrity objects by default. On Linux, a mount namespace can hide most of the file system and seccomp can block system calls. On macOS, a sandbox profile denies file and network operations. The mechanisms differ but the policy is similar: deny by default and grant only what the renderer needs.

A defender should know the platform in use. A browser that fails to apply the expected flags may be running without full protection. Verify process properties in a lab before drawing conclusions.

## Extended scenario: mobile webviews

A mobile application embeds a webview. The operating system sandboxes the application, but the webview configuration matters. Exposing a native bridge to web content gives script a powerful interface. Restrict the bridge to trusted origins and validate every call. Treat the webview as part of the application's attack surface.

```javascript
// Illustrative bridge validation for a local lab webview.
function handleBridgeCall(call, origin) {
  const trusted = new Set(["https://app.lab.test"]);
  if (!trusted.has(origin)) return false;
  if (!call || typeof call.method !== "string") return false;
  if (call.method !== "getStatus") return false;
  return true;
}
```

Explain the code. The bridge checks the origin and an exact method allowlist. Dependencies are a JavaScript webview environment. Expected output is a boolean. Security implication: a bridge bypasses ordinary browser restrictions, so validation must be strict. A common error is trusting any page loaded in the webview. Verify with a local untrusted page.

## Extended scenario: incident indicators

Endpoint defenders can watch for unusual browser child processes, repeated renderer crashes, and attempts to spawn command interpreters from a renderer. These are indicators, not proof. Correlate with other signals. Keep browser patching current because the sandbox shares the kernel and system libraries.

## Final notes

Sandboxing applies operating system restrictions to untrusted processes. It uses integrity levels, namespaces, system call filters, capabilities, and brokers. It limits file and network access and makes a renderer compromise containable. Combine it with process separation and site isolation.


## Final review notes

A sandbox is not a filter for web content. It is a set of operating system restrictions on a process. It matters because browsers must run code from untrusted sources. The restriction layer makes the consequences of a parser bug smaller. Keep the model clear in reports: the renderer may be compromised, but the sandbox limits what follows.

When reviewing a browser deployment, verify that the expected process types and restrictions are active. Use local tools to inspect flags and integrity levels. Record the platform, because mechanisms differ between Windows, Linux, and macOS. Do not assume a desktop configuration on mobile.

A sandbox escape is a separate class of finding from a renderer bug. Exploit chains often need both. Patching matters at every layer, including the kernel, because sandboxed processes still call it. Extension permissions and webview bridges are other paths that bypass the intended limits. Review them with the same care as the sandbox itself.


## Final note on containment

A sandbox reduces the privileges of a process that handles untrusted content. It uses integrity levels on Windows, namespaces and seccomp-bpf on Linux, and the sandbox framework on macOS. A broker performs specific operations on behalf of the restricted process. The result is that a renderer compromise does not immediately become a host compromise.

Report the level you demonstrated. Script execution in a page is different from native code execution in the renderer, and both are different from a sandbox escape. Patching matters at every layer because the sandbox shares the kernel. Review extension permissions and webview bridges because they can grant power outside the intended restrictions. Cite the Chromium sandbox documentation and the Linux seccomp documentation, and record the access date.


## Closing paragraph

The sandbox is the last line of containment when a renderer is compromised. It does not stop malicious page script and it does not fix an application flaw. It limits what native code in a renderer can do to the host. Report the platform and the mechanism you verified, because implementations differ. Keep browsers patched, review extension permissions, and check webview bridges. The combination of sandbox, process separation, and site isolation is what makes modern browsers resilient. Cite the Chromium and platform references above and record the access date for each.

## References

- [Chromium Sandbox design documentation](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md) — Google. Accessed 2026-11-26.
- [Seccomp BPF documentation](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux Kernel Organization. Accessed 2026-11-26.
- [Linux namespaces manual](https://man7.org/linux/man-pages/man7/namespaces.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [Windows AppContainer documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainers) — Microsoft. Accessed 2026-11-26.
- [Apple Sandbox guide](https://developer.apple.com/library/archive/documentation/Security/Conceptual/AppSandboxDesignGuide/AboutAppSandbox/AboutAppSandbox.html) — Apple. Accessed 2026-11-26.
- [MDN: Browser security](https://developer.mozilla.org/en-US/docs/Web/Security) — Mozilla. Accessed 2026-11-26.
- [Spectre and Meltdown guidance from Chromium](https://www.chromium.org/Home/chromium-security/ssca/) — Google. Accessed 2026-11-26.
- [OWASP Browser Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Browser_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
