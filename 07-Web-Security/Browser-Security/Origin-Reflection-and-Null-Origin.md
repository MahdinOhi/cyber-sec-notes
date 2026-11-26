---
title: Origin Reflection and Null Origin
aliases:
  - CORS Origin Reflection
  - Null Origin CORS Risk
tags:
  - web-security
  - browser
  - cors
  - misconfiguration
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Origin Reflection and Null Origin

Two CORS misconfigurations cause frequent data exposure: reflecting any origin into the allow header, and treating the literal `null` origin as trusted. This note explains both patterns, how attackers exploit them, and how to configure a safe policy. Related material is in [[Wildcard-Origin-Risks]] and [[Access-Control-Allow-Origin]].

> [!info]+ Key idea
>
> Reflecting the request origin grants CORS access to every site. Treating `null` as trusted grants access to sandboxed and data documents. Both errors turn a browser read restriction into a data-theft path.

## Fundamentals

### What origin reflection is

Reflection means the server copies the request's `Origin` header into `Access-Control-Allow-Origin` without validation. The browser then sees a matching origin and exposes the response. Any page that can make the request can read the response.

Reflection sometimes appears with a weak check, such as accepting any origin that ends with a trusted domain string. That is still reflection in practice because lookalike domains pass the check.

### What the null origin is

An opaque origin serializes to the string `null`. Documents that commonly produce it include sandboxed iframes without `allow-same-origin`, documents loaded from data URLs, and local files in some browsers. When such a document makes a cross-origin request, the `Origin` header may be `null`. A server that trusts `null` grants those documents read access.

> [!important]+ Verified fact
>
> Opaque origins are defined in the WHATWG HTML Standard and serialize to `null`. They do not identify a specific site. A CORS allowlist must never include `null` as a trusted value. See [[Origin-Definition]].

### Terminology

- Reflection (copying request data into a response header without validation).
- Opaque origin (an origin with no comparable value).
- Suffix check (a weak validation that looks at the end of a host string).
- Lookalike domain (a name that contains a trusted name but is not that host).
- Sandboxed iframe (a frame with restricted capabilities and typically an opaque origin).

## Technical internals

### Reflection attack flow

The diagram below shows how a reflected policy exposes data.

```mermaid
flowchart TD
  A["Attacker page at evil.test"] --> B["Credentialed fetch to target"]
  B --> C["Browser sends Origin evil.test"]
  C --> D["Server reflects evil.test"]
  D --> E["Browser sees matching origin"]
  E --> F["Script reads private response"]
  B --> G["Victim cookies attached"]
  G --> D
```

Read the diagram as a loop. The attacker's origin is echoed back, so the browser believes the server granted permission. Victim cookies are attached because the request targets the victim's site. The result is authenticated data in attacker script.

### Weak suffix validation

A developer may try to limit reflection with a check such as `origin.endswith("example.com")`. This passes for `https://app.example.com` but also for `https://example.com.attacker.test`, which is an entirely different host. Exact comparison against a list of serialized origins is the only safe approach.

### Null origin attack flow

An attacker can create a sandboxed iframe or a data URL document that issues a request with `Origin: null`. If the server reflects or allows null, the browser exposes the response. The attacker then relays the data out through a messaging channel. This works even though the document has no normal origin.

### Preflight and reflection

For non-simple requests, the preflight response is also reflected. The browser then allows custom headers and methods from the attacker page. This expands the attack from reading data to performing privileged operations with the victim's credentials.

### Credentials amplify the impact

Reflection without credentials exposes public responses to more origins. Reflection with `Access-Control-Allow-Credentials: true` exposes authenticated responses. The second case is critical. [[Access-Control-Credentials]] explains the header rule.

## Security analysis

### Threat model

The attacker controls a document that can send cross-origin requests. The victim is authenticated to the target. The attacker needs the server to reflect the origin, accept a weak variant, or trust null.

### Impact

- Theft of authenticated data.
- Exposure of internal APIs.
- Ability to perform privileged cross-origin operations after a permissive preflight.
- Cache leakage when reflected responses lack `Vary: Origin`.

### Detection

1. Send requests with several local origins and inspect the header.
2. Try a lookalike domain with a trusted name as a suffix.
3. Send `Origin: null` and check whether it is reflected or accepted.
4. Confirm that `Vary: Origin` is present on reflected responses.
5. Check whether credentials are allowed with reflected origins.

> [!warning]+ Safety boundary
>
> Test only your own lab server with dummy data. Do not attack real CORS configurations.

### Prevention principles

1. Use an exact allowlist of serialized origins.
2. Never reflect arbitrary origins.
3. Never allow `null`.
4. Add `Vary: Origin` when the response depends on origin.
5. Do not combine reflection with credentials.
6. Enforce server-side authorization independently.

## Practical implementation

### Vulnerable reflection

```python
# Vulnerable illustrative reflection for a local lab only.
from flask import Flask, request, make_response

app = Flask(__name__)

@app.get("/api/data")
def data():
    response = make_response({"secret": "LAB_SECRET"})
    origin = request.headers.get("Origin")
    response.headers["Access-Control-Allow-Origin"] = origin or "*"
    response.headers["Access-Control-Allow-Credentials"] = "true"
    return response
```

Explain the flaw. Any origin is reflected and credentials are allowed. The browser exposes the secret to any page the victim visits. Expected output is a matching header for arbitrary origins. Security implication: this is a critical finding. A common error is copying this pattern from a tutorial without validation. Verify with a disallowed local origin.

### Weak suffix check for contrast

```python
# Vulnerable illustrative suffix check for a local lab only.
TRUSTED = "lab.test"

def allowed(origin: str) -> bool:
    return origin.endswith(TRUSTED)
```

Explain the flaw. `https://lab.test.evil.test` passes because it ends with `lab.test`. Use exact membership instead. Expected output is an incorrect accept for the lookalike. Security implication: string heuristics are not origin validation. Verify by testing both a legitimate and a lookalike local origin.

### Secure configuration

```python
# Secure exact allowlist with no null origin.
ALLOWED = {"https://app.lab.test", "http://127.0.0.1:8000"}

def allowed(origin: str | None) -> bool:
    if not origin or origin == "null":
        return False
    return origin in ALLOWED

@app.get("/api/data")
def data_secure():
    from flask import make_response
    origin = request.headers.get("Origin")
    response = make_response({"secret": "LAB_SECRET"})
    if allowed(origin):
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Vary"] = "Origin"
    return response
```

Explain the fix. The function rejects missing and null origins and uses exact set membership. `Vary: Origin` protects caches. Dependencies are Flask 3.x. Expected output is a header only for trusted origins. Security implication: other origins still receive a response over the network, but the browser hides it and server authorization still applies. A common error is removing the null check for local testing. Verify with a null origin request.

### Testing with curl

```bash
curl -sS -i http://127.0.0.1:8100/api/data -H "Origin: null" |
  grep -i "access-control-allow-origin"
```

Purpose: the command tests whether the server trusts a null origin. Prerequisites are the local server. Expected output in the secure case is no allow-origin line. Security implication: accepting null is a misconfiguration. A common error is testing only normal origins. Verify with several disallowed origin strings.

## Advanced topics

### Sandboxed documents in detail

A sandbox attribute without `allow-same-origin` gives the document an opaque origin. The document can still run script and send requests if `allow-scripts` is present. This makes it a useful vehicle for null origin attacks. Do not assume that a restricted frame is harmless to CORS policy.

### Null origin in local development

Developers sometimes add `null` to allowlists so that `file://` pages work during development. This setting often survives into production. Use a local HTTP server with a normal origin instead, so that development matches production behavior.

### Relationship to Top 10 categories

Reflection that exposes another user's data maps to [[A01-2025-Broken-Access-Control]]. A permissive default that ships to production maps to [[A02-2025-Security-Misconfiguration]]. See [[Secure-CORS-Configuration]] for the combined checklist.

## Common mistakes and misconceptions

1. Thinking reflection is safe because only trusted sites are expected to call.
2. Using suffix or prefix checks on origin strings.
3. Adding `null` for local files and forgetting to remove it.
4. Reflecting origins on credentialed endpoints.
5. Omitting `Vary: Origin` on reflected responses.

## Summary

Origin reflection and null origin acceptance are dangerous CORS misconfigurations. Reflection grants access to any site, and weak suffix checks do not fix it. Opaque origins serialize to null and identify no real site. Use exact allowlists, reject null, add Vary, and never combine reflection with credentials.


## Review questions with worked answers

Question one. What is origin reflection? The server copies the request Origin header into Access-Control-Allow-Origin without checking it against a trusted set. The browser then sees a match and exposes the response.

Question two. Why is reflection dangerous with credentials? The browser attaches the victim's cookies to a cross-origin request. If the server reflects the attacker's origin and allows credentials, the attacker reads authenticated data. The victim needs only to visit the attacker page.

Question three. Does a suffix check fix reflection? No. A host such as example.com.attacker.test ends with example.com but is not a subdomain of it. Exact set membership is required.

Question four. What is an opaque origin? An origin with no comparable value. Its serialization is null. Sandboxed frames without allow-same-origin and many data URL documents have one.

Question five. Why must null never be allowed? Because it identifies no site. Any document that can produce a null origin would be granted read access. An attacker can deliberately create such a document.

Question six. Is reflection ever safe? Only if the response is genuinely public and no credentials are involved. Even then, a static wildcard is clearer and avoids cache mistakes. For private data, reflection is never safe.

Question seven. Why is Vary needed? A reflected response depends on the Origin request header. Without Vary, a cache may serve the response generated for one origin to another.

## Extended scenario: a reported reflection finding

A tester sends a request with Origin set to https://evil.lab.test. The response contains Access-Control-Allow-Origin with that exact value and Access-Control-Allow-Credentials true. The tester also observes a session cookie being sent. The finding is a cross-origin data exposure that maps to A01 Broken Access Control in the 2025 Top 10.

Remediation starts by replacing reflection with an exact allowlist. The response should carry the header only for origins that genuinely need browser access. Remove the credentials flag from endpoints that do not require it. Add Vary: Origin wherever the header is computed. Then review logs for requests from origins that were previously accepted.

A regression test should cover four values: a trusted origin, an unknown origin, a lookalike origin, and null. Only the trusted value should receive the header. Run the test in continuous integration so a framework upgrade cannot reintroduce reflection.

```python
# Illustrative regression test helper for a local lab.
ALLOWED = {"https://app.lab.test"}

def check(origin):
    if not origin or origin == "null":
        return False
    return origin in ALLOWED

cases = ["https://app.lab.test", "https://evil.lab.test",
         "https://app.lab.test.attacker.test", "null"]
print([(c, check(c)) for c in cases])
```

Explain the code. The helper applies the exact rule to four representative values. Dependencies are Python 3.11. Expected output shows one true and three false values. Security implication: a small deterministic test captures the policy. A common error is writing the expected values as substrings. Verify by adding another lookalike.

## Extended scenario: null origin from a sandbox

An attacker hosts a page with a sandboxed iframe that has allow-scripts but not allow-same-origin. The iframe runs script with an opaque origin. It fetches a private endpoint from the victim's site. The browser sends Origin: null. If the server reflects or accepts null, the iframe reads the response. The attacker receives the data through postMessage from the iframe to the parent.

The defense is unchanged: reject null. Do not attempt to block sandboxed frames, because they are a legitimate feature. Configure the server so that no opaque origin can pass the allowlist. Test by sending a literal null Origin header to your local endpoint.

## Extended scenario: local development history

Many reflection bugs begin with a local file or a development server that uses a nonstandard origin. A developer adds null or a wildcard to make the page work. The setting is committed and later deployed. Use a local HTTP server with a normal origin during development so that behavior matches production. Keep development and production configuration separate, and review the difference before release.

## Final notes

Reflection and null acceptance are both failures to validate a trust boundary. The Origin header is untrusted input from the client. Treat it like any other input: validate against an exact allowlist, reject unexpected values, and keep the decision in one reviewed place. CORS then works as intended without becoming a data-theft path.


## Extended scenario: detection in a lab

A tester sends four requests to a local endpoint with Origin values: a trusted origin, an unknown origin, a lookalike origin, and null. The server returns the allow header for all four. The tester records a reflection finding. The next step is to check whether credentials are allowed. If yes, the finding is critical.

A second endpoint returns an allow header only for the trusted origin. It rejects null. The tester records a pass. A third endpoint uses suffix matching and accepts the lookalike. The tester records a finding even though the trusted name appears in the value. Explain that exact matching is required.

## Extended scenario: null from a data URL

An attacker hosts a data URL document that fetches a private endpoint. The browser sends Origin: null. The server checks whether the origin is in a set that includes null. It is, so the response is exposed. The attacker relays it through a parent frame. The fix is to remove null from the set. Do not attempt to block data URLs as the primary defense.

## Extended scenario: framework defaults

A framework package is added with a default that reflects origins. The developer configures the credentials header for an authenticated route. The combination is critical. Set explicit configuration at installation time and add a test that rejects reflection. Review defaults after every dependency upgrade.

## Extended scenario: report wording

A clear finding states the request origin, the returned allow header, the credentials flag, and the data exposed. It states that the request carried a victim session cookie. It maps to A01:2025 Broken Access Control and cites the official OWASP introduction for the category name. It includes remediation and a verification step. Avoid vague wording such as CORS is misconfigured without evidence.

## Extended scenario: defense in layers

Even with a correct allowlist, keep server authorization strong. A reflected origin is dangerous because it removes the browser read gate. If authorization is also broken, the impact is severe. If authorization is correct, the reflected response still contains data for the victim's own identity, which the attacker can read. Both controls matter.

## Final checklist

Treat Origin as untrusted input. Use exact allowlists. Reject null and missing values. Never reflect for private data. Add Vary when a response depends on origin. Test four values. Document the OWASP edition when reporting.


## Final note on untrusted origins

The Origin header is untrusted input. Reflecting it into an allow header grants access to any site. A suffix check does not fix reflection because lookalike hosts pass. Treating null as trusted grants access to sandboxed and data documents. Reject null and missing values explicitly.

Use exact allowlists, add Vary when the response depends on origin, and never combine reflection with credentials. Test four values: trusted, unknown, lookalike, and null. Map a resulting data exposure to A01:2025 Broken Access Control with the verified name. Cite the WHATWG origin definition, MDN, OWASP, and PortSwigger, and record the access date for each.


## Closing paragraph

The Origin header is client-supplied data. Reflection turns it into a permission and null gives an attacker-controlled document that permission. Treat both as defects. Use exact allowlists, reject null and missing values, add Vary when the response depends on origin, and test four values in continuous integration. A data exposure caused by reflection maps to A01:2025 Broken Access Control with the verified name. Cite the WHATWG origin definition, MDN, OWASP, and PortSwigger above, and record the access date for each.


## Last note on untrusted origin values

The Origin header is input from the client. It is not a trusted identity. Reflection copies it into a response header and thereby grants a permission to whoever asked. A suffix check does not fix the problem because a lookalike host can end with a trusted string. Treating null as trusted grants the same permission to sandboxed documents and data URLs that an attacker can create.

Use an exact allowlist of serialized origins. Reject null and missing values explicitly. Add Vary: Origin when the response depends on the request header so that a cache cannot mix policies. Never combine reflection with credentials. A data exposure caused by reflection maps to A01:2025 Broken Access Control with the verified category name from the official OWASP introduction.

The four-value test is small and effective. Send a trusted origin, an unknown origin, a lookalike origin, and null to a local endpoint. Only the trusted value should receive an allow header. Run the test in continuous integration so a framework upgrade cannot reintroduce reflection. Cite the WHATWG origin definition, MDN for the allow header, OWASP misconfiguration guidance, and PortSwigger above. Record the access date for each source listed in the references above. This completes the note on reflection and null origins. Keep the exact allowlist and the four-origin test as permanent controls in the project.

## References

- [WHATWG HTML Living Standard: opaque origins](https://html.spec.whatwg.org/multipage/origin.html) — WHATWG. Accessed 2026-11-26.
- [MDN: Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) — Mozilla. Accessed 2026-11-26.
- [Fetch Standard: CORS protocol](https://fetch.spec.whatwg.org/#cors-protocol) — WHATWG. Accessed 2026-11-26.
- [MDN: iframe sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#attr-sandbox) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration](https://owasp.org/www-community/attacks/CORS_Misconfiguration) — OWASP. Accessed 2026-11-26.
- [PortSwigger: Exploiting CORS misconfigurations](https://portswigger.net/web-security/cors) — PortSwigger. Accessed 2026-11-26.
- [OWASP Top 10:2025 A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [MDN: Vary header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary) — Mozilla. Accessed 2026-11-26.
