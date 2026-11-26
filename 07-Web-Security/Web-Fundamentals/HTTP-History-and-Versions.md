---
title: HTTP History and Versions
aliases:
  - HTTP Versions
  - History of HTTP
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP History and Versions

> [!info]+ Key idea
>
> The Hypertext Transfer Protocol evolved from a one-line request in 1991 to a binary, multiplexed, encrypted-by-default family of specifications. Each version changed how messages are framed, which changes the attacks that are possible. Request smuggling, header compression attacks, and rapid reset floods are all consequences of version-specific design choices.

## What HTTP Is

The Hypertext Transfer Protocol (HTTP) is an application-layer request and response protocol. A client sends a request message describing what it wants. A server sends a response message with a status, headers, and often a body. HTTP is stateless, which means each message is independent and the protocol does not remember earlier exchanges. Applications add state with cookies, sessions, and tokens. See [[Client-Server-and-Request-Response]].

HTTP is defined by a family of specifications from the Internet Engineering Task Force (IETF). The current core documents are RFC 9110 for semantics, RFC 9111 for caching, RFC 9112 for HTTP/1.1 message syntax, RFC 9113 for HTTP/2, and RFC 9114 for HTTP/3. These documents were published in 2022 and replaced earlier ones.

> [!note]+ Semantics versus syntax
>
> Semantics are the meaning of methods, status codes, and headers: what a GET does and what a 404 means. Syntax is the exact byte format of a message on the wire. RFC 9110 covers semantics; RFC 9112 covers HTTP/1.1 syntax. Keeping them separate lets the meaning stay stable while the wire format changes.

## Timeline and Evolution

```mermaid
timeline
    title HTTP Version Timeline
    1991 : HTTP/0.9 simple GET
    1996 : HTTP/1.0 RFC 1945
    1997 : HTTP/1.1 RFC 2068 then RFC 2616
    2015 : HTTP/2 RFC 7540
    2022 : RFC 9110 to 9114 rewrite the core
    2022 : HTTP/3 RFC 9114 over QUIC
```

### HTTP/0.9

The first version, used in 1991, had only the `GET` method. A request was a single line such as `GET /page.html`. There were no headers, no status codes, and no version field. The response was raw HTML. When the connection closed, the response ended. This simplicity was enough for early documents but could not support modern applications.

### HTTP/1.0

HTTP/1.0 was documented in RFC 1945 in 1996. It added headers, status codes, the version field, content types, and methods such as POST and HEAD. A request looked like a readable text message. Each request normally opened a new Transmission Control Protocol (TCP) connection. This worked but was slow, because a new handshake was needed for every resource.

### HTTP/1.1

HTTP/1.1 appeared in RFC 2068 in 1997 and was revised as RFC 2616 in 1999. It introduced persistent connections by default, so one TCP connection could carry many requests. It added chunked transfer encoding, which lets a server stream a body without knowing its length in advance. It added the `Host` header, which made virtual hosting possible: one server could host many websites. It also added cache controls, range requests, and the `Expect: 100-continue` mechanism.

In 2014, the large RFC 2616 was split into six documents, RFC 7230 through RFC 7235. In 2022, RFC 9110 through RFC 9115 updated and replaced them. The semantics remained largely stable while the text was clarified. See [[HTTP-1.0-and-1.1]].

### HTTP/2

HTTP/2 was standardized as RFC 7540 in 2015 and updated by RFC 9113 in 2022. It kept the same methods, status codes, and headers as HTTP/1.1 but changed the wire format from text to binary. It introduced streams, multiplexing, header compression with HPACK, and server push. Multiplexing lets many requests share one connection without blocking each other. Server push lets a server send resources before the client asks. See [[HTTP-2]] and [[HTTP-Multiplexing]].

### HTTP/3

HTTP/3 was standardized as RFC 9114 in 2022. It keeps HTTP/2 semantics but runs over QUIC instead of TCP. QUIC is a transport protocol built on the User Datagram Protocol (UDP) that includes encryption and connection migration. Header compression uses QPACK, which is designed to work with out-of-order delivery. See [[HTTP-3]].

## Comparison of Versions

| Version | Wire format | Multiplexing | Header compression | Transport | Key security concern |
|---|---|---|---|---|---|
| HTTP/0.9 | Text, one line | No | None | TCP | No security model |
| HTTP/1.0 | Text | No | None | TCP, new connection each time | Connection exhaustion |
| HTTP/1.1 | Text | No, but persistent | None by default | TCP | Request smuggling and desync |
| HTTP/2 | Binary frames | Yes | HPACK | TCP | Compression bombs and rapid reset |
| HTTP/3 | Binary frames | Yes | QPACK | QUIC over UDP | 0-RTT replay and UDP filtering |

## Version Negotiation

A client and server must agree on a version. For encrypted web traffic, negotiation usually happens during the Transport Layer Security (TLS) handshake through the Application-Layer Protocol Negotiation (ALPN) extension. The client lists supported protocols such as `h2` and `http/1.1`. The server picks one. For plain HTTP, a client can send an upgrade request with `Upgrade: h2c`, and the server can accept with a 101 status.

> [!important]+ ALPN happens before HTTP
>
> The version is chosen inside the TLS handshake, before the first HTTP request. This prevents a man-in-the-middle from silently downgrading the HTTP version unnoticed once TLS is validated.

## Security Analysis

Version changes create distinct attack surfaces.

HTTP/1.1 threats:

- Request smuggling. Ambiguity between `Content-Length` and chunked framing lets an attacker make two parsers disagree. This can bypass access controls and poison caches. See [[HTTP-Request-Smuggling-Concepts]].
- Response splitting. Injecting carriage return and line feed characters into headers creates extra headers or responses.
- Slowloris and slow read denial of service. Attackers hold connections open by sending data slowly.

HTTP/2 threats:

- HPACK compression bombs. A small encoded header block can expand to a very large decoded size, exhausting memory. Implementations must cap decoded sizes.
- Rapid reset. An attacker opens many streams and immediately cancels them, causing the server to do work without useful output. This was used in a major denial-of-service wave in 2023.
- Stream reuse confusion. Proxies that translate between HTTP/2 and HTTP/1.1 can introduce framing ambiguity if headers are rewritten inconsistently.

HTTP/3 threats:

- 0-RTT replay. Early data can be resent by an attacker, so only safe operations should accept it.
- UDP filtering and amplification. Some networks block UDP, and misconfigured QUIC can be used in amplification attacks.
- New implementation bugs. A newer protocol has fewer years of review, so implementations need careful testing.

Prerequisites vary. Smuggling needs a chain with two parsers. HPACK bombs need a crafted header block. Rapid reset needs many streams. 0-RTT replay needs a captured early data packet.

Impact includes cache poisoning, credential theft, and large-scale outages.

Detection includes monitoring for conflicting framing headers, unusual header compression ratios, high stream cancellation rates, and 0-RTT requests to unsafe methods.

Prevention includes strict parser agreement, decoded size limits, stream rate limits, careful 0-RTT policy, and patched implementations.

> [!warning]+ Newer does not automatically mean safer
>
> HTTP/2 removes classic smuggling on a single connection but adds new attack classes. Security depends on implementation quality and configuration, not the version number alone.

Limitations include compatibility. Many intermediaries still speak only HTTP/1.1 to origins, so translation happens. That translation layer is where many bugs appear.

## Practical Examples

These examples use public read-only queries and a local server.

### Example 1: Selecting a version with curl

```bash
curl -I --http1.1 https://www.example.com/
curl -I --http2 https://www.example.com/
curl -I --http3 https://www.example.com/
```

Purpose: each flag asks curl to negotiate a specific HTTP version. The `--http3` flag requires curl built with QUIC support. Responses should be equivalent in content but the negotiated protocol differs.

Prerequisites: curl 8.x with HTTP/3 support for the third command.

Expected output is illustrative: headers such as `HTTP/1.1 200 OK` or `HTTP/2 200`. If a version is unsupported, curl reports an error.

Security implications: testing all versions helps you find inconsistent behavior, such as security headers present in one version but missing in another.

Common errors: an unsupported protocol error means curl was built without that feature.

Verification: add `-v` and look for the ALPN line showing the negotiated protocol.

### Example 2: Checking the version requests uses

```python
import requests

r = requests.get("https://www.example.com/", timeout=10)
print("Status:", r.status_code)
print("HTTP version:", r.raw.version)
```

Purpose: `requests` uses HTTP/1.1 by default. `r.raw.version` reports the version as an integer, where 11 means HTTP/1.1.

Prerequisites: Python 3.11 and requests.

Expected output is illustrative: `Status: 200` and `HTTP version: 11`.

Security implications: to test HTTP/2 or HTTP/3 from Python, use a library designed for them, such as `httpx` with HTTP/2 support. Do not assume requests tests all versions.

Common errors: a `Timeout` or `SSLError` indicates network or certificate issues.

Verification: run the curl commands above and compare the negotiated version.

### Example 3: Forcing HTTP/1.0 against a local server

```bash
curl --http1.0 -v http://127.0.0.1:8000/ -o /dev/null
```

Purpose: this asks curl to use the old HTTP/1.0 syntax against a local server. It shows the simpler request format and that the connection closes after the response.

Prerequisites: a local server on port 8000.

Expected output is illustrative: a request line with `HTTP/1.0` and a response without persistent connection reuse.

Security implications: old versions lack modern header and caching behavior. Avoid them in production.

Verification: compare verbose output with `--http1.1` and note the connection behavior.

## Advanced Topics

Protocol ossification is the resistance of the Internet to protocol change. Middleboxes such as firewalls and proxies were built to recognize HTTP/1.1 bytes. When HTTP/2 appeared as binary, some middleboxes broke it, so designers made HTTP/2 use the same schemes and ports as HTTP/1.1. HTTP/3 faced similar issues and uses ALPN to signal itself. This constraint explains why new protocols keep familiar headers and status codes.

Translation between versions is a major source of bugs. A proxy may accept an HTTP/2 request with a header list and convert it into an HTTP/1.1 message. If it joins values incorrectly or keeps a conflicting `Content-Length`, the origin may parse differently. Security review must include every translation point.

The IETF documents are actively maintained. RFC 9110 through 9115 represent a clarification effort rather than a new protocol. When a note cites an older RFC such as RFC 2616 or RFC 7540, treat it as historical and prefer the current RFC for normative behavior.

## Common Misconceptions

- Misconception: HTTP/2 changes methods and status codes. Correction: it keeps HTTP semantics and changes framing.
- Misconception: HTTP/3 is just faster HTTP/2 over the same transport. Correction: it replaces TCP with QUIC over UDP.
- Misconception: HTTP/1.1 is obsolete. Correction: it remains widely used and is still defined by RFC 9112.
- Misconception: a newer version fixes all security issues. Correction: each version has its own attack classes.

## Worked Scenario: Testing a Service Across Versions

An engineer checks a lab service that supports HTTP/1.1 and HTTP/2. The first step is version discovery. A request with `curl -v --http2` shows an ALPN line confirming that `h2` was selected. A request with `--http1.1` shows `http/1.1`. A request with `--http3` fails because the service does not advertise h3. The engineer records these results because security headers can differ by version.

The second step is header comparison. The engineer saves the response headers from each version and compares them. A header present in HTTP/2 but missing in HTTP/1.1 indicates a configuration mistake, often because headers were added in code that only handles one path. The engineer adds the headers at the edge so both versions receive them.

The third step is framing behavior. The engineer sends a POST with conflicting framing headers over HTTP/1.1 and confirms a 400 response. Over HTTP/2, that text-level ambiguity does not exist, but the engineer tests the translation path by sending an HTTP/2 request through the gateway to an HTTP/1.1 origin. If the origin sees a conflicting header, the gateway is buggy.

The fourth step is denial-of-service posture. The engineer checks whether the server limits concurrent streams for HTTP/2 and resets per connection. A server that allows unlimited streams on one connection can be exhausted by a rapid reset pattern. Limits are set and verified with a controlled lab client.

The fifth step is fallback. The engineer forces a downgrade by blocking QUIC at the network and confirms that the client falls back to HTTP/2 over TCP. The fallback response is checked for the same security headers. A service that is hardened only on its preferred version leaves users exposed when networks interfere.

The engineer writes the results into a version matrix that lists each version, the negotiated protocol, the headers observed, and any differences. This matrix becomes part of release testing. When a library is upgraded, the matrix is rerun. It catches a class of regressions that functional tests often miss, because the application behaves the same while the protocol behavior changes.

## Reading Specifications Safely

Students often learn HTTP from blog posts written years ago. The protocol specifications have been reorganized, so an older article may cite a document that has been replaced. RFC 1945 described HTTP/1.0 and is historical. RFC 2616 described HTTP/1.1 but was split into six documents in 2014 and later superseded by RFC 9110 through RFC 9115 in 2022. RFC 7540 described HTTP/2 and was updated by RFC 9113. When a detail matters, prefer the current document and note the version.

This habit matters for security because behavior changes. A recommendation based on an older specification may describe tolerance that a newer specification forbids. For example, rules about messages containing both framing headers have been tightened as smuggling attacks became understood. A defender who follows current guidance rejects ambiguity; one who follows old guidance might try to normalize it.

Another useful habit is separating semantics from syntax. RFC 9110 tells you what a method or header means. RFC 9112 tells you how an HTTP/1.1 message is written on the wire. Confusing the two leads to mistakes such as assuming that HTTP/2 changes the meaning of GET. It does not. It changes how the request is encoded.

Finally, treat vendor documentation as authoritative for implementation details. A framework may add non-standard headers or behaviors that the specification does not describe. When a security control depends on such behavior, record the product and version. A later upgrade may change it. A short note saying which RFC and which product version support a claim will save significant confusion during a future review.

## Summary

HTTP progressed from HTTP/0.9 to HTTP/1.0, HTTP/1.1, HTTP/2, and HTTP/3. The current specifications are RFC 9110 through RFC 9114, with HTTP/1.1 syntax in RFC 9112 and HTTP/3 in RFC 9114. Versions negotiate through ALPN during TLS. Each version changes framing, which changes attacks: smuggling in HTTP/1.1, compression and stream attacks in HTTP/2, and replay in HTTP/3. Test all versions your service supports and watch translation points. The next note examines HTTP/1.0 and HTTP/1.1 in detail.

## References

- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — M. Thomson and C. Benfield, Editors, RFC 9113 — RFC Editor. Accessed 2026-11-26.
- [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) — M. Bishop, Editor, RFC 9114 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol HTTP/1.0](https://www.rfc-editor.org/rfc/rfc1945) — T. Berners-Lee et al., RFC 1945 — RFC Editor. Accessed 2026-11-26.
- [HPACK: Header Compression for HTTP/2](https://www.rfc-editor.org/rfc/rfc7541) — R. Peon and H. Ruellan, RFC 7541 — RFC Editor. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
