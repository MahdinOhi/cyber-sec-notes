---
title: Host Header Injection
aliases:
  - Host Header Attack
  - HTTP Host Header Poisoning
tags:
  - web-security
  - http
  - server-side
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Host Header Injection

> [!info]+ Key idea
>
> The HTTP Host header tells a server which site a request is for. If an application trusts that header to build links, reset passwords, or choose a destination, an attacker can poison the generated output. The fix is to validate the host against a fixed allowlist and use configured values, not request input.

## 1. Definition and purpose

Every HTTP/1.1 request includes a Host header. It lets one server host many websites, a technique called virtual hosting. The server uses the header to pick the right site.

Host header injection, sometimes called host poisoning, happens when the application uses the header value in a security-sensitive way without validating it. The attacker sends a request with a different host and the application generates a link, a redirect, or a cache key based on the attacker's value.

> [!note+] Related issues
>
>Open redirects are covered in [[Open-Redirects]]. Web cache poisoning is covered in [[Cache-Poisoning-and-Deception]]. Host header injection often enables both.

### Why it matters

A password reset email that contains a link built from the Host header can be poisoned. The victim receives a link pointing to the attacker's domain. If the token is in the link, the attacker may capture it when the victim clicks. This turns a reset feature into account takeover.

## 2. Fundamentals: how the header is used

A typical request:

```http
GET /reset HTTP/1.1
Host: app.example.test
```

The application might build a reset link as `https://` + Host + `/reset?token=...`. If the attacker sends `Host: evil.example`, the generated link points to the attacker. The application may also use the header for redirects, canonical links, and cache keys.

```mermaid
flowchart TD
  A["Attacker sends request with chosen Host"] --> B["Server uses Host in generated link"]
  B --> C["Email or response contains attacker host"]
  C --> D["Victim follows poisoned link"]
  D --> E["Token or session captured"]
```

The diagram shows the chain. The root problem is trusting a client-supplied value for a trusted URL.

## 3. Technical internals: attack variants

### Simple replacement

The attacker sets `Host: evil.example`. If the server echoes it, links are poisoned.

### Duplicate headers

The attacker sends two Host headers. Different components may choose different values. A proxy may use the first, while the application uses the second. This is a parser differential, covered in [[HTTP-Request-Smuggling]] and in the deserialization note on parser differences.

### Absolute form

A request target may be an absolute URL, and the Host header may differ. Inconsistency between the two can be exploited.

### Port and scheme confusion

The application may assume HTTPS while the header contains an internal host and port. The generated link leaks internal structure or points to the wrong service.

### Cache key pollution

If a cache key includes the Host header without validation, an attacker can store a response under a host they control or cause a victim to receive poisoned content. See [[Cache-Poisoning-and-Deception]].

### Internal host exposure

Echoing the host in error pages reveals internal names and addresses. See [[Information-Disclosure]].

## 4. Root cause and affected components

The root cause is using a request-controlled header as a trusted base for URLs and decisions. The Host header is controlled by the client and should be treated as untrusted input.

Affected components:

- Link and URL generation helpers.
- Password reset and email verification flows.
- Redirect logic after login or form submission.
- Reverse proxy and load balancer routing configuration.
- Cache key construction.
- Virtual host selection on the web server.

## 5. Prerequisites and impact

The attacker needs to send requests with a modified Host header. This is easy with command-line tools or an intercepting proxy. They may need the application to echo the value into an email or a response.

Impact includes credential theft through poisoned reset links, cache poisoning, open redirects, and exposure of internal infrastructure. When combined with a reset flow, the result can be full account takeover.

## 6. Request and response flow

Illustrative poisoned request:

```http
POST /reset HTTP/1.1
Host: evil.example
Content-Type: application/x-www-form-urlencoded

email=victim%40example.test
```

Illustrative generated link in the email:

```text
https://evil.example/reset-confirm?token=random-secret
```

Illustrative corrected behaviour uses a configured base uniform resource locator (URL):

```text
https://app.example.test/reset-confirm?token=random-secret
```

These values are illustrative lab data.

## 7. Detection

Testing in an authorized lab:

1. Send a request with an external Host value and inspect generated links in the response.
2. If the application sends email, use a local mail capture tool and inspect the link.
3. Send duplicate Host headers and observe which value is used.
4. Try a Host with an unusual port and see whether it is echoed.
5. Confirm a fixed allowlist rejects unknown hosts.
6. Check whether cache keys include the raw Host header.
7. Confirm error pages do not echo the host.

Illustrative probe:

```bash
curl -s -i -H "Host: evil.example" http://127.0.0.1:3000/reset \
  -d "email=lab@example.test" | head -n 15
```

Inspect any generated link for the attacker host. This targets only the local lab.

## 8. Prevention and mitigation

### Prevention

- Configure a canonical base URL and use it for all generated links.
- Validate the Host header against a strict allowlist of expected hostnames.
- Reject requests with duplicate or malformed Host headers at the proxy.
- Configure the web server with a default virtual host that rejects unknown hosts.
- Never build password reset or verification links from request input.
- Use `X-Forwarded-Host` only from trusted proxies, and validate it too.
- Keep cache keys independent of unvalidated header values.
- Add tests that send hostile Host values to every link-generating endpoint.

### Mitigation

If poisoning is found, invalidate all outstanding reset tokens, review email logs for poisoned links, correct the URL builder, and notify affected users.

## 9. Practical implementation

### Vulnerable Express.js reset handler

```javascript
// VULNERABLE - lab demonstration only.
app.post("/reset", async (req, res) => {
  const token = createToken(req.body.email);
  const link = `https://${req.headers.host}/confirm?token=${token}`;
  await sendMail(req.body.email, link);
  res.send("Sent");
});
```

### Corrected Express.js reset handler

```javascript
// CORRECTED - configured base URL and host validation.
const ALLOWED_HOSTS = new Set(["app.example.test", "127.0.0.1:3000"]);
const BASE_URL = process.env.APP_BASE_URL || "http://127.0.0.1:3000";

app.use((req, res, next) => {
  const host = req.headers.host || "";
  if (!ALLOWED_HOSTS.has(host)) {
    return res.status(400).send("Invalid host");
  }
  next();
});

app.post("/reset", async (req, res) => {
  const token = createToken(req.body.email);
  const link = new URL("/confirm", BASE_URL);
  link.searchParams.set("token", token);
  await sendMail(req.body.email, link.toString());
  res.send("Sent");
});
```

The base URL comes from configuration. The host allowlist rejects unknown values. `new URL` builds the link safely, and `searchParams` encodes the token.

### Vulnerable Django link generation

```python
# VULNERABLE - lab demonstration only.
from django.http import HttpResponse

def reset(request):
    host = request.META["HTTP_HOST"]
    link = f"https://{host}/confirm?token={make_token(request.POST['email'])}"
    send_mail(request.POST["email"], link)
    return HttpResponse("Sent")
```

### Corrected Django link generation

```python
# CORRECTED - use the sites framework or configured base URL.
from django.conf import settings
from django.http import HttpResponse
from urllib.parse import urlencode

def reset(request):
    token = make_token(request.POST.get("email", ""))
    path = "/confirm?" + urlencode({"token": token})
    link = settings.APP_BASE_URL.rstrip("/") + path
    send_mail(request.POST.get("email", ""), link)
    return HttpResponse("Sent")
```

`APP_BASE_URL` is set in deployment configuration and never derived from the request. Django also provides `request.build_absolute_uri`, which still depends on the host header, so configure `ALLOWED_HOSTS` and use a fixed base for security-sensitive links.

### Nginx default reject host

```nginx
# CORRECTED - reject unknown hosts at the edge.
server {
    listen 80 default_server;
    return 444;
}
server {
    listen 80;
    server_name app.example.test;
    proxy_pass http://127.0.0.1:3000;
}
```

An unknown host hits the default server and is closed. This is illustrative configuration for a lab, not a production template.

## 10. Testing method

1. Run the local app and a local mail capture tool.
2. Submit a reset request with a normal host and capture the link.
3. Repeat with `Host: evil.example` and confirm the request is rejected.
4. Send duplicate Host headers and confirm rejection.
5. Confirm generated links always use the configured base URL.
6. Confirm cache responses do not vary with an unvalidated host.
7. Add hostile host tests to continuous integration.

Illustrative link check:

```bash
grep -o 'https\?://[^/]*' lab-mail-capture.txt | sort -u
```

This lists the hosts appearing in captured lab links. Only the configured host should appear.

## 11. Advanced considerations

Proxies complicate host validation. A request may arrive with `Host` set to the proxy address and the original host in `X-Forwarded-Host`. Trust forwarded headers only from known proxy addresses, and validate them against the allowlist. Otherwise an attacker can set the header directly.

Internationalised domain names and Unicode hosts introduce parsing differences. Normalise hostnames with a library before comparison. Compare exact strings after normalisation, not substrings.

HTTPS and HSTS interact with host validation. If the application switches schemes based on the header, an attacker may force a downgrade. Keep scheme handling in configuration. See `Web-Fundamentals/HSTS.md`.

> [!important]+ Key takeaway
>
>The Host header is client input. Never use it to build security-sensitive links. Configure one canonical base URL, validate hosts against an allowlist, and reject unknown hosts at the edge. Test reset and redirect flows with hostile host values.

## 12. Summary

Host header injection poisons generated links, redirects, and cache keys by manipulating the Host header. It can enable reset link theft and phishing. Detect by sending hostile and duplicate host values in a lab. Prevent with a configured base URL, strict host allowlists, edge rejection, and safe URL building. Invalidate pending tokens if poisoning was exploited.

## Background and virtual hosting

The Host header was introduced so one server could host many websites. A request arrives with a hostname, and the server selects the right virtual host. The value comes from the client, which means it is untrusted. Many applications forgot this and used the header to build links.

The classic consequence was a poisoned password reset link. An attacker sent a request with a hostile Host value, the application generated a reset URL from it, and the victim received a link to the attacker's domain. The token in the link could then be captured.

Duplicate headers and proxy chains complicate the picture. A proxy may use one Host value while the application reads another. Forwarded headers such as X-Forwarded-Host may be trusted incorrectly. Testing must cover the deployed path, not only the application in isolation.

## Worked example in a local lab

A lab reset handler builds a link from `req.headers.host`. A student sends a request with a hostile Host value and inspects the captured email in a local mail tool. The link points to the hostile host. After the fix, the link is built from a configured base URL and unknown hosts are rejected.

The student then sends duplicate Host headers and confirms rejection. A final check verifies that cache entries are not keyed on the raw unvalidated header.

Illustrative safe link construction:

```javascript
// CORRECTED - configured base URL.
const base = process.env.APP_BASE_URL;
const link = new URL("/confirm", base);
link.searchParams.set("token", token);
```

The host is never taken from the request. The URL parser encodes the token.

## Proxy and forwarded header handling

A reverse proxy often sets X-Forwarded-Host to the original host. Trust this header only when the request came from a known proxy address. Otherwise an attacker can set it directly. Validate the forwarded value against the same allowlist.

Configure the web server with a default virtual host that rejects unknown names. This stops many attacks before they reach the application. Nginx can return a special status for the default server; the exact configuration depends on the environment.

HTTPS and HSTS interact with host decisions. Keep scheme handling in configuration rather than deriving it from a header. Reference `Web-Fundamentals/HSTS.md` in this vault.

## Cache interaction

If a cache includes the raw Host in its key without validation, an attacker can control stored entries. If it omits the host entirely, a response generated for one host may be served to another. Both are unsafe. Validate the host first, then use the validated value consistently in keys. See [[Cache-Poisoning-and-Deception]].

## Comparison with related issues

| Issue | Attacker controls | Result |
|---|---|---|
| Host injection | Host header | Poisoned generated links |
| Open redirect | Destination parameter | Victim sent elsewhere |
| Cache poisoning | Unkeyed input | Shared harmful response |
| Response splitting | CRLF in header | Extra headers injected |

The table shows how a single untrusted value can feed several attack paths.

## Common mistakes and misconceptions

- Using the Host header for password reset links.
- Trusting X-Forwarded-Host from any source.
- Comparing hostnames as substrings.
- Accepting duplicate Host headers.
- Echoing the host in error pages.
- Letting the cache key depend on an unvalidated header.

## Defence in depth checklist

1. Configure a canonical base URL for all generated links.
2. Validate Host against a strict allowlist.
3. Reject duplicate and malformed Host headers at the edge.
4. Trust forwarded headers only from known proxies.
5. Use a default virtual host that rejects unknown names.
6. Keep cache keys independent of unvalidated values.
7. Test hostile host values on reset and redirect flows.
8. Invalidate pending tokens if poisoning is discovered.

## Deployment and operational notes

Configure a canonical base URL for every generated link. This single change removes the most serious consequence of host poisoning. Validate the Host header against an allowlist as a second layer.

Trust forwarded headers only from known proxies. A proxy should overwrite them, not pass client values through. Test the deployed path because header handling varies between components.

Configure a default virtual host that rejects unknown names. This stops many attacks before the application is reached.

## Trade-offs and residual risk

A strict allowlist may break legitimate new domains until it is updated. Keep the list in configuration and review it during deployments. The alternative, accepting any host, is unsafe.

HSTS and scheme decisions should come from configuration, not the request. Deriving them from a header can enable downgrade behaviour.

## Worked observation

Submit a reset request with a hostile Host value and inspect the captured link in a local mail tool. Then send duplicate Host headers. After the fix, the first request should be rejected and the link should use the configured base.

## Review checklist

1. Use a configured base URL.
2. Validate Host against an allowlist.
3. Reject duplicate and malformed headers.
4. Trust forwarded headers only from proxies.
5. Use a default reject virtual host.
6. Keep cache keys independent of raw host values.
7. Test hostile hosts on reset and redirect flows.

## Detailed review notes

The Host header tells a server which website a request is for. It exists so one server can host many sites. Because the value comes from the client, it is untrusted input. Many applications forgot this and used the header to build links, especially in password reset emails. An attacker could send a request with a hostile host and receive a reset link pointing to their own domain.

The most serious consequence is token theft. If a reset token travels in a link, and the link is built from the Host header, the victim receives a message that sends them to the attacker. The attacker can capture the token when the victim clicks. This turns a convenience feature into account takeover. The fix is a configured canonical base URL used for every generated link.

Duplicate headers create a different problem. A proxy may choose the first Host value while the application chooses the second. This parser difference can be exploited to bypass validation. Reject duplicate or malformed Host headers at the edge. Configure a default virtual host that rejects unknown names so requests never reach the application unless the host is expected.

Forwarded headers need careful handling. A proxy may set X-Forwarded-Host to preserve the original host. Trust that header only when the request came from a known proxy. Otherwise a client can set it directly. Validate the forwarded value against the same allowlist used for the Host header.

Caches interact with the header in two ways. If the cache includes the raw host in its key without validation, an attacker can influence stored entries. If it omits the host entirely, a response generated for one host may be served to another. Validate first, then use the validated value consistently in keys.

Error pages should not echo the host. An echoed value confirms that the application processed the request and reveals internal names in some deployments. Return a uniform error and keep details in private logs.

Testing covers the deployed path. Send a reset request with a hostile host and inspect the captured link in a local mail tool. Send duplicate headers and confirm rejection. Verify that generated links always use the configured base, regardless of what the request contains.

## Final note

Confirm that a deployment change has not introduced a new trusted header. Proxy configuration often adds forwarded headers, and each one must be validated and included in cache keys if it affects output.

## Final verification note

Verify the generated reset link one last time through the deployed path. Inspect the actual email, not just the application code. A proxy can rewrite headers in ways that a local test does not show.

Include the canonical base URL in the deployment configuration review. If it changes, regenerate and verify a test reset link in the lab.

Confirm the default reject host still responds to unknown names.

## References

- [OWASP Host Header Injection attack description](https://owasp.org/www-community/vulnerabilities/Host_Header_Injection) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Host header attacks](https://portswigger.net/web-security/host-header) — PortSwigger. Accessed 2026-11-26.
- [RFC 9112: HTTP/1.1, Host header](https://www.rfc-editor.org/rfc/rfc9112) — IETF. Accessed 2026-11-26.
- [Django ALLOWED_HOSTS setting](https://docs.djangoproject.com/en/5.2/ref/settings/#allowed-hosts) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Nginx server_name documentation](https://nginx.org/en/docs/http/server_names.html) — Nginx. Accessed 2026-11-26.
- [MDN Web Docs: Host header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Host) — Mozilla. Accessed 2026-11-26.
- [Express.js request headers documentation](https://expressjs.com/en/api.html#req.headers) — Express.js project. Accessed 2026-11-26.
