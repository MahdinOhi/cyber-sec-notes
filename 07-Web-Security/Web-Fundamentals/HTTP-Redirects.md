---
title: HTTP Redirects
aliases:
  - HTTP Redirection
  - 3xx Responses
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Redirects

> [!info]+ Key idea
>
> An HTTP redirect tells a client to fetch a resource from a different address. The server sends a 3xx status and a Location header. Redirects support site moves and post-submit navigation, but an unvalidated target can send users to an attacker's site, downgrade HTTPS, or change the request method in surprising ways.

## What Redirects Are

A redirect is a response that instructs the client to make a new request to another target. The response uses a 3xx status code and a `Location` header naming the new URL. Clients such as browsers follow the redirect automatically in many cases. See [[HTTP-Status-Codes]] and [[HTTP-Response-Structure]].

```http
HTTP/1.1 302 Found
Location: /new-page
Content-Length: 0
```

This illustrative response sends the client to `/new-page` on the same host. The target may also be an absolute URL.

> [!note]+ Redirect versus rewrite
>
> A redirect tells the client to make a new request. A rewrite happens on the server and the client does not notice. Rewrites are faster but do not change the URL in the address bar. See [[Reverse-Proxies]].

## Important Redirect Codes

| Code | Name | Client behavior |
|---|---|---|
| 300 | Multiple Choices | Client may choose among alternatives |
| 301 | Moved Permanently | Target is permanent; search engines update records |
| 302 | Found | Target is temporary |
| 303 | See Other | Client should use GET for the new target |
| 304 | Not Modified | Not a redirect; tells client to reuse cached data |
| 307 | Temporary Redirect | Client must preserve method and body |
| 308 | Permanent Redirect | Permanent move; method and body preserved |

Historically, many clients changed a POST to GET when following 301, 302, or 303. Codes 307 and 308 were defined to make preservation explicit. See [[HTTP-Methods]].

```mermaid
flowchart TD
    A["Server needs to redirect"] --> B{"Move permanent?"}
    B -->|Yes| C["301 or 308"]
    B -->|No| D{"After a form submit?"}
    D -->|Yes| E["303 with GET"]
    D -->|No| F["302 or 307"]
    C --> G["Send Location header"]
    E --> G
    F --> G
```

## Location Targets

A `Location` value may be:

- An absolute URL, such as `https://example.test/new`.
- An absolute path, such as `/new`.
- A relative path, such as `new` or `../new`.

Relative targets are usually safer because they stay within the same origin. Absolute targets must be validated carefully. An application that copies a query parameter into `Location` without checking it creates an open redirect. See the open redirect notes in the Common Vulnerabilities chapter.

## Security Analysis

Redirects are a common source of web security issues.

Threats and root causes:

- Open redirect. An attacker supplies a target URL that the site places in Location. Victims who trust the site are sent to an attacker-controlled page. This supports phishing and can enable token leakage in flows that carry secrets in URLs.
- Scheme downgrade. A redirect from HTTPS to HTTP sends credentials or cookies over an unencrypted connection. Cookies marked Secure are not sent over HTTP, but other data may be.
- Method confusion. A redirect that changes POST to GET can turn a state-changing request into a harmless read, or the reverse in poorly designed systems. A client may repeat a request after redirecting, causing duplicate actions.
- Header injection. If a redirect target contains carriage return and line feed characters supplied by the client, an attacker can add headers or create a second response.
- Redirect loops and chains. Excessive redirects waste resources and can hide the final destination. Clients limit the number of hops.
- Cache poisoning. A cached redirect may send many users to an attacker-controlled target. Cache keys must include any input that affects Location. See [[HTTP-Caching-and-Conditional-Requests]].
- Tabnabbing. A page opened in a new tab that redirects to a fake login can trick a user who forgets the original tab.
- Authorization bypass. A proxy may check the first URL but not the redirect target, letting a user reach a blocked resource through an allowed endpoint.
- OAuth redirect abuse. Authorization flows use redirect URIs. Weak validation can send codes or tokens to an attacker. See the OAuth notes in the Authentication Security chapter.

Prerequisites for open redirect include a feature that uses a parameter as a target. Header injection needs input placed into the header. Cache poisoning needs a shared cache and a key mismatch.

Impact includes phishing, credential theft, duplicated actions, and access control bypass.

Detection includes testing every redirect parameter with external URLs, checking that all redirect targets use HTTPS, and inspecting redirect chains in browser tools.

Prevention and mitigation:

- Prefer relative targets built from known paths.
- If absolute targets are required, validate them against a strict allowlist of origins.
- Remove control characters from any value placed in Location.
- Do not include secrets in redirect URLs unless necessary, and keep them short-lived.
- Use 303 after form submissions and 307 or 308 when the method must be preserved.
- Include redirect inputs in cache keys or disable caching for redirect responses.
- Re-check authorization after a redirect, preferably at the final endpoint.
- Use HSTS so browsers refuse HTTP downgrades. See [[HSTS]].

> [!warning]+ A trusted site can still send you to an untrusted place
>
> Users often judge safety by the site that started the journey. An open redirect breaks that assumption. Validate targets as carefully as you validate input.

Limitations include legitimate third-party redirects, such as login providers. These require explicit allowlists and careful token handling.

## Practical Examples

These examples use localhost.

### Example 1: Inspecting a redirect with curl

```bash
curl -s -D - -o /dev/null http://127.0.0.1:8000/old-page
```

Purpose: the `-D -` flag prints response headers without following the redirect. This shows the status code and Location value.

Prerequisites: curl and a local server with a redirect route.

Expected output is illustrative: `HTTP/1.1 302 Found` and `Location: /new-page`.

Security implications: check whether the target is built from user input. If so, validate it.

Verification: add a crafted target parameter to your own server and confirm the application rejects external origins.

### Example 2: Following redirects with curl

```bash
curl -L -w '%{url_effective} %{http_code}\n' -o /dev/null \
  http://127.0.0.1:8000/old-page
```

Purpose: `-L` tells curl to follow redirects. `%{url_effective}` prints the final URL and `%{http_code}` the final status.

Prerequisites: curl and a local redirect route.

Expected output is illustrative: `http://127.0.0.1:8000/new-page 200`.

Security implications: check every hop for HTTPS and authorization. A client that follows redirects blindly can leak data.

Verification: use `-v` to see each redirect in the chain.

### Example 3: Examining redirect history in requests

```python
import requests

r = requests.get("http://127.0.0.1:8000/old-page", timeout=5)
print("Final status:", r.status_code)
for hop in r.history:
    print(hop.status_code, "->", hop.headers.get("Location"))
```

Purpose: requests follows redirects by default and records earlier responses in `r.history`. The script prints each status and target.

Prerequisites: Python 3.11, requests, and a local redirect route.

Expected output is illustrative: `302 -> /new-page`.

Security implications: check that no hop downgrades HTTPS or sends credentials to a different origin.

Common errors: an empty history means no redirect occurred. Check the first response.

Verification: set `allow_redirects=False` and inspect the raw Location value.

## Advanced Topics

Redirects also affect search engines. A 301 signals a permanent move, so search engines transfer ranking to the new URL. A 302 signals a temporary move. Using the wrong code can damage a site's visibility. This is a correctness issue with security relevance when migrations are mishandled.

HSTS affects redirects. If a browser has an HSTS policy for a host, it upgrades http links to https before sending a request. This prevents downgrade redirects from being followed over plain HTTP. See [[HSTS]].

Refresh redirects implemented in HTML or JavaScript are different from HTTP redirects. They use a meta tag or script and are not visible in HTTP headers. Security scanners that only inspect headers can miss them. Treat all navigation as untrusted.

Trade-offs include user experience and caching. Redirects add latency, and redirect responses may be cached. Teams often use internal rewrites for performance and reserve redirects for actual URL changes.

## Common Misconceptions

- Misconception: 304 is a redirect. Correction: it is a cache validation response with no new target.
- Misconception: all redirects use GET. Correction: 307 and 308 preserve the method and body.
- Misconception: a relative Location is always safe. Correction: it is safe from external redirection but can still point to an unauthorized internal path.
- Misconception: browsers hide redirect chains. Correction: developer tools show every hop.

## Worked Scenario: Auditing Redirects in a Login Flow

A lab application sends users through several redirects during login. A reviewer traces every hop with curl and requests.

The first hop is the login POST. The server responds with 303 and a Location header pointing to a dashboard path. The reviewer confirms that 303 is used because a POST should be followed by a GET. If the server used 302, some clients would still change the method while others would not, producing inconsistent behavior.

The second hop is the dashboard. The reviewer checks that the Location value is a relative path and that HTTPS is preserved. A test that supplies an external URL to a `next` parameter shows that the application currently places it in Location. The reviewer marks this as an open redirect. The team changes the code to accept only paths beginning with a single slash and rejects absolute URLs and protocol-relative URLs beginning with two slashes.

The third hop involves a mobile provider flow that legitimately redirects to another origin. The team creates a strict allowlist of approved origins and validates scheme, host, and port. A target that differs by one character is rejected.

The fourth test checks header forwarding. The reviewer uses a script that sends an Authorization header and follows redirects. The captured requests show that the header is sent to the second origin because the script forwards it. The script is changed to drop credentials when the origin changes. This is a client-side mistake, but server teams should be aware that redirect targets can receive whatever clients choose to send.

The fifth test checks caching. The redirect response has no cache directive, so a shared cache may store it. If the Location was ever user-controlled, a poisoned redirect could reach many users. The team adds `Cache-Control: no-store` to authentication-related redirects.

The sixth test checks loops. A misconfigured pair of routes redirects to each other indefinitely. The client stops after a limit with a TooManyRedirects error. The team adds a test that detects loops in configuration.

The reviewer records the status, method, and target for each hop. This record becomes the reference for a regression test. The scenario shows that redirects are not just navigation. They affect method semantics, credential handling, caching, and trust in the destination.

## Redirects, Security Headers, and Browsers

Security headers travel with responses, including redirects. This has two consequences. First, a redirect should carry the same headers as other responses, because a browser applies them when it processes the redirect. A Content Security Policy on the final page does not help if the redirect itself can perform a dangerous navigation. Second, HSTS is delivered as a response header on HTTPS responses. If a site redirects from HTTP to HTTPS, the HSTS policy can only be set on the HTTPS response, so the initial HTTP request is still exposed. Users should type HTTPS or use a browser preload list to avoid that first hop.

Referrer information also changes across redirects. The Referrer-Policy header controls how much of the originating URL is sent to the next site. A redirect chain that crosses origins can leak a path containing an identifier if the policy is too permissive. Use a restrictive policy such as no-referrer or strict-origin-when-cross-origin on sensitive flows.

Browsers limit redirect chains to prevent loops, but a long legitimate chain still adds latency and risk. Each hop is a new request with its own headers. An Authorization header sent by a script may reach every hop. Cookies scoped to an origin are sent only when the target matches that origin. A chain that leaves and re-enters an origin can change which cookies are attached, which sometimes surprises developers.

In authentication flows, redirects carry state. An OAuth authorization code appears in a redirect URL and can be stolen if the target is not validated. A password reset link uses a token in a URL that may be logged. These are not problems with HTTP redirection itself, but they show why redirect targets and URL contents deserve careful review. Keep secrets out of URLs where possible, use short lifetimes, and validate every target against an allowlist.

A practical test suite sends each redirect route with a crafted target parameter, checks the status and Location value, and follows the chain with a script that records each origin. The expected result is that no hop leaves an approved origin and no sensitive header crosses to a new one.

## Redirect Testing in Automated Suites

A redirect test suite should cover four cases. First, a normal redirect must return the expected status and a Location value on the same origin. Second, a crafted target parameter containing an external URL must be rejected or replaced with a safe default. Third, a protocol-relative URL beginning with two slashes must be treated as external and rejected, because browsers interpret it as a new host. Fourth, a request with a method that should be preserved must not change to GET when the server uses 307 or 308.

The suite should also inspect the response headers on the redirect itself. A redirect that carries a Set-Cookie header with weak attributes creates a session issue before the user reaches the destination. A redirect without no-store may be cached. A redirect that reflects the target into an HTML body without encoding creates a script path.

For browser-based flows, test with a real browser and record the network waterfall. A script-driven client can behave differently from a browser, especially around credential forwarding and cookies. Confirm that no hop sends a token to an unapproved origin.

Finally, keep an inventory of all redirect routes. Teams often add redirects for marketing campaigns or migrations and forget them. An old redirect that still accepts an arbitrary target becomes an open redirect years after it was added. Review the inventory periodically and remove routes that are no longer needed.

## Summary

HTTP redirects use 3xx statuses and a Location header to send clients to another target. Codes 301, 302, 303, 307, and 308 differ in permanence and method preservation. Open redirects, scheme downgrades, header injection, redirect loops, cache poisoning, and authorization gaps are the main risks. Validate targets against an allowlist, keep redirects on HTTPS, choose the correct code, and inspect every hop. The next note explains cookies and sessions, which carry identity across otherwise stateless requests.

## References

- [HTTP Semantics — Redirection 3xx](https://www.rfc-editor.org/rfc/rfc9110#section-15.4) — RFC 9110 section 15.4 — RFC Editor. Accessed 2026-11-26.
- [HTTP Semantics — Location](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.2) — RFC 9110 section 10.2.2 — RFC Editor. Accessed 2026-11-26.
- [OWASP Unvalidated Redirects and Forwards](https://owasp.org/www-community/attacks/Unvalidated_Redirects_and_Forwards_Cheat_Sheet) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Redirections in HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Redirections) — Mozilla. Accessed 2026-11-26.
- [RFC 7238: The 308 Status Code](https://www.rfc-editor.org/rfc/rfc7238) — RFC 7238 — RFC Editor. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
