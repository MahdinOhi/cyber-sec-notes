---
title: Mixed Content in the Browser
aliases:
  - Mixed Content
  - HTTP Resources on HTTPS Pages
tags:
  - web-security
  - browser-security
  - tls
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Mixed Content in the Browser

> [!info]+ Key idea
>
> Mixed content happens when an HTTPS page loads a resource over HTTP. The browser treats passive resources such as images as a privacy risk and active resources such as scripts as a full security risk. Current browsers block or upgrade most mixed content automatically.

## 1. Fundamentals

An HTTPS page protects the connection between the browser and the site. If that page loads an image, script, style, or frame over plain HTTP, the protection is incomplete. The HTTP resource travels without encryption and without integrity. A network attacker can read it, modify it, or replace it. This situation is called mixed content.

The browser distinguishes two kinds:

- Passive mixed content, also called display content. Images, audio, and video can be observed or altered, but they cannot directly run code in the page. The main risk is privacy leakage and visual deception.
- Active mixed content. Scripts, stylesheets, iframes, fonts, and fetch requests can change the page or run code. A modified script runs with the page's origin. This is a full compromise of the page.

TLS fundamentals and certificate validation are covered in `01-Networking-Fundamentals/`. This note focuses on browser behavior and site-level controls such as HSTS and `Upgrade-Insecure-Requests`, both also summarized in [[HSTS]].

### Why mixed content matters

HTTPS gives three guarantees: confidentiality, integrity, and authentication. An HTTP subresource has none of them. If a script is loaded over HTTP, a network attacker can replace it with their own code. That code runs in the secure page's origin, so it can read page data and send authenticated requests. The lock icon may still appear, which makes the attack deceptive.

### Key terms

- Secure context. A context where the page was loaded over HTTPS and meets browser requirements for powerful APIs.
- Upgradable content. A mixed request that the browser rewrites from HTTP to HTTPS before sending.
- Blockable content. A mixed request the browser refuses to send.
- HSTS. HTTP Strict Transport Security, a header that tells the browser to use HTTPS for a host.
- CSP upgrade directive. A Content Security Policy rule that rewrites insecure resource URLs.

## 2. Technical internals

### Browser handling rules

Modern browsers apply a tiered policy:

- Active content such as scripts is blocked when loaded over HTTP from an HTTPS page.
- Passive content such as images is automatically upgraded to HTTPS. If the upgrade fails, the browser may block the resource.
- Navigational links from HTTPS to HTTP are generally allowed, but the browser shows warnings.

```html
<!-- Mixed content on an HTTPS page -->
<img src="http://cdn.example.test/logo.png">   <!-- passive: upgraded or blocked -->
<script src="http://cdn.example.test/app.js"></script> <!-- active: blocked -->
<link rel="stylesheet" href="http://cdn.example.test/style.css"> <!-- active: blocked -->
```

The console reports details for each blocked or upgraded request. The page may still render, but with missing scripts or styles.

### Secure alternatives

Every HTTP URL in the page should become HTTPS. If a resource host does not support HTTPS, serve a local copy from the same origin or remove the resource.

```html
<!-- Secure version -->
<img src="https://cdn.example.test/logo.png">
<script src="/static/app.js"></script>
<link rel="stylesheet" href="/static/style.css">
```

Using same-origin paths avoids cross-origin dependency entirely when possible. A strict CSP can enforce this. See [[CSP-Architecture]].

### HSTS

The `Strict-Transport-Security` header tells the browser to use only HTTPS for the host for a given time. It converts HTTP links to HTTPS before the request leaves the browser. This prevents protocol downgrade and reduces mixed content.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

`max-age` is the number of seconds the rule applies. `includeSubDomains` extends it to all subdomains, which can break hosts that still use HTTP. `preload` asks browser vendors to include the site in a built-in list; use it only after confirming every subdomain supports HTTPS. HSTS is ignored over plain HTTP, so the first HTTPS response must set it.

### Upgrade-Insecure-Requests

The `Upgrade-Insecure-Requests: 1` request header tells the server that the client prefers HTTPS. The browser sends it on navigations when it can upgrade mixed content. A server can respond with a CSP that keeps the site secure.

```http
Content-Security-Policy: upgrade-insecure-requests
```

This directive makes the browser rewrite insecure resource URLs to HTTPS before requesting them. It is useful during migration when a site has many old HTTP URLs. It does not fix resource hosts that cannot serve HTTPS, and it does not protect top-level navigations. Combine it with HSTS.

### block-all-mixed-content

The `block-all-mixed-content` directive tells the browser to refuse every mixed resource. It is the strict option. Do not use it together with `upgrade-insecure-requests`, because the upgrade rule takes precedence and the combination is confusing. Use one policy per page.

```http
Content-Security-Policy: block-all-mixed-content
```

### Reporting

CSP report-only mode can reveal mixed content before enforcement. A `report-uri` or `report-to` destination receives violation reports that list the blocked URL. Use this to find legacy resources without breaking the page. See [[CSP-Report-Only]].

## 3. Security analysis

### Threat model

A network attacker controls the path between the browser and a resource host. The victim loads an HTTPS page that references an HTTP resource. The attacker reads or modifies that resource.

### Root cause

The page trusts a resource based on its content type rather than its transport. A script from HTTP is treated with the same authority as a script from HTTPS, even though it arrived without integrity.

### Prerequisites for exploitation

- An HTTPS page with at least one HTTP subresource.
- A network position that allows interception or modification.
- For full compromise, an active resource such as a script or frame.
- A browser that does not already block or upgrade the resource.

### Impact

Passive mixed content leaks viewing behavior and can alter images to deceive users. Active mixed content can run attacker script in the page origin, leading to session theft, data exfiltration, and further attacks. Even blocked content can break functionality and create a denial of service for users.

### Detection

- Open the browser console on an HTTPS page and look for mixed content warnings.
- Search source and templates for `http://` URLs.
- Use CSP report-only with a reporting endpoint to collect blocked URLs.
- Crawl the site in a staging environment and list every insecure resource reference.
- Check response headers for HSTS and upgrade directives.

### Defense layers

1. Replace all `http://` resource URLs with `https://` or same-origin paths.
2. Send `Strict-Transport-Security` with a long `max-age` after verifying subdomain support.
3. Send `Content-Security-Policy: upgrade-insecure-requests` during migration.
4. Use `block-all-mixed-content` when no upgrade is needed.
5. Publish the site in browser preload lists only after full verification.
6. Use Subresource Integrity for third-party scripts so content changes are detected.
7. Monitor CSP reports and console errors in staging and production.

### Limitations

HSTS does not help a first visit over HTTP, and it cannot be set from an HTTP response. `upgrade-insecure-requests` may silently redirect resources to a host that does not support HTTPS, causing failures. `preload` is hard to reverse, so test `includeSubDomains` carefully. Older browsers may not enforce the newest rules.

## 4. Practical implementation

The following local demonstration shows the idea without contacting any outside host. You can generate a self-signed certificate for `localhost` and serve one page over HTTP and one over HTTPS.

```bash
# Generate a local self-signed certificate for demonstration only.
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout localhost.key -out localhost.crt -days 1 \
  -subj "/CN=localhost"
```

This command creates a one-day certificate and private key for `localhost`. A self-signed certificate is not trusted by browsers, so you must accept a warning in the local test. Never use it outside the lab. The `-nodes` option leaves the key unencrypted for the demo.

```html
<!-- secure-page.html served over https://localhost:8443 -->
<!doctype html><html><body>
<h1>Local mixed content demo</h1>
<!-- Passive resource referenced over plain HTTP -->
<img src="http://localhost:8080/dummy.png" alt="dummy">
<!-- Active resource referenced over plain HTTP -->
<script src="http://localhost:8080/dummy.js"></script>
</body></html>
```

Open this page in a browser. The image is a dummy file you create locally. The script should be blocked with a console warning. Then change both URLs to `https://localhost:8443/` and reload. The resources load from the secure origin.

```python
# serve.py - two local servers, HTTP on 8080 and HTTPS on 8443.
import http.server, ssl

class H(http.server.SimpleHTTPRequestHandler):
    pass

http.server.ThreadingHTTPServer(("127.0.0.1", 8080), H).serve_forever()

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain("localhost.crt", "localhost.key")
https = http.server.ThreadingHTTPServer(("127.0.0.1", 8443), H)
https.socket = ctx.wrap_socket(https.socket, server_side=True)
https.serve_forever()
```

Run the script from the folder containing the HTML and certificate files. The first server handles HTTP on port 8080, and the second wraps a socket with TLS on port 8443. Use `https://localhost:8443/secure-page.html`, not `127.0.0.1`, because the certificate name is `localhost`.

```bash
# Check the response headers from the local HTTPS server.
curl -k -I https://localhost:8443/secure-page.html
```

The `-k` flag skips certificate verification, which is acceptable only for this self-signed local certificate. `curl -I` requests headers only. Expect no HSTS or CSP lines until you add them in the handler with `self.send_header`. Look for the lines you added after you update the code.

> [!note]+ Illustrative result
>
> The browser's exact warning text depends on its version. Do not treat the wording as fixed. Record what your browser shows.

## 5. Advanced topics

### Migration playbook

Large sites migrate in stages. First, inventory every insecure URL. Second, make resource hosts HTTPS-capable. Third, deploy CSP in report-only mode with `upgrade-insecure-requests`. Fourth, fix reported hosts and switch to enforcement. Fifth, enable HSTS and consider preload. Each stage should be measured with console reports and metrics.

### Mixed content and service workers

A service worker registered from an HTTPS origin can fetch resources. Those fetches must also be secure, or the browser treats them as mixed content. A worker script itself must come from HTTPS or localhost. This is another reason to keep all asset URLs secure. See [[Service-Worker-Abuse]].

### Relationship to TLS versions

Mixed content is independent of TLS version. A page using TLS 1.3 can still load an HTTP script. The style guide notes that RFC 9846 from July 2026 obsoletes RFC 8446 as the current TLS 1.3 specification. Keep version references accurate when you read older articles.

## Summary

Mixed content breaks the guarantee of an HTTPS page. Replace HTTP resource URLs, send HSTS, use upgrade or block directives during migration, and monitor reports. Test locally with a self-signed certificate and accept that browser warning text varies.

## Worked Case Study: An HTTPS Page With an HTTP Analytics Script

A company serves its site over HTTPS. A legacy analytics snippet still points to an HTTP host. Current browsers block the active script and write a warning to the console. The page renders, but the analytics team sees no data. A developer "fixes" the problem by copying the script inline, which works because the page uses `'unsafe-inline'` in its CSP. The site now has two problems: a broken policy and an untrusted script running in the page origin.

```mermaid
flowchart TD
  H["HTTPS page"] --> R["HTTP script reference"]
  R --> B["Browser blocks active mixed content"]
  B --> W["Console warning and missing analytics"]
  W --> D["Developer copies script inline"]
  D --> I["Inline script runs with page origin"]
  I -.-> CP["Strict CSP with nonce would block inline"]
  R -.-> UP["upgrade-insecure-requests rewrites URL"]
  R -.-> HS["HSTS prevents later downgrade"]
```

The secure path is to serve the analytics asset over HTTPS from an approved origin, add it to the CSP allowlist, and use Subresource Integrity. If the vendor cannot serve HTTPS, remove the script.

### Migration sequence

1. Inventory every insecure resource URL in templates, bundles, stylesheets, and content stored in the database.
2. Make each host HTTPS-capable or replace it with a same-origin copy.
3. Deploy `Content-Security-Policy-Report-Only: upgrade-insecure-requests` and collect violations.
4. Fix reported hosts and switch to enforcement.
5. Add HSTS with a short `max-age`, test all subdomains, then extend the duration.
6. Consider preload only after every subdomain is verified.

Each step is reversible until preload. That is why preload comes last.

## Detection and Monitoring

Mixed content appears in three places: browser console warnings, CSP violation reports, and crawler output. Add a staging crawl that lists every `http://` URL in rendered pages, not only in source. Client-side code may build insecure URLs at runtime, which a source scan misses.

Monitor HSTS preload status with the official submission service. Confirm that the `max-age` value in production matches the documented value. A short value after a long one leaves a gap where browsers may use HTTP.

### Common mistakes

- Adding `upgrade-insecure-requests` and `block-all-mixed-content` together. The upgrade rule wins and the intent is unclear.
- Setting HSTS on a staging domain with subdomains that still use HTTP.
- Assuming the lock icon means every resource is secure. It only reflects the top-level connection.
- Using a self-signed certificate in production to "fix" an HTTP resource.
- Forgetting resources referenced inside CSS and stored content.

## Summary Table

|Control|Upgrades|Blocks|Requires HTTPS first|
|---|---|---|---|
|upgrade-insecure-requests|Yes|On upgrade failure|Yes for the destination|
|block-all-mixed-content|No|Yes|No|
|HSTS|Yes for the host|No|Yes|
|Subresource Integrity|No|On content change|Yes in practice|

Use HSTS plus a strict CSP after a full inventory. Passive and active content have different browser treatment, but the correct site policy treats both as HTTPS-only.

## Extended Discussion

### How Browsers Classify Resources

The browser does not treat all mixed resources the same. A script, stylesheet, iframe, font, or fetch request can change page behavior, so it is active content. An image, audio clip, or video is display content. Historically, browsers allowed passive content and blocked active content. Current versions auto-upgrade passive content and block it if the upgrade fails. The console distinguishes an upgraded resource from a blocked one.

This distinction is about capability, not sensitivity. An image can still leak information through its URL, and an attacker who controls it can display deceptive content. The correct site policy is to remove every insecure reference rather than relying on the browser's classification.

### HSTS Preload Considerations

Preload lists are baked into browsers, so a mistake lasts until the next browser release. Before submitting, verify that the apex domain and every subdomain serve HTTPS with valid certificates. Start with a short `max-age`, extend it, and only then submit. Removing a domain from the list is a slow process. Treat preload as a one-way decision.

### Upgrade-Insecure-Requests Workflow

The `Upgrade-Insecure-Requests: 1` header is sent by the browser on navigations. A server can respond with `Content-Security-Policy: upgrade-insecure-requests`. The browser then rewrites insecure subresource URLs to HTTPS before requesting them. This helps during a migration when old content contains many `http://` references. It is not a permanent substitute for fixing the references, because a rewritten URL may fail on a host that does not support HTTPS.

### Certificate Interaction

Mixed content and certificate validation are separate checks. A page can have a valid certificate and still load an HTTP script. An upgraded request must present a valid certificate for its host, or it fails. This is why a migration must include certificate inventory, not only URL replacement. See `01-Networking-Fundamentals/` for certificate chain depth.

### Testing Matrix

|Resource|Before migration|After upgrade header|After HSTS|
|---|---|---|---|
|Image over HTTP|Upgraded or blocked|Loaded over HTTPS|HTTPS forced|
|Script over HTTP|Blocked|Loaded over HTTPS if host supports it|HTTPS forced|
|Link to HTTP page|Allowed with warning|Unchanged|Upgraded to HTTPS|
|Font over HTTP|Blocked|Loaded over HTTPS|HTTPS forced|

Run the matrix on a local server with a self-signed certificate. Record the console message for each row. Note that a local self-signed certificate produces its own warning, which is separate from mixed content.

### Self-Check Questions

1. Why is a script more dangerous than an image over HTTP? It can execute with the page's origin.
2. What does `upgrade-insecure-requests` do? It rewrites insecure resource URLs to HTTPS.
3. Why should HSTS `preload` come last? It is hard to reverse.
4. Does a valid certificate on the main page fix mixed content? No. Each resource has its own transport.
5. Why not use `block-all-mixed-content` with `upgrade-insecure-requests`? The upgrade rule takes precedence, making the intent unclear.

### Monitoring in Production

Add a build check that fails when a template contains `http://` resource URLs. Crawl rendered pages in staging to catch runtime-generated URLs. Watch CSP reports for blocked upgrade attempts. Keep a small allowlist for legacy partners and assign an owner to each entry.

## Key Takeaways

Mixed content is an integrity and privacy failure inside an otherwise secure page. Active resources can execute code and are blocked by current browsers. Passive resources are upgraded or blocked. A site should not rely on browser classification; every resource should use HTTPS or a same-origin path. HSTS forces future HTTPS for the host. The upgrade CSP directive helps during migration, and the block directive is the strict alternative. Subresource Integrity protects against a compromised allowed origin.

Rollout is a sequence: inventory, migrate hosts, report-only policy, enforcement, HSTS, then preload. Preload is hard to reverse and comes last. Monitor console warnings, CSP reports, and staging crawls that inspect rendered output. Keep the lock icon mental model accurate: it describes the top-level connection, not every subresource.

Test with a self-signed certificate on localhost and accept the extra warning it creates. Record which message came from mixed content and which came from the untrusted certificate. That separation is a useful lab skill.

## Quick Review

Check your understanding with these prompts. Define active and passive mixed content. Explain why a script over HTTP is worse than an image over HTTP. State what `upgrade-insecure-requests` does and what `block-all-mixed-content` does. Explain why HSTS cannot protect a first visit over HTTP. Explain why preload comes last in a rollout. Name one monitoring source besides the browser console. Then repeat the local lab with the headers enabled and compare the console messages. A learner who can answer these prompts can explain the topic to a teammate.

## References

- [Mixed content](https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [HTTP Strict Transport Security](https://www.rfc-editor.org/rfc/rfc6797) — Internet Engineering Task Force. Accessed 2026-11-26.
- [Content Security Policy Level 3: upgrade-insecure-requests](https://www.w3.org/TR/CSP3/#directive-upgrade-insecure-requests) — World Wide Web Consortium. Accessed 2026-11-26.
- [HSTS Preload List Submission](https://hstspreload.org/) — Chromium Project. Accessed 2026-11-26.
