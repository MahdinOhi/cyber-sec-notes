---
title: HTTP 2
aliases:
  - HTTP/2
  - H2
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP 2

> [!info]+ Key idea
>
> HTTP/2 keeps HTTP semantics but replaces text messages with binary frames carried on one connection. Many streams interleave their frames, which removes head-of-line blocking at the HTTP layer. Header compression with HPACK saves bandwidth but introduces decompression and state risks, and stream control features have been abused in large denial-of-service attacks.

## What HTTP/2 Is

HTTP/2 is a binary framing protocol defined in RFC 9113, published in 2022, which updated the original RFC 7540 from 2015. It does not change the meaning of methods, status codes, or headers. A GET still means retrieve a resource, and a 404 still means not found. What changes is how messages are encoded and transported. See [[HTTP-History-and-Versions]].

In HTTP/1.1, each message is readable text and one connection carries one request at a time in practice. In HTTP/2, a connection carries many independent streams. A stream is a bidirectional sequence of frames that represents one request and response. Frames from different streams can interleave, so a slow response does not block a fast one. This is called multiplexing. See [[HTTP-Multiplexing]].

> [!note]+ Binary does not mean encrypted
>
> HTTP/2 frames are binary in format, not encrypted. Encryption comes from TLS. In practice, browsers use HTTP/2 only over TLS with the ALPN identifier `h2`. A plain-text variant called h2c exists for controlled environments.

## Core Concepts

### Frames

A frame is the basic unit of HTTP/2. Every frame has a fixed nine-byte header followed by a payload. The header contains a length, a type, flags, and a stream identifier.

| Frame type | Purpose |
|---|---|
| HEADERS | Starts a stream and carries header fields |
| DATA | Carries the message body |
| SETTINGS | Exchanges connection parameters |
| WINDOW_UPDATE | Grants flow control credit |
| PRIORITY | Suggests stream ordering |
| RST_STREAM | Cancels a stream |
| PUSH_PROMISE | Announces a server push |
| PING | Measures connection liveness |
| GOAWAY | Signals that the connection is closing |
| CONTINUATION | Carries more header block fragments |

Every connection begins with a client connection preface, a fixed byte sequence, followed by a SETTINGS frame. This handshake confirms that both sides speak HTTP/2.

### Streams and Multiplexing

A stream has an identifier. Odd identifiers are used by clients and even identifiers by servers. A request starts with a HEADERS frame. The body follows in DATA frames. The stream ends when an END_STREAM flag is set or when a RST_STREAM frame is sent.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SETTINGS frame
    S->>C: SETTINGS frame with acknowledgment
    C->>S: HEADERS frame stream 1
    C->>S: HEADERS frame stream 3
    S->>C: DATA frame stream 3
    S->>C: DATA frame stream 1
    S->>C: HEADERS frame stream 1 with END_STREAM
```

The diagram shows two requests sent without waiting. The server answers stream 3 before stream 1. In HTTP/1.1, the second response would have waited behind the first.

### HPACK Header Compression

HTTP headers repeat many values, such as the scheme, method, and user agent. HPACK compresses them using two structures: a static table of common values and a dynamic table that both endpoints maintain. An indexed value can be represented in a single byte. HPACK is specified in RFC 7541. See [[HTTP-Headers]].

The dynamic table is stateful, which means an encoder and decoder must stay in sync over the connection. This state creates security considerations that do not exist in HTTP/1.1.

### Flow Control

HTTP/2 uses credit-based flow control. A receiver advertises a window size. A sender may transmit only as many DATA bytes as the window allows. WINDOW_UPDATE frames grant more credit. Flow control is hop-by-hop, so a proxy has its own window with each side.

### Server Push

Server push lets a server send a resource before the client requests it. For example, a server could push a stylesheet when it serves an HTML page. A PUSH_PROMISE frame announces the push. The client can decline with RST_STREAM. Server push has been deprecated or disabled in many browsers because it often wasted bandwidth when the resource was already cached.

## Security Analysis

HTTP/2 removes classic request smuggling on a single connection, but it introduces new attack classes.

Threats and root causes:

- HPACK decompression bomb. A small compressed header block can expand to a very large decoded header list. If an implementation lacks a decoded size limit, memory exhaustion follows.
- CONTINUATION flood. A stream can send many CONTINUATION frames without completing the header block. A server that buffers them without limits can exhaust memory. This was widely discussed in 2024.
- Rapid reset. An attacker opens many streams and immediately sends RST_STREAM to cancel them. The server spends resources creating and tearing down streams while the attacker pays little. This pattern was used in a major denial-of-service campaign in 2023 and is tracked as CVE-2023-44487.
- SETTINGS abuse. A malicious peer can advertise unusual parameters, such as a very large concurrent stream limit or tiny initial window, to cause resource problems.
- Header compression oracle. Because HPACK uses shared compression state, an attacker who can influence one header and observe the size of another request may infer secret values. This resembles the CRIME attack against TLS compression. Modern designs avoid compressing sensitive values together.
- Translation ambiguity. When an HTTP/2 front end converts requests to HTTP/1.1 for an origin, it may create conflicting framing headers. This reintroduces smuggling risk at the origin. See [[HTTP-Request-Smuggling-Concepts]].
- Push abuse. A malicious server or intermediary can push unwanted resources, wasting client bandwidth.

Prerequisites for rapid reset include the ability to open many streams. For HPACK attacks, the attacker needs a crafted header block. Translation ambiguity needs a mixed-version chain.

Impact ranges from memory exhaustion and outages to information leakage and bypassed controls at a legacy origin.

Detection includes monitoring decoded header sizes, stream creation and reset rates, CONTINUATION frame counts, and unusual SETTINGS values.

Prevention and mitigation:

- Enforce strict limits on decoded header size, header count, and CONTINUATION frames.
- Rate-limit stream creation and track reset ratios per connection.
- Apply conservative SETTINGS values and ignore unreasonable peer parameters.
- Avoid compressing sensitive headers with attacker-controlled values in the same context.
- Keep implementations patched, especially after denial-of-service advisories.
- Ensure front end and origin agree on message boundaries, or avoid translation where possible.
- Disable server push unless a measured benefit justifies it.

> [!warning]+ Multiplexing changes denial-of-service economics
>
> One TCP connection can carry thousands of streams. A defender must limit work per connection, not only per connection count.

Limitations include middlebox behavior and implementation maturity. Some networks interfere with HTTP/2, so clients fall back to HTTP/1.1. That fallback path must also be tested.

## Practical Examples

These examples use public read-only queries and a local server.

### Example 1: Negotiating HTTP/2 with curl

```bash
curl -I --http2 -v https://www.example.com/ -o /dev/null
```

Purpose: `--http2` asks curl to negotiate HTTP/2 through ALPN. Verbose output shows the negotiated protocol and response headers.

Prerequisites: curl built with HTTP/2 support.

Expected output is illustrative: a line such as `ALPN, server accepted to use h2` and a status line like `HTTP/2 200`.

Security implications: verify that security headers are present across versions. A header missing in HTTP/2 but present in HTTP/1.1 is a configuration bug.

Common errors: if the server does not support HTTP/2, curl falls back to HTTP/1.1. Check the ALPN line to confirm what happened.

Verification: run the same command with `--http1.1` and compare headers.

### Example 2: Using HTTP/2 from Python with httpx

```python
import httpx

with httpx.Client(http2=True, timeout=10) as client:
    response = client.get("https://www.example.com/")
    print("Status:", response.status_code)
    print("HTTP version:", response.http_version)
```

Purpose: `httpx` supports HTTP/2 when installed with the optional `h2` extra. The `http2=True` argument enables negotiation. `response.http_version` reports the version used.

Prerequisites: Python 3.11 and `python -m pip install "httpx[http2]"`.

Expected output is illustrative: `Status: 200` and `HTTP version: HTTP/2`.

Security implications: the standard requests library uses HTTP/1.1. Testing only with requests can miss HTTP/2-specific issues.

Common errors: without the `h2` extra, httpx ignores the flag and uses HTTP/1.1. Check the reported version.

Verification: compare response headers with curl over both versions.

### Example 3: Inspecting the connection preface locally

```bash
printf 'PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n' | xxd
```

Purpose: this prints the hexadecimal bytes of the HTTP/2 client connection preface. The preface is a fixed magic string that identifies HTTP/2.

Prerequisites: `xxd` or a similar hex dump tool. No network access is needed.

Expected output is illustrative: hex bytes representing `PRI * HTTP/2.0` and `SM`.

Security implications: the preface is a protocol marker, not a secret. Intermediaries use it to detect HTTP/2 traffic.

Verification: compare the output with the documented preface in RFC 9113.

## Advanced Topics

QPACK is the header compression scheme used by HTTP/3. Unlike HPACK, it is designed for a transport that can deliver frames out of order. QPACK uses separate encoder and decoder streams and allows references to be acknowledged. This avoids head-of-line blocking caused by compression state. See [[HTTP-3]].

h2c is the plain-text form of HTTP/2. It can be used with an upgrade from HTTP/1.1 or with prior knowledge of the version. Because it lacks TLS, it is unsuitable for public traffic and is mainly used inside controlled networks.

Flow control interacts with security. A slow reader can exhaust a sender's buffers, while an aggressive sender can overwhelm a receiver. Well-behaved implementations respect window updates and apply back pressure.

Trade-offs include complexity. Binary frames are harder to inspect manually. Debugging requires tools such as nghttp or browser developer tools that decode frames. Security reviews must include frame-level behavior, not only headers and bodies.

## Common Misconceptions

- Misconception: HTTP/2 encrypts traffic. Correction: TLS does. HTTP/2 can run without TLS in h2c mode.
- Misconception: HTTP/2 eliminates all smuggling. Correction: it removes text framing ambiguity on one connection, but mixed-version chains reintroduce it.
- Misconception: server push always improves speed. Correction: it often sends resources the client already has.
- Misconception: one connection means one point of failure for all requests. Correction: that is true for the connection, which is why GOAWAY and connection migration matter.

## Worked Scenario: Investigating a Stream-Related Outage

A lab service running HTTP/2 becomes unresponsive during a load test. The team investigates using frame-level evidence rather than guessing. The first step is to capture connection statistics. The server reports a high number of streams opened and a very high reset rate. Requests that complete are small, while many streams are cancelled almost immediately.

The engineer recognizes the pattern as rapid reset. Each stream costs the server work to create state, schedule a handler, and then tear down. The client sends very few bytes per stream, so the attack is cheap. The team applies a limit on concurrent streams per connection and adds a rule that tracks the ratio of resets to completed streams over a short window. Connections that exceed the ratio are closed with a GOAWAY frame.

The second step is header safety. The engineer inspects decoded header sizes and finds that one test client sends header blocks that expand far beyond the configured limit. The server rejects them with a protocol error. This confirms that a decoded size limit is active and that a compression bomb would be blocked. The team also caps the number of CONTINUATION frames per header block after reading about a 2024 denial-of-service class affecting many implementations.

The third step is translation. The gateway accepts HTTP/2 from clients and forwards HTTP/1.1 to an origin. The engineer sends an HTTP/2 request with unusual but legal header casing and checks the origin logs. The gateway normalizes names before forwarding, so the origin sees a single canonical header. No conflicting framing header is created. This removes a path to classic smuggling.

The fourth step is version consistency. The engineer compares security headers from HTTP/2 and HTTP/1.1 responses and finds them identical. A prior incident had shown headers missing on one version because they were added in a handler rather than centrally. The fix moves header setting into edge configuration.

The fifth step is patching. The team checks the HTTP/2 library version against published advisories and updates it. They rerun the load test and confirm that reset ratios stay within limits and the service remains responsive. The incident record includes frame counts, configuration changes, and the patch version. This evidence is far more useful than a note saying the server was slow.

## Common Mistakes in HTTP/2 Deployments

- Assuming TLS alone protects everything. TLS hides HTTP/2 frames from the network but not from a terminating proxy. Configuration at that proxy determines what happens next.

- Leaving unlimited streams. One connection can create thousands of streams. Without limits, a single client can exhaust server memory and CPU.

- Ignoring reset rates. Rapid reset attacks exploit cheap stream creation and cancellation. Track the ratio of reset streams to completed streams, not only the connection count.

- Accepting large decoded headers. HPACK expands compressed fields. A decoded size limit is required in addition to a wire-size limit.

- Misconfiguring translation. A gateway that converts HTTP/2 to HTTP/1.1 must preserve host and scheme information and must not create conflicting framing headers. Test the origin logs, not only the gateway.

- Enabling server push by default. Push often sends resources the client already has. Most browsers have disabled it, and leaving it enabled wastes bandwidth.

- Testing with a client that uses only HTTP/1.1. The requests library does not support HTTP/2. Use curl, nghttp, or httpx with h2 support when validating a deployment.

Each mistake has a measurement. Open many streams and count how many the server accepts. Send a crafted header block and observe the decoded size limit. Compare response headers across versions. Record the results and repeat after upgrades. HTTP/2 implementation quality varies across libraries, so a behavior that is safe in one product may be unsafe in another. Verification against the deployed product is essential.

## Summary

HTTP/2 uses binary frames, multiplexed streams, HPACK compression, flow control, and optional server push while preserving HTTP semantics. These features improve performance but create denial-of-service and state-management risks such as HPACK bombs, CONTINUATION floods, and rapid reset. Enforce frame and header limits, patch implementations, and test any HTTP/2 to HTTP/1.1 translation boundary. The next note examines HTTP/3, which keeps these semantics over the QUIC transport.

## References

- [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — M. Thomson and C. Benfield, Editors, RFC 9113 — RFC Editor. Accessed 2026-11-26.
- [HPACK: Header Compression for HTTP/2](https://www.rfc-editor.org/rfc/rfc7541) — R. Peon and H. Ruellan, RFC 7541 — RFC Editor. Accessed 2026-11-26.
- [CVE-2023-44487: HTTP/2 Rapid Reset](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) — National Vulnerability Database, NIST. Accessed 2026-11-26.
- [HTTP/2 CONTINUATION flood](https://www.cve.org/CVERecord?id=CVE-2024-27983) — CVE Program. Accessed 2026-11-26.
- [nghttp2 documentation](https://nghttp2.org/documentation/) — nghttp2 project. Accessed 2026-11-26.
- [HTTP/2 — Introduction](https://http2.github.io/faq/) — HTTP/2 community FAQ. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
