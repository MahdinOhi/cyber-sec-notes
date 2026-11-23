---
title: Forward Proxy vs Reverse Proxy
aliases:
  - Forward vs Reverse Proxy
  - Proxy Orientations
tags:
  - networking
  - network-services
  - proxy
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Forward Proxy vs Reverse Proxy

Both forward and reverse proxies forward requests, but they face opposite directions. Mixing them up leads to rules applied to the wrong side of a connection and to incorrect assumptions about which address a server sees. This note compares the two directly.

> [!info]+ Key idea
>
> A forward proxy stands in front of clients and protects or controls them as they reach the internet. A reverse proxy stands in front of servers and protects or controls them as clients arrive. The difference is who the proxy represents, not what software runs it.

## Two Orientations, One Mechanism

The underlying mechanism is the same in both cases, described in [[Proxy-Servers]]: the proxy terminates one connection and opens another. What changes is the direction the users are facing and which party configured the proxy.

A forward proxy is chosen and configured by the clients (or their administrator). The client knows it is using a proxy and sends requests to it. The destination server usually does not know the original client.

A reverse proxy is deployed by the server operator. Clients usually believe they are connecting directly to the service and do not know a proxy is involved. The proxy hides the backend servers.

> [!tip]+ A memory aid
>
> Think about which side "owns" the proxy. If the users own it and it helps them reach outward, it is forward. If the website owner installed it to receive inbound traffic, it is reverse.

## Forward Proxy

In a forward proxy deployment, clients are configured to send their requests to the proxy. The proxy evaluates each request, possibly caches or filters it, then makes a new request to the destination on the internet.

```mermaid
flowchart LR
    subgraph LAN[Internal network]
        C1[Client A]
        C2[Client B]
        FP[Forward proxy]
    end
    C1 --> FP
    C2 --> FP
    FP -->|request uses proxy address| INT[Internet]
    INT -->|destination sees proxy| WEB[External web server]
```

The diagram shows clients A and B sending all their web traffic to the forward proxy. The proxy is the only device on the internal network that talks directly to the internet, so the external web server sees the proxy's address rather than the client's.

Addressing effect:

- Source address seen by the destination: the proxy's address.
- Destination address: the real external server.
- Client awareness: high. The client must be configured with the proxy address, either in application settings or automatically through system policy.

Typical uses include caching shared internet content, enforcing browsing policy, blocking categories of sites, hiding internal client addresses, and logging user web activity. Squid is the classic forward proxy example. A SOCKS proxy is another form that works below the application layer.

## Reverse Proxy

In a reverse proxy deployment, the proxy is placed in front of one or more backend servers. Internet clients connect to the proxy, believing it is the service. The proxy forwards each request to a backend and returns the response.

```mermaid
flowchart LR
    I[Internet clients] --> RP[Reverse proxy]
    RP --> B1[Backend server 1]
    RP --> B2[Backend server 2]
    RP --> B3[Backend server 3]
```

Here the clients only ever see the reverse proxy. The backend servers can sit on a private network with no direct internet exposure, which is a major security benefit.

Addressing effect:

- Source address seen by the backend: the proxy's address, unless the proxy adds a header carrying the original client address.
- Destination address seen by the client: the proxy's address, not the backend's.
- Client awareness: low. Clients usually think they are talking to the real server.

Typical uses include hiding backend topology, terminating TLS, distributing requests across servers (a role shared with [[Load-Balancers]]), caching static content, blocking malicious requests, and presenting a single hostname for many services. nginx and HAProxy are common reverse proxies.

## Side-by-Side Comparison

| Aspect | Forward proxy | Reverse proxy |
|---|---|---|
| Which side deploys it | Clients or their administrator | Server operator |
| Which side it protects | Clients | Servers |
| Is the client aware | Usually yes, it is configured with the proxy | Usually no, it appears to be the real server |
| What the destination sees | The proxy's address, not the client's | Not applicable from the client view; the backend sees the proxy |
| What the backend sees | Not applicable | The proxy's address unless a forwarding header is used |
| Typical placement | At the network edge, outbound | At the data center or application edge, inbound |
| Common uses | Caching, access control, anonymity, filtering, logging | Hiding backends, TLS termination, load distribution, WAF integration |
| Common examples | Squid, SOCKS proxies | nginx, HAProxy, many commercial application delivery controllers |

The "which side it protects" row is the most important. A forward proxy is an outbound control for users. A reverse proxy is an inbound shield for services. Confusing them leads to protecting the wrong group.

## Addressing and Header Details

Inserting any proxy changes what the endpoints can see, and this has practical consequences.

For a forward proxy, the destination web server logs the proxy's IP address. If the proxy requires authentication, it may know which user is behind each request, but that information is not visible to the external site unless it is explicitly forwarded, which would reduce privacy.

For a reverse proxy, the backend application sees the proxy's address as the source. This breaks anything that depends on the client address: access control rules, geolocation, rate limiting, and audit logs. The standard fix is for the proxy to add a header such as `X-Forwarded-For` or `X-Real-IP` containing the original client address.

> [!warning]+ Only trust forwarding headers from your proxy
>
> Headers like `X-Forwarded-For` are supplied by the client and can be forged. A backend that trusts them from any source can be tricked into thinking a request came from a permitted address. Applications should accept these headers only when the request arrives from a known proxy, and the proxy should overwrite rather than append untrusted values.

The original client address can also be preserved at the transport layer using the PROXY protocol, which some load balancers and proxies support. That is an implementation detail for specific products.

## Security Considerations

- A forward proxy that is open to the internet and requires no authentication can be abused as an open proxy, hiding an attacker's origin. Restrict it to authorized clients.
- TLS interception at a forward proxy gives deep visibility but breaks end-to-end encryption and must be a deliberate, policy-governed choice.
- A reverse proxy reduces the attack surface of backend servers by keeping them off the public network. It is a standard place to terminate TLS, rate-limit requests, and integrate a web application firewall.
- Both types of proxy are themselves attractive targets. They handle sensitive traffic and often hold credentials or certificates, so patching, minimal configuration, and protected management interfaces are essential.
- Logging on either side must respect privacy. Forward proxy logs can reveal user behavior; reverse proxy logs can reveal client addresses and request patterns.

## Choosing the Right One

Use a forward proxy when the goal concerns outbound client traffic: controlling where users can go, caching what they fetch, or hiding their addresses.

Use a reverse proxy when the goal concerns inbound traffic to your services: hiding servers, spreading load, terminating TLS, or filtering malicious requests.

It is common to see both in the same organization. Employees might use a forward proxy to reach the internet, while the company's public website sits behind a reverse proxy. They solve different problems and are configured independently.

## Summary

Forward and reverse proxies use the same forwarding mechanism but face opposite directions. A forward proxy is configured by clients, protects clients, and hides them from destinations. A reverse proxy is deployed by server operators, protects servers, and hides backends from clients. Both change the addresses endpoints see, which requires careful handling of forwarding headers. These ideas carry directly into [[Load-Balancers]], where the reverse-proxy pattern is combined with traffic distribution algorithms.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Squid: Official documentation](https://docs.squid-cache.org/)
- [nginx documentation: ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [HAProxy documentation: The PROXY protocol](https://docs.haproxy.org/2.8/configuration.html#proxyprotocol)
- [MDN Web Docs: X-Forwarded-For header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For)
