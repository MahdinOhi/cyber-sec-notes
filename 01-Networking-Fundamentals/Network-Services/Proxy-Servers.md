---
title: Proxy Servers
aliases:
  - Proxies
  - Proxy Service
tags:
  - networking
  - network-services
  - proxy
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Proxy Servers

A proxy is an intermediary that stands between a client and the server the client wants to reach. Instead of talking directly, the client talks to the proxy, and the proxy talks to the destination on the client's behalf. This simple idea turns out to be one of the most useful building blocks in network design.

> [!info]+ Key idea
>
> A proxy server accepts requests from clients and forwards them to other servers, hiding or transforming the connection in the process. Depending on which side it serves, it is called a forward proxy or a reverse proxy, as compared in [[Forward-Proxy-vs-Reverse-Proxy]].

## What a Proxy Is

The word proxy means "acting on behalf of someone else." A network proxy is a program or device that receives a request, evaluates it, and then makes a new request to the intended destination. It may return the destination's response to the original client, possibly after modifying it.

The key property is that the two sides of the conversation are separate connections. A client connects to the proxy; the proxy opens another connection to the destination. This split is what gives administrators a place to inspect, cache, filter, log, or redirect traffic.

Proxies can operate at different layers. Most common web proxies work at the application layer for HTTP and HTTPS. SOCKS proxies work at a lower level and can carry many kinds of traffic. Reverse proxies and load balancers often work together, as described in [[Load-Balancers]].

## How a Proxy Forwards Requests

For an HTTP forward proxy, the flow is:

1. The client is configured to use a proxy (in browser settings or through system configuration).
2. The client sends its request to the proxy instead of directly to the website. For plain HTTP, the request contains the full destination URL.
3. The proxy applies its rules: is this client allowed? Is the destination blocked? Is a cached copy available?
4. If needed, the proxy opens a connection to the destination server and sends the request.
5. The destination replies to the proxy.
6. The proxy returns the response to the client, optionally caching it and logging the event.

For HTTPS, the situation is more nuanced. In a normal HTTPS connection the client uses a tunnel (an HTTP CONNECT method) through the proxy, and the proxy cannot see the contents because they are encrypted end to end between client and site. Some organizations use TLS interception, where the proxy terminates and re-encrypts TLS with its own certificate, allowing it to inspect content. That requires distributing the proxy's certificate to clients and raises significant privacy concerns.

```mermaid
flowchart LR
    C[Client] -->|request| P[Proxy]
    P -->|checks policy and cache| P
    P -->|new request| S[Destination server]
    S -->|response| P
    P -->|cached or logged response| C
```

The diagram shows the essential split. The client never contacts the destination directly; all traffic passes through the proxy, which is why the proxy is a natural control point.

## Use Cases

### Caching

A proxy can store copies of frequently requested content. If another client asks for the same resource, the proxy serves it locally. This reduces bandwidth, lowers latency, and decreases load on the destination server. Caching works best for content that does not change often and for many clients requesting the same resources.

### Access Control

A proxy can allow or deny requests based on rules: which users, which destinations, which times of day. Organizations use forward proxies to block access to categories of websites or to restrict internet access during work hours. Access decisions can be tied to user identity, which a plain firewall cannot easily do.

### Anonymity

A forward proxy hides the client's address from the destination server, because the server sees the proxy's address. This provides privacy for the client. Public proxy services are often marketed this way, though trust in the proxy operator becomes the issue. Proxying is not the same as strong anonymity; logging and protocol leaks can still reveal a client.

### Content Filtering

By examining requests and responses, a proxy can block malware distribution sites, enforce acceptable-use policies, or strip unwanted content. School and corporate networks commonly use this. Filtering HTTPS requires TLS interception, which brings the privacy trade-offs noted above.

### Logging and Auditing

Because all traffic passes through it, a proxy is an excellent place to record what users accessed. Logs support security investigations, compliance, and bandwidth planning. As with any logging that tracks user behavior, it must be governed by policy and retention rules.

### Other Uses

Proxies can translate between protocols, compress traffic, bypass geographic restrictions, and provide a single outbound IP address for an entire network. In development and testing, tools such as Burp Suite or Fiddler act as local proxies so a security tester can inspect and modify application traffic.

## Forward and Reverse Proxies

Proxies come in two orientations, and confusing them causes real design errors.

A forward proxy serves clients. It sits in front of a group of users and forwards their requests to the internet. The destination server does not know the real client. Squid is a classic example.

A reverse proxy serves servers. It sits in front of a group of servers and receives requests from internet clients, forwarding them to the appropriate backend. The client does not know the real backend server. nginx and HAProxy are common examples.

The full comparison, including diagrams and addressing effects, is in [[Forward-Proxy-vs-Reverse-Proxy]]. The rest of this note focuses on general proxy operation and configuration.

> [!note]+ One program, both roles
>
> Software such as nginx can act as a forward proxy, a reverse proxy, or both, depending on configuration. The role is defined by which side the administrator is protecting and who the client believes it is talking to, not by the brand of software.

## Configuration Examples

### Squid as a Forward Proxy

Squid is a widely used forward proxy. A minimal configuration that allows only a local network and blocks a site looks like this:

```text
http_port 3128
acl localnet src 192.0.2.0/24
acl blocked dstdomain .example.com
http_access deny blocked
http_access allow localnet
http_access deny all
access_log /var/log/squid/access.log
```

Explanation of each line:

- `http_port 3128` tells Squid to listen for proxy requests on TCP port 3128. Clients must be configured to use this address and port.
- `acl localnet src 192.0.2.0/24` defines an access control list named `localnet` matching source addresses in that subnet.
- `acl blocked dstdomain .example.com` defines an ACL matching destination domains ending in example.com. The leading dot includes subdomains.
- `http_access deny blocked` denies requests matching the blocked list.
- `http_access allow localnet` allows requests from the local network.
- `http_access deny all` denies everything else. ACL rules are evaluated top to bottom, so the order matters: a broad allow before a specific deny would defeat the block.
- `access_log` sets the path where request logs are written.

This is an illustrative lab configuration. In production, Squid configurations also address authentication, caching rules, TLS handling, and resource limits. After editing, the configuration is validated and reloaded using Squid's own tools; consult the current Squid documentation for the exact commands for your version.

### nginx as a Reverse Proxy

The following nginx configuration forwards requests to a backend application server:

```text
server {
    listen 80;
    server_name www.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Explanation:

- `server { ... }` defines a virtual server block.
- `listen 80` makes nginx listen on TCP port 80.
- `server_name www.example.com` matches requests for that hostname.
- `location / { ... }` applies the following settings to all paths.
- `proxy_pass http://127.0.0.1:8080` sends requests to a backend application listening on port 8080 on the same machine.
- `proxy_set_header Host $host` passes the original host header to the backend.
- `proxy_set_header X-Real-IP $remote_addr` passes the client's address to the backend, because otherwise the backend would only see the proxy's address.

This last point is a general proxy issue: once a proxy is inserted, the backend loses the original client address unless the proxy adds a header. Applications must be configured to trust such headers only from the proxy, or an attacker can spoof them.

Prerequisites for both examples: the software installed, ports free, and a backend or client network appropriate to the role. Test in an isolated lab before applying to real systems.

## Security and Privacy Implications

Proxies concentrate trust and traffic, which creates both benefits and risks.

- A forward proxy sees where users go and, if it intercepts TLS, what they send. That makes it a privacy-sensitive component. Policies, transparency, and access controls on the proxy's own logs matter.
- A compromised proxy can redirect users, inject content, or steal credentials, especially if it performs TLS interception.
- Proxy software has its own attack surface. It must be patched, run with minimal privileges, and have its management interface protected. An unauthenticated proxy open to the internet can be abused as an open relay for attacks and hidden browsing.
- Header handling must be careful. Backends that trust client-supplied forwarding headers without verification can be tricked about the real client address.
- TLS interception breaks the end-to-end guarantee of HTTPS and can itself introduce vulnerabilities if implemented poorly. It should be a deliberate decision, not an accidental default.
- Logging must balance investigation value against the sensitivity of recording user activity.

> [!warning]+ Authorized use only
>
> Configuring or testing proxies on systems you own is a normal learning activity. Using a proxy to intercept traffic on a network you do not administer, or to evade access controls you are subject to, is out of scope. All examples here assume an isolated lab or a network you are authorized to configure.

## Summary

A proxy is an intermediary that splits a conversation into two connections, giving administrators a point to cache, filter, control, and log traffic. Forward proxies serve users; reverse proxies serve servers. Squid and nginx illustrate how different the configurations look despite the shared idea. Because proxies see and can modify traffic, they are powerful but privacy-sensitive components that must be hardened. The next note compares the two orientations directly.

## References

- [RFC 9110: HTTP Semantics (CONNECT and proxy behavior)](https://www.rfc-editor.org/rfc/rfc9110)
- [Squid: Official documentation](https://docs.squid-cache.org/)
- [nginx documentation: ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [HAProxy documentation](https://docs.haproxy.org/)
- [OWASP: HTTPS Interception and its Effects on Web Security](https://owasp.org/www-pdf-archive/OWASP-HTTPS-Interception-Whitepaper.pdf)
