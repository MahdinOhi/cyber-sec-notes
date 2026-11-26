---
title: Server-Side Network Requests
aliases:
  - Server-Side Networking
  - Outbound Server Requests
tags:
  - web-security
  - ssrf
  - networking
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Server-Side Network Requests

> [!info]+ Key idea
>
> A server-side network request is any connection that an application process starts from the server rather than from the browser. Because the browser's same-origin rules do not apply to the server, these requests can reach internal hosts, non-HTTP services, and metadata endpoints. Understanding this mechanism is the foundation for Server-Side Request Forgery.

## 1. Fundamentals

### Definition

A server-side network request is an outbound connection initiated by code running on the web server. The destination may be a public API, an internal microservice, a database, a cache, or any other network service. The request carries the server's network identity. It is not subject to the browser security model.

The contrast with a browser request is important. A browser enforces the Same-Origin Policy (a rule that limits how a document from one origin interacts with resources from another origin) and Cross-Origin Resource Sharing (a mechanism that lets a server permit cross-origin reads). A server has no such limits. It can connect to any address its operating system can route to.

### Why servers make outbound requests

Servers initiate requests for many reasons:

- Server-side rendering, where the server fetches data before producing HTML.
- API aggregation, where one endpoint combines results from several backends.
- Webhook delivery and verification.
- Image, PDF, and video processing from remote sources.
- Health checks and service discovery.
- Authentication token exchanges with an identity provider.
- Content import from external feeds.

Each case creates a sink (a place where input becomes a network action). If the destination is influenced by a user, the sink is a candidate for SSRF.

### Simple example with a local mock service

Consider a lab where an application fetches an avatar image. The browser sends `GET /avatar?src=http://127.0.0.1:9000/user.png`. The server connects to the local mock service on port 9000 and returns the bytes. The browser never contacts port 9000 directly. The server acts as a broker.

This example is illustrative. The mock service exists only in the lab.

### Terminology

- Outbound or egress: traffic that leaves the server.
- Inbound or ingress: traffic that arrives at the server.
- Loopback interface: a virtual network interface pointing to the local machine.
- Link-local address: an address valid only on a single network segment, such as `169.254.0.0/16`.
- Private address: an address reserved for internal networks, defined in RFC 1918 for IPv4.
- Port: a number that identifies a service on a host.
- Socket: an endpoint for a network connection, defined by an address and a port.

### Importance

Server-side requests are a normal and necessary part of web applications. The security problem is not the request itself. The problem is letting untrusted data choose the destination. [[SSRF-Fundamentals]] introduces that problem; this note explains the networking mechanics behind it.

## 2. Technical internals

### Lifecycle of an outbound request

```mermaid
flowchart TD
  A["Application reads input value"] --> B["Build destination string"]
  B --> C["Parse string with URL library"]
  C --> D["Resolve hostname with DNS"]
  D --> E["Check policy or allowlist"]
  E --> F["Open socket to address and port"]
  F --> G["Optional TLS handshake"]
  G --> H["Send request headers and body"]
  H --> I["Read response bytes"]
  I --> J["Return or process response"]
```

The diagram places the policy check after parsing but before the socket opens. In real applications the check is often earlier or missing. A key detail is that DNS resolution happens between parsing and connecting. A name can resolve differently at those two moments, which is the basis of [[DNS-Rebinding]].

### DNS resolution

When the destination is a hostname, the operating system or the HTTP client asks a Domain Name System (DNS) resolver for the matching IP address. The resolver may return multiple addresses. The client chooses one. Caching can make the choice stable for a while, but cache expiry allows a later request to receive a different answer. The application usually sees only the hostname, not the address that was contacted.

### Transport and protocol selection

The scheme in a URL determines the protocol handler. An HTTP client may support more than HTTP.

- `http` and `https` use TCP with optional TLS.
- `file` reads a local file and is supported by some clients.
- `ftp`, `gopher`, and `dict` are supported by some libraries and can carry raw bytes to arbitrary ports.
- Custom schemes can be registered by frameworks.

Restricting the scheme to `https` or `http` removes a large class of surprises.

### Request structure

A typical HTTP request produced by a server contains:

- A method such as GET or POST.
- A path and query string.
- A `Host` header that identifies the destination.
- Optional authentication headers or cookies.
- A `User-Agent` that identifies the client library.

Internal services often trust requests based on these headers. An SSRF request may carry library defaults that differ from a browser's headers, which can be a detection signal.

### Response structure and leak channels

The way a response is handled determines how much an attacker learns.

- In-band SSRF returns the response body to the user. This is the most direct form.
- Blind SSRF returns no body. The attacker infers state from timing, error text, or side effects.
- Semi-blind SSRF returns partial information such as a status code or header.

The distinction matters for testing. A blind condition still permits port scanning by measuring connection time or by observing which requests cause errors.

### Trust boundaries

A server-side request crosses two boundaries. First, data moves from the user into the application. Second, the application sends a request into the network. Controls at the first boundary validate input. Controls at the second boundary enforce destination policy. A robust design applies both, because each boundary can be bypassed independently.

## 3. Security analysis

### Threat model

The attacker controls a destination string. The server has network reach that the attacker lacks. The attacker's goal is to make the server connect to a target of the attacker's choice. The attacker may also control a DNS name and the content returned by a redirect.

### Attack surface

- URL parameters and form fields.
- JSON body fields that contain links.
- HTTP headers such as `Referer` or custom callback headers.
- Configuration values that are set from user input.
- File paths that a renderer treats as remote resources.
- Template names that a template engine loads from a remote store.

### Root cause

The root cause is the absence of an enforced destination policy at the point of connection. The server treats a value as data when it should treat it as a command that selects a target.

### Affected components

- The application code that builds requests.
- The HTTP client and its defaults, especially redirect handling.
- The DNS resolver and its cache.
- Internal services that trust source address.
- Network devices that assume internal traffic is authorized.

### Prerequisites

1. A user-influenced value reaches a request sink.
2. The server can reach a target that matters.
3. There is no effective allowlist and no egress filter.
4. The client follows redirects or the input can be formed directly to the target.

### Mechanism

The attacker supplies a destination. The application builds a request. The client resolves and connects. Because the connection originates inside the network, firewall rules that block external users do not stop it. If internal services authenticate by source address alone, the request is accepted. If the response is returned, the attacker reads it.

### Impact

- Read access to internal dashboards and configuration pages.
- Access to link-local metadata addresses.
- Ability to scan internal ports.
- Ability to trigger state-changing internal endpoints.
- Potential credential theft when internal services use header-based trust.

### Detection

Code review identifies sinks by searching for HTTP client calls such as `requests.get`, `fetch`, `axios.get`, and `urllib.request.urlopen`. Runtime detection watches outbound connections from the application process. Logs should record the final resolved address, not only the hostname, because the two can differ.

### Limitations

- Not every outbound request is vulnerable. A request to a hard-coded, fixed destination is safe from SSRF.
- A request with no user-controlled component is not an SSRF sink.
- Network segmentation reduces but does not remove the need for application checks.

## 4. Practical implementation

### Vulnerable Django example

```python
# Lab only. Do not deploy.
from django.http import HttpResponse, JsonResponse
import requests

def health_probe(request):
    host = request.POST.get("host")
    url = f"http://{host}:8080/health"
    result = requests.get(url, timeout=2)
    return HttpResponse(result.text)
```

The view concatenates user input into a URL and connects. The scheme is fixed to HTTP, but the host and therefore the destination are fully controlled. The timeout limits hangs but does not restrict the target.

Install dependencies inside the lab with:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install django requests
```

### Corrected Django example

```python
# Lab-safe fixed allowlist pattern.
from django.http import HttpResponseBadRequest, JsonResponse
import ipaddress
import socket
import requests

ALLOWED_SERVICES = {
    "reports.example.local": "10.0.0.10",
}

def health_probe_safe(request):
    name = request.POST.get("host", "")
    if name not in ALLOWED_SERVICES:
        return HttpResponseBadRequest("Unknown service")
    address = ALLOWED_SERVICES[name]
    ipaddress.ip_address(address)  # confirm the stored value is an IP literal
    url = f"https://{address}:8443/health"
    result = requests.get(url, allow_redirects=False, timeout=2)
    return JsonResponse({"status": result.status_code})
```

This version maps a friendly name to a pre-approved address stored in code. It never builds a destination from raw input. It disables redirects and uses HTTPS. In a production system, the stored address should also be protected by a network egress rule.

### Vulnerable Express.js example

```javascript
// Lab only. Do not deploy.
const express = require("express");
const app = express();
app.use(express.json());

app.post("/probe", async (req, res) => {
  const url = `http://${req.body.host}:8080/health`;
  const result = await fetch(url);
  res.json({ body: await result.text() });
});
```

The handler builds a URL from a JSON body field and connects.

### Corrected Express.js example

```javascript
// Lab-safe alternative.
const ALLOWED = new Map([
  ["reports", "https://10.0.0.10:8443/health"],
]);

app.post("/probe-safe", async (req, res) => {
  const url = ALLOWED.get(req.body.service);
  if (!url) {
    return res.status(400).json({ error: "Unknown service" });
  }
  const result = await fetch(url, { redirect: "manual" });
  res.json({ status: result.status });
});
```

The safe handler uses an indirect reference: the client sends a key, and the server looks up a fixed destination. This pattern removes user control over the destination entirely and is the strongest application-level defense.

### Testing method

1. Run a mock service that listens only on `127.0.0.1`.
2. Send a request to the vulnerable endpoint using that address and confirm the response is returned.
3. Send a request to the corrected endpoint with the same input and confirm rejection.
4. Send a key that exists in the allowlist and confirm that a fixed destination is used.
5. Record all outputs as illustrative; no output was captured from a live target.

## 5. Advanced topics

### Protocol smuggling concepts

Some clients support schemes that carry arbitrary bytes, such as `gopher`. In a lab, this can demonstrate that a URL is more than a web address. Restricting the scheme to HTTPS removes this class. The detail is covered as a concept only; no working payload against a real service is provided.

### Blind channels

When a response is not returned, attackers use timing and error differences. A connection to an open port completes quickly. A connection to a closed port fails quickly. A connection to a filtered port may hang. A defender can reduce these signals with uniform error handling and consistent timeouts.

### Enterprise architecture

Large organizations place outbound proxies in front of application servers. All server traffic must pass through the proxy, which enforces a destination allowlist. This gives one enforcement point and one audit log. Combined with a service mesh, it provides both network-level and identity-level controls.

### Secure development

Treat every outbound request as a security-relevant operation. Record the destination, the resolved address, and the reason for the request in application logs. Review redirect handling explicitly. Add a unit test that asserts a disallowed destination is rejected before any socket is opened.

> [!note]+ Related notes
>
> Destination parsing is detailed in [[URL-Parsing-SSRF]], address checks in [[IP-Address-Validation]], internal access in [[Internal-Network-Access-SSRF]], and layered defenses in [[SSRF-Prevention-and-Detection]].

### Worked example of a server request in a lab

The trace below uses a local mock service. It shows the difference between what the browser sees and what the server does. All hostnames and addresses are lab values. No output was captured from a live system.

```http
POST /probe HTTP/1.1
Host: lab.example.local
Content-Type: application/json

{"host":"reports.example.local"}
```

The application reads the `host` field and builds an internal URL. The browser cannot reach that internal host because it is outside the network. The server can.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":200,"body":"health ok"}
```

The response reveals that the internal service answered. In a lab, a learner changes the field to a local mock address and observes that the server still connects. The behaviour is identical from the application's point of view. The only difference is the destination.

A subtle point is that the request carries headers chosen by the client library. A default `User-Agent` and `Accept` header can be used to identify server-generated traffic in logs. Internal services that log these headers can therefore reveal SSRF attempts even when the application does not log the destination.

### Comparison with browser-initiated requests

| Property | Browser request | Server request |
|---|---|---|
| Origin enforcement | Same-Origin Policy applies | No origin policy |
| Cross-origin reads | Controlled by CORS | Not restricted |
| Cookie jar | User's cookies | Usually none, unless configured |
| Source address | User's device | Server inside the network |
| Redirect handling | Browser policy | Library policy |
| Credentials | User session | Service credentials or tokens |

The table explains why a control that works in the browser does not help on the server. A developer who reasons from browser behaviour will underestimate SSRF. The server is a different actor with different privileges.

### Failure modes seen in real applications

- A fetch feature that validates the scheme but not the host. The scheme check passes and the destination remains free.
- A health check endpoint that concatenates a host field into a URL. The host field is intended for an operator but is reachable by users.
- A webhook verifier that sends a probe request to the registered callback. Registration is open, so the probe destination is attacker-controlled.
- A document renderer that loads remote images. Image loading becomes a second, less obvious outbound sink.
- A redirect chain where the first hop is validated and the second is not. The client follows automatically.
- A service that validates a hostname but lets a redirect change it to a literal address.
- A cache layer that stores responses by URL and later serves them without repeating validation.

Each failure mode has the same shape. A value that should be treated as a command is treated as data. Fixing one occurrence does not fix the class, so inventory all sinks.

### Operational guidance for outbound traffic

Treat outbound connections as a first-class security concern. Give the application a dedicated egress path where a proxy can enforce policy. Record the process identity, destination address, port, and protocol for every connection. A web process that connects to a database port on an unexpected host is a strong signal.

Set timeouts at three levels: DNS resolution, connection establishment, and response read. A slow destination can otherwise hold a worker indefinitely. Limit the response body size so that a large internal resource cannot exhaust memory. These are availability controls, but they also reduce the value of blind probing.

Review redirect handling explicitly in every HTTP client. The default in many libraries is to follow redirects. A safe default for a fetch feature is to stop and return the redirect status to the caller. If business logic requires following, reapply the full validation pipeline at each hop and keep a hop counter.

> [!note]+ Connection to later notes
>
> The mechanics of destination strings are covered in [[URL-Parsing-SSRF]], address classification in [[IP-Address-Validation]], and timing issues in [[DNS-Rebinding]]. Layered controls are in [[SSRF-Prevention-and-Detection]].

### Historical background of server-side fetching

Server-side requests began with simple features such as fetching a remote image or checking a link. As applications grew, the number of outbound calls increased. Microservices, webhooks, and cloud APIs made outbound traffic a normal part of request handling. Each new sink expanded the surface for SSRF.

Defenders initially relied on the network perimeter. A firewall blocked inbound users but allowed the server to call internal services. SSRF showed that a user could choose the server's destination. Modern guidance places controls at the application boundary and at the network egress point, with authentication on internal services as a third layer.

### Worked lab exercise for request anatomy

A learner starts a local mock service that logs request headers. A Django view fetches a URL built from a request field. The learner inspects the mock log and records the method, path, host header, and user agent. The learner then repeats through an Express.js route and compares the headers produced by the two client libraries.

The learner confirms that neither browser origin rules nor browser cookies apply to these requests. A corrected version maps a key to a fixed destination and confirms that the client cannot influence the destination. All services are local and output is labelled illustrative.

### Operational guidance

Inventory every outbound call in the application. Record the sink function and the source of its destination. Any destination derived from request data is a candidate SSRF sink. Add timeouts at DNS, connection, and read stages. Limit response size. Configure redirect handling explicitly. Log the resolved address and the process that made the connection.

### Trade-offs

Centralising outbound calls through a proxy gives one enforcement point and one log. It adds a dependency and a hop. Application-level controls are easier to deploy but must be repeated in every service. Large organisations usually adopt both, with the proxy providing a safety net when application logic fails.

## References

- [OWASP Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [RFC 6890: Special-Purpose IP Address Registries](https://www.rfc-editor.org/rfc/rfc6890) — IETF. Accessed 2026-11-26.
- [MDN Web Docs: Same-Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [Python urllib.parse documentation](https://docs.python.org/3/library/urllib.parse.html) — Python Software Foundation. Accessed 2026-11-26.
- [Node.js URL documentation](https://nodejs.org/api/url.html) — Node.js contributors. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
