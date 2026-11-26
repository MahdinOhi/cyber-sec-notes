---
title: Content Delivery Networks
aliases:
  - CDN
  - Content Distribution Network
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Delivery Networks

> [!info]+ Key idea
>
> A content delivery network is a distributed set of servers that caches content near users. It reduces latency and absorbs traffic spikes. Security comes from hiding the origin, filtering attacks at the edge, and caching rules, but stale or poisoned caches and misconfigured caching of private data create real risks.

## What a Content Delivery Network Is

A content delivery network, abbreviated CDN, is a network of servers placed in many locations. It stores copies of web content and serves those copies to users from a nearby location. The original server, called the origin, holds the authoritative content. The CDN fetches content from the origin and caches it for later requests.

The main goals are speed and availability. A user in one country receives content from a server nearby instead of from an origin on another continent. This reduces latency, which is the time delay before data starts arriving. A CDN also spreads traffic across many machines, so a traffic spike is less likely to overwhelm the origin.

CDNs commonly serve static assets such as images, stylesheets, scripts, and video files. Some also serve dynamic content through edge computing, where code runs at the CDN node. Examples include Cloudflare, Akamai, Amazon CloudFront, Fastly, and Cloudinary for media.

> [!note]+ Edge and origin
>
> The edge is the CDN server closest to the user. The origin is the server that holds the original content. The path between them is the origin fetch. Anything cached at the edge may be served without contacting the origin.

## History and Evolution

CDNs began in the late 1990s as a response to slow networks and popular media sites. The idea was to place content closer to users. Early CDNs focused on static files and streaming video. As the Web grew, CDNs added TLS termination, compression, and basic security features.

The next stage added programmability. Providers let customers write rules at the edge to rewrite headers, control caching, and run small programs. This is called edge computing. It lets developers handle tasks such as authentication checks or image resizing near the user.

Modern CDNs include web application firewall (WAF) features and denial-of-service protection. They can absorb large floods because they have many servers and large network capacity. This makes them a common first layer of defense. However, a CDN is not a replacement for application security. See [[Load-Balancers]] and [[Reverse-Proxies]] for related edge functions.

## Architecture and Request Flow

The diagram shows how a request reaches the edge and, if needed, the origin.

```mermaid
flowchart TD
    U["User browser"] --> D["DNS resolves to nearby edge"]
    D --> E["Edge node"]
    E --> T{"Cached copy available and fresh?"}
    T -->|Yes| S["Serve cached response"]
    T -->|No| F["Fetch from origin server"]
    F --> C["Apply cache rules and store copy"]
    C --> S
    S --> U
    E --> W["Security checks and rate limits"]
    W --> T
```

DNS resolution uses the user's location to return an address for a nearby edge. The edge performs security checks, then looks for a fresh cached copy. If none exists, it fetches from the origin and stores a copy according to cache rules. The response goes back to the user.

### How Content Is Cached

A cache stores responses so later requests can be answered faster. A cache hit means the response was found in the cache. A cache miss means the CDN had to contact the origin.

Cache rules are usually based on response headers. The `Cache-Control` header from the origin tells the CDN how long a response may be stored. For example, `Cache-Control: public, max-age=3600` allows caching for one hour. The `Vary` header tells the cache which request headers affect the response. For example, `Vary: Accept-Encoding` means compressed and uncompressed versions must be stored separately. See [[HTTP-Caching-and-Conditional-Requests]] and [[HTTP-Compression]].

> [!important]+ Vary matters for security
>
> If a response differs by `Accept-Language`, `Accept-Encoding`, or a custom header but the origin does not send `Vary`, the CDN may serve the wrong variant to a user. This can leak content or break pages.

### CDN Security Functions

- DDoS mitigation: absorb floods at the edge before they reach the origin.
- Web application firewall: block common attack patterns using rules.
- Origin hiding: the origin address is not exposed to clients.
- TLS termination: the CDN handles certificates and encryption to the user.
- Rate limiting: cap requests per client.
- Bot management: identify automated traffic.
- Access control: require tokens or signed URLs for protected content.

## Security Analysis

A CDN changes the trust model because a third party sits between users and the origin. Several risks follow.

Threats and root causes:

- Cache poisoning. An attacker causes a malicious response to be stored and served to other users. This happens when cache keys ignore attacker-controlled input that changes the response. For example, if a response reflects a query parameter but the cache key ignores it, a crafted value may be cached.
- Private data cached publicly. If `Cache-Control` is absent or wrong, a response containing a user's account data may be stored and served to others. Pages behind a login must send `Cache-Control: private, no-store` or use a cache key that includes identity.
- Origin bypass. If the origin address is discovered, an attacker can contact it directly and skip CDN defenses. Restrict origin traffic to CDN address ranges.
- Host header confusion. A CDN may route by the Host header. If validation is weak, an attacker can reach an unintended origin or application. See the host header notes in the Common Vulnerabilities chapter.
- Stale content. Cached security files, such as a JSON web key set or a policy document, may be outdated after a key rotation. Plan cache invalidation for security-sensitive resources.
- WAF evasion. Attackers craft requests that bypass rules. A WAF is a layer, not a fix.
- TLS misconfiguration at the edge. Weak settings expose all users behind that edge.

Prerequisites for cache poisoning include a cacheable response and a difference between what the cache key includes and what the response depends on. Origin bypass needs a leaked address, which often appears in DNS history, error messages, or email links.

Impact includes disclosure of other users' data, distribution of malicious scripts to many users, and loss of access control.

Detection includes monitoring for unexpected cache hits on sensitive paths, checking `Cache-Control` and `Vary` headers in production responses, and alerting on direct origin traffic.

Prevention and mitigation:

- Set explicit `Cache-Control` on every response. Use `no-store` for authenticated or personal data.
- Define cache keys that include all inputs that change the response.
- Send correct `Vary` headers.
- Restrict the origin to accept traffic only from the CDN.
- Avoid placing sensitive data in URLs that may be logged or cached.
- Invalidate caches after deploying security changes or rotating keys.
- Use signed URLs or tokens for protected content.
- Treat WAF rules as supplemental to secure application code.

> [!warning]+ A cached secret becomes a public secret
>
> Once a private response is cached at a shared edge, any user who requests the same cache key can receive it. Fixing the origin after the fact does not undo the cached copy. Purge it immediately.

Limitations include dynamic content that cannot be cached, encrypted protocols the CDN cannot inspect, and dependence on a third party's availability and configuration.

## Practical Examples

The examples use a local origin and curl. They illustrate header behavior without contacting a public CDN.

### Example 1: Checking cache headers with curl

```bash
curl -I http://127.0.0.1:8000/account
```

Purpose: the `-I` flag sends a HEAD request and prints response headers. This shows whether the origin tells caches to store a private page.

Prerequisites: a local service on port 8000 with an `/account` route.

Expected output is illustrative: `Cache-Control: no-store` is the desired header for an account page. If the header is missing, caches may store the response.

Security implications: a missing `no-store` on a personalized page can lead to data disclosure through a shared cache. Add it at the application or edge.

Verification: run the command on a public static asset and confirm a long `max-age`, then on the account page and confirm `no-store`.

### Example 2: Demonstrating cache keys with Python requests

```python
import requests

base = "http://127.0.0.1:8000/page"
for url in (base + "?lang=en", base + "?lang=fr"):
    r = requests.get(url, timeout=5)
    print(url, "->", r.text.strip(), "Vary:", r.headers.get("Vary", "not set"))
```

Purpose: the script requests two language variants of a page and prints the body and `Vary` header. If the origin varies content by `lang` but does not send `Vary: Accept-Language` or include `lang` in the cache key, a cache may return the wrong language.

Prerequisites: Python 3.11, requests, and a local service that changes output based on the `lang` parameter.

Expected output is illustrative: `?lang=en -> Hello` and `?lang=fr -> Bonjour`, both with `Vary: not set`, which would be unsafe behind a cache.

Security implications: the same mechanism can mix user-specific data, not only language. Include every influential input in the cache key or disable caching for that resource.

Common errors: an empty body means the route is missing. Check the server logs.

Verification: add `Vary` or adjust the cache key and confirm each variant is stored separately.

### Example 3: A safe origin header set

```python
from flask import Flask, Response

app = Flask(__name__)

@app.after_request
def security_headers(response: Response) -> Response:
    response.headers["Cache-Control"] = "no-store"
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["Referrer-Policy"] = "no-referrer"
    return response
```

Purpose: this Flask hook adds headers to every response. `no-store` tells caches not to keep the response. `nosniff` prevents content type guessing. `no-referrer` avoids sending URLs to other sites.

Prerequisites: Flask and a local app.

Expected output is illustrative: every response includes the three headers when checked with `curl -I`.

Security implications: apply `no-store` to authenticated pages. Static assets can use a long `max-age` instead. Mixing these up is a common error.

Verification: fetch a page with requests and print the headers to confirm they are present.

## Advanced Topics

Anycast routing lets many CDN nodes share one IP address. The Internet's routing system sends each user to the nearest node. This improves speed and helps absorb floods. It also means an attacker cannot easily target one node.

Edge computing runs code at the CDN. Functions can authenticate requests, rewrite responses, or generate images. This reduces origin load but moves code into a different trust environment. Secrets placed in edge functions must be protected, and edge code must be reviewed like any other code.

Signed URLs and tokens restrict access to cached content. A signed URL includes a cryptographic signature and an expiry time. The CDN validates it before serving. This is common for private video and download links.

Cache deception is an advanced attack where an attacker tricks a cache into storing a response that includes private data, often by adding a static-looking path suffix. Defenses include strict cache rules, `no-store` on dynamic pages, and careful normalization of paths. See the cache poisoning notes in the Common Vulnerabilities chapter.

Trade-offs include cost, loss of direct control, and dependency on a provider. A CDN improves resilience but adds a party that can see traffic and configuration. Choose providers carefully and review their security posture.

## Common Misconceptions

- Misconception: a CDN makes a site immune to denial of service. Correction: it raises the threshold, but large or clever attacks can still succeed.
- Misconception: HTTPS to the CDN means the origin path is encrypted. Correction: the hop from CDN to origin may be plain HTTP unless configured.
- Misconception: caching is only about speed. Correction: cache rules directly affect confidentiality and integrity.
- Misconception: a WAF at the CDN fixes all input flaws. Correction: it blocks patterns; the application must still validate and encode.

## Worked Scenario: Auditing Cache Rules Before a Release

A team prepares to release a new account page through a CDN. Before deployment, an engineer audits the cache behavior on a staging origin. The first check is the account page itself. A request with `curl -I` should show `Cache-Control: no-store` and `Set-Cookie` attributes with Secure and HttpOnly. If the header is missing, the shared edge may store the response and serve it to other users. The engineer adds the header in a central middleware hook so error pages and redirects receive it too.

The second check is a static asset, such as `app.8f3a2.js`. This file should have a long `max-age` because its name changes when its content changes. The engineer confirms that the HTML references the current hashed name. When a new version is deployed, the HTML changes but the old asset remains cached under its old name, which is safe.

The third check is variation. A localized page returns different text based on `Accept-Language` and different encoding based on `Accept-Encoding`. The engineer sends requests with different values and confirms that `Vary` lists both headers. Without `Vary`, one user could receive another language or an encoding their browser cannot decode.

The fourth check is origin exposure. The engineer asks whether the origin address can be reached directly. If DNS history or an error page reveals it, the team restricts the origin firewall to CDN address ranges. A direct request from a lab machine should then be refused.

The fifth check is invalidation. A JSON key set used to verify tokens is cached with a short lifetime. The engineer documents how to purge it immediately after a key rotation. If the cache is not purged, clients may trust an old key while the application signs with a new one.

The final check is a WAF rule review. The engineer confirms that blocking rules are supplementary and that the application still validates input. After each change, the engineer reruns the same curl and Python checks and stores the output as evidence. This repeatable audit turns caching from a hidden behavior into a controlled part of the release.

## Common Mistakes and How to Avoid Them

- Assuming the origin is hidden. DNS history, certificate transparency records, and error pages often reveal origin addresses. Restrict the origin to accept traffic only from the CDN ranges.

- Missing no-store on personalized pages. A shared edge cache will happily store a response without explicit instructions. Apply no-store in a central hook that covers every route and error path.

- Forgetting Vary. A response that changes with language, encoding, or a custom header must declare it. Missing Vary can serve one user's variant to another.

- Caching security files indefinitely. Key sets and policy documents may be cached longer than intended. Set short lifetimes and document a purge procedure for rotations.

- Trusting WAF rules as a fix. Edge rules block patterns but do not remove the application flaw that made the pattern dangerous. Fix input handling and encoding in the application.

- Letting preview deployments stay public. A preview build may contain test credentials or unreleased content. Restrict access and remove it when work finishes.

- Ignoring TLS to the origin. Traffic from the CDN to the origin can be plaintext unless configured. Use TLS or mutual TLS for that hop.

Verification is simple and repeatable. Inspect headers with curl, request a private page as two lab users, and attempt a direct connection to the origin. Each test has a clear expected result, and deviations should be treated as defects before release.

## Summary

A CDN caches content at edge servers near users, improving speed and availability. It also provides DDoS mitigation, WAF features, origin hiding, and TLS termination. Security risks center on caching the wrong data, poisoning caches, and exposing the origin. Set explicit cache headers, define careful cache keys, restrict origin access, and keep WAF rules as a secondary layer. The next note explains DNS resolution, which is how a hostname becomes the address used to reach these systems.

## References

- [HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — R. Fielding et al., RFC 9111 — RFC Editor. Accessed 2026-11-26.
- [Cloudflare: What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/) — Cloudflare. Accessed 2026-11-26.
- [Fastly: Cache-Control and Vary](https://www.fastly.com/documentation/reference/http/http-headers/cache-control/) — Fastly. Accessed 2026-11-26.
- [Amazon CloudFront developer guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) — Amazon Web Services. Accessed 2026-11-26.
- [Akamai: CDN basics](https://www.akamai.com/glossary/what-is-a-cdn) — Akamai. Accessed 2026-11-26.
- [OWASP Cache Poisoning](https://owasp.org/www-community/attacks/Cache_Poisoning) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) — Mozilla. Accessed 2026-11-26.
