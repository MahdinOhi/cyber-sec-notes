---
title: "RFC 9113 — HTTP/2"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - http2
  - web
  - proposed-standard
  - multiplexing
url: https://www.rfc-editor.org/rfc/rfc9113
related_modules:
  - 07-Web-Security
  - 01-Networking-Fundamentals
---

# RFC 9113 — HTTP/2

> [!info]+ Key idea
>
> RFC 9113 defines HTTP/2, a binary framing layer that multiplexes many concurrent exchanges over one TCP connection. It keeps the semantics of [[RFC-9110-HTTP-Semantics]] but changes how messages are framed, compressed, and prioritized.

## Verified identification

The metadata below was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 9113 |
| Exact title | HTTP/2 |
| Publication date | June 2022 |
| Editors | M. Thomson, C. Benfield |
| Standardization status | Proposed Standard |
| Obsoletes | RFC 7540, RFC 8740 |
| Updated by | No update relationship is listed on the info page |
| Official text | https://www.rfc-editor.org/rfc/rfc9113 |
| Official info page | https://www.rfc-editor.org/info/rfc9113 |

> [!note]+ Status and replacement
>
> RFC 9113 is a Proposed Standard on the Standards Track. It replaces RFC 7540, the original HTTP/2 specification. Do not cite RFC 7540 for current HTTP/2 behavior. The difference between Proposed Standard and Internet Standard is maturity: RFC 9110 has reached Internet Standard, while HTTP/2 has not.

## Why HTTP/2 was created

HTTP/1.0 allowed only one outstanding request at a time on a TCP connection. HTTP/1.1 added pipelining, but that only partially solved concurrency and still suffered from application-layer head-of-line blocking. Clients therefore opened multiple TCP connections to a server, which increased competition with other flows and filled the initial congestion window quickly.

HTTP fields also contain large amounts of repetitive text. Sending the same user agent, cookies, and accept headers on every request wastes bandwidth and can fill a congestion window before the actual content arrives.

RFC 9113 addresses both issues. It allows interleaving of messages on one connection and compresses field sections. It also adds prioritization, letting more important requests finish sooner. It does not fix TCP head-of-line blocking; a lost TCP packet still stalls all streams. That limitation is a major reason [[RFC-9114-HTTP-3]] exists.

The document keeps the core HTTP semantics unchanged. GET, POST, status codes, and caching behave as defined in RFC 9110. Only the mapping to the connection changes.

## Starting a connection

HTTP/2 uses the http and https URI schemes with the same default ports as HTTP/1.1. Discovery differs by scheme:

- For https URIs, the client negotiates HTTP/2 using the TLS Application-Layer Protocol Negotiation extension, abbreviated ALPN, with the identifier `h2`.
- For http URIs, support can only be determined out of band, using prior knowledge.

The older `h2c` upgrade mechanism is deprecated in RFC 9113. The HTTP2-Settings header field used with that upgrade is deprecated as well. Clients must not send `h2c`, and servers must not select it.

Both endpoints send a connection preface. The client preface begins with the 24-octet sequence `PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n`, followed by a SETTINGS frame. The server preface is a SETTINGS frame and must be the first frame the server sends. An invalid preface is a connection error of type PROTOCOL_ERROR.

## Frames

The basic protocol unit is the frame. Every frame begins with a fixed nine-octet header followed by a variable-length payload.

| Field | Size | Purpose |
|---|---|---|
| Length | 24 bits | Payload length in octets. Default maximum is 16,384. |
| Type | 8 bits | Identifies the frame type and therefore its format and meaning. |
| Flags | 8 bits | Boolean flags specific to the frame type. |
| Reserved | 1 bit | Undefined. Must be sent as zero and ignored on receipt. |
| Stream Identifier | 31 bits | Identifies the stream. Zero means the frame applies to the connection. |

Important frame types include DATA, HEADERS, PRIORITY, RST_STREAM, SETTINGS, PUSH_PROMISE, PING, GOAWAY, WINDOW_UPDATE, and CONTINUATION. Implementations must ignore and discard frames of unknown types. Unused flags must be ignored on receipt and left unset when sending.

A frame that exceeds SETTINGS_MAX_FRAME_SIZE, exceeds a type-specific limit, or is too small to contain required data produces a FRAME_SIZE_ERROR. If the frame could alter connection state, the error is treated as a connection error.

## Streams and multiplexing

A stream is an independent bidirectional sequence of frames within a connection. Each request and response exchange uses one stream. Several streams can be open at once, and frames from different streams can be interleaved.

Stream identifiers are 31-bit unsigned integers. Client-initiated streams use odd numbers; server-initiated streams use even numbers. Zero is reserved for connection control. A new stream identifier must be greater than all identifiers the endpoint has previously opened or reserved, and identifiers are never reused.

Stream states are idle, reserved local, reserved remote, open, half-closed local, half-closed remote, and closed. A HEADERS frame moves an idle stream to open. An END_STREAM flag moves it to a half-closed state. Both endpoints sending or receiving END_STREAM, or either sending RST_STREAM, moves it to closed.

```mermaid
flowchart TD
  A["Idle stream"] --> B["Send or receive HEADERS"]
  B --> C["Open"]
  C --> D["Send END_STREAM"]
  D --> E["Half-closed local"]
  C --> F["Receive END_STREAM"]
  F --> G["Half-closed remote"]
  E --> H["Receive END_STREAM or RST_STREAM"]
  G --> I["Send END_STREAM or RST_STREAM"]
  H --> J["Closed"]
  I --> J
  C --> K["RST_STREAM"]
  K --> J
```

The diagram simplifies the state machine by showing the main transitions only. RFC 9113 includes additional reserved states for server push and precise rules about which frames are legal in each state. Receiving a frame that is not permitted in a state generally produces a PROTOCOL_ERROR or STREAM_CLOSED error.

## Header compression

Field sections are compressed using HPACK, defined in a separate document. Each endpoint keeps an encoder context and a decoder context. The central structure is a dynamic table whose size is controlled by SETTINGS_HEADER_TABLE_SIZE. The initial size is 4,096 bytes.

Compression is stateful across the connection. A decoding error in a field block is a connection error of type COMPRESSION_ERROR. Field blocks must be transmitted as a contiguous sequence of frames with no interleaving from other streams, which is a frequent source of implementation bugs.

Reducing the dynamic table size is warned against in the RFC because it is not widely interoperable. This is a good example of a specification documenting deployment reality, not just protocol theory.

## Flow control and prioritization

Flow control is credit-based and uses WINDOW_UPDATE frames. Only DATA frames consume flow-control space; control frames do not, which prevents them from being blocked. The initial window is 65,535 octets for both a new stream and the whole connection.

Flow control operates hop by hop, not end to end. A proxy advertises its own window toward each peer. An endpoint can effectively disable its own receive flow control by advertising the maximum window, but it cannot ignore the limits advertised by its peer.

Prioritization is deliberately simplified in RFC 9113. The rich priority signaling scheme from RFC 7540 proved complex and unevenly implemented, so this revision deprecates it. A good priority scheme still matters for performance, but the protocol no longer prescribes a detailed dependency tree.

## Server push

Server push lets a server send a request-response exchange before the client asks for it. It was intended to reduce latency for resources the server expects the client will need. RFC 9113 retains the feature using PUSH_PROMISE frames, but experience has shown limited deployment. Pushed responses must be cacheable, safe, and must not include request content. Clients can cancel a push with CANCEL_PUSH in later specifications.

## SETTINGS and error handling

SETTINGS frames carry parameters that one endpoint advertises to its peer. Each parameter is a key-value pair. Important settings include SETTINGS_HEADER_TABLE_SIZE, SETTINGS_ENABLE_PUSH, SETTINGS_MAX_CONCURRENT_STREAMS, SETTINGS_INITIAL_WINDOW_SIZE, SETTINGS_MAX_FRAME_SIZE, and SETTINGS_MAX_HEADER_LIST_SIZE. A SETTINGS frame received as part of the connection preface must be acknowledged.

An endpoint must not exceed a limit advertised by its peer. Receiving a HEADERS frame that pushes the peer's concurrent stream limit over its own value is a stream error of type PROTOCOL_ERROR or REFUSED_STREAM. The choice tells the peer whether an automatic retry is appropriate, which is a neat example of error codes carrying protocol semantics.

Errors are divided into connection errors and stream errors. A connection error terminates the whole connection, often with a GOAWAY frame. A stream error resets only the affected stream with RST_STREAM. A COMPRESSION_ERROR is always a connection error because HPACK state is shared across all streams.

## Connection lifecycle and request reliability

A well-managed HTTP/2 connection is reused for many requests. Clients should not open a new connection for each request. When an endpoint decides to stop using a connection, it sends GOAWAY with the highest stream identifier it may have processed. Requests above that identifier were not processed and can be retried safely if they are idempotent.

The RFC is careful about retry semantics. Only idempotent actions such as GET, PUT, and DELETE can be retried safely after a stream is cancelled. A client should not automatically retry a non-idempotent request unless it knows the original request was never applied. This rule matches the method properties in RFC 9110.

## Practical observation

```bash
# Request a resource using HTTP/2 where supported
curl --http2 -v https://example.com/

# Show the negotiated ALPN protocol with OpenSSL
echo | openssl s_client -connect example.com:443 -alpn h2 2>/dev/null | grep 'ALPN protocol'

# Capture HTTP/2 frames in a local lab
sudo tcpdump -i lo -nn -A 'tcp port 8080'
```

The first command requires a curl build with HTTP/2 support. The second shows whether the server selects `h2` during the TLS handshake. The third is intended for a local server you control. In Wireshark, use `http2` to show all HTTP/2 traffic and `http2.type == 0x1` to isolate HEADERS frames.

## Security considerations

HTTP/2 reduces the number of TCP connections, which changes denial-of-service and fingerprinting behavior. Important points include:

- Stream concurrency limits are advertised with SETTINGS_MAX_CONCURRENT_STREAMS. Exceeding them is a stream error.
- Flow control protects endpoints with constrained memory, but poor window sizing can degrade throughput.
- HPACK state is per connection; an implementation must update compression state even for frames it discards.
- Request smuggling concerns can arise when intermediaries translate between HTTP/1.1 and HTTP/2, especially around connection-specific fields.
- The connection preface was chosen partly so that many HTTP/1.1 servers will reject it rather than misprocess it.

Study translation attacks only in an authorized lab, as described in `07-Web-Security/`.

## Relationship to other RFCs

RFC 9113 obsoletes RFC 7540 and RFC 8740. It depends on the semantics in [[RFC-9110-HTTP-Semantics]] and is compared with the QUIC-based [[RFC-9114-HTTP-3]]. HPACK and ALPN are defined in separate RFCs referenced by this document. The vault index is [[RFC-Index]], and the status relationship can be reproduced with [[Parse-RFC-Metadata]].

## How to study this RFC

A productive reading order starts with the introduction and Section 2, which explain why the protocol exists. Next, read the frame format in Section 4 and the stream model in Section 5 together, because frames only make sense once streams are understood. Then read the HTTP mapping in Section 8 and skip the detailed frame definitions on a first pass.

Three exercises make the material concrete. First, capture a `curl --http2` exchange and identify the client preface, the server SETTINGS frame, and the HEADERS and DATA frames for one request. Second, force a stream reset by using a local server and observe the RST_STREAM frame. Third, compare a HEADERS frame with the equivalent HTTP/1.1 request and list which fields became pseudo-header fields.

Keep a table of the error codes you encounter. HTTP/2 uses error codes to signal whether a failure is connection-wide or limited to one stream, and that distinction is the basis of most debugging decisions. This approach matches the learning workflow in `15-References-and-Resources/LEARNING-PLAN.md`.

## Limitations and common misconceptions

- HTTP/2 does not change HTTP methods or status codes.
- It does not eliminate TCP head-of-line blocking.
- The upgrading mechanism `h2c` is deprecated, not recommended.
- It is a Proposed Standard, while HTTP Semantics is an Internet Standard.

## Related vault notes

- `07-Web-Security/`: protocol translation attacks, header handling, and TLS configuration.
- `01-Networking-Fundamentals/`: TCP connections, congestion, and multiplexing concepts.
- `15-References-and-Resources/Cheat-Sheets/HTTP-HTTPS-Cheat-Sheet.md`: practical command reference.

## References

- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — RFC Editor, June 2022. Accessed 2026-11-27.
- [RFC 9113 info page](https://www.rfc-editor.org/info/rfc9113) — RFC Editor, status and obsoletes relationships. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
