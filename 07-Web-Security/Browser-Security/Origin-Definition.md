---
title: Origin Definition
aliases:
  - Origin
  - Tuple Origin
tags:
  - web-security
  - browser
  - origin
  - standards
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Origin Definition

An origin is the security identity of a document on the web. It decides which documents can read each other's data and which storage a page may access. This note defines origin precisely, explains tuple origins and opaque origins, and shows how schemes, hosts, and ports combine. The comparison procedure is in [[Origin-Comparison]] and the policy that uses origins is in [[Same-Origin-Policy]].

> [!info]+ Key idea
>
> An origin is a scheme, a host, and a port. Two documents share an origin only when all three match exactly. Some documents receive an opaque origin that matches nothing, not even itself by value.

## Fundamentals

### The three-part definition

The web origin is a tuple of three values:

1. Scheme, such as `http`, `https`, or `ftp`.
2. Host, such as `example.com` or `127.0.0.1`.
3. Port, such as `80`, `443`, or `8080`.

When the port is not written in a URL, the default port for the scheme is used. HTTPS defaults to 443 and HTTP defaults to 80. This is why `https://example.com` and `https://example.com:443` are the same origin.

> [!important]+ Verified definition
>
> The WHATWG HTML Standard defines an origin as an opaque origin, a tuple origin, or a module map. A tuple origin consists of a scheme, host, port, and domain. This note covers the common tuple and opaque cases. The full specification is in the references.

### Why all three parts matter

Each part reflects a security boundary. The scheme determines the transport and its protections. The host identifies the organisation or service. The port distinguishes separate services on the same machine. If any part were ignored, two different services could read each other's data.

For example, a development server on port 3000 and a production server on port 443 may run on the same host. Treating them as the same origin would let development script read production data. The port rule prevents that.

### Terminology

- Tuple origin (an origin made of scheme, host, port, and domain).
- Opaque origin (an origin with no serializable value, used for isolated or local documents).
- Serialization (the process of writing an origin as a string).
- Default port (the port implied by a scheme when none is specified).
- Host (the domain or address part of a URL).
- Registrable domain (the domain plus public suffix, used to define a site).

## Technical internals

### Comparison examples

The table below shows common comparisons. Each row states whether the two documents share an origin.

| Document A | Document B | Same origin | Reason |
|---|---|---|---|
| `https://example.com/a` | `https://example.com/b` | Yes | Scheme, host, port match |
| `https://example.com` | `https://example.com:443` | Yes | 443 is the HTTPS default |
| `http://example.com` | `https://example.com` | No | Scheme differs |
| `https://example.com` | `https://api.example.com` | No | Host differs |
| `https://example.com` | `https://example.com:8080` | No | Port differs |
| `http://127.0.0.1:8000` | `http://localhost:8000` | No | Host strings differ |
| `file:///C:/lab/a.html` | `file:///C:/lab/b.html` | Implementation-defined | Often opaque origins |

The last row deserves attention. Local files often receive opaque origins or implementation-specific treatment. Do not assume two local files share an origin. Test in the target browser.

### Serialization

A tuple origin serializes to the scheme, `://`, the host, and the port when the port is not the default. For example, `https://example.com:8443` serializes as `https://example.com:8443`, while `https://example.com:443` serializes as `https://example.com`. This string is what appears in the `Origin` header and in the `event.origin` property of messages.

Correct serialization matters for CORS. A server that compares raw strings must handle default ports correctly. A mismatch can cause a legitimate request to be denied or an unintended origin to be accepted.

### Opaque origins

An opaque origin has no scheme, host, or port that script can compare. It occurs in several cases:

- Documents loaded from a sandboxed iframe without `allow-same-origin`.
- Documents loaded from `data:` URLs in many contexts.
- Local files in some browsers.
- Documents created by certain redirects or policies.

An opaque origin serializes to the string `null`. This creates risks when a server reflects the `Origin` header into CORS headers, because an attacker may be able to produce a request with a null origin. The risk is covered in [[Origin-Reflection-and-Null-Origin]].

> [!warning]+ Security note
>
> A server that treats `null` as trusted can be attacked from sandboxed documents or data URLs. Do not add `null` to a CORS allowlist.

### Origin versus site

A site is scheme plus registrable domain. `https://www.example.com` and `https://shop.example.com` are the same site but different origins. Site isolation uses the site concept, while the Same-Origin Policy uses the origin concept. The distinction is explained in [[Site-Isolation]].

The `public suffix list` determines which domains count as registrable. For example, `example.co.uk` is registrable while `co.uk` is a public suffix. Browsers maintain this list to prevent a site from being defined too broadly.

### Origin in protocols

HTTP requests carry an `Origin` header for certain cross-origin requests. WebSocket handshakes include an `Origin` header that servers should validate. The `postMessage` API exposes `event.origin` so receivers can validate senders. CORS response headers carry origin values. Each context uses the same definition.

## Security analysis

### Threat model

The attacker wants two documents to be judged same-origin when they are not, or wants a server to believe a request came from a trusted origin. Prerequisites include control over a subdomain, a port on a host, or a document with an opaque origin.

The attack surface includes origin comparison in browsers, origin reflection in servers, and parsing differences between components.

### Impact of origin confusion

- Cross-origin data reads when a comparison is too loose.
- Authorization bypass when a server trusts a spoofable origin value.
- CORS misconfiguration that allows attacker origins.
- Session data leakage across subdomains.

### Detection

1. Compare origins using exact scheme, host, and port rules.
2. Check that CORS allowlists contain exact serialized origins.
3. Reject `null` unless there is a specific and safe reason.
4. Verify that WebSocket handshakes validate the origin.
5. Test with subdomains and alternate ports in a local lab.

> [!warning]+ Safety boundary
>
> Keep origin tests on local hosts. Do not attempt to subvert origin checks on third-party services.

### Prevention principles

1. Use exact string comparison after canonical serialization.
2. Avoid suffix or substring matching on host names.
3. Never allow `null` as a trusted origin.
4. Treat `Origin` as a hint, not proof of identity; pair with tokens.
5. Keep subdomains under control because they can affect site-level policies.

## Practical implementation

### Computing origins in JavaScript

```javascript
// Lab demonstration of origin serialization.
const locations = [
  "https://example.com/page",
  "https://example.com:8443/page",
  "http://127.0.0.1:8000/lab",
];

for (const value of locations) {
  const url = new URL(value);
  console.log(value, "->", url.origin);
}
```

Explain the code. The `URL` object provides an `origin` property that serializes the tuple according to the standard. Expected output shows that the default port is omitted and the custom port is kept. Dependencies are a browser or Node.js 20. Security implication: use platform serialization instead of hand-built strings. A common error is concatenating protocol and host while forgetting default ports. Verify by adding a URL with an explicit default port.

### Parsing origins in Python

```python
# Illustrative origin serialization for a local lab.
from urllib.parse import urlsplit

DEFAULT = {"http": 80, "https": 443}

def origin_of(url: str) -> str:
    parts = urlsplit(url)
    scheme = parts.scheme.lower()
    host = (parts.hostname or "").lower()
    port = parts.port
    if port is None or port == DEFAULT.get(scheme):
        return f"{scheme}://{host}"
    return f"{scheme}://{host}:{port}"

print(origin_of("https://example.com:443/a"))
print(origin_of("https://example.com:8443/a"))
```

Purpose: the function builds a serialized origin from a URL. It lowercases scheme and host and omits default ports. Dependencies are Python 3.11 standard library. Expected output is `https://example.com` and `https://example.com:8443`. Security implication: canonical comparison reduces false accepts. A common error is comparing raw URL strings. Verify by passing a URL with an uppercase host and confirming normalization.

### A strict server-side allowlist

```python
# Secure exact origin comparison in a local lab.
ALLOWED_ORIGINS = {"https://app.example.com", "https://admin.example.com"}

def is_allowed(origin: str | None) -> bool:
    if not origin or origin == "null":
        return False
    return origin in ALLOWED_ORIGINS
```

Explain the code. The allowlist contains exact serialized origins. A missing or null origin is rejected. The comparison uses set membership rather than prefix matching. Dependencies are Python 3.11. Expected output is a boolean. Security implication: exact matching prevents `https://app.example.com.attacker.net` from being accepted. A common error is using `origin.endswith("example.com")`. Verify by testing a lookalike domain in the lab.

## Advanced topics

### Domain and document.domain

A tuple origin historically included a domain value that could be relaxed by setting `document.domain`. This allowed same-site subdomains to become same-origin. Modern browsers have removed or restricted this behaviour. Do not design applications around it. Use `postMessage` for controlled cross-origin communication instead.

### Opaque origins in detail

Opaque origins still have an internal identity so a document can access its own storage and DOM. They simply cannot be compared by value with another origin. Two sandboxed documents may each have an opaque origin that is not equal to the other's. Serializing either produces `null`, which is why reflection of null origins is dangerous.

### Relation to storage boundaries

Cookies use domain and path rules rather than the full origin tuple. This is why a subdomain can sometimes read a parent domain cookie. Web Storage and IndexedDB use origins. [[Browser-Storage-Boundaries]] explains the differences.

## Common mistakes and misconceptions

1. Ignoring the port. Different ports are different origins.
2. Treating subdomains as the same origin. They are the same site only.
3. Believing `file:` documents always share an origin. Behaviour varies.
4. Adding `null` to a CORS allowlist. It is not a trustworthy identity.
5. Comparing host names with suffix matching. Use exact canonical values.

## Summary

An origin is a scheme, host, and port triple serialized by platform rules. Tuple origins cover normal web documents. Opaque origins cover sandboxed, local, and data documents and serialize to `null`. Exact comparison matters for CORS, messaging, and WebSocket validation. Never trust `null` as an allowed origin.


## Review questions with worked answers

Question one. What is a tuple origin? An origin made of scheme, host, port, and domain in the standard's model.

Question two. What port does HTTPS use by default? 443. It is omitted in serialization.

Question three. Do two different paths on one host share an origin? Yes. Path is not an origin component.

Question four. What does an opaque origin serialize to? The string null.

Question five. Which documents commonly have opaque origins? Sandboxed frames without allow-same-origin, data URL documents in many contexts, and local files in some browsers.

Question six. Why must a server reject null? Because it identifies no site and can be produced by documents an attacker controls.

## Extended scenario: default ports in configuration

A developer writes an allowlist entry as https://app.example.com:443. The browser sends Origin: https://app.example.com because the default port is omitted. Exact comparison fails. The fix stores serialized origins, not raw URL strings. Use the platform parser to normalize values before storing them. Review configuration for explicit default ports.

## Extended scenario: internationalized names

A domain with non-ASCII characters is converted to punycode for serialization. The displayed name and the serialized origin may look different. Compare serialized values, never display names. This prevents visual spoofing from being treated as a distinct origin when the standard considers it equivalent.

## Extended scenario: subdomains and tenants

Two tenant subdomains share a registrable domain but are different origins. The Same-Origin Policy blocks reads between them. Site isolation may still place them in one process. A multi-tenant application should use exact CORS origins and consider origin-based clustering. Do not rely on the site concept for tenant separation.

```python
# Illustrative origin normalization helper for a local lab.
from urllib.parse import urlsplit

DEFAULT = {"http": 80, "https": 443}

def serialized(url):
    p = urlsplit(url)
    scheme = p.scheme.lower()
    host = (p.hostname or "").lower()
    port = p.port
    if port is None or port == DEFAULT.get(scheme):
        return scheme + "://" + host
    return scheme + "://" + host + ":" + str(port)

print(serialized("https://APP.example.com:443/a"))
print(serialized("https://app.example.com:8443/a"))
```

Explain the code. The helper lowercases scheme and host and omits default ports. Dependencies are Python 3.11. Expected output is two canonical strings. Security implication: canonical values make exact comparison reliable. A common error is comparing raw URLs. Verify with an uppercase host in the lab.

## Extended scenario: opaque origins in messaging

A sandboxed frame has an opaque origin. When it sends a postMessage, the receiving handler sees event.origin as null. A handler that accepts null would treat the message as trusted. Reject null explicitly. If a sandboxed frame must communicate, give it a specific origin through a controlled arrangement and validate that origin.

## Extended scenario: documenting origins

Keep a table of the origins used by your application: the front end, the API, any partner clients, and any local development addresses. State which need CORS access. Review the table when domains change. Ambiguity about origins is a common cause of both broken integrations and permissive policies.

## Final notes

An origin is a precise tuple with precise serialization. Use platform parsers, exact comparison, and exact allowlists. Treat opaque origins as untrusted. Keep a written inventory of the origins your application relies on.


## Final review notes

Precision about origins prevents many configuration errors. Serialize with a platform parser. Omit default ports. Lowercase scheme and host. Treat internationalized domains through the standard conversion. Compare exact strings. Never use a prefix or suffix rule.

Opaque origins are the main exception. They serialize to null and identify no site. Sandboxed documents, data URLs, and local files can produce them. A CORS allowlist that includes null grants those documents access. Reject null explicitly in every origin check.

Keep a written inventory of the origins your application uses. Include front end, API, partners, and development addresses. Mark which need CORS access. Review the inventory when domains change. This small document prevents stale trust entries and helps resolve broken integrations quickly.


## Extended Q&A for the origin definition

Why does the standard include a domain component in a tuple origin? The model allows a limited relaxation historically used by document.domain. Modern browsers have largely removed that behavior, so the practical origin for web security remains scheme, host, and port. Do not design an application around domain relaxation.

How does serialization handle a host with a trailing dot? A fully qualified domain name may end with a dot. Browsers normalize this in the URL parser. Compare the serialized value, not the raw string from a request. A mismatch here can produce a surprising CORS failure.

Can two URLs with different user information share an origin? Yes. User information such as `user:pass@` is not part of the origin tuple. It is stripped during origin computation. A URL with credentials in the userinfo component still has the origin of the host. Do not include userinfo in an allowlist entry.

What happens with unusual schemes? Custom schemes may have different default ports or no default port. Serialization follows the URL Standard rules for that scheme. When in doubt, ask the browser to compute `new URL(value).origin` rather than guessing.

How should a report describe an opaque origin? State that it has no comparable value and serializes to null. Avoid saying it has no origin. A document with an opaque origin still has an internal identity so it can access its own storage and DOM. It simply cannot be compared by value with another origin.

Why does a sandboxed iframe get an opaque origin? The sandbox removes the ability to claim the parent's origin. Without this, a sandboxed frame could read same-origin data. The opaque origin is the mechanism that enforces that boundary. It is why a null origin in a CORS request is a warning sign.

What is the practical test for origin equality? Serialize both values with a platform parser and compare exact strings. Add the tests for default ports, uppercase hosts, subdomains, and null to your suite. These four cases cover the most common errors.

How do origins relate to cookies? Cookies do not use the full origin tuple. They use domain and path. A cookie set for a parent domain can reach subdomains. This is why a subdomain compromise can affect a session cookie. Treat cookie scope as a separate design question from CORS origin scope.

How do origins relate to WebSocket validation? The handshake carries an Origin header that the server should compare with a trusted set. The server must also authenticate the connection. A non-browser client can set any value. Use the header as a secondary signal, not as proof of identity.

What should a team do when adding a new subdomain? Add its serialized origin to any CORS allowlist that needs it. Update messaging handlers and WebSocket validation. Review cookie scope. Remove the entry if the subdomain is retired. A checklist makes the change repeatable.

## Extended scenario: an origin regression test

A team writes a test that feeds eight URLs through a serializer and asserts the expected origin strings. The cases cover a default port, a custom port, an uppercase host, a subdomain, a different scheme, a path change, a query change, and a null origin document. The test fails when a developer replaces the platform parser with a hand-written function. That failure is the point.

The test also asserts that comparison rejects null. A separate test asserts that a lookalike host is rejected by the CORS allowlist. Together these tests encode the rules that matter most. Run them in continuous integration so a configuration change cannot silently loosen the policy.


## Diagram: components of an origin

The diagram below shows how a URL becomes a tuple origin and how local documents become opaque origins.

```mermaid
flowchart TD
  URL["A parsed URL"] --> Scheme["Extract scheme"]
  URL --> Host["Extract host"]
  URL --> Port["Extract port or default"]
  Scheme --> Tuple["Tuple origin"]
  Host --> Tuple
  Port --> Tuple
  Tuple --> Serial["Serialized origin string"]
  Local["Sandboxed or data document"] --> Opaque["Opaque origin"]
  Opaque --> Null["Serializes to null"]
```

Read the diagram as two paths. Normal web documents produce a tuple origin with three comparable parts. Isolated documents produce an opaque origin that serializes to null. Exact comparison applies only to tuple origins.

## References

- [WHATWG HTML Living Standard: Origin](https://html.spec.whatwg.org/multipage/origin.html#origin) — WHATWG. Accessed 2026-11-26.
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [URL Standard](https://url.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [W3C Cross-Origin Resource Sharing](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [Public Suffix List](https://publicsuffix.org/) — Mozilla. Accessed 2026-11-26.
- [MDN: document.domain](https://developer.mozilla.org/en-US/docs/Web/API/Document/domain) — Mozilla. Accessed 2026-11-26.
- [MDN: Window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: CORS protocol](https://fetch.spec.whatwg.org/#cors-protocol) — WHATWG. Accessed 2026-11-26.
