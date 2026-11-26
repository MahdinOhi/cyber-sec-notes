---
title: Origin Comparison
aliases:
  - Comparing Origins
  - Same Origin Comparison
tags:
  - web-security
  - browser
  - origin
  - cors
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Origin Comparison

Origin comparison is the procedure a browser uses to decide whether two documents share an origin. The result drives the Same-Origin Policy, cross-origin resource sharing (CORS), message validation, and storage access. This note gives the exact comparison rules, shows worked examples, and explains where mistakes occur. The definition is in [[Origin-Definition]] and the policy is in [[Same-Origin-Policy]].

> [!info]+ Key idea
>
> Two origins match only when scheme, host, and port are identical after normalization. Browsers compare serialized values, not raw URL strings. Subdomains and different ports never match.

## Fundamentals

### The comparison rule

Given two URLs, the browser computes an origin for each and compares the three components.

1. Compare schemes after lowercasing.
2. Compare hosts after normalization, including lowercasing and international domain handling.
3. Compare ports, using the scheme's default port when none is written.

All three must match. If any component differs, the origins are different. There is no partial match and no wildcard in the comparison itself.

> [!important]+ Verified rule
>
> The Same-Origin Policy uses scheme, host, and port. It does not use path, query string, or fragment. Two URLs with different paths but the same scheme, host, and port are the same origin.

### Worked examples

| URL A | URL B | Result | Explanation |
|---|---|---|---|
| `https://example.com/a` | `https://example.com/b?x=1` | Same | Path and query are ignored |
| `https://example.com` | `https://example.com:443` | Same | 443 is the HTTPS default |
| `https://EXAMPLE.com` | `https://example.com` | Same | Host is normalized to lowercase |
| `http://example.com` | `https://example.com` | Different | Scheme differs |
| `https://example.com` | `https://www.example.com` | Different | Host differs |
| `https://example.com` | `https://example.com:8080` | Different | Port differs |
| `https://example.com` | `http://example.com:80` | Different | Scheme and port differ |

### Terminology

- Serialization (converting an origin to its canonical string).
- Normalization (applying lowercase and default-port rules).
- Tuple origin (scheme, host, port, and domain).
- Opaque origin (an origin with no comparable value).
- Public suffix (a domain suffix such as `com` or `co.uk` used to define registrable domains).

## Technical internals

### How browsers compute the origin

The browser parses the URL using the URL Standard. It extracts the scheme, host, and port. It lowercases the scheme and host. It replaces a missing port with the scheme default. It then serializes the result. Comparison is effectively string equality on the serialized value.

Internationalized domain names are converted using the rules in the URL Standard. This prevents two visually similar names from being treated differently when they are equivalent under the standard. Punycode representation appears in the serialized origin.

### Opaque origins in comparison

An opaque origin does not match any origin by value, including another opaque origin. Its serialization is `null`. When a server sees `Origin: null`, it cannot tell which document sent the request. This is why a CORS allowlist must not include `null`. See [[Origin-Reflection-and-Null-Origin]].

> [!warning]+ Security note
>
> A sandboxed iframe without `allow-same-origin` and a `data:` URL document can produce null origins. Treating null as trusted effectively allows those documents to read responses.

### Origin versus site comparison

Site comparison is different. It uses scheme and registrable domain. Two subdomains of the same registrable domain are the same site but different origins. [[Site-Isolation]] uses site comparison, and [[Browser-Storage-Boundaries]] shows where the two concepts affect storage.

### Where comparison results are used

- DOM access between frames.
- CORS checks on fetch responses.
- Validation of `postMessage` events.
- WebSocket handshake origin checks.
- Some server-side cross-site request forgery defenses.

Each context should use the same rules. A mismatch between browser and server comparison creates security gaps.

## Security analysis

### Threat model

The attacker wants a comparison to succeed when it should fail. Techniques include using a lookalike domain, a different port, a subdomain, or an opaque origin that serializes to null. Prerequisites are control over a document or a domain name.

The attack surface includes CORS allowlists, message handlers, and server-side origin checks.

### Impact of incorrect comparison

- An attacker origin is granted CORS access to sensitive responses.
- A message handler accepts commands from an attacker page.
- A server treats a cross-site request as same-site.
- Data is exposed across tenant boundaries hosted on subdomains.

### Detection

1. Use exact equality on serialized origins.
2. Reject null origins in allowlists.
3. Test subdomain and port variants in a local lab.
4. Verify that suffix matching is not used.
5. Check that WebSocket origin validation exists.

> [!warning]+ Safety boundary
>
> Keep origin comparison tests on local hosts. Do not attempt to bypass origin checks on real services.

### Prevention principles

1. Use platform APIs such as `URL.origin` to compute values.
2. Compare with exact equality or set membership.
3. Do not use `startsWith`, `endsWith`, or regular expressions on host names.
4. Never allow `null`.
5. Record the canonical origin in configuration and documentation.

## Practical implementation

### Comparing origins in JavaScript

```javascript
// Lab demonstration of origin comparison.
const a = new URL("https://example.com:443/page").origin;
const b = new URL("https://example.com/other?q=1").origin;
const c = new URL("https://api.example.com/page").origin;

console.log(a === b); // true
console.log(a === c); // false
```

Explain the code. The `URL` object computes canonical origins. The first comparison is true because the default port is omitted and path and query are ignored. The second is false because the host differs. Dependencies are a browser or Node.js 20. Expected output is `true` then `false`. Security implication: platform serialization avoids manual mistakes. A common error is comparing `location.host` values, which include the port and may not normalize defaults. Verify by adding a URL with an explicit nondefault port.

### A strict server-side check

```python
# Secure exact origin comparison in a local lab.
ALLOWED = {"https://app.example.com"}

def allowed(origin: str | None) -> bool:
    if not origin:
        return False
    if origin == "null":
        return False
    return origin == next(iter(ALLOWED))
```

Explain the code. The function rejects missing and null origins and uses exact equality. For multiple origins, use set membership. Dependencies are Python 3.11. Expected output is a boolean. Security implication: exact comparison prevents lookalike domains. A common error is normalizing by removing the port. Verify by testing `https://app.example.com.evil.test` in the lab.

### Testing comparison with fetch

```javascript
// Page at http://127.0.0.1:8000 tests two target origins.
for (const url of ["http://127.0.0.1:8000/data", "http://localhost:8000/data"]) {
  fetch(url)
    .then((r) => console.log(url, r.type, r.status))
    .catch((e) => console.log(url, "blocked", e.name));
}
```

Purpose: the first URL has the same origin as the page, so the response is readable. The second uses `localhost` instead of `127.0.0.1`, which is a different host string and therefore a different origin. Dependencies are a local page and a small server. Expected output shows one readable response and one blocked response unless CORS headers allow it. Security implication: host strings matter even on the same machine. A common error is treating localhost aliases as interchangeable. Verify by inspecting server logs to confirm both requests arrived.

## Advanced topics

### Internationalized domains

Domains with non-ASCII characters are converted to punycode for comparison. This prevents visual spoofing from being treated as distinct. Developers should compare serialized origins rather than display names.

### Port normalization traps

A missing port uses the scheme default. An explicit default port produces the same origin. An explicit nondefault port produces a different origin. Configuration files should state exact serialized origins so that no normalization is needed at runtime.

### Relationship to CORS

CORS uses origin comparison to decide whether a response may be shared. The `Origin` header carries the serialized origin of the requesting page. The server compares it with an allowlist and returns an `Access-Control-Allow-Origin` value. [[Access-Control-Allow-Origin]] explains the response header in detail.

## Common mistakes and misconceptions

1. Thinking paths affect origin. They do not.
2. Treating `localhost` and `127.0.0.1` as the same origin. They are different hosts.
3. Using suffix matching on an allowlist. Use exact values.
4. Allowing `null` for local development and forgetting to remove it.
5. Comparing host names from `document.location` without normalization.

## Summary

Origin comparison requires exact equality of normalized scheme, host, and port. Paths, queries, and fragments are irrelevant. Use platform serialization and exact matching. Opaque origins serialize to null and must never be trusted. Correct comparison underpins frame access, CORS, messaging, and WebSocket validation.


## Review questions with worked answers

This section reinforces the comparison rule with questions that commonly appear in tests and code reviews. Each answer explains the reasoning, not just the result.

Question one. Do `https://example.com/a` and `https://example.com/b` share an origin? Yes. The path is not part of the origin tuple. Script from the first URL can read the document at the second URL if both are loaded in the same browsing context. This surprises learners who focus on URLs rather than origins.

Question two. Do `https://example.com` and `https://example.com:443` share an origin? Yes. Port 443 is the default for HTTPS, so the serialized origin omits it. A handwritten comparison that includes the literal port will fail here. Use the platform URL parser.

Question three. Do `http://example.com` and `https://example.com` share an origin? No. The scheme differs. HTTPS provides transport security and a different default port. Treating them as the same would let a page loaded over an insecure connection read secure content.

Question four. Do `https://example.com` and `https://www.example.com` share an origin? No. The host strings differ. They are the same site under the registrable domain rule, so site isolation may place them in the same renderer process. The Same-Origin Policy still blocks document reads between them.

Question five. Do `http://127.0.0.1:8000` and `http://localhost:8000` share an origin? No. Host comparison is textual after normalization. The two names resolve to the same machine but are different hosts. A local development setup that mixes them will produce confusing CORS errors.

Question six. What is the origin of a document in a sandboxed iframe without the allow-same-origin token? It is opaque. Its serialization is `null`. It does not match any other origin, including another opaque origin. It cannot be granted CORS access by a safe server.

Question seven. Why must a server never add `null` to a CORS allowlist? Because null identifies no particular site. Sandboxed frames and data URLs can produce it. Accepting null grants those documents read access to responses. An attacker can place a malicious document in such a context and relay the data out.

Question eight. Which parts of a URL are ignored during origin comparison? Path, query string, and fragment. They never influence the decision. Two URLs that differ only in those parts share an origin.

Question nine. Why is exact comparison required rather than suffix matching? Because a lookalike host such as `app.example.com.attacker.test` ends with the trusted string but belongs to a different organisation. Exact set membership rejects it.

Question ten. Where is origin comparison used besides fetch? It is used for DOM access between frames, validation of postMessage events, WebSocket handshake checks, and storage access. A consistent definition across these contexts is important.

## Extended scenario: debugging a failing integration

A developer reports that a browser page cannot read an API response, although a command-line client can. The first question is whether the request reached the server. Check server logs. If it did, the issue is the response header or the origin comparison. If it did not, check the network path and any preflight failure.

The second question is which origin the browser sent. Read the Origin header in the server log. Compare it byte for byte with the configured allowlist. Common differences are an explicit default port, a trailing dot in the host, a subdomain, or the use of localhost versus an IP address. The platform serializer removes a default port but does not rewrite one host name into another.

The third question is whether credentials were involved. A credentialed request needs a specific origin and the credentials header. A wildcard will be rejected. A non-simple request also needs a successful preflight with matching methods and headers. Walk through the four checks in order and the cause becomes visible.

```python
# Illustrative debugging helper for a local lab.
from urllib.parse import urlsplit

def describe(url):
    p = urlsplit(url)
    return {"scheme": p.scheme, "host": p.hostname, "port": p.port}

print(describe("https://example.com:443/a"))
print(describe("https://www.example.com/a"))
```

Purpose: the helper prints the components that matter for comparison. Dependencies are Python 3.11. Expected output shows the scheme, host, and port for each URL. Security implication: seeing the components makes a mismatch obvious. A common error is comparing whole URLs. Verify by adding a URL with an unusual port.

## Extended scenario: migration to a new domain

When an application moves to a new domain, every CORS allowlist entry must be updated. A staged migration often has both old and new origins active. Keep both in the allowlist during the transition, and remove the old one on a fixed date. Record the date and the owner. Leaving both indefinitely doubles the attack surface if either origin is compromised.

Check other origin-dependent settings at the same time. Cookie domains may need widening temporarily. postMessage handlers may need a second trusted origin. WebSocket origin validation may need the new value. A migration that updates only the CORS header leaves the rest inconsistent.

## Final notes on precision

Origin comparison is a small rule with wide consequences. Use canonical serialization, exact equality, and platform libraries. Keep a written record of the trusted origins for each application. Treat any acceptance of null or lookalike hosts as a defect. These habits turn a subtle browser rule into a reliable engineering control.


## Extended scenario: verifying comparison in code review

A reviewer examines a function that decides whether a request origin is trusted. The code lowercases the origin string and checks whether it starts with a trusted prefix. The reviewer rejects it. A prefix check accepts a trusted domain followed by extra characters. The correct implementation compares against a set of exact serialized origins.

The reviewer also checks the value used for the comparison. The code reads a header that a proxy may rewrite. Confirm which header carries the browser-supplied origin in your architecture. Use the standard Origin header where available and verify that proxies preserve it.

## Extended scenario: comparison in WebSocket handshakes

A WebSocket handshake includes an Origin header. The server compares it with a set of allowed browser origins. The comparison must be exact. A suffix check admits lookalike hosts. The server must also authenticate the connection, because a non-browser client can set the header to any value.

## Extended scenario: opaque origins in practice

A message handler receives an event whose origin is null. The handler must reject it. A developer may argue that the message came from an expected frame. The frame may have been sandboxed or navigated to a data URL, which changes its origin to opaque. Reject null regardless of assumptions.

## Extended scenario: changing host names

An application moves from a production domain to a new one. Every place that compares origins must be updated: CORS allowlists, message handlers, WebSocket validation, and analytics allowlists. A migration checklist should list all of them. A missed entry either breaks a feature or leaves an obsolete trusted origin.

Remove the old origin after the transition. Keeping it means a page on the old domain, which may no longer be under your control, remains trusted. Record the removal date.

## Extended scenario: teaching the rule

A simple exercise uses four pairs of URLs and asks whether each pair shares an origin. Include a default port case, a subdomain case, a scheme case, and a path case. Learners usually miss the default port and assume subdomains match. Explain that the rule is mechanical: serialize both and compare exact strings.

## Final checklist

Compute origins with a platform parser. Compare exact serialized values. Reject null. Avoid suffix and prefix rules. Keep a written list of trusted origins and review it when domains change. Apply the same rule in CORS, messaging, and WebSocket validation.


## Final note on comparison discipline

Origin comparison is exact equality of normalized scheme, host, and port. Compute values with a platform parser. Compare serialized strings. Reject null and missing values. Do not use suffix or prefix rules. Keep a written list of trusted origins and review it when domains change.

The same rule applies in CORS allowlists, postMessage receivers, and WebSocket handshake checks. A mismatch in any of them creates a gap. Test the trusted, unknown, lookalike, and null cases. Cite the WHATWG HTML Standard, the URL Standard, the Fetch Standard, and MDN, and record the access date for each.


## Closing paragraph

Comparison is the mechanism behind several browser rules. Get it wrong in one place and a gap appears in CORS, messaging, or WebSocket validation. Use a platform parser, serialize, compare exact values, and reject null. Keep a written list of trusted origins with an owner and a review date. Test trusted, unknown, lookalike, and null origins. The WHATWG HTML Standard and URL Standard define the rules, the Fetch Standard uses them for CORS, and MDN explains the behavior. Record the access date for each reference above.


## Last note on comparison discipline

Origin comparison is the small rule behind several large controls. It requires exact equality of normalized scheme, host, and port. Compute values with a platform parser such as the URL object or urllib.parse. Serialize before comparing. Reject null and missing values explicitly. Never use a prefix or suffix rule, because a lookalike host can contain a trusted name without being that host.

The same rule appears in CORS allowlists, postMessage receivers, and WebSocket handshake validation. A mistake in one of them creates a gap even if the others are correct. Keep a written list of trusted origins with an owner and a review date. When a domain changes, update every place that compares origins and remove the old entry after the transition. Test four values in continuous integration: a trusted origin, an unknown origin, a lookalike origin, and null.

Local development is a common source of confusion. The names localhost and 127.0.0.1 are different hosts, and different ports are different origins. Use one consistent local origin in development so that behavior matches production. Cite the WHATWG HTML Standard, the URL Standard, the Fetch Standard, and MDN. Record the access date for each source in the references above. This closes the origin comparison note.


## Diagram: the comparison procedure

The diagram below shows the decision steps for comparing two origins.

```mermaid
flowchart TD
  A["Two URLs"] --> B["Serialize each origin"]
  B --> C{"Scheme matches"}
  C -->|no| D["Different origins"]
  C -->|yes| E{"Host matches"}
  E -->|no| D
  E -->|yes| F{"Port matches"}
  F -->|no| D
  F -->|yes| G["Same origin"]
  H["Opaque origin"] --> I["Serializes to null"]
  I --> J["Never treat as trusted"]
```

The three comparisons must all succeed. Path, query, and fragment are not examined. An opaque origin serializes to null and must never be treated as a trusted match.

## References

- [WHATWG HTML Living Standard: Origin](https://html.spec.whatwg.org/multipage/origin.html) — WHATWG. Accessed 2026-11-26.
- [URL Standard](https://url.spec.whatwg.org/) — WHATWG. Accessed 2026-11-26.
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: Origin header](https://fetch.spec.whatwg.org/#origin-header) — WHATWG. Accessed 2026-11-26.
- [W3C CORS specification](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [Public Suffix List](https://publicsuffix.org/) — Mozilla. Accessed 2026-11-26.
- [MDN: Window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
