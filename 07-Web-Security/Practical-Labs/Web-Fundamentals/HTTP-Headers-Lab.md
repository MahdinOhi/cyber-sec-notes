---
title: HTTP Headers Lab
aliases:
  - HTTP Headers Inspection Lab
tags:
  - web-security
  - practical-lab
  - http
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Headers Lab

> [!info]+ Key idea
>
> HTTP headers carry metadata that controls caching, content type, security policy, and authentication. In this lab you set headers on a local server, send them with `curl`, and watch how a browser and a client interpret them.

## Title

HTTP Headers Lab. A local study of request and response headers, including security headers and client-controlled headers.

## Objective

You will inspect common request headers and response headers. You will add custom headers, observe which ones a server trusts, and see how a missing or wrong header changes behavior. You will also separate headers that a browser generates from headers an application sets. The goal is to read a header list and explain what each line does.

## Difficulty

Beginner to intermediate. You should have finished [[HTTP-Request-Response-Lab]] or know the message format.

## Learning Outcomes

After finishing this lab, you can:

1. Name common request headers and state what the browser puts in them.
2. Name common response headers and state what the server puts in them.
3. Set a custom response header in a Python server and verify it with `curl`.
4. Explain the difference between a standard header and a custom `X-` header.
5. Explain how `Content-Type` and `X-Content-Type-Options` affect browser parsing.
6. Recognize that a client can set arbitrary request headers and why servers must not trust them blindly.

## Prerequisites

- Python 3.11 or newer with the standard library.
- `curl` 8 or newer.
- A browser with developer tools.
- Completion of a basic HTTP message lab is helpful.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local header server. |
| `curl` | Sends requests with selected headers and shows response headers. |
| Browser devtools | Shows the headers the browser sends and receives. |
| Text editor | Edits the server script. |

## Software Versions

Use Python 3.11 and `curl` 8.x. Any current browser with a Network panel works. Confirm versions before starting.

```bash
python --version
curl --version
```

These commands print installed versions. Record them in your notes so results can be reproduced.

## Lab Architecture

A local Python server sends a fixed set of response headers. `curl` and a browser send requests. You change the headers in the server and compare results. Nothing contacts an outside host.

```mermaid
flowchart LR
  CL["curl or browser"] --> SRV["Local header server 127.0.0.1 8091"]
  SRV --> RESP["Response with selected headers"]
  RESP --> INSPECT["Inspect with curl -i and devtools"]
  INSPECT --> NOTE["Record observed behavior"]
```

The inspect step uses two tools. `curl -i` prints raw response headers. Browser devtools shows how the browser applies them. Comparing both teaches the difference between a header being present and a header being enforced.

## Environment Setup

```python
# header_server.py - local server on 127.0.0.1:8091.
from http.server import BaseHTTPRequestHandler, HTTPServer

PAGE = b"<!doctype html><html><body><h1>Header lab</h1></body></html>"

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        request_ua = self.headers.get("User-Agent", "none")
        body = PAGE + ("<p>UA: " + request_ua + "</p>").encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("X-Lab-Header", "dummy-value")
        self.send_header("Cache-Control", "no-store")
        self.send_header("X-Content-Type-Options", "nosniff")
        self.send_header("Referrer-Policy", "no-referrer")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("127.0.0.1", 8091), Handler).serve_forever()
```

This server returns an HTML page plus five headers. `X-Lab-Header` is a custom demonstration value. `Cache-Control`, `X-Content-Type-Options`, and `Referrer-Policy` are security-relevant. The server also echoes the request's `User-Agent` into the page so you can see a client-supplied value.

```bash
python header_server.py
```

Run it in a terminal and leave it listening.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Only contact `127.0.0.1:8091`. Do not point `curl` or a browser at public hosts during this lab. Use dummy values in every header.

- Do not put real cookies or tokens into a request header.
- Do not change the bind address to `0.0.0.0`.
- Keep security header experiments on the local page. A wrong header on a real site can break users.
- Stop the server when you finish.

## Step-by-Step Procedure

1. Start the server with `python header_server.py`.
2. Run `curl -i http://127.0.0.1:8091/` and read every response header.
3. Run `curl -I http://127.0.0.1:8091/` and compare with the previous output.
4. Send a custom request header with `curl -H "X-Lab-Request: alpha"`.
5. Change your user agent with `curl -A "LabClient/1.0"` and confirm the echoed value in the body.
6. Open the page in a browser and inspect the Network panel. Compare its request headers with the ones `curl` sent.
7. Remove `X-Content-Type-Options` from the server, restart, and observe that the browser may sniff content differently. Restore it after the test.
8. Change `Cache-Control` from `no-store` to `max-age=60` and reload. Observe caching behavior in devtools.
9. Restore the original file and stop the server.

## Commands and Code

```bash
curl -i http://127.0.0.1:8091/
```

The `-i` flag prints response headers followed by the body. Read the status line, then each header. The `Content-Length` value should match the number of bytes in the body.

```bash
curl -I http://127.0.0.1:8091/
```

The `-I` flag sends a HEAD request. The server returns headers with no body. Compare the header list with the GET response. A well-behaved server returns the same metadata for both methods.

```bash
curl -H "X-Lab-Request: alpha" -A "LabClient/1.0" http://127.0.0.1:8091/
```

`-H` adds a request header. `-A` sets the user agent. The page echoes the user agent, so you can confirm the server saw it. This shows that request headers are fully controlled by the client.

```python
# Request header names the browser sends automatically.
# You will typically see: Host, User-Agent, Accept, Accept-Language,
# Accept-Encoding, Connection, and a Sec-Fetch-* set.
```

This is a reference list, not executable code. `Sec-Fetch-*` headers are generated by the browser and describe request context. Page script cannot set them. That is why servers use them for isolation decisions. See [[Cross-Origin-Data-Leakage]].

```http
GET / HTTP/1.1
Host: 127.0.0.1:8091
User-Agent: LabClient/1.0
Accept: */*
X-Lab-Request: alpha
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-Dest: document
```

This block shows the kind of request the browser or `curl` produces with your changes. Each line is a name-value pair. `Sec-Fetch-Site` tells the server the request came from the same origin.

## Expected Output

The following is illustrative. It is not captured output.

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
X-Lab-Header: dummy-value
Cache-Control: no-store
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Content-Length: 88

<!doctype html><html><body><h1>Header lab</h1></body></html><p>UA: LabClient/1.0</p>
```

Expect the custom header and the three security headers. The user agent line in the body should match the `-A` value. In browser devtools, the request header list will be longer than the `curl` list because the browser adds `Accept-Language`, `Accept-Encoding`, and `Sec-Fetch-*` headers.

## Technical Explanation

Headers are metadata carried with an HTTP message. They solve problems that the request line cannot. The `Host` header lets one server host many websites. `Content-Type` tells the receiver how to interpret a body. `Content-Length` gives the body size. `Accept` and `Accept-Encoding` let the client describe what it can handle. Authorization cookies travel in a `Cookie` header, and the server sets them with `Set-Cookie`.

Response headers can carry security instructions. `X-Content-Type-Options: nosniff` tells the browser not to guess a different content type when the server declares one. Without it, a page served as `text/plain` may be interpreted as HTML in some cases. `Referrer-Policy` limits what URL information the browser sends when the user follows a link. `Cache-Control` decides whether a response may be stored and reused. These are covered in depth in [[X-Content-Type-Options]], [[Referrer-Policy]], and [[Cache-Control-Headers]].

Custom `X-` headers were once the usual way to add new headers. Standards bodies now prefer unprefixed names for standardized headers. A custom header has no defined behavior unless your application implements it. Never assume a custom header protects you.

The most important security lesson is that request headers are client-controlled. A `curl` user can set any header value. Servers must validate any header that affects a decision. `Origin` and `Referer` are useful for cross-site checks because browsers generate them, but even those require careful handling. See [[Origin-and-Referer-Validation]].

`Sec-Fetch-*` headers are different because the browser, not page script, writes them. They describe the context of a request: whether it is same-site, what mode it uses, and what destination it targets. Servers use them to reject cross-site writes.

### Extended Header Reference

Headers fall into groups by purpose. Representation headers describe the body: `Content-Type`, `Content-Length`, `Content-Encoding`, and `Content-Language`. Cache headers control reuse: `Cache-Control`, `ETag`, `Last-Modified`, and `Expires`. Negotiation headers let the client express preferences: `Accept`, `Accept-Language`, and `Accept-Encoding`. Security headers instruct the browser: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, and `Referrer-Policy`. Request context headers are generated by the browser: the `Sec-Fetch-*` family and `Sec-CH-*` client hints.

Knowing the group helps you predict behavior. A representation header that disagrees with the body causes parsing problems. A cache header that is too permissive can store private data. A security header that is missing leaves a default behavior in place. A request context header gives the server information that page script cannot forge.

### The Host Header in Detail

The `Host` header tells a server which website the client wants. It is required in HTTP/1.1. A single IP address can host many sites because the server reads this header to select a configuration. If an application builds links or password reset URLs from the Host header without validation, an attacker can supply a different value and poison those links. This is host header injection. See [[Host-Header-Injection]]. The safe pattern is to configure an allowed host list and build absolute URLs from that list.

### Content Sniffing

Content sniffing is the browser practice of guessing a content type when the declared type is missing or ambiguous. It was useful when servers often sent wrong types. It became a security problem when a file intended as text was interpreted as HTML and its scripts ran. `X-Content-Type-Options: nosniff` tells the browser to trust the declared type. Test the behavior with a local page that declares `text/plain` and contains markup. Then add the header and compare.

### Caching Signals

`Cache-Control: no-store` tells every cache not to save the response. `no-cache` allows storage but requires revalidation before reuse. `private` limits storage to a browser cache and forbids shared caches. `public` permits shared caches. `max-age` gives a freshness lifetime in seconds. A private account page should use `no-store`; a static asset can use a long `max-age` with a versioned filename. See [[Cache-Control-Headers]].

### Self-Check Questions

1. Which header lets one IP serve many sites? `Host`.
2. Which request headers can page script not set? The `Sec-Fetch-*` family.
3. What does `nosniff` prevent? Content type guessing.
4. Which cache directive forbids all storage? `no-store`.
5. Why should a server validate the Host header? It may be used to build links and reset URLs.

### Recording Your Evidence

Write a short table with three columns: header, where it appeared, and what it controls. Fill it from your `curl -i` output and the devtools Network panel. Add a row for a header you did not expect. Unexpected headers are often the browser's own additions, and recognizing them is a practical skill.

## Security Analysis

Headers sit at a trust boundary. Treat request headers as untrusted input and response headers as instructions you control.

- A `Host` header that the application trusts without validation can poison links or caches. See [[Host-Header-Injection]].
- A response served with the wrong `Content-Type` can lead to content sniffing issues. See [[MIME-Types-and-Character-Encoding]].
- A missing `Referrer-Policy` may leak internal URLs to third parties.
- A permissive `Cache-Control` on a private page can store sensitive content in a shared cache.
- A missing `X-Frame-Options` or `frame-ancestors` allows framing. See [[Clickjacking-Defenses]].
- `Set-Cookie` without `HttpOnly`, `Secure`, or `SameSite` weakens session security. See [[Cookie-Inspection-Lab]].

In this lab, every vulnerability is hypothetical because the page and data are dummy. The same header rules apply on real sites, where mistakes affect users. Use the lab to build the habit of reading headers before changing them.

### Further Practice

Extend the lab with three small experiments. First, add a `Content-Language` header and confirm it appears in `curl -i`. Second, send an `Accept` request header with a specific value and observe that the server in this lab ignores it; in a real application it would drive content negotiation. Third, add a `Cache-Control: public, max-age=60` header and reload the page twice, checking devtools to see whether the browser reused the cached copy. Each experiment adds one line to your header table.

### Header Review Checklist

Use this checklist when you read a response in a real assessment. Does the response declare a content type that matches the body? Does it include a cache policy appropriate for the data? Does it send a CSP, and does that CSP contain `'unsafe-inline'`? Does it send HSTS on an HTTPS response? Does it set `Referrer-Policy`? Are cookies scoped with HttpOnly, Secure, and SameSite? Does it send framing controls? A missing header is not always a finding, but it is always a question worth asking.

### Common Errors in Interpretation

A header being present does not mean it is enforced. CSP is ignored by very old browsers. HSTS is ignored over HTTP. `X-Frame-Options` is ignored when `frame-ancestors` is present. A `Referrer-Policy` value can be overridden by a more specific rule on a link. Read the actual behavior in the browser, not only the header text. This is why the lab uses both `curl` and devtools.

Another error is to assume every header came from the application. Reverse proxies and servers add headers of their own. Compare the response headers from your app with the headers seen through a proxy before attributing a value to a specific layer.

### Self-Check

Explain why `Host` is required in HTTP/1.1. Explain what `Content-Length` tells the receiver. State the difference between `no-store` and `no-cache`. Name a header that the browser generates and page script cannot set. State what `nosniff` prevents. If you can answer these five questions, you can read a header list with confidence.

## Verification

You completed the lab when:

1. `curl -i` shows all five response headers from the server.
2. `curl -I` shows headers with no body.
3. The custom request header appears in the server echo or in devtools.
4. The echoed user agent matches the `-A` value.
5. Browser devtools shows `Sec-Fetch-*` headers that `curl` did not send.
6. Changing `Cache-Control` changes what devtools reports about caching.
7. All requests went to `127.0.0.1:8091`.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Headers not shown | Used `curl` without `-i` or `-v` | Add `-i` for headers plus body. |
| HEAD returns a body | Server handler does not distinguish HEAD | Use `-i GET` for this lab. |
| User agent not echoed | Wrong header spelling | Use exactly `User-Agent`. |
| Devtools shows many extra headers | Browser adds them automatically | Expected. Compare with `curl`, not with a fixed list. |
| Page renders as text | `Content-Type` changed accidentally | Restore `text/html; charset=utf-8`. |

## Cleanup

1. Stop the server with Ctrl+C.
2. Close the browser tab for the local page.
3. Restore the original server file if you edited it.
4. Confirm no listener remains on port 8091.
5. Keep the header list you wrote in your notes.

## Review Questions

1. Why can one IP address host many websites using the `Host` header?
2. Which request headers can a page script not set?
3. What does `X-Content-Type-Options: nosniff` tell the browser?
4. Why is `Cache-Control: no-store` used for private pages?
5. What does `Referrer-Policy: no-referrer` hide?
6. Why must a server validate any request header that affects a security decision?
7. How does a custom `X-` header differ from a standardized header?

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — Internet Engineering Task Force. Accessed 2026-11-26.
- [HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Referrer-Policy](https://www.w3.org/TR/referrer-policy/) — World Wide Web Consortium. Accessed 2026-11-26.
- [Fetch Metadata Request Headers](https://www.w3.org/TR/fetch-metadata/) — World Wide Web Consortium. Accessed 2026-11-26.
