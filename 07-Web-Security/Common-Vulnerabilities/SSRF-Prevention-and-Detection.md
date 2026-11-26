---
title: SSRF Prevention and Detection
aliases:
  - SSRF Prevention
  - SSRF Detection
tags:
  - web-security
  - ssrf
  - defense
  - detection
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# SSRF Prevention and Detection

> [!info]+ Key idea
>
> SSRF is best prevented by removing user control over destinations, then enforcing an allowlist, then blocking dangerous address ranges at the network layer. Detection completes the design by logging the resolved address and alerting on outbound connections to internal or link-local ranges.

## 1. Fundamentals

### Defense layers

No single control stops every SSRF variant. Effective defense uses several layers, each covering the gaps of the others.

1. Remove user control where possible by using indirect references.
2. Validate the parsed destination and resolve addresses safely.
3. Disable redirects or revalidate every hop.
4. Apply egress filtering at the network layer.
5. Require authentication on internal services.
6. Log and alert on suspicious outbound traffic.

This is a defense-in-depth model. Each layer reduces risk even if another layer fails.

### Prevention versus mitigation

Prevention removes the vulnerability. Mitigation reduces the impact when prevention is incomplete. An allowlist that removes user control is prevention. A firewall that blocks link-local addresses is mitigation because the application may still be flawed but the damage is limited.

### Simple example

A URL preview feature can be redesigned. Instead of accepting a URL, it accepts a key such as `notes` or `status`. The server looks up the key in a fixed table and fetches the stored destination. The attacker no longer chooses any destination. This is the strongest form of prevention and is called an indirect reference pattern.

### Importance

SSRF appears in the OWASP Top 10 2025 under A01 Broken Access Control. It was A10 in 2021. The OWASP API Security Top 10 2023 lists it as API7. Understanding current category mapping prevents confusion when reading older material.

## 2. Technical internals

### Control points in the request lifecycle

```mermaid
flowchart TD
  A["User input"] --> B{"Can input be replaced by a key?"}
  B -->|Yes| C["Indirect reference and fixed destination"]
  B -->|No| D["Parse URL with one trusted parser"]
  D --> E["Restrict scheme host and port"]
  E --> F["Resolve all addresses and classify"]
  F --> G["Connect to pinned address"]
  G --> H{"Redirect returned?"}
  H -->|Yes| I["Revalidate or stop"]
  H -->|No| J["Return response"]
  C --> K["Egress filter enforces network policy"]
  G --> K
```

The diagram places controls at the points where they can actually work. The egress filter is shown as a parallel control because it applies after application logic.

### Indirect references

An indirect reference maps a short key to a fixed destination stored on the server. The client sends the key, not the URL. This removes the attacker's ability to influence the destination. It also simplifies logging and auditing because all destinations are known in advance.

### Allowlist design

When a URL must be accepted, use a positive allowlist:

- Allow only HTTPS.
- Allow only exact hostnames that are required.
- Allow only expected ports.
- Reject user information in the authority.
- Normalize the URL before comparison.
- Reconstruct the URL from validated parts before connecting.

A deny list that blocks a few strings is weaker because new representations and new internal services appear over time.

### Address policy

Resolve the hostname and classify every returned address with a trusted library. Reject loopback, private, link-local, unspecified, and reserved ranges. Connect to the validated address. Details are in [[IP-Address-Validation]] and [[DNS-Rebinding]].

### Redirect handling

Automatic redirects create a second destination. The safest option is to disable them. If redirects are required, cap the number of hops, revalidate every hop with the full policy, and never leak response bodies from a hop that fails validation.

### Egress filtering

An egress filter is a network rule that restricts outbound traffic from a host or zone. A default-deny posture permits only known destinations. This protects against application flaws and against other compromised processes on the same host. It must be maintained alongside the application allowlist.

## 3. Security analysis

### Threat model

The attacker controls a destination input and may control DNS and redirects. The defender controls application validation, network policy, internal service authentication, and monitoring. The attacker wins if any path lets a request reach a forbidden destination with useful data returned.

### Attack surface

- All URL-accepting endpoints.
- Redirect chains.
- DNS answers and caching.
- Alternative address notations.
- Header injection that changes host routing.

### Root cause

The root cause is untrusted destination selection combined with implicit trust placed on the server's network position. Prevention removes the untrusted selection; mitigation reduces the value of the implicit trust.

### Affected components

- Application code and validation helpers.
- HTTP client configuration.
- Network firewall and proxy rules.
- Internal services and their authentication.
- Logging and alerting systems.

### Prerequisites for a successful attack

1. A user-influenced destination reaches a request sink.
2. Validation is missing or bypassable.
3. Egress rules permit the destination.
4. The target returns useful data or performs a useful action.

### Impact of failures

Failures range from internal information disclosure to credential theft and lateral movement. Metadata exposure is the highest-impact case and is covered in [[Cloud-Metadata-Endpoints]].

### Detection strategy

Detection should answer three questions:

- What destination was requested?
- What address was actually connected to?
- Did the connection cross into a forbidden range?

Application logs should record all three. Network logs should record outbound flows from web servers. Alerts should trigger on connections to loopback, private, or link-local ranges from public-facing processes.

### Limitations

- Application logs can be manipulated if the input is logged before validation.
- Network logs may not include the original hostname.
- Blind SSRF may produce no response body but still generates network flows, which is why network logging matters.

## 4. Practical implementation

### Vulnerable baseline in Django

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
import requests

def fetch(request):
    response = requests.get(request.GET.get("url", ""), timeout=3)
    return HttpResponse(response.text)
```

This is the starting point. It has no scheme check, no host check, no address check, and default redirect following.

### Layered corrected implementation in Django

```python
# Lab-safe layered defense.
from urllib.parse import urlsplit
from django.http import HttpResponse, HttpResponseBadRequest
import ipaddress
import requests

ALLOWED_HOSTS = {"notes.example.local", "status.example.local"}

def destination_is_allowed(raw):
    parts = urlsplit(raw)
    if parts.scheme != "https" or not parts.hostname:
        return None
    if parts.username or parts.password:
        return None
    if parts.hostname.lower() not in ALLOWED_HOSTS:
        return None
    if parts.port not in (None, 443):
        return None
    try:
        literal = ipaddress.ip_address(parts.hostname)
    except ValueError:
        pass
    else:
        if literal.is_private or literal.is_loopback or literal.is_link_local:
            return None
    return parts

def fetch_safe(request):
    parts = destination_is_allowed(request.GET.get("url", ""))
    if parts is None:
        return HttpResponseBadRequest("Destination not allowed")
    canonical = f"https://{parts.hostname}/{parts.path.lstrip('/')}"
    response = requests.get(canonical, allow_redirects=False, timeout=3)
    return HttpResponse(response.text)
```

The function checks scheme, user information, exact hostname, port, and literal address classification. It reconstructs a canonical URL from validated parts. Redirects are disabled. Add DNS resolution checks from [[IP-Address-Validation]] for the hostname case.

### Layered corrected implementation in Express.js

```javascript
// Lab-safe layered defense.
const ALLOWED_HOSTS = new Set(["notes.example.local", "status.example.local"]);

function destinationIsAllowed(raw) {
  let parsed;
  try {
    parsed = new URL(raw);
  } catch {
    return null;
  }
  if (parsed.protocol !== "https:") return null;
  if (parsed.username || parsed.password) return null;
  if (!ALLOWED_HOSTS.has(parsed.hostname.toLowerCase())) return null;
  if (parsed.port && parsed.port !== "443") return null;
  return parsed;
}

app.get("/fetch-safe", async (req, res) => {
  const parsed = destinationIsAllowed(req.query.url);
  if (!parsed) return res.status(400).send("Destination not allowed");
  const canonical = `https://${parsed.hostname}/${parsed.pathname.replace(/^\/+/, "")}`;
  const result = await fetch(canonical, { redirect: "manual" });
  res.type("text/plain").send(await result.text());
});
```

Dependencies are Node.js 20 or later and Express. The safe handler uses one parser for both validation and connection and disables redirects.

### Illustrative egress rule

The following conceptual rule shows the intent of a default-deny egress policy. Syntax varies by platform, so verify in official documentation.

```text
# Illustrative policy text, not a vendor command.
deny outbound to 127.0.0.0/8
deny outbound to 10.0.0.0/8
deny outbound to 172.16.0.0/12
deny outbound to 192.168.0.0/16
deny outbound to 169.254.0.0/16
allow outbound to approved service addresses only
```

The rule blocks loopback, private, and link-local ranges, then permits only named services. This is illustrative configuration text and was not applied to any system.

### Detection query concept

A log analytics rule can flag any outbound connection from a web process to a forbidden range. The rule should use the resolved address, not the hostname. It should also flag a high number of distinct destination ports from one process in a short window, which may indicate scanning.

### Testing method

1. In the lab, start a local mock service and a URL fetch endpoint.
2. Confirm that the vulnerable endpoint reaches the mock service.
3. Confirm that the corrected endpoint rejects arbitrary destinations and redirects.
4. Confirm that logging records the requested URL and, where available, the resolved address.
5. Label all outputs as illustrative.

## 5. Advanced topics

### Secure development lifecycle

Add a design rule that outbound destinations must come from configuration or an allowlist. Add a code review checklist item for redirect handling. Add unit tests that assert rejection of loopback, private, and link-local destinations in multiple notations. Track SSRF sinks in a software inventory so that new features are reviewed.

### Automation

Static analysis can trace data flow from request parameters to HTTP client calls. Dynamic testing can submit a set of equivalent destination strings and assert consistent rejection. Dependency scanning does not detect SSRF because the defect is in application logic, not in a library version.

### Enterprise architecture

Centralize outbound traffic through an authenticated proxy. Give each service a workload identity and authorize destinations per identity. Combine this with a service mesh and mutual TLS so that internal services reject callers without the right identity, regardless of address.

### Monitoring maturity

A mature program correlates application logs, DNS logs, and network flow logs. A single rejected request is noise. A pattern of many rejected destinations, especially across ports, is a signal. Alert thresholds should be tuned in a lab to avoid false positives from legitimate health checks.

### Trade-offs

Indirect references are strongest but reduce flexibility. General URL fetch features are flexible but require many controls. Default-deny egress is secure but needs careful maintenance to avoid breaking legitimate integrations. The right balance depends on how much the application truly needs arbitrary destinations.

> [!note]+ Related notes
>
> Overview in [[SSRF-Fundamentals]], server requests in [[Server-Side-Network-Requests]], parsing in [[URL-Parsing-SSRF]], address checks in [[IP-Address-Validation]], rebinding in [[DNS-Rebinding]], internal access in [[Internal-Network-Access-SSRF]], and metadata in [[Cloud-Metadata-Endpoints]].

### Illustrated request trace before and after controls

The following lab trace shows how layered controls change the outcome. No real host is contacted.

```http
GET /fetch?url=http://127.0.0.1:9000/admin HTTP/1.1
Host: lab.example.local
```

Before controls, the application fetches the destination and returns the mock service response. After controls, the same request meets the allowlist check and stops.

```http
HTTP/1.1 400 Bad Request
Content-Type: text/plain

Destination not allowed
```

The rejection is uniform. It does not reveal which check failed. Uniform errors reduce the side channel that an attacker could use to map the policy.

```http
GET /fetch?service=public-notes HTTP/1.1
Host: lab.example.local
```

This request uses an indirect reference. The server maps the key to a fixed destination. No user-controlled value reaches the HTTP client. This is the preferred design.

### Control inventory by layer

| Layer | Control | What it stops |
|---|---|---|
| Design | Indirect reference | All destination selection by the user |
| Application | Scheme and host allowlist | Unexpected schemes and hosts |
| Application | Address classification | Loopback, private, and link-local targets |
| Application | Redirect policy | Second-hop destination changes |
| Runtime | Timeouts and size limits | Resource exhaustion and slow targets |
| Network | Default-deny egress | Destinations missed by application logic |
| Service | Mutual authentication | Requests that rely on source-address trust |
| Platform | Token-based metadata | Simple metadata disclosure |
| Monitoring | Address-aware logging | Undetected probing and rebinding |

A control at a higher layer does not make lower layers unnecessary. A design change can be bypassed by a new feature. An egress rule can be misconfigured. Logging is what reveals that either happened.

### Verification questions for a code review

1. Does any request parameter, header, or body field reach an HTTP client call?
2. Which parser validates the value, and which parser does the client use?
3. Are redirects enabled? If so, is every hop revalidated?
4. Are DNS answers checked in full, and is the connection pinned?
5. What ranges can the process reach at the network layer?
6. Which internal services trust the web server's source address?
7. Is metadata access hardened on the host?
8. Does logging record the resolved address?
9. Is there a test that covers an internal destination and a redirect?
10. Who maintains the allowlist when a new integration is added?

Answering these questions produces a clear picture of residual risk. Unanswered questions are findings, not assumptions.

### Building a regression suite

Maintain a local suite of harmless cases: a loopback destination, a private address, a link-local address, an alternate address notation, a redirect to a disallowed host, a duplicate query parameter, and a hostname with a low time-to-live in a lab DNS service. Every change to fetch logic should run this suite. Add a case for each new bypass discovered during research. The suite turns a one-time fix into a durable control.

### Trade-offs in practice

Indirect references are strongest but require a catalogue of allowed destinations. A general URL fetch is flexible but needs all remaining layers. Default-deny egress is secure but needs careful change management. Organizations usually choose a hybrid: strict indirect references for common features, a tightly controlled general fetch for advanced features, and network controls behind both.

> [!note]+ Related notes
>
> Overview in [[SSRF-Fundamentals]], server requests in [[Server-Side-Network-Requests]], parsing in [[URL-Parsing-SSRF]], address checks in [[IP-Address-Validation]], rebinding in [[DNS-Rebinding]], internal targets in [[Internal-Network-Access-SSRF]], and metadata in [[Cloud-Metadata-Endpoints]].

### Historical background of SSRF defenses

SSRF was recognised early as a consequence of fetch features that accepted user URLs. Initial defenses focused on blocking a few strings such as loopback addresses. Those defenses failed because one address has many textual forms and because DNS answers can change. The next generation of controls added address classification and redirect policies.

Cloud platforms changed the stakes when metadata services became a high-value target. Providers introduced token-based metadata access and hop limits. Application defenders responded with egress filtering and allowlists. The current guidance is layered: remove user control where possible, enforce a destination policy, restrict network egress, authenticate internal services, and monitor outbound traffic.

The OWASP Top 10 2021 had a dedicated A10 Server Side Request Forgery category. The 2025 release places SSRF inside A01 Broken Access Control. The OWASP API Security Top 10 2023 keeps it as API7. These mappings matter when reading older reports.

### Worked lab exercise for layered defense

A learner runs a local application with a URL fetch endpoint and a mock internal service. The vulnerable version accepts any destination. The learner confirms that a loopback address is fetched and returned. The learner then adds a scheme and host allowlist and confirms that the same request is rejected.

Next the learner adds address classification and a redirect policy. A request to an allowed host that redirects to a loopback address is now stopped. The learner adds a DNS name with a short time-to-live and confirms that pinning prevents a second resolution. Finally, an illustrative egress rule blocks internal ranges even if application checks are disabled.

For each layer, the learner records which request was stopped and by which control. Output is labelled illustrative. No public host is contacted. The exercise shows that each layer catches a different bypass.

### Operational guidance

Maintain a registry of approved outbound destinations for every application. Review it quarterly. Remove destinations that are no longer used. Require an owner and a business reason for each entry. This turns the allowlist from a forgotten configuration into a managed asset.

Alert on outbound connections from public-facing processes to internal ranges. Tune the rule in a lab first, because health checks and logging systems may generate legitimate traffic. Correlate network flows with application requests so that responders can identify the input that caused a connection.

### Research and trade-offs

Research on SSRF has moved toward identity-based service access and centralised egress proxies. A service mesh can reject a request from a caller that lacks the right workload identity, even if the address is reachable. This reduces reliance on application validation. The trade-off is platform complexity. Smaller teams may start with application allowlists and egress rules, then adopt identity-based controls as the architecture grows.

### Threat model summary

The asset is internal network access and the credentials available on the server. The attacker controls a destination input. The entry point is any outbound request sink. The assumption that fails is that a request made by the server is trusted.

The threat actor may be an external user or a compromised client. The attacker's capability is choosing a destination and observing responses or timing. The impact ranges from information disclosure to credential theft and lateral movement.

The defender's controls are indirect references, destination allowlists, address classification, redirect policy, egress filtering, internal authentication, and monitoring. Each layer covers a different failure.

Verification evidence includes a layered lab exercise showing which control stopped each request, an up-to-date destination registry, and detection rules tuned in a lab. Keep these records with the application's security documentation.

## References

- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/Top10/2023/en/) — OWASP. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [Python requests documentation: redirects](https://requests.readthedocs.io/en/latest/user/quickstart/#redirection-and-history) — Requests contributors. Accessed 2026-11-26.
- [Node.js fetch documentation](https://nodejs.org/api/globals.html#fetch) — Node.js contributors. Accessed 2026-11-26.
