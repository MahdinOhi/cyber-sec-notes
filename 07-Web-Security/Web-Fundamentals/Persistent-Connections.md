---
title: Persistent Connections
aliases:
  - Keep-Alive Connections
  - HTTP Connection Reuse
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Persistent Connections

> [!info]+ Key idea
>
> A persistent connection carries several HTTP requests and responses over one transport connection instead of opening a new one for each exchange. This reduces latency and handshake cost. It also means connection state can be reused, so stale state, framing mistakes, or slow clients can affect later requests and create security problems.

## What a Persistent Connection Is

A persistent connection, also called keep-alive, stays open after a response so it can carry more requests. HTTP/1.0 normally closed the connection after each response. HTTP/1.1 made persistence the default. The `Connection` header can request `keep-alive` or `close`. See [[HTTP-1.0-and-1.1]].

The benefit is speed. Each new Transmission Control Protocol (TCP) connection requires a three-way handshake, and HTTPS requires a Transport Layer Security (TLS) handshake as well. Reusing a connection avoids repeating that work for every image, stylesheet, and script.

> [!note]+ Connection versus request
>
> A connection is the transport channel. A request is one exchange inside it. One connection can carry many requests in sequence. In HTTP/2 and HTTP/3, it can carry many requests at the same time through multiplexing.

## How Connection Reuse Works

The diagram shows two requests on one connection.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request one
    S->>C: Response one
    C->>S: Request two on same connection
    S->>C: Response two
    C->>S: Connection close header or timeout
```

After response one, the connection stays open. The client sends request two. Eventually the client or server closes it, either by sending `Connection: close` or by timing out an idle connection.

### Framing on a Reused Connection

Reuse requires a clear boundary between messages. HTTP/1.1 uses `Content-Length` or chunked transfer encoding. The client must read exactly the right number of bytes before parsing the next response. If it reads too few or too many bytes, the next response is misaligned. This is the root of response desynchronization. See [[Chunked-Transfer-Encoding]] and [[HTTP-Request-Smuggling-Concepts]].

### Keep-Alive Parameters

In HTTP/1.0, the `Keep-Alive` header could carry parameters such as `timeout=5` and `max=100`. HTTP/1.1 removed the need for this header by making connections persistent by default, but some servers still send it. The parameters tell the client how long to keep the connection and how many requests it may carry.

### Pipelining

Pipelining lets a client send several requests without waiting for each response. The server should respond in the same order. Head-of-line blocking remains: a slow first response delays all later responses on that connection. Most browsers stopped using pipelining because intermediaries handled it poorly. HTTP/2 solved the problem with multiplexing. See [[HTTP-Multiplexing]].

### Connection Pools

Clients maintain pools of open connections per host. A browser may open up to several connections per origin. When a request needs a connection, the pool supplies an idle one. When the response completes, the connection returns to the pool. Tools such as curl and requests do the same. Pool size, idle timeout, and maximum lifetime are important configuration values.

## Security Analysis

Persistent connections improve performance but create state that an attacker may abuse.

Threats and root causes:

- Slowloris denial of service. The attacker opens many connections and sends headers slowly. Because the server keeps each connection open waiting for completion, resources are exhausted. Header read timeouts mitigate this.
- Slow read attacks. The attacker reads responses very slowly, keeping connections active. Write timeouts and buffer limits help.
- Connection exhaustion. An attacker opens many connections without sending requests. Limits per source address and global caps reduce impact.
- State contamination. If a proxy reuses a connection between different users but does not reset request state, one user's data may leak into another's response.
- Response desynchronization. A parsing mistake on a reused connection can shift the boundary, causing a client to read part of one response as the next. Attackers exploit this through smuggling.
- Stale connections after configuration changes. A connection opened before a policy change may continue with old settings. Servers often cap connection lifetime to force renegotiation.
- GoAWAY handling. In HTTP/2, a server sends GOAWAY before closing. If a client retries a non-idempotent request after a GOAWAY, duplicate actions can occur. See [[HTTP-2]].
- Cross-origin reuse mistakes. A client that reuses a connection to the wrong origin can send a cookie or token to the wrong host. Correct URL and certificate validation prevents this.

Prerequisites for slow attacks include many open connections. Desynchronization needs framing ambiguity or a proxy bug.

Impact includes outages, data leakage, and duplicated actions.

Detection includes monitoring connection counts, idle connection age, header read durations, and mismatches between requests and responses in logs.

Prevention and mitigation:

- Set conservative header and body read timeouts.
- Limit connections per source and globally.
- Cap connection lifetime and idle time.
- Reset all per-request state before reusing a connection.
- Ensure every component parses framing identically.
- Send `Connection: close` on responses that must not be reused.
- Handle GOAWAY and retries carefully, with idempotency keys for unsafe methods.

> [!important]+ Reused connections carry state forward
>
> A connection is not a fresh trust boundary for each request. Anything left in a buffer, a parser, or a cache can affect the next request on that connection.

Limitations include intermediaries. A proxy may close and reopen connections independently of the client, so end-to-end assumptions about reuse are unreliable.

## Practical Examples

These examples use localhost.

### Example 1: Reusing a connection with curl

```bash
curl -v http://127.0.0.1:8000/ http://127.0.0.1:8000/other -o /dev/null
```

Purpose: curl reuses one connection for multiple URLs on the same host. Verbose output shows a line about reusing an existing connection for the second URL.

Prerequisites: curl and a local server on port 8000 with both paths.

Expected output is illustrative: the first request opens a connection; the second reports `Re-using existing connection`.

Security implications: the server must treat the second request as independent even though the transport is shared.

Common errors: a 404 for the second path means the route is missing. Check the local server.

Verification: add a header to the first request and confirm the second request does not inherit it unless curl is configured to do so.

### Example 2: Connection pooling with requests

```python
import requests

with requests.Session() as session:
    for path in ("/", "/other", "/"):
        r = session.get(f"http://127.0.0.1:8000{path}", timeout=5)
        print(path, r.status_code, id(r.raw._connection))
```

Purpose: a `Session` reuses a connection pool. Printing the connection object identity shows whether the same connection was used. The underscore attribute is internal and for demonstration only.

Prerequisites: Python 3.11, requests, and a local server.

Expected output is illustrative: repeated connection identities for requests to the same host.

Security implications: a session also stores cookies, so it carries two kinds of state. Be deliberate about which client shares a session.

Common errors: the internal attribute may differ across requests library versions. Use it only in a lab.

Verification: compare with creating a fresh `requests.get` call each time.

### Example 3: Observing connection close behavior

```bash
curl -v -H "Connection: close" http://127.0.0.1:8000/ -o /dev/null
```

Purpose: this asks the server to close the connection after the response. Verbose output shows the connection being closed.

Prerequisites: curl and a local server.

Expected output is illustrative: the response includes `Connection: close` and curl reports the connection closing.

Security implications: closing connections limits state reuse and can help after a configuration change, at the cost of performance.

Verification: make two requests with this header and confirm no reuse message appears.

## Advanced Topics

HTTP/2 and HTTP/3 use one connection for many concurrent streams. Connection-level state now includes flow control windows and HPACK or QPACK compression context. A problem at the connection level can affect all streams. This is why servers limit streams per connection and reset compression state when appropriate. See [[HTTP-2]] and [[HTTP-3]].

Connection migration in QUIC changes the underlying address while keeping the same connection identity. This is useful for mobile users but complicates server state. Path validation tokens confirm that the new address is legitimate.

Happy Eyeballs is a client technique that tries IPv6 and IPv4 in parallel and uses whichever connects first. It improves user experience when one path is broken. It also creates extra connection attempts that servers and firewalls observe.

Trade-offs include latency and resource use. Long-lived connections save handshakes but occupy server memory. Short connections reduce state but increase handshake cost. Tuning depends on traffic patterns and threat model.

## Common Misconceptions

- Misconception: each request always opens a new connection. Correction: HTTP/1.1 reuses connections by default.
- Misconception: a reused connection is the same as a session. Correction: a connection is transport state; a session is application state. They are independent.
- Misconception: persistent connections create encryption. Correction: TLS does. A persistent plain HTTP connection is unencrypted.
- Misconception: closing the connection fixes response desynchronization. Correction: it limits reuse but does not fix a parser bug.

## Worked Scenario: Tuning Timeouts and Finding State Leaks

A lab server handles requests from a client that reuses connections. An engineer reviews the configuration after users report occasional responses that appear to belong to a previous request.

The first step is to inspect connection settings. The server allows an idle connection to remain open for a long time and has no maximum request count per connection. The engineer lowers the idle timeout and sets a maximum number of requests before the server closes the connection. This limits how long stale state can persist and forces periodic renegotiation of TLS settings.

The second step is to examine parser state. The application keeps a buffer for partial request bodies. When a request is rejected early, the buffer is not cleared. A later request on the same connection begins with leftover bytes, which the parser interprets as part of its headers. The engineer fixes the handler so the buffer is reset for every request, regardless of how the previous request ended.

The third step is slow-client behavior. The engineer opens a connection and sends headers one byte at a time. The server waits for completion until a header read timeout expires. The engineer records the timeout value and confirms it is short enough to prevent resource exhaustion but long enough for legitimate slow clients. A separate limit caps the number of half-open connections from one address.

The fourth step is proxy interaction. The front proxy keeps its own pool of connections to the origin. The engineer confirms that the proxy does not mix requests from different users on one origin connection without resetting state. A test sends a request with a custom header, followed by a request without it. The origin should not see the custom header on the second request.

The fifth step is GOAWAY handling for HTTP/2. When the server sends GOAWAY, the client retries unprocessed requests. The engineer confirms that unsafe methods are not retried blindly, because a retry could create a duplicate order. An idempotency key protects the specific endpoint that changes state.

The engineer records each configuration value and the observed behavior in a table. After the changes, the odd cross-request responses stop appearing. The important lesson is that persistence creates state across requests, and every piece of that state must be explicitly reset or bounded. A connection is a resource, not a fresh context.

## Connection Management Across the Stack

Connection state exists at several layers at once. The operating system tracks the TCP socket. The TLS layer tracks session keys and resumption state. The HTTP server tracks request parsing state and keep-alive counters. The application framework may track sessions and cookies. The client maintains a pool. Each layer has its own lifetime rules, and they do not have to agree.

This separation explains some confusing behavior. A client may close a connection while the server still believes it is open. A proxy may close its upstream connection while keeping the downstream one alive. A TLS session may be resumed on a new TCP connection. None of these events tells the application anything about user identity. The application should rely on its own session state, not on the transport.

Tuning is a balance. Short idle timeouts release resources quickly but cause more handshakes. Long timeouts improve speed for users who pause between requests but leave resources occupied. A maximum request count per connection forces periodic refresh, which helps when keys or policy change. A limit on half-open connections prevents slow-header attacks. Each value should be chosen from measured traffic and then verified with a lab test that reproduces the condition.

Connection reuse also affects testing. A fuzzer that sends thousands of malformed requests over one connection may desynchronize state in a way that a single-request test never shows. A good test harness resets the connection between cases and records which connection carried which case. When a defect appears only after several requests, that is evidence of state leaking across boundaries.

For HTTP/2 and HTTP/3, the unit of work is a stream rather than a whole request on a connection. Connection state now includes compression context and flow control windows. The same principle applies: anything shared across streams must be reset or bounded, and anything identity-related must be validated per stream rather than inherited from the connection.

## Keep-Alive Settings in Common Servers

Most servers expose three related settings: the idle timeout, the maximum requests per connection, and the header read timeout. The idle timeout controls how long an unused connection remains open. The request cap forces a fresh connection after a number of exchanges. The header read timeout bounds how long a client may take to send a complete header section.

A short idle timeout reduces resource use but can break clients that keep connections open for a long time between requests. A high request cap improves performance but increases the chance that stale state survives a bad request. A long header read timeout invites slow-header denial of service. There is no universal value; choose values from observed traffic and verify them with a lab client that deliberately behaves slowly.

Proxy chains need matching values. If the front proxy keeps an upstream connection open longer than the origin allows, the origin closes it first and the proxy must handle the error cleanly. If the proxy allows more requests per connection than the origin, the origin may close mid-stream. Align the settings or make each component tolerate the other's limits. Document the chosen values so a future change does not silently recreate a mismatch.

## Summary

Persistent connections keep a transport channel open for multiple requests, avoiding repeated handshakes. HTTP/1.1 uses persistence by default with clear framing rules. Clients maintain connection pools, while servers apply timeouts and limits. Security risks include slow-client denial of service, state contamination, response desynchronization, and retry issues after GOAWAY. Reset state per request, align parsers, and tune timeouts and connection caps. The next note explains multiplexing, which carries many exchanges concurrently on one connection.

## References

- [HTTP Semantics — Connection management](https://www.rfc-editor.org/rfc/rfc9110#section-9.2) — R. Fielding et al., RFC 9110 section 9.2 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — M. Thomson and C. Benfield, Editors, RFC 9113 — RFC Editor. Accessed 2026-11-26.
- [OWASP Denial of Service Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
- [MDN Web Docs: Connection management in HTTP/1.x](https://developer.mozilla.org/en-US/docs/Web/HTTP/Connection_management_in_HTTP_1.x) — Mozilla. Accessed 2026-11-26.
