---
title: HTTP 3
aliases:
  - HTTP/3
  - H3
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP 3

> [!info]+ Key idea
>
> HTTP/3 keeps HTTP semantics but runs over QUIC, a transport built on the User Datagram Protocol with TLS 1.3 integrated. QUIC removes connection-level head-of-line blocking and supports connection migration, but it introduces 0-RTT replay risk, new denial-of-service surfaces, and dependence on UDP being allowed through the network.

## What HTTP/3 Is

HTTP/3 is defined in RFC 9114, published in 2022. It applies HTTP semantics to a different transport. HTTP/1.1 and HTTP/2 run over the Transmission Control Protocol (TCP). HTTP/3 runs over QUIC, which itself runs over the User Datagram Protocol (UDP). QUIC provides reliability, encryption, and multiplexing in one layer. See [[HTTP-History-and-Versions]] and [[HTTP-2]].

The main motivation is head-of-line blocking. In HTTP/2, many streams share one TCP connection. TCP delivers bytes in order, so if one packet is lost, all streams wait for the retransmission even though their data may have arrived. QUIC treats streams independently. A lost packet affects only the stream that used it. This improves performance on lossy networks, such as mobile connections.

> [!note]+ QUIC is not a replacement for TCP everywhere
>
> QUIC was designed for web traffic. TCP remains the general-purpose reliable transport used by email, file transfer, and many other protocols. Both will coexist for a long time.

## Core Concepts

### QUIC Basics

QUIC is specified in RFC 9000. It uses UDP port 443 for web traffic. It includes TLS 1.3 handshake functionality, so a separate TLS record layer is not needed. A QUIC connection is identified by connection identifiers rather than by the usual address and port pair. This design supports connection migration: if a user moves from Wi-Fi to mobile data, the connection can continue with a new address because the identifier stays the same.

QUIC encrypts most packet headers as well as the payload. This reduces the information available to observers, though addresses and timing remain visible.

### Streams and Frames

HTTP/3 uses bidirectional and unidirectional streams. A request uses a bidirectional stream, similar to HTTP/2. Unidirectional streams carry control information and QPACK encoder or decoder data. Frames such as HEADERS and DATA carry HTTP content. A special setting controls the maximum number of streams.

### QPACK Header Compression

HTTP/3 cannot use HPACK directly because QUIC can deliver frames out of order. HPACK depends on a decoder seeing encoder instructions in order. QPACK, specified in RFC 9204, solves this with two unidirectional streams and acknowledgments. It avoids stalling all streams when a header block references an entry that has not arrived. See [[HTTP-2]] for HPACK.

### 0-RTT and Resumption

QUIC supports zero round-trip time data, similar to TLS 1.3 early data. A client that has previously connected can send application data in its first flight using a pre-shared key. This reduces latency. The cost is replay risk: an attacker who captures early data can resend it. Servers should accept early data only for safe, idempotent requests such as GET. See [[TCP-and-TLS-Connection]].

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Initial with TLS ClientHello and key share
    S->>C: Initial with ServerHello and key share
    S->>C: Handshake with certificate and Finished
    C->>S: Handshake Finished
    C->>S: HTTP request on stream
    S->>C: HTTP response on stream
```

The diagram shows a simplified one-round-trip setup. With 0-RTT, the client may send a request with the first packet, subject to replay limits.

## Security Analysis

HTTP/3 removes some old attacks and adds new ones.

Threats and root causes:

- 0-RTT replay. Captured early data can be replayed. If a server performs a state-changing action from early data, an attacker can repeat it.
- UDP denial of service. QUIC handshake packets require server work and can be spoofed. Without source address validation and retry mechanisms, servers can be used in amplification attacks.
- Connection migration abuse. An attacker who can change apparent addresses may try to take over a connection. QUIC uses path validation tokens and proofs to limit this, but implementation bugs can occur.
- Version negotiation downgrade. QUIC has version negotiation packets. An attacker may try to force an older version. Implementations must authenticate negotiation results where possible.
- QPACK state attacks. Large or malformed header blocks can exhaust decoder memory. Limits on dynamic table size and blocked streams are required.
- Middlebox interference. Some networks block or throttle UDP, causing fallback to TCP. An attacker with network control can force downgrade by dropping QUIC traffic, though TLS still protects the HTTP/1.1 or HTTP/2 fallback.
- Metadata leakage. QUIC encrypts more headers than TCP-based TLS, but IP addresses, packet sizes, and timing remain observable. Encrypted Client Hello can hide the server name from observers.
- Load balancer complexity. Connection identifiers must route packets to the right server. Poor design can cause misrouting or state exhaustion.

Prerequisites for replay include a captured early data packet. Amplification needs spoofed source addresses. Migration attacks need control over network paths.

Impact includes unauthorized repeated actions, outages, and privacy leakage.

Detection includes monitoring 0-RTT acceptance rates, unusual address changes on active connections, QUIC handshake failure rates, and packet size patterns.

Prevention and mitigation:

- Accept 0-RTT only for safe methods and add application-level replay protection where needed.
- Implement QUIC retry and address validation correctly.
- Validate connection migration with proofs and rate-limit path changes.
- Enforce QPACK table and header limits.
- Keep implementations patched and test version negotiation behavior.
- Provide a tested fallback to HTTP/2 over TCP.
- Use Encrypted Client Hello where privacy requirements justify it.

> [!warning]+ 0-RTT is a trade-off, not a feature to enable blindly
>
> Any request that changes state must wait for a full handshake or carry its own replay protection. Treat early data as potentially duplicated.

Limitations include operational visibility. Network defenders who relied on reading HTTP headers over TCP see less with QUIC. Logging must move to the endpoint or the TLS termination point.

## Practical Examples

These examples use public read-only queries. They show how to test HTTP/3 and how to confirm what a client actually uses.

### Example 1: Negotiating HTTP/3 with curl

```bash
curl -I --http3 -v https://www.example.com/ -o /dev/null
```

Purpose: `--http3` asks curl to use QUIC. Verbose output shows whether QUIC was negotiated. curl must be built with a QUIC library such as quiche or nghttp3.

Prerequisites: curl 8.x with HTTP/3 support.

Expected output is illustrative: a line such as `using HTTP/3` and a status line like `HTTP/3 200`.

Security implications: test your own services over HTTP/3 and confirm that security headers match HTTP/2 and HTTP/1.1 responses.

Common errors: if the build lacks QUIC support, curl reports an unsupported flag. If the network blocks UDP, the request fails rather than falling back automatically when `--http3` is forced.

Verification: run without `--http3` and compare headers across versions.

### Example 2: Confirming what Python requests uses

```python
import requests

r = requests.get("https://www.example.com/", timeout=10)
print("Status:", r.status_code)
print("Reported version:", r.raw.version)
print("ALT-SVC:", r.headers.get("Alt-Svc", "not set"))
```

Purpose: `requests` uses HTTP/1.1 and does not support HTTP/3. This script confirms that fact and prints the `Alt-Svc` header, which servers use to advertise alternative protocols such as h3.

Prerequisites: Python 3.11 and requests.

Expected output is illustrative: `Status: 200`, `Reported version: 11`, and an `Alt-Svc` value mentioning h3.

Security implications: assuming requests tests the same path as browsers is a mistake. Use curl with `--http3`, a dedicated QUIC client, or browser developer tools when validating HTTP/3 behavior.

Common errors: an absent `Alt-Svc` header means the server does not advertise alternatives. That is not an error.

Verification: compare the headers with the curl HTTP/3 result.

### Example 3: A safe 0-RTT policy sketch

```python
SAFE_FOR_EARLY_DATA = {"GET", "HEAD", "OPTIONS"}

def may_accept_early_data(method: str, has_replay_guard: bool) -> bool:
    return method in SAFE_FOR_EARLY_DATA or has_replay_guard
```

Purpose: this small function expresses a conservative rule. Only safe methods, or requests with an explicit replay guard such as a one-time token, may use early data.

Prerequisites: Python 3.11. No extra packages are needed.

Expected output is illustrative: `may_accept_early_data("GET", False)` returns True, while the same call with POST returns False.

Security implications: protocol-level replay protection is limited. Application-level guards are needed for any action with lasting effect.

Verification: add unit tests for each method and confirm the expected decisions.

## Advanced Topics

QUIC packet protection uses keys derived during the TLS handshake. Different encryption levels exist for Initial, Handshake, and 1-RTT packets. This structure lets the handshake proceed with minimal exposure while protecting application data strongly.

Connection identifiers are central to load balancing. A stateless balancer can route packets by hashing the identifier so that packets from one connection reach the same server. But when a server changes the identifier for privacy, the routing must be updated. Designers use routable identifiers with embedded routing information to solve this.

Path validation uses tokens to confirm that a client can receive packets at a new address. This prevents an attacker from redirecting a connection to a victim address and causing reflected traffic.

Research continues on privacy. Encrypted Client Hello hides the requested hostname from network observers. It requires publishing encryption keys through DNS, which links back to DNS security. See [[DNS-Resolution]].

Trade-offs include CPU cost and operational complexity. QUIC is often implemented in user space, which can be slower than kernel TCP. Implementations improve over time, but operators must measure their own workloads.

## Common Misconceptions

- Misconception: HTTP/3 is encrypted because it is binary. Correction: encryption comes from integrated TLS 1.3, not the framing format.
- Misconception: QUIC removes all packet loss effects. Correction: loss affects only the affected stream, not the whole connection.
- Misconception: 0-RTT has no risk. Correction: it permits replay and must be restricted.
- Misconception: HTTP/3 obfuscates the destination. Correction: IP addresses and traffic patterns remain visible.

## Worked Scenario: Deploying HTTP/3 Without Weakening Safety

A team enables HTTP/3 on a lab service that already supports HTTP/2. Before rollout, the reviewer asks four questions.

The first question is reachability. A curl request with `--http3` succeeds from the lab network, but a test from a network that blocks UDP fails. The team confirms that the client falls back to HTTP/2 over TCP when QUIC is unavailable. They verify that security headers are identical on both paths. A service that is protected only over QUIC leaves users exposed wherever UDP is filtered.

The second question is early data. The server is configured to accept 0-RTT requests. The reviewer tests a POST request sent as early data and finds that the server processes it. This is unsafe because a captured early request can be replayed. The team changes the configuration so only GET and HEAD are accepted with early data, and adds an application-level one-time token for any operation that changes state. They verify by replaying a captured early GET, which is harmless, and attempting a replayed POST, which is rejected.

The third question is connection identity. The service sits behind a load balancer that routes packets by connection identifier. The reviewer moves a simulated client from one lab network to another and confirms that path validation succeeds and the connection continues. They then attempt a forged migration from an address that cannot receive packets and confirm the server rejects it. Without this check, an attacker could redirect traffic to a victim address.

The fourth question is privacy and visibility. The team enables Encrypted Client Hello and notes that their network monitoring can no longer read the requested hostname. They update detection to rely on endpoint logs rather than network inspection. This is an operational change, not a vulnerability, but it must be planned.

The final step is documentation. The team records which clients support HTTP/3, the fallback path, the 0-RTT policy, and the logging changes. They keep a tested command for each check. When the QUIC library is upgraded, the same commands are rerun. The scenario shows that enabling a newer protocol is a security change that requires explicit decisions, not simply a performance toggle.

## Common Mistakes and Operational Gaps

- Forcing HTTP/3 without a fallback. Some networks block UDP, so a client that requires QUIC will fail entirely. Keep a tested HTTP/2 fallback and verify that security headers match.

- Enabling early data for all methods. Any state-changing request in 0-RTT can be replayed. Restrict early data to safe methods or add an application-level one-time guard.

- Assuming connection migration is always safe. An attacker may try to move a connection to an address they control. Path validation must be enabled and tested with a forged migration attempt.

- Ignoring QPACK limits. Header compression state is shared across streams. A crafted block can exhaust decoder memory if limits are weak.

- Losing visibility. Network monitoring cannot read QUIC headers as it could with TCP-based TLS. Detection must move to endpoint logs and application telemetry before rollout.

- Treating UDP blocking as a minor issue. Enterprises may block QUIC unintentionally. Document the expected fallback path so support teams can recognize it.

- Using a client that cannot test it. The requests library does not support HTTP/3. Use curl with QUIC support or a dedicated QUIC client, and record the build features with a version command.

Verification is concrete. Run a curl request with --http3 and confirm the negotiated version. Block UDP and confirm the fallback. Replay a captured early GET and confirm it is harmless, then attempt a replayed POST and confirm rejection. Record each result with the client version. HTTP/3 is mature, but new transports change the assumptions that older monitoring and tooling depend on, so deployment requires explicit testing rather than trust in defaults.

## QUIC Packet Protection in Brief

QUIC protects packets at several encryption levels. Initial packets use keys derived from the destination connection identifier, which lets a server read them without a prior session. Handshake packets use keys derived from the TLS key agreement. One-RTT packets use keys derived after the handshake completes. This structure means a passive observer can see that a QUIC connection is starting but cannot read the request until keys are established, and never sees the server name if Encrypted Client Hello is used.

Connection identifiers replace the TCP tuple of addresses and ports. A quic endpoint can change its address and keep the same connection, which is the basis of migration. Identifiers also give load balancers a stable value to hash on. For privacy, a connection may change its identifier during its lifetime, but then routing must be updated. Designs that embed routing information in the identifier solve this, at the cost of exposing structure to observers.

The practical security consequence is that QUIC pushes work into user space and into the endpoint. Network devices see less, so detection must be endpoint-based. A team that moves to HTTP/3 should verify that its logging, rate limiting, and incident response still work with the new transport before enabling it broadly.

## Summary

HTTP/3 applies HTTP semantics over QUIC, a UDP-based transport with integrated TLS 1.3, independent streams, connection migration, and QPACK compression. It reduces head-of-line blocking and handshake latency, but adds 0-RTT replay, UDP denial-of-service, migration, and visibility concerns. Restrict early data, validate paths, enforce compression limits, patch implementations, and keep a tested TCP fallback. The next note returns to HTTP fundamentals with the methods that define request intent.

## References

- [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) — M. Bishop, Editor, RFC 9114 — RFC Editor. Accessed 2026-11-26.
- [QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000) — J. Iyengar and M. Thomson, Editors, RFC 9000 — RFC Editor. Accessed 2026-11-26.
- [QPACK: Field Compression for HTTP/3](https://www.rfc-editor.org/rfc/rfc9204) — R. Goel and M. Thomson, Editors, RFC 9204 — RFC Editor. Accessed 2026-11-26.
- [Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001) — M. Thomson and S. Turner, Editors, RFC 9001 — RFC Editor. Accessed 2026-11-26.
- [QUIC Version Negotiation](https://www.rfc-editor.org/rfc/rfc9000#section-6) — RFC 9000 section 6 — RFC Editor. Accessed 2026-11-26.
- [curl HTTP/3 documentation](https://curl.se/docs/http3.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Cloudflare: HTTP/3 explained](https://www.cloudflare.com/learning/performance/http3-vs-http2/) — Cloudflare. Accessed 2026-11-26.
