---
title: Spectre and Browser Isolation
aliases:
  - Spectre in the Browser
  - Cross-Origin Isolation
tags:
  - web-security
  - browser-security
  - isolation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Spectre and Browser Isolation

> [!info]+ Key idea
>
> Spectre uses speculative execution to read data through CPU cache timing. In a browser, it threatens data that shares a process with attacker code. Browser isolation and cross-origin isolation separate sites so that secrets are not in the same address space.

## 1. Fundamentals

Spectre is a class of hardware side-channel attacks. A modern processor predicts which branch a program will take and executes instructions ahead of time. If the prediction is wrong, the processor discards the architectural result, but microarchitectural state such as the CPU cache may change. An attacker can measure that change to learn data that should have been inaccessible.

In the browser, JavaScript cannot read arbitrary memory. It can, however, run code in a renderer process that may also hold data from other sites. If attacker code shares a process with a victim document, speculative execution can leak bytes through a timing channel. The defense is to keep sensitive sites in separate processes and to remove high-resolution timers that make the measurement reliable.

The underlying CPU concepts belong in `06-Operating-System-Security/`. This note explains the browser consequence and the controls: site isolation, COOP, and COEP. Related leak techniques are in [[Cross-Origin-Data-Leakage]].

### Key terms

- Speculative execution. Running instructions before it is certain they should run.
- Transient execution. Instructions that execute speculatively and are later discarded.
- Cache side channel. Measuring access time to CPU cache lines to infer data.
- Site isolation. A browser design that places different sites in separate renderer processes.
- Cross-origin isolated. A page state enabled by COOP and COEP together.

## 2. Technical internals

### The speculative leak pattern

A simplified Spectre-style pattern has three parts: train a branch predictor, access a secret-indexed array speculatively, then measure which cache line is fast.

```javascript
// Conceptual pattern only. Not a working exploit.
const size = 4096;
const probe = new Array(size);

function train(valid) {
  // Repeat a branch so the predictor expects 'valid' to be true.
}

function leak(index) {
  train(true);
  if (index < probe.length) {
    // Speculatively touched cache line depends on secret data.
    const dummy = probe[index * 64];
  }
  // Measure access times across probe to find the fast line.
}
```

The code is shown to explain the mechanism, not to provide an exploit. Real exploits need careful cache measurement and knowledge of memory layout. Do not run or adapt such code outside an authorized research lab.

### Why browsers were exposed

Browsers once placed many origins in one renderer process to save memory. Same-Origin Policy was a software boundary inside that process. Spectre showed that a hardware side channel can cross that software boundary. A strict software rule is not enough when both documents share CPU caches and memory.

### Site isolation

Site isolation changes the process model. Chrome places documents from different sites in separate renderer processes, with process-level enforcement of origin rules. A cross-site frame usually gets its own process. If attacker code runs in one process, secrets from another site are not present in its address space.

The unit is a site, not an origin. Two subdomains of the same registrable domain may still share a process. This is a deliberate trade-off between security and resource use. Process internals are covered in [[Site-Isolation]] and [[Renderer-Processes]].

### Cross-Origin-Opener-Policy

COOP controls whether a document can share a browsing context group with cross-origin documents.

```http
Cross-Origin-Opener-Policy: same-origin
```

With `same-origin`, a document opened from another origin cannot keep a script reference to the opener, and vice versa. The two documents are placed in separate groups, which supports process separation. A value of `same-origin-allow-popups` keeps popups that opt out. `unsafe-none` is the permissive default. See [[Cross-Origin-Opener-Policy]].

### Cross-Origin-Embedder-Policy

COEP requires every cross-origin subresource to explicitly opt in.

```http
Cross-Origin-Embedder-Policy: require-corp
```

With this header, the browser blocks cross-origin resources that do not send `Cross-Origin-Resource-Policy` or that are not loaded through CORS. This prevents a page from pulling in cross-origin data that could then share its process. The cost is deployment work: every image, script, frame, and font must be compatible. See [[Cross-Origin-Embedder-Policy]].

### Cross-Origin-Resource-Policy

CORP is the opt-in sent by the resource owner.

```http
Cross-Origin-Resource-Policy: same-origin
```

Other values are `same-site` and `cross-origin`. A resource marked `same-origin` cannot be embedded by other origins in a COEP page. Mark private data resources narrowly. See [[Cross-Origin-Resource-Policy]].

### Cross-origin isolation and timers

When COOP and COEP are both set with the values above, `self.crossOriginIsolated` returns true. This unlocks `SharedArrayBuffer` and high-resolution timers for legitimate use. It sounds odd that timers return, but the isolation requirement means attacker code from another origin is not in the same process. High-resolution timers are useful for measurement and for Spectre, so browsers only expose them in an isolated state.

```javascript
if (self.crossOriginIsolated) {
  console.log("page is cross-origin isolated");
}
```

Browsers also reduced timer precision and added jitter in non-isolated contexts. These changes raise the cost of an attack but do not eliminate all side channels.

## 3. Security analysis

### Threat model

The attacker runs JavaScript in a page the victim visits. The attacker wants to read secret data from another site that is processed in the same renderer process. The attacker relies on speculative execution and a measurable cache channel.

### Root cause

Hardware optimization creates observable microarchitectural state. Browser process sharing gave attacker code and victim data a shared execution environment.

### Prerequisites for exploitation

- Attacker code and victim data in the same process or sharing accessible cache state.
- A branch or prediction mechanism the attacker can influence.
- A sufficiently precise timing source.
- Knowledge of the target data layout in many practical variants.

### Impact

Leakage of memory bytes that may include tokens, form values, or page content. In a browser context, the realistic impact is information disclosure that supports further attacks. Full arbitrary memory read is not a simple JavaScript exploit and requires detailed conditions.

### Detection

- Check whether sensitive pages send COOP and COEP.
- Verify process separation in browser task manager or tracing tools in a lab.
- Read `self.crossOriginIsolated` from page script.
- Review third-party embeds for CORP compatibility before enabling COEP.
- Follow vendor advisories when new speculative execution variants are published.

### Defense layers

1. Keep browsers updated. Vendors ship mitigations for new variants.
2. Use site isolation, which is on by default in major browsers.
3. Set `Cross-Origin-Opener-Policy: same-origin` on sensitive pages.
4. Set `Cross-Origin-Embedder-Policy: require-corp` after an asset inventory.
5. Send `Cross-Origin-Resource-Policy: same-origin` on private resources.
6. Avoid co-locating highly sensitive data with untrusted content in the same site.
7. Reduce reliance on ambient credentials, because leaked tokens are most useful when they are long-lived. See [[Token-Theft-and-Storage]].

### Limitations

Site isolation is per site, not per origin, so sibling subdomains may still share a process. COEP deployment can break third-party content. These defenses address known cache-timing variants, but hardware research continues. Do not claim that a browser is immune to all side channels.

## 4. Practical implementation

The following commands inspect isolation headers on a local server. They do not attempt a Spectre exploit.

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Resource-Policy: same-origin
```

Add these headers in a local handler and confirm them with `curl`.

```python
# isolation_server.py - local header test on 127.0.0.1:8088.
from http.server import BaseHTTPRequestHandler, HTTPServer

PAGE = b"<!doctype html><title>isolation lab</title><p>dummy page</p>"

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Cross-Origin-Opener-Policy", "same-origin")
        self.send_header("Cross-Origin-Embedder-Policy", "require-corp")
        self.send_header("Cross-Origin-Resource-Policy", "same-origin")
        self.send_header("Content-Length", str(len(PAGE)))
        self.end_headers()
        self.wfile.write(PAGE)

HTTPServer(("127.0.0.1", 8088), Handler).serve_forever()
```

This server returns a dummy page with all three headers. The COEP value blocks cross-origin subresources that do not opt in, so keep the page self-contained.

```bash
python isolation_server.py
curl -I http://127.0.0.1:8088/
```

The `-I` flag shows response headers only. Expect the three isolation lines in the output.

```html
<!doctype html><html><body>
<pre id="status"></pre>
<script>
  document.getElementById("status").textContent =
    "crossOriginIsolated: " + self.crossOriginIsolated;
</script>
</body></html>
```

Save this snippet as the page body or open it through the server. On `localhost` or `127.0.0.1` with the headers above, the value should be true. In another context, it may be false.

> [!note]+ Illustrative result
>
> The value of `crossOriginIsolated` depends on browser version and on whether all embedded resources pass COEP checks. Record what your browser reports.

## 5. Advanced topics

### Process model trade-offs

More processes improve isolation but use more memory. Browsers group related sites and use heuristics for low-memory devices. Security-sensitive applications should not assume a dedicated process on every device. Test on the hardware your users have.

### Relationship to XS-Leaks

Cross-origin isolation helps against both Spectre-style attacks and some cross-site leaks because it removes cross-window references and shared processes. It does not fix application logic that exposes sensitive state through an authenticated endpoint. Combine it with the controls in [[Cross-Origin-Data-Leakage]].

### Standards status

The style guide notes that RFC 9846 from July 2026 obsoletes RFC 8446 as the current TLS 1.3 specification. Transport security and process isolation are separate layers. A site can use TLS 1.3 and still need COOP and COEP to isolate its documents.

## Summary

Spectre turns speculative execution and cache timing into a read channel. Browsers answer with site isolation and cross-origin isolation. Keep browsers updated, set COOP and COEP, mark private resources with CORP, and verify with local header checks. Do not claim complete immunity to side channels.

## Worked Case Study: Two Sites in One Renderer

Imagine an older browser that places a bank page and an attacker page in the same renderer process because they were opened from the same window. The attacker page runs a measurement loop. The bank page holds a session token in memory. Speculative execution in the shared process can leave cache traces that depend on a byte of that token. The attacker measures cache access times and reconstructs bytes one at a time.

```mermaid
flowchart TD
  A["Attacker page in renderer"] --> S["Speculative transient execution"]
  S --> C["Cache state changes by secret byte"]
  C --> T["Attacker measures access time"]
  T --> B["Byte reconstructed"]
  A -.-> SI["Site isolation moves bank to another process"]
  SI -.-> COOP["COOP removes shared window group"]
  COOP -.-> COEP["COEP blocks cross-origin inclusion"]
```

Site isolation is the decisive control because the secret is no longer in the attacker's address space. COOP and COEP add separation at the document and resource levels. Updated browsers reduce timer precision as another layer.

### Why this is not a simple JavaScript exploit

Real Spectre exploitation from JavaScript requires detailed knowledge of memory layout, a reliable cache channel, and a suitable speculation primitive. Browsers have changed many of these conditions. The case study explains the security model, not a working attack. Do not attempt to build a memory disclosure tool from this description.

## Deployment of Cross-Origin Isolation

Roll out isolation in stages.

1. Inventory every cross-origin subresource, including images, fonts, scripts, frames, and workers.
2. Add `Cross-Origin-Opener-Policy: same-origin` in report-only mode and review violations.
3. Add `Cross-Origin-Resource-Policy` headers to resources you own.
4. Enable `Cross-Origin-Embedder-Policy: require-corp` on a staging route first.
5. Verify that `self.crossOriginIsolated` is true and that all assets load.
6. Enable the headers in production and keep monitoring.

Third-party resources that do not send CORP headers must be served through a same-origin proxy or removed. Each proxy adds operational cost, so keep the list small and document why each one exists.

### Common mistakes

- Setting COEP without checking third-party assets, which breaks images and frames.
- Using `unsafe-none` for COOP because a popup flow needs opener access.
- Assuming site isolation is per origin. It is per site, so sibling subdomains may share a process.
- Believing isolation removes all side channels. Research continues.
- Forgetting that HSTS and TLS do not change process boundaries.

## Comparison Table

|Control|Separates processes|Removes window references|Requires asset changes|
|---|---|---|---|
|Site isolation|Yes|Partly|No|
|COOP|Supports separation|Yes|No|
|COEP|Supports separation|No|Yes|
|CORP|No|No|Yes for marked resources|
|Timer reduction|No|No|No|

Use vendor defaults plus explicit headers. Do not disable site isolation flags in production for compatibility.

## Summary Table

|Threat|Primary control|
|---|---|
|Cross-process memory leakage|Site isolation|
|Cross-window reference abuse|COOP|
|Cross-origin resource inclusion|COEP and CORP|
|High-resolution timing in non-isolated pages|Timer clamping|

## Extended Discussion

### Speculative Execution Without the Hardware Detail

A processor predicts the outcome of a branch and starts executing the likely path. If the prediction is wrong, the architectural results are discarded, so the program sees no change. However, microarchitectural structures such as caches retain traces of the transient work. Later code can measure those traces. The important security point is that a software rule such as the Same-Origin Policy does not constrain transient execution.

This is why the browser answer is physical separation. If victim data is not in the attacker process, transient code cannot touch it. Software boundaries inside one process are not enough against this class.

### Timer Precision as a Mitigation

High-resolution timers make cache measurements easier. Browsers reduced timer precision and added jitter for non-isolated pages. This raises the cost of an attack but does not prove safety. Cross-origin isolated pages regain high-resolution timers because their process boundary provides the real defense. Do not interpret the availability of precise timers as a vulnerability by itself.

### Process Model Nuances

Site isolation separates sites, not every origin. Two subdomains of the same registrable domain may share a process. An application that handles highly sensitive data should avoid hosting untrusted content on a sibling subdomain. Use a separate registrable domain for user-generated content when the threat model requires it.

Browsers may collapse processes on low-memory devices. Security-sensitive applications should test on the hardware their users actually have rather than assuming desktop-class resources.

### COOP Values Compared

- `same-origin` is the strict value. Documents from other origins cannot share a group.
- `same-origin-allow-popups` keeps popups from other origins in a group while still isolating the opener. Use it only when a popup flow requires it.
- `unsafe-none` is the default and provides no isolation.

A value of `same-origin` on sensitive pages is a reasonable baseline. Verify payment and identity flows because those often use popups.

### COEP and Resource Ownership

`require-corp` means a cross-origin resource must opt in. A resource you own can send `Cross-Origin-Resource-Policy: same-origin`. A resource served through CORS is also allowed. A third-party resource that sends neither blocks the page. The migration is therefore an inventory exercise as much as a header change.

### Testing Matrix

|Check|Expected result|
|---|---|
|COOP header present on sensitive pages|Opener reference unavailable cross-origin|
|COEP header present|Non-opted resources blocked|
|CORP on private assets|Other origins cannot embed them|
|self.crossOriginIsolated|True on a compliant page|
|Fresh browser profile|Isolation state persists across loads|

Run the checks on a local server. Record browser version and any blocked resources.

### Self-Check Questions

1. Why does a software boundary not stop Spectre? Transient execution can observe cache state across software boundaries in a shared process.
2. What does site isolation change? It moves sites into separate renderer processes.
3. Which two headers create cross-origin isolation? COOP `same-origin` and COEP `require-corp`.
4. Why do isolated pages regain high-resolution timers? The process boundary provides the defense.
5. Is site isolation per origin? No, it is per site.

### Operational Guidance

Start with an asset inventory and a report-only COOP rollout. Add CORP headers to owned resources before enabling COEP. Test in staging with the exact browser versions your users run. Keep a documented list of exceptions and review it each release. Never disable site isolation flags in a production profile for convenience.

## Key Takeaways

Spectre is a hardware side channel that bypasses software isolation inside a shared process. Browser defenses are physical separation and reduced measurement ability. Site isolation puts different sites in separate renderer processes. COOP removes cross-window references, and COEP with CORP controls which cross-origin resources a page can include. Together they create cross-origin isolation, which is visible through `self.crossOriginIsolated`.

Deploy headers in stages after a full asset inventory. Third-party resources without CORP or CORS will break under COEP, so proxy or remove them. Test with the browser versions your users run, and never disable isolation flags in production. Remember that site isolation is per site, not per origin, and that research continues. Do not claim immunity to all side channels.

The lab verifies headers and isolation state only. It does not attempt a memory disclosure exploit. Record what you observed and note the browser version. That is the correct evidence for this topic.

## Quick Review

Answer these prompts aloud. Explain why a software boundary is not enough against transient execution. Name the browser design that moves sites into separate processes. State the two headers that create cross-origin isolation. Explain what `self.crossOriginIsolated` reports. Explain why COEP needs an asset inventory. State whether site isolation is per origin or per site. Explain why timer reduction is a mitigation and not a complete fix. Then run the local header check and confirm the isolation state in your browser. Record the browser version and the value you observed. This closes the loop between theory and evidence.

## Final Review

State the chain from hardware to header in your own words. Speculative execution leaves cache traces. A shared process lets unrelated code measure them. Site isolation removes the shared address space. COOP removes shared window references. COEP and CORP stop unapproved cross-origin inclusion. Updated browsers reduce timer precision as another layer. Each step addresses a different part of the problem, so none is a complete fix alone. Record this chain in your notes with the browser version you tested.

## References

- [Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf) — Kocher et al. 2019. Accessed 2026-11-26.
- [Cross Origin Isolation](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts#cross-origin_isolated) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Cross-Origin-Opener-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Cross-Origin-Embedder-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Embedder-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Site Isolation for web developers](https://developer.chrome.com/blog/site-isolation) — Google Chrome Developers. Accessed 2026-11-26.
- [Cross-Origin-Resource-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Resource-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
