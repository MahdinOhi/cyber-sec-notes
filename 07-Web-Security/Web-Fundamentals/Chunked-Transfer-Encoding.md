---
title: Chunked Transfer Encoding
aliases:
  - Chunked Encoding
  - Transfer-Encoding Chunked
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Chunked Transfer Encoding

> [!info]+ Key idea
>
> Chunked transfer encoding sends an HTTP body as a sequence of sized pieces, so the sender does not need to know the total length in advance. It is defined for HTTP/1.1 and is useful for streaming. Its flexible syntax is also a main ingredient in request smuggling, because two parsers can disagree about where a message ends.

## What Chunked Encoding Is

Chunked transfer encoding is a framing method for HTTP/1.1. Instead of declaring a single `Content-Length`, the sender breaks the body into chunks. Each chunk begins with a size in hexadecimal digits, followed by a carriage return and line feed, the chunk data, and another carriage return and line feed. A zero-size chunk ends the body. The syntax is defined in RFC 9112. See [[HTTP-1.0-and-1.1]] and [[HTTP-Request-Structure]].

> [!note]+ Why it exists
>
> A server generating a large page may not know the final size before it starts sending. With chunked encoding it can stream each piece as it becomes ready. This supports live streams and large downloads without buffering the entire body.

## Chunk Format

A chunked body looks like this. The values are illustrative.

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

The first line, `4`, says the next chunk contains four bytes. The data `Wiki` follows. The next chunk is `5` bytes, containing `pedia`. The line `0` is the last chunk and ends the message. An optional trailer section may follow the zero chunk.

### Chunk Extensions

A chunk size line may include extensions after a semicolon. For example, `4;name=value` declares a four-byte chunk with an extension. Extensions are rarely used. Parsers must handle them correctly, because an implementation that stops at the semicolon and another that reads further can disagree.

### Trailers

After the zero chunk, the sender may send header fields called trailers. A `Trailer` header in the initial header section announces which fields will appear. Trailers can carry checksums or signatures computed after the body is generated. Some proxies remove trailers, which can cause disagreement between components. See [[HTTP-Response-Structure]].

```mermaid
flowchart TD
    A["Transfer-Encoding chunked header"] --> B["Read chunk size line in hexadecimal"]
    B --> C["Read exactly that many data bytes"]
    C --> D["Read trailing carriage return and line feed"]
    D --> E{"Chunk size zero?"}
    E -->|No| B
    E -->|Yes| F["Read optional trailer fields"]
    F --> G["Message complete"]
```

## Parsing Rules

A compliant parser follows strict rules:

1. The size is written in hexadecimal without a `0x` prefix.
2. The size line may contain chunk extensions separated by semicolons.
3. The data length is exactly the declared size.
4. A carriage return and line feed follow the data.
5. A zero-size chunk terminates the body.
6. Trailer fields, if present, follow the zero chunk.

Deviations from these rules are common in attacks. A parser that accepts a size with a leading space, a plus sign, or an overly long digit string may interpret a message differently from a strict parser.

## Security Analysis

Chunked encoding is central to request smuggling.

Threats and root causes:

- CL.TE smuggling. The front-end uses `Content-Length` and the back-end uses chunked encoding. An attacker crafts a body that the front-end forwards in full but the back-end splits into two requests. See [[HTTP-Request-Smuggling-Concepts]].
- TE.CL smuggling. The front-end uses chunked encoding and the back-end uses content length. The attacker hides a second request in bytes the back-end treats as a new message.
- TE.TE smuggling. Both components support transfer encoding, but one can be tricked into ignoring it through obfuscation, such as unusual spacing or duplicate headers.
- Chunk size confusion. Extremely large hexadecimal values, leading whitespace, or extra characters can cause integer overflow or parser disagreement.
- Trailer abuse. If a security decision uses a trailer that one component drops and another honors, behavior diverges.
- Chunk extension injection. Unusual extension syntax may be parsed differently by different implementations.
- Denial of service. A body made of millions of one-byte chunks forces the parser to do much work per byte. Rate limits and chunk count limits help.
- Response smuggling. A server that reflects a chunked body into a response without proper handling can confuse a client.

Prerequisites for smuggling include a chain with two parsers using different framing rules. Trailer abuse needs a component that honors trailers.

Impact includes stolen requests, cache poisoning, access control bypass, and outages.

Detection includes rejecting messages with both `Content-Length` and `Transfer-Encoding`, monitoring unusual chunk sizes and counts, and testing front-end and back-end parsing with crafted requests on your own systems.

Prevention and mitigation:

- Reject any message containing both framing headers.
- Normalize header names and values before parsing.
- Use a single well-tested HTTP implementation across the chain where possible.
- Enforce limits on chunk count and total body size.
- Ignore trailers for security decisions, or normalize them at the edge.
- Reject malformed chunk size lines strictly.
- Patch proxy and server software promptly.

> [!important]+ Chunked encoding is a framing rule, not encryption
>
> The body is still plain text in HTTP/1.1. It can be read by anyone on the path unless TLS protects the connection.

Limitations include modern protocols. HTTP/2 and HTTP/3 do not use chunked encoding. A gateway translating them to HTTP/1.1 may generate chunked bodies, so security review must still cover this syntax.

## Practical Examples

These examples use localhost and lab servers only.

### Example 1: Sending a chunked body with curl

```bash
curl -v -X POST http://127.0.0.1:8000/upload \
  -H "Transfer-Encoding: chunked" \
  --data-binary $'4\r\nWiki\r\n5\r\npedia\r\n0\r\n\r\n'
```

Purpose: this sends a raw chunked body. The `$'...'` shell syntax converts `\r` and `\n` into real carriage return and line feed characters.

Prerequisites: curl and a local server that accepts POST with chunked input.

Expected output is illustrative: the server reports receiving the body `Wikipedia` of nine bytes.

Security implications: the body is attacker-controllable framing data. Test that your server rejects conflicting headers and malformed chunks.

Common errors: a 400 status means the server rejected the chunk syntax. Check the size lines and line endings.

Verification: capture the request in a local proxy and inspect the chunk lines.

### Example 2: Building a chunked message in Python

```python
import socket

body = (
    "4\r\nWiki\r\n"
    "5\r\npedia\r\n"
    "0\r\n\r\n"
)
request = (
    "POST /upload HTTP/1.1\r\n"
    "Host: 127.0.0.1:8000\r\n"
    "Transfer-Encoding: chunked\r\n"
    "Connection: close\r\n"
    "\r\n"
    + body
)

with socket.create_connection(("127.0.0.1", 8000), timeout=5) as s:
    s.sendall(request.encode("ascii"))
    print(s.recv(4096).decode("utf-8", errors="replace")[:200])
```

Purpose: this constructs a chunked request byte by byte. It makes the framing explicit for study.

Prerequisites: Python 3.11 and a local server on port 8000.

Expected output is illustrative: a status line and headers from the server.

Security implications: raw construction bypasses library validation. Use it only in a lab.

Common errors: missing line endings after chunk data cause the parser to wait indefinitely.

Verification: change a chunk size to a wrong value and confirm the server rejects or waits, depending on configuration.

### Example 3: Checking conflict handling

```bash
curl -s -o /dev/null -w '%{http_code}\n' \
  -X POST http://127.0.0.1:8000/upload \
  -H "Transfer-Encoding: chunked" \
  -H "Content-Length: 5" \
  --data-binary '0\r\n\r\n'
```

Purpose: this sends both framing headers. A hardened edge should reject the request with 400.

Prerequisites: curl and a local edge or server.

Expected output is illustrative: `400` for a hardened service. A 200 response indicates a risky configuration.

Security implications: accepting both headers is a common precondition for smuggling. Fix the configuration.

Verification: test the same request against the origin directly and through the proxy, then compare results.

## Advanced Topics

Response trailers can carry a message authentication code computed after the body is produced. This is useful for streaming signatures. However, because many intermediaries strip trailers, applications should not rely on them for security-critical decisions unless the entire path is controlled.

Translation from HTTP/2 to HTTP/1.1 often produces chunked bodies because the origin cannot know the final size. A gateway must preserve header semantics and avoid adding a conflicting `Content-Length`. Bugs here reintroduce smuggling in otherwise modern systems. See [[HTTP-Multiplexing]].

Integer overflow in chunk size parsing was a source of historical bugs. A very large hexadecimal value may wrap when converted to a machine integer, causing a parser to read too little or too much. Strict bounds prevent this.

Research on parser differentials shows that even correct implementations can disagree when specifications allow optional tolerance. The safest policy at an edge is to reject uncommon but legal syntax rather than trying to normalize everything.

## Common Misconceptions

- Misconception: chunked encoding compresses data. Correction: it only frames data. Compression uses `Content-Encoding`.
- Misconception: chunked encoding is used in HTTP/2. Correction: HTTP/2 uses binary frames and does not use chunked encoding.
- Misconception: a zero chunk means an error. Correction: it marks the end of the body.
- Misconception: trailers are always delivered. Correction: many proxies strip them.

## Worked Scenario: Testing Chunk Parsing Discipline

A tester validates chunked parsing on a lab chain consisting of a proxy and an origin. The first test uses a well-formed body with two chunks and a zero chunk. Both components report a body of the same length. This establishes a baseline.

The second test adds a chunk extension written as `4;label=test`. A strict parser reads the size before the semicolon and accepts the extension. Both components agree. The tester then writes the extension with an unusual separator. The proxy accepts it while the origin rejects it. Because the responses differ, the tester reports a parser difference even though neither behavior is obviously wrong. The team configures both to reject unusual separators.

The third test uses a very large hexadecimal size with many leading zeros. The proxy accepts it and the origin rejects it as malformed. The team adds a rule that limits the number of digits in a chunk size. This also reduces the risk of integer overflow in less careful implementations.

The fourth test uses a body with millions of one-byte chunks. The server spends significant CPU processing each chunk boundary. The tester measures the time and recommends a limit on chunk count. The team sets a cap and confirms that a normal streaming response stays well below it.

The fifth test adds a trailer field after the zero chunk. The proxy drops the trailer while the origin logs it. The team checks whether any security decision depends on that trailer. It does not, so the difference is acceptable, but they document it. If a decision had depended on it, the design would need to change.

The sixth test combines framing headers. A message with both `Content-Length` and `Transfer-Encoding: chunked` is sent to the proxy and to the origin. Both return 400 after configuration. The tester repeats with obfuscated header names and confirms rejection there too.

The tester records each crafted message as a byte string with line endings shown explicitly. This record prevents ambiguity about what was sent. The scenario shows that strict parsing is a property of the entire chain. Tolerance in one component can create a difference that an attacker turns into a boundary violation.

## Chunked Encoding Beyond HTTP/1.1

Although HTTP/2 and HTTP/3 do not use chunked framing on the wire, the concept still appears in deployments. Gateways that accept modern protocols and forward to legacy origins often generate chunked bodies because the final size is not known when forwarding begins. A gateway that does this carelessly can create the same ambiguity that attackers exploit in pure HTTP/1.1 chains.

One risk is adding a Content-Length header after deciding to chunk a body. The origin then sees two framing rules. Another risk is copying a Transfer-Encoding value from a client request into the upstream message while also adding chunked encoding. A third is mishandling trailers: a gateway may drop them, or may leave a Trailer header that announces fields no longer present. Any of these differences can matter when an application uses trailers for a decision.

The safe design is strict. The gateway should remove all client framing headers before generating its own. It should choose one framing rule for the upstream hop and apply it consistently. It should validate chunk sizes if it parses them and reject malformed input rather than repairing it. It should document whether trailers are forwarded and ensure that no security decision depends on them.

For students, chunked encoding is a useful lesson about protocol design. A feature introduced for a practical reason, streaming a body of unknown size, becomes an attack surface when several implementations interpret it differently. The same pattern appears elsewhere in security: flexibility helps interoperability but creates ambiguity, and attackers live in the gap between two reasonable interpretations. The defense is to remove the gap by agreeing on strict rules and rejecting anything outside them.

## A Closer Look at Trailers and Error Handling

Trailers arrive after the body, which means a parser has already committed to reading the message. If a trailer changes a security-relevant decision made earlier, the application is inconsistent. For example, a proxy might authorize a request using headers, then pass a trailer to the origin that changes how the origin interprets the body. A safe design ignores trailers for decisions or validates them as strictly as initial headers.

Error handling during chunk parsing is another source of differences. A strict parser rejects a chunk size line containing a leading plus sign. A tolerant parser accepts it and computes the same size. Both seem harmless, but a chain containing one of each can disagree about where the body ends when combined with a conflicting Content-Length header. The safe edge policy is to reject all malformed or unusual syntax instead of repairing it.

Large chunk counts deserve a limit. Each chunk boundary requires parsing work. A body made of millions of one-byte chunks costs far more to process than the same data in one chunk. Set a cap on the number of chunks and on the total body size. Return a generic error when limits are exceeded, and log the condition so repeated attempts can be detected.

These details show that chunked encoding is simple to describe and difficult to implement consistently. When a deployment chains several implementations, the safest approach is to remove ambiguity at the first trusted component and forward a clean, well-formed message.

## Summary

Chunked transfer encoding frames an HTTP/1.1 body as sized chunks ending with a zero chunk. It supports streaming when the total size is unknown. Its syntax, including chunk extensions and trailers, must be parsed strictly. Conflicts with `Content-Length` and parser differences enable request smuggling. Reject conflicting headers, normalize syntax, limit chunk counts, and test every proxy and origin pair. The next note covers HTTP compression, which changes body bytes rather than framing.

## References

- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112#section-7.1) — R. Fielding et al., RFC 9112 section 7.1 — RFC Editor. Accessed 2026-11-26.
- [HTTP Semantics — Transfer-Encoding](https://www.rfc-editor.org/rfc/rfc9110#section-8.4) — RFC 9110 section 8.4 — RFC Editor. Accessed 2026-11-26.
- [HTTP Request Smuggling](https://portswigger.net/web-security/request-smuggling) — PortSwigger. Accessed 2026-11-26.
- [OWASP: HTTP Request Smuggling](https://owasp.org/www-community/attacks/HTTP_Request_Smuggling) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Python socket documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation. Accessed 2026-11-26.
- [MDN Web Docs: Transfer-Encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Transfer-Encoding) — Mozilla. Accessed 2026-11-26.
