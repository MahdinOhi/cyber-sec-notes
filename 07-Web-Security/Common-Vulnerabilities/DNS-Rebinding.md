---
title: DNS Rebinding and SSRF
aliases:
  - DNS Rebinding
  - Rebinding SSRF Bypass
tags:
  - web-security
  - ssrf
  - dns
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# DNS Rebinding and SSRF

> [!info]+ Key idea
>
> DNS rebinding defeats a check that resolves a hostname once and then lets the HTTP client resolve it again. The first answer passes validation. A later answer points to a forbidden address. The fix is to connect using the exact address that was validated, or to cache a single validated answer for the whole request.

## 1. Fundamentals

### Definition

DNS rebinding is a technique where the answer for a hostname changes between two lookups. The Domain Name System (DNS) maps names to addresses. A record has a time-to-live (TTL), which is how long a resolver may cache the answer. When the TTL expires, a new answer can be returned.

In the SSRF context, rebinding is used to bypass a validator that resolves a name, checks the address, and then hands the original name to an HTTP client. The client performs a second resolution. If the attacker controls the DNS server for that name, the second answer can differ.

### Why rebinding works

Many validation flows look like this:

1. Read a hostname from input.
2. Resolve it and check that the address is public.
3. Pass the hostname string to an HTTP client.
4. The client resolves the hostname again.
5. The client connects to the second answer.

Steps 2 and 4 are separate resolution events. A low TTL allows the attacker to change the answer between them. The validator approves a public address; the client connects to a loopback or private address.

### Simple illustrative example

A lab DNS server is configured to answer first with a public test address and then with `127.0.0.1`. The validator sees the public address and approves. The client, resolving again, receives the loopback address and connects to a local mock service. This is a concept demonstration in a controlled lab. No real system is contacted.

### Terminology

- Time-to-live (TTL): the number of seconds a DNS answer may be cached.
- Rebinding: changing the answer returned for a name between lookups.
- Resolver cache: a local store of recent DNS answers.
- Time-of-check to time-of-use (TOCTOU): a flaw where the state checked earlier differs from the state used later.

### Importance

Rebinding makes naive address validation ineffective. It is a direct reason why [[IP-Address-Validation]] must be combined with connection-level controls. It also affects browser-based attacks, but this note focuses on the server-side case.

## 2. Technical internals

### DNS record lifecycle

```mermaid
sequenceDiagram
  participant A as Attacker controlled DNS
  participant V as Application validator
  participant C as HTTP client
  A->>V: First answer public address
  V->>V: Check passes
  A->>C: Second answer loopback address
  C->>C: Connect to loopback service
```

The diagram shows two answers from the same name. The validator and the client are separate consumers of DNS data. The TTL controls how quickly the change can happen.

### Resolver behavior

Operating systems and libraries cache DNS answers. A cache can prevent immediate rebinding, but the attacker can set a TTL of zero or one second. Once the cache expires, a new query returns the new answer. Some HTTP clients keep their own resolver cache, which may differ from the operating system cache. That difference adds another source of inconsistency.

### Multiple addresses

A DNS answer can contain multiple addresses. A validator that checks only the first address may approve the destination even if a later address is forbidden. The client is free to choose any address from the answer. Secure validation checks every address and rejects the destination if any is forbidden.

### Connection pinning

Connection pinning means using the validated numeric address for the socket while preserving the hostname for the `Host` header and TLS server name indication (SNI, the TLS field that tells a server which certificate to present). Pinning removes the second resolution. The client connects to exactly what was checked.

### Redirects and rebinding

A redirect creates a new destination and a new resolution. Even if the first connection is pinned, an automatic redirect can reintroduce the problem. Disable redirects or apply the full validation pipeline to every hop. [[URL-Parsing-SSRF]] covers the parsing side of that issue.

## 3. Security analysis

### Threat model

The attacker controls a DNS zone and can change records quickly. The attacker supplies a hostname to the application. The goal is to make the client connect to a forbidden address after validation has approved a different one.

### Attack surface

- Validators that resolve a name but pass the name, not the address, to the client.
- Validators that check one address from a multi-answer response.
- Clients that follow redirects without revalidation.
- Libraries with independent resolver caches.

### Root cause

The root cause is a time-of-check to time-of-use gap between validation and connection. The checked object and the connected object are different.

### Affected components

- DNS resolvers and caches.
- Validation functions.
- HTTP clients and their connection pools.
- Redirect handlers.

### Prerequisites

1. A user-controlled hostname reaches both a validator and a client.
2. The attacker can change the DNS answer.
3. The client performs its own resolution after validation.
4. The server can reach the rebound address.

### Mechanism

The attacker sets an initial answer that passes validation. When the client resolves the name, the answer has changed to a forbidden address. The client connects there. Because the validator approved the name, no further check occurs.

### Impact

- Bypass of private and loopback address blocks.
- Access to internal services and metadata endpoints.
- Defeat of logging that records only the first answer.

### Detection

Compare the address recorded during validation with the address in the actual network connection. A mismatch indicates a rebinding condition. In a lab, configure a controlled DNS server with a low TTL and observe whether the two values differ.

### Limitations

- Rebinding requires the attacker to control DNS for the supplied name. If the application uses a strict allowlist of fixed names, rebinding cannot help the attacker.
- Pinning to an address is strong, but TLS certificate validation must still use the original hostname. Otherwise the connection may fail or trust the wrong certificate.

## 4. Practical implementation

### Vulnerable Django pattern

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
import socket
import requests

def fetch(request):
    host = request.GET.get("host")
    ip = socket.gethostbyname(host)
    if ip.startswith("127.") or ip.startswith("10.") or ip.startswith("169.254."):
        return HttpResponse("Blocked", status=400)
    # The client resolves the name again here.
    response = requests.get(f"https://{host}/data", timeout=3)
    return HttpResponse(response.text)
```

The validator resolves the name, checks the answer, and then passes the name to `requests`, which resolves it again. A low-TTL record can change between the two steps.

Dependencies: Python 3.11, Django, `requests`. Install in the lab only.

### Corrected Django pattern with pinning

```python
# Lab-safe: validate and connect to one pinned address.
from django.http import HttpResponse, HttpResponseBadRequest
import socket
import requests

def fetch_pinned(request):
    host = request.GET.get("host", "")
    if not host or " " in host:
        return HttpResponseBadRequest("Invalid host")
    answers = socket.getaddrinfo(host, 443, type=socket.SOCK_STREAM)
    addresses = {info[4][0] for info in answers}
    if not addresses:
        return HttpResponseBadRequest("No address")
    for addr in addresses:
        if is_forbidden_address(addr):
            return HttpResponseBadRequest("Address not allowed")
    chosen = sorted(addresses)[0]
    safe_url = f"https://{chosen}/data"
    headers = {"Host": host}
    response = requests.get(
        safe_url,
        headers=headers,
        verify=True,
        allow_redirects=False,
        timeout=3,
    )
    return HttpResponse(response.text)
```

This version resolves once, checks every answer, and connects to one chosen address. The `Host` header preserves the original name for virtual hosting. Note that certificate verification against an IP address may fail; a production implementation should use a client that supports a separate TLS server name, such as `urllib3` with a custom `server_hostname`. That detail is noted here rather than hidden.

The helper `is_forbidden_address` is the same classification function from [[IP-Address-Validation]] and should use `ipaddress` properties rather than string prefixes.

### Corrected Express.js pattern

```javascript
// Lab-safe: resolve once, validate all answers, connect by address.
const dns = require("node:dns").promises;
const https = require("node:https");

app.get("/fetch-pinned", async (req, res) => {
  const host = String(req.query.host || "");
  if (!host || /\s/.test(host)) {
    return res.status(400).send("Invalid host");
  }
  const answers = await dns.lookup(host, { all: true });
  if (!answers.length || answers.some((a) => !isAllowedAddress(a.address))) {
    return res.status(400).send("Address not allowed");
  }
  const target = answers[0].address;
  const options = {
    host: target,
    port: 443,
    path: "/data",
    method: "GET",
    servername: host,
    headers: { Host: host },
    rejectUnauthorized: true,
  };
  const upstream = https.request(options, (up) => {
    let body = "";
    up.on("data", (chunk) => (body += chunk));
    up.on("end", () => res.send(body));
  });
  upstream.on("error", () => res.status(502).send("Upstream error"));
  upstream.end();
});
```

The Node.js version uses the built-in `https` module so that the connection address and the TLS server name can be set separately. The `servername` option keeps certificate validation tied to the original host. Dependencies are Node.js 20 or later and Express.

### Testing method

1. Set up a local DNS service in the lab that changes its answer after a short TTL.
2. Point the vulnerable endpoint at that name and observe that the second resolution reaches the loopback mock service.
3. Point the corrected endpoint at the same name and confirm that it rejects the forbidden answer or connects only to the pinned address.
4. Confirm that the `Host` header and TLS name still match the original hostname.
5. Label all observed output as illustrative.

## 5. Advanced topics

### Browser versus server rebinding

Browser-based DNS rebinding targets the Same-Origin Policy by making a malicious page appear to come from a local origin. Server-side rebinding targets a validation gap. Both rely on changing DNS answers, but the defenses differ. Browser defenses include origin checks and private network access controls; server defenses include pinning and egress filters.

### Interaction with caching layers

A web application may sit behind a cache that stores responses by URL. If the first response was fetched from a safe address and cached, later requests may be served from cache without any new resolution. This reduces rebinding opportunity but can create stale or misleading evidence during testing.

### Service mesh and identity

In a service mesh, connections are authenticated by workload identity rather than by address alone. A rebound connection still presents the identity of the calling service. If that identity is not authorized for the internal target, the attack fails even though the address check was bypassed. This is a strong defense in depth.

### Trade-offs

Pinning requires more complex HTTP client configuration and can break certificate verification if implemented poorly. Caching a validated answer for one request is simpler but must never extend beyond that request. Reusing a cached answer across requests reintroduces the time-of-check to time-of-use gap.

> [!note]+ Related notes
>
> Address classification in [[IP-Address-Validation]], parsing in [[URL-Parsing-SSRF]], internal targets in [[Internal-Network-Access-SSRF]], and layered defense in [[SSRF-Prevention-and-Detection]].

### Worked timing sequence (illustrative)

The following sequence is a lab model. It uses a local DNS service with a one-second time-to-live. No public name or real service is involved.

```text
t=0s   validator asks for lab.example.local
t=0s   DNS answers with a public documentation address
t=0s   validator checks the address and approves
t=1s   cache entry expires
t=1s   HTTP client asks for lab.example.local
t=1s   DNS answers with a loopback address
t=1s   client connects to the loopback mock service
```

The critical gap is between the two lookups. A longer cache lifetime reduces the chance of a change but does not remove it. An attacker controls the record and can wait. A defense that depends on cache timing is not a defense.

```text
t=0s   validator resolves and checks all answers
t=0s   application opens a socket to the validated address
t=0s   client uses that socket with the original Host header
```

The second trace shows the pinned design. There is only one resolution event. The hostname is still used for the `Host` header and for TLS certificate validation, but it is not resolved again.

### Why a firewall does not fix this

A firewall sees an outbound connection from the web server to an internal address. From the firewall's point of view, that connection is normal because the web server legitimately calls internal services. The firewall cannot know that the destination was chosen by an outside user. A network policy that allows the web server to reach an internal API also allows a rebound connection to that API. Application-level authorization or a default-deny egress rule is needed.

### TLS considerations

Pinning an address creates a certificate problem. A certificate is issued for a hostname, not for an address. If a client connects to an address but verifies the certificate against that address, verification fails. The correct approach is to connect to the address while telling the TLS layer the original hostname through a server name field. Python's standard library does not expose this conveniently, so a maintained client such as `urllib3` with a custom server name is often used. Node.js exposes a `servername` option on TLS request options.

Never disable certificate verification to make pinning work. That would replace one vulnerability with another. If a clean pinning implementation is too complex, use an indirect reference so that no hostname is supplied by the client at all.

### Detection engineering

A useful detection rule compares two values for the same request: the address recorded by the validator and the address in the network flow log. A mismatch is a rebinding indicator. A second rule counts DNS lookups for the same hostname from one process within a short window. Many lookups followed by connections to different addresses are suspicious.

In a lab, enable verbose DNS logging on the resolver and correlate it with application logs. Confirm that the corrected implementation produces exactly one lookup per logical request. This is a concrete verification step rather than an assumption.

### Common mistakes

- Assuming a low time-to-live is required. A long time-to-live only delays the change.
- Checking a single DNS answer when several are returned.
- Passing the hostname back to a high-level HTTP client after validation.
- Disabling TLS verification to simplify address pinning.
- Forgetting redirects, which create a fresh resolution.
- Treating rebinding as a browser-only problem.

> [!note]+ Related notes
>
> Parsing in [[URL-Parsing-SSRF]], address rules in [[IP-Address-Validation]], internal targets in [[Internal-Network-Access-SSRF]], and layered defense in [[SSRF-Prevention-and-Detection]].

### Historical background of rebinding research

DNS rebinding was first studied as a browser attack. A malicious page could change the address of its own hostname so that the browser treated a local service as same-origin. Researchers later applied the same idea to server-side validation gaps. A validator that resolved a hostname once and then passed the name to a client could be defeated by a second answer.

The rise of low-cost DNS hosting and short time-to-live records made the technique practical. Defenders responded with address pinning, connection reuse, and strict allowlists. Cloud providers and browser vendors added private-network access controls. The server-side fix remains an application responsibility because the application chooses the destination.

### Worked lab exercise with a local DNS service

A learner configures a local DNS service that answers a lab hostname with a public documentation address on the first query and a loopback address on the second. A vulnerable Django view resolves the name, checks the answer, and then passes the name to an HTTP client. The learner confirms that the client connects to the loopback mock service.

The corrected view resolves once, checks every answer, and connects to the pinned address while preserving the original hostname for the Host header. The learner confirms that only one DNS query occurs. A request to the same hostname shortly afterwards still produces a fresh query, which is expected because pinning is per request.

The exercise is repeated in Express.js using the built-in HTTPS module with a separate server name. All values are local. Output is labelled illustrative. No public DNS name is used.

### Operational guidance

Log both the address used for validation and the address in the network flow. A difference is a rebinding indicator. Count DNS lookups per logical request. More than one lookup for the same destination may indicate a gap. Where an HTTP client keeps its own resolver cache, document it so that the log interpretation is clear.

An indirect reference removes the problem entirely. If the client sends a key that maps to a fixed address, there is no hostname to rebind. Use this design where the feature permits.

### Research and trade-offs

Research shows that caching answers reduces but does not remove rebinding risk because the attacker controls the time-to-live. Pinning is the reliable server-side fix. The trade-off is complexity in TLS configuration, because certificate validation must still use the hostname. A separate server name field solves this in modern clients. If pinning is too complex, an allowlist of fixed destinations is the simpler alternative.

### Residual risk and review cadence

Pinning removes the second resolution for one request, but a redirect or a new logical request creates a new decision. Revalidate at every hop and never reuse a validated answer beyond the request that produced it. Caching a result across requests reintroduces the original gap.

Review the HTTP client configuration whenever it is upgraded. Some clients change resolver behaviour between versions. Re-run the lab test with the short time-to-live DNS service after each upgrade and confirm that only one lookup occurs per logical request.

### Final note

Rebinding is a time-of-check to time-of-use problem in a networked setting. Any design that separates the decision from the connection leaves room for the answer to change. Collapse the two into one operation, or remove the hostname from the trust path entirely. The lab exercise in this note makes the gap visible and gives a concrete way to verify that a fix holds after a library upgrade.

## References

- [RFC 1035: Domain Names Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [Node.js dns documentation](https://nodejs.org/api/dns.html) — Node.js contributors. Accessed 2026-11-26.
- [Node.js https documentation](https://nodejs.org/api/https.html) — Node.js contributors. Accessed 2026-11-26.
- [Python socket documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
