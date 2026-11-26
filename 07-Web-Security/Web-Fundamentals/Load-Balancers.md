---
title: Load Balancers
aliases:
  - Load Balancing
  - Server Load Balancer
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Load Balancers

> [!info]+ Key idea
>
> A load balancer spreads incoming requests across several servers so no single server is overwhelmed. It also checks server health and can hide internal structure. Security benefits include denial-of-service absorption and a central policy point, while risks include spoofed client addresses, sticky session abuse, and the balancer becoming a single point of failure.

## What a Load Balancer Is

A load balancer is a device or program that distributes network or application traffic across multiple servers. The goal is to improve availability and performance. If one server fails, the balancer sends traffic to the remaining healthy servers. If traffic grows, more servers can be added behind the balancer.

A load balancer can operate at two levels. A layer 4 balancer works at the transport layer, using IP addresses and port numbers to decide where to send traffic. A layer 7 balancer works at the application layer, using HTTP details such as the URL path, headers, and cookies. Layer 7 balancers are also called application load balancers. Many products can do both.

> [!note]+ Availability terminology
>
> Availability is the fraction of time a service is usable. High availability means the service stays up even when components fail. A load balancer supports high availability by removing failed servers from the pool. It does not remove the balancer itself as a possible failure point.

## History and Evolution

Load balancing began with simple DNS round robin, where a hostname resolved to several addresses and clients picked one. This was cheap but crude. DNS caching meant clients kept using the same address, and a failed server stayed in the list until the DNS record expired.

Hardware load balancers appeared next. They were dedicated appliances with fast network processors. They supported health checks and session persistence. Later, software balancers such as HAProxy, nginx, and Envoy became popular because they ran on ordinary servers and could be automated. Cloud providers now offer managed load balancers that scale automatically.

The rise of microservices changed load balancing again. Services are small and numerous, and instances start and stop frequently. Service discovery systems track which instances are healthy, and balancers query them. This is different from a fixed list of servers.

## Architecture and Request Flow

The diagram shows clients reaching a load balancer that distributes work across a server pool.

```mermaid
flowchart TD
    C["Clients"] --> LB["Load balancer"]
    LB --> H["Health check monitor"]
    H --> P1["Server one"]
    H --> P2["Server two"]
    H --> P3["Server three"]
    LB --> S{"Scheduling decision"}
    S --> P1
    S --> P2
    S --> P3
    P1 --> L["Shared logs and metrics"]
    P2 --> L
    P3 --> L
```

The health check monitor periodically probes each server. Servers that fail are removed from the pool. The scheduler chooses a server for each request using an algorithm. Metrics and logs flow to a shared system so operators can see behavior across the pool.

### Scheduling Algorithms

| Algorithm | How it chooses | Strength | Weakness |
|---|---|---|---|
| Round robin | Cycles through servers in order | Simple and fair for similar requests | Ignores server load and request cost |
| Weighted round robin | Cycles with weights per server | Handles servers of different capacity | Weights must be maintained |
| Least connections | Picks the server with fewest active connections | Adapts to long-running requests | Needs accurate connection tracking |
| Least response time | Picks the fastest recent server | Good for variable backends | Can overload a fast server |
| Source IP hash | Hashes client address to a server | Keeps a client on one server | Uneven distribution if clients are concentrated |
| Consistent hashing | Maps keys to a ring of servers | Stable when servers are added | More complex to implement |

Session persistence, also called sticky sessions, keeps a user on the same backend. This helps applications that store session state in server memory. A common method uses a cookie or the client IP hash. Persistent sessions reduce flexibility, because removing a server loses its sessions unless state is shared. The better design is to store sessions in a shared store so any server can serve any request. See [[Cookies-and-Sessions-HTTP]].

### Health Checks

A health check is a request the balancer sends to a backend to test it. A simple check opens a TCP connection. A richer check sends an HTTP request to a path such as `/health` and expects a 200 status. Health checks should be cheap and should not depend on external services, or a slow database could remove all servers from the pool.

## Security Analysis

A load balancer is both a defensive asset and an attractive target.

Threats and root causes:

- Denial of service. Attackers flood the balancer or the backend pool. A balancer can absorb some traffic, but a large enough flood exhausts it. Connection limits, rate limits, and upstream scrubbing services help.
- Source address spoofing. If the balancer inserts `X-Forwarded-For` without overwriting client values, applications that trust it can be misled. This affects IP allowlists and rate limits. See [[Reverse-Proxies]].
- Sticky session abuse. An attacker who controls a cookie used for persistence can choose a backend, which may help target a specific vulnerable instance.
- Health check exposure. A public health endpoint can reveal internal information such as version strings or dependency status. Keep health checks internal or minimal.
- Single point of failure. If the balancer fails and there is no redundancy, the service is unavailable. Use pairs of balancers with failover.
- Uneven load as denial of service. Expensive requests sent to one backend can exhaust it even when the pool has spare capacity. Layer 7 algorithms help, but application-level limits are better.
- TLS downgrade or misconfiguration. Weak ciphers or old protocol versions at the balancer expose all traffic behind it.

Prerequisites for flooding are minimal. Source spoofing needs control of request headers. Sticky session manipulation needs a crafted cookie.

Impact includes outages, bypassed access controls, and exposure of internal details. Detection includes monitoring connection rates, backend health flapping, and unusual header values.

Prevention and mitigation:

- Overwrite forwarding headers at the edge and trust them only from known balancers.
- Use redundant balancers and test failover.
- Keep health endpoints minimal and restrict them to the balancer's address range.
- Apply rate limits and connection timeouts at the balancer and again in the application.
- Prefer shared session storage over sticky sessions.
- Use modern TLS configuration and redirect plain HTTP to HTTPS.
- Monitor backend latency and error rates, and alert on sudden changes.

> [!important]+ Do not rely on the balancer for authorization
>
> A balancer can route and filter, but authorization decisions belong in the application. An attacker who reaches a backend directly must still be denied.

Limitations include encrypted traffic. A layer 4 balancer cannot inspect HTTP headers, so it cannot route by path or read cookies. Layer 7 balancing requires TLS termination, which creates a decryption point that must be protected.

## Practical Examples

The examples use a lab HAProxy instance and localhost backends.

### Example 1: Minimal HAProxy configuration

```text
frontend lab_front
    bind 127.0.0.1:8080
    default_backend lab_back

backend lab_back
    balance roundrobin
    option httpchk GET /health
    http-check expect status 200
    server s1 127.0.0.1:5001 check
    server s2 127.0.0.1:5002 check
```

Purpose: `frontend` defines the listening address. `default_backend` selects the server pool. `balance roundrobin` sets the algorithm. `option httpchk` enables HTTP health checks. `http-check expect status 200` defines success. Each `server` line names a backend and enables checks.

Prerequisites: HAProxy installed in a lab and two local services on ports 5001 and 5002 with a `/health` route.

Expected output is illustrative: the HAProxy statistics page shows both servers as up. Requests alternate between them.

Security implications: binding to `127.0.0.1` keeps the lab local. Do not expose a test balancer to the Internet. Health checks should not reveal sensitive data.

Common errors: servers marked DOWN usually mean the health path returns a non-200 status or the port is closed.

Verification: open the HAProxy stats page and check server status, then stop one backend and confirm traffic continues to the other.

### Example 2: Observing distribution with curl

```bash
for i in 1 2 3 4; do
  curl -s http://127.0.0.1:8080/whoami
  printf '\n'
done
```

Purpose: the loop sends four requests and prints which backend answered. With round robin, the answers should alternate.

Prerequisites: the HAProxy setup from Example 1 and backends that return their name on `/whoami`.

Expected output is illustrative: `server one`, `server two`, `server one`, `server two`.

Security implications: predictable distribution is not a security control. Do not assume an attacker will land on a specific backend.

Verification: stop one backend and repeat the loop. All requests should go to the remaining server.

### Example 3: Driving traffic with Python requests

```python
import requests

seen = {}
for _ in range(20):
    r = requests.get("http://127.0.0.1:8080/whoami", timeout=5)
    who = r.text.strip()
    seen[who] = seen.get(who, 0) + 1

print(seen)
```

Purpose: the script sends twenty requests and counts which backend answered. It verifies that the balancing algorithm works.

Prerequisites: Python 3.11, requests, and the lab balancer.

Expected output is illustrative: `{'server one': 10, 'server two': 10}` for round robin.

Security implications: a sudden skew in real traffic could indicate an attack or a failing backend. Monitor this distribution.

Common errors: a `ConnectionError` means HAProxy is not running.

Verification: compare the script counts with the HAProxy statistics counters.

## Advanced Topics

Global server load balancing distributes traffic across data centers. It may use DNS to return different addresses based on user location, or anycast, where the same IP address is announced from many locations and routing sends users to the nearest one. Anycast is also used by content delivery networks. See [[Content-Delivery-Networks]].

Maglev hashing is a consistent hashing method used by large balancers. It keeps distribution stable when the backend set changes, which matters when servers are added or removed frequently. Stable hashing reduces cache misses in backend caches.

Layer 7 balancers can route by host, path, header, or cookie. This enables blue-green deployments, where two versions run at once and traffic is shifted gradually. It also enables canary releases, where a small fraction of users see a new version. Security teams use these patterns to roll out changes safely and roll back quickly.

Trade-offs include complexity and state. A balancer that stores connection state must share it with a partner for failover, or traffic may reset when the active balancer fails.

## Common Misconceptions

- Misconception: a load balancer removes all downtime. Correction: it protects against backend failure, but the balancer itself and upstream dependencies can fail.
- Misconception: sticky sessions are required for stateful applications. Correction: they are one option; shared session storage is usually more robust.
- Misconception: layer 7 balancing is always better. Correction: it requires decryption and more processing; layer 4 is simpler and faster when path-based routing is unnecessary.
- Misconception: health checks prove an application is correct. Correction: they prove a path answered, not that business logic works.

## Worked Scenario: Testing Failover and Fairness in a Lab

An operator configures a load balancer with two Flask backends that return their name on `/whoami` and a minimal body on `/health`. The first test is distribution. A loop of twenty requests should produce roughly equal counts with round robin. If one backend receives almost everything, the operator checks whether the scheduler is set to least connections and whether one backend holds long-lived requests.

The second test is health. The operator stops the first backend and waits for the health check interval. The statistics page should mark it down. A further loop should send every request to the remaining backend. The operator then restarts the first backend and confirms it returns to the pool. If traffic does not resume, the health path may require authentication or depend on a resource that is unavailable during startup.

The third test is header handling. The operator sends a request with a forged `X-Forwarded-For` header through the balancer. The backend should see the address written by the balancer, not the forged value. If the forged value survives, any IP-based control in the application is unreliable. The operator changes the configuration to overwrite the header and retests.

The fourth test is failure behavior. The operator sends a request with an invalid framing header pair. The balancer should reject it before selecting a backend. If the balancer forwards it, both backends must reject it consistently. The operator confirms that neither backend returns a different status for the same message.

The fifth test is redundancy. A second balancer is configured with the same pool. The operator stops the active balancer and confirms traffic continues through the standby. If sessions are pinned to a backend, the operator verifies that a client keeps its session after the change. Where possible, sessions are moved to a shared store so any backend can serve any request.

The operator records every result with the command used and the observed status. This record becomes the baseline for later changes. When a configuration is modified, the same tests are repeated and differences are investigated. In security work, a load balancer is not trusted because it is internal. It is trusted because its behavior has been measured.

## Common Mistakes and How to Avoid Them

- Running a single balancer. Load balancing removes backend failure but creates a new single point of failure. Deploy a pair and test failover regularly.

- Trusting X-Forwarded-For from clients. An attacker who supplies this header may bypass rate limits based on address. Overwrite it at the balancer and configure applications to trust only the balancer.

- Sticky sessions as a substitute for shared state. Pinning a user to one server loses sessions when that server fails. Prefer a shared session store; use pinning only when the application cannot be changed.

- Exposing health endpoints publicly. A health page that reports dependency versions or database details gives an attacker a free map. Keep health checks minimal and reachable only from the balancer.

- Ignoring slow backends. A balancer that keeps sending traffic to a slow instance can amplify an outage. Tune health check timing and remove instances that exceed latency thresholds.

- Forgetting TLS configuration at the edge. A balancer that accepts old protocol versions exposes every user behind it. Use modern versions and test with a version scanner in the lab.

- Unequal limits across instances. Rate limits stored locally per backend produce inconsistent enforcement. Use a shared store so an attacker cannot spread requests across instances.

Each mistake maps to a measurable check: stop an instance and confirm traffic continues; send a forged forwarding header and confirm it is overwritten; request a health path from an unrelated host and confirm rejection. Recording these results turns a balancing configuration into verified evidence.

## Summary

A load balancer distributes requests across a server pool using an algorithm and health checks. Layer 4 balancers use transport details; layer 7 balancers use HTTP details. They improve availability and can absorb some attacks, but they introduce risks around forwarding headers, sticky sessions, and single points of failure. Use redundant balancers, overwrite client-supplied headers, keep health checks minimal, and enforce authorization in the application. The next note explains content delivery networks, which add caching at a global scale.

## References

- [HAProxy Documentation](https://docs.haproxy.org/) — HAProxy Technologies. Accessed 2026-11-26.
- [nginx Load Balancing](https://nginx.org/en/docs/http/load_balancing.html) — NGINX and F5. Accessed 2026-11-26.
- [Envoy Load Balancing](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancing) — The Envoy Authors. Accessed 2026-11-26.
- [Maglev: A Fast and Reliable Software Network Load Balancer](https://research.google/pubs/pub44824/) — Daniel E. Eisenbud et al., Google Research. Accessed 2026-11-26.
- [RFC 7239 Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239) — A. Petersson and M. Nilsson, RFC 7239 — RFC Editor. Accessed 2026-11-26.
- [OWASP Denial of Service Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Microsoft Learn: Azure Load Balancer overview](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview) — Microsoft. Accessed 2026-11-26.
