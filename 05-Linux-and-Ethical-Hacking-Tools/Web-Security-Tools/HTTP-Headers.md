---
title: HTTP Headers for Security Testing
aliases:
  - HTTP Headers
  - Request and Response Headers
tags:
  - web-security
  - http
  - headers
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# HTTP Headers for Security Testing

> [!info]+ Key idea
>
> Headers are name and value pairs that carry metadata alongside an HTTP message. They control content type, caching, cookies, redirects, and browser security policy, and every request header is input that an application may trust too much.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What headers are and how they work

An HTTP header is a single line of text with a name, a colon, and a value. Header lines appear after the request line or status line and before the empty line that starts the body. Names are case insensitive by specification, although tools usually preserve the original spelling. A header may appear more than once, and the order of headers is generally not meaningful, though some applications incorrectly depend on it.

Headers were introduced to make HTTP extensible. Instead of changing the protocol each time a new feature was needed, designers added a header. This is why there are now dozens of standard headers and many private ones. Any organisation can define a custom header, which is why headers beginning with `X-` are common, though that convention is now discouraged for new headers.

> [!note]+ Where the detail lives
>
> The formal registry of header names is maintained by the IANA and described in the HTTP specifications in `01-Networking-Fundamentals/`. The vulnerability classes that headers influence are in `07-Web-Security/ (see 07-Web-Security/README.md)`. This note focuses on the headers a tester actually reads and edits.

## Request headers

Request headers describe the client and the request. Some of the most useful ones are listed below.

| Header | Purpose | Why a tester cares |
|---|---|---|
| Host | Names the target server and port | Determines which virtual host responds |
| User-Agent | Identifies the client software | Sometimes used to gate features |
| Accept | Lists acceptable response media types | Can change which representation is returned |
| Accept-Language | Lists preferred languages | May select a different page version |
| Content-Type | Describes the request body format | Controls how the server parses the body |
| Content-Length | Gives the body size in bytes | Must match the actual body length |
| Referer | Names the page that linked to this request | Sometimes trusted as a security signal |
| Cookie | Sends stored cookies to the server | Carries the session identifier |
| Authorization | Carries credentials or a token | Central to authentication testing |
| Origin | Names the origin that initiated a request | Used in cross origin checks |
| X-Forwarded-For | Suggests the original client address | Often trusted by applications behind proxies |

The Host header deserves special attention. On a server hosting several websites at one address, the Host value decides which site answers. Editing it in Burp can reveal a different application on the same machine, which is a legitimate part of mapping a local lab target. The same header also appears in absolute URLs inside redirects and password reset messages, so careless handling can produce poisoning issues.

The Referer header is often mistaken for a security control. Some applications use it to check that a request came from their own page. Because the header is sent by the client, a tester can set it to any value, so it is not a reliable defence.

The X-Forwarded-For header is added by reverse proxies to record the original client address. When an application trusts it without verifying that the request really came from the proxy, a tester can change the apparent address. Burp documents a specific workflow for spoofing an IP address using match and replace, which is covered in [[Match-and-Replace]].

## Response headers

Response headers describe the result and the server's instructions to the browser.

| Header | Purpose | Why a tester cares |
|---|---|---|
| Server | Names the server software | Version disclosure, though often faked |
| Content-Type | Declares the body media type | Determines rendering and parsing |
| Content-Length | Declares the body size | Basis for length comparison |
| Set-Cookie | Instructs the browser to store a cookie | Session creation and attributes |
| Location | Gives a redirect target | Often holds interesting state |
| Cache-Control | Controls caching behaviour | Cached responses can hide changes |
| WWW-Authenticate | Requests authentication | Reveals the expected scheme |
| Strict-Transport-Security | Requires HTTPS for the host | Reduces downgrade risk |
| X-Frame-Options | Restricts framing | Reduces clickjacking risk |
| X-Content-Type-Options | Stops content type guessing | Reduces sniffing issues |
| Content-Security-Policy | Restricts resource sources | Strong defence against script injection |
| Access-Control-Allow-Origin | Allows cross origin reads | Part of CORS behaviour |

Set-Cookie is one of the most important response headers. It may contain several attributes separated by semicolons. HttpOnly prevents JavaScript from reading the cookie. Secure requires HTTPS. SameSite restricts when the browser sends the cookie with cross site requests. Expires or Max-Age controls lifetime. Missing attributes are common findings, discussed in [[Cookies]].

Location matters because it can contain user input. If a value from the request is copied into the redirect target without validation, an open redirect may exist. Always send a request to Repeater and examine the raw Location header rather than relying on where the browser ends up.

## Viewing and editing headers in Burp

Burp's message editor shows headers in the raw view and also provides a structured parameter view in many contexts. To edit a header, place the cursor in the raw view and type directly. To add a header, insert a new line before the blank line that separates headers from the body.

How the request moves through Burp explains when the edit takes effect. With interception on, the request is paused before it reaches the server. Your header change is included when you press Forward. The response then returns through Burp and is stored in HTTP history. If you need the same header change on every request, use a match and replace rule instead of editing each message by hand. That feature is part of Community Edition.

Header changes can also be applied automatically by session handling rules in Professional Edition, which is a Pro capability and should not be assumed in a Community lab.

> [!warning]+ One change at a time
>
> Editing User-Agent, Referer, and Origin together makes results impossible to interpret. Keep a baseline request in Repeater and change a single header per test. Record the exact before and after values.

## Command line header work

Curl makes header manipulation straightforward.

```bash
# Add a custom request header
curl -i -H "X-Lab-Test: value" http://127.0.0.1:8080/

# Override the User-Agent header
curl -i -A "LabTester/1.0" http://127.0.0.1:8080/

# Send an explicit Host header
curl -i -H "Host: lab.local" http://127.0.0.1:8080/

# Send a Referer header
curl -i -e "http://127.0.0.1:8080/login" http://127.0.0.1:8080/profile

# Inspect all response headers only
curl -I http://127.0.0.1:8080/
```

The `-H` flag adds or replaces a header. `-A` sets the User-Agent. `-e` sets the Referer. `-I` performs a HEAD request and prints headers. Because some applications treat HEAD differently, confirm important results with a normal GET.

To see headers from a raw connection, netcat is useful.

```bash
nc 127.0.0.1 8080
GET / HTTP/1.1
Host: 127.0.0.1:8080
Accept: text/html
Connection: close

```

## Security analysis

Headers sit at a trust boundary. The application receives them from an untrusted client, yet developers often treat them as facts. Three recurring problems follow.

The first is trusting identity headers. If an application reads a role or username from a custom header without authenticating it, an attacker can set that header and gain privileges. Test this in a lab by adding a plausible header and observing whether the response changes.

The second is trusting network headers. Forwarded and X-Forwarded-For headers are meant to be added by infrastructure. If the application accepts them from any client, access controls based on source address can be bypassed.

The third is missing or weak response security headers. An application that sets no Content-Security-Policy, no X-Frame-Options, and cookies without HttpOnly leaves several browser defences unused. These are not vulnerabilities on their own but they increase the impact of other issues.

Detection means inspecting both directions. Defenders should log unexpected header values, strip untrusted forwarding headers at the edge, and set consistent security headers on every response. Burp's HTTP history and a simple curl command both provide the evidence.

## Advanced topics

Duplicate headers can be processed differently by different components. A front end proxy may read the first occurrence while the application reads the last. This disagreement is the basis of request smuggling and some header based bypasses. Testing it requires careful raw editing and should be done only in an isolated lab.

Header folding, where a value continues on the next line beginning with whitespace, is obsolete and rejected by modern servers. Do not rely on it.

Content-Type confusion occurs when an application accepts a body labelled as form data but parses it as JSON, or the reverse. This matters for cross site request forgery defences and parser inconsistencies. Always confirm which parser actually handled your request by looking at the response.

HTTP/2 uses a compressed header format and pseudo headers such as `:authority`. Burp displays these in a readable form, but the wire representation differs. When comparing a packet capture with a proxy view, expect the names to look different.

## Headers and the browser security model

Headers are one of the main ways a server can instruct a browser to behave safely. Unlike server side validation, which protects the application, these headers protect the user's browser after a page has been delivered.

Content-Security-Policy is the most powerful of them. It lists the sources from which scripts, styles, images, and other resources may be loaded. A strict policy can stop injected script from running even when an application fails to encode output. It is explored in [[Content-Security-Policy]].

SameSite cookies restrict whether a browser sends a cookie with a request that started from another site. This reduces cross site request forgery risk. The attribute is set inside the Set-Cookie header rather than as a separate header, and its three common values are Strict, Lax, and None. A cookie with SameSite=None must also carry Secure.

Strict-Transport-Security tells the browser that the host must only be contacted over HTTPS. It defends against a downgrade attacker who strips the scheme from a link. X-Content-Type-Options with the value nosniff tells the browser not to guess a content type when the server did not declare one clearly.

Frameancestors directives inside Content-Security-Policy and the older X-Frame-Options header tell the browser whether the page may be placed inside an iframe. This is the main defence against clickjacking. A tester checks these headers by sending a normal request and reading the response in Burp or curl.

> [!tip]+ Header inspection is passive
>
> Reading response security headers produces no more traffic than visiting the page normally. It is a passive activity and is safe in any scope where browsing is allowed. Changing request headers is active testing and needs explicit authorisation.

## Worked header tests in a lab

The following tests are suitable for a deliberately vulnerable local application.

Test one concerns the Host header. Send a request to the lab server with the normal Host value and record the response. Then change Host to another name that you know is hosted on the same machine. If a different application appears, virtual host routing is in use. This is mapping, not exploitation, and it helps you understand the target.

Test two concerns the Referer header. Find a sensitive action such as a password change that the application believes is protected by checking the Referer. Remove the header in Repeater and observe whether the action still succeeds. If it does, the control is ineffective. In a real application the correct fix is a server side token, not a header check.

Test three concerns forwarding headers. Add an X-Forwarded-For header with a private address and observe whether a feature that normally denies your lab address becomes available. If it does, the application trusts a client supplied value. The official Burp documentation includes a testing workflow for this exact case.

Test four concerns the Set-Cookie response header. Log in and inspect the header. Note whether HttpOnly, Secure, and SameSite are present. Then try to read the cookie from JavaScript in the browser console. If HttpOnly is set, the value should not be accessible. This demonstrates why the attribute matters.

Each test changes one header and records one observation. Keep the original request in a separate Repeater tab so you can always return to a known good baseline.

## Tools for header work

Burp is the best tool for interactive header editing because it shows the exact text and keeps a history. Curl is the best tool for a repeatable command that can be pasted into a report. Browser developer tools are the best tool for seeing which headers a real browser sends, which matters because a browser adds headers that curl does not.

When a test fails to reproduce, compare the headers from all three. A missing Cookie or a different Accept-Language value is often the reason. This is especially true for applications that customise content by language or device type.

## Common mistakes

Beginners often forget that response headers are as important as request headers, so they miss Set-Cookie and Location values. Another mistake is adding a header with a typo and concluding that the application ignores the feature. Copy header names from the official specification or from a working request. A third mistake is leaving a match and replace rule active, which silently changes headers in later tests.

## Cleanup

After the exercise, remove any custom headers from saved requests, disable match and replace rules, and clear the lab browser state. Restore the virtual machine snapshot so that no test header persists into other work.

## A final verification habit

Before closing a proxy session, send one plain request with no custom headers and compare it with the original baseline. If the two differ, a stale rule or an edited template is still active. This thirty second check prevents most confusing results in the next exercise and is worth making automatic.

## Where to go next

Read [[Cookies]], [[Same-Origin-Policy]], [[CORS]], and [[Content-Security-Policy]] for the headers that shape browser security, and [[Match-and-Replace]] for automatic header rewriting.

## References

- [HTTP Semantics, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [Burp Proxy match and replace rules](https://portswigger.net/burp/documentation/desktop/tools/proxy/match-and-replace) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
