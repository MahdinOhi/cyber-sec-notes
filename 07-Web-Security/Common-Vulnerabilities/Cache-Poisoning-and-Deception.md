---
title: Web Cache Poisoning and Deception
aliases:
  - Cache Poisoning
  - Web Cache Deception
tags:
  - web-security
  - caching
  - http
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Web Cache Poisoning and Deception

> [!info]+ Key idea
>
> Web cache poisoning stores attacker-influenced content under a key that other users will hit. Web cache deception tricks a cache into storing a private response as if it were a public static file. Both turn a cache meant to improve performance into a way to spread attacks or leak data.

## 1. Definition and purpose

A web cache stores responses so that later requests are answered faster. The cache uses a key, often the method, host, and path. Two problems arise.

- Poisoning: an attacker causes a harmful response to be stored under a key that victims later request.
- Deception: an attacker causes a cache to store a victim's private response, then retrieves it.

> [!note+] Two different goals
>
>Poisoning delivers attacker content to many users. Deception steals one victim's content. They use different tricks but share the same root cause: the cache's view of a request differs from the application's view.

### Why caches are dangerous

A cache sits between users and the application. It may ignore some headers, normalise paths, or serve a response to a different host. Any difference between how the cache and the application interpret a request is exploitable. See [[Host-Header-Injection]] and [[HTTP-Request-Smuggling]].

## 2. Fundamentals: cache keys and variability

A key identifies a cached response. A simple key might be:

```text
GET + host + path
```

Headers and query parameters not in the key are called unkeyed inputs. If the application uses an unkeyed input to build the response, an attacker can vary that input to plant a poisoned response under a shared key.

```mermaid
flowchart TD
  A["Attacker sends request with unkeyed input"] --> B["Cache stores response under common key"]
  B --> C["Victim requests same key"]
  C --> D["Cache serves poisoned response"]
  D --> E["Attacker content reaches victim"]
```

The diagram shows why unkeyed inputs matter. The attacker's variation is invisible to the key, so the poisoned response is reused.

## 3. Technical internals: poisoning inputs

### Unkeyed headers

Headers such as `X-Forwarded-Host`, `X-Original-URL`, or `X-Forwarded-Scheme` may influence application output while not appearing in the cache key. An attacker can set them to inject a script or change a link.

### Host header variation

If the cache does not include the host in the key, a response generated for one host can be served to another. See [[Host-Header-Injection]].

### Query parameters

Some caches ignore tracking parameters. If the application reads one of them, it becomes an unkeyed input.

### Method and path normalisation

A cache may treat `/home` and `/home/` as the same key while the application treats them differently. A mismatch can store a response under the wrong path.

### Response headers

A poisoned response may include a harmful `Content-Type`, a redirect to an external site, or a cookie. See [[HTTP-Response-Splitting]].

### Cache deception paths

A common deception trick adds a static-looking suffix such as `/profile.css` or a semicolon path parameter to a private URL. If the cache treats the request as a static file but the application returns the private page, the cache stores private data.

## 4. Root cause and affected components

The root cause is a mismatch between the cache's request model and the application's request model. The cache believes two requests are equivalent; the application does not.

Affected components:

- Content delivery networks and reverse proxy caches.
- Application route handling and path normalisation.
- Headers trusted by the application but ignored by the cache.
- Cookie handling and private response marking.
- Static file rules and cache expiry settings.

## 5. Prerequisites and impact

The attacker needs to send requests that reach the cache and a key that victims also use. They may need to discover which headers are unkeyed by observing cache hits.

Impact includes cross-site scripting delivered from a trusted domain, credential theft through poisoned login pages, disclosure of private data through deception, and denial of service when a poisoned response breaks a page. Because caches serve many users, one poisoned entry can have wide reach.

## 6. Request and response flow

Illustrative poisoning request:

```http
GET /home HTTP/1.1
Host: 127.0.0.1
X-Forwarded-Host: attacker.example
```

If the application renders a link from `X-Forwarded-Host` and the cache does not key on that header, the poisoned page may be served to other users. Illustrative deception request:

```http
GET /account/profile.css HTTP/1.1
Host: 127.0.0.1
Cookie: sid=victim-session
```

If the application returns the profile page while the cache treats `.css` as static, the private page is stored. These are illustrative lab examples.

## 7. Detection

Testing in an authorized lab:

1. Map the cache: send a request twice and look for `Age` or `X-Cache` headers.
2. Identify key components by varying headers and parameters.
3. For each unkeyed input, check whether it changes the response body.
4. Try a harmless marker string in an unkeyed header and confirm it appears in a cached response.
5. For deception, request a private path with a static-looking suffix and check whether a cached copy becomes publicly reachable.
6. Confirm `Cache-Control` and `Vary` headers are correct for private pages.
7. Purge the lab cache after each test.

Illustrative cache check:

```bash
curl -s -i -H "X-Forwarded-Host: lab-marker" http://127.0.0.1:8080/home | \
  grep -i -E 'cache|age|lab-marker'
```

A secure setup either ignores the header or includes it in the key. This targets only the lab cache.

## 8. Prevention and mitigation

### Prevention

- Include every input that affects the response in the cache key, or ignore that input entirely.
- Set `Cache-Control: no-store` on private and personalised responses.
- Set `Vary` correctly for headers that change the response.
- Do not trust forwarded headers unless they come from a known proxy. See [[Host-Header-Injection]].
- Reject requests with conflicting or ambiguous headers at the edge.
- Normalise paths in one place so cache and application agree.
- Avoid caching responses to requests with unusual methods or bodies.
- Keep cache rules simple and documented; complex rules are hard to reason about.
- Add regression tests for cache key behaviour.

### Mitigation

If poisoning is found, purge the affected cache entries, fix the key or input handling, invalidate sessions for affected users, and review logs for crafted requests. If deception occurred, treat the exposed data as a breach.

## 9. Practical implementation

### Vulnerable Flask response without cache control

```python
# VULNERABLE - lab demonstration only.
from flask import Flask, request, render_template_string

app = Flask(__name__)

@app.get("/home")
def home():
    host = request.headers.get("X-Forwarded-Host", "")
    return render_template_string("<a href='https://{{ host }}/next'>Continue</a>",
                                  host=host)
```

If a front-end cache does not include `X-Forwarded-Host` in the key, the attacker's host appears in a shared cached page.

### Corrected Flask response

```python
# CORRECTED - ignore forwarded input and mark private pages.
from flask import Flask, Response

app = Flask(__name__)

@app.get("/home")
def home():
    resp = Response("<a href='/next'>Continue</a>")
    resp.headers["Cache-Control"] = "no-store"
    return resp
```

The application no longer uses the header. `Cache-Control: no-store` prevents caching of a personalised response.

### Vulnerable Express.js static rule

```javascript
// VULNERABLE - lab demonstration only.
app.use(express.static("public"));
app.get("/account/*", requireAuth, showPrivatePage);
// Cache rule treats any path ending in .css as cacheable.
```

### Corrected Express.js handling

```javascript
// CORRECTED - set explicit cache policy for private routes.
app.get("/account/*", requireAuth, (req, res) => {
  res.set("Cache-Control", "private, no-store");
  return showPrivatePage(req, res);
});

app.use("/assets", express.static("public/assets", {
  maxAge: "1h",
  setHeaders: (res) => res.setHeader("Cache-Control", "public, max-age=3600")
}));
```

Private routes are never cached. Static assets are cached under a narrow path with an explicit public policy.

### Cache-control header reference

```http
Cache-Control: no-store
```

This directive tells caches not to store the response at all. Use it for account pages, reset links, and any response containing personal data.

## 10. Testing method

1. Start a local cache such as a proxy with caching enabled in Docker.
2. Confirm cache hits with a harmless request.
3. Vary each candidate header and parameter; look for the marker in a cached body.
4. Confirm private routes return `Cache-Control: no-store`.
5. Try the static-suffix deception path with a dummy session.
6. Check that a second user cannot retrieve the first user's cached page.
7. Purge the cache after the test.

Illustrative cache header check:

```bash
curl -s -I http://127.0.0.1:8080/account/profile | grep -i cache-control
```

Expect `no-store` or `private`. This targets only the lab cache.

## 11. Advanced considerations

Content delivery networks offer configuration options for cache keys, including which query strings and headers to include. Review these settings as security controls, not performance details. A change made to improve hit rate can create a poisoning path.

Single-page applications often fetch data from application programming interfaces (APIs). Those API responses may be cached by a browser or proxy. Apply the same key and privacy rules to them.

Timing attacks against caches are subtle. An attacker can detect a cache hit by comparing response times. This helps them find a poisoned entry without an explicit cache header. Keep timing in mind when evaluating a fix.

> [!important]+ Key takeaway
>
>A cache is a second copy of your application's behaviour. If it interprets a request differently, it can store the wrong response. Key on everything that changes output, mark private responses `no-store`, and ignore untrusted forwarded headers.

## 12. Summary

Cache poisoning stores attacker content under a shared key; cache deception stores a victim's private response as a public file. Both come from mismatches between cache and application request models. Detect by mapping keys and unkeyed inputs in a lab. Prevent with complete cache keys, correct `Cache-Control` and `Vary`, header hygiene, and simple rules. Purge caches during mitigation.

## Background and cache architecture

Web caches were introduced to reduce latency and server load. A cache sits between users and the application and stores responses keyed by some view of the request. Common keys include the method, host, and path. Anything the cache ignores becomes an unkeyed input, and an unkeyed input that changes the response is a potential poison source.

Cache poisoning research gained attention when researchers showed that headers ignored by a cache but used by an application could inject content into shared pages. A poisoned page can deliver a script from a trusted domain. Web cache deception took the opposite approach: trick the cache into treating a private response as a public static file, then fetch it.

RFC 9111 defines modern HTTP caching. Browser and proxy caches follow similar rules but may implement different key policies. A content delivery network often adds its own key configuration. Every layer must be reviewed because a safe setting at one layer does not guarantee safety at another.

## Worked example in a local lab

A lab proxy caches responses keyed on method and path. A student sends a request with a custom header that the application echoes into the page but the cache ignores. The poisoned response is then served to a second client that does not send the header. After the fix, the application ignores the header and sets a restrictive Cache-Control policy.

For deception, the student requests a private page with a static-looking suffix. In the vulnerable setup the cache stores it as a public asset. After correcting the cache rules, private routes return `no-store` and are never cached.

Illustrative cache probe:

```bash
curl -s -i -H "X-Lab-Marker: poison" http://127.0.0.1:8080/home | \
  grep -i -E 'age|x-cache|poison'
```

A secure setup either ignores the marker or includes it in the key. This targets only the lab.

## Headers that matter

`Cache-Control` tells caches whether and how long a response may be stored. Use `no-store` for private, personalised, or error responses. Use `private` when a browser may cache but a shared proxy may not. Use `public` only for genuinely shared content.

`Vary` lists request headers that affect the response. If the application changes output based on `Accept-Language` or `Accept-Encoding`, the cache must vary on those headers. A missing Vary header is a common source of wrong-language or wrong-encoding responses served to users.

Forwarded headers deserve special care. Trust `X-Forwarded-Host` only from known proxies and validate it. See [[Host-Header-Injection]] for the wider discussion.

## Testing methodology

Map the cache first. Send the same request twice and look for an `Age` header or a cache status header. Then vary one header or parameter at a time and see whether the response changes without the key changing. A harmless marker string makes the observation easy.

For deception, request private paths with different suffixes and check whether a second unauthenticated client can retrieve the response. Purge the lab cache between tests so results are not confused by earlier entries.

## Comparison of the two attacks

| Property | Poisoning | Deception |
|---|---|---|
| Goal | Deliver attacker content | Steal victim content |
| Attacker action | Sends crafted request | Lures victim request |
| Cache role | Stores harmful response | Stores private response |
| Main fix | Complete cache key | no-store on private pages |

The table shows why both need testing. A configuration that stops poisoning may still allow deception.

## Common mistakes and misconceptions

- Adding a cache layer without reviewing key configuration.
- Caching personalised pages.
- Ignoring unkeyed headers that change output.
- Using a static suffix rule that matches private paths.
- Forgetting to purge caches after a fix.
- Treating cache configuration as a performance-only concern.

## Defence in depth checklist

1. Include every response-affecting input in the key.
2. Set `no-store` on private and error responses.
3. Set `Vary` correctly.
4. Validate forwarded headers.
5. Restrict static cache rules to a narrow prefix.
6. Purge caches after changes.
7. Test both poisoning and deception in the lab.
8. Monitor for unusual cache hit patterns.

## Deployment and operational notes

Cache configuration belongs in version control. A change made to improve hit rate can create a poisoning path. Review every key change as a security decision, not a performance tweak.

Test the deployed cache, not the application alone. A content delivery network may normalise paths or ignore headers differently from a local proxy. Use a harmless marker to observe what the cache reuses.

Purge after every fix. A corrected key does not remove entries stored under the old key. Verify that a previously poisoned response is no longer served.

## Trade-offs and residual risk

Including more inputs in a key lowers the hit rate. The cost is worth it for personalised data. Where content is genuinely public, keep the key simple and the rules narrow.

Disabling caching on private pages removes a performance benefit. Correctness wins. A private page cached by a shared proxy is a data breach.

## Worked observation

Send a request with a custom header that the application echoes. Repeat without the header from a second client. If the marker appears for the second client, the header is unkeyed and the cache is poisonable. Then repeat after adding the header to the key or ignoring it in the application.

## Review checklist

1. Include response-affecting inputs in the key.
2. Set no-store on private and error responses.
3. Set Vary correctly.
4. Validate forwarded headers.
5. Restrict static cache rules to a narrow prefix.
6. Purge caches after changes.
7. Test both poisoning and deception in the lab.

## Detailed review notes

A cache is a second copy of application behaviour, and it follows its own rules. Any difference between those rules and the application's rules becomes exploitable. The most common difference is the set of inputs that affect the key. An input that changes the response but is not in the key is called unkeyed, and an attacker can use it to store a response under a key that victims will hit.

Review the key configuration as a security control. List the method, host, path, query parameters, and headers that the cache includes. Then list the inputs the application uses when building a response. Compare the two lists. Any input in the second list but not the first is a candidate poison source. This comparison is more useful than running a scanner because it reflects the actual design.

Forwarded headers deserve particular care. Applications often trust X-Forwarded-Host or X-Forwarded-Proto to build links and choose schemes. If the cache ignores those headers, a request with a hostile value can produce a poisoned page that is stored under a common key. Trust forwarded headers only from known proxies, validate their values, and include them in the key when they affect output.

Cache deception works in the opposite direction. The attacker wants a private response stored as if it were public. A common method adds a static-looking suffix to a private path. If the cache treats the suffix as a sign that the content is safe to share while the application returns the private page, the response can be fetched later without credentials. Narrow static cache rules to a dedicated prefix and mark private routes with no-store.

Testing needs a harmless marker. Send a request with a custom header whose value is echoed somewhere in the page, then request the same path without the header from a second client. If the marker appears for the second client, the header is unkeyed. Purge the lab cache between tests so results are not polluted by earlier entries. Repeat with query parameters and path variations.

When a flaw is found, fix both the key and the policy. Adding a missing key input stops the poisoning; setting no-store on private responses limits the damage of any remaining mismatch. Purge cached entries after the change, because a corrected key does not remove data stored under the old key.

Monitor cache behaviour after deployment. A change to a content delivery network configuration can alter the key without any application change. Treat such changes as security-relevant and retest them.

## References

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Web cache poisoning](https://portswigger.net/web-security/web-cache-poisoning) — PortSwigger. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Web cache deception](https://portswigger.net/web-security/web-cache-deception) — PortSwigger. Accessed 2026-11-26.
- [MDN Web Docs: Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Vary header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary) — Mozilla. Accessed 2026-11-26.
- [Flask Response documentation](https://flask.palletsprojects.com/en/stable/api/#flask.Response) — Pallets. Accessed 2026-11-26.
- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP. 2025. Accessed 2026-11-26.
