---
title: "RFC 9114 — HTTP/3"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - http3
  - quic
  - web
  - proposed-standard
url: https://www.rfc-editor.org/rfc/rfc9114
related_modules:
  - 07-Web-Security
  - 01-Networking-Fundamentals
---

# RFC 9114 — HTTP/3

> [!info]+ Key idea
>
> RFC 9114 maps HTTP semantics onto the QUIC transport. QUIC runs over UDP and provides stream multiplexing, per-stream flow control, and integrated TLS 1.3, so packet loss on one stream does not stall the others.

## Verified identification

Metadata was verified against the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 9114 |
| Exact title | HTTP/3 |
| Publication date | June 2022 |
| Editor | M. Bishop |
| Standardization status | Proposed Standard |
| Obsoletes | No obsoletes relationship is listed on the info page |
| Updates | No updates relationship is listed on the info page |
| Official text | https://www.rfc-editor.org/rfc/rfc9114 |
| Official info page | https://www.rfc-editor.org/info/rfc9114 |

> [!note]+ No obsoletes relationship
>
> Unlike HTTP/2, RFC 9114 does not replace an earlier HTTP/3 RFC. The RFC Editor info page lists no obsoleted or updated documents. HTTP/3 is a new mapping rather than a revision of an existing Standards Track HTTP/3 specification.

## Why HTTP/3 was created

[[RFC-9113-HTTP-2]] introduced binary framing and multiplexing on top of TCP. That solved application-layer head-of-line blocking but not transport-layer head-of-line blocking. Because TCP presents one ordered byte stream, a lost or reordered packet forces all active exchanges to wait for recovery, even if only one stream was affected.

QUIC addresses this by providing reliable, in-order delivery per stream while running over UDP. Congestion control applies to the whole connection, but loss recovery is stream-aware. QUIC also integrates TLS 1.3 into the handshake, reducing setup latency.

The document states that HTTP/3 relies on QUIC version 1. HTTP semantics remain those of [[RFC-9110-HTTP-Semantics]]. HTTP/3 supports the same methods, status codes, and field concepts as HTTP/1.1 and HTTP/2. Only the mapping changes.

## Connection setup

A client discovers an HTTP/3 endpoint through several mechanisms. The usual one is the HTTP Alternative Services header field, abbreviated Alt-Svc, or the HTTP/2 ALTSVC frame. An origin can advertise an equivalent HTTP/3 endpoint with the `h3` ALPN token, for example `Alt-Svc: h3=":50781"`.

For https URIs, the client resolves the host to an IP address, opens a QUIC connection on the indicated port, and validates the server certificate against the URI origin. During the TLS handshake, the client sends the ALPN token `h3`. QUIC version 1 uses TLS 1.3 or greater as its handshake protocol, and clients must send Server Name Indication when the server is identified by a domain name.

Because QUIC uses UDP, networks that block UDP can prevent HTTP/3 entirely. The document states that clients should attempt TCP-based versions of HTTP in that case. This fallback behavior is one of the operational reasons deployments keep HTTP/2 available.

The document also notes that HTTP/3 cannot directly access an authoritative server for an `http` URI, because the http scheme associates authority with receiving TCP connections. Extensions such as Alternative Services are needed to reach the same origin over HTTP/3.

## Streams

HTTP/3 uses several stream types:

- Client-initiated bidirectional request streams carry one request followed by responses.
- Server-initiated unidirectional push streams carry pushed responses.
- Unidirectional control streams carry connection settings and control frames.
- Additional unidirectional streams carry QPACK encoder and decoder state.

A request is sent on a client-initiated bidirectional stream. One request per stream is mandatory. The server sends zero or more interim responses followed by a single final response on the same stream. Receiving multiple requests on one stream is malformed.

CONNECT works differently from HTTP/1.x. In HTTP/3, the `:scheme` and `:path` pseudo-header fields are omitted, and `:authority` carries the host and port to connect to. The stream remains open after the request to carry tunneled data. The document recommends that proxies restrict CONNECT to known ports or safe targets.

```mermaid
flowchart TD
  A["Client opens QUIC connection with ALPN h3"] --> B["Each endpoint sends SETTINGS on control stream"]
  B --> C["Client opens bidirectional request stream"]
  C --> D["Client sends HEADERS then DATA"]
  D --> E["Server sends HEADERS then DATA on same stream"]
  E --> F["Client closes sending side and server closes sending side"]
  F --> G["Stream fully closed and connection may be reused"]
```

The diagram shows one complete exchange. Each arrow corresponds to frames inside a QUIC stream, not new TCP connections. Connection reuse is expected; clients should not close connections until no further communication is needed.

## Frames and pseudo-headers

HTTP/3 defines its own frame types, including HEADERS, DATA, SETTINGS, PUSH_PROMISE, CANCEL_PUSH, MAX_PUSH_ID, GOAWAY, and PRIORITY_UPDATE. A message consists of one HEADERS frame with control data, optional DATA frames, and an optional trailing HEADERS frame.

Pseudo-header fields begin with a colon and carry control data. Request pseudo-headers are `:method`, `:scheme`, `:authority`, and `:path`. Response pseudo-header is `:status`. Pseudo-header fields must appear before regular fields, must not appear in trailers, and unknown or invalid ones make the message malformed. Intermediaries must not forward malformed messages.

Field names must be lowercase on the wire. The Connection header field is not used in HTTP/3; messages containing connection-specific fields are malformed. The exception is TE, which may appear with the single value `trailers`. An intermediary converting from HTTP/1.x must remove connection-specific fields.

## QPACK compression

HTTP/2 uses HPACK, which relies on in-order delivery of compressed field sections. QUIC does not guarantee that across streams, so HTTP/3 replaces HPACK with QPACK. QPACK uses separate unidirectional streams to update and track field table state, while encoded field sections refer to table state without modifying it.

This design lets an encoder choose how much head-of-line blocking it is willing to accept in exchange for compression efficiency. It is more complex than HPACK but necessary in a reorderable transport.

## Connection closure

Idle connections expire according to the idle timeout negotiated during the QUIC handshake. Clients should open a new connection if the existing one has been idle beyond that time.

Graceful shutdown uses the GOAWAY frame. It carries an identifier that tells the peer which requests or pushes were or might have been processed. Requests with an identifier at or above that value can be safely retried on a different connection. A server should send GOAWAY when closure is known in advance. An endpoint may send multiple GOAWAY frames, but the identifier must not increase.

## Error handling

Errors in HTTP/3 are either connection errors or stream errors. Connection errors close the whole HTTP/3 connection. Stream errors affect a single request or push stream. The document defines a long list of HTTP/3 error codes, including H3_NO_ERROR, H3_GENERAL_PROTOCOL_ERROR, H3_INTERNAL_ERROR, H3_STREAM_CREATION_ERROR, H3_CLOSED_CRITICAL_STREAM, H3_FRAME_UNEXPECTED, H3_FRAME_ERROR, H3_EXCESSIVE_LOAD, H3_ID_ERROR, H3_SETTINGS_ERROR, H3_MISSING_SETTINGS, H3_REQUEST_REJECTED, H3_REQUEST_CANCELLED, H3_REQUEST_INCOMPLETE, H3_MESSAGE_ERROR, H3_CONNECT_ERROR, and H3_VERSION_FALLBACK.

Malformed requests and responses are treated strictly. A message is malformed if it contains prohibited or missing pseudo-header fields, invalid pseudo-header values, uppercase field names, invalid characters, or an invalid sequence of HTTP messages. Intermediaries must not forward malformed messages, and clients must not accept malformed responses. The RFC states that the strictness is deliberate because permissiveness exposes implementations to common attacks.

Field size limits can be advertised with SETTINGS_MAX_FIELD_SECTION_SIZE. An implementation that receives this setting should not exceed it, but a message passing one intermediary is not guaranteed to pass another, because each implementation applies its own limit.

## Server push details

Server push in HTTP/3 uses push IDs rather than stream identifiers. The push ID space starts at zero and ends at a maximum set by the client with MAX_PUSH_ID. A server cannot push until the client has sent that frame. PUSH_PROMISE frames carry the control data and fields of the promised request and are sent on the request stream that generated the push.

A push stream can arrive before its PUSH_PROMISE because QUIC streams are independent. The client can buffer stream data while waiting, and it can use stream flow control to limit how much data a server commits. If no promise arrives in a reasonable time, the client should abort reading and discard the data.

Pushed responses that are cacheable may be stored by a client that implements an HTTP cache. Pushed responses that are not cacheable must not be stored by any HTTP cache, although they may be made available to the application separately.

## Connection reuse and early data

HTTP/3 connections are intended to last across many requests. Clients should avoid opening multiple connections to the same IP address and UDP port with the same configuration. To reuse a connection for a new origin, the client must validate the server certificate for that origin. If validation fails for a reason such as expiry or revocation, the client should revalidate other origins associated with the connection.

The RFC notes that 0-RTT restrictions from TLS 1.3 apply to HTTP/3. Applications should not use early data for requests that are not replay safe. This connects directly to the warning in [[RFC-9846-TLS-1-3]] and should be treated as a hard rule when designing HTTP/3 clients.

## Practical observation

```bash
# Ask curl to attempt HTTP/3 and show the negotiation
curl --http3 -v https://example.com/

# List the ALPN protocols a local QUIC server advertises
echo | openssl s_client -connect example.com:443 -alpn h3 2>/dev/null | grep 'ALPN protocol'

# Confirm UDP reachability to the target port
nc -vzu example.com 443
```

HTTP/3 support in command-line tools varies by build. A failure does not prove the server lacks support. In Wireshark, use `quic` to see the transport and `http3` to see the HTTP/3 layer. The filter `quic.alpn == "h3"` selects relevant handshakes.

## Security considerations

HTTP/3 depends on QUIC for confidentiality, integrity, and peer authentication. Important points include:

- A client must verify the server certificate against the URI origin before treating the server as authoritative.
- Connection reuse for a new origin requires revalidating the certificate.
- Push responses must be associated with an origin the client considers authoritative.
- Cancellation uses specific error codes; clients must not use `H3_REQUEST_REJECTED` except in the defined case.
- Fields that are connection-specific in HTTP/1.x must be removed during translation.

Because HTTP/3 is still not universally supported, translation between versions is a common source of request smuggling bugs. Practice this only in `07-Web-Security/` labs with isolated servers.

## Relationship to other RFCs

RFC 9114 has no obsoletes relationship recorded at the RFC Editor. It depends on QUIC version 1, TLS 1.3, [[RFC-9110-HTTP-Semantics]], and QPACK, all defined in separate documents. It is best read after [[RFC-9113-HTTP-2]]. The vault index is [[RFC-Index]], and [[Parse-RFC-Metadata]] shows how the metadata above was obtained.

## How to study this RFC

Read Section 1 and Section 2 first to understand why UDP was chosen and which features came from QUIC. Then read the connection setup in Section 3, followed by the stream mapping in Section 6 and the framing layer in Section 7. The HTTP semantics sections will make more sense after the stream types are clear.

A useful exercise is to capture one HTTP/3 request and label each layer: QUIC packet, QUIC stream, HTTP/3 frame, and HTTP field section. Another is to compare the same request over HTTP/2 and HTTP/3 and list the differences in pseudo-header handling, compression, and error codes. A third is to read Appendix A, which compares HTTP/2 and HTTP/3 features directly.

When taking notes, keep transport facts separate from HTTP facts. QUIC provides streams, flow control, and TLS 1.3; HTTP/3 provides frames, pseudo-headers, QPACK, and error codes. Mixing the two is the most common source of confusion for learners.

## Limitations and common misconceptions

- HTTP/3 is not HTTP/2 over UDP with a different port. It is a distinct framing and compression design.
- It requires TLS 1.3 as part of QUIC version 1, not as an optional layer added later.
- It cannot directly replace http URI authority without extensions.
- It is a Proposed Standard.

## Related vault notes

- `07-Web-Security/`: TLS configuration, protocol translation, and header-based defenses.
- `01-Networking-Fundamentals/`: UDP, congestion control, and multiplexing concepts.
- `15-References-and-Resources/Cheat-Sheets/HTTP-HTTPS-Cheat-Sheet.md`: command reference.

## References

- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) — RFC Editor, June 2022. Accessed 2026-11-27.
- [RFC 9114 info page](https://www.rfc-editor.org/info/rfc9114) — RFC Editor, status information. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
