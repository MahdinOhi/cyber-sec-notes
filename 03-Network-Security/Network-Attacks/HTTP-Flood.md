---
title: HTTP Flood
aliases:
  - Layer 7 Flood
  - Web Request Flood
  - Slowloris
tags:
  - network-security
  - denial-of-service
  - layer-7
  - web
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# HTTP Flood

> [!info]+ Key idea
>
> An HTTP flood sends many valid-looking web requests so that the application, not the network, runs out of capacity. The important metric is requests per second and the cost of each request, not just connections per second; a single keep-alive connection can carry hundreds of expensive requests.

## 1. Definition and purpose

An HTTP flood is an application-layer denial-of-service attack. Instead of sending malformed packets or filling a link, the attacker sends well-formed HTTP requests at a rate the server cannot sustain. Because the requests look like ordinary web traffic, simple packet filters and bandwidth caps often do nothing.

There are two broad families:

- Request floods: many requests arrive quickly, each consuming CPU, database, or memory. Generated pages, search endpoints, and login forms are common targets.
- Slow attacks: a small number of connections are opened and held for a long time by sending data very slowly. Slowloris is the best-known example. It consumes connection slots with almost no bandwidth.

This note complements [[DoS-Fundamentals]] and [[Application-Level-DoS]]. Floods of raw UDP or ICMP packets belong to [[UDP-Flood]] and [[ICMP-Flood]].

> [!warning+] Authorised use only
>
> All examples here are for recognising and defending against floods in a lab you own, using prepared captures or a private `192.168.56.0/24` network. Never send test traffic to a public website.

## 2. Protocol background and fields

HTTP (Hypertext Transfer Protocol) is a request-response protocol, normally carried over TCP on port 80 (plain) or 443 (with TLS). The current specification family is RFC 9110 (semantics) and RFC 9112 (HTTP/1.1 message syntax). Understanding the message fields explains why some requests are expensive.

### 2.1 Request message fields

| Component | Example | Why it matters in a flood |
|---|---|---|
| Method | `GET`, `POST`, `HEAD` | `POST` and search-style `GET` usually cost more than static `GET` |
| Request target | `/search?q=...` | The URI identifies the endpoint; attackers focus on expensive ones |
| HTTP version | `HTTP/1.1`, `HTTP/2` | 1.1 uses persistent connections; HTTP/2 multiplexes many streams on one connection |
| `Host` | `lab.example.local` | Required in HTTP/1.1; used for virtual hosting |
| `User-Agent` | browser string | Often repeated identically by bots; can be forged |
| `Accept-Encoding` | `gzip` | Compression changes server CPU cost per response |
| `Connection` | `keep-alive` | Allows many requests per connection, changing the rate metric |
| `Content-Length` | number of bytes | Declares body size; a slow sender can trickle it |
| Cookie / session | session token | Causes session-store lookups and state creation |

### 2.2 Response and connection behaviour

A server assigns a worker (thread, process, or asynchronous task) to a request. With HTTP/1.1 persistent connections, one TCP connection can carry many sequential requests. With HTTP/2, one connection carries many concurrent streams. Therefore counting connections alone understates the load. The meaningful quantity is:

```text
Server load ~= requests per second x average cost per request
```

A request that hits a cached static file may cost under 1 millisecond. A search that scans a database may cost 50 milliseconds. At 200 requests per second, the cached workload needs 0.2 seconds of CPU per second, but the search workload needs 10 seconds of CPU per second — more than a 4-core server has.

## 3. Normal versus abnormal flow

```mermaid
sequenceDiagram
    participant U as Legitimate user
    participant W as Web server
    participant D as Database
    participant A as Attacker bot
    U->>W: GET /index.html
    W-->>U: 200 OK (cached, fast)
    A->>W: GET /search?q=random (many per second)
    W->>D: expensive query
    D-->>W: result
    W-->>A: 200 OK (slow, CPU-heavy)
    Note over W,D: Workers and DB connections exhausted
```

In the normal upper exchange, the response is cached and cheap. In the lower exchange, each request triggers work that scales with data size, and the attacker chooses the endpoint. The same request rate that is harmless on `/index.html` is destructive on `/search`.

## 4. Attack mechanisms

### 4.1 High-rate request flood

Bots send requests as fast as possible, often to a single expensive endpoint. Variants rotate query strings to defeat caching (`?id=1`, `?id=2`, ...). Because each response is valid, volumetric detection sees nothing unusual in packet structure — only a rate anomaly.

### 4.2 Slowloris-style slow attack

The attacker opens many TCP connections, sends the request line and a few headers, then sends further header lines at long intervals before the server's timeout expires. The server keeps each connection open waiting for the final blank line that ends the headers. With enough connections, all worker slots are occupied and new legitimate users are refused.

Key properties:

- Very low bandwidth: a few bytes per connection per timeout interval.
- Targets the connection or worker table, which is a finite per-process resource.
- Defences based purely on bytes per second will not trigger.

### 4.3 Connection rate versus request rate

| Scenario | Connections/s | Requests/s | What is exhausted |
|---|---|---|---|
| Fast request flood with keep-alive | low | very high | CPU and database |
| Slowloris | moderate, long-lived | very low | Connection slots / workers |
| Many short connections | very high | high | Accept queue and file descriptors |

Correct measurement requires both counters. A system that only logs connections per second will miss a keep-alive request flood; a system that only logs bytes per second will miss Slowloris.

## 5. Illustrative traffic and cost calculations

All numbers are invented lab examples.

```text
Endpoint A (static file): 1 ms CPU per request
Endpoint B (search):      50 ms CPU per request
Server: 4 cores available = 4 CPU-seconds per second

Attack at 200 req/s to A: 200 x 0.001 s = 0.2 CPU-s/s  -> 5% of capacity, harmless
Attack at 200 req/s to B: 200 x 0.050 s = 10 CPU-s/s   -> 250% of capacity, saturated

Slowloris: 400 connections x 1 byte every 10 seconds = 40 bytes/s
           Bandwidth is negligible; 400 of 500 worker slots are held.
```

The lesson is asymmetry: the attacker spends little to make the server spend a lot. Defences therefore aim to raise the attacker's cost (challenges, rate limits) or reduce the server's cost (caching, query optimisation).

## 6. Weaknesses exploited

- Unauthenticated expensive endpoints that any client can call repeatedly.
- Persistent connections without per-connection request limits or idle timeouts.
- Caching that can be bypassed with unique query strings.
- Lack of per-client identity, so the server cannot distinguish one heavy user from a botnet.
- Slow request timeouts set too high relative to the connection table size.

## 7. Impact

- Slow or failing pages, timeouts, and abandoned transactions.
- Database connection pool exhaustion, which can affect unrelated features.
- Cascading effects if the web tier is a dependency of login, API, or internal tools.
- Reputational damage, since users see a "broken" site rather than an obvious attack.

## 8. Detection

Useful signals, described fully in [[DDoS-Detection]]:

- Requests per second per source IP and per URI, compared with a baseline.
- URI entropy: a sudden spread of unique query strings often means cache evasion.
- Slow connections: many requests stuck in a header-receiving state.
- Repeated `User-Agent`, `Accept-Language`, or cookie values across many sources.
- Database metrics: query rate, slow-query count, and connection pool utilisation.

Wireshark display filters for a prepared capture:

```text
http                                  // all HTTP traffic
http.request.method == "POST"         // POST requests
http.request.uri contains "search"    // a specific expensive endpoint
tcp.flags.syn == 1 && tcp.flags.ack == 0  // new connections
```

Suricata rule concept for many requests to one URI from one source. This alerts; it does not block.

```text
alert http any any -> $HOME_NET any (msg:"LAB Possible HTTP flood on search"; http.uri; content:"/search"; threshold: type both, track by_src, count 40, seconds 10; sid:900020; rev:1;)
```

Purpose: alert when one source requests `/search` more than 40 times in 10 seconds. `http.uri` and `content` select the endpoint; `threshold` sets the rate. Privileges: read access to the capture or interface, and HTTP app-layer parsing enabled. Expected output: an alert with the source address and matched URI. Common error: legitimate crawlers and power users can trigger it; pair with a whitelist and a per-endpoint baseline. Verify by replaying a prepared PCAP.

## 9. Prevention and mitigation

- Cache aggressively and make expensive endpoints cacheable where possible.
- Apply per-IP and per-session rate limits; use a reverse proxy or content delivery network to absorb requests before the origin.
- Set conservative header-read and idle timeouts, and cap the number of requests per connection.
- Use a web application firewall with bot detection and challenge mechanisms (JavaScript challenge or CAPTCHA) for suspicious clients.
- Add query cost limits and timeouts in the application and database.
- Validate unusual `User-Agent` and header combinations, but remember these can be forged.

Illustrative Cisco IOS rate limiting with Modular QoS CLI, applied to an interface in a lab:

```cisco
class-map match-any LAB-HTTP-CLASS
 match protocol http
!
policy-map LAB-HTTP-POLICE
 class LAB-HTTP-CLASS
  police 2000000 100000 exceed-action drop
!
interface GigabitEthernet0/0
 service-policy input LAB-HTTP-POLICE
```

Purpose: limit HTTP traffic entering the lab interface to 2 Mbps with a 100,000-byte burst and drop excess. `match protocol http` relies on NBAR, which must be available on the platform; on devices without it, use an ACL matching tcp port 80 instead. Warn: this is access-affecting and can drop legitimate traffic — take a snapshot and know the rollback (`no service-policy input LAB-HTTP-POLICE`) before applying. Verify with `show policy-map interface GigabitEthernet0/0`.

## 10. Engineering depth and trade-offs

At enterprise scale, HTTP flood defence is layered. An Anycast content delivery network absorbs the first wave and serves cached content. A reverse proxy enforces connection and request limits. A WAF evaluates behaviour and issues challenges. The origin application applies its own per-user quotas and query timeouts. Each layer has a cost: challenges add latency for real users, strict rate limits can block users behind network address translation who share one public address, and over-aggressive caching can serve stale content. Tuning uses measured baselines (p95 request rate per IP, typical URI distribution) rather than fixed guesses. HTTP/2 and HTTP/3 change the picture because multiplexing means one connection can generate many concurrent requests, so proxy limits must count streams as well as connections.

## 11. Related notes

- [[Application-Level-DoS]] — expensive endpoints, regex, and query complexity in depth.
- Companion defences: [[DDoS-Detection]], [[DDoS-Mitigation]].
- [[Web-Application-Firewalls]] — planned Module 3 detail.
- [[SYN-Flood]] — a protocol-layer alternative that also targets connections.
- [[DoS-Fundamentals]] — the classification this attack belongs to.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-23.
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-23.
- [OWASP: Denial of Service](https://owasp.org/www-community/attacks/Denial_of_Service) — OWASP, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/suricata-7.0.0/) — Open Information Security Foundation, 7.x. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service, T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
