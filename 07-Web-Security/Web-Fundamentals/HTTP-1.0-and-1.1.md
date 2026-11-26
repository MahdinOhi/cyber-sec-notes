---
title: HTTP 1.0 and 1.1
aliases:
  - HTTP/1.0 and HTTP/1.1
  - HTTP One Point One
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP 1.0 and 1.1

> [!info]+ Key idea
>
> HTTP/1.0 and HTTP/1.1 are text-based request and response protocols. HTTP/1.1 added persistent connections, the Host header, chunked transfer encoding, and richer caching. Its flexible framing rules are also the root of request smuggling, because two components can disagree about where one message ends and the next begins.

## What Defines These Versions

HTTP/1.0 was documented in RFC 1945 in 1996. HTTP/1.1 was first defined in RFC 2068 in 1997, revised in RFC 2616 in 1999, and clarified in RFC 7230 through RFC 7235 in 2014. The current normative documents are RFC 9110 for semantics and RFC 9112 for message syntax, published in 2022. See [[HTTP-History-and-Versions]].

Both versions are text protocols. A message is a sequence of lines encoded in ASCII or another character set, with headers in a name-and-value form. The first line of a request is a request line. The first line of a response is a status line. An empty line separates headers from the body. This human-readable design helped the Web grow, but it also makes parsing ambiguity possible.

> [!note]+ Text protocol consequence
>
> Because messages are text, a parser must decide where headers end and where the body ends. If two parsers use different rules, an attacker can craft a message that one reads as one request and the other reads as two. That is request smuggling.

## Key Differences

| Feature | HTTP/1.0 | HTTP/1.1 |
|---|---|---|
| Connections | New connection per request by default | Persistent connections by default |
| Host header | Optional and often absent | Required |
| Transfer encoding | Not defined | Chunked encoding supported |
| Caching | Basic Expires header | Cache-Control, ETag, Vary, conditional requests |
| Range requests | Not standard | Supported with Range and Content-Range |
| Expect | Not defined | 100-continue mechanism |
| Status codes | Fewer | Expanded set |
| Pipelining | Not supported | Supported in theory, rarely used |

## Message Structure

A request has three parts: a start line, header fields, and an optional body.

```http
POST /submit HTTP/1.1
Host: lab.example.test
Content-Type: application/x-www-form-urlencoded
Content-Length: 23

name=lab&action=submit
```

```http
HTTP/1.1 201 Created
Date: Tue, 26 Nov 2026 12:00:00 GMT
Content-Type: text/plain; charset=utf-8
Content-Length: 9

Created OK
```

These values are illustrative, not captured traffic. The request line contains the method (`POST`), the target (`/submit`), and the version (`HTTP/1.1`). The status line contains the version, a three-digit code (`201`), and a reason phrase (`Created`). Each header is a name followed by a colon and a value. The empty line before the body is required. See [[HTTP-Request-Structure]] and [[HTTP-Response-Structure]].

### Framing: How the Body Ends

The receiver must know where the body ends, especially when one connection carries several requests. HTTP/1.1 supports three main methods:

1. `Content-Length` states the exact number of bytes in the body.
2. Chunked transfer encoding sends the body as a series of chunks, each preceded by a size in hexadecimal. A zero-size chunk ends the body.
3. Connection close delimits the body. The server closes the connection when the response is complete. This is the older HTTP/1.0 style.

```http
HTTP/1.1 200 OK
Content-Type: text/plain
Transfer-Encoding: chunked

4
Wiki
5
pedia
0
```

This illustrative response encodes the word Wikipedia in two chunks. The first chunk has size 4, the second size 5, and the zero chunk ends the message. See [[Chunked-Transfer-Encoding]].

> [!warning]+ Conflicting framing is dangerous
>
> If a message has both `Content-Length` and `Transfer-Encoding: chunked`, the specification says transfer encoding takes precedence and the content length should be ignored. Many implementations disagree or handle the conflict inconsistently. Attackers exploit that disagreement.

## Persistent Connections and Pipelining

HTTP/1.0 normally closed the connection after each response. HTTP/1.1 keeps it open by default. A persistent connection, also called keep-alive, lets the client send several requests over the same Transmission Control Protocol (TCP) connection. This avoids repeated handshakes and improves speed. The `Connection` header can signal `keep-alive` or `close`.

Pipelining lets a client send multiple requests without waiting for each response. The server should answer in order. Pipelining was never widely deployed because many proxies handled it badly, and head-of-line blocking remained: a slow first response delayed later ones. HTTP/2 solved this properly with multiplexing. See [[Persistent-Connections]] and [[HTTP-Multiplexing]].

## The Host Header and Virtual Hosting

HTTP/1.1 requires the `Host` header. It names the target host and optional port. This allows one server to serve many websites, a practice called virtual hosting. Without `Host`, the server would not know which site a request belongs to.

```http
GET /index.html HTTP/1.1
Host: site-a.example.test
```

```http
GET /index.html HTTP/1.1
Host: site-b.example.test
```

These two illustrative requests may reach the same address but return different sites. Security relevance: if an application builds absolute links or password reset URLs from the Host header without validation, an attacker can supply a different host and poison those links. See the host header notes in the Common Vulnerabilities chapter.

## Caching and Conditional Requests

HTTP/1.1 added `Cache-Control` directives and validators. A validator is metadata that describes a version of a resource. The `Last-Modified` header gives a timestamp. The `ETag` header gives an opaque identifier, often a hash of the content. A client can send `If-Modified-Since` or `If-None-Match` to ask whether the resource changed. If not, the server returns `304 Not Modified` with no body. See [[HTTP-Caching-and-Conditional-Requests]].

Range requests let a client ask for part of a resource using `Range: bytes=0-1023`. The server replies with `206 Partial Content` and a `Content-Range` header. This supports resuming downloads and streaming video. See [[Range-Requests]].

The `Expect: 100-continue` mechanism lets a client ask permission before sending a large body. The server replies `100 Continue` if it will accept the upload. This avoids wasting bandwidth on a request the server would reject.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request headers with Expect 100-continue
    S->>C: 100 Continue
    C->>S: Request body
    S->>C: 201 Created
```

## Security Analysis

HTTP/1.1 flexibility is the source of several important attacks.

Threats and root causes:

- Request smuggling. There are three classic variants. In CL.TE, the front-end uses `Content-Length` and the back-end uses chunked encoding. In TE.CL, the front-end uses chunked and the back-end uses content length. In TE.TE, both support transfer encoding but one can be tricked into ignoring it through obfuscation. The attacker sends a crafted request that the front-end forwards as one message but the back-end reads as two. See [[HTTP-Request-Smuggling-Concepts]].
- Desynchronization after smuggling. The second request the back-end sees may be attached to another user's request, letting the attacker steal a response or bypass an access check.
- Host header injection. Unvalidated Host values can poison generated links and redirects.
- Response splitting. Carriage return and line feed characters in a header value can create additional headers or a second response. Frameworks now block this, but custom code may not.
- Slowloris denial of service. The attacker opens many connections and sends headers slowly, holding server resources.
- Expect abuse. A client that sends `Expect: 100-continue` but never sends the body can hold a connection open. Timeouts limit this.
- Method abuse. Methods such as TRACE, PUT, and DELETE may be enabled unnecessarily. TRACE can reflect headers and was used in cross-site tracing attacks. See [[HTTP-Methods]].

Prerequisites for smuggling include a chain of two parsers with different behavior, such as a proxy and an origin. Host header injection needs a feature that generates absolute URLs. Slowloris needs many open connections.

Impact includes stolen sessions, cache poisoning, bypassed access controls, and outages.

Detection includes scanning for requests that contain both `Content-Length` and `Transfer-Encoding`, monitoring unusual chunk sizes, and testing whether front-end and back-end parse the same message identically.

Prevention and mitigation:

- Reject any request that has both framing headers, unless the deployment requires otherwise and behavior is verified.
- Normalize or reject obfuscated header names and values.
- Ensure proxy and origin use the same HTTP implementation where possible.
- Validate the Host header against an allowlist.
- Set conservative header read timeouts and connection limits.
- Disable unnecessary methods.
- Strip carriage return and line feed characters from any value placed in a header.

> [!important]+ Agreement between parsers is a security requirement
>
> A front-end and back-end that disagree about message boundaries create a vulnerability even when both are individually correct. Test the whole chain, not just each component.

Limitations include legacy clients and intermediaries. Some old devices still send HTTP/1.0 style messages, so servers must remain tolerant while staying strict about ambiguity.

## Practical Examples

These examples use localhost and lab servers.

### Example 1: Sending a raw request with netcat

```bash
printf 'GET / HTTP/1.1\r\nHost: 127.0.0.1:8000\r\nConnection: close\r\n\r\n' \
  | nc 127.0.0.1 8000
```

Purpose: this writes an HTTP request byte by byte and sends it with netcat. It shows the exact carriage return and line feed characters that separate lines. The `Connection: close` header tells the server to close after responding.

Prerequisites: netcat installed and a local server on port 8000.

Expected output is illustrative: a status line such as `HTTP/1.0 200 OK`, headers, and the page body.

Security implications: raw requests let an attacker control every byte, including ambiguous framing. Defenders should test their own services this way.

Common errors: a missing final empty line causes the server to wait forever. Ensure the request ends with `\r\n\r\n`.

Verification: change `HTTP/1.1` to `HTTP/1.0` and compare the response.

### Example 2: Observing framing headers with curl

```bash
curl -v -X POST http://127.0.0.1:8000/submit \
  -H "Content-Type: text/plain" \
  --data-binary "lab body"
```

Purpose: curl automatically adds a `Content-Length` header when a body is sent. Verbose mode shows the exact request headers. This helps you see normal framing before studying ambiguous cases.

Prerequisites: curl and a local server that accepts POST.

Expected output is illustrative: a `Content-Length: 8` header for the string `lab body`.

Security implications: an attacker who can add a second framing header may create smuggling. Test that your edge rejects such requests.

Verification: add `-H "Transfer-Encoding: chunked"` and observe how the local server handles the conflict. Use only your own server.

### Example 3: Building a raw request in Python

```python
import socket

request = (
    "GET / HTTP/1.1\r\n"
    "Host: 127.0.0.1:8000\r\n"
    "Connection: close\r\n"
    "\r\n"
)

with socket.create_connection(("127.0.0.1", 8000), timeout=5) as sock:
    sock.sendall(request.encode("ascii"))
    data = sock.recv(4096)

print(data.decode("utf-8", errors="replace")[:200])
```

Purpose: this opens a TCP socket, sends a raw HTTP request, and prints the first part of the response. It demonstrates that HTTP/1.x is plain text over TCP.

Prerequisites: Python 3.11 and a local server on port 8000.

Expected output is illustrative: a status line and headers.

Security implications: writing raw requests is useful for testing but error-prone. Use trusted libraries for normal applications.

Common errors: an empty response means the request was malformed or the server closed the connection.

Verification: compare the result with `curl -v` output.

## Advanced Topics

Connection reuse changes how servers track state. A keep-alive connection may carry requests from different users if a shared proxy multiplexes them incorrectly. This is one reason proxies must reset connection state between requests.

Header normalization is a subtle defense. A proxy should reject or canonicalize header names with unusual whitespace or casing, because one parser may treat `Content-Length` and ` content-length ` as different fields while another treats them as the same. Obfuscation techniques use extra spaces, tab characters, or duplicated headers to create such disagreements.

The `Transfer-Encoding` header can list multiple codings. If it contains `chunked` more than once or in an odd position, behavior varies. RFC 9112 states that chunked must be the final coding. Implementations that ignore this rule create risk.

Modern HTTP/2 and HTTP/3 do not use these text framing rules, but translation to HTTP/1.1 at an origin can reintroduce them. A fully modern front end talking to a legacy origin is still exposed.

## Common Misconceptions

- Misconception: HTTP/1.1 encrypts data. Correction: encryption comes from TLS, not the HTTP version.
- Misconception: the Host header is optional in HTTP/1.1. Correction: it is required.
- Misconception: chunked encoding hides the total size. Correction: it streams the body but the chunks still reveal size as they arrive.
- Misconception: request smuggling requires a vulnerable server. Correction: it usually requires two components that disagree, even if each is correct alone.

## Worked Scenario: Finding a Framing Bug in a Proxy Chain

A lab deployment has a front proxy and an origin server. Users report that occasional responses contain fragments of another user's page. An engineer suspects framing desynchronization and reproduces the issue in a controlled lab.

The first test is simple observation. The engineer sends a normal GET request through the chain with verbose output and records the request and response headers. Both components report `Content-Length` and no `Transfer-Encoding`. The chain looks consistent for ordinary traffic.

The second test introduces ambiguity. The engineer sends a POST request with both `Content-Length` and `Transfer-Encoding: chunked` to the proxy. The proxy returns 200 and forwards the message. The engineer then sends the same message directly to the origin. The origin also returns 200. Both components accept the ambiguous input, which is already a problem, but it does not yet explain the symptom.

The third test checks how each component interprets the body. The engineer crafts a chunked body whose declared content length differs from the bytes the chunked parser consumes. Through the proxy, the backend logs two requests where the client sent one. Directly at the origin, only one request is logged. This confirms that the proxy and origin use different framing rules for the same bytes.

The fix has two parts. The proxy is configured to reject any message with both framing headers, returning 400 before routing. The origin is configured to do the same, so a direct attack is also blocked. The engineer repeats the third test and confirms that no second request appears in either log.

The fourth test checks connection reuse. Because desynchronized bytes can remain in a buffer, the engineer disables connection reuse between proxy and origin for the affected service. This costs performance but removes the shared buffer that allowed the leftover bytes to attach to another user's request. After the framing fix is verified, the team decides whether reuse can be safely restored with a single parser implementation on both sides.

The engineer records each request, the observed logs, and the configuration change. The key lesson is that each component can be individually correct while the chain is unsafe. Testing must cover the path, not only the endpoints.

## Summary

HTTP/1.0 and HTTP/1.1 use readable text messages with a start line, headers, an empty line, and a body. HTTP/1.1 added persistent connections, mandatory Host headers, chunked encoding, caching validators, range requests, and the Expect mechanism. Those same features create framing ambiguity, which enables request smuggling and related attacks. Reject conflicting framing headers, validate Host, tighten timeouts, and test every proxy and origin pair. The next note examines HTTP/2, which replaces text framing with binary frames.

## References

- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol HTTP/1.0](https://www.rfc-editor.org/rfc/rfc1945) — T. Berners-Lee et al., RFC 1945 — RFC Editor. Accessed 2026-11-26.
- [HTTP Request Smuggling](https://portswigger.net/web-security/request-smuggling) — PortSwigger. Accessed 2026-11-26.
- [OWASP: Host Header Injection](https://owasp.org/www-community/vulnerabilities/Host_Header_Injection) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Python socket documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation. Accessed 2026-11-26.
