---
title: Browser Request Journey
aliases:
  - Full Browser Request Journey
  - DNS to Response Journey
tags:
  - web-security
  - web-fundamentals
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Request Journey

> [!info]+ Key idea
>
> Loading a web page is a chain of operations: URL parsing, DNS resolution, a TCP handshake, a TLS handshake, an HTTP request, processing by edge and application servers, a database query, response generation, and browser parsing and rendering. Every arrow in the chain is a trust boundary where an attacker can observe, block, or modify data.

## Why the Whole Journey Matters

A security engineer who studies only HTTP misses half of the attack surface. Before the first request line is written, the browser has already resolved a name, opened a connection, and negotiated encryption. After the response arrives, the browser parses markup, fetches more resources, and runs script. Each stage has its own protocols, its own failure modes, and its own defenses.

This note traces one request from the moment a user presses Enter to the moment pixels appear on screen. It connects the earlier notes in this chapter into a single story. Related details live in [[DNS-Resolution]], [[TCP-and-TLS-Connection]], [[HTTP-Request-Structure]], [[HTTP-Response-Structure]], and [[Browser-Architecture]].

> [!note]+ The chain is often longer in practice
>
> Real pages load dozens of subresources: images, stylesheets, scripts, fonts, and data calls. Each subresource may repeat parts of the journey. A browser also opens several connections in parallel. This note follows one main request for clarity.

## The Complete Sequence Diagram

The diagram below shows the full journey from DNS to response. It includes the edge layer, the origin servers, and the browser's rendering step.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant D as DNS resolver
    participant E as CDN and proxy
    participant L as Load balancer
    participant S as Web and app server
    participant DB as Database

    U->>B: Type URL and press Enter
    B->>B: Parse URL check HSTS and local cache
    B->>D: Recursive query for hostname
    D->>D: Ask root TLD and authoritative servers
    D->>B: Return IP address with TTL
    B->>E: TCP SYN to port 443
    E->>B: TCP SYN ACK
    B->>E: TCP ACK
    B->>E: TLS ClientHello with key share and SNI
    E->>B: TLS ServerHello with key share
    E->>B: Certificate chain and CertificateVerify and Finished
    B->>E: TLS Finished
    B->>E: HTTP GET with Host Cookie and Accept headers
    E->>E: WAF check and cache lookup
    E->>L: Forward request on cache miss
    L->>S: Forward to selected application server
    S->>S: Route and run auth and authz middleware
    S->>DB: Parameterized query
    DB->>S: Rows
    S->>E: HTTP response with status headers and body
    E->>E: Store cached copy if rules allow
    E->>B: HTTP response through encrypted channel
    B->>B: Parse HTML build DOM and CSSOM
    B->>B: Fetch subresources and execute scripts
    B->>U: Rendered page
```

The diagram shows fourteen distinct steps. The first four resolve the name. The next five build a secure transport. The middle steps carry the request through edge and application layers to the database. The final steps return the response and render it. An attack at any step can change the outcome.

## Stage 1: URL Parsing and Pre-Connection Checks

The user types a Uniform Resource Locator (URL), such as `https://www.example.test/products?id=7`. The browser parses it into parts: the scheme (https), the host (www.example.test), an implicit port (443), the path (/products), and the query string (id=7).

Before any network traffic, the browser applies local rules. HTTP Strict Transport Security (HSTS) may force HTTPS even if the user typed http. The browser checks its own DNS cache and HTTP cache. It may also use preconnect hints from a previously visited page, opening connections early. See [[HSTS]] and [[HTTP-Caching-and-Conditional-Requests]].

Security relevance: a mistake in URL parsing can send a request to the wrong host. Confusion between the userinfo part of a URL and the host is a common source of phishing tricks. For example, `https://trusted.test@evil.test/` connects to evil.test, not trusted.test. Browsers now warn about or strip such patterns, but similar confusion appears in server-side URL parsers.

## Stage 2: DNS Resolution

The browser asks the operating system resolver to map the hostname to an address. The resolver may already have the answer cached. If not, it walks the DNS hierarchy from root servers to top-level domain servers to authoritative servers. It returns an IP address with a time to live (TTL). See [[DNS-Resolution]].

Security relevance: an attacker who can spoof DNS replies can send the browser to a malicious address. DNS Security Extensions (DNSSEC) and encrypted DNS transports reduce this risk. DNS rebinding can make a hostname resolve first to a public address and later to a private one, which undermines origin-based security checks.

## Stage 3: TCP Connection

The browser opens a Transmission Control Protocol (TCP) connection to the resolved address on port 443. It sends a synchronize (SYN) segment, receives a synchronize-acknowledge (SYN-ACK), and replies with an acknowledgment (ACK). This three-way handshake establishes initial sequence numbers and connection state.

Security relevance: SYN floods target this stage. Sequence number predictability can allow injected resets. Modern systems use randomized sequence numbers and SYN cookies. The connection is reliable but not private; anyone on the path can observe it.

## Stage 4: TLS Handshake

Because the scheme is https, the browser performs a Transport Layer Security (TLS) handshake. In TLS 1.3, the client sends a ClientHello with supported versions, cipher suites, a key share, and the Server Name Indication (SNI) extension naming the host. The server replies with a ServerHello and its key share. Both sides derive a shared secret. The server sends its certificate chain, a CertificateVerify message, and a Finished message. The client validates the chain and hostname, then sends its own Finished message. Application data can then be encrypted. See [[TCP-and-TLS-Connection]].

Security relevance: this is where server identity is established. If certificate validation is broken, a man-in-the-middle attack succeeds. The current TLS 1.3 specification is RFC 9846 from July 2026, which obsoletes the original RFC 8446. Downgrade protection markers prevent forcing older versions. Early data, called 0-RTT, reduces latency but can be replayed.

## Stage 5: The HTTP Request

The browser builds an HTTP request. A simplified request looks like this. The values are illustrative, not captured traffic.

```http
GET /products?id=7 HTTP/1.1
Host: www.example.test
User-Agent: LabBrowser/1.0
Accept: text/html,application/xhtml+xml
Accept-Encoding: gzip, br
Cookie: session=lab-session-id
Referer: https://www.example.test/
```

The request line names the method, target, and version. The `Host` header lets one server host many sites. `Accept` and `Accept-Encoding` describe what the client can handle. `Cookie` carries the session identifier that identifies the user. `Referer` names the page that led to this request. See [[HTTP-Request-Structure]] and [[HTTP-Headers]].

Security relevance: every header is data supplied or influenced by the client. The server must not trust the `Referer` for security decisions without checks, must not reflect untrusted headers into pages without encoding, and must not build absolute URLs from an unvalidated Host value.

## Stage 6: Edge Processing

The request reaches a content delivery network or reverse proxy at the edge. The edge terminates TLS, applies web application firewall rules, checks rate limits, and looks for a cached response. If the response is cached and fresh, the edge answers without contacting the origin. If not, it forwards the request. See [[Content-Delivery-Networks]] and [[Reverse-Proxies]].

Security relevance: the edge can read every message because it terminates TLS. Forwarding headers such as `X-Forwarded-For` and `X-Forwarded-Proto` must be overwritten, not appended to client values. Ambiguity between edge and origin about request boundaries can enable request smuggling. See [[HTTP-Proxy-Behavior]].

## Stage 7: Load Balancing and Routing

A load balancer selects a healthy application server. It may use round robin, least connections, or a hash of the client address. It forwards the request to a reverse proxy or directly to the application. See [[Load-Balancers]].

Security relevance: a compromised or misconfigured balancer can route traffic to the wrong backend. Sticky sessions can let an attacker target a specific instance. Health endpoints should be minimal and private.

## Stage 8: Application Processing

The application server runs middleware and handlers. Authentication middleware identifies the user from the session cookie or token. Authorization middleware checks whether the user may access the requested object. Validation rejects malformed input. The router selects a handler, which calls a service and then the data access layer. See [[Application-Server-Architecture]] and [[Middleware-and-Routing]].

Security relevance: this is the most important trust boundary. The application must treat all request data as untrusted, enforce authorization on every request, use parameterized queries, and encode output for its context. A hidden button in the interface is not an access control.

## Stage 9: Database Query

The data access layer builds a query. A safe implementation uses placeholders so user values remain data rather than code. The database returns rows to the application.

Security relevance: string concatenation in a query creates SQL injection. Least-privilege database accounts limit the damage if a flaw exists. Sensitive fields should not be selected unless needed.

## Stage 10: Response Generation and Return

The application builds a response with a status line, headers, and a body. A simplified response follows. Values are illustrative.

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Cache-Control: no-store
Set-Cookie: session=lab-session-id; HttpOnly; Secure; SameSite=Lax
X-Content-Type-Options: nosniff
Content-Length: 84

<!doctype html><html><body><h1>Products</h1></body></html>
```

The `Cache-Control: no-store` header prevents shared caches from storing a personalized page. The `Set-Cookie` attributes protect the session cookie from JavaScript, restrict it to HTTPS, and limit cross-site sending. `X-Content-Type-Options` prevents content type guessing. The response travels back through the proxy, the load balancer, and the edge, which may add headers or compress the body. See [[HTTP-Response-Structure]], [[HTTP-Status-Codes]], and [[Cookies-and-Sessions-HTTP]].

## Stage 11: Browser Parsing and Rendering

The browser receives the response, checks the status code, and parses the HTML into a Document Object Model (DOM). It parses stylesheets into the CSS Object Model (CSSOM), combines them into a render tree, computes layout, paints layers, and composites them. It discovers subresources such as images and scripts and fetches them, often repeating the journey. JavaScript can change the DOM during and after parsing. See [[Browser-Rendering-Pipeline]], [[HTML-Parsing-and-DOM]], and [[JavaScript-Execution]].

Security relevance: untrusted data written into the DOM through dangerous sinks produces cross-site scripting. A Content Security Policy limits which scripts can run. The Same-Origin Policy limits what a script from one site can read from another. See [[Same-Origin-Policy-Overview]] and [[Content-Security-Policy-Overview]].

## Security Analysis of the Whole Chain

Attacks can target any link in the chain. The table below maps each stage to a representative threat and its main control.

| Stage | Representative threat | Main control |
|---|---|---|
| URL parsing | Host confusion in crafted URLs | Correct parser and user warning |
| DNS | Cache poisoning and rebinding | DNSSEC, validated resolvers, origin checks |
| TCP | SYN flood and reset injection | SYN cookies, rate limits, randomization |
| TLS | Man-in-the-middle and downgrade | Certificate validation, modern versions, HSTS |
| HTTP request | Header injection and smuggling | Strict parsing and header sanitizing |
| Edge | Cache poisoning and forged headers | Overwrite headers, correct cache keys |
| Load balancing |Backend targeting via sticky sessions | Shared session state and redundancy |
| Application | Broken access control and injection | Authorization per request, parameterized queries |
| Database | Over-privileged access | Least privilege and query separation |
| Response | XSS and private data caching | Output encoding and no-store headers |
| Rendering | DOM XSS and malicious scripts | Safe DOM APIs and Content Security Policy |

Prerequisites for a full-chain attack vary. A passive observer can see DNS queries, connection timing, and destination addresses even when TLS is correct. An active attacker needs a network position. An application attacker needs only an endpoint and crafted input.

Impact ranges from privacy loss to account takeover and server compromise. Detection requires correlating signals across layers: resolver logs, TLS handshake failures, proxy logs, application authorization decisions, and browser security reports.

Prevention is layered. No single control protects the whole journey. Encryption protects transport, DNSSEC protects name data, application code protects data and decisions, and browser policies limit what malicious content can do.

> [!important]+ Trust no hop by position alone
>
> An internal request is not automatically authorized. A request that passed a WAF is not automatically safe. A response from your own API is not automatically trustworthy. Validate at each boundary.

Limitations include visibility. Encrypted traffic hides content from network defenders, and browser-side events are hard to observe from the server. This is why both server logging and browser reporting are useful.

## Practical Examples

These examples observe a request without attacking any system.

### Example 1: Tracing the transport and headers with curl

```bash
curl -v -I https://www.example.com/ -o /dev/null
```

Purpose: `-v` prints verbose detail including name resolution, connection setup, TLS version, and the request and response headers. `-I` sends a HEAD request. `-o /dev/null` discards the body.

Prerequisites: curl with TLS support and network access to a site you are allowed to query.

Expected output is illustrative: lines showing "Trying" with an address, "Connected", "TLSv1.3", then the request and response headers.

Security implications: this output reveals the destination address and certificate details. Attackers perform the same reconnaissance, so operators should minimize version banners.

Common errors: a certificate verification failure means the chain or hostname is wrong. Do not bypass it with `-k` outside a controlled lab.

Verification: add `--write-out 'ip=%{remote_ip} time=%{time_total}\n'` to print the resolved address and total time.

### Example 2: Measuring stages with Python requests

```python
import requests

url = "https://www.example.com/"
r = requests.get(url, timeout=10)

print("Status:", r.status_code)
print("Protocol version in history:", [h.reason for h in r.history])
print("Server:", r.headers.get("Server", "not set"))
print("Cache-Control:", r.headers.get("Cache-Control", "not set"))
```

Purpose: the script fetches a page and prints the status, any redirect reasons from `r.history`, and two headers. `r.history` records redirects that were followed.

Prerequisites: Python 3.11, requests, and network access.

Expected output is illustrative: `Status: 200`, an empty history list, and header values.

Security implications: every redirect is a new trust decision. Check that redirects do not downgrade HTTPS or send credentials to another origin. See [[HTTP-Redirects]].

Common errors: a `Timeout` means the server did not respond in time. An `SSLError` means certificate validation failed.

Verification: set `allow_redirects=False` and inspect the Location header of each response.

### Example 3: Observing the local journey with a lab server

```bash
python -m http.server 8000 --bind 127.0.0.1
curl -v http://127.0.0.1:8000/
```

Purpose: this starts a local server and makes a request to it with verbose output. The DNS stage is skipped because the address is numeric, but the TCP and HTTP stages are visible.

Prerequisites: Python 3.11 and curl.

Expected output is illustrative: a connection to 127.0.0.1 port 8000, a GET request, and a 200 response.

Security implications: binding to loopback keeps the lab isolated. Never expose the test server to a shared network.

Verification: stop the server with Ctrl+C and confirm the connection is refused.

## Advanced Topics

Browsers optimize the journey. Speculative DNS resolution pre-resolves hosts likely to be visited. Preconnect opens TCP and TLS connections early. Happy Eyeballs tries IPv6 and IPv4 in parallel and uses whichever connects first. These optimizations improve speed but create extra connections that defenders may see.

TLS 1.3 early data sends application bytes in the first flight. It reduces latency but permits replay. Servers should accept it only for safe methods. Session resumption similarly shortens the handshake but must be implemented carefully.

Content delivery networks can terminate TLS close to the user and keep a long-lived connection to the origin. This changes where latency occurs and where decryption happens. Mutual TLS between edge and origin protects that internal hop.

Research on privacy focuses on the metadata that remains visible: destination addresses, timing, and traffic volume. Encrypted client hello is an extension that hides the Server Name Indication from observers. It improves privacy but complicates enterprise filtering.

Trade-offs include speed versus visibility and control. Each optimization reduces latency but can make security monitoring harder.

## Common Misconceptions

- Misconception: HTTPS starts at the DNS lookup. Correction: DNS usually happens first and is not protected by HTTPS unless encrypted DNS is used.
- Misconception: one page load equals one connection. Correction: browsers open multiple connections and reuse them for many requests.
- Misconception: the response is safe because it came from your own server. Correction: it may contain attacker-supplied data that must be encoded.
- Misconception: rendering happens after all data arrives. Correction: browsers render progressively and run scripts that can change the page.

## Summary

The browser request journey links URL parsing, DNS resolution, a TCP three-way handshake, a TLS handshake, an HTTP request, edge and load balancer processing, application logic, a database query, response generation, and browser rendering. Each stage is a trust boundary with its own threats and controls. Defenders must secure the whole chain: validated names, modern TLS, strict parsers, overwritten forwarding headers, per-request authorization, safe queries, output encoding, and browser policies. The next note begins the HTTP Protocol Internals group with the history and versions of HTTP.

## References

- [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — R. Fielding et al., RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [TCP Specification](https://www.rfc-editor.org/rfc/rfc9293) — RFC 9293 — RFC Editor. Accessed 2026-11-26.
- [The TLS Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — RFC 9846 — RFC Editor, July 2026. Accessed 2026-11-26.
- [Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — P. Mockapetris, RFC 1034 — RFC Editor. Accessed 2026-11-26.
- [MDN Web Docs: How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/How_browsers_work) — Mozilla. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
