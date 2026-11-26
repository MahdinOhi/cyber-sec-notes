---
title: Server-Side Request Forgery Fundamentals
aliases:
  - SSRF Fundamentals
  - SSRF
tags:
  - web-security
  - ssrf
  - vulnerability
  - owasp-a01-2025
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Server-Side Request Forgery Fundamentals

> [!info]+ Key idea
>
> Server-Side Request Forgery (SSRF) happens when a web server makes a network request to a destination that an attacker partly or fully controls. The server trusts that destination, so the request leaves from inside the server's network position and can reach systems the attacker cannot reach directly.

## 1. Fundamentals

### Definition

Server-Side Request Forgery, abbreviated SSRF, is a vulnerability where an attacker causes a server to send a request to an unintended target. The server acts as a confused deputy. It performs the request on behalf of the attacker, using its own network identity, credentials, and position inside the network.

The key word is "forgery". The attacker does not forge a network packet. The attacker forges the intent behind a request that the server itself generates. The server believes it is fetching a resource the user asked for, but the user chose the destination.

### Purpose of server-side requests

Servers make outbound requests for many legitimate reasons:

- Fetching a preview of a URL that a user pastes into a comment or profile.
- Converting a remote image into a thumbnail.
- Importing data from a third-party application programming interface (API), where an API is a defined way for software to talk to other software.
- Reading a document from a remote location for rendering.
- Calling a microservice (a small, independent service that is part of a larger application) inside the same network.
- Checking whether a webhook (a callback URL that receives event notifications) is reachable.

Each of these features accepts a destination from somewhere. When that destination comes from untrusted input, the feature becomes a potential SSRF entry point.

### Why SSRF exists

SSRF exists because of a broken trust assumption. Developers often assume that a request made by the server is trusted. They may believe that because the browser cannot reach an internal service, the server cannot be tricked into reaching it. That belief ignores the fact that the server usually sits inside the network perimeter. It can reach internal services, loopback interfaces (the special address `127.0.0.1` that means "this machine"), and cloud metadata services (endpoints that provide configuration and credentials to a virtual machine).

### Simple example

Imagine a lab application with an endpoint `/fetch?url=...`. The server takes the `url` parameter and downloads the page. A normal request looks like this:

```text
GET /fetch?url=http://127.0.0.1:8080/public-notes HTTP/1.1
Host: lab.example.local
```

The server fetches the local public notes and returns them. In a lab, a learner changes the destination to another localhost service that is not meant for public viewing. The server fetches it anyway. The learner has not attacked the browser. The learner has used the server as a proxy.

This example is illustrative. No real target is contacted.

### Terminology

- Source: the server that performs the outgoing request.
- Destination: the target of that request.
- Sink: the function or library that actually performs the network call.
- Attacker-controlled input: the data that influences the destination.
- Loopback: an address that points to the same machine, such as `127.0.0.1` or `::1`.
- Internal network: a range of addresses not reachable from the public internet.
- Outbound or egress traffic: traffic leaving the server toward another host.

### Importance in cybersecurity

SSRF matters because it turns a public-facing application into a bridge into protected areas. It is listed in the OWASP Top 10. In the 2021 release it was category A10 Server-Side Request Forgery. In the 2025 release it was folded into A01 Broken Access Control. This status matters when reading older articles. For the API context, SSRF is API7 in the OWASP API Security Top 10 2023. Related notes include [[Server-Side-Network-Requests]], [[URL-Parsing-SSRF]], and [[SSRF-Prevention-and-Detection]].

> [!warning]+ Authorized scope only
>
> Every example in this note is for a local lab or a mock service on `127.0.0.1`. Do not point these techniques at systems you do not own or have written permission to test.

## 2. Technical internals

### Architecture and trust boundary

A typical SSRF path crosses one clear trust boundary. Untrusted input arrives from the browser. The application passes that input into an HTTP client. The HTTP client resolves the hostname and opens a connection. The connection reaches a destination that the application owner may never have intended.

```mermaid
flowchart TD
  U["User browser sends URL parameter"] --> APP["Web application receives input"]
  APP --> VAL["Validation layer or missing validation"]
  VAL --> CLIENT["HTTP client library"]
  CLIENT --> DNS["DNS resolver maps host to address"]
  DNS --> CONN["TCP connection and TLS handshake"]
  CONN --> DEST["Destination service"]
  DEST --> RESP["Response body returned to application"]
  RESP --> OUT["Response rendered to user"]
```

The diagram shows why simple filtering fails. A filter may inspect the text of the URL before DNS resolution. The HTTP client then resolves the name again, possibly to a different address. The validation and the connection happen at different times and in different components.

### Request and response flow

A server-side request usually follows these steps.

1. The application reads a parameter, header, or body field that contains a destination.
2. It may combine the value with a base path or prefix.
3. It constructs a request object with a method, headers, and optional body.
4. It may follow redirects automatically.
5. It resolves the hostname to an internet protocol (IP) address.
6. It opens a transport layer connection, negotiates TLS if needed, and sends the request.
7. It receives a response and returns some of it to the user.

Each step is a possible control point. Each step is also a possible source of inconsistency. The value that is validated is not always the value that is connected to.

### Framework internals

Different frameworks expose the same pattern with different names.

- In Python, the `requests` library accepts a URL string and follows redirects by default.
- In Django, a view function reads `request.GET` or `request.POST` and may call an HTTP client.
- In Node.js and Express.js, a handler reads `req.query` or `req.body` and may call `fetch` or the `axios` library.
- In Java, `java.net.URL` and `HttpURLConnection` perform the same role.

The framework does not decide whether the destination is safe. That decision belongs to the application.

### Sink classification

A sink is any operation that turns input into a network action. Common sinks include:

- HTTP clients that fetch a URL.
- Image and document renderers that load remote resources.
- File inclusion functions that accept remote paths.
- Template engines that load remote templates.
- Redirect handlers that fetch the target before responding.
- Webhook testers that send a probe request.

A single application can contain many sinks. A security review should find all of them, not only the obvious fetch endpoint.

## 3. Security analysis

### Threat model

The attacker controls one or more input fields. The attacker may also control a domain name through DNS (the Domain Name System, which maps names to addresses). The attacker wants the server to connect to a target that the attacker cannot reach directly. The server has three properties that make this useful: a network position inside a protected zone, access to internal services, and often a set of credentials or tokens that are attached to outgoing requests.

### Attack surface

The attack surface includes every feature that accepts a URL, hostname, internet protocol address, or file path that later becomes a network destination. It also includes configuration-based destinations that can be influenced through other vulnerabilities, such as header injection.

### Root cause

The root cause is trusting attacker-controlled destination data without enforcing a policy at the point where the connection is made. Validation that happens too early, on the wrong representation of the destination, or without considering redirects does not remove the root cause.

### Affected components

- The web application or API that accepts the destination.
- The HTTP client library that performs the request.
- Internal services reachable from the server.
- Cloud metadata endpoints.
- Any system that trusts requests based on source address.

### Prerequisites

For a practical SSRF condition, the following usually hold:

1. The application accepts input that influences a destination.
2. The application performs a request using that destination.
3. There is no effective allowlist or network restriction.
4. The server can reach a target of value to the attacker.

If the server has no interesting internal targets, SSRF may still allow port scanning (discovering which ports are open) or denial of service, but the impact is lower.

### Exploitation mechanism at a high level

The attacker supplies a destination. The server connects. The response may be returned directly, which gives a read primitive. If the response is not returned, the attacker may still infer success through timing or error messages, which gives a blind SSRF condition. Redirects can be used to change the destination after validation. Alternative IP formats can be used to represent the same address in a way that a naive filter misses. Those details belong in [[IP-Address-Validation]] and [[DNS-Rebinding]].

### Impact

- Disclosure of internal service data.
- Access to cloud instance metadata and temporary credentials.
- Port scanning of the internal network.
- Bypass of network access controls that rely on source address.
- Interaction with state-changing internal endpoints.
- Denial of service through large or repeated requests.

The exact impact depends on what the server can reach and whether responses are returned.

### Detection

Detection works at two levels.

At the code level, search for HTTP client calls and trace the argument back to its source. If the source is request data, treat the location as a candidate sink.

At the runtime level, look for:

- Outbound requests to unexpected internal addresses.
- Requests to link-local metadata addresses.
- A high number of connections to different ports from one application process.
- Error messages that mention connection failures to internal hosts.

### Limitations and common misconceptions

- Blocking the string `127.0.0.1` is not enough. Other representations exist.
- Blocking private ranges is not enough if redirects are followed.
- A firewall in front of the application does not restrict traffic that starts inside.
- SSRF is not the same as cross-site scripting. The request is made by the server, not the browser.
- Absence of a response body does not mean absence of SSRF. Blind variants still matter.

## 4. Practical implementation

### Vulnerable example in Python with Django

The following lab code accepts a URL and fetches it. It is intentionally unsafe for teaching purposes.

```python
# Lab only. Never deploy this code.
from django.http import HttpResponse
import requests

def fetch_preview(request):
    target = request.GET.get("url", "")
    response = requests.get(target)  # sink: destination is untrusted
    return HttpResponse(response.text)
```

This view reads the `url` query parameter and passes it straight to `requests.get`. There is no scheme restriction, no address check, and no redirect control. The `requests` library follows redirects by default, so a destination can change after any check.

Dependencies: Python 3.11 or later, Django, and `requests`. Install them in a virtual environment inside a lab.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install django requests
```

The command creates an isolated Python environment and installs the two libraries. Expected output is a short installation log. On Windows, use the activation script shown. Common errors include using the wrong Python version or forgetting to activate the environment.

### Corrected example in Python with Django

A safer version enforces a strict allowlist and disables redirects.

```python
# Lab-safe pattern for a fixed set of allowed hosts.
from urllib.parse import urlsplit
from ipaddress import ip_address
import requests
from django.http import HttpResponse, HttpResponseBadRequest

ALLOWED_HOSTS = {"notes.example.local", "images.example.local"}

def fetch_preview_safe(request):
    target = request.GET.get("url", "")
    parts = urlsplit(target)
    if parts.scheme != "https" or not parts.hostname:
        return HttpResponseBadRequest("Invalid URL")
    if parts.hostname not in ALLOWED_HOSTS:
        return HttpResponseBadRequest("Host not allowed")
    try:
        ip_address(parts.hostname)
    except ValueError:
        pass  # hostname is a name, allowed only if in the allowlist
    else:
        return HttpResponseBadRequest("Raw IP destinations are not allowed")
    response = requests.get(target, allow_redirects=False, timeout=3)
    return HttpResponse(response.text)
```

The corrected view allows only two exact hostnames over HTTPS, rejects raw IP literals, and disables automatic redirects. The timeout prevents a slow destination from holding a worker. This is a lab pattern; production systems should also resolve DNS and check the resulting address, as described in [[IP-Address-Validation]].

### Corrected example in Express.js

The same defect appears in JavaScript.

```javascript
// Lab only. Unsafe example.
const express = require("express");
const app = express();

app.get("/fetch", async (req, res) => {
  const target = req.query.url;
  const response = await fetch(target);
  res.send(await response.text());
});
```

The handler passes the query value directly to `fetch`. Node.js follows redirects by default.

```javascript
// Lab-safe alternative with an allowlist.
const ALLOWED = new Set(["notes.example.local", "images.example.local"]);

app.get("/fetch-safe", async (req, res) => {
  let target;
  try {
    target = new URL(req.query.url);
  } catch {
    return res.status(400).send("Invalid URL");
  }
  if (target.protocol !== "https:" || !ALLOWED.has(target.hostname)) {
    return res.status(400).send("Destination not allowed");
  }
  const response = await fetch(target.toString(), { redirect: "manual" });
  res.status(200).send(await response.text());
});
```

The safe handler parses the value into a URL object, checks the scheme and exact hostname, and sets `redirect` to manual so that a redirect cannot move the request to a new destination. Dependencies are Node.js 20 or later and Express. Install with `npm install express`.

### Testing method in a lab

1. Start a local mock service on `127.0.0.1` that returns fixed text.
2. Start the lab application with the vulnerable endpoint.
3. Send a request whose destination is the mock service and observe that the mock response is returned.
4. Send a request whose destination is an unlisted host and observe that the corrected endpoint rejects it.
5. Repeat with a redirect from an allowed host to a disallowed host. The corrected endpoint should not follow it.

Label all observed output as illustrative. Do not run these steps against any system outside the lab.

## 5. Advanced topics

### Distributed systems

In a microservice architecture, SSRF is more dangerous because one service can reach many others. A service mesh (a dedicated infrastructure layer that manages service-to-service traffic) can enforce identity-based policies, so a request is accepted only if the caller has the right identity, not merely the right address. Mutual TLS (where both sides present certificates) gives each service a cryptographic identity that an SSRF request cannot easily fake.

### Egress controls

Network-level egress filtering (rules that restrict outbound destinations) is a strong secondary control. A default-deny rule allows only known destinations. This limits the damage even when application validation fails. Application allowlists and network egress rules should be maintained together, because they protect different layers.

### Automation and secure development

Automated checks can find SSRF sinks in source code by tracing data flow from request parameters to HTTP client calls. Dependency scanning does not find SSRF, because the defect is in application logic. Secure development practice therefore adds a code review checklist item: every outbound request must justify its destination.

### Research and trade-offs

Research on SSRF has focused on parser differentials (differences between how two components interpret the same input) and on metadata service hardening. The move from metadata service version 1 to version 2 in major cloud providers shows a defense-in-depth approach: requiring a token in a custom header reduces the value of a simple metadata fetch. The trade-off is added complexity for legitimate workloads.

> [!note]+ Relationship to other notes
>
> Deep coverage of destination parsing lives in [[URL-Parsing-SSRF]], address checks in [[IP-Address-Validation]], time-of-check issues in [[DNS-Rebinding]], internal targets in [[Internal-Network-Access-SSRF]], metadata in [[Cloud-Metadata-Endpoints]], and layered controls in [[SSRF-Prevention-and-Detection]].

### Worked request and response sequence (illustrative)

The following trace shows a normal preview request and the same feature receiving a destination that changes the server's behavior. All values are dummy values from a local lab. No output was captured from a real system.

```http
GET /fetch?url=https://notes.example.local/public HTTP/1.1
Host: lab.example.local
Accept: text/plain
```

The browser sends the destination as a query parameter. The application reads it, validates it, and the HTTP client connects to the allowed host. The response looks like this:

```http
HTTP/1.1 200 OK
Content-Type: text/plain
X-Content-Type-Options: nosniff

Public notes for the lab.
```

When the destination is not constrained, the same endpoint accepts a value that the client would never be able to reach directly. In the lab, that value points at a local mock service. The server connects because the request originates inside its own network position. The important observation is that the browser is not involved after the first request. The security decision belongs entirely to the server.

A blind variant returns no body. The response may still carry a status code or take a measurable amount of time.

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{"error":"upstream failure"}
```

The error text is a side channel. It tells the caller that the server attempted a connection. An attacker can repeat the request with many destinations and learn which ones are reachable. This is why uniform error handling matters even when no data is returned.

### Historical background and category mapping

SSRF became widely recognized as web applications began to fetch user-supplied URLs for previews, imports, and webhooks. Early guidance treated it as a niche issue because many applications had no outbound request feature. As microservice architectures and cloud platforms grew, the number of outbound sinks increased sharply. A single application now may call dozens of internal services.

The category mapping has changed over time and causes confusion when reading older articles. The OWASP Top 10 2021 release had a dedicated category A10 Server-Side Request Forgery. The OWASP Top 10 2025 release folded SSRF into A01 Broken Access Control. This is a structural change, not a downgrade. The underlying risk is still access to a resource the user should not reach; the server is simply the actor. The OWASP API Security Top 10 2023 keeps SSRF as API7 Server Side Request Forgery, because APIs commonly accept URLs and call other services.

When writing a report, name both mappings if the audience uses older material. State that SSRF was A10:2021 and is now inside A01:2025. That prevents a reader from concluding that the finding is obsolete.

### Common mistakes and misconceptions

- Treating the browser as the actor. The request is made by the server. Browser controls such as the Same-Origin Policy and Cross-Origin Resource Sharing do not apply.
- Blocking only one textual form. A loopback address has several numeric representations, and IPv6 has its own loopback form. See [[IP-Address-Validation]].
- Validating before decoding. A framework decodes URL parameters before application code runs. Validation must use the decoded value that reaches the client.
- Following redirects after validation. A redirect introduces a second destination. Disable redirects or revalidate every hop.
- Resolving DNS twice. A validator may check one answer while the client resolves again. See [[DNS-Rebinding]].
- Ignoring link-local ranges. Cloud metadata services use addresses that a public firewall never sees. See [[Cloud-Metadata-Endpoints]].
- Assuming no response means no vulnerability. Blind SSRF still permits scanning and state changes.
- Relying on a perimeter firewall. Firewalls block inbound users. They do not restrict a connection that starts inside.
- Logging only the hostname. The resolved address is the value that matters for incident response.
- Treating SSRF as purely read-only. Some internal endpoints change state when called with a GET request.

### Defense checklist for a URL fetch feature

1. Ask whether the feature truly needs an arbitrary URL. Replace it with a key that maps to a fixed destination if possible.
2. Restrict the scheme to HTTPS and reject user information in the authority.
3. Allow only exact hostnames that the feature requires.
4. Reject raw IP literals unless the application is designed for them.
5. Resolve every hostname and classify every returned address with a standard library.
6. Connect to the validated address or cache one validated answer for the whole request.
7. Disable automatic redirects. If redirects are required, revalidate every hop and cap the count.
8. Set a short timeout and a response size limit.
9. Add a network egress rule that permits only approved destinations.
10. Log the requested value, the parsed host, the resolved address, and the final status.
11. Alert on connections to loopback, private, or link-local ranges from public-facing processes.
12. Write tests that cover alternative address notation, redirects, and rebinding in a lab.

Each item removes a specific gap. Skipping one does not necessarily create a vulnerability, but it narrows the margin of safety. The layered design is described fully in [[SSRF-Prevention-and-Detection]].

## References

- [OWASP Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [MDN Web Docs: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) — Mozilla. Accessed 2026-11-26.
- [requests documentation: advanced usage](https://requests.readthedocs.io/en/latest/user/advanced/) — Requests contributors. Accessed 2026-11-26.
