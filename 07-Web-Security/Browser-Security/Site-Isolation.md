---
title: Site Isolation
aliases:
  - Chromium Site Isolation
  - Process per Site
tags:
  - web-security
  - browser
  - isolation
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Site Isolation

Site isolation is a browser security policy that places documents from different sites into different renderer processes. It strengthens the boundary between sites beyond the Same-Origin Policy. The policy was accelerated after speculative execution research showed that data could leak through shared process memory and hardware caches. This note explains the policy, how it differs from origin-based rules, how out-of-process frames work, and what it does not protect.

> [!info]+ Key idea
>
> Site isolation makes process boundaries follow site boundaries. A page from one site cannot share a renderer process with a page from another site, which limits both direct memory access and side-channel leakage.

## Fundamentals

### Site versus origin

An origin is a triple of scheme, host, and port. A site is a coarser concept based on scheme and registrable domain. For example, `https://www.example.com` and `https://shop.example.com:8443` are different origins but the same site. `http://example.com` and `https://example.com` are different sites because the schemes differ. See [[Origin-Definition]] and [[Origin-Comparison]] for the exact rules.

Site isolation uses the site concept because it balances security and resource cost. Treating every origin as a separate process would create too many processes. Using the site as the unit gives meaningful separation with manageable overhead.

> [!important]+ Key distinction
>
> The Same-Origin Policy controls what script may read and write. Site isolation controls which process holds the data. They are complementary. A cross-origin same-site frame may be readable under some conditions but still share a process.

### Why isolation was added

Speculative execution attacks such as Spectre showed that a malicious page could observe data from another context through timing and shared caches. Within one renderer process, documents from different origins shared address space. That made leakage practical. Moving sites into separate processes reduced the shared state available to an attacker.

Isolation also helps against ordinary renderer exploits. If a page compromises its renderer, documents from other sites are not in that process. The attacker cannot read their memory directly.

### Terminology

- Site (scheme plus registrable domain).
- Origin (scheme plus host plus port).
- Out-of-process iframe (a frame hosted in a renderer process different from its parent).
- Process model (the rule that decides which process hosts which document).
- Side channel (an unintended information path such as timing or cache state).
- Registrable domain (the domain plus public suffix, such as `example.com`).

## Technical internals

### How allocation works

When the browser process decides to navigate, it determines the site of the document. It selects an existing renderer for that site or creates a new one. Cross-origin frames that are also cross-site are placed in a different process. The parent frame and the child frame then communicate through browser-mediated channels and the `postMessage` application programming interface (API).

The diagram below shows a page with three frames and their process placement.

```mermaid
flowchart TD
  Browser["Browser process"] --> P1["Renderer process one"]
  Browser --> P2["Renderer process two"]
  Browser --> P3["Renderer process three"]
  P1 --> Top["Top frame example.com"]
  P2 --> Sub["Frame sub.example.com same site"]
  P3 --> Cross["Frame other-site.org cross site"]
  Sub --> SameSite["Same site may share process"]
  Cross --> Isolated["Cross site forced separate"]
  Top --> Post["postMessage through browser"]
  Cross --> Post
```

Read the diagram carefully. The top frame and the `sub.example.com` frame may share a process because they are the same site even though they are different origins. The `other-site.org` frame is forced into a separate process. Communication between frames uses messages rather than direct object access when origins differ.

### Out-of-process iframes

An out-of-process iframe appears in the page visually but is rendered by another process. The browser process composites the output. From the page's perspective, the frame is still a browsing context. Cross-origin access rules still apply, so script cannot freely read the frame's document. The difference is physical placement in memory.

This design required changes to layout and compositing. The parent process needs geometry and a surface for the frame but not its document contents. The browser process mediates that information.

### Cross-Origin Read Blocking and related defenses

Browsers add defenses around isolated processes. Cross-Origin Read Blocking, or CORB, prevents a renderer from receiving certain cross-origin responses that should not be readable, such as sensitive non-CORS resources. Cross-Origin Resource Policy, or CORP, lets a server declare which origins may load its resources. Cross-Origin Opener Policy, or COOP, isolates a document's window from cross-origin openers. Together these reduce leakage even before process placement is considered.

> [!note+] Related note
>
> These response policies are configuration set by servers. See [[Cross-Origin-Requests]] for how browsers decide whether a response is shareable, and [[A02-2025-Security-Misconfiguration]] for configuration risks.

### Exceptions and edge cases

Not all isolation is strict. Some browsers relax isolation for low-memory devices or for specific enterprise policies. Sites that use the same registrable domain but different ports share a process. Documents loaded from `file:` URLs have special handling. Extensions may run in their own processes with granted privileges.

The `Origin-Agent-Cluster` header lets a server request origin-based isolation for a document. When set, the browser may treat origins as separate clusters even within a site. This is a stronger opt-in for multi-tenant applications hosted under one registrable domain.

## Security analysis

### Threat model

The attacker controls one document and wants to read data from another document. Without isolation, a renderer exploit or a side-channel attack might succeed. With isolation, the target data lives in a different process. The attacker must now find a flaw in the browser process, the compositing path, or the hardware.

Prerequisites for a meaningful attack are high. The attacker needs a renderer compromise plus a way to cross the process boundary. This is why isolation is considered a strong defense in depth.

### Impact of isolation

- Cross-site data is not present in the attacker's process memory.
- Side-channel leakage between sites is reduced but not eliminated.
- A renderer compromise is contained to one site.
- Memory overhead increases because more processes run.

### Detection and verification

Researchers verify isolation by inspecting process lists while a page with cross-site frames loads. Each distinct site should appear in a separate renderer. Enterprise teams can check that browser policies have not disabled isolation.

> [!warning]+ Safety boundary
>
> Test only with local pages in a lab browser. Do not attempt side-channel experiments against real sites.

### Limitations

1. Isolation is per site, not per origin, so same-site cross-origin documents may share a process.
2. The browser process remains a single high-value target.
3. Hardware-level side channels can still leak through shared caches.
4. Performance and memory costs lead some deployments to relax settings.
5. Isolation does not fix application-level authorization flaws.

## Practical implementation

### Verifying process separation locally

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'chrome.exe'" |
  Where-Object { $_.CommandLine -match '--type=renderer' } |
  Select-Object ProcessId, CommandLine
```

Purpose: the command lists renderer processes in a local browser. Prerequisites are Windows and a lab browser. Expected output is several entries with renderer type flags. Security implication: opening pages from distinct sites should increase the renderer count. A common error is comparing counts without closing old tabs. Verify by opening two pages from different registrable domains and observing separate entries.

### A lab page with cross-site frames

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Lab isolation page</title></head>
<body>
  <h1>Top frame at site one</h1>
  <iframe src="http://127.0.0.1:8100/page.html"></iframe>
  <iframe src="http://localhost:8200/page.html"></iframe>
</body>
</html>
```

Explain the code. The page loads two frames from different hosts and ports. Depending on the browser's site definition and public suffix handling, these may be placed in separate processes. Note that localhost handling can differ from normal domains. Expected output is three rendered frames. Security implication: visual proximity does not imply shared memory. A common error is assuming all frames on a page share a process. Verify with the process list command.

### Using Origin-Agent-Cluster

```http
HTTP/1.1 200 OK
Content-Type: text/html
Origin-Agent-Cluster: ?1
```

Explain the response. The header asks the browser to place the origin in its own cluster, which can give origin-level isolation within a site. The value `?1` is a structured header boolean. Prerequisites are a local server that can set response headers. Expected output is a response carrying the header. Security implication: multi-tenant sites on one registrable domain can request stronger separation. A common error is assuming the header is honored everywhere; support varies. Verify by checking browser documentation and local behaviour.

### A safe cross-frame message

```javascript
// Parent sends a message to a cross-site frame.
const frame = document.querySelector("iframe");
frame.postMessage({kind: "lab-ping"}, "http://localhost:8200");

// Child accepts only the expected sender origin.
window.addEventListener("message", (event) => {
  if (event.origin !== "http://127.0.0.1:8000") return;
  console.log("accepted", event.data);
});
```

Purpose: `postMessage` is the supported way to communicate across isolated frames. The parent names an exact target origin. The child checks the sender origin. Dependencies are the two local pages. Expected output is an accepted message in the child console. Security implication: messages cross process boundaries only through explicit channels. A common error is using `"*"` for the target origin. Verify by sending from an unexpected origin and confirming rejection.

## Advanced topics

### Historical background

Site isolation became a default in Chromium for desktop users after 2018. The change was driven by speculative execution research and by a series of renderer exploits. Mobile deployments adopted it later because of memory constraints. The rollout demonstrates a common pattern in browser security: a research finding changes the architecture, not just a patch.

### Trade-offs and tuning

Isolation improves security but increases memory and can affect performance. Browsers tune the policy by platform. Enterprise administrators can enforce or relax certain settings. Developers should not rely on relaxed settings and should design for strict isolation.

### Relationship to same-site cookies

SameSite cookies use the site concept to decide whether a cookie is sent on cross-site requests. Site isolation uses the same concept for process placement. Both were motivated by cross-site attacks, but they solve different problems. The cookie behavior is covered in the Authentication Security folder and in [[Cross-Origin-Requests]].

### Research and future direction

Research continues into stronger isolation, including origin-level clustering and better handling of shared infrastructure. WebAssembly and new APIs create new shared state that must be considered. The general direction is to reduce what a single renderer can observe.

## Common mistakes and misconceptions

1. Assuming site isolation means one process per tab. Allocation follows site boundaries.
2. Believing same-site frames are always same-origin. Ports and subdomains still change the origin.
3. Treating isolation as a replacement for the Same-Origin Policy. Both are needed.
4. Assuming side channels are fully solved. Hardware sharing remains.
5. Ignoring memory cost. Isolation creates real overhead that affects configuration.

## Summary

Site isolation places different sites in different renderer processes. It complements the Same-Origin Policy by removing cross-site data from a compromised renderer's memory. It uses the site concept rather than the origin concept, supports out-of-process iframes, and is reinforced by CORB, CORP, and COOP. It reduces but does not eliminate side-channel risk.


## Review questions with worked answers

Question one. What is the difference between a site and an origin? A site is scheme plus registrable domain. An origin adds the full host and port.

Question two. Why is isolation based on site rather than origin? To balance security with resource cost. Origin-level separation would create too many processes.

Question three. What motivated stronger isolation in 2018? Speculative execution research showed that data could leak through shared process memory and caches.

Question four. What is an out-of-process iframe? A frame that is visually part of a page but hosted in a different renderer process.

Question five. What does CORB do? Cross-Origin Read Blocking prevents a renderer from receiving certain cross-origin responses that should not be readable.

Question six. Does isolation remove the Same-Origin Policy? No. Both are required. One controls reads; the other controls memory placement.

## Extended scenario: a page with mixed frames

A top-level page at example.com embeds a frame at shop.example.com and another at other-site.org. The first frame is same-site but cross-origin. It may share a process with the parent. The second is cross-site and is placed in a separate process. Script in the parent cannot read either frame's document because both are cross-origin. The difference is which process holds the data.

An analyst lists renderer processes in a lab. The count reflects the placement. Visual inspection of the page cannot reveal the difference. This is why process isolation is a defense in depth layer rather than something a user can verify.

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Lab isolation frames</title></head>
<body>
  <iframe src="http://localhost:8100/a.html"></iframe>
  <iframe src="http://localhost:8200/b.html"></iframe>
</body>
</html>
```

Explain the markup. Two frames come from different localhost ports. Origin rules treat them as distinct. Process placement depends on the browser's site handling for localhost. Expected output is two rendered frames. Security implication: do not infer isolation from appearance. Verify with process inspection in the lab.

## Extended scenario: response policies

A server sets Cross-Origin Resource Policy to restrict who may embed its resources. Cross-Origin Opener Policy isolates a window from cross-origin openers. These headers work with process isolation to reduce shared state. Configure them carefully because they can break legitimate integrations. Test in report-only mode where a reporting mechanism exists.

## Extended scenario: Origin-Agent-Cluster

A multi-tenant application hosts tenants on subdomains of one registrable domain. Same-site isolation may place them in one process. The Origin-Agent-Cluster header asks the browser to give each origin its own cluster. Support varies, so verify in the target browser. Treat it as an additional layer, not a guarantee.

## Extended scenario: side-channel limitations

Isolation reduces shared memory but hardware caches are still shared. Timing attacks remain an active research area. Browsers adjust timers and limit shared features. Developers should avoid exposing sensitive data to page script in the first place. Process isolation is a mitigation, not a cure for a design that puts secrets in the DOM.

## Extended scenario: performance trade-offs

More processes use more memory. Mobile devices may receive different defaults. Enterprise policy can change settings. A security assessment should record the actual configuration rather than assuming desktop defaults. A relaxed setting is a finding only if the threat model requires isolation.

## Final notes

Site isolation places different sites in different renderer processes. It complements origin rules, supports out-of-process frames, and is reinforced by CORB, CORP, and COOP. It reduces side-channel risk but does not eliminate it. Keep the Same-Origin Policy and server-side controls in place.


## Final review notes

Site isolation is a policy decision with a measurable cost. It improves security by removing cross-site data from a renderer. It increases memory use and changes how frames are composed. Different platforms and policies may tune it differently. An assessment should observe the running configuration rather than assume defaults.

The policy uses the site concept, not the origin concept. Two subdomains of one registrable domain are the same site but different origins. They may share a process. The Origin-Agent-Cluster header can request stronger separation, but support varies. Verify in the target browser.

Response policies such as CORB, CORP, and COOP reinforce isolation. They are configured by servers and described in the browser security headers material. None of these controls authenticate a user or authorize an action. Keep server-side checks independent of every browser isolation layer.


## Extended Q&A for isolation

Does site isolation apply to every origin? No. It uses the site concept, so subdomains of one registrable domain may share a process. The Same-Origin Policy still blocks reads between them.

What is a public suffix? A suffix such as com or co.uk that determines which domain is registrable. Browsers use a public suffix list to define sites correctly.

Why did research change the browser architecture? Speculative execution showed that shared process memory and caches could leak data. Moving sites into separate processes removed the most useful shared state.

What is CORB? Cross-Origin Read Blocking prevents certain cross-origin responses from reaching a renderer when they should not be readable. It is a defense in depth layer.

What is COOP? Cross-Origin Opener Policy lets a document isolate its window from cross-origin openers. It reduces shared state between related windows.

Does isolation stop all side channels? No. Hardware caches are still shared. Browsers add other mitigations. Developers should avoid putting secrets in page script.

## Extended scenario: verifying isolation in a lab

An analyst opens a page with three cross-site frames and lists renderer processes. The count should reflect the site boundaries. The exact result depends on the platform and policy. Record what was observed rather than quoting a default. Repeat after changing a policy setting to confirm the effect.

A second test attempts to read a cross-site frame's document from script. It fails regardless of process placement. This confirms that logical origin rules and physical isolation are separate layers. Both must hold for strong separation.


## Final note on observing isolation

Site isolation is a policy with a measurable cost. It places documents from different sites in different renderer processes. It uses the site concept rather than the origin concept, so subdomains of one registrable domain may share a process. An Origin-Agent-Cluster header can request stronger separation where supported.

Verify isolation by inspecting processes in a lab rather than quoting defaults. Platforms and policies differ. Response policies such as CORB, CORP, and COOP reinforce the separation and are configured by servers. None of these controls authenticate a user or authorize an action. Cite the Chromium site isolation documentation, MDN for the response policies, and the Spectre paper, and record the access date for each.

## References

- [Chromium Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/) — Google. Accessed 2026-11-26.
- [Chromium Site Isolation design document](https://chromium.googlesource.com/chromium/src/+/main/docs/site_isolation.md) — Google. Accessed 2026-11-26.
- [MDN: Cross-Origin Resource Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cross-Origin_Resource_Policy) — Mozilla. Accessed 2026-11-26.
- [MDN: Cross-Origin Opener Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy) — Mozilla. Accessed 2026-11-26.
- [MDN: Origin-Agent-Cluster](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Origin-Agent-Cluster) — Mozilla. Accessed 2026-11-26.
- [Spectre Attacks paper](https://spectreattack.com/spectre.pdf) — Kocher et al. 2019. Accessed 2026-11-26.
- [WHATWG HTML Living Standard: origins](https://html.spec.whatwg.org/multipage/origin.html) — WHATWG. Accessed 2026-11-26.
- [OWASP Browser Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Browser_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
