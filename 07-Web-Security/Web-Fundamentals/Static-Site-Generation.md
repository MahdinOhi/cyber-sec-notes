---
title: Static Site Generation
aliases:
  - SSG
  - Build-Time Rendering
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Static Site Generation

> [!info]+ Key idea
>
> Static site generation renders pages at build time and stores the result as plain files. At request time, a web server or content delivery network simply returns those files. This removes the application runtime from the request path and greatly reduces attack surface, but it moves security concerns into the build pipeline and the edge configuration.

## What Static Site Generation Is

Static site generation (SSG) is an approach where HTML pages are produced before they are requested. A build step reads content, applies templates, and writes a set of files. Those files are deployed to a web server or a content delivery network (CDN). When a user requests a page, the system returns the stored file without running application code.

This contrasts with server-side rendering, where each request triggers rendering, and client-side rendering, where the browser builds the page. See [[Server-Side-and-Client-Side-Rendering]].

> [!note]+ Static does not mean unchanging
>
> A static site can be updated by running the build again and deploying new files. The files are static at request time, not frozen forever. Many sites rebuild automatically when content changes.

## History and Evolution

The earliest websites were hand-written HTML files, which is static generation in its purest form. As sites grew, developers used tools to generate pages from templates and content files. Jekyll, released in 2008, became popular with GitHub Pages. Hugo and Gatsby followed, offering faster builds and richer features.

The term Jamstack appeared later. It describes architecture where JavaScript, APIs, and markup are decoupled: pages are prebuilt, and dynamic functions are handled by APIs and serverless functions. Modern frameworks such as Next.js, Nuxt, and Astro support static generation alongside other modes, including incremental regeneration where individual pages are rebuilt on a schedule or on demand.

## Architecture and Build Flow

The diagram shows the build and delivery pipeline.

```mermaid
flowchart TD
    SRC["Source content and templates"] --> CI["Build pipeline"]
    CI --> SEC["Dependency checks and secret scanning"]
    SEC --> GEN["Static generator"]
    GEN --> OUT["HTML CSS JS and assets"]
    OUT --> TEST["Link and markup checks"]
    TEST --> DEPLOY["Deploy to CDN or object storage"]
    DEPLOY --> EDGE["Edge serves files to users"]
    EDGE --> FN["Optional serverless functions for dynamic actions"]
```

The pipeline pulls source content, runs security checks, generates files, tests them, and deploys. The edge serves the files. Dynamic features such as forms or search are handled by separate functions or third-party APIs.

### Types of Static Generation

- Fully static: every page is generated at build time. Suitable for documentation, blogs, and marketing sites.
- Incremental static regeneration: pages are generated once and then rebuilt when data changes or on a timer. This supports large sites that cannot rebuild everything quickly.
- Hybrid: most pages are static, while a few routes use server rendering or client-side APIs for personalization.

## Security Analysis

Static sites have a smaller attack surface because there is no application server processing untrusted input on each request. That is a real advantage, but it does not remove all risk.

Threats and root causes:

- Build pipeline compromise. If an attacker can change source content or the build environment, they can inject malicious script into generated pages. This is a supply chain problem.
- Secrets in build output. Hard-coded keys used during generation may be embedded in JavaScript files and served publicly.
- Stale security content. Cached pages may include old policy documents, old verification files, or old key sets. If a key rotates but the page does not rebuild, clients may trust outdated data.
- CDN misconfiguration. A private preview build may be served publicly, exposing unreleased content or test credentials.
- Dynamic feature risk. Forms, comments, and search usually call external services or serverless functions. Those endpoints need the same validation and authorization as any API.
- Subdomain takeover. If a site is deployed to a hosting service and later removed while its DNS record remains, an attacker can claim the resource and serve content under the trusted name.
- Client-side injection. Generated pages that include untrusted content at build time can still contain stored cross-site scripting (XSS) if escaping fails.

Prerequisites for build compromise include access to the repository or pipeline. For stale content, no attacker skill is needed; ordinary caching causes it. For dynamic feature attacks, the attacker needs access to the endpoint.

Impact includes distribution of malicious code to every visitor, disclosure of secrets, and defacement.

Detection includes scanning generated output for secrets, reviewing deploy permissions, checking cache headers, and monitoring DNS records for dangling entries.

Prevention and mitigation:

- Protect the repository and pipeline with strong authentication and review requirements.
- Pin build dependencies and scan them for known vulnerabilities.
- Never place secrets in files that will be served. Use runtime environment variables for functions.
- Define cache rules explicitly and purge caches after security updates.
- Restrict preview deployments and remove them when finished.
- Use strict output encoding in templates.
- Remove DNS records when a hosting resource is decommissioned.
- Apply Subresource Integrity (SRI) for third-party scripts where feasible.

> [!warning]+ No server runtime does not mean no vulnerabilities
>
> Static sites remove server-side injection paths, but the build step still reads data, and the browser still executes JavaScript. Both remain attack surfaces.

Limitations include personalization. Truly private content cannot be prebuilt into public files without exposing it. Such content must come from an authenticated API at request time.

## Practical Examples

These examples use a local generator and curl. They do not deploy to public services.

### Example 1: Generating a small static site

```bash
mkdir -p lab-site/content
printf '# Hello\n\nLab page body.\n' > lab-site/content/index.md
python -m http.server 8000 --directory lab-site/content --bind 127.0.0.1
```

Purpose: this creates a minimal markdown content file and serves the directory locally. It demonstrates that a static site can be as simple as files on disk. A real generator such as Hugo or Jekyll would convert markdown into HTML with templates.

Prerequisites: Python 3.11 or later.

Expected output is illustrative: the server logs requests on `127.0.0.1` port 8000.

Security implications: serving a directory directly exposes every file in it. Real generators copy only intended output into a publish directory.

Common errors: a 404 means the file name does not match the requested path.

Verification: run `curl http://127.0.0.1:8000/index.md` and confirm the content appears.

### Example 2: Inspecting cache headers on generated output

```bash
curl -I http://127.0.0.1:8000/index.md
```

Purpose: the `-I` flag prints response headers. The goal is to see how a static host tells caches to store files.

Prerequisites: the local server from Example 1.

Expected output is illustrative: `Content-Type: text/markdown` or `text/plain`, with no `Cache-Control` header for the simple Python server.

Security implications: a production static host should set long `max-age` for fingerprinted assets and short or no caching for HTML. See [[HTTP-Caching-and-Conditional-Requests]].

Verification: compare headers for a fingerprinted asset path such as `app.8f3a2.js` with the headers for `index.html`.

### Example 3: Detecting leaked secrets in output

```python
import re
import requests

r = requests.get("http://127.0.0.1:8000/app.js", timeout=5)
patterns = {
    "api key": r"sk_live_[A-Za-z0-9]+",
    "aws key": r"AKIA[0-9A-Z]{16}",
    "private key": r"-----BEGIN [A-Z ]*PRIVATE KEY-----",
}
for label, pattern in patterns.items():
    match = re.search(pattern, r.text)
    print(label, "FOUND" if match else "not found")
```

Purpose: the script scans a generated JavaScript file for common secret patterns. Use such checks in a pipeline before deployment.

Prerequisites: Python 3.11, requests, and a local file named `app.js`.

Expected output is illustrative: all three lines report `not found` for a safe file.

Security implications: pattern scanning finds obvious cases but not all. Combine it with a dedicated secret scanner and with good key management.

Common errors: a 404 means the file is missing. Check the publish directory.

Verification: add an obviously fake test string matching a pattern to a local copy and confirm the script flags it. Never use real credentials in a test.

## Advanced Topics

Incremental static regeneration creates a cache of generated pages. When data changes, the framework rebuilds a page and replaces the cached version. This improves freshness but raises the question of what users see during the rebuild. Attackers may try to trigger many rebuilds to cause a denial of service or to serve stale data deliberately.

Content-addressed filenames include a hash of the file contents, such as `app.8f3a2.js`. Because the name changes when the content changes, these files can be cached forever. HTML files then reference the current hashed assets. This pattern improves caching and reduces stale script risk.

Subresource Integrity adds a hash attribute to a script or stylesheet tag. The browser checks that the downloaded file matches the hash before executing it. If a content delivery network is compromised or a third-party file changes, the browser refuses to load it. This is useful when static sites depend on external libraries.

Edge functions let a static site handle dynamic actions close to users. They run code at the CDN. Secrets used there must be managed by the provider and never exposed to the client. Treat the function code as application code and review it accordingly.

Trade-offs include build time and complexity. Large sites may take a long time to rebuild fully. Incremental approaches help but add state and configuration.

## Common Misconceptions

- Misconception: a static site cannot have vulnerabilities. Correction: its build pipeline, generated JavaScript, and dynamic endpoints can all be vulnerable.
- Misconception: static files are always cached safely. Correction: incorrect cache rules can serve stale or private data.
- Misconception: static generation removes the need for output encoding. Correction: templates still need escaping, especially when content comes from users.
- Misconception: preview deployments are private. Correction: many are publicly reachable by URL unless access is restricted.

## Worked Scenario: Publishing a Documentation Site Safely

A team publishes lab documentation with a static generator. The source lives in a repository, a pipeline builds HTML, and a CDN serves the output. A reviewer examines each stage.

The first stage is source content. Authors write markdown files that can contain raw HTML. The reviewer finds that one file embeds a script tag from a third-party service. Even though the site is static, that script runs in every visitor's browser. The team removes the tag and adds a Content Security Policy through the host configuration, so future injections are blocked.

The second stage is the pipeline. The build runs with a token that can publish to the CDN. The token is stored in the repository as a plain value. The reviewer moves it to a protected pipeline secret and restricts which branches may deploy. A pull request from an external contributor can no longer trigger a publish.

The third stage is dependencies. The generator uses plugins pinned to exact versions, and the pipeline scans them for known vulnerabilities. One plugin has an unmaintained dependency that executes during the build. The team replaces it. A malicious build plugin could inject script into every generated page, so the build environment is part of the security boundary.

The fourth stage is output. The reviewer scans the generated files for secret patterns and finds an API key embedded in a client script. The key was intended for a build-time call but was written into a template. The team changes the code so the key is used only during generation and not copied into output.

The fifth stage is caching. HTML files use a short lifetime, while hashed asset files use a long lifetime. The reviewer confirms that after a key rotation the affected policy file is purged from the edge immediately. A cached old policy would cause clients to trust the wrong keys.

The sixth stage is DNS. A subdomain used for preview deployments points to a hosting service. The team decommissions a preview without removing the record. The reviewer finds the dangling record and deletes it to prevent takeover.

The final stage is verification. The team runs the same secret scan and header checks on every deployment and stores the results. This scenario shows that static sites shift security work to build and configuration rather than eliminating it.

## Operational Considerations for Long-Lived Static Sites

Static sites often remain live for years with little attention, which creates a different risk profile from frequently updated applications. A dependency that was safe at build time may become vulnerable later. The generator, plugins, and build runtime all need periodic review. Teams should schedule dependency scans even when the site content does not change, because a build pipeline that is never rebuilt still contains old code.

Content freshness is a separate concern. A documentation site may publish security guidance that becomes wrong after a product change. Because pages are cached at the edge, an update may not reach users immediately. The team should know the cache lifetime of HTML files and have a purge procedure. Pages that describe security settings should carry a visible revision date so readers can judge whether the guidance is current.

Third-party scripts deserve special attention. A static site often includes analytics, fonts, or comment widgets loaded from another host. Each external script runs with the privileges of your page. If that provider is compromised, your visitors are affected. Use Subresource Integrity where feasible and reduce the number of external dependencies. A Content Security Policy can limit which hosts are allowed.

Forms on static sites require a backend service. It may be a serverless function or a third-party form provider. That endpoint needs the same validation, rate limiting, and secret handling as any API. Teams sometimes assume that because the site is static there is no server to secure, and they leave the form endpoint weakly protected. Treat the endpoint as a separate application with its own review.

Preview and branch deployments are another operational risk. A platform may publish every branch automatically, and a preview URL may be guessed by anyone who knows the pattern. Restrict previews to authenticated users and remove them after review. A preview that contains a future security announcement can leak information before release.

Finally, plan for decommissioning. When a site is retired, remove DNS records, hosting configuration, certificates, and deploy credentials. A forgotten subdomain pointing at a released resource is a classic takeover target. Keeping a short inventory of static sites and their owners makes this possible. These practices keep a low-maintenance site from becoming a neglected weak point.

## Summary

Static site generation builds HTML at deploy time and serves plain files at request time. This reduces server-side attack surface and supports fast delivery through a CDN. Security concerns shift to the build pipeline, secret handling, cache configuration, dynamic functions, and DNS hygiene. Use protected pipelines, scan output, define cache rules, and remove stale deployments. The next note covers the Backend-for-Frontend pattern, which shapes APIs for specific client applications.

## References

- [Jamstack documentation](https://jamstack.org/) — Netlify and the Jamstack community. Accessed 2026-11-26.
- [Hugo Documentation](https://gohugo.io/documentation/) — Hugo Authors. Accessed 2026-11-26.
- [Jekyll Documentation](https://jekyllrb.com/docs/) — Jekyll contributors. Accessed 2026-11-26.
- [Next.js: Static Generation](https://nextjs.org/docs/pages/building-your-application/rendering/static-site-generation) — Vercel. Accessed 2026-11-26.
- [MDN Web Docs: Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) — Mozilla. Accessed 2026-11-26.
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-161: Supply Chain Risk Management](https://csrc.nist.gov/pubs/sp/800/161/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-26.
