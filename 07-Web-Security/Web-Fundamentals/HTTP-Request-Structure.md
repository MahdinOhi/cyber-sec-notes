---
title: HTTP Request Structure
aliases:
  - HTTP Request Format
  - Request Message Anatomy
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Request Structure

> [!info]+ Key idea
>
> An HTTP/1.1 request is a start line, a set of header fields, an empty line, and an optional body. Each part carries meaning and each part can be malformed or manipulated. Careful parsing of the request line, headers, and body framing is a security requirement, not just a compatibility detail.

## What a Request Contains

A request message has three parts in order:

1. A request line, also called a start line.
2. Zero or more header fields, followed by an empty line.
3. An optional message body.

The structure is defined in RFC 9112 for HTTP/1.1. The meaning of the fields is defined in RFC 9110. See [[HTTP-1.0-and-1.1]].

```http
POST /api/items?lang=en HTTP/1.1
Host: lab.example.test
Content-Type: application/json
Content-Length: 27
Authorization: Bearer lab-token
Accept: application/json

{"name":"lab item","price":5}
```

This illustrative request uses the POST method, targets the path `/api/items` with a query parameter, and carries a JSON body of 27 bytes. The values are examples, not captured traffic.

## The Request Line

The request line has three tokens separated by single spaces: the method, the request target, and the HTTP version.

```text
METHOD request-target HTTP-version
```

The method is described in [[HTTP-Methods]]. The version is usually `HTTP/1.1`. The request target can take different forms depending on context.

| Form | Example | When it is used |
|---|---|---|
| Origin-form | `/path?query` | Normal requests to an origin server |
| Absolute-form | `http://host/path` | Requests to a forward proxy |
| Authority-form | `host:port` | CONNECT requests to a proxy |
| Asterisk-form | `*` | OPTIONS requests applying to the server as a whole |

Using the wrong form can confuse a parser. A request to a forward proxy over plain HTTP uses the absolute form so the proxy knows which host to contact. See [[Forward-Proxies]].

> [!note]+ Query string
>
> The query string is the part after the question mark in a URL. It carries parameters such as `lang=en`. It is part of the request target, not the body. Because URLs appear in logs and browser history, sensitive data should not be placed in a query string.

## Header Fields

A header field has a name, a colon, optional whitespace, a value, and a line ending. Header names are case-insensitive. A field may be repeated, and repeated values can sometimes be joined with commas. Some fields must not be repeated.

Headers are grouped by purpose:

- General headers describe the message or connection, such as `Host`, `Connection`, and `Content-Length`.
- Request headers describe client preferences or context, such as `Accept`, `User-Agent`, and `Referer`.
- Representation headers describe the body, such as `Content-Type` and `Content-Encoding`.
- Conditional headers support caching, such as `If-None-Match` and `If-Modified-Since`.
- Authentication headers carry credentials or authorization data, such as `Authorization` and `Cookie`.
- Custom headers use an `X-` prefix or a vendor name, such as `X-Request-Id`.

See [[HTTP-Headers]] for a full discussion of important headers.

### Host

`Host` names the target host and optional port. HTTP/1.1 requires it. It enables virtual hosting, where one address serves many sites. It also affects generated links and redirects. Treat it as untrusted input unless it is validated against an allowlist.

### Content-Type

`Content-Type` tells the server how to interpret the body. Common values include `application/json`, `application/x-www-form-urlencoded`, `multipart/form-data`, and `text/plain`. A parameter such as `charset=utf-8` names the character encoding. See [[MIME-Types-and-Character-Encoding]].

### Content-Length and Transfer-Encoding

`Content-Length` gives the exact body size in bytes. `Transfer-Encoding: chunked` sends the body in chunks with size prefixes. Using both in the same message creates ambiguity and is a common ingredient in request smuggling. See [[Chunked-Transfer-Encoding]] and [[HTTP-Request-Smuggling-Concepts]].

### Expect

`Expect: 100-continue` asks the server to check the headers before the client sends a large body. The server may answer `100 Continue`, which tells the client to proceed. This saves bandwidth when the request will be rejected.

## Parsing Flow

The diagram shows how a server processes the incoming bytes.

```mermaid
flowchart TD
    A["Read bytes from connection"] --> B["Extract request line"]
    B --> C["Validate method target and version"]
    C --> D["Read header fields until empty line"]
    D --> E{"Body framing indicated?"}
    E -->|Content-Length| F["Read exact byte count"]
    E -->|Chunked| G["Read chunk sizes until zero chunk"]
    E -->|Neither| H["Treat body as empty"]
    F --> I["Dispatch to application"]
    G --> I
    H --> I
```

Each step is a place where implementations can differ. A parser that accepts a space before a colon in a header name may read a field that another parser ignores. A parser that tolerates duplicate `Content-Length` values may choose a different value than another parser. Those differences are not harmless when proxies and origins are chained.

## Security Analysis

The request structure creates several attack surfaces.

Threats and root causes:

- Carriage return and line feed injection. If an application places untrusted data into a header without removing carriage return and line feed characters, the attacker can create extra headers or a new request. This is the root cause of header injection and response splitting.
- Request smuggling through framing ambiguity. Conflicting `Content-Length` and `Transfer-Encoding` headers let two parsers disagree. See [[HTTP-Request-Smuggling-Concepts]].
- Host header manipulation. An unvalidated Host value can poison generated URLs or route a request to the wrong application.
- Oversized headers and bodies. Large headers can exhaust parser memory. Large bodies can exhaust disk or memory if the application buffers them.
- Duplicate header confusion. Two values for a security-relevant header may be interpreted differently by different components.
- Request target confusion. Encoded path segments such as `%2e%2e` may be decoded at different stages by proxy and application, enabling path traversal.
- Content type confusion. A server that guesses a type differently from the declared `Content-Type` may process a file in an unsafe way. See [[MIME-Types-and-Character-Encoding]].
- Method override through form fields. An application that honors `_method` while a proxy checks the real method creates a policy gap. See [[HTTP-Methods]].

Prerequisites for header injection include a feature that places input into headers. Smuggling needs a chain with two parsers. Oversized input needs weak limits.

Impact includes session theft, access control bypass, cache poisoning, and denial of service.

Detection includes logging header counts and sizes, rejecting duplicate framing headers, and monitoring malformed request lines.

Prevention and mitigation:

- Reject control characters in any value placed into a header.
- Reject messages with both `Content-Length` and `Transfer-Encoding`, or normalize them consistently across the chain.
- Validate the Host header against an allowlist.
- Set strict limits on header count, header size, request line length, and body size.
- Decode paths once, in one place, and reject encoded traversal sequences.
- Ensure proxy and application agree on effective methods and header values.
- Use a maintained HTTP library rather than a hand-written parser in production.

> [!warning]+ Do not write a production HTTP parser by hand
>
> The grammar contains many edge cases. Use a tested library. Hand-written parsers are appropriate only for learning in a lab.

Limitations include the need to support legacy clients. Some old clients send malformed but tolerated messages. Decide which quirks to accept and document them.

## Practical Examples

These examples use localhost and lab servers.

### Example 1: Viewing an exact request with curl

```bash
curl -v -X POST http://127.0.0.1:8000/api/items \
  -H "Content-Type: application/json" \
  --data-binary '{"name":"lab item"}'
```

Purpose: verbose mode prints each request line and header. The `--data-binary` flag sends the body without extra processing.

Prerequisites: curl and a local server.

Expected output is illustrative: a `POST /api/items HTTP/1.1` line, a `Content-Type` header, a `Content-Length` header, and the body.

Security implications: seeing the exact bytes helps you verify that headers are not being added unexpectedly. Attackers use the same visibility to craft malformed messages.

Common errors: a 415 status means the server does not accept the content type.

Verification: compare the printed headers with what the server logs.

### Example 2: Sending a raw request in Python

```python
import socket

raw = (
    "GET /path?q=1 HTTP/1.1\r\n"
    "Host: 127.0.0.1:8000\r\n"
    "Accept: */*\r\n"
    "Connection: close\r\n"
    "\r\n"
)

with socket.create_connection(("127.0.0.1", 8000), timeout=5) as s:
    s.sendall(raw.encode("ascii"))
    response = s.recv(4096)

print(response.decode("utf-8", errors="replace")[:200])
```

Purpose: this sends a raw request over a TCP socket and prints the first part of the response. It shows the exact line endings and the empty line that ends the headers.

Prerequisites: Python 3.11 and a local server on port 8000.

Expected output is illustrative: a status line and headers.

Security implications: raw sockets bypass the protections of high-level libraries. Use them only for testing.

Common errors: forgetting the final `\r\n\r\n` makes the server wait for more headers.

Verification: add an extra header and confirm the server parses it.

### Example 3: Checking header limits with requests

```python
import requests

huge = {"X-Lab-Padding": "A" * 9000}
try:
    r = requests.get("http://127.0.0.1:8000/", headers=huge, timeout=5)
    print("Status:", r.status_code)
except requests.exceptions.RequestException as exc:
    print("Request failed:", type(exc).__name__)
```

Purpose: the script sends an unusually large header to test whether the local server rejects oversized headers.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: a status such as 431 for a hardened server, or a connection error.

Security implications: servers should return a clean error rather than crashing. Clients should not send oversized headers.

Common errors: some servers close the connection without a status, which appears as a connection error.

Verification: reduce the padding gradually to find the server's limit and confirm it matches configuration.

## Advanced Topics

HTTP/2 and HTTP/3 do not send a request line. They use pseudo-headers such as `:method`, `:path`, `:scheme`, and `:authority` inside a HEADERS frame. These fields carry the same information as the HTTP/1.1 request line and Host header. A gateway that translates to HTTP/1.1 must convert them correctly. Errors in this conversion can create host confusion or smuggling. See [[HTTP-2]].

Header value joining is another subtle area. When a header appears multiple times, some specifications allow the values to be combined with commas. For cookies, the values are combined with semicolons. An implementation that joins incorrectly may change the meaning of a security header.

Content length counts bytes, not characters. A body containing multibyte UTF-8 characters is longer in bytes than in characters. Mistaking characters for bytes can truncate a body or leave extra bytes that become the next request. See [[MIME-Types-and-Character-Encoding]].

## Common Misconceptions

- Misconception: the body always follows immediately after headers. Correction: it follows after the empty line that ends the header section.
- Misconception: header names are case-sensitive. Correction: they are case-insensitive.
- Misconception: Content-Length counts characters. Correction: it counts bytes.
- Misconception: a request line can contain any URL. Correction: the form depends on whether a proxy is involved.

## Worked Scenario: Tracing a Malformed Request Through the Chain

A lab proxy forwards requests to an origin. A tester sends a request whose header section contains a field written as ` content-length : 5` with spaces around the name and colon. The proxy normalizes the field and sees `Content-Length: 5`. The origin also normalizes it. Both agree, and the request is handled normally. This is a benign case, but it shows that normalization is a security behavior.

The tester then sends two `Content-Length` headers with different values. The proxy keeps the first value and the origin keeps the last. The body is five bytes, so the origin reads a boundary five bytes into the stream while the proxy believes a different boundary. The result is an extra request fragment at the origin. The tester stops at this point and reports the finding, because continuing would risk desynchronizing the shared connection.

The team fixes the issue by rejecting duplicate framing headers at the proxy before any routing occurs. They also reject header names with leading or trailing whitespace. The tester repeats both experiments and confirms that the proxy returns 400 for each. Direct requests to the origin also return 400 after the origin is hardened.

The tester next examines the request target. A path containing `%2e%2e` is decoded by the proxy before routing and again by the application. The combination resolves to a file outside the intended directory. The team changes the design so decoding happens once at the edge, and the application receives a canonical path with encoded traversal sequences rejected.

The final part of the exercise is evidence. The tester records the exact bytes of each crafted request, the status returned by the proxy, the status returned by the origin, and the relevant log lines. Each fix is tied to a specific observation. A reviewer can then confirm that the fix addresses the root cause rather than only one test string.

This scenario shows why the request structure matters beyond formatting. The start line, header names, header values, empty line, and body framing are all parsed by several components. Any difference in parsing can become a security boundary failure. The durable fix is strict, consistent parsing at every hop.

## Request Structure in HTTP/2 and HTTP/3

The concepts of method, target, scheme, authority, and headers survive in modern versions even though the bytes change. In HTTP/2 and HTTP/3, a request begins with a HEADERS frame containing pseudo-header fields. The `:method` field carries the method, `:path` carries the path and query, `:scheme` carries the scheme, and `:authority` carries the host and port. These fields must appear before ordinary headers and must not be duplicated with conflicting values. A gateway converting to HTTP/1.1 maps them into the request line and the Host header.

This translation is a security boundary. A gateway that trusts a client-supplied `:authority` without validation can route a request to the wrong virtual host. A gateway that copies a path containing encoded traversal characters to the origin without normalization can enable path traversal. A gateway that joins repeated headers incorrectly can create conflicting values. Reviewers should inspect the headers the origin actually receives, not only the client request.

Another difference is that modern versions do not use `Content-Length` in the same way. DATA frames carry the body and END_STREAM marks its end. When a gateway converts this to HTTP/1.1, it may generate chunked encoding because the final size is unknown. That generated framing must be consistent with any header the gateway adds. A conflicting value reintroduces classic smuggling risk in an otherwise modern deployment.

For learners, the practical lesson is that the structured view of a request is stable while the encoding changes. Method, target, headers, and body remain the concepts to reason about. When debugging a modern protocol, map its frames back to those concepts and ask which component performs the translation. Most security bugs in mixed-version systems appear at that translation point.

## Summary

An HTTP request contains a request line with method, target, and version, followed by headers, an empty line, and an optional body. Header fields describe the host, content, preferences, credentials, and framing. Parsing must be consistent across every component in the chain. Reject control characters, conflicting framing headers, oversized input, and unvalidated Host values. Use tested libraries for production parsing. The next note examines the structure of responses.

## References

- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [OWASP: HTTP Request Smuggling](https://owasp.org/www-community/attacks/HTTP_Request_Smuggling) — OWASP. Accessed 2026-11-26.
- [HTTP/2 pseudo-headers](https://www.rfc-editor.org/rfc/rfc9113#section-8.3) — RFC 9113 section 8.3 — RFC Editor. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Python socket documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation. Accessed 2026-11-26.
- [MDN Web Docs: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla. Accessed 2026-11-26.
