---
title: HTTP Proxy Behavior
aliases:
  - Proxy HTTP Behavior
  - Intermediary Message Handling
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Proxy Behavior

> [!info]+ Key idea
>
> A proxy is an intermediary that forwards HTTP messages. It may add or remove headers, cache responses, terminate TLS, reuse connections, and rewrite requests. Each modification changes what the receiving component sees. Security depends on knowing exactly what the proxy changes and on preventing clients from controlling those changes.

## What an HTTP Proxy Does

A proxy receives a message from one party and forwards it to another. It acts as both a server to the client and a client to the destination. Because it sees the full message, it can inspect, filter, cache, and modify traffic. See [[Forward-Proxies]] and [[Reverse-Proxies]].

Proxies are categorized by whom they represent:

- A forward proxy represents clients. The browser is configured to use it.
- A reverse proxy represents servers. Clients reach it as if it were the origin.
- A transparent proxy intercepts traffic without client configuration.
- An intercepting proxy is used in security testing to view and modify messages, typically with a trusted certificate.

## Message Modifications

A proxy commonly performs the following actions:

1. Removes hop-by-hop headers such as `Connection` and `Proxy-Connection`.
2. Adds `Via` to record that it handled the message.
3. Adds or overwrites forwarding headers such as `X-Forwarded-For` and `X-Forwarded-Proto`.
4. Terminates TLS and starts a new connection to the next hop.
5. Rewrites paths, hosts, or schemes according to configuration.
6. Caches responses when headers permit.
7. Reuses connections to reduce latency.
8. Applies policy such as access control, rate limits, and WAF rules.

```mermaid
flowchart TD
    C["Incoming message"] --> A["Validate and parse"]
    A --> B["Remove hop-by-hop headers"]
    B --> D["Add Via and forwarding headers"]
    D --> E{"Policy allowed?"}
    E -->|No| X["Block or return error"]
    E -->|Yes| F["Cache lookup or forward"]
    F --> G["Rewrite TLS and send upstream"]
    G --> H["Process response and add headers"]
    H --> C
```

## Forwarding Headers

`Via` lists proxies in order. `Forwarded` is a standardized header defined in RFC 7239 that records the original address, host, and protocol. Older headers such as `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` remain common. See [[HTTP-Headers]].

> [!important]+ Overwrite, do not append
>
> If a proxy appends the client address to a client-supplied `X-Forwarded-For` value, the attacker controls part of the value. The application may then read the attacker's value for access control. A safe proxy replaces the header entirely.

### CONNECT Behavior

For HTTPS through a forward proxy, the client sends a CONNECT request naming the target host and port. The proxy opens a TCP connection and relays bytes. The proxy cannot read the HTTP messages inside the tunnel unless it performs TLS interception with a trusted certificate. See [[Forward-Proxies]] and [[HTTP-Methods]].

### TLS Termination

A reverse proxy often terminates TLS. The client encrypts traffic to the proxy, and the proxy forwards plain HTTP to the backend, or starts a new TLS connection. This creates a decryption point where headers can be changed. Treat that point as part of the trusted computing base. Mutual TLS between proxy and backend authenticates both sides. See [[TCP-and-TLS-Connection]].

## Security Analysis

Proxy behavior introduces several risks.

Threats and root causes:

- Forwarded header spoofing. If a client-supplied forwarding header survives, applications may make wrong decisions about identity, scheme, or address.
- Request smuggling. A proxy and origin that parse framing differently enable smuggling. See [[HTTP-Request-Smuggling-Concepts]].
- Cache poisoning. A proxy that caches a response influenced by a header not included in the cache key may serve it to other users. See [[HTTP-Caching-and-Conditional-Requests]].
- Log poisoning. If a proxy logs unescaped header values, an attacker can inject false log entries.
- Man-in-the-middle interception. A proxy with a trusted certificate authority can read and change HTTPS traffic. If that CA is compromised, all intercepted clients are at risk.
- Open proxy abuse. A proxy reachable by anyone can be used to hide attacks or reach internal services.
- Header stripping surprises. A proxy may remove security headers or add conflicting ones. Test the deployed path.
- Protocol translation errors. Converting HTTP/2 to HTTP/1.1 can create ambiguous headers. See [[HTTP-2]].

Prerequisites for spoofing are minimal. Smuggling needs parser disagreement. Interception needs a trusted certificate. Open proxy abuse needs network reachability.

Impact includes access control bypass, credential theft, data disclosure, and outages.

Detection includes inspecting headers at each hop, comparing logs, alerting on duplicate forwarding headers, and testing cache behavior with varied inputs.

Prevention and mitigation:

- Overwrite forwarding headers at every trusted proxy and reject them from untrusted clients.
- Ensure proxy and origin parse messages identically.
- Include all influential headers in cache keys or disable caching for dynamic responses.
- Escape values before writing them to logs.
- Restrict proxy access and limit CONNECT destinations.
- Protect interception certificate authorities and use narrow scopes.
- Test security headers after they pass through the proxy.
- Patch proxy software and review configuration changes.

> [!warning]+ A proxy sees more than the application
>
> Anything the proxy adds can be trusted by the application only if the proxy controls it fully. Anything the client supplies remains untrusted, even if it looks like a proxy header.

Limitations include encrypted transports that resist inspection, such as QUIC in HTTP/3. Proxies may block or pass them without deep visibility. See [[HTTP-3]].

## Practical Examples

These examples use a local proxy on localhost.

### Example 1: Sending a request through a proxy with curl

```bash
curl -x http://127.0.0.1:8888 \
  -H "X-Forwarded-For: 203.0.113.9" \
  -s -D - -o /dev/null http://127.0.0.1:8000/whoami
```

Purpose: `-x` selects the proxy. The crafted forwarding header tests whether the proxy overwrites client values.

Prerequisites: a local forward proxy on port 8888 and a backend on port 8000 that echoes headers.

Expected output is illustrative: the echoed value should be the real client address, not 203.0.113.9, after correct configuration.

Security implications: if the forged value survives, IP-based controls and logs are unreliable.

Verification: call the backend directly and through the proxy, then compare.

### Example 2: Using Python requests with a proxy

```python
import requests

proxies = {"http": "http://127.0.0.1:8888"}
r = requests.get(
    "http://127.0.0.1:8000/whoami",
    headers={"X-Forwarded-For": "203.0.113.9"},
    proxies=proxies,
    timeout=5,
)
print("Status:", r.status_code)
print("Body:", r.text[:200])
```

Purpose: the `proxies` dictionary routes the request through the local proxy. The body shows what headers the backend received.

Prerequisites: Python 3.11, requests, the local proxy, and backend.

Expected output is illustrative: a 200 status and a body showing the overwritten address.

Security implications: do not rely on environment variables for proxy settings in sensitive automation. Attackers who control the environment can redirect traffic.

Common errors: a `ProxyError` means the proxy is unreachable.

Verification: remove the `proxies` argument and compare the echoed header.

### Example 3: Inspecting Via and Forwarded

```python
import requests

r = requests.get("http://127.0.0.1:8080/", timeout=5)
for name in ("Via", "Forwarded", "X-Forwarded-For", "X-Forwarded-Proto"):
    print(name, "=", r.headers.get(name, "not set"))
```

Purpose: this checks the response for headers added by a reverse proxy. Some proxies add these to responses; most add them only to requests. The script shows what is visible from the client.

Prerequisites: Python 3.11, requests, and a local reverse proxy on port 8080.

Expected output is illustrative: `Via = not set` for a simple proxy that does not add it to responses.

Security implications: a client that can set these headers to a backend is a risk. Verify behavior at the origin, not from the client response.

Verification: have the backend echo the headers it received and compare.

## Advanced Topics

Proxy chains pass traffic through several proxies. Each hop may add a Via entry and may or may not overwrite forwarding headers. Only the last trusted proxy should be authoritative. Applications behind a chain need to know which hop is trustworthy, often configured as a trusted proxy count. Misconfiguring this count is a common source of spoofing.

Intercepting proxies used in testing install a certificate authority in the browser. The proxy issues certificates for each visited site. This lets the tester read HTTPS messages. Use an isolated lab profile and remove the certificate when finished. See [[Certificate-Authorities-and-Chains]].

Protocol translation is a major source of bugs. A gateway accepting HTTP/2 from clients may forward HTTP/1.1 to an origin. It must map pseudo-headers correctly and avoid creating conflicting framing headers. See [[HTTP-Multiplexing]].

Zero trust proxies enforce identity for every request regardless of network location. They often combine mutual TLS, token validation, and policy. This reduces reliance on network position but increases dependence on correct identity checks.

## Common Misconceptions

- Misconception: a proxy always improves security. Correction: a misconfigured proxy can create new attack paths.
- Misconception: X-Forwarded-For is authoritative. Correction: only if a trusted proxy overwrites it.
- Misconception: HTTPS hides traffic from a reverse proxy. Correction: a terminating proxy sees plaintext.
- Misconception: Via proves the path is safe. Correction: it records hops; it does not validate them.

## Worked Scenario: Mapping Header Changes at Every Hop

An engineer maps a lab path that includes a client, a forward proxy, a reverse proxy, and an origin. The goal is to know exactly what each hop changes.

The engineer begins with a request containing several headers: a custom client header, a forged forwarding header, a hop-by-hop Connection header, and a Cookie header. At the forward proxy, the Connection header is removed and a Via entry is added. The forged forwarding header survives because this proxy is configured to append. At the reverse proxy, the forwarding header is overwritten with the address of the forward proxy, and a second Via entry is added. At the origin, the value is the reverse proxy's view of the client, not the attacker's forged value. The engineer records this chain to show why the last trusted proxy is authoritative.

The engineer then examines response headers. The origin sets a Server header with a precise version and a Content Security Policy. The reverse proxy replaces the Server value with a generic string but accidentally strips the Content Security Policy during a rewrite. The client receives no policy. The engineer fixes the rewrite rule and repeats the capture. This is a common failure that application-only testing cannot detect.

Next the engineer tests caching. A response is stored by the reverse proxy. A second user receives it. The engineer checks the cache key and finds that a custom header affecting the response is not in Vary. The header is added to Vary and the cache is purged.

The engineer then tests CONNECT through the forward proxy. A request to port 443 succeeds and the proxy cannot read the tunneled traffic. A request to port 8080 is rejected by policy. The engineer confirms that a trusted certificate exists only in a lab profile and that removing it restores normal certificate warnings.

Finally the engineer writes a hop map showing added, removed, and preserved headers for both directions. This map is attached to the deployment documentation. When a proxy is upgraded, the same captures are repeated and differences are reviewed before release. The scenario shows that proxy behavior is measurable and that measurement is the only reliable way to know what a complex chain actually does.

## Proxy Behavior in Modern Protocols

HTTP/2 and HTTP/3 change what a proxy can see and do. A TLS-terminating proxy still sees plaintext after decryption, but the message is a set of frames rather than lines of text. Forwarding information that was a header in HTTP/1.1 becomes a pseudo-header field in HTTP/2. A proxy that copies these fields into an HTTP/1.1 upstream request must map them carefully. Mistakes create host confusion or duplicate headers.

Connection reuse changes too. In HTTP/1.1, a proxy multiplexes requests from several users across a pool of connections. In HTTP/2, one connection carries many streams, each with its own identity. The proxy must keep stream state separate and must not attach a header from one stream to another. A compression context shared across streams adds more shared state. Bugs here are confidentiality issues, not just correctness issues.

QUIC makes proxying harder because the transport is encrypted and connection identifiers are not the same as TCP sockets. A reverse proxy for HTTP/3 terminates QUIC at the edge and starts a new connection to the origin. A forward proxy may be unable to inspect QUIC traffic at all unless the client cooperates. Networks that rely on transparent interception lose visibility when clients switch to QUIC. Security teams should decide whether that visibility is required and configure clients accordingly.

Testing must cover the protocols the deployment actually supports. A proxy may be well tested for HTTP/1.1 and poorly understood for HTTP/2. Run the same header map exercise for each version. Compare what the origin receives. Check that forwarding headers are overwritten in both cases and that framing remains unambiguous. Where translation happens, inspect both sides of the gateway with frame-aware tools.

Document the proxy's behavior as a short table: protocols accepted, protocols forwarded, headers added, headers removed, and caching rules. This table becomes the reference for future changes and for incident response. A proxy is a policy enforcement point only when its behavior is known and tested.

## Proxy Logs as Security Evidence

Proxy logs often contain the most complete record of web traffic in an organization. They show client addresses, destinations, methods, paths, statuses, and timing. This makes them valuable during an incident and sensitive in their own right. A URL may contain a reset token or a personal identifier, so logs should be redacted and access to them restricted. Retention should be long enough for investigation and short enough to limit exposure.

For smuggling investigations, ordinary logs may be insufficient. Record framing headers and the selected backend, because a disagreement between front-end and back-end request counts is the key signal. Include a correlation identifier when possible. If the front end and origin disagree about how many requests occurred, that discrepancy is evidence of desynchronization even if no single log line looks malicious.

For cache incidents, log cache hits and misses with the key used. A hit on a path that should never be cached indicates a rule problem. For authentication incidents, log the status and the route but not the credential. Repeated 401 events across many accounts point to credential attacks; repeated 403 events on one object point to access control probing.

Log integrity matters too. An attacker who gains access to the proxy may try to erase evidence. Forward logs to a separate system with restricted write permissions. A local log that can be edited by the same account that runs the proxy is weak evidence. These practices turn a proxy from a blind forwarding box into a source of trustworthy security signal.

## Summary

HTTP proxies modify messages by removing hop-by-hop headers, adding forwarding headers, caching, terminating TLS, and rewriting requests. These changes must be controlled and predictable. Key risks are header spoofing, smuggling, cache poisoning, log injection, interception abuse, and translation errors. Overwrite forwarding headers, align parsers, protect interception keys, and test the full path. The next note introduces curl, a practical tool for observing and crafting HTTP requests.

## References

- [Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239) — A. Petersson and M. Nilsson, RFC 7239 — RFC Editor. Accessed 2026-11-26.
- [HTTP Semantics — Via](https://www.rfc-editor.org/rfc/rfc9110#section-7.6.3) — RFC 9110 — RFC Editor. Accessed 2026-11-26.
- [Squid documentation](http://www.squid-cache.org/Doc/) — The Squid Software Foundation. Accessed 2026-11-26.
- [nginx reverse proxy documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — NGINX and F5. Accessed 2026-11-26.
- [OWASP: HTTP Request Smuggling](https://owasp.org/www-community/attacks/HTTP_Request_Smuggling) — OWASP. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Requests documentation](https://requests.readthedocs.io/en/latest/) — Kenneth Reitz and contributors. Accessed 2026-11-26.
