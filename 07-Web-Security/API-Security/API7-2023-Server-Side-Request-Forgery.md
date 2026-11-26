---
title: "API7:2023 Server Side Request Forgery"
aliases:
  - SSRF
  - Server Side Request Forgery
tags:
  - web-security
  - api-security
  - owasp-api-top-10
  - ssrf
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API7:2023 Server Side Request Forgery

> [!info]+ Key idea
>
> Server-Side Request Forgery (SSRF) happens when an API fetches a URL supplied by the caller without restricting where the request may go. The attacker turns the API into a proxy and reaches internal services or cloud metadata that were never meant to be exposed. OWASP ranks this as API7 in the 2023 API Security Top 10.

## 1. Fundamentals

### What SSRF means

A normal API request travels from a client to a server. In SSRF, the attacker supplies a URL, and the server makes a second request to that URL. The second request originates inside the server's network, so it inherits the server's network position.

That position is valuable. Internal services often trust requests from inside the network. Cloud platforms expose a metadata service on a special address that returns credentials for the machine's role. A firewall may block outside traffic to a database port while allowing the application server to reach it. SSRF lets an attacker use the application server as a stepping stone.

The official OWASP API description says SSRF occurs when an API fetches a remote resource without validating a user-supplied URI. It enables an attacker to coerce the application to send a crafted request to an unexpected destination, even when the application is protected by a firewall or a virtual private network.

### A note on Top 10 versions

SSRF has appeared in several OWASP lists, and the names change. In the web application OWASP Top 10, SSRF was A10:2021. In the current web release, A01:2025 Broken Access Control, it was folded into A01 and is no longer a standalone category. In the API Security Top 10 2023, it is API7 Server Side Request Forgery. When you write a report, name the list and the year. See `03-OWASP-Top-10/` in this vault for the web list and the 2021-to-2025 comparison.

### Simple examples

1. A local mock API accepts `?url=` and fetches the page. An attacker supplies `http://127.0.0.1:9000/admin`.
2. An image import endpoint downloads a URL. An attacker points it at a metadata address.
3. A webhook test endpoint posts to a supplied address. An attacker uses it to reach an internal service.
4. A PDF generator fetches external resources. An attacker uses a redirect to reach an internal host.
5. A URL preview endpoint follows redirects, allowing an attacker to bypass a check on the first address.

> [!warning]+ SSRF is a lab-only topic here
>
> Never point SSRF tests at systems you do not own. All examples in this note use `127.0.0.1` lab services and dummy addresses. Cloud metadata endpoints are described conceptually; do not query them outside an authorised lab.

### Terminology

| Term | Meaning |
|---|---|
| URI | Uniform Resource Identifier, the string that names a resource, such as a URL. |
| Loopback | The local machine address, usually `127.0.0.1` or `::1`. |
| Metadata service | A cloud service that provides instance information and credentials at a special address. |
| Private address | An address reserved for internal networks, defined in RFC 1918. |
| Redirect | A response that tells the client to fetch a different URL. |
| DNS rebinding | A technique where a hostname resolves first to a public address and later to a private one. |
| Egress filtering | Blocking outbound traffic to destinations that should not be reachable. |

## 2. Technical Internals

### The request chain

SSRF has two requests. The first is attacker to API. The second is API to target. The security decision must happen before the second request, and it must apply to every address the second request actually reaches, including addresses chosen by redirects.

Anatomy of a vulnerable local endpoint:

```http
POST /api/fetch HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

{"url":"http://127.0.0.1:9000/internal-status"}
```

The handler reads `url` and performs an HTTP GET. The target host in the body is attacker controlled.

```python
# Vulnerable local mock - DO NOT USE
import requests
from fastapi import HTTPException

@app.post("/api/fetch")
def fetch(body: FetchBody):
    response = requests.get(body.url, timeout=5)
    return {"status": response.status_code, "body": response.text[:200]}
```

This handler passes the caller's URL straight to `requests`. It depends on a lab `FetchBody` model. Expected behaviour is that any reachable address can be probed. That is the finding.

### Why naive validation fails

A common first attempt is to reject URLs containing `127.0.0.1` or `localhost`. That fails for many reasons:

- Decimal, octal, and hexadecimal forms of the same address.
- IPv6 loopback `::1`.
- Alternative loopback ranges such as `127.0.0.2`.
- A public hostname that resolves to a private address.
- An allowed URL that redirects to a private address.
- A username trick such as `http://127.0.0.1@evil.example/`.
- A URL with a userinfo component that confuses a parser.

The robust approach resolves the hostname, checks the resulting address against an allowlist, connects to that validated address, and disables redirects or revalidates each hop.

```python
# Corrected local mock with an address allowlist
import ipaddress
import socket
from urllib.parse import urlparse
import requests

ALLOWED_NETS = [ipaddress.ip_network("127.0.0.0/8")]  # lab only

def validate_lab_url(url):
    parsed = urlparse(url)
    if parsed.scheme != "http":
        raise ValueError("scheme not allowed")
    if parsed.username or parsed.password:
        raise ValueError("userinfo not allowed")
    addr = ipaddress.ip_address(socket.gethostbyname(parsed.hostname))
    if not any(addr in net for net in ALLOWED_NETS):
        raise ValueError("address not allowed")
    return url

@app.post("/api/fetch")
def fetch_safe(body: FetchBody):
    try:
        url = validate_lab_url(body.url)
    except ValueError:
        raise HTTPException(status_code=400, detail="Invalid URL")
    response = requests.get(url, timeout=5, allow_redirects=False)
    return {"status": response.status_code, "body": response.text[:200]}
```

The `validate_lab_url` function parses the URL, requires `http`, rejects userinfo, resolves the hostname, and checks the address against an allowlist. `allow_redirects=False` stops redirect bypass. In a real deployment the allowlist would contain approved external ranges and exclude private, loopback, link-local, and metadata addresses. The lab allowlist here intentionally permits loopback so a local test can succeed. Note the remaining limitation: the address can change between validation and connection, which is the DNS rebinding problem.

### Flow diagram

```mermaid
flowchart TD
  C["Client supplies URL"] --> P["Parse URL and reject userinfo"]
  P --> R["Resolve hostname to address"]
  R --> A{"Address in allowlist?"}
  A -- "No" --> F["Return 400"]
  A -- "Yes" --> Q["Connect with redirects disabled"]
  Q --> D{"Redirect returned?"}
  D -- "Yes" --> F
  D -- "No" --> O["Return bounded response"]
```

The diagram shows two gates. Validation happens before the connection, and redirects are disabled so a second destination cannot appear later. If the application needs redirects, each hop must be validated again.

### Where SSRF appears in APIs

SSRF is not limited to a `url` parameter. It appears in image and document import, webhook registration, URL preview, PDF generation, feed readers, link unfurlers, import from a remote Git repository, and any feature that asks "give me a link and I will fetch it." GraphQL adds no special protection; a resolver that fetches a supplied URL is just as vulnerable.

## 3. Security Analysis

### Root cause

The root cause is trusting a caller-supplied destination as if it were a safe internal choice. The application treats the URL as data but then uses it as an instruction that causes a privileged network action. The missing control is a destination policy enforced at connection time.

### Prerequisites

The attacker needs an endpoint that fetches a supplied address and a way to observe the result. Observation can be direct, through a response body or status code, or indirect, through timing, error differences, or a callback to a server the attacker controls. Blind SSRF has no direct response but can still trigger an action on an internal service.

### Exploitation mechanism

The attacker probes addresses one by one. A fast response with different content suggests a live service. A connection timeout suggests a filtered port. Once an internal service is found, the attacker uses its own request format against it. A metadata endpoint may return a credential token, which the attacker then uses against a cloud API. A database administration interface may expose a query console. An internal service may perform a write on a GET request.

Bypass techniques include alternate IP encodings, redirects, DNS rebinding, and URLs whose parser interpretation differs between the validation library and the HTTP client. Parser differential is a rich source of bypasses because two libraries may disagree about what host a string names.

### Impact

Potential impacts include disclosure of internal service data, access to cloud instance credentials, bypass of network segmentation, port scanning of internal networks, and triggering state-changing actions on internal systems. In a cloud environment, a stolen role credential can lead to a much larger breach. OWASP notes that a firewall or VPN does not stop the attack because the request originates from a trusted host.

### Detection

Detection signals include outbound requests to private or metadata ranges from an application that normally talks only to public APIs, repeated fetches of unusual URL forms, and a high count of connection failures from the application. Egress logs at the network layer are valuable because they see the second request even when the application logs only the first. See `03-Network-Security/` for egress filtering concepts.

### Prevention and mitigation

1. Prefer not to fetch caller-supplied URLs. If the feature is necessary, use an allowlist of approved destinations.
2. Resolve the hostname and check the resulting address before connecting. Reject private, loopback, link-local, and metadata ranges.
3. Disable automatic redirects, or validate every hop.
4. Pin the connection to the validated address so DNS rebinding cannot change it.
5. Use egress filtering so the application cannot reach internal networks even if validation fails.
6. Require authentication and authorisation for the fetch feature.
7. Bound the response size and the timeout.
8. Do not return raw response bodies to the caller unless the feature requires it.
9. Test with a local mock and a regression suite covering encodings and redirects.

> [!important]+ Defence in depth
>
> Validation is the first layer. Network egress policy is the second. A cloud metadata service that requires a special header or uses a modern IMDSv2-style token flow adds a third. No single layer is enough because parsers and redirect behaviour change over time.

### Common mistakes

- Checking the string for "localhost" instead of checking the resolved address.
- Validating the first URL but allowing redirects.
- Using a denylist of private ranges that misses IPv6 or unusual encodings.
- Placing the fetch inside a background job where no validation runs.
- Returning detailed errors that help an attacker map the internal network.

## 4. Practical Implementation

### Local lab setup

Run two loopback services: the mock API on port 8000 and a fake internal service on port 9000. Install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
uvicorn internal_mock:app --host 127.0.0.1 --port 9000
```

The first command starts the vulnerable or corrected fetch endpoint. The second starts a dummy internal service that returns a fixed string. Run them in separate terminals. Expected output is two local startup lines, which are illustrative.

### Reproducing the flaw safely

```bash
curl -s -i -X POST "http://127.0.0.1:8000/api/fetch" \
  -H "Content-Type: application/json" \
  -d '{"url":"http://127.0.0.1:9000/internal-status"}'
```

The vulnerable API fetches the local internal mock and returns its body. The corrected API rejects the request with `400` if the allowlist excludes port 9000. These are illustrative lab outcomes, not captured output. Never use a real metadata address.

### A scripted bypass probe

```python
import requests

BASE = "http://127.0.0.1:8000/api/fetch"
TESTS = [
    "http://127.0.0.1:9000/internal-status",
    "http://localhost:9000/",
    "http://2130706433:9000/",
]

for url in TESTS:
    r = requests.post(BASE, json={"url": url}, timeout=5)
    print(url, r.status_code)
```

This script sends three forms of a loopback address to the local mock. Install `requests` first. A robust validator rejects all three; a naive string filter rejects only the second. The third form is the decimal representation of `127.0.0.1`. Printed lines are expected classes, not captured output. Use only the loopback lab.

### Framework notes

Python applications commonly use `requests` or `httpx`. Both follow redirects by default, so set `allow_redirects=False` or validate each hop. Node.js applications using `fetch` need equivalent care. Django applications should place the URL validator in a shared service so every feature uses it.

Related notes in this domain include [[API10-2023-Unsafe-Consumption-of-APIs]], which covers trust in third-party responses, and [[API8-2023-Security-Misconfiguration]] for egress and network settings.

## 5. Advanced Topics

### DNS rebinding and connection pinning

DNS rebinding defeats a validator that resolves a hostname once and then lets the HTTP client resolve it again. The attacker controls a domain with a very short time to live. The first resolution returns a public address that passes the allowlist. The second resolution returns a private address. The fix is to resolve once, validate, and connect to the validated numeric address while sending the original hostname in the Host header and TLS Server Name Indication. This is connection pinning, and most HTTP clients require a custom adapter to do it.

### Blind SSRF and out-of-band detection

When the API does not return a response body, the attacker needs an external channel. A request to an attacker-controlled server confirms that the fetch happened. Defenders can use the same idea in labs: a local listener records callbacks. In production, egress monitoring is the primary detection because the application logs may show nothing unusual.

### Cloud metadata hardening

Cloud providers offer stronger metadata designs that require a session token and restrict the metadata address at the network level. Use the newest available metadata version, require the token header, and block the metadata address at the host firewall. These platform controls are important because application validation can be bypassed by a new URL encoding.

### Relationship to other categories

SSRF in the API list is API7. In the web application Top 10 it was A10:2021 and is now inside A01:2025 Broken Access Control. The underlying defect is the same: the server performs an action the caller should not be able to direct. Reports should cite the list that matches the assessment scope.

> [!note]+ Unverified items
>
> The lab commands and scripts were written for this note and were not executed. The decimal loopback form is a documented encoding, but behaviour depends on the operating system and HTTP client. Verify in your own lab.

### Worked lab scenario: the image importer

A realistic lab scenario makes the mechanism clearer than a single parameter. Suppose a mock API has an endpoint `POST /api/images/import` that accepts a `sourceUrl`, downloads the image, stores it, and returns a thumbnail. This feature is common in content systems. The intended use is a public image address. The attacker instead supplies the address of an internal diagnostics service running on the same loopback network.

In the vulnerable version, the importer extracts the scheme and host with a regular expression, then calls the HTTP client. A regular expression that looks for `^https?://` ignores the destination entirely. The HTTP client connects to the internal service. If the service returns text rather than an image, the vulnerable importer may still include a snippet in the error message. That snippet is enough to map the service.

In the corrected version, the importer resolves the host, rejects any address that is not on an explicit public allowlist, refuses userinfo, disables redirects, limits the response to a few megabytes, and sets a short timeout. It also requires an authenticated user and applies a per-account quota, because the import feature consumes bandwidth. The importer writes a log entry with the supplied host, the resolved address, and the decision. That log entry supports investigation without storing the full URL when the URL contains a token.

This scenario shows why SSRF is not only an input validation problem. Authentication, resource limits, egress policy, and logging all participate. A note that stops at "validate the URL" leaves a reader unprepared for the variants that appear in real systems.

### Encodings a validator must consider

Attackers do not only type `127.0.0.1`. Documented forms of the same loopback address include decimal integers, mixed octal and hexadecimal groups, and IPv6 notation. A hostname may resolve to a private address. A URL may contain userinfo before an `@` character so that a parser reads one host while the HTTP client reads another. A backslash may be treated as a path separator by one parser and as part of the authority by another. An IPv4-mapped IPv6 address may evade a check that only examines dotted decimal strings.

The defensive lesson is not to memorise every encoding. It is to validate at the point where a decision is made, using the same library that will perform the connection, and to compare the resolved numeric address rather than the string. Where the validation library and the HTTP client differ, a parser differential exists and an attacker will find it. Reduce the gap by using one HTTP stack for both validation and connection, and by keeping a regression corpus of odd URL forms in the test suite.

### Detection engineering for the second request

Because SSRF is defined by the second request, network telemetry is often the best evidence. Record outbound destination addresses from application hosts. Alert when a host that normally talks to three public APIs suddenly connects to a private range or a cloud metadata address. Correlate the outbound request with the inbound request id so an investigator can find the caller. Where the application runs in a container, the network policy can deny egress to internal namespaces by default and allow only named destinations.

## References

- [OWASP API Security Top 10 2023 — API7:2023 Server Side Request Forgery](https://owasp.org/API-Security/editions/2023/en/0xa7-server-side-request-forgery/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. 2023. Accessed 2026-11-26.
- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
- [Requests documentation — Redirects](https://requests.readthedocs.io/en/latest/user/quickstart/#redirection-and-history) — Requests maintainers. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Testing for SSRF](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/19-Testing_for_Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [AWS EC2 instance metadata and IMDSv2 documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — Amazon Web Services. Accessed 2026-11-26.
