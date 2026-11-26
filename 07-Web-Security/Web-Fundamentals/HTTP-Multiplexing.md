---
title: HTTP Multiplexing
aliases:
  - HTTP/2 Multiplexing
  - Stream Multiplexing
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Multiplexing

> [!info]+ Key idea
>
> Multiplexing carries several request and response exchanges at the same time over one connection by splitting them into interleaved frames. HTTP/2 does this with streams on a TCP connection, and HTTP/3 does it with streams on QUIC. It removes HTTP-level head-of-line blocking but introduces stream-level resource attacks and shared compression state.

## What Multiplexing Is

Multiplexing is the technique of combining multiple logical conversations over one physical connection. In HTTP/1.1, one connection carries one request at a time in practice. In HTTP/2 and HTTP/3, a connection carries many streams. A stream is a sequence of frames representing one request and response. Frames from different streams can be interleaved, so a slow response no longer blocks a fast one at the HTTP layer. See [[HTTP-2]] and [[HTTP-3]].

> [!note]+ Interleaving
>
> Interleaving means that frames from stream A and stream B are mixed on the wire. The receiving endpoint uses the stream identifier in each frame to put the pieces back together. This is unlike HTTP/1.1, where bytes belong to exactly one message at a time.

## The Problem It Solves

HTTP/1.1 used persistent connections, but a connection could still handle only one exchange at a time. Browsers opened several parallel connections to work around this. Each connection required a separate handshake and consumed server resources. If one response was slow, later requests on that connection waited. This is head-of-line blocking at the HTTP layer.

HTTP/2 removed that limit by allowing concurrent streams on one connection. However, because it still runs over Transmission Control Protocol (TCP), a lost packet stalls all streams until retransmission, since TCP delivers bytes in order. HTTP/3 moves to QUIC, where streams are independent at the transport layer, so a lost packet affects only the stream that used it.

```mermaid
flowchart TD
    A["HTTP/1.1 one request at a time"] --> B["Slow response blocks later requests"]
    C["HTTP/2 many streams on one TCP connection"] --> D["HTTP-level blocking removed"]
    D --> E["TCP loss still blocks all streams"]
    F["HTTP/3 many streams on QUIC"] --> G["Independent stream delivery"]
```

## How Streams Work

Each stream has an identifier. Clients use odd numbers and servers use even numbers. A request begins with a HEADERS frame that carries method, path, scheme, authority, and other fields. DATA frames carry the body. A stream ends when the END_STREAM flag appears or a RST_STREAM frame cancels it.

### Flow Control

Flow control prevents a sender from overwhelming a receiver. Both endpoints advertise a window, measured in bytes, for DATA frames. WINDOW_UPDATE frames grant more credit. Flow control operates per stream and for the whole connection. This lets a receiver give more capacity to important streams.

### Priorities

A client can signal which streams matter most using priority information. A browser may prioritize HTML and CSS over images. Servers use priority to schedule frames. Poor priority handling can waste bandwidth and delay important content. HTTP/2 priority has been revised over time, and many implementations now use simpler scheduling.

### Compression State

Header compression with HPACK in HTTP/2 or QPACK in HTTP/3 reduces repeated headers. HPACK uses a dynamic table that both endpoints maintain, so all streams on a connection share compression context. QPACK is designed for out-of-order delivery but still shares state across streams. This shared state creates security considerations, because errors or attacks can affect many streams at once. See [[HTTP-Headers]].

## Security Analysis

Multiplexing changes the economics of denial of service and introduces new state-sharing risks.

Threats and root causes:

- Stream exhaustion. An attacker opens many streams on one connection, forcing the server to allocate per-stream state. Limits on concurrent streams are essential.
- Rapid reset. An attacker opens streams and immediately cancels them with RST_STREAM. The server spends resources on creation and teardown while the attacker sends little data. This pattern was used in a major denial-of-service campaign in 2023, tracked as CVE-2023-44487.
- Compression state attacks. Malformed or crafted header blocks can expand to large decoded sizes or corrupt shared compression state, affecting other streams. See [[HTTP-2]].
- Priority abuse. An attacker can set extreme priorities to starve legitimate streams or manipulate scheduling.
- Flow control manipulation. Advertising unusual window values can cause memory pressure or stalled streams.
- Translation ambiguity. A gateway that converts multiplexed streams into separate HTTP/1.1 messages may mishandle headers, creating request smuggling at the origin. See [[HTTP-Request-Smuggling-Concepts]].
- Cross-stream information leakage. Bugs in frame reassembly can cause data from one stream to appear in another. This is a serious confidentiality bug in any implementation.
- Server push abuse. A server can push resources the client does not want, wasting bandwidth. Most browsers have disabled push.

Prerequisites for stream attacks include the ability to open many streams on one connection. Translation attacks need a mixed-version chain.

Impact includes outages, memory exhaustion, and data leakage between streams.

Detection includes monitoring stream creation and reset rates, decoded header sizes, active stream counts per connection, and unusual priority patterns.

Prevention and mitigation:

- Set strict limits on concurrent streams, header sizes, and stream lifetime.
- Track reset ratios and rate-limit connections with abnormal cancellation rates.
- Patch implementations when denial-of-service advisories appear.
- Validate compression state and cap decoded header lists.
- Normalize headers carefully at version translation boundaries.
- Ignore or clamp unreasonable priority and window values.
- Keep server push disabled unless a measured need exists.

> [!warning]+ One connection can now generate thousands of requests
>
> Defenses based only on connection counts are insufficient. Measure work per stream and per connection.

Limitations include middlebox interference. Some networks block or degrade HTTP/2, causing fallback to HTTP/1.1. Both paths need testing.

## Practical Examples

These examples use public read-only queries and a local lab.

### Example 1: Observing HTTP/2 frames with nghttp

```bash
nghttp -vn https://www.example.com/
```

Purpose: `nghttp` is an HTTP/2 client that can print frame-level detail. The `-v` flag enables verbose output and `-n` discards the body. You will see HEADERS, DATA, SETTINGS, and WINDOW_UPDATE frames with stream identifiers.

Prerequisites: nghttp2 tools installed in a lab.

Expected output is illustrative: lines naming SETTINGS, HEADERS for stream 1, and DATA frames for several streams.

Security implications: seeing frames helps you verify stream limits and understand where translation may occur.

Common errors: a connection error means the server does not support HTTP/2 or the network blocks it.

Verification: compare frame counts with the number of resources on the page.

### Example 2: Making HTTP/2 requests with Python

```python
import httpx

with httpx.Client(http2=True, timeout=10) as client:
    for path in ("/", "/style.css", "/app.js"):
        r = client.get(f"https://www.example.com{path}")
        print(path, r.status_code, r.http_version)
```

Purpose: `httpx` with the `h2` extra negotiates HTTP/2. Three requests to the same host typically reuse one connection with separate streams.

Prerequisites: Python 3.11 and `python -m pip install "httpx[http2]"`.

Expected output is illustrative: each path returns `HTTP/2`.

Security implications: verify that security headers are present on every response, not just the main document.

Common errors: without the `h2` extra, the reported version is HTTP/1.1.

Verification: use browser developer tools to compare with a real page load.

### Example 3: Inspecting stream behavior locally with curl

```bash
curl -v --http2-prior-knowledge http://127.0.0.1:8000/ http://127.0.0.1:8000/other -o /dev/null
```

Purpose: `--http2-prior-knowledge` uses HTTP/2 without an upgrade, useful for a local server configured for h2c. Multiple URLs may reuse the connection with different streams.

Prerequisites: a local server configured for plain HTTP/2 and curl with HTTP/2 support.

Expected output is illustrative: verbose lines showing multiple streams on one connection.

Security implications: never expose plain h2c outside a controlled network. Use TLS for public traffic.

Verification: confirm that each URL returns its own response despite sharing the connection.

## Advanced Topics

Stream dependency and weighting were designed to let clients express a tree of priorities. In practice, this proved complex and was often implemented inconsistently. Simpler scheduling based on resource type is more common now. Security review should focus on whether an attacker can starve other users rather than on priority correctness alone.

Flow control interacts with fairness. A slow reader can hold credits and block a sender, while a fast sender can fill buffers. Implementations apply back pressure and per-stream limits. In HTTP/3, QUIC adds its own flow control on top of HTTP-level flow control.

Multiplexing complicates logging. A single connection carries many interleaved requests, so logs must record stream identifiers to reconstruct order. Without that, incident responders cannot reliably pair requests with responses.

Trade-offs include complexity and debugging difficulty. Binary frames are not human-readable, so tools are required. Teams should include protocol-aware testing in their security pipeline.

## Common Misconceptions

- Misconception: HTTP/2 removes all head-of-line blocking. Correction: it removes HTTP-level blocking, but TCP loss still blocks all streams on the connection.
- Misconception: streams are separate connections. Correction: they share one connection and some state.
- Misconception: multiplexing eliminates the need for connection limits. Correction: it increases the work one connection can generate.
- Misconception: HTTP/3 uses HTTP/2 frames unchanged. Correction: semantics are similar, but framing and transport differ.

## Worked Scenario: Measuring Stream Fairness and Isolation

An engineer tests a lab HTTP/2 service with a controlled client that opens many streams. The first measurement is fairness. The client opens one stream for a large download and several for small API calls. The engineer records completion times. If the large download delays all small calls, the server scheduler is not interleaving frames effectively. The team adjusts scheduling so small responses are not stuck behind a long transfer.

The second measurement is stream limits. The client opens streams up to the advertised maximum and then opens one more. The server should reject the extra stream with a stream error rather than allocating unbounded state. The engineer confirms the limit is enforced and that the connection remains usable for existing streams.

The third measurement is reset behavior. The client opens many streams and cancels each immediately. The server tracks the ratio of resets to completed streams. When the ratio passes a threshold, the connection is closed with GOAWAY. The engineer verifies that legitimate clients, which occasionally cancel a stream, are not affected by the threshold.

The fourth measurement is compression state. The client sends header blocks that reference the dynamic table in unusual ways. The server decodes them within a fixed size limit and rejects blocks that exceed it. The engineer confirms that one malformed block does not corrupt state for other streams on the same connection. This matters because HPACK context is shared across streams.

The fifth measurement is translation. The gateway accepts HTTP/2 from the client and forwards HTTP/1.1 to an origin. The engineer sends a request with repeated headers and checks what the origin receives. The gateway joins values in a canonical way and does not create a conflicting framing header. A prior version had appended values incorrectly, which produced different behavior at the origin.

The sixth measurement is loss behavior. On a separate HTTP/3 lab service, the engineer introduces packet loss on one stream and confirms that other streams continue. On the HTTP/2 service, the same loss delays all streams on the connection because TCP delivers bytes in order. This comparison explains the practical benefit of QUIC without requiring a benchmark.

The engineer writes the results into a table with stream counts, thresholds, and observed behavior. These values become the baseline for configuration changes. The scenario shows that multiplexing is not just a performance feature. It changes how resources are allocated and how failures propagate, which makes limits and isolation part of security engineering.

## Observability and Debugging

Multiplexing hides structure from simple tools. In HTTP/1.1, a request and response are adjacent lines in a log. In HTTP/2, frames from many streams interleave, and a log that records only connection-level events cannot reconstruct individual exchanges. Teams need frame-aware tools such as nghttp or browser developer tools, and server logs must include the stream identifier.

This matters during security incidents. If an attacker opens many streams on one connection, a connection-level log shows one client and a large number of requests with no grouping. With stream identifiers and correlation values, an responder can identify which requests belonged to the suspicious client and which responses they received. Without them, the evidence is ambiguous.

Flow control adds another observable dimension. A client that never sends WINDOW_UPDATE frames can stall a stream while keeping the connection alive. A server that advertises a tiny window can throttle a client. Both behaviors are legitimate in some situations, so monitoring should look for patterns across many streams rather than isolated events.

Compression state is shared across a connection. A bug that corrupts HPACK state can affect later streams, so a decoder error should be treated as a connection-level event. Many implementations close the connection after such an error. That is safer than trying to continue with uncertain state.

When translating to HTTP/1.1, observability must cover both sides of the gateway. A request may have one identifier on the HTTP/2 side and become an ordinary request on the origin side. Correlating them requires the gateway to generate a shared identifier and include it in headers. Without that, an incident responder cannot follow a request across the protocol boundary. Teams should add this to the deployment checklist and verify it with a simple test request before launch.

## Server Push and Priority in Practice

Server push let an HTTP/2 server send resources before the client asked for them. The idea was to reduce round trips: while serving HTML, the server could push the stylesheet and script it knew the page needed. A PUSH_PROMISE frame announced the push so the client could refuse it. In practice, servers often pushed resources the client already had in cache, wasting bandwidth. Browsers removed support, and most operators disable the feature. It remains useful to understand because some older systems still implement it and because it illustrates a broader lesson: protocol features that seem efficient can become wasteful when real client behavior differs from assumptions.

Priority signals let a client describe which streams matter most. A browser may mark the HTML document and critical CSS as high priority and images as low priority. A server that honors these hints improves perceived speed. A server that ignores them still works correctly. Security relevance is limited but real: an attacker who can open many high-priority streams may starve legitimate ones unless the server caps per-connection resources.

Both features show that multiplexing introduces scheduling decisions. Any scheduler can be abused to create unfairness. The defense is not to remove scheduling but to bound it. Set limits on concurrent streams, cap the work any one connection can create, and monitor for skewed distributions. These controls protect availability without changing the protocol.

## Summary

Multiplexing allows many request and response streams to share one connection. HTTP/2 interleaves frames over TCP, removing HTTP-level head-of-line blocking but not transport-level blocking. HTTP/3 uses QUIC streams that are independent at the transport layer. The main security risks are stream exhaustion, rapid reset, compression state attacks, and translation ambiguity. Limit streams, patch implementations, normalize headers at boundaries, and log stream identifiers. The next note examines chunked transfer encoding, one of the framing mechanisms that makes stream boundaries explicit.

## References

- [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — M. Thomson and C. Benfield, Editors, RFC 9113 — RFC Editor. Accessed 2026-11-26.
- [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) — M. Bishop, Editor, RFC 9114 — RFC Editor. Accessed 2026-11-26.
- [QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000) — J. Iyengar and M. Thomson, Editors, RFC 9000 — RFC Editor. Accessed 2026-11-26.
- [CVE-2023-44487: HTTP/2 Rapid Reset](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) — National Vulnerability Database, NIST. Accessed 2026-11-26.
- [nghttp2 documentation](https://nghttp2.org/documentation/) — nghttp2 project. Accessed 2026-11-26.
- [HTTP/2 FAQ](https://http2.github.io/faq/) — HTTP/2 community FAQ. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
