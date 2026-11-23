---
title: Load Balancers
aliases:
  - Load Balancing
  - Application Delivery Controllers
tags:
  - networking
  - network-services
  - availability
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Load Balancers

A single server can only handle so many requests. When traffic grows beyond one machine's capacity, the usual answer is to run several servers and spread the work between them. A load balancer is the device or service that decides which server gets each request.

> [!info]+ Key idea
>
> A load balancer sits in front of a pool of backend servers and distributes incoming requests among them. This improves capacity and availability, and because it sees all traffic, it is also a natural place for health checks, TLS termination, and security controls.

## Purpose

A load balancer solves several problems at once:

- Capacity: no single server must handle all traffic. Work is shared across many machines.
- Availability: if one backend fails, the load balancer stops sending traffic to it and uses the others.
- Maintenance: a server can be removed from the pool, updated, and returned without taking the service offline.
- Flexibility: new servers can be added to the pool as demand grows.

The result is a service that appears to users as one address, even though many servers are working behind it. This is the same outward appearance provided by a reverse proxy, and in practice load balancers and reverse proxies are often the same product, as discussed in [[Forward-Proxy-vs-Reverse-Proxy]].

```mermaid
flowchart TD
    C1[Client 1] --> LB[Load balancer]
    C2[Client 2] --> LB
    C3[Client 3] --> LB
    LB --> B1[Backend 1]
    LB --> B2[Backend 2]
    LB --> B3[Backend 3]
    HC[Health checks] -.->|monitor| B1
    HC -.->|monitor| B2
    HC -.->|monitor| B3
    HC -.->|update pool| LB
```

The diagram shows clients reaching a single load balancer, which forwards to a pool of three backends. The dashed health-check path is important: the load balancer continuously tests each backend and removes unhealthy ones from the pool so that clients are not sent to a failed server.

## Layer 4 and Layer 7 Load Balancing

Load balancers are often described by the OSI layer at which they make decisions, a concept introduced in [[OSI-Model]].

### Layer 4 Load Balancing

A Layer 4 load balancer works at the transport layer. It makes decisions using the IP addresses and ports in the TCP or UDP header, typically the 5-tuple described in [[TCP-and-UDP-Sockets]]. It does not inspect the content of the request.

Characteristics:

- Fast and efficient, because it does little processing per packet.
- Protocol-agnostic at the application level; it can balance many services.
- Cannot make decisions based on URLs, headers, or cookies.
- Often implemented with network address translation, rewriting the destination address to the chosen backend. This connects closely to [[Network-Address-Translation-Services]].

### Layer 7 Load Balancing

A Layer 7 load balancer works at the application layer. For web traffic it can read HTTP details such as the URL path, host header, cookies, and request method before choosing a backend.

Characteristics:

- Can route different URLs to different server pools, for example images to one group and API calls to another.
- Can inspect headers and cookies, enforce authentication, and rewrite requests.
- Terminates the client connection and opens a new one to the backend, so it can also terminate TLS.
- More CPU-intensive than Layer 4, because it parses application data.

Many products support both modes, and a large deployment may combine them: a Layer 4 device to absorb raw traffic and Layer 7 devices to make content-based decisions.

## Load Balancing Algorithms

The algorithm determines how the load balancer picks a backend. Choosing the right one depends on the workload.

- Round robin: send each new request to the next server in order. Simple and fair when servers are similar and requests are short. It ignores how busy each server actually is.
- Least connections: send the request to the server with the fewest active connections. Good for workloads where requests vary in length, because it accounts for current load.
- Hash or source IP affinity: use a hash of a value such as the client IP address to pick a server. The same client consistently reaches the same server, which helps with applications that are not stateless.
- Weighted round robin or weighted least connections: give each server a weight so more powerful machines receive more traffic. Useful when backend capacity differs.
- Least response time: choose the server with the fastest recent response, combining load and performance.

> [!note]+ Stateless applications are easier to balance
>
> If each request can be handled by any server because state lives in a shared database or cache, the load balancer is free to choose any healthy backend. Applications that keep session state in server memory need affinity, which reduces flexibility. Modern design favors stateless application servers.

## Health Checks

Health checks are how the load balancer knows which backends are usable. It periodically probes each server and only includes those that respond correctly.

Common checks:

- A TCP connect to the service port, which confirms the process is listening.
- An HTTP request to a specific path such as `/health`, which confirms the application is responding. A dedicated health endpoint can also verify dependencies like the database.
- A more detailed check that looks for specific content or status codes in the response.

If a check fails repeatedly, the backend is marked unhealthy and removed from rotation. If it recovers, it is returned to the pool. The timing matters: checks that are too frequent waste resources, while checks that are too slow allow traffic to reach a failed server. A graceful drain period lets an in-progress request finish before a server is taken out of service.

## Session Persistence

Session persistence (also called sticky sessions) keeps a client's requests going to the same backend. It matters for applications that store session information in server memory rather than in a shared store.

Methods include:

- Source IP affinity, implemented with a hash of the client address.
- Cookies, where the load balancer inserts a cookie identifying the chosen server.
- Application-session identifiers that the load balancer can read at Layer 7.

Persistence has a cost. It can lead to uneven load if some clients generate much more traffic than others, and it complicates failover because a client tied to a failed server must be reassigned. The better long-term solution is to make the application stateless and keep sessions in a shared cache or database.

## TLS Termination

A load balancer commonly handles TLS (Transport Layer Security) on behalf of the backends, a pattern called TLS termination or SSL offloading. Clients encrypt their connection to the load balancer, which decrypts it, makes routing decisions, and then sends traffic to the backends.

Benefits:

- Certificate management happens in one place rather than on every server.
- CPU-heavy encryption work is moved off the application servers.
- At Layer 7, the load balancer can inspect decrypted requests to make routing or security decisions.

Considerations:

- Traffic between the load balancer and backends may be unencrypted, which is acceptable only on a trusted internal network. Many deployments re-encrypt it.
- Certificate private keys are concentrated on the load balancer, making its protection especially important.
- Protocol versions and cipher settings must be kept current, as noted in [[HTTPS]].

## High Availability

A load balancer that fails becomes a single point of failure for every service behind it. High availability is therefore built in at several levels.

- Redundant load balancers run in an active-passive or active-active pair. If one fails, the other takes over. A shared virtual IP address, often moved using a protocol such as VRRP, keeps the client-facing address stable.
- Multiple availability zones or data centers protect against site failure, with DNS or global load balancing directing users to the surviving site.
- Redundant power, network links, and upstream devices remove other single points of failure.

Health checks should also apply to the load balancers themselves, and failover should be tested regularly. An untested redundant pair may not actually fail over when needed.

## Security Role

Because a load balancer sees all inbound traffic, it is a useful security control point.

- DDoS absorption: a load balancer can spread traffic across many servers and, when combined with scrubbing services or rate limiting, help absorb volumetric attacks. It increases capacity and provides a place to drop malicious flows early.
- Web application firewall integration: a WAF can run on or in front of the load balancer, inspecting HTTP requests for attack patterns such as injection attempts. Many modern application delivery controllers include WAF features.
- Rate limiting and access control: requests can be limited per client or blocked by source, country, or header pattern.
- Hiding backend topology: clients only see the load balancer address, so internal server structure and addresses are not exposed.
- Centralized TLS policy: weak protocols and ciphers can be disabled in one place.

> [!warning]+ A load balancer is not a complete defense
>
> It can absorb some attacks and filter requests, but it does not fix vulnerabilities in the application itself. WAF rules need tuning and can be bypassed. Backends still need patching, secure configuration, and their own access controls.

## Common Failures

- Health check misconfiguration: a check that is too strict marks healthy servers as down, or a too-permissive check leaves a broken server in rotation.
- Persistence problems: sticky sessions cause uneven load or send users to a failed server.
- Certificate expiry: a forgotten certificate causes widespread TLS errors.
- Load balancer as a bottleneck: the balancer itself runs out of capacity before the backends do.
- Missing X-Forwarded-For handling: backends see only the balancer address, breaking logging and access control.
- Uneven weights: weighted algorithms configured incorrectly overload stronger or weaker servers.

Monitoring connection counts, backend health, response times, and error rates is essential. Each of these failures is visible in the right metric.

## Summary

Load balancers distribute requests across a pool of servers to improve capacity and availability. Layer 4 balancing uses transport information and is fast; Layer 7 balancing reads application data and enables smarter routing. Algorithms, health checks, session persistence, TLS termination, and redundancy determine how well the service behaves. Because the load balancer sees all traffic, it is also a key place for DDoS absorption and WAF integration. The next note examines NAT and PAT, which are frequently performed by the same devices.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [HAProxy documentation: configuration manual](https://docs.haproxy.org/)
- [nginx documentation: HTTP load balancing](https://nginx.org/en/docs/http/load_balancing.html)
- [F5 Networks: What is load balancing?](https://www.f5.com/glossary/load-balancing)
- [Cisco: What is a load balancer?](https://www.cisco.com/c/en/us/products/load-balancing/index.html)
