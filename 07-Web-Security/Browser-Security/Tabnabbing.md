---
title: Tabnabbing
aliases:
  - Reverse Tabnabbing
  - Link Target Abuse
tags:
  - web-security
  - browser-security
  - navigation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Tabnabbing

> [!info]+ Key idea
>
> Tabnabbing uses a link that opens a new tab, then changes that tab into a fake login page. The original page keeps a handle called window.opener, which it can use to navigate the new tab. The rel=noopener and rel=noreferrer link attributes remove that handle.

## 1. Fundamentals

Tabnabbing is a client-side attack that abuses links opening in a new tab or window. When a page uses `target="_blank"` without protection, the new page can reach back to the page that opened it through an object called `window.opener`. That object allows the new page to navigate the opener, and in older behavior the opener can also navigate the new page.

Two directions are described in articles:

- Forward tabnabbing. The opener page changes after the user moves to a new tab. A malicious opener turns into a fake login screen while the user thinks it is still the trusted page.
- Reverse tabnabbing. A linked page that the user opens abuses `window.opener` to navigate the original trusted tab to a fake page.

Both rely on the same design: two tabs remain linked to each other through browser objects. Modern browsers have changed defaults, so some variants no longer work without extra conditions. The underlying risk still matters when legacy behavior is present or when a site uses `target="_blank"` widely.

### Why this matters for security

A phishing page that looks like a trusted site can collect credentials. If the user believes the tab is still the real site, they are more likely to type a password. Tabnabbing is a browser-level trick, not a server vulnerability, so server-side output encoding does not fix it. The fix is in how links are written and how navigation is isolated.

### Key terms

- Opener. The document that called `window.open` or contained a link with `target="_blank"`.
- Openee. The document opened in the new tab.
- `window.opener`. A reference from the openee back to the opener.
- `rel` attribute. An HTML link attribute that sets relationships between the current and linked document.
- Referrer. The URL the browser sends in the `Referer` header when following a link.

## 2. Technical internals

### The link that creates the relationship

```html
<!-- Vulnerable: no rel attribute, new tab keeps a back-reference. -->
<a href="https://attacker.example" target="_blank">Read article</a>
```

When the user clicks, the browser opens the attacker page in a new tab. Because the target is `_blank`, the new page gets `window.opener` pointing at the original page. The original page can be navigated later.

```javascript
// In the opened page. This navigates the opener to a lookalike page.
if (window.opener && !window.opener.closed) {
  window.opener.location = "https://attacker.example/fake-login";
}
```

This is reverse tabnabbing. The user returns to the original tab, which now shows a fake login form. The address bar shows the attacker host, so a careful user notices. The trick works because the user remembers clicking a trusted link and assumes the tab is unchanged.

The older forward variant changed the opener itself after the user switched away. Current browsers restrict cross-origin writes to `window.opener.location` in many cases, but the defensive lesson remains: do not hand a new tab a reference to your page.

### rel=noopener

The `noopener` keyword tells the browser not to set `window.opener` in the new document. The new tab cannot reach back to the opener.

```html
<!-- Secure: the new tab has no reference to this page. -->
<a href="https://attacker.example" target="_blank" rel="noopener">Read article</a>
```

In the opened page, `window.opener` is `null`. Attempts to navigate the opener fail. This is the primary defense.

### rel=noreferrer

The `noreferrer` keyword hides the source URL from the destination site by omitting the `Referer` header. Browsers also treat `noreferrer` as implying `noopener`, because hiding the referrer requires a separate navigation context. Use both keywords for clarity and compatibility.

```html
<a href="https://attacker.example" target="_blank" rel="noopener noreferrer">Read article</a>
```

`noreferrer` protects privacy when the linked URL might reveal something sensitive, such as a token in a query string. It is not a substitute for removing tokens from URLs in the first place. See [[Referrer-Policy]].

### window.open behavior

Scripted popups follow similar rules. The `window.open` function accepts a features string where `noopener` can be requested.

```javascript
// Vulnerable form.
const w = window.open("https://attacker.example");

// Secure form: noopener and noreferrer in the feature string.
const w2 = window.open("https://attacker.example", "_blank", "noopener,noreferrer");
```

Always set the returned reference to `null` if you do not need it, and never expose it to untrusted script.

### Browser default changes

Modern Chromium and Firefox versions treat `target="_blank"` links as if `noopener` were present by default. This reduces the risk, but it is not safe to rely on it. Older browsers, embedded webviews, and some settings may not follow the same rule. Add `rel="noopener noreferrer"` explicitly. It costs little and works everywhere.

### Cross-Origin-Opener-Policy

The `Cross-Origin-Opener-Policy` response header gives a stronger, site-level control. With `same-origin`, a document that opens a cross-origin page is placed in a separate browsing context group, so no `window.opener` relationship exists across origins. This also enables cross-origin isolation when paired with COEP. See [[Cross-Origin-Opener-Policy]].

```http
Cross-Origin-Opener-Policy: same-origin
```

This header applies to the whole page, including links that developers forgot to annotate. It is a good defense in depth for applications with many external links.

## 3. Security analysis

### Threat model

The attacker controls a page that a victim opens through a link from a trusted site. The attacker page tries to navigate the trusted tab to a fake page. The attacker benefits from the user's trust in the original tab.

### Root cause

A navigation created a script-visible relationship between two documents from different origins. The browser did not isolate them by default in older designs.

### Prerequisites for exploitation

- A link uses `target="_blank"` (or script uses `window.open`) without `noopener`.
- The browser in use still provides a cross-origin `window.opener` reference.
- The user clicks the link and later returns to the original tab.
- The attacker hosts a convincing lookalike page.

### Impact

Credential phishing, account takeover, and malware download through fake update pages. The impact is social engineering amplified by a trusted tab. No server data is read directly, so the Same-Origin Policy is not violated.

### Detection

- Search source code and templates for `target="_blank"` without `rel="noopener"`.
- In browser devtools, open a link and check whether `window.opener` is null in the new tab.
- Scan generated HTML in a local test build for the correct `rel` attributes.
- Check response headers for `Cross-Origin-Opener-Policy` on sensitive pages.

### Defense layers

1. Add `rel="noopener noreferrer"` to every `_blank` link.
2. Use `noopener,noreferrer` in `window.open` feature strings.
3. Send `Cross-Origin-Opener-Policy: same-origin` where compatibility allows.
4. Avoid `_blank` when a normal navigation is acceptable.
5. Train users to check the address bar before entering credentials.
6. Remove sensitive data from URLs to limit referrer leakage even when `noreferrer` fails.

### Limitations

`noopener` protects the opener from the new tab, but it does not verify the destination. A user can still be phished if they voluntarily navigate to a fake site. COOP can break legitimate cross-origin flows such as some payment popups, so test before rollout. Some browsers already apply `noopener` by default, which means a payload that fails in one browser may work in another.

## 4. Practical implementation

The following local pages demonstrate the difference. Serve them from `127.0.0.1` on two ports so they are different origins.

```html
<!-- save as opener.html and serve on 127.0.0.1:8010 -->
<!doctype html><html><body>
<h1>Trusted local page</h1>
<!-- Vulnerable link: no rel attribute -->
<a href="http://127.0.0.1:8011/newtab.html" target="_blank">Open vulnerable tab</a>
<!-- Secure link -->
<a href="http://127.0.0.1:8011/newtab.html" target="_blank"
   rel="noopener noreferrer">Open secure tab</a>
</body></html>
```

The two links point to the same local page. Only the `rel` attribute differs. Use browser devtools on the opened tab to inspect `window.opener`.

```html
<!-- save as newtab.html and serve on 127.0.0.1:8011 -->
<!doctype html><html><body>
<h1>Opened tab</h1>
<pre id="out"></pre>
<script>
  document.getElementById("out").textContent =
    "window.opener is " + (window.opener ? "present" : "null");
</script>
</body></html>
```

This script reports whether the opener reference exists. With the vulnerable link and a browser that still exposes it, the page says "present". With `noopener`, it says "null". On browsers that default to `noopener`, both may say "null", which is the desired modern behavior.

```bash
# Two simple local servers using Python.
python -m http.server 8010 --bind 127.0.0.1 --directory ./lab_opener
python -m http.server 8011 --bind 127.0.0.1 --directory ./lab_newtab
```

The `--bind 127.0.0.1` option limits each server to loopback. The `--directory` option serves only that folder. Run the two commands in separate terminals.

> [!note]+ Illustrative result
>
> The exact text depends on browser version. Current Chromium and Firefox usually show "null" for both links. Older or embedded browsers may show "present" for the vulnerable link. Record what your browser reports rather than assuming a fixed output.

## 5. Advanced topics

### Browsing context groups

COOP places documents into groups that share a browsing context. Pages in different groups cannot reach each other through `window.opener`, `window.frames`, or other cross-window references. This design also underpins cross-origin isolation for Spectre defenses, discussed in [[Spectre-and-Browser-Isolation]].

### Tabnabbing versus open redirect

An open redirect can make a trusted link point to an attacker site. That is a different vulnerability, covered in [[Open-Redirects]]. Combine an open redirect with a `_blank` link and the phishing story becomes more convincing. Fix both independently.

### Referrer policy interaction

A site-wide `Referrer-Policy: no-referrer` removes the URL leak for all links. It does not remove `window.opener`. Use it for privacy and keep `noopener` for isolation.

### Email and document links

Links inside PDFs, chat clients, and office documents can also open new tabs. Those environments may not honor `rel` attributes. Defend important accounts with multi-factor authentication and phishing-resistant credentials so a stolen password is not enough. See [[Passkeys]].

## Summary

Tabnabbing is a browser navigation trick that turns a trusted tab into a fake page. Add `rel="noopener noreferrer"` to every `_blank` link, use the same options with `window.open`, and consider `Cross-Origin-Opener-Policy` for site-wide isolation. Test with local pages and record browser-specific behavior.

## Worked Case Study: A Documentation Link That Changed Its Tab

A documentation site links to an external tutorial with `target="_blank"`. A user clicks the link, reads the tutorial, and returns to the documentation tab. The original tab now shows a login form that looks like the documentation site's sign-in page. The user enters credentials, which go to the attacker's host.

```mermaid
sequenceDiagram
  participant D as Documentation tab
  participant T as Tutorial tab
  participant A as Attacker host
  D->>T: Open link with target blank
  T->>D: Navigate opener to fake login
  Note over D,T: User returns to the original tab
  D->>A: Credentials submitted
```

The sequence depends on the opener reference. With `rel="noopener"`, the second message cannot happen. The user still returns to the original tab, but it is unchanged.

### Cross-browser verification

1. Create two local pages on different ports as shown earlier.
2. Open the unprotected link in each browser you support.
3. Read `window.opener` in the opened tab.
4. Repeat with the protected link.
5. Record each browser and version. Some apply `noopener` by default, so a negative result is expected and correct.

Do not treat the absence of a working payload as proof that all browsers are safe. Attribute protection is explicit and cheap. Add it regardless of defaults.

## Adjacent Navigation Risks

Tabnabbing is one member of a larger navigation family.

- Open redirects turn a trusted link into a launchpad for phishing. See [[Open-Redirects]].
- Reverse tabnabbing uses the opener reference, as described here.
- Window name abuse uses `window.open(url, name)` to reuse a named window that a trusted site created.
- PostMessage abuse can change a frame after navigation. See [[PostMessage-Vulnerabilities]].

The common defense is to reduce references between documents from different origins. COOP does this at the site level, and `noopener` does it at the link level.

## Operational Checklist

- Add a lint rule that rejects `target="_blank"` without `rel="noopener noreferrer"` in templates and components.
- Search compiled bundles as well as source, because a framework may add `_blank` for you.
- Review third-party widgets that open popups. Their code may create unprotected links inside your page.
- Consider `Cross-Origin-Opener-Policy: same-origin` on pages that handle authentication.
- Test the checkout and login flows after enabling COOP because some payment popups rely on opener access.

### Common mistakes

- Writing `rel="noopener"` on a link without `target="_blank"`. It is harmless but useless there.
- Assuming `noreferrer` alone stops script access. It works in practice because browsers imply `noopener`, but write both keywords.
- Believing that a phishing-resistant second factor removes the problem. It reduces impact, but users can still be deceived.
- Forgetting links generated in JavaScript strings or markdown renderers.

## Summary Table

|Control|Removes opener|Hides referrer|Site-wide|
|---|---|---|---|
|rel=noopener|Yes|No|No|
|rel=noreferrer|Yes (implied)|Yes|No|
|window.open features|Yes|Yes|No|
|COOP same-origin|Yes|No|Yes|

Use link attributes for individual links and COOP for a page-wide baseline.

## Extended Discussion

### Browsing Context Relationships

When a page opens another window, the browser creates a relationship between them. The opener can hold a reference to the new window, and historically the new window held `window.opener` back to the opener. These references allow script to navigate the other window. The Same-Origin Policy restricts reading cross-origin content, but navigation is a write operation and was allowed.

Modern browsers moved `_blank` links into separate browsing context groups by default. COOP makes this explicit at the site level. The `noopener` keyword remains the correct attribute-level defense because defaults differ across browsers and embedded webviews.

### Popup Blockers and User Gesture

A page can only open a popup in response to a user gesture in most browsers. Attackers work around this by placing a link that the user clicks, which is exactly the scenario described here. A popup blocker does not protect against a user-initiated click. Defense must live in the link markup and in the site's opener policy.

### Referrer Leakage Details

The `Referer` header can contain a full URL, including a query string. If a sensitive token sits in the URL, following a link to another origin leaks it. `noreferrer` removes the header for that link, and a site-wide `Referrer-Policy: no-referrer` removes it everywhere. The better fix is to never put secrets in URLs, because browser history and server logs also keep them.

### Window Name Reuse

`window.open(url, "name")` can target an existing named window instead of creating a new one. If a trusted site opens a named window, an attacker page may reuse that name and navigate it. Avoid predictable window names for sensitive flows, and validate the origin of any window you communicate with through postMessage.

### Testing Matrix

|Browser|`_blank` without rel|With noopener|With COOP|
|---|---|---|---|
|Current Chromium|opener usually null|null|null|
|Current Firefox|opener usually null|null|null|
|Older or embedded webview|may be present|null|depends|

Fill this table from your own tests. Do not treat a negative result in one browser as proof for all browsers. Attribute protection is cheap and explicit.

### Self-Check Questions

1. What object does a new tab historically receive? `window.opener`.
2. What does `rel="noopener"` remove? The back-reference from the new tab.
3. Does `noreferrer` hide the source URL? Yes, it omits the `Referer` header.
4. Why is COOP broader than link attributes? It applies to all documents on the site.
5. Does a popup blocker stop tabnabbing? No, the user clicks the link.

### Operational Guidance

Add a lint rule in templates and components. Search compiled output for `_blank`. Review third-party widgets that open popups inside your page. Enable COOP on pages that handle login or settings, and test payment popups before rollout. Record browser-specific results in the project notes so future reviews do not repeat the work.

## Key Takeaways

Tabnabbing is a phishing trick built on window relationships. A link that opens a new tab can leave a `window.opener` reference that allows navigation of the original tab. The user returns to what they think is a trusted page and sees a fake login form. Add `rel="noopener noreferrer"` to every `_blank` link, use the same options in `window.open`, and consider `Cross-Origin-Opener-Policy: same-origin` for a site-wide baseline.

Do not rely on browser defaults. They are correct in current major browsers, but older and embedded browsers may differ. Test in each browser you support and record the result. Keep sensitive data out of URLs to reduce referrer leakage, and use phishing-resistant authentication so a stolen password is not enough.

Related navigation flaws include open redirects, window name reuse, and postMessage abuse. Fix each independently. A lint rule for `_blank` links is a cheap way to prevent regressions as templates and components change.

## Quick Review

Recall the sequence before moving on. A link opens a new tab. The old design gave the new tab a reference to the opener. The new tab navigated the opener to a fake login page. The user returned and trusted the tab. Break it with `rel="noopener noreferrer"` on the link and with COOP on the site. Verify in your browser with two local ports and record whether `window.opener` is present. Repeat with a browser you did not test before. A link attribute costs one line and removes the whole class of issue, so apply it everywhere rather than relying on defaults.

## References

- [Reverse Tabnabbing](https://owasp.org/www-community/attacks/Reverse_Tabnabbing) — OWASP. Accessed 2026-11-26.
- [Link type noopener](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/noopener) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Link type noreferrer](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/noreferrer) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Cross-Origin-Opener-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Tabnabbing: A new type of phishing attack](https://www.azarask.in/blog/post/a-new-type-of-phishing-attack/) — Aza Raskin. 2010. Accessed 2026-11-26.
