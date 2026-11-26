---
title: Reverse Proxies
aliases:
  - Reverse Proxy
  - Server-Side Proxy
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Reverse Proxies

> [!info]+ Key idea
>
> A reverse proxy sits in front of one or more web servers and accepts requests on their behalf. It can terminate TLS, balance load, cache content, hide internal topology, and enforce policy. Security depends on controlling the headers it adds and on keeping the proxy and the origin server in agreement about how HTTP messages are parsed.

## What a Reverse Proxy Is

A proxy is an intermediary that forwards requests between two parties. A reverse proxy is a proxy that represents servers rather than clients. It sits in front of a web server or a group of application servers and receives incoming requests from the Internet. It then forwards those requests to a backend server and returns the backend's response to the client.

From the client's point of view, the reverse proxy is the server. The client does not know that a backend exists. This hiding of internal structure is called topology hiding. It is useful for security because an attacker cannot address a backend directly.

> [!note]+ Reverse proxy versus forward proxy
>
> A forward proxy represents clients and is configured in the client or browser. A reverse proxy represents servers and is configured at the server side. The two directions are compared in [[Forward-Proxies]].

Common reverse proxy products include nginx, HAProxy, Envoy, and cloud services such as content delivery networks and application gateways. Many load balancers include reverse proxy features. See [[Load-Balancers]] and [[Content-Delivery-Networks]].

## History and Evolution

Reverse proxies appeared when websites outgrew a single server. Operators needed a way to spread traffic across several machines without changing the public address. A reverse proxy provided one address and distributed requests behind it.

The role expanded over time. TLS termination moved to the proxy so that backend servers did not handle certificates. Caching and compression were added to reduce backend work. Access control and web application firewall (WAF) features were added to create a single enforcement point. In microservice architectures, a reverse proxy often becomes an API gateway that handles routing, authentication, and rate limits for many services.

## Architecture and Request Flow

The diagram shows a typical deployment with a reverse proxy in front of two application servers.

```mermaid
flowchart TD
    C["Internet client"] --> T["TLS termination at reverse proxy"]
    T --> P["Policy checks and WAF"]
    P --> H["Header rewrite and routing"]
    H --> A1["Application server one"]
    H --> A2["Application server two"]
    A1 --> R["Response filter and cache"]
    A2 --> R
    R --> C
```

The client connects to the reverse proxy using HTTPS. The proxy terminates TLS, meaning it decrypts the traffic. It then applies policy checks such as rate limiting and WAF rules. It rewrites headers and routes the request to one of the backend servers. The response passes back through a filter that may compress it or add headers before it is returned to the client.

### Functions of a Reverse Proxy

- TLS termination: the proxy handles certificates and decryption. Backends receive plain HTTP on a protected internal network.
- Load balancing: the proxy distributes requests across healthy backends using a chosen algorithm.
- Caching: the proxy stores responses and answers repeated requests without contacting the backend.
- Compression: the proxy compresses responses to reduce transfer size. See [[HTTP-Compression]].
- Header manipulation: the proxy adds, removes, or rewrites headers. It commonly adds `X-Forwarded-For`, `X-Forwarded-Proto`, and `Via`.
- Path rewriting: the proxy changes the URL path before forwarding. This lets a public path map to a different internal path.
- Authentication: the proxy can require a client certificate or check a token before forwarding.
- Rate limiting and WAF: the proxy blocks abusive traffic and common attack patterns.
- Topology hiding: internal addresses and server names are not exposed to clients.

### Forwarding Headers

Because the proxy changes the apparent source of a request, it uses headers to preserve information about the original client.

- `X-Forwarded-For` lists the IP addresses of clients and proxies along the path. The leftmost value is the original client in the usual convention.
- `X-Forwarded-Proto` records the original scheme, such as https, so the backend knows the client used TLS even if the hop to the backend is plain HTTP.
- `X-Forwarded-Host` records the original Host header value.
- `Via` records each proxy that handled the message.
- `Forwarded` is a standardized header that combines this information. It is defined in RFC 7239. See RFC 7239 in the References.

These headers are only trustworthy if the proxy overwrites them. If a proxy appends to a client-supplied `X-Forwarded-For` value without stripping the original, an attacker can choose the value that the backend reads. This affects access controls based on IP address and the accuracy of logs.

## Security Analysis

A reverse proxy adds a powerful control point, but it also introduces new risks.

Threats and root causes:

- Header spoofing. If the proxy trusts client-supplied forwarding headers, the backend can be misled about the client address or scheme. This can bypass IP-based access control and cause incorrect redirects.
- Host header injection. If the proxy or backend builds absolute URLs from the Host header without validation, an attacker can poison links or password reset messages. See the open redirect and host header notes in the Common Vulnerabilities chapter.
- Request smuggling. If the proxy and the backend disagree about request boundaries, an attacker can send a message that the proxy sees as one request and the backend sees as two. Ambiguous `Content-Length` and `Transfer-Encoding` headers are the usual trigger. See [[HTTP-Request-Smuggling-Concepts]].
- Plaintext backend segment. After TLS termination, traffic between proxy and backend may be unencrypted. Anyone with access to that network segment can read or modify it.
- Over-privileged proxy. A proxy with broad rewrite rules can accidentally expose internal paths or administrative endpoints.
- Cache poisoning. If the proxy caches a response that includes attacker-controlled input, other users receive it. See [[HTTP-Caching-and-Conditional-Requests]].

Prerequisites for header spoofing are minimal; the attacker only controls request headers. Smuggling requires a chain with different parsers or configurations. Access to the internal network is needed to exploit a plaintext backend segment.

Impact includes bypassed access controls, stolen sessions, poisoned caches, and data disclosure. Detection includes monitoring for duplicate or conflicting forwarding headers, requests with both `Content-Length` and `Transfer-Encoding`, and unusual Host values.

Prevention and mitigation:

- Configure the proxy to overwrite forwarding headers on every request, removing client-supplied values.
- Keep proxy and backend HTTP parsing aligned. Reject requests with conflicting framing headers at the edge.
- Use TLS or mutual TLS between proxy and backend when they are not on a trusted isolated network.
- Validate the Host header against an allowlist at the edge.
- Restrict rewrite rules and deny internal administrative paths at the proxy.
- Disable caching for responses that contain user-specific data unless the cache key includes the user or session.
- Keep the proxy software patched and run it with minimal privileges.

> [!warning]+ TLS ends where the proxy begins
>
> A reverse proxy that terminates TLS can read and change every message. Treat the proxy as part of the trusted computing base. Protect its configuration, keys, and logs.

Limitations include encrypted payloads that the proxy cannot inspect, such as end-to-end encrypted application data. Also, WAF rules generate false positives and false negatives; they are a layer, not a replacement for secure code.

## Practical Examples

The examples use a lab host and localhost backends.

### Example 1: nginx reverse proxy configuration

```text
server {
    listen 80;
    server_name lab.example.test;

    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://127.0.0.1:5000;
    }
}
```

Purpose: this forwards all requests to a Flask backend on port 5000. `proxy_set_header` sets headers for the backend. `$proxy_add_x_forwarded_for` appends the current client address to any existing value. `$scheme` records the original scheme.

Prerequisites: nginx in a lab container and a backend on port 5000.

Expected output is illustrative: a request to `http://lab.example.test/` returns the backend's response, and the backend logs show the forwarded headers.

Security implications: `$proxy_add_x_forwarded_for` appends rather than replaces. If a client sends a forged `X-Forwarded-For`, it survives. In a publicly exposed proxy, use a configuration that clears the incoming value first, for example `proxy_set_header X-Forwarded-For $remote_addr;` when there is no trusted upstream proxy.

Common errors: a 502 status means the backend is unreachable. Check that port 5000 is listening.

Verification: run `curl -H "X-Forwarded-For: 10.0.0.9" http://lab.example.test/` and inspect what the backend received. In the appending configuration, both addresses appear.

### Example 2: Sending a request with curl and watching headers

```bash
curl -i http://lab.example.test/ \
  -H "Host: lab.example.test" \
  -H "X-Forwarded-Proto: https"
```

Purpose: this sends a request through the proxy and prints response headers. The custom `X-Forwarded-Proto` header simulates a client trying to influence the backend's view of the scheme.

Prerequisites: the lab proxy from Example 1 and curl.

Expected output is illustrative: `HTTP/1.1 200 OK` and a set of headers. The backend should see the value that the proxy set, not the client's value, once the proxy is configured to overwrite it.

Security implications: if the backend trusts a client-supplied scheme, it may generate insecure links or skip security checks. Always overwrite this header at the edge.

Verification: have the backend echo the value it received and compare it with the value the proxy should have written.

### Example 3: Reading forwarded headers in Python

```python
from flask import Flask, request

app = Flask(__name__)

@app.get("/whoami")
def whoami():
    return {
        "xff": request.headers.get("X-Forwarded-For"),
        "proto": request.headers.get("X-Forwarded-Proto"),
        "host": request.headers.get("Host"),
    }
```

Purpose: this tiny Flask endpoint shows what headers the application actually sees after passing through the proxy.

Prerequisites: Flask and the proxy configuration from Example 1.

Expected output is illustrative: a JSON object with the addresses and scheme the proxy wrote.

Security implications: never use these values for authorization unless you control every proxy in the path. Treat them as hints for logging and link generation.

Verification: call the endpoint directly and through the proxy and compare the results.

## Advanced Topics

Service meshes use small proxies called sidecars next to each service. Each service talks to its local sidecar, and the sidecars handle mutual TLS, retries, and policy. This creates a uniform security layer without changing application code. Envoy is a common sidecar proxy. The pattern moves many reverse proxy functions into the application network.

Mutual TLS between proxy and backend authenticates both sides. The backend accepts connections only from the proxy's certificate, and the proxy verifies the backend's certificate. This stops an attacker on the internal network from impersonating either side. See the API Security chapter for mTLS details.

Zero trust architecture assumes that no network location is trusted. Every request is authenticated and authorized regardless of where it originates. Reverse proxies in such systems often enforce identity before forwarding. This reduces reliance on network segmentation but increases dependence on correct token validation.

Trade-offs include added latency, complexity, and a new critical component. A proxy misconfiguration can take down a service or expose it. Teams mitigate this with configuration review, automated tests, and staged rollouts.

## Common Misconceptions

- Misconception: a reverse proxy hides the server completely. Correction: it hides addresses, but application responses may still reveal server names and versions through headers and error pages.
- Misconception: forwarded headers are always trustworthy. Correction: they are trustworthy only when every proxy in the path overwrites them.
- Misconception: TLS termination means the backend is secure. Correction: the backend hop may be plaintext and must be protected.
- Misconception: a WAF at the proxy fixes application bugs. Correction: it blocks patterns; the root cause remains in the code.

## Worked Scenario: Hardening a Proxy Chain in a Lab

A team places a reverse proxy in front of two Flask applications. The public address is `lab.example.test`, and the backends listen on `127.0.0.1:5001` and `127.0.0.1:5002`. The first task is forwarding headers. The initial configuration uses an appending directive for `X-Forwarded-For`, so a client that sends a forged value sees that value echoed by the backend. The team changes the directive to overwrite the header with the connection address. They verify by sending a request with a forged value and confirming the backend logs the real address.

The second task is scheme handling. The proxy terminates TLS from the client but speaks plain HTTP to the backend. The backend generates absolute links using the scheme it sees, which is http. The team sets `X-Forwarded-Proto` at the proxy and configures the framework to trust it only from the proxy address. Links then use https. They verify by inspecting the Location header of a redirect response.

The third task is framing. The team sends a POST request containing both `Content-Length` and `Transfer-Encoding` to the proxy and to the origin directly. Both return 400. Then they send the same request through the chain and confirm the proxy rejects it before forwarding. If the origin had accepted it while the proxy rejected it, the chain would still be safe, but any difference in the other direction would be a serious risk.

The fourth task is backend protection. The team configures the backend to accept traffic only from the proxy address using a local firewall rule. A direct request from another lab machine is refused. This prevents origin bypass if the address is ever discovered.

The final task is observation. The proxy logs the original address, the selected backend, the response status, and the processing time. When a later incident occurs, the team can reconstruct which backend served a request and what the client address was. The scenario shows that a reverse proxy adds security only when its configuration is deliberate. Each setting has a corresponding test, and each test produces evidence that the setting works.

## Common Mistakes and How to Avoid Them

- Appending to X-Forwarded-For instead of replacing it. When a proxy appends, the client still controls the leftmost value. Many applications read that leftmost value for access control. Replace the header with the address the proxy actually observed.

- Trusting the scheme from a header without controlling who can set it. If a client can send X-Forwarded-Proto: https over a plain connection, the backend may generate secure links for an insecure request. Overwrite the header at the edge and reject it from direct connections.

- Forgetting error responses. Security headers and cache rules added in a controller do not appear on 404 or 502 responses generated by the proxy. Configure headers and directives in the proxy itself so every response is covered.

- Allowing the origin to be reached directly. A reverse proxy hides an address, but DNS history, error pages, and email links often reveal it. Restrict the origin to accept traffic only from the proxy.

- Ignoring framing differences. A proxy that accepts an ambiguous message and forwards it unchanged can enable smuggling even if the origin is otherwise healthy. Reject conflicting framing headers at the edge and confirm the origin applies the same rule.

- Leaving TLS to the backend. Terminating TLS at the proxy is common, but the hop from proxy to backend may then be plaintext. Use a protected network or mutual TLS for that hop.

- Overly broad rewrite rules. A rule that maps every path to a single backend can expose administrative endpoints that were meant to stay internal. Deny internal paths explicitly at the proxy.

Each of these mistakes has a simple verification step: send the crafted request in a lab, observe what the backend receives, and record the result. A proxy configuration should be treated as code that is reviewed and tested, not as a one-time setup task. When a deployment changes, re-run the same checks so that a new rule does not silently undo an earlier fix.

## Summary

A reverse proxy represents servers, hides internal topology, terminates TLS, balances load, caches, and enforces policy. It adds headers that describe the original client, but those headers are dangerous if clients can set them. Parser agreement between proxy and backend prevents request smuggling. Use TLS or mutual TLS on backend hops and treat the proxy as a trusted component. The next note covers the opposite direction: forward proxies that represent clients.

## References

- [Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239) — A. Petersson and M. Nilsson, RFC 7239 — RFC Editor. Accessed 2026-11-26.
- [nginx reverse proxy documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — NGINX and F5. Accessed 2026-11-26.
- [Envoy Proxy documentation](https://www.envoyproxy.io/docs/envoy/latest/) — The Envoy Authors, Cloud Native Computing Foundation. Accessed 2026-11-26.
- [HAProxy documentation](https://docs.haproxy.org/) — HAProxy Technologies. Accessed 2026-11-26.
- [HTTP Request Smuggling](https://portswigger.net/web-security/request-smuggling) — PortSwigger. Accessed 2026-11-26.
- [OWASP Cheat Sheet: Host Header Injection](https://cheatsheetseries.owasp.org/cheatsheets/Host_Header_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Via header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Via) — Mozilla. Accessed 2026-11-26.
