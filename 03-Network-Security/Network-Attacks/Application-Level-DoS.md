---
title: Application-Level Denial of Service
aliases:
  - Layer 7 DoS
  - Application DoS
  - Expensive Request Attack
tags:
  - network-security
  - denial-of-service
  - application-security
  - layer-7
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Application-Level Denial of Service

> [!info]+ Key idea
>
> An application-layer DoS attack makes the application do too much work per request. Expensive endpoints, catastrophic regular expressions, complex queries, and cache-bypassing URLs all exploit the same asymmetry: a few attacker bytes trigger a large amount of server computation.

## 1. Definition and distinction from other DoS classes

Application-layer denial of service targets the application and its dependencies — web servers, application frameworks, search indexes, and databases — rather than the network link or the TCP stack. The traffic is often well-formed, uses legitimate protocols, and may come from real browsers in a botnet, which makes it hard to separate from genuine users.

[[DoS-Fundamentals]] classifies attacks by the resource they exhaust. [[HTTP-Flood]] covers high-rate and slow HTTP request floods. This note concentrates on why some requests are disproportionately expensive and how to detect and reduce that cost.

> [!warning+] Authorised use only
>
> All examples are for analysis and defence in a lab you own. Do not send test requests to public applications. Use prepared captures, mock applications, or a private `192.168.56.0/24` lab.

## 2. Request fields that drive cost

HTTP is specified in RFC 9110 (semantics) and RFC 9112 (HTTP/1.1). The following request components influence how much work the server performs.

| Component | Example | Cost effect |
|---|---|---|
| Method | `GET`, `POST`, `PUT` | Methods that write or search usually cost more |
| Request target / URI | `/api/search?q=...` | Identifies the endpoint; query string can defeat caching |
| Query parameters | `?sort=date&page=99999` | Deep pagination or broad searches increase database work |
| Request body | JSON or form data | Large or deeply nested bodies increase parsing cost |
| `Content-Type` | `application/json` | Determines which parser runs |
| `Accept-Encoding` | `br`, `gzip` | Compression costs CPU per response |
| `Cache-Control` | `no-cache` | Can force the server or proxy to regenerate content |
| `Authorization` / Cookie | token or session | Triggers authentication and session-store lookups |
| `User-Agent` | browser string | Used by defenders, but trivially forged by attackers |

## 3. Where the cost comes from

### 3.1 Expensive endpoints

Some endpoints are naturally costly: full-text search, report generation, image resizing, password verification with a deliberately slow hash, exports, and path-finding. If such an endpoint is reachable without strong rate limits, a small number of requests can consume a large share of CPU.

### 3.2 Catastrophic regular expressions

A regular expression can take time that grows exponentially with input length when it contains nested repetition, for example a pattern like `(a+)+$` applied to a long string of `a` characters followed by a non-matching character. This is called catastrophic backtracking or ReDoS (regular expression denial of service), catalogued as CWE-1333. A single short HTTP request can occupy a CPU core for a long time if it reaches such a pattern in a router, validator, or log parser.

### 3.3 Query complexity

Databases can be forced into expensive work through unbounded queries: missing indexes, leading-wildcard `LIKE` searches, deep pagination, nested GraphQL queries, and joins across large tables. The application may be healthy while the database is saturated. In GraphQL and similar APIs, a client can request deeply nested object graphs, so query depth and cost must be bounded.

### 3.4 Cache evasion

Caching is one of the strongest defences because a cached response costs almost nothing. Attackers therefore make each request look unique: random query strings, unique cache-busting parameters, `Cache-Control: no-cache`, or POST requests that are not cached by default. Defenders must measure the cache-hit ratio as a security signal, not only a performance metric.

```mermaid
flowchart LR
    R["Incoming request"] --> WAF{"WAF / rate limit"}
    WAF -->|"allowed"| C{"Cache hit?"}
    C -->|"yes"| F["Cheap cached response"]
    C -->|"no"| APP["Application worker"]
    APP --> RE["Regex / parsing"]
    APP --> DB["Database query"]
    DB --> GEN["Generate response"]
    GEN --> OUT["Response to client"]
    B["Attacker with unique URLs"] -.->|"forces miss"| C
```

The diagram shows that the only cheap path is a cache hit. Every other path consumes application or database resources, and the attacker deliberately steers traffic there.

## 4. Normal versus abnormal behaviour

A normal application sees a mix of endpoints, a stable cache-hit ratio, and request costs that fit its capacity plan. An attack shows:

- A large share of requests to one expensive endpoint.
- Many unique URIs or query strings, producing a falling cache-hit ratio.
- Request bodies or parameters with unusually long or repetitive values.
- A rising p95 or p99 request latency while overall request rate may be unremarkable.
- Database connection pools fully utilised and slow-query counts increasing.

## 5. Illustrative cost calculations

All numbers are invented lab examples.

```text
Server capacity: 4 CPU cores = 4 CPU-seconds per second

Endpoint A (cached static):   0.5 ms CPU -> 200 requests = 0.10 CPU-s/s
Endpoint B (search):          50 ms CPU  -> 200 requests = 10.0 CPU-s/s
Endpoint C (regex on input): 200 ms CPU  -> 20 requests  = 4.0 CPU-s/s

At 200 requests/s to endpoint B, demand (10 CPU-s/s) exceeds capacity (4 CPU-s/s)
by 2.5x -> queue grows, latency rises, requests time out.

Cache effect:
  Without cache: 1000 requests x 50 ms = 50 CPU-s/s
  With 90% hit rate: 100 cache misses x 50 ms = 5 CPU-s/s (plus cheap hits)
  Attacker forcing 99.9% miss rate: 999 misses x 50 ms = ~50 CPU-s/s
```

The cache example shows why cache evasion is so effective: moving the hit rate from 90% to 0.1% restores almost the full cost.

## 6. Weaknesses exploited

- No per-user or per-IP limit on expensive operations.
- Unbounded input length reaching regular expressions or parsers.
- Queries without depth, complexity, or result-size limits.
- Caches that can be trivially bypassed.
- Authentication that is itself expensive and callable without throttling.
- Reliance on `User-Agent` or other forgeable headers for bot detection.

## 7. Impact

- Application timeouts and refused requests for legitimate users.
- Database saturation affecting unrelated features that share the database.
- Increased infrastructure cost when autoscaling responds to attack load.
- Loss of trust when a service appears unreliable.

## 8. Detection

Combine network and application telemetry.

- Web server or reverse-proxy logs: request rate per URI, per client, and per query-string pattern.
- Application metrics: latency percentiles, worker utilisation, queue depth.
- Cache metrics: hit ratio and eviction rate.
- Database metrics: slow queries, connection pool utilisation, query count per endpoint.
- Security tooling: WAF alerts for anomalous parameter length or repeated expensive endpoints.

Suricata rule concept for many requests to a search endpoint from one source:

```text
alert http any any -> $HOME_NET any (msg:"LAB Possible expensive endpoint abuse"; http.uri; content:"/api/search"; threshold: type both, track by_src, count 30, seconds 30; sid:900060; rev:1;)
```

Purpose: alert when one source calls the expensive endpoint more than 30 times in 30 seconds. `http.uri` selects the URI buffer and `content` matches the path. Privileges: read access to the interface with HTTP app-layer parsing enabled. Expected output: alerts with source address and URI. Common error: legitimate power users and internal monitoring can trigger it; build a per-endpoint baseline and whitelist known clients. Verify with a prepared PCAP.

For ReDoS specifically, a WAF or application rule can flag unusually long or highly repetitive parameter values; the definitive test is measuring request duration in a staging environment with a timeout, never against production.

## 9. Prevention and mitigation

- Put expensive endpoints behind authentication and strict per-user rate limits.
- Cap input length and use regular expressions without nested repetition; prefer linear-time matching where possible and enforce regex timeouts.
- Limit query depth, result size, and pagination depth; add indexes for common search patterns.
- Cache aggressively and make cache keys ignore irrelevant random parameters.
- Use a reverse proxy or content delivery network and a WAF with bot detection ([[DDoS-Mitigation]]).
- Set request timeouts and circuit breakers so one slow endpoint cannot consume all workers.
- Autoscale with care: scaling during an attack can increase cost without improving service if the bottleneck is the database.

Illustrative application-side configuration for a lab reverse proxy that limits requests to an expensive endpoint. Using nginx syntax:

```nginx
limit_req_zone $binary_remote_addr zone=search_limit:10m rate=2r/s;

server {
    listen 80;
    server_name lab.example.local;

    location /api/search {
        limit_req zone=search_limit burst=5 nodelay;
        proxy_pass http://127.0.0.1:8080;
    }
}
```

`limit_req_zone` defines a shared memory zone keyed by client address with a rate of 2 requests per second; `burst=5` allows short spikes and `nodelay` serves them without waiting. Warn: this is access-affecting and can throttle legitimate users behind a shared NAT address; test in the lab and monitor 503 responses. Verify with `nginx -t` and controlled requests from one lab host.

## 10. Engineering depth and current practice

Effective defence treats cost as a first-class metric. Teams profile endpoints by CPU time per request, set budgets, and alert when actual cost per request drifts from the baseline — a sign of cache evasion or a newly expensive code path. Bot management distinguishes automated from human clients using TLS fingerprinting, behaviour, and challenge responses, but these techniques have privacy and accessibility trade-offs and should be tuned carefully. Query-cost analysis for GraphQL and strict input validation for regular expressions are application-level controls that no network device can replace. The broader lesson is that application availability is an application design property, not only a network defence problem.

## 11. Related notes

- [[HTTP-Flood]] — request floods and Slowloris at the connection level.
- Companion defences: [[DDoS-Detection]], [[DDoS-Mitigation]].
- [[Resource-Exhaustion]] — CPU and memory exhaustion from a host perspective.
- [[Web-Application-Firewalls]] — planned Module 3 defence detail.
- [[DoS-Fundamentals]] — classification and capacity maths.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-23.
- [CWE-1333: Inefficient Regular Expression Complexity](https://cwe.mitre.org/data/definitions/1333.html) — MITRE, current. Accessed 2026-11-23.
- [OWASP: Denial of Service](https://owasp.org/www-community/attacks/Denial_of_Service) — OWASP, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/suricata-7.0.0/) — Open Information Security Foundation, 7.x. Accessed 2026-11-23.
- [nginx documentation: ngx_http_limit_req_module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) — F5/Nginx, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Endpoint Denial of Service, T1499](https://attack.mitre.org/techniques/T1499/) — MITRE, current. Accessed 2026-11-23.
