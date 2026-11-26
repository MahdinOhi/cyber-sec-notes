---
title: Content Security Policy Hashes
aliases:
  - CSP Hashes
  - CSP hash sources
tags:
  - web-security
  - browser-security
  - content-security-policy
  - xss
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Hashes

> [!info]+ Key idea
>
> A CSP hash source allows an exact piece of inline content to run by naming its cryptographic digest. Any change to the content changes the digest, so an injected script cannot match. Hashes suit static inline code that can be computed at build time.

## 1. Introduction and Fundamentals

A nonce trusts one specific element in one response. A hash trusts one specific piece of content wherever it appears. The browser computes a cryptographic digest of an inline script or style and compares it with the digests listed in the policy. If they match, the content runs. If they differ by even one byte, the content is blocked.

A cryptographic hash function (an algorithm that maps arbitrary data to a fixed-size digest that is extremely hard to reverse or collide) provides the comparison. CSP accepts SHA-256, SHA-384, and SHA-512. The digest is encoded in Base64 and written in the policy as `'sha256-<base64 digest>'`.

The syntax looks like this.

```http
Content-Security-Policy: script-src 'sha256-X48nHh6pQ0xQK7Y8rT2wM3sV5aB1cD9eF2gH4jK6lM='; object-src 'none'; base-uri 'none'
```

```html
<script>console.log('approved');</script>
```

The digest in the header must be the hash of the exact byte sequence between the opening and closing script tags. Whitespace, line endings, and indentation all count. A reformatting change to the source file invalidates the hash. This exactness is both the strength and the operational cost of hashes.

Hashes solve a deployment problem opposite to the one nonces solve. A static site served from a content delivery network cannot generate a fresh nonce per response, but its inline content never changes until a new build is published. That makes build-time hashing a natural fit. Hashes also survive caching, because the policy and the content are both fixed until deployment.

Hashes apply to inline `<script>` and `<style>` elements and, in Content Security Policy Level 3, to external scripts whose integrity attribute matches. An inline event handler cannot be authorized by a hash. Those handlers must be removed and replaced with registered event listeners.

> [!note]+ Hashes do not hide content
>
> A hash does not encrypt or conceal the script. The script text is still visible in the HTML. The hash only proves that the text is the exact text the site owner approved.

## 2. Technical Internals

### 2.1 Computing a Digest

The hash is computed over the raw text content of the element. For a script element that means the bytes between `<script>` and `</script>`, with no tag markup and no surrounding whitespace beyond what is actually inside the element. The result is Base64 encoded.

The following command computes a SHA-256 digest on a Linux or macOS shell.

```bash
printf "%s" "console.log('approved');" | openssl dgst -sha256 -binary | base64
```

Purpose: produce the Base64 digest accepted by CSP. `printf "%s"` writes the exact string without a trailing newline. `openssl dgst -sha256 -binary` computes the raw digest bytes. `base64` encodes them. Expected output is a Base64 string. Common error: hashing a string with a trailing newline, which produces a different digest and a policy that blocks the script. Verification: paste the result into `script-src 'sha256-...'` and load a local page containing exactly that script text. No output is captured here; run the command locally to see the value.

PowerShell offers an equivalent for Windows labs.

```powershell
$bytes = [System.Text.Encoding]::UTF8.GetBytes("console.log('approved');")
$hash = [System.Security.Cryptography.SHA256]::HashData($bytes)
[System.Convert]::ToBase64String($hash)
```

Purpose: compute the same digest with the .NET cryptographic library. `GetBytes` converts the string to UTF-8 bytes. `SHA256.HashData` computes the digest. `ToBase64String` encodes it. Dependencies: PowerShell 7 or a .NET version that provides `HashData`. Verification: compare with the OpenSSL result from the same input string.

### 2.2 How the Browser Evaluates a Hash Source

```mermaid
flowchart TD
  PAGE["Browser parses an inline script"] --> EXTRACT["Browser extracts exact text bytes"]
  EXTRACT --> DIGEST["Browser computes SHA-256 digest"]
  DIGEST --> LOOKUP["Browser compares digest with policy list"]
  LOOKUP --> FOUND{"Digest listed?"}
  FOUND -->|"Yes"| RUN["Script executes"]
  FOUND -->|"No"| BLOCK["Script blocked and reported"]
```

The diagram shows the evaluation path. The browser extracts the exact text, computes the digest using the algorithm named in the policy, and looks for a match. Only an exact byte-for-byte match succeeds. An attacker who injects even a single extra space produces a different digest.

When a policy contains both a nonce and a hash, either mechanism can authorize a script. This is useful during migration from nonces to hashes. When a policy contains `'unsafe-inline'` together with a hash, modern browsers ignore `'unsafe-inline'` for scripts, so the hash still controls execution. Relying on that behavior is not recommended; write the policy as if the keyword were active.

### 2.3 External Scripts and Integrity

Content Security Policy Level 3 allows a hash source to authorize an external script when the script element carries a matching `integrity` attribute. The browser fetches the script and checks its digest. This combines allowlisting by digest with Subresource Integrity, a browser feature that verifies fetched files against a supplied hash. This behavior is not supported uniformly across browsers, so it should not be the only control for critical content.

Hashes do not work for scripts created dynamically with `document.createElement('script')` whose text is assigned later. Those require nonces with `strict-dynamic`, covered in `[[Strict-CSP]]`.

## 3. Security Analysis

Hashes address inline script injection with precision. If every legitimate inline script is listed by digest, an injected script has an unknown digest and is blocked. Unlike a host allowlist, a hash does not trust an entire origin. Unlike a nonce, a hash does not depend on a per-response random value, so it works with cached and static content.

The prerequisites are demanding. The digest must cover the exact bytes that will be served. A build step, a template engine, or a content delivery network that minifies HTML can change those bytes between computation and delivery. If any layer rewrites whitespace, the hash breaks. Teams solve this by computing hashes from the final built artifact, not from source files.

Hash strength depends on the algorithm. SHA-256 is the common choice and is considered secure for this use. SHA-384 and SHA-512 are stronger but longer. MD5 and SHA-1 are not accepted. Because the hash is public in the header, it does not need to be secret; it needs to be unguessable for content the attacker did not author, which a cryptographic digest provides.

Hash policies have limits. They cannot authorize inline event handlers. They are awkward for content that changes per user, because each variation needs its own digest. A page with a configuration object containing a session identifier would need a new digest per request, which defeats the purpose. For per-request data, use a nonce or move the data into a same-origin script file.

A subtle limitation concerns attacker-controlled text that is part of a legitimate script. If a script element mixes static code with a server-inserted value, the digest is computed over the combined text. An attacker who controls the inserted value cannot produce a digest that matches the approved policy, so the script breaks rather than executes attacker code. That is a safe failure, but it can become a denial of service if the value is user-controlled. Prefer passing data through a separate mechanism.

Hashes also do not protect against a legitimate script that becomes compromised through a vulnerable dependency. Trusted Types, described in `[[Trusted-Types-CSP]]`, address that class of problem.

## 4. Practical Implementation

### 4.1 Generating Hashes During a Build

A small Node.js script can scan built HTML for inline scripts and emit digests.

```javascript
const fs = require('fs');
const crypto = require('crypto');

const html = fs.readFileSync('dist/index.html', 'utf8');
const scripts = [...html.matchAll(/<script(?:\s[^>]*)?>([\s\S]*?)<\/script>/g)];

for (const match of scripts) {
  const text = match[1];
  if (text.trim() === '') continue;
  const digest = crypto.createHash('sha256').update(text, 'utf8').digest('base64');
  console.log(`'sha256-${digest}'`);
}
```

Purpose: list hash sources for every inline script in a built page. `matchAll` finds script elements with a regular expression. `createHash('sha256')` computes the digest of the exact captured text. `digest('base64')` encodes it. Dependencies: Node.js. Expected output: one quoted hash source per inline script. Verification: copy a digest into a local CSP header and confirm the corresponding script executes. Common error: running the script against source files rather than the final built artifact, so minification invalidates the digests. No output is captured from a real deployment.

### 4.2 Serving a Hash Policy from Flask

The following Flask application hard-codes a digest and serves the matching script.

```python
from flask import Flask

app = Flask(__name__)

DIGEST = "REPLACE_WITH_OUTPUT_FROM_SECTION_4_1"

@app.after_request
def add_csp(response):
    response.headers['Content-Security-Policy'] = (
        f"script-src 'sha256-{DIGEST}'; object-src 'none'; base-uri 'none'"
    )
    return response

@app.route('/')
def index():
    return "<script>console.log('approved');</script>"
```

Purpose: demonstrate a hash policy end to end. Replace the placeholder with a digest computed from the exact script text, including no extra whitespace. Dependencies: Flask. Expected result: the script runs. Verification: change one character in the script text and reload; the browser blocks it and the console names `script-src`. Common error: a template engine adding indentation inside the script element, which changes the digest.

### 4.3 Static Hosting Configuration

A static host can serve the policy as a header rule.

```json
{
  "headers": [
    {
      "source": "**/*.html",
      "headers": [
        {
          "key": "Content-Security-Policy",
          "value": "default-src 'self'; script-src 'sha256-REPLACE'; object-src 'none'; base-uri 'none'"
        }
      ]
    }
  ]
}
```

Purpose: apply a hash-based policy to all HTML files on a static host. The `source` pattern selects HTML files. The `headers` array defines the header name and value. Dependencies: a host that supports a header configuration file in this format, such as common static hosting platforms. Verification: request a page and inspect headers. Common error: applying the rule to JavaScript files as well, which does not matter functionally but can confuse debugging.

### 4.4 Verifying a Hash in Developer Tools

Load the local page and open the browser console. When the script text matches the digest, there is no message. Change a character and reload; the console reports that the inline script was blocked because it does not match. This local observation confirms the exact-match behavior. No external system is involved.

## 5. Advanced Topics

### 5.1 Detecting Drift Between Builds and Policies

Hash policies fail silently when the build changes. Add a continuous integration check that computes the digests of the built HTML and compares them with the digests in the deployed header configuration. A mismatch should fail the build. This check catches the common case where a template change adds whitespace to an inline script.

In production, monitor CSP reports for blocked inline content whose digest is not in the current policy. A sudden rise after a release points to a build change. Because reports include the source file and line number, they often identify the exact template responsible.

### 5.2 Worked Example: A Static Site with a Small Inline Bootstrap

A static single-page application needs one inline script that reads a theme preference before the main bundle loads. The team computes the digest of exactly that script during the build and writes it into the hosting configuration. The main bundle is external and allowed by `script-src 'self'`. The policy becomes `default-src 'self'; script-src 'self' 'sha256-<digest>'; object-src 'none'; base-uri 'none'`.

When a designer later adds a comment to the bootstrap script, the digest changes and the script stops running. The build check catches the mismatch before deployment and prints the new digest. The team updates the configuration. Had the check not existed, users would have seen a flash of the wrong theme with no obvious error beyond a console message. This illustrates both the precision and the brittleness of hashes.

If the bootstrap needed a per-user value, a hash would be impractical. The team would move to a nonce generated at the edge or pass the value through a cookie that the external script reads. That trade-off is examined in `[[Secure-Token-Storage]]`.

### 5.3 Hashes and Subresource Integrity

Subresource Integrity checks external files against a digest in the `integrity` attribute. CSP hashes check inline content against a digest in the header. Both rely on the same idea: name the exact bytes you trust. Using both gives coverage for inline and external content. A content delivery network compromise that changes a bundled script is caught by Subresource Integrity, while an injected inline script is caught by the CSP hash.

### 5.4 Operational Deployment Across Architectures

The same hash mechanism is deployed differently depending on how the application is built and served.

A server-rendered monolith typically generates the entire HTML page per request but uses a fixed set of inline scripts. Hashes work well here because the inline text is stable across requests. The digests live in the deployment configuration or are computed at application startup. If the inline text includes a per-request value such as a form token, hashes stop working; move the value into a data attribute on the body and read it from an external script.

A single-page application served as static files also suits hashes, provided the inline bootstrap code is stable. The digests are computed during the build and written into the host configuration. Because the files are cached at the edge, a stale hash in a cache can outlive a deployment. Version the cache keys or invalidate the edge cache at release time.

A microservice architecture with a frontend gateway may add CSP centrally at the gateway. The gateway team then owns the hash list, while application teams own the inline scripts. This separation requires a contract: any change to inline content must update the gateway configuration. Automate the propagation rather than relying on a manual ticket.

A content management system that lets editors create pages with custom JavaScript is a poor fit for hashes. The set of inline scripts is unbounded and changes without a build. A nonce-based policy generated by the server is more appropriate, or editors should be prevented from adding scripts entirely.

In every architecture, the baseline directives remain the same. `default-src 'self'` restricts unlisted resources, `object-src 'none'` blocks plug-ins, and `base-uri 'none'` blocks base tag injection. The hash list only widens the script exception to the exact approved pieces.

### 5.5 Monitoring and Rollback

A hash policy rollout should be observable. Deploy the policy in report-only mode first and collect violations for a representative period. Group reports by violated directive and blocked content. Every inline script that is legitimate but missing from the hash list appears as a violation. Add its digest and repeat.

When enabling enforcement, keep reporting active. A rollback plan matters because a bad hash list can break the entire page's script layer. The rollback is simple in principle: revert the header configuration to the previous value. Make that revert a one-step operation in the deployment system. If the header is injected at the edge, the edge configuration should be versioned with the same ease as application code.

One subtle failure mode deserves attention: a MIME type change. If a script element's text is served through a template that changes line endings between environments, the digest computed on one platform will not match on another. Normalize line endings in the build pipeline and verify the hash on the final artifact in the target environment.

### 5.6 Trade-offs Relative to Nonces

Hashes and nonces solve the same problem with different trade-offs. Hashes need no per-response randomness, so they work with caching and static hosting. They are public and stable, which makes them easy to review in source control. They are brittle under formatting changes and cannot handle per-user inline content.

Nonces handle dynamic content naturally and are immune to formatting changes, because the nonce is an attribute rather than a digest of the text. They require a random generator and fresh generation on every response, and they conflict with full-page caching.

Many real deployments use both. A static bootstrap script gets a hash. A dynamic configuration block gets a nonce generated by the server or edge. The policy lists both sources, and the browser accepts either mechanism for the element that carries the matching attribute or digest. This hybrid approach is common in applications that combine a static shell with per-user data.

## 6. Common Mistakes and Misconceptions

Hashing source files instead of built output is the most common operational error. Minification and template rendering change the bytes.

Including trailing whitespace in the hashed string produces a digest that does not match the served content. Hash the exact element text.

Expecting hashes to authorize inline event handlers is wrong. Rewrite them as event listeners in an approved script.

Using hashes for per-user inline content is impractical and leads to abandoned policies. Use a nonce or move the data out of the script.

Believing a hash is secret is a misunderstanding. It is public. Its value lies in matching exact approved bytes, not in concealment.

## 7. Summary

A CSP hash source names the cryptographic digest of an exact piece of inline content. The browser computes the digest at parse time and runs the content only on an exact match. Hashes are precise, survive caching, and suit static builds, but they break when bytes change and cannot authorize event handlers. Compute digests from the final built artifact and verify them in continuous integration. The next note explains strict CSP, which combines nonces or hashes with `strict-dynamic` to avoid the weaknesses of host allowlists.

## References

- [Content Security Policy Level 3: hashes](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [CSP script-src hash usage](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src#hashes) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Strict CSP](https://web.dev/articles/strict-csp) — Google Web Fundamentals. Accessed 2026-11-26.
- [Node.js crypto createHash](https://nodejs.org/api/crypto.html#cryptocreatehashalgorithm-options) — Node.js contributors. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
