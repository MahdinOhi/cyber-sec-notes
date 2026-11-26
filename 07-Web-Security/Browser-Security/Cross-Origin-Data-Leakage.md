---
title: Cross-Origin Data Leakage
aliases:
  - XS-Leaks
  - Cross-Site Leaks
tags:
  - web-security
  - browser-security
  - xs-leaks
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cross-Origin Data Leakage

> [!info]+ Key idea
>
> Cross-site leaks let an attacker page infer private data about a user on another site by observing side effects. The Same-Origin Policy blocks reading the response body, but timing, cache state, frame counts, and error events still carry information. Isolation headers reduce these signals.

## 1. Fundamentals

Cross-origin data leakage, often called XS-Leaks or cross-site leaks, is a family of techniques that extract information through browser side channels instead of direct reads. The attacker cannot read the target's response because of the Same-Origin Policy. Instead, the attacker asks the browser to make a request and measures something observable: how long it took, whether an error fired, how many frames loaded, or whether a resource came from cache.

A simple example: a search endpoint returns a different response size or timing depending on whether a record exists. An attacker page requests the endpoint as an image or a script and measures the load event. From the difference, the attacker learns whether the record exists for the victim. The response content is never read.

The base policy is explained in [[Same-Origin-Policy]] and related attacks in [[Cross-Origin-Requests]]. This note examines the leak family and the controls that close it.

### Why the leaks exist

Browsers are shared environments. Many resources are cached across sites, windows can reference other windows, and loading a resource produces observable events. These behaviors are useful for performance and compatibility. They become security problems when a page can use them as a measurement tool against another origin.

### Key terms

- Side channel. An indirect source of information, such as timing or cache state.
- Oracle. A mechanism that answers a yes or no question through an observable difference.
- Cache probing. Testing whether a resource is cached to learn about a prior visit.
- Frame counting. Reading `window.length` on a cross-origin window to count its frames.
- COOP, COEP, CORP. Cross-Origin Opener Policy, Embedder Policy, and Resource Policy.

## 2. Technical internals

### Timing-based leaks

An attacker measures the time a cross-origin request takes. If the server performs a slower task when a condition is true, the timing difference becomes an oracle. Network jitter makes this noisy, so attackers take many samples.

```javascript
// Illustrative timing probe against a local endpoint only.
const start = performance.now();
const img = new Image();
img.onload = img.onerror = () => {
  const elapsed = performance.now() - start;
  console.log("observable duration:", Math.round(elapsed));
};
img.src = "http://127.0.0.1:8070/search?q=dummy";
```

The image cannot be read, but its load or error event and timing are visible. A site that returns different response sizes for different queries can leak information this way.

### Error event leaks

A request to a protected endpoint may produce different error behavior depending on the user's state. An attacker can detect load versus error events for scripts, stylesheets, and images. For example, a page that is only visible to logged-in users may load successfully while an unauthorized page fails.

### Frame counting

A cross-origin window still exposes some properties. `window.length` returns the number of child frames and is readable across origins. If a site creates an iframe only when a user is logged in, an attacker who opens that site can count frames and infer the login state.

```javascript
const w = window.open("https://target.example/account", "_blank");
setTimeout(() => {
  console.log("frame count:", w.length);
}, 1000);
```

COOP blocks this by placing the target in a different browsing context group, so the reference becomes inaccessible.

### Cache-based leaks

Browsers cache resources across origins. If a resource is cached after a victim visits a page, an attacker can test for its presence by measuring load time or by checking timing differences. Cache partitioning and network partition keys reduce cross-site cache sharing.

### History and navigation leaks

The browser history and the `:visited` CSS selector historically exposed visited links. Modern browsers restrict `:visited` styling to color and add partitioning, but related techniques still appear in research. Treat history as a potential side channel and avoid encoding sensitive state in URL paths when possible.

### Isolation headers

Three response headers work together:

- `Cross-Origin-Opener-Policy: same-origin` prevents other origins from keeping window references to the page.
- `Cross-Origin-Embedder-Policy: require-corp` requires embedded cross-origin resources to opt in with CORP or CORS.
- `Cross-Origin-Resource-Policy: same-origin` tells the browser not to share a resource with other origins.

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Resource-Policy: same-origin
```

When the first two are set together, the page becomes cross-origin isolated. This enables powerful APIs such as `SharedArrayBuffer` and provides stronger protection against some leaks. See [[Cross-Origin-Opener-Policy]], [[Cross-Origin-Embedder-Policy]], and [[Cross-Origin-Resource-Policy]].

### SameSite cookies

XS-Leaks often require the victim's cookies to be attached to the request. SameSite=Lax blocks cookies on many cross-site subrequests, which removes the authenticated state the attacker wants to measure. Strict is stronger. See [[Cookie-Attributes]].

## 3. Security analysis

### Threat model

The attacker controls a page the victim visits. The attacker wants to learn private information about the victim on another site: login state, account details, search results, or message content. The attacker can cause requests and observe side effects but cannot read responses.

### Root cause

The browser exposes observable differences between successful and failed, fast and slow, or cached and uncached operations. Applications encode sensitive state in those differences.

### Prerequisites for exploitation

- A target request whose observable behavior depends on private state.
- A way to trigger that request from the attacker page.
- Enough measurement stability to distinguish outcomes.
- Cookies attached to the request in many cases.

### Impact

Information disclosure that can support account enumeration, private data inference, and preparation for targeted attacks. XS-Leaks rarely give full account takeover alone. They are powerful when chained with other flaws.

### Detection

- Review endpoints for behavior differences based on user state that are visible through status codes, response sizes, or timing.
- Test from a local attacker page whether cross-origin timing or error events reveal differences.
- Check response headers for COOP, COEP, and CORP.
- Look for sensitive state encoded in URLs that can be used as probe targets.
- Follow public XS-Leak test suites in a lab environment only.

### Defense layers

1. Set `Cross-Origin-Opener-Policy: same-origin` on sensitive pages.
2. Set `Cross-Origin-Embedder-Policy: require-corp` and add CORP headers to your resources.
3. Use `Cross-Origin-Resource-Policy: same-origin` or `same-site` on private resources.
4. Set session cookies to SameSite=Lax or Strict.
5. Avoid state-dependent response differences for unauthenticated or cross-site requests.
6. Add CSRF tokens and origin checks so cross-site requests cannot reuse credentials meaningfully.
7. Use fetch metadata to reject cross-site subresource requests.
8. Consider cross-origin isolation for applications that handle highly sensitive data.

### Limitations

Enabling COEP can break third-party embeds that do not send CORP headers. It requires a migration plan and testing. Isolation headers do not fix an application that deliberately exposes sensitive information to any authenticated request. Timing leaks remain difficult to eliminate completely, so reduce the value of the signal instead.

## 4. Practical implementation

This local demo shows a timing probe between two loopback origins. It uses dummy data and never contacts a public site.

```python
# target.py - dummy endpoint on 127.0.0.1:8070.
from http.server import BaseHTTPRequestHandler, HTTPServer
import time

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if "secret=dummy" in self.path:
            time.sleep(0.05)  # Artificial delay creates an observable difference.
            body = b"result"
        else:
            body = b"result"
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        # Compare with and without these headers to see their effect.
        self.send_header("Cross-Origin-Resource-Policy", "same-origin")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("127.0.0.1", 8070), Handler).serve_forever()
```

The endpoint adds a small delay when a dummy query is present. CORP blocks other origins from embedding the response when enabled. Remove the header to observe the leak.

```html
<!-- attacker.html served on 127.0.0.1:8071 -->
<!doctype html><html><body>
<h1>Local XS-Leak probe</h1>
<pre id="out"></pre>
<script>
  async function probe(query) {
    const start = performance.now();
    try {
      await fetch("http://127.0.0.1:8070/?secret=" + query, {
        mode: "no-cors"
      });
    } catch (e) {
      // A CORP or CORS failure is itself an observable signal.
    }
    return Math.round(performance.now() - start);
  }

  (async () => {
    const a = await probe("dummy");
    const b = await probe("other");
    document.getElementById("out").textContent =
      "dummy: " + a + " ms, other: " + b + " ms";
  })();
</script>
</body></html>
```

The script times two requests and prints the durations. With the delay present, the first number is larger. With CORP enforced, the fetch may fail, which is also observable. This is why CORP must be combined with other controls.

```bash
python target.py
python -m http.server 8071 --bind 127.0.0.1 --directory ./lab_probe
```

Run the commands in separate terminals and open the attacker page.

> [!note]+ Illustrative output
>
> The printed times are examples of what the code can show. Real timings vary by machine. Do not treat any number here as captured evidence.

## 5. Advanced topics

### Cache partitioning

Browsers now partition caches by top-level site, so a resource cached while visiting one site is not reused when visiting another. This reduces many classic cache probes. Attackers have adapted with other signals, so partitioning is a mitigation, not a complete fix.

### Relationship to Spectre

Spectre-style attacks also use timing, but at the CPU cache level inside a process. Cross-origin isolation reduces both classes by separating processes and blocking shared memory. See [[Spectre-and-Browser-Isolation]].

### Enterprise deployment

Rolling out COOP and COEP usually starts with a report-only phase for COOP and an inventory of all cross-origin assets for COEP. Third-party scripts, images, and frames must send CORP or be served with CORS. Document the exceptions and keep them minimal.

## Summary

XS-Leaks turn browser side effects into information. Same-Origin Policy does not stop them. Use COOP, COEP, CORP, SameSite cookies, fetch metadata checks, and reduce state-dependent response differences. Test only with local origins and dummy data.

## Worked Case Study: Inferring a Private Search Result

A local service exposes a search endpoint. When a record exists, the handler performs a slower lookup and returns a slightly larger response. When it does not exist, it returns quickly. An attacker page on another origin cannot read the response body, but it can time a request and observe the load event. After many samples, the difference reveals whether the record exists for the victim.

```mermaid
flowchart TD
  A["Attacker page sends probe"] --> S["Target endpoint uses cookies"]
  S --> D["Response time depends on private state"]
  D --> M["Attacker measures observable difference"]
  M --> I["Attacker infers private fact"]
  S -.-> SS["SameSite blocks cookies on cross-site probe"]
  D -.-> UF["Make behavior uniform"]
  A -.-> FM["Fetch metadata rejects cross-site request"]
```

The strongest control is to remove the difference, because timing noise can be averaged out. Cookie and fetch controls reduce the attacker's ability to reach the authenticated state in the first place.

### Measuring carefully

Use many samples and compare the median, not a single run. Network and machine noise create false positives. In the local demo, the artificial delay is large so the difference is obvious. Real differences are often small and require statistical work. Record the number of samples and the observed distribution in your notes.

## Detection and Defense Engineering

Detection from the defender side is hard because an XS-Leak looks like normal traffic. Useful signals include many repeated requests to one endpoint from a page context, unusual `Sec-Fetch-Dest` values, and patterns that match known probe tools on an authorized test network.

Defense engineering follows a hierarchy.

1. Remove the state-dependent difference where possible.
2. Set SameSite cookies so cross-site probes are unauthenticated.
3. Use fetch metadata to reject cross-site subresource requests.
4. Deploy COOP to remove cross-window references such as frame counts.
5. Deploy COEP and CORP to prevent cross-origin resource inclusion.
6. Avoid encoding sensitive state in URLs that can be used as probe targets.

### Common mistakes

- Believing the Same-Origin Policy prevents all leaks. It blocks reads, not side effects.
- Enabling COEP without inventorying third-party assets, which breaks pages.
- Assuming cache partitioning eliminates every cache probe.
- Treating a single timing difference as proof without repeated samples.
- Forgetting that an unauthenticated endpoint can still leak information about the site's structure.

## Comparison Table

|Technique|Observable signal|Primary mitigation|
|---|---|---|
|Timing|Request duration|Uniform behavior, SameSite|
|Frame counting|window.length|COOP|
|Error events|Load versus error|SameSite, fetch metadata|
|Cache probing|Load speed or hit|Cache partitioning, CORP|
|Navigation history|Visit styling or redirects|Partitioning, careful URLs|

No single header covers the table. Combine cookie policy, isolation headers, and application design.

## Summary Table

|Header|Removes window references|Controls resource inclusion|
|---|---|---|
|COOP|Yes|No|
|COEP|No|Yes|
|CORP|No|Yes for marked resources|

Use all three on sensitive applications after a staged rollout.

## Extended Discussion

### The Oracle Concept

Every XS-Leak needs an oracle: a question the attacker can ask whose answer changes an observable property. The question is usually about private state, such as "is this user logged in" or "does this record exist." The observable property may be elapsed time, an error event, a frame count, a cache hit, or a response size. The Same-Origin Policy blocks reading the content, but it does not remove the observable property.

Defenders can break an oracle in two ways. Remove the answer, for example by making all responses identical. Remove the observation, for example by blocking cross-site requests or cross-window references. The first is an application change; the second is a browser policy. Use both.

### Statistical Nature of Timing

A single timing measurement is noisy. CPU load, network conditions, and caching all add variation. Attackers reduce noise by taking many samples and comparing distributions. Defenders should not rely on jitter alone. Adding random delay is a weak control because repeated samples average it out. Uniform behavior is stronger because it removes the signal at the source.

### Cache Partitioning in Detail

Browsers increasingly partition caches by top-level site and by other keys. A resource cached while visiting one site is not reused when visiting another. This breaks classic cache probes that relied on a shared image cache. Partitioning is a browser-level mitigation that users get by updating. It does not help if the application itself exposes a cache-like endpoint that returns state-dependent responses.

### Frame Counting and Opener References

`window.length` is readable across origins by design. If a site creates a frame only for logged-in users, that count becomes a login oracle. COOP removes the reference entirely by placing the document in a separate browsing context group. Test the behavior in devtools: after enabling COOP, an opener should not be able to read properties of the opened cross-origin window.

### Detection Challenges

XS-Leak traffic looks like normal browsing. There is no obvious malicious payload. Useful defensive signals include a high rate of repeated requests to one endpoint, unusual destination headers, and a pattern of requests that stops after a fixed number of samples. These signals are weak on their own. Combine them with known probe tooling in authorized tests rather than expecting a clean production alert.

### Testing Matrix in a Local Lab

|Probe|Observable|Control that closes it|
|---|---|---|
|Timing of a search request|Duration|Uniform response behavior|
|Error event on a private page|Load versus error|SameSite and origin checks|
|Frame count of an account page|window.length|COOP same-origin|
|Cache hit on a private asset|Load duration|CORP and partitioning|
|Referrer of an outgoing link|Request header|Referrer-Policy|

Run each probe from a second local origin with dummy data. Record whether the observable remains after each control is enabled. A control that closes one row may not close the others.

### Self-Check Questions

1. Does the Same-Origin Policy prevent timing leaks? No. It blocks reads, not measurement.
2. Why is random delay a weak defense? Repeated samples average it out.
3. What does COOP add? It removes cross-window references by separating browsing context groups.
4. What does COEP require of subresources? CORP headers or a CORS grant.
5. Why do defenders remove state-dependent differences? It removes the oracle itself.

### Operational Trade-offs

Enabling COEP can break third-party images, fonts, and frames that do not opt in. Inventory everything first. Serve your own assets with CORP headers and proxy or remove third-party assets that cannot comply. Keep an exception list small and review it regularly. A site with many embedded partners may need a longer migration, which is acceptable if the rollout is staged and measured.

## Key Takeaways

Cross-site leaks are measurement attacks. The Same-Origin Policy protects response content, not timing, error events, frame counts, or cache state. An attacker turns a difference in those observables into an answer about private state. Defense works at two points: remove the state-dependent difference in the application, or remove the attacker's ability to observe and authenticate the request. SameSite cookies, COOP, COEP, CORP, and fetch metadata cover the second point. Application uniformity covers the first.

Because traffic looks normal, detection is weak. Spend effort on prevention and on staged header rollout rather than expecting a clean alert. Inventory third-party assets before enabling COEP. Test every mitigation in each supported browser with dummy data, and record the remaining observable signals in your notes. A residual signal is not a failure if the leaked information is no longer valuable.

When you write a finding, describe the oracle precisely. Name the request, the observable, and the private fact. Without those three parts, a claim of a cross-site leak is not verifiable.

## Quick Review

State the answer to each question in one sentence before reading on. A cross-site leak needs an oracle and an observable. The Same-Origin Policy stops content reads but not side channels. SameSite cookies remove authentication from many cross-site probes. COOP removes cross-window references such as frame counts. COEP requires cross-origin resources to opt in before inclusion. CORP is the opt-in sent by the resource owner. Fetch metadata lets a server reject cross-site subrequests. Application uniformity removes the oracle itself. No single control covers every technique, so combine them and verify with local tests. Record the browser version and the exact observable you measured in each experiment.

## References

- [XS-Leaks Wiki](https://xsleaks.dev/) — XS-Leaks community. Accessed 2026-11-26.
- [Cross-Origin-Opener-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Cross-Origin-Embedder-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Embedder-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Cross-Origin-Resource-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Resource-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Fetch Metadata Request Headers](https://www.w3.org/TR/fetch-metadata/) — World Wide Web Consortium. Accessed 2026-11-26.
