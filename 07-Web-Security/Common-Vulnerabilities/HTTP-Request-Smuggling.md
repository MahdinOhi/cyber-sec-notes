---
title: HTTP Request Smuggling
aliases:
  - Request Smuggling
  - HTTP Desync Attack
tags:
  - web-security
  - http
  - protocol
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Request Smuggling

> [!info]+ Key idea
>
> HTTP request smuggling happens when a front-end proxy and a back-end server disagree about where one request ends and the next begins. An attacker crafts a request with conflicting length headers so the back end reads part of the next request as its own. The fix is consistent parsing, one trusted component, and protocol hardening.

## 1. Definition and purpose

A chain of components often sits between a user and an application: a content delivery network (CDN), a load balancer, a reverse proxy, and the application server. Each component parses HTTP requests. If two of them interpret the same bytes differently, the attacker can smuggle a request past the front end.

The classic form uses two headers that both describe the body length: `Content-Length` and `Transfer-Encoding`. If the front end uses one and the back end uses the other, the boundary between requests shifts. The attacker can then prepend data to the next user's request.

> [!note+] Related note
>
>Conceptual groundwork is in `Web-Fundamentals/HTTP-Request-Smuggling-Concepts.md` and `Web-Fundamentals/Chunked-Transfer-Encoding.md`. This note focuses on the vulnerability and its defences.

### Why it matters

A successful smuggle can bypass access controls, poison caches, steal another user's request, or force a redirect. Impact depends on what the back end does with the smuggled prefix. It is a protocol-level flaw, so application code alone may not fix it.

## 2. Fundamentals: the length ambiguity

An HTTP request body needs a length so the server knows where it ends.

- `Content-Length` states the number of bytes in the body.
- `Transfer-Encoding: chunked` encodes the body in chunks, ending with a zero-length chunk.

When both appear, the specification says `Transfer-Encoding` takes precedence and the request should be rejected if the combination is ambiguous. Many real systems handle this inconsistently.

```mermaid
flowchart TD
  A["Request with both length headers"] --> B["Front end uses Content-Length"]
  B --> C["Back end uses Transfer-Encoding"]
  C --> D["Boundary disagreement"]
  D --> E["Smuggled prefix read as next request"]
```

The diagram shows the desynchronisation. The attacker controls bytes that fall into the gap between the two interpretations.

## 3. Technical internals: the main variants

### Content-Length plus Transfer-Encoding

The front end reads one length, the back end reads the other. This is the basic CL.TE or TE.CL pattern. The names describe which header the front end uses and which the back end uses.

### Duplicate Content-Length headers

Two `Content-Length` values may be interpreted differently. Some servers take the first, others the last, and proxies may reject duplicates.

### Transfer-Encoding variations

- `Transfer-Encoding: chunked` with unusual spacing or casing.
- `Transfer-Encoding: identity`, which some servers ignore.
- Duplicate `Transfer-Encoding` headers.
- Chunk extensions and non-standard whitespace.

### HTTP/2 and HTTP/1.1 conversion

A proxy may receive HTTP/2 and forward HTTP/1.1. Because HTTP/2 does not use `Content-Length` in the same way, conversion can create ambiguous headers. Downgrade behaviour is a growing source of smuggling findings.

### Hop-by-hop headers

Headers such as `Connection` and `Upgrade` affect how proxies forward requests. Misconfigured forwarding of hop-by-hop headers can enable attacks.

> [!warning]+ Authorized testing only
>
>Request smuggling tests must be run only against a lab environment you own, such as a local proxy and application in Docker. Sending crafted requests to a real site is unauthorized and illegal.

## 4. Root cause and affected components

The root cause is distributed parsing without a single authoritative interpretation. Each component makes a reasonable decision, but the decisions differ.

Affected components:

- Reverse proxies and load balancers.
- Content delivery networks.
- Web application firewalls.
- Application servers and language frameworks.
- HTTP/2 to HTTP/1.1 translation layers.
- Caches that key responses on partial request data.

## 5. Prerequisites and impact

The attacker needs to send raw HTTP bytes to the front end with control over headers. A high-level library may not allow the needed values, so lab testing uses `curl` with custom headers or a raw socket.

Impact includes bypassing front-end security rules, accessing protected paths, poisoning caches, and capturing other users' requests or responses. In some setups it leads to account takeover when a victim's session data appears in a smuggled response.

## 6. Request and response flow

An illustrative ambiguous request shape, shown as text rather than a working exploit:

```http
POST / HTTP/1.1
Host: 127.0.0.1
Content-Length: 6
Transfer-Encoding: chunked

0

X
```

The exact bytes and outcome depend on the components. This is illustrative, not a payload for a real system. The teaching point is that one component sees a six-byte body while another sees a terminated chunked body.

The corrected behaviour is to reject any request with conflicting length headers before it reaches the application.

## 7. Detection

Detection in a lab:

1. Build a local chain with a proxy and an application server you control.
2. Send requests with conflicting length headers and compare what each component logs.
3. Confirm the proxy rejects ambiguity rather than forwarding it.
4. Test duplicate `Content-Length` headers.
5. Test unusual `Transfer-Encoding` spellings.
6. If HTTP/2 is used, test the conversion path from HTTP/2 to HTTP/1.1.
7. Review cache behaviour for responses served to the wrong request.

Illustrative local header test:

```bash
curl -s -i -X POST http://127.0.0.1:8080/ \
  -H "Content-Length: 6" \
  -H "Transfer-Encoding: chunked" \
  --data-binary "labdata" | head -n 12
```

A hardened front end returns a `400` error. This targets only the local lab.

## 8. Prevention and mitigation

### Prevention

- Reject requests that contain both `Content-Length` and `Transfer-Encoding`.
- Reject duplicate or malformed `Content-Length` headers.
- Normalise headers at one trusted component and strip ambiguous values before forwarding.
- Prefer HTTP/2 end to end where possible, avoiding downgrade conversion.
- Configure proxies and back ends to use the same parser and version.
- Disable unnecessary request rewriting and hop-by-hop header forwarding.
- Keep proxy and server software patched; many smuggling bugs are fixed in updates.
- Use a web application firewall as a secondary layer, not the primary control.
- Include smuggling tests in the lab test suite.

### Mitigation

If smuggling is found, patch or configure the front end to reject ambiguity, purge caches that may hold poisoned responses, review logs for unusual request shapes, and force re-login for affected users if session data may have leaked.

## 9. Practical implementation

### Vulnerable proxy configuration outline

```nginx
# VULNERABLE - lab demonstration only.
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Transfer-Encoding $http_transfer_encoding;
}
```

This forwards a client-controlled `Transfer-Encoding` header to the back end, allowing the two components to disagree.

### Corrected proxy configuration

```nginx
# CORRECTED - strip ambiguous headers before forwarding.
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Connection "";
    proxy_set_header Transfer-Encoding "";
    proxy_set_header Content-Length $content_length;
}
```

The front end clears the hop-by-hop and transfer headers so the back end sees one clear length. A stricter setup rejects the request entirely at the edge. Test this configuration carefully because incorrect `Content-Length` handling can break legitimate uploads.

### Express.js guard middleware

```javascript
// CORRECTED - reject ambiguous requests at the application.
function rejectAmbiguousLength(req, res, next) {
  const hasCL = req.headers["content-length"] !== undefined;
  const hasTE = req.headers["transfer-encoding"] !== undefined;
  if (hasCL && hasTE) {
    return res.status(400).send("Ambiguous request");
  }
  next();
}
app.use(rejectAmbiguousLength);
```

This is a defence in depth measure. The primary fix belongs at the proxy. Express and Node.js already reject many malformed combinations, but explicit checks document intent.

### Python raw server note

```python
# CORRECTED - prefer a mature server, do not hand-roll HTTP parsing.
# Run a lab application with a maintained ASGI or WSGI server such as
# uvicorn or gunicorn, and terminate ambiguous requests at a proxy.
```

Never implement an HTTP parser from scratch for production. Parsing differences are the source of this vulnerability class.

## 10. Testing method

1. Start the local lab chain with a proxy and application in Docker.
2. Send the ambiguous header combinations above.
3. Confirm the proxy returns `400` and the application logs no malformed request.
4. Repeat with duplicate headers and unusual casing.
5. Test the HTTP/2 conversion path if the lab includes one.
6. Confirm legitimate chunked uploads still work.
7. Review cache configuration for host and method keys.

Illustrative raw check:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:8080/ \
  -H "Content-Length: 6" -H "Transfer-Encoding: chunked" \
  --data-binary "labdata"
```

Expected result from a hardened front end is `400`. All values are illustrative lab data.

## 11. Advanced considerations

HTTP/2 introduces different framing. Smuggling can arise when a proxy collapses HTTP/2 headers into HTTP/1.1 and reintroduces ambiguity. Keep the whole chain on the same protocol when possible. If conversion is unavoidable, test it explicitly with a local tool.

Caches amplify smuggling. A poisoned cache entry can be served to many users. Cache keys should include the method, host, and full path, and cache rules should avoid caching responses to unusual requests. See [[Cache-Poisoning-and-Deception]].

Defence in depth matters because parser behaviour changes between versions. Pin proxy and server versions, apply security updates promptly, and rerun smuggling tests after upgrades.

> [!important]+ Key takeaway
>
>Smuggling is a disagreement about request boundaries. Make one component authoritative, reject conflicting length headers, normalise before forwarding, and keep the protocol consistent end to end. Test only in a local lab with a proxy you control.

## 12. Summary

HTTP request smuggling exploits inconsistent parsing between front-end and back-end components, usually through conflicting length headers. It can bypass controls, poison caches, and leak other users' requests. Detect with crafted headers in a local lab. Prevent with strict rejection of ambiguity, header normalisation, consistent protocols, and patching. Purge caches and review logs during mitigation.

## Background and protocol history

HTTP request smuggling was described in early proxy research and became a practical attack class in the 2000s. The root cause is that a chain of components may disagree about request boundaries. The most common disagreement involves two ways of describing body length: Content-Length and Transfer-Encoding.

Over time, variants were discovered. Duplicate Content-Length headers, unusual Transfer-Encoding spellings, and hop-by-hop header handling all produced parser differences. Each new proxy or server implementation created fresh combinations to test.

HTTP/2 introduced a new dimension. A proxy may receive HTTP/2 from a client and forward HTTP/1.1 to the back end. The conversion can reintroduce ambiguity because HTTP/2 does not use chunked encoding in the same way. Downgrade paths are now a major focus of smuggling research.

## Worked example in a local lab

A lab chain consists of a local reverse proxy and an application server in containers. A student sends requests with conflicting length headers and compares what each component logs. The front end parses one length, the back end parses another, and the application sees a shifted boundary.

After hardening, the proxy rejects any request with both length headers and strips hop-by-hop headers before forwarding. The student repeats the test and the application sees no malformed request. Legitimate chunked uploads still work.

Illustrative hardened proxy rule:

```nginx
# CORRECTED - strip transfer headers before forwarding.
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Connection "";
    proxy_set_header Transfer-Encoding "";
}
```

This is illustrative configuration for a lab. Test carefully because incorrect length handling can break uploads.

## Parser consistency

The strongest defence is one authoritative parser. Keep the whole chain on the same protocol where possible, and prefer HTTP/2 end to end. If conversion is unavoidable, test it explicitly with a local proxy that mirrors the production setup.

Reject ambiguity at the earliest trusted component. A request with both Content-Length and Transfer-Encoding should never reach the application. Duplicate or malformed length headers should also be rejected. Normalise headers before forwarding.

Patch management matters. Many smuggling bugs have been fixed in specific versions of proxies and servers. Pin versions, apply updates, and rerun smuggling tests after upgrades.

## Caches and impact amplification

A smuggled prefix can poison a cache if the extra bytes cause a response to be stored under a victim's key. Purge caches during mitigation. Cache keys should include method, host, and full path, and unusual requests should not be cached.

Smuggling can also expose another user's request. If the back end prepends part of a victim request to an attacker-controlled request, the response may include session data. Treat any confirmed smuggle as a potential data breach.

## Comparison with response splitting

| Property | Request smuggling | Response splitting |
|---|---|---|
| Target | Request boundary | Response headers |
| Cause | Conflicting length parsing | CRLF in header value |
| Main fix | Consistent parsing | Reject control characters |
| Amplifier | Cache | Cache |

Both come from mishandling structured HTTP data. Reference [[HTTP-Response-Splitting]] for the response side.

## Common mistakes and misconceptions

- Testing only the application and not the proxy chain.
- Assuming one length header is always safe; duplicates can still differ.
- Forgetting the HTTP/2 to HTTP/1.1 conversion path.
- Relying on a web application firewall alone.
- Leaving caches unvalidated after a fix.
- Using a high-level library that cannot send raw header combinations for testing.

## Defence in depth checklist

1. Reject conflicting length headers at the edge.
2. Strip or normalise hop-by-hop headers before forwarding.
3. Keep protocol consistent end to end.
4. Test the deployed chain, not just the application.
5. Patch proxies and servers promptly.
6. Purge caches after a fix.
7. Add smuggling cases to the lab test suite.
8. Only test on systems you own.

## Deployment and operational notes

Test the deployed chain. A local application behind one proxy behaves differently from an application behind a content delivery network, a load balancer, and a reverse proxy. Reproduce the chain in a lab where possible.

Pin component versions and apply updates. Many smuggling bugs have been fixed in specific releases. After an upgrade, rerun the smuggling tests because parser behaviour may have changed.

Purge caches after a fix. A poisoned response stored under a common key can remain after the parser is corrected.

## Trade-offs and residual risk

Strip ambiguous headers at the earliest trusted component. This may break unusual but legitimate clients that rely on both length headers. Such clients are non-standard; rejecting them is acceptable.

HTTP/2 end to end avoids downgrade conversion issues but is not always possible. Where conversion is unavoidable, test it explicitly.

## Worked observation

Send requests with both length headers through the lab chain and compare what the proxy and application log. A boundary mismatch confirms the flaw. After hardening, the proxy should reject the request before the application sees it.

## Review checklist

1. Reject conflicting length headers at the edge.
2. Normalise hop-by-hop headers before forwarding.
3. Keep protocol consistent end to end.
4. Test the deployed chain.
5. Patch proxies and servers promptly.
6. Purge caches after a fix.
7. Add smuggling cases to the lab suite.
8. Never test systems you do not own.

## Detailed review notes

Request smuggling is a disagreement between components about where one HTTP request ends and the next begins. The disagreement usually involves two ways of describing the length of a body. If a front-end proxy uses one and a back-end server uses the other, the bytes that one component considers part of the first request can be read by the other as the start of the next request.

The classic form uses Content-Length and Transfer-Encoding together. The specification says how such a request should be handled, but implementations differ. Variants include duplicate length headers, unusual spellings of transfer encoding, and differences in how hop-by-hop headers are forwarded. Each new combination of proxy and server creates another set of behaviours to test.

HTTP/2 adds a modern dimension. A proxy may accept HTTP/2 from a client and forward HTTP/1.1 to the application. Because HTTP/2 does not use chunked transfer encoding in the same way, the conversion can reintroduce ambiguity. Downgrade paths are now a major part of smuggling research and should be included in lab tests.

The strongest defence is one authoritative parser. Keep the whole chain on the same protocol where possible. Where conversion is unavoidable, test it explicitly with a lab setup that mirrors production. Reject any request with conflicting length headers at the earliest trusted component. Normalise or strip hop-by-hop headers before forwarding.

Component versions matter. Many smuggling issues have been fixed in specific releases of proxies and servers. Pin versions, apply updates promptly, and rerun the smuggling tests after an upgrade because parser behaviour can change. A web application firewall may catch some patterns, but it should not be the primary control.

Impact extends beyond a single request. A smuggled prefix can poison a cache if the extra bytes cause a response to be stored under a victim's key. It can also expose another user's request when the back end prepends their data to an attacker-controlled request. Treat any confirmed smuggle as a potential data breach and purge caches after the fix.

Testing must happen in a lab you own. Build a chain with a proxy and an application server in containers. Send crafted header combinations and compare what each component logs. A boundary mismatch confirms the flaw. Legitimate chunked uploads should still work after hardening.

## Final note

Rerun the lab chain tests after any proxy upgrade. Parser behaviour changes between versions, and a fix that held for one version may not hold for the next. Keep the header combinations in a repeatable script.

## Final verification note

Record the exact proxy and server versions in the lab notes. Smuggling behaviour depends on parser implementations, and a future reader needs to know which combination was tested. Rerun the cases whenever either component changes.

## References

- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: HTTP request smuggling](https://portswigger.net/web-security/request-smuggling) — PortSwigger. Accessed 2026-11-26.
- [OWASP HTTP Request Smuggling attack description](https://owasp.org/www-community/attacks/HTTP_Request_Smuggling) — OWASP. Accessed 2026-11-26.
- [Nginx proxy_set_header documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header) — Nginx. Accessed 2026-11-26.
- [Node.js HTTP module documentation](https://nodejs.org/api/http.html) — Node.js project. Accessed 2026-11-26.
- [MDN Web Docs: Transfer-Encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Transfer-Encoding) — Mozilla. Accessed 2026-11-26.
- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP. 2025. Accessed 2026-11-26.
