---
title: Content Security Policy
aliases:
  - Content-Security-Policy
  - CSP
tags:
  - web-security
  - browser-security
  - headers
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Content Security Policy

> [!info]+ Key idea
>
> Content Security Policy is a response header that tells a browser which sources of scripts, styles, images, and other resources are allowed. It acts as a second line of defence after output encoding, limiting what injected script can do even when an application has a flaw.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What CSP is and why it was created

Content Security Policy, usually shortened to CSP, is a browser security mechanism delivered through an HTTP response header. The server sends a policy, and the browser enforces it while rendering the page. The policy is a list of directives, each controlling a category of resource. For example, the `script-src` directive says where JavaScript may be loaded from, while `img-src` says where images may come from.

CSP was developed by Mozilla and first appeared around 2009 as an experimental feature. It was later standardised by the W3C, with Level 2 and Level 3 adding more directives and finer control. The motivation was the prevalence of cross site scripting. Output encoding is the primary defence against script injection, but encoding mistakes are common in large applications. CSP gives the browser a rule that can stop injected code from executing or from sending data to an attacker, even when the application made a mistake.

This note explains the headers and the testing workflow. The underlying vulnerability is documented in `07-Web-Security/ (see 07-Web-Security/README.md)`, and the general header format is in [[HTTP-Headers]].

> [!note]+ CSP is defence in depth
>
> A strict CSP reduces the impact of cross site scripting but does not fix the injection. A tester should report both the injection and the missing or weak policy. Removing an injection because a CSP exists leaves the underlying bug in place.

## How a policy is expressed

A policy is a semicolon separated list of directives. Each directive has a name followed by one or more source expressions. A simple policy might read as follows.

```text
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'
```

This tells the browser that resources default to the page's own origin, scripts may only come from the same origin, plugins are forbidden, and the base URL cannot be changed. A single quote around a keyword such as `self` or `none` is part of the syntax and must be typed exactly.

Several keywords are used often. The value `self` means the same origin, including the same scheme and port. The value `none` means no sources at all. The value `unsafe-inline` allows inline scripts and styles, which weakens the policy considerably. The value `unsafe-eval` allows JavaScript functions that evaluate strings as code, which is needed by some older libraries but creates risk. A nonce is a random value generated per response, written as `nonce-abc123`, and attached to a script tag. A hash is a cryptographic digest of a specific script, written as `sha256-...`.

The `default-src` directive is the fallback for many other directives. If a directive such as `font-src` is not specified, the browser uses `default-src`. This is why a policy with only `script-src` and no `default-src` still allows images and styles from anywhere, which surprises people.

The `report-uri` and `report-to` directives tell the browser where to send violation reports. These are useful during deployment because they let developers discover which legitimate resources a policy would block. The old `report-uri` directive is deprecated in favour of `report-to`, though both appear in real applications.

## How the browser enforces the policy

When a page loads, the browser reads the policy from the response header before processing the document body. It then builds an allow list for each resource type. Every request the page tries to make is checked against the relevant list. A request that is not allowed is blocked, and a violation report may be generated.

There is also a report only mode, delivered through the `Content-Security-Policy-Report-Only` header. In that mode the browser reports violations but does not block anything. This is the safe way to introduce a policy to a complex application. A tester should check for both headers, because a report only policy gives no protection.

The diagram below shows where the check happens.

```mermaid
flowchart TD
    A["Server sends a response with a CSP header"] --> B["Browser parses the directives"]
    B --> C["Browser builds allow lists per resource type"]
    C --> D["Page tries to load a script or image"]
    D --> E{"Source matches the directive"}
    E -->|yes| F["Resource loads and runs"]
    E -->|no| G["Browser blocks the resource"]
    G --> H["Browser may send a violation report"]
```

The proxy sees the policy header in the response but does not enforce it. Burp's browser enforces it, which is why it is the right browser to use when checking the practical effect of a policy.

## Reading a policy in Burp

The testing workflow begins with observation.

1. Browse the local lab application in Burp's browser and find a page response in HTTP history.
2. Read the response headers and look for `Content-Security-Policy` or `Content-Security-Policy-Report-Only`.
3. If a policy exists, list its directives and note which ones are restrictive.
4. Look for `unsafe-inline`, `unsafe-eval`, a wildcard source, or a missing `default-src`.
5. Open the browser console and check for violation messages while exercising the page.
6. Use Repeater to change a request parameter and see whether the policy changes in the response.

How the request moves through Burp is relevant here. The policy arrives as a response header through the proxy. Burp records it exactly as the server sent it. If you modify a request in Repeater and the response policy changes, the application is generating the policy dynamically based on request data, which is worth investigating.

> [!warning]+ Report only is not enforcement
>
> A `Content-Security-Policy-Report-Only` header does not block anything. A page with only that header has no active CSP protection. Record the exact header name in your notes.

## Command line inspection

Curl prints response headers clearly.

```bash
# Show all response headers from a local lab page
curl -I http://127.0.0.1:8080/

# Filter specifically for the CSP headers
curl -s -D - -o /dev/null http://127.0.0.1:8080/ | grep -i "content-security-policy"

# Check a second page for a different policy
curl -s -D - -o /dev/null http://127.0.0.1:8080/admin | grep -i "content-security-policy"
```

The `-I` flag sends a HEAD request and prints headers. `-D -` writes headers to standard output. `-o /dev/null` discards the body. The grep command filters case insensitively for the header name. All targets are local lab addresses.

A tester can also examine an inline script and its attributes in the body.

```bash
# Save a page body and search for inline script tags
curl -s http://127.0.0.1:8080/ -o lab-page.html
grep -n "<script" lab-page.html
```

If inline scripts exist but the policy has no nonce or hash and no `unsafe-inline`, those scripts should be blocked. The browser console confirms the result.

## Testing a policy in a lab

The following tests are appropriate only for a deliberately vulnerable local application.

Test one checks for the presence of a header. If there is no CSP at all, record that as a missing defence.

Test two checks the mode. If the header is report only, note that no enforcement occurs.

Test three checks `script-src`. A policy that includes `unsafe-inline` allows inline script to run, which defeats much of the benefit. A policy that uses a nonce is stronger.

Test four checks `object-src` and `base-uri`. Missing `object-src 'none'` leaves older plugin based attack paths open. Missing `base-uri 'none'` allows an injected base tag to change where relative scripts load from.

Test five checks reflection. If a request parameter is copied into the policy header in the response, an attacker may be able to inject a source expression. Send controlled values in Repeater and read the resulting header.

Test six checks the effect of an injection. If the lab application has a reflected cross site scripting issue, inject a harmless script that writes a marker to the console. If CSP blocks it, the policy is doing its job. If it runs, examine which directive allowed it.

## Security analysis

CSP protects against several outcomes of script injection. It can stop inline script from running, stop script from loading from an attacker controlled host, stop form submissions to an unexpected destination through `form-action`, and stop data from being sent to an external collector when `connect-src` is restricted.

Its limitations are equally important. A policy that allows `unsafe-inline` is weak against inline injection. A policy that allows an external origin which hosts user controlled content is weak. A policy that is not present on every page leaves unprotected entry points, such as a legacy page or an error page.

Detection from a defensive view means monitoring violation reports and reviewing policies as part of a security header audit. OWASP's Secure Headers project documents CSP among the recommended headers. Mitigation is to adopt a nonce based or hash based policy with `strict-dynamic` where appropriate, to set `default-src`, `object-src 'none'`, and `base-uri 'none'`, and to deploy in report only mode first.

A tester should never claim that a vulnerability is fixed merely because CSP is present. Verify by attempting the injection again and reading both the console and the raw response.

## Edition specific capabilities

Reading and editing CSP headers uses the proxy, HTTP history, and Repeater, all available in Burp Suite Community Edition. Burp's browser is the recommended browser because it is already configured with the proxy and its certificate. The global search function, which would quickly find all responses with a CSP header across a large project, is listed as a Professional capability in the official edition comparison. Community users should filter HTTP history instead. Automated scanning for missing security headers is part of the Professional scanner and is not available in Community.

## Advanced topics

Nonces must be unpredictable and must change on every response. If a nonce is reused across requests, an attacker who learns it can use it in injected markup. Repeater makes it easy to compare nonces across responses; capture several and check that they differ.

Hashes require the exact script bytes to match. A change in whitespace changes the hash, which makes maintenance harder but increases precision.

Strict dynamic lets scripts that were loaded with a nonce load additional scripts. It is useful for applications with a loader framework. It should be combined with a fallback for older browsers.

Frame ancestors replaces the older X-Frame-Options header and controls which origins may embed the page. It is an important part of clickjacking defence.

Sandboxediframes can restrict what embedded content can do. The `sandbox` directive applies similar restrictions to the page itself.

## Common mistakes

A frequent error is copying a CSP from a blog post without checking which directives it actually sets. Another is assuming that a policy with `script-src 'self'` blocks inline script when the same response also includes `unsafe-inline` in a second header; multiple policies are intersected, so the strictest applies. A third is testing only the home page, while an older page or an error page has no policy.

## Cleanup

Remove any test pages or injected markers from the lab application, clear the lab browser profile, close Repeater tabs, and restore the virtual machine snapshot. Do not paste nonces or tokens into a shared report without redacting them.

## Evolution and versions

Content Security Policy Level 1 introduced the basic directives and the idea of a source allow list. Level 2 added more resource types, hashes, nonces, and the frame ancestors directive. Level 3 added stricter handling of URLs and new controls such as navigate-to and trusted types. A tester who reads an old blog post may find advice that assumes Level 1 behaviour, such as relying on X-Frame-Options alone. Confirm which directives the target's browser supports and which the application actually sends.

Browser support also changed over time. Some directives are ignored by older browsers, which means a policy that looks strong in a modern browser may be weaker for some users. In a lab, use the browser supplied with Burp and record its version so results are reproducible.

## A worked policy review

Imagine a local application that returns the following header.

```text
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; object-src 'none'; base-uri 'none'
```

The tester reads each directive. Default source is self, so images and styles are limited to the same origin. Script source includes unsafe-inline, so any inline script on the page can run. Object source is none, which is good. Base URI is none, which prevents an injected base tag from redirecting relative script loads.

The tester now exercises a known reflected input in the lab application. The injected script tag is blocked or allowed depending on whether the application places it inline or loads it from another host. If the value is reflected into an inline script block, unsafe-inline allows it to run. If it is reflected into a script source attribute pointing elsewhere, the self restriction blocks it.

The tester then changes the header in a response match and replace rule to remove unsafe-inline and reloads. The inline injection no longer runs. This demonstrates the protective effect without modifying the application code.

## Comparing CSP with related defences

Several defences overlap, and a tester should not confuse them.

Output encoding prevents injected characters from becoming code. It fixes the root cause and is the primary defence.

CSP limits what injected code can do. It is a second boundary and does not fix the injection.

The same origin policy separates origins, so a script from another site cannot read the page. It does not stop script injected into the page itself.

Sandbox attributes on iframes restrict what embedded content may do. They are useful for third party content.

A report should describe each control separately. Saying that an application has a CSP does not mean cross site scripting is fixed.

## Limitations and pitfalls

A nonce that is reused across responses loses much of its value. An attacker who observes one response can reuse the nonce in injected markup. Check several responses in Burp and confirm that the nonce changes each time.

A policy may be present only on some pages. An old page or an error page often lacks it, and that page becomes the weak entry point. Map the application and check a sample of responses from different areas.

Multiple policies are intersected, not merged. If a response contains two CSP headers, a source must satisfy both. Adding a loose header does not loosen a strict one, but a tester should still report the confusing configuration.

Report only mode is not enforcement. A tester must read the exact header name and not assume that a policy string means blocking is active.

## Where to go next

Read [[HTTP-Headers]], [[Same-Origin-Policy]], [[CORS]], and [[Response-Analysis-Burp]]. The cross site scripting theory is in `07-Web-Security/ (see 07-Web-Security/README.md)`.

## References

- [Content Security Policy Level 3, W3C Working Draft](https://www.w3.org/TR/CSP3/) — W3C, current. Accessed 2026-11-25.
- [MDN Web Docs: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) — Mozilla, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Content Security Policy](https://portswigger.net/web-security/cross-site-scripting/content-security-policy) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP, current. Accessed 2026-11-25.
- [Burp Proxy HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
