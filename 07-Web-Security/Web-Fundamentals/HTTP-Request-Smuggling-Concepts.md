---
title: HTTP Request Smuggling Concepts
aliases:
  - Request Smuggling Concepts
  - HTTP Desynchronization
tags:
  - web-security
  - web-fundamentals
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Request Smuggling Concepts

> [!info]+ Key idea
>
> HTTP request smuggling happens when two components in a chain disagree about where one request ends and the next begins. An attacker crafts a message that the front end reads as one request but the back end reads as two. The second request can bypass front-end checks, steal another user's data, or poison a cache. The root cause is inconsistent parsing, not a missing patch on one server.

> [!warning]+ Authorized use only
>
> The examples in this note are for local labs you control. Never send crafted smuggling requests to systems you do not own or have written permission to test. The full exploitation method appears in the Common Vulnerabilities chapter.

## What Request Smuggling Is

A typical web deployment places a reverse proxy or load balancer in front of one or more origin servers. Both components read HTTP messages. If they use different rules to determine message boundaries, an attacker can exploit the difference. See [[Reverse-Proxies]] and [[Load-Balancers]].

The attacker sends a single stream of bytes to the front end. The front end forwards it, perhaps after adding headers. The back end parses the same bytes differently and sees an extra request. That extra request is the smuggled request. Because it appeared after the front-end checks, it may bypass access control, authentication, or logging.

> [!note]+ Desynchronization
>
> Desynchronization means the two components are no longer aligned on request boundaries. The smuggled request can sit in a connection buffer and attach to the next legitimate request. This is why smuggling often affects other users, not only the attacker.

## Root Cause: Framing Ambiguity

HTTP/1.1 supports two ways to mark the end of a body: `Content-Length` and chunked transfer encoding. A message may contain both headers. The specification says transfer encoding takes precedence, but implementations vary. See [[Chunked-Transfer-Encoding]] and [[HTTP-Request-Structure]].

The classic variants are named by which rule each component uses:

- CL.TE: the front end uses Content-Length; the back end uses Transfer-Encoding.
- TE.CL: the front end uses Transfer-Encoding; the back end uses Content-Length.
- TE.TE: both support transfer encoding, but one can be tricked into ignoring it through obfuscation.

```mermaid
flowchart TD
    A["Attacker sends one byte stream"] --> B["Front end parses using rule one"]
    B --> C["Front end forwards bytes"]
    C --> D["Back end parses using rule two"]
    D --> E{"Boundaries agree?"}
    E -->|Yes| F["One request handled normally"]
    E -->|No| G["Extra request appears at back end"]
    G --> H["Bypass checks or poison cache or steal response"]
```

## How the Variants Work Conceptually

### CL.TE

The attacker sends a request with both headers. The front end trusts `Content-Length` and forwards a body of that size. The back-end trusts chunked encoding and reads a smaller chunked body. The bytes after the zero chunk remain in the connection buffer and become the start of a new request at the back end.

### TE.CL

The front end trusts chunked encoding and forwards the chunked body. The back end trusts `Content-Length`, which declares a smaller size. The remaining bytes become a new request at the back end.

### TE.TE

Both components support chunked encoding, but the attacker obfuscates the header so one component ignores it. Techniques include unusual spacing, duplicate headers with different values, or mixed case. A component that ignores the header falls back to Content-Length, creating a disagreement.

> [!important]+ Obfuscation relies on parser differences
>
> A header written as `Transfer-Encoding: chunked` and one written with extra whitespace are semantically similar to a human but may be treated differently by two implementations. Strict normalization at the edge removes this ambiguity.

## Prerequisites

For smuggling to work, the following conditions usually hold:

1. A chain of at least two HTTP parsers, such as a proxy and an origin.
2. The two parsers apply different framing rules, or can be made to do so.
3. The chain reuses connections so leftover bytes can be interpreted later.
4. The front end does not reject ambiguous messages.

A single application server with one parser is not vulnerable to classic smuggling between components, though it may have other parser bugs. HTTP/2 and HTTP/3 do not use text framing, but translation to HTTP/1.1 at an origin can reintroduce the problem. See [[HTTP-2]] and [[HTTP-Multiplexing]].

## Impact

Potential consequences include:

- Access control bypass: the smuggled request reaches an internal path the front end would have blocked.
- Request theft: the smuggled prefix attaches to another user's request, causing the server to return that user's response to the attacker.
- Cache poisoning: the smuggled response is stored by a shared cache and served to other users. See [[HTTP-Caching-and-Conditional-Requests]].
- Security control bypass: WAF rules applied at the front end do not see the smuggled request.
- Session compromise: captured responses may contain cookies or tokens.

Impact depends on the deployment. A chain with an authenticated admin interface behind the proxy is far more serious than a simple static site.

## Detection Concepts

Detection focuses on ambiguity and disagreement:

- Look for requests containing both `Content-Length` and `Transfer-Encoding`.
- Compare front-end and back-end logs for the same client request. A mismatch suggests desynchronization.
- Test your own chain with carefully crafted messages in a lab.
- Monitor for unusual chunk sizes, duplicate framing headers, and odd whitespace in header names.
- Use automated scanners in authorized environments only.

> [!warning]+ Do not probe third-party systems
>
> Smuggling tests can affect other users of a shared service because they manipulate shared connections and caches. Only test systems you own or have explicit written permission to assess.

## Prevention and Mitigation

- Reject any request that contains both `Content-Length` and `Transfer-Encoding` at the edge.
- Normalize header names and values, removing unusual whitespace and duplicate conflicting fields.
- Use the same HTTP implementation and configuration in the front end and back end where possible.
- Ensure the front end rewrites or strips all framing headers before forwarding, so the back end sees a single unambiguous rule.
- Disable connection reuse between front end and back end if smuggling cannot otherwise be eliminated. This costs performance but removes the shared buffer.
- Keep proxy and server software patched.
- Avoid translating HTTP/2 requests into ambiguous HTTP/1.1 messages.
- Apply authorization at the origin as well as the edge, so a smuggled request still faces checks.

> [!important]+ Fix the parser disagreement, not just the symptom
>
> A WAF rule that blocks one payload shape can be bypassed by another shape. The durable fix is to make message boundaries unambiguous for every component.

Limitations include legacy equipment that cannot be reconfigured. In such cases, isolating the legacy component and disabling connection reuse may be the only practical mitigation.

## Practical Examples

These examples use a local lab proxy and origin only.

### Example 1: Sending conflicting framing headers to your own server

```bash
curl -s -o /dev/null -w '%{http_code}\n' \
  -X POST http://127.0.0.1:8000/upload \
  -H "Transfer-Encoding: chunked" \
  -H "Content-Length: 5" \
  --data-binary '0\r\n\r\n'
```

Purpose: this sends both framing headers. A hardened server should return 400. A 200 response means the configuration is ambiguous.

Prerequisites: curl and a local server or proxy you control.

Expected output is illustrative: `400` for a hardened setup.

Security implications: accepting both headers is a precondition for many smuggling variants. Test every hop separately and together.

Verification: compare results at the origin directly and through the proxy. Differences reveal parser disagreement.

### Example 2: Observing raw bytes with Python

```python
import socket

raw = (
    "POST /upload HTTP/1.1\r\n"
    "Host: 127.0.0.1:8000\r\n"
    "Content-Length: 6\r\n"
    "Transfer-Encoding: chunked\r\n"
    "Connection: close\r\n"
    "\r\n"
    "0\r\n\r\n"
)

with socket.create_connection(("127.0.0.1", 8000), timeout=5) as s:
    s.sendall(raw.encode("ascii"))
    print(s.recv(4096).decode("utf-8", errors="replace")[:200])
```

Purpose: this sends a deliberately ambiguous request to your own server and prints the response. It shows how little data is needed to create framing conflict.

Prerequisites: Python 3.11 and a local server you control.

Expected output is illustrative: `HTTP/1.1 400 Bad Request` for a hardened service.

Security implications: raw socket tests bypass library validation. Use them only in authorized labs.

Common errors: a timeout means the server is waiting for more bytes because the framing was incomplete.

Verification: remove one of the framing headers and confirm normal processing.

### Example 3: Checking header normalization at a proxy

```python
import requests

headers = {
    "Transfer-Encoding": "chunked",
    "Content-Length": "6",
}
try:
    r = requests.post(
        "http://127.0.0.1:8080/upload",
        headers=headers,
        data="0\r\n\r\n",
        timeout=5,
    )
    print("Status:", r.status_code)
except requests.exceptions.RequestException as exc:
    print("Rejected or failed:", type(exc).__name__)
```

Purpose: this sends the conflicting pair through a local proxy. The proxy should reject or normalize it before it reaches the origin.

Prerequisites: Python 3.11, requests, and a local proxy on port 8080.

Expected output is illustrative: `Status: 400` or a connection error.

Security implications: a proxy that forwards both headers unchanged creates risk. Configure it to strip or reject them.

Verification: inspect origin logs to confirm the ambiguous message never arrived.

## Advanced Topics

CL.CL smuggling uses duplicate Content-Length headers with different values. If one component reads the first and another reads the last, boundaries differ. Header obfuscation includes tab characters, extra spaces, and mixed casing. A robust edge rejects all such inputs rather than trying to guess intent.

Smuggling can target caches. If the smuggled response is stored under a popular cache key, every visitor receives it. This turns a targeted request into a site-wide issue. See [[Content-Delivery-Networks]].

HTTP/2 downgrade attacks occur when a front end accepts HTTP/2 from clients but forwards HTTP/1.1 to an origin. If the gateway copies headers incorrectly or creates a conflicting framing header, classic smuggling becomes possible even though the client used a modern protocol. Review translation code carefully.

Research on parser differentials shows that tolerance is dangerous. A parser that accepts a malformed message may be helpful for compatibility but creates disagreement with stricter parsers. Security posture improves when every component rejects the same malformed inputs.

## Common Misconceptions

- Misconception: HTTPS prevents smuggling. Correction: TLS protects transport. Both parsers see the same plaintext after decryption.
- Misconception: HTTP/2 eliminates smuggling. Correction: it removes text framing on that hop, but translation to HTTP/1.1 can reintroduce it.
- Misconception: only the front end needs patching. Correction: the whole chain must agree.
- Misconception: a failed smuggling attempt has no effect. Correction: it can desynchronize a shared connection and affect other users.

## Worked Scenario: Building a Smuggling Test Plan for Your Own Chain

A security engineer plans an authorized test of a lab chain. Before sending anything, the engineer defines safety rules: only lab hosts, no third-party traffic, and a connection reset after each experiment so a desynchronized buffer cannot affect later work.

The first phase is discovery. The engineer sends a normal POST with verbose output and records which headers the proxy adds. Both framing headers are present in the forwarded request when the client sends them, which shows the proxy does not strip them. This is a finding on its own.

The second phase is conflict testing. The engineer sends a message with both `Content-Length` and `Transfer-Encoding: chunked` to the proxy and then directly to the origin. The proxy accepts it and forwards it. The origin accepts it. The engineer records the status from each path. Acceptance by both is not proof of smuggling, but it confirms that ambiguity is allowed.

The third phase checks interpretation. With careful chunk sizes, the engineer observes that the origin logs two requests for one client request while the proxy logs one. This is evidence of desynchronization. The engineer stops immediately rather than trying to exploit it further, because the goal is to document the defect safely.

The fourth phase is impact assessment. The engineer checks whether the second request could reach an administrative path that the proxy blocks. It can. The engineer also checks whether a shared cache exists and whether a response could be poisoned. Both conditions are present in the lab. The finding is rated high severity.

The fifth phase is remediation. The proxy is configured to reject conflicting framing headers and to strip all forwarding headers from clients. The origin is configured to reject the same messages. Connection reuse between the two is disabled temporarily. The engineer repeats every phase and confirms that the proxy returns 400 before the origin sees the message.

The sixth phase is regression. The exact test requests are stored as scripts that run on every configuration change. When a parser library is upgraded, the scripts catch a return of ambiguous acceptance.

The scenario shows that smuggling testing is disciplined engineering, not a collection of payloads. Each phase has a specific question, a safe boundary, and a recorded result. The root fix is always parser agreement, and the evidence should prove that agreement was restored.

## The Role of Proxy Configuration

Proxy configuration decides whether smuggling is possible. Three settings matter most. First, the proxy must reject requests with conflicting framing headers before it routes them. Second, the proxy must write its own forwarding headers rather than appending to values from the client. Third, the proxy must handle connection reuse to the origin in a way that keeps boundaries aligned.

A proxy that performs TLS termination adds another dimension. It sees plaintext and may modify the request before forwarding. If it adds a header that the origin interprets differently, the two parsers diverge. If it rewrites a path without normalizing encoded characters, the origin may route to a different resource. Each modification should be tested by observing the exact bytes at the origin.

Timeouts also matter. A proxy that waits indefinitely for a slow body can be held open by an attacker. A short body read timeout limits this. A limit on the number of headers and the total header size prevents memory exhaustion. These are the same controls that help against denial of service, and they reduce the room for ambiguous input.

Logging should capture enough to reconstruct a desynchronization. Record the request method, target, selected backend, framing headers, and response status. When two log entries disagree, the discrepancy points to the parser difference. Correlation identifiers that follow a request across hops help, but in smuggling cases the front end and back end may disagree about how many requests occurred. That disagreement itself is evidence.

Finally, patch management is part of the defense. Smuggling techniques have evolved as implementations changed. A proxy version that was safe against known payloads may become vulnerable after a configuration change or an upgrade that alters parsing. Re-run the lab tests after any change to the HTTP stack.

## Summary

Request smuggling arises when front-end and back-end parsers disagree about HTTP message boundaries. Classic variants are CL.TE, TE.CL, and TE.TE. The root cause is ambiguous framing, often involving both Content-Length and chunked transfer encoding. Impact includes access control bypass, request theft, and cache poisoning. Reject ambiguous messages, normalize headers, align parsers, patch software, and test your own chain in a lab. The next note explains proxy behavior more broadly, since proxies create many of the conditions that enable smuggling.

## References

- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112#section-6.3) — RFC 9112 section 6.3 — RFC Editor. Accessed 2026-11-26.
- [HTTP Request Smuggling](https://portswigger.net/web-security/request-smuggling) — PortSwigger. Accessed 2026-11-26.
- [OWASP: HTTP Request Smuggling](https://owasp.org/www-community/attacks/HTTP_Request_Smuggling) — OWASP. Accessed 2026-11-26.
- [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — RFC 9113 — RFC Editor. Accessed 2026-11-26.
- [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) — National Vulnerability Database, NIST. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — Daniel Stenberg and the curl project. Accessed 2026-11-26.
- [Python socket documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation. Accessed 2026-11-26.
