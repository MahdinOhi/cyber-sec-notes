---
title: Secure Web Transport (HTTPS Deployment)
aliases:
  - HTTPS security
  - HSTS
  - Secure headers
tags:
  - network-security
  - web
  - tls
  - http
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Web Transport

> [!info]+ Key idea
>
> Secure web transport means running Hypertext Transfer Protocol (HTTP) inside Transport Layer Security (TLS) as HTTPS, then protecting that channel with deployment controls such as HTTP Strict Transport Security (HSTS) and security headers. The TLS protocol itself is covered in [[TLS]]; this note covers the web-specific deployment layer.

> [!important]+ Scope
>
> [[Network-TLS-Deployment]] covers server TLS configuration, certificates, and verification. This note builds on it with HTTPS-specific behaviour: redirecting plain HTTP, HSTS, secure cookies, and headers that reduce web attacks. It stays at the network/transport boundary; deep application security belongs to the Web Security domain. The base HTTPS protocol is described in `01-Networking-Fundamentals/Protocols/HTTPS.md` and linked here as [[HTTPS]].

---

## 1. What HTTPS Adds and What It Does Not

HTTPS is HTTP carried over TLS. Without TLS, HTTP sends requests and responses in plaintext: an observer on the network can read the URLs, headers, cookies, and body, and can modify them. TLS gives the connection confidentiality, integrity, and server authentication ([[Network-Encryption]]).

HTTPS does not fix application vulnerabilities. A SQL injection or a broken access-control flaw works exactly the same over HTTPS; the attack is simply encrypted in transit. HTTPS also does not hide the destination IP address, and unless other measures are used it may reveal the hostname through DNS and Server Name Indication.

> [!note]+ The padlock is a transport signal
>
> A browser padlock means the connection to that host is encrypted and the certificate validated. It says nothing about whether the site is trustworthy or well-built. Phishing sites commonly use valid certificates, so the padlock can be misleading.

---

## 2. Redirecting HTTP to HTTPS

The first deployment step is to ensure users reach the encrypted site. A server typically listens on port 80 (HTTP) and redirects everything to port 443 (HTTPS).

nginx example:

```nginx
server {
    listen 80;
    server_name lab.example.test;
    return 301 https://$host$request_uri;
}
```

Explanation: `listen 80;` handles plaintext HTTP. `return 301` issues a permanent redirect, and `https://$host$request_uri` builds the HTTPS address preserving the original host and path. A 301 (permanent) redirect is cached by browsers; 302 (temporary) is not, so 301 is normally preferred for a lasting migration.

> [!warning]+ The first request is still plaintext
>
> A redirect protects subsequent requests, but the initial HTTP request can be intercepted before the redirect arrives. An attacker on the same network could answer it with a fake page. HSTS, described next, closes this gap for returning visitors.

---

## 3. HTTP Strict Transport Security

HTTP Strict Transport Security (HSTS, defined in RFC 6797) is a response header that tells a browser to use only HTTPS for a host for a specified period. Once a browser has seen the header, it upgrades any future HTTP attempt to that host internally, before sending a request, eliminating the vulnerable redirect step.

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

Parameter by parameter:

- `max-age=31536000` tells the browser to remember the rule for one year (31,536,000 seconds).
- `includeSubDomains` applies the rule to all subdomains, which is powerful and therefore risky: a single subdomain that cannot support HTTPS breaks for the whole duration.
- `preload` signals that the site owner intends to submit the domain to a browser preload list, a built-in list of HTTPS-only sites. Preloading is effectively irreversible on practical timescales, so it should only be used after careful verification.

Deployment best practice is to start with a short `max-age` (for example 300 seconds) without `includeSubDomains`, verify that everything works, then increase the duration and add subdomains. Rolling out HSTS too aggressively can lock users out of parts of a site that still rely on HTTP.

> [!warning]+ HSTS is sticky
>
> Once a browser stores an HSTS policy, it will refuse to use HTTP until `max-age` expires. If HTTPS is later misconfigured or the certificate expires, users cannot bypass the warning easily. Roll out gradually and monitor certificate expiry closely.

---

## 4. Security Headers at the Transport Boundary

Several response headers reduce common web attacks. Although they are application-level in nature, they are usually deployed at the web server or reverse proxy, which is the network administrator's boundary.

| Header | Purpose | Example |
|---|---|---|
| Strict-Transport-Security | Force HTTPS | `max-age=31536000` |
| Content-Security-Policy | Restrict which resources a page may load | `default-src 'self'` |
| X-Content-Type-Options | Stop MIME sniffing | `nosniff` |
| X-Frame-Options | Prevent clickjacking in frames | `DENY` |
| Referrer-Policy | Limit referrer information leaked in URLs | `strict-origin-when-cross-origin` |
| Permissions-Policy | Restrict powerful browser features | `geolocation=()` |

nginx example combining several:

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'; object-src 'none'" always;
```

Explanation:

- `add_header` sets a response header. The `always` keyword ensures the header is sent even on error responses, which is important because error pages can otherwise be an injection point.
- `X-Content-Type-Options: nosniff` stops the browser from guessing a content type that differs from the declared one, closing a class of attacks where uploaded files are interpreted as scripts.
- `X-Frame-Options: DENY` stops the page being placed in an iframe, preventing clickjacking (tricking a user into clicking a hidden frame).
- `Referrer-Policy` controls how much of the URL is sent as a referrer when following links, reducing information leakage.
- `Content-Security-Policy` (CSP) is the most powerful and the most delicate: it declares allowed sources for scripts, styles, images, and other resources. A restrictive CSP like `default-src 'self'` blocks resources from other origins and significantly reduces cross-site scripting impact, but can break pages that rely on third-party services. Deploy CSP in report-only mode first.

> [!note]+ CSP report-only
>
> `Content-Security-Policy-Report-Only` sends policy violations to a reporting endpoint without blocking anything. Use it to discover what a page actually loads before enforcing a policy. This avoids breaking legitimate functionality.

---

## 5. Secure Cookies and Session Handling

Cookies often carry session identifiers, which are effectively temporary credentials. HTTPS deployments should mark them so they cannot leak over plaintext or be read by scripts.

```text
Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Lax
```

- `Secure` tells the browser to send the cookie only over HTTPS.
- `HttpOnly` prevents JavaScript from reading the cookie, limiting the damage from cross-site scripting.
- `SameSite=Lax` (or `Strict`) restricts when the cookie is sent on cross-site requests, reducing cross-site request forgery (CSRF). `Lax` allows top-level navigation; `Strict` is stronger but can affect legitimate cross-site links.

> [!tip+] Cookie prefixes
>
> Prefixes such as `__Secure-` and `__Host-` enforce additional rules in modern browsers, for example requiring the Secure attribute. They are a defence against a server accidentally setting a weaker cookie with the same name.

---

## 6. Verifying a Web Deployment

After configuring HTTPS and headers, verify from a client:

```bash
curl -sSI https://lab.example.test/ | grep -iE "HTTP/|strict-transport|content-security|x-frame|x-content-type"
```

Explanation: `curl -sSI` performs a HEAD request, showing response headers only (`-I`), silently (`-s`), and following nothing extra. `grep` filters for the status line and the security headers. Expected output (illustrative):

```text
HTTP/2 200
strict-transport-security: max-age=31536000
content-security-policy: default-src 'self'; object-src 'none'
x-frame-options: DENY
x-content-type-options: nosniff
```

Also verify the redirect from HTTP:

```bash
curl -sSI http://lab.example.test/ | head -n 5
```

Expected output begins with `HTTP/1.1 301 Moved Permanently` and a `Location: https://...` header. Use a lab host and reserved name; do not probe sites you do not own.

---

## 7. Common Errors

| Error | Consequence | Fix |
|---|---|---|
| No HTTP-to-HTTPS redirect | Users stay on plaintext | Add 301 redirect on port 80 |
| HSTS applied too aggressively | Long-term lockout if HTTPS breaks | Stage with short max-age |
| Missing `always` on headers | Headers absent on error pages | Add `always` to add_header |
| CSP copied without testing | Legitimate resources blocked | Use report-only first |
| Cookies lacking Secure/HttpOnly | Session theft via plaintext or script | Set both attributes |
| Certificate problems | Browsers reject the site | See [[Network-TLS-Deployment]] |

---

## 8. Relationship to Detection

Secure headers and HSTS are visible to network monitoring. Zeek's `http.log` records HTTP responses, and a sensor can flag a site that fails to set HSTS or that still serves sensitive content over plaintext. Conversely, an attacker who strips HTTPS via a downgrade (an SSL-stripping style attack) may remove or alter these headers, so their absence can be a detection signal, described in [[Network-Security-Monitoring]].

> [!warning]+ Authorized use only
>
> Configure and test these settings only on web servers in your own lab, using reserved names such as `lab.example.test` and private addresses such as `192.168.56.0/24`. Keep a rollback configuration before changing headers that can affect page loading.

---

## References

- Hodges, J., Jackson, C. and Barth, A. *RFC 6797: HTTP Strict Transport Security (HSTS)*. IETF, November 2012. https://www.rfc-editor.org/rfc/rfc6797. Accessed 2026-11-23.
- Rescorla, E. *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*. IETF, August 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-23.
- OWASP Foundation. *OWASP Secure Headers Project*. OWASP, current. https://owasp.org/www-project-secure-headers/. Accessed 2026-11-23.
- OWASP Foundation. *OWASP Cheat Sheet Series: HTTP Strict Transport Security*. OWASP, current. https://cheatsheetseries.owasp.org/. Accessed 2026-11-23.
- nginx. *Configuring HTTPS servers and add_header directive*. nginx documentation, current. https://nginx.org/en/docs/http/configuring_https_servers.html. Accessed 2026-11-23.
- Fielding, R. and Reschke, J. *RFC 9110: HTTP Semantics*. IETF, June 2022. https://www.rfc-editor.org/rfc/rfc9110. Accessed 2026-11-23.
