---
title: Storage Isolation
aliases:
  - Browser Storage Boundaries
tags:
  - web-security
  - browser-security
  - storage
  - isolation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Storage Isolation

> [!info]+ Key idea
>
> Browser storage is divided by boundaries that do not all line up. Cookies are scoped by domain and path, while Web Storage, IndexedDB, and Cache Storage are scoped by origin. Modern browsers add partitioning by top-level site for third-party contexts.

## 1. Introduction and Fundamentals

Different storage mechanisms use different boundaries. Understanding the differences prevents an application from assuming protection that does not exist.

An origin is the triple of scheme, host, and port. Web Storage, IndexedDB, and Cache Storage are keyed by origin. A page at `https://app.example.com:443` shares storage with another page at the same origin, including other ports only if the port matches. A page on `https://api.example.com` is a different origin and cannot read that storage.

A site is a broader unit. Loosely, it is the scheme plus the registrable domain, such as `https://example.com`. A host and its subdomains are same-site but may be different origins. Cookies are scoped by domain and can be sent to subdomains when `Domain` is set, so they cross origin boundaries that Web Storage cannot cross.

These mismatched boundaries create design consequences. A session cookie shared across subdomains is visible to all of them, but a token in Local Storage on one subdomain is invisible to another. Teams sometimes assume a cookie is origin-scoped when it is not, or assume storage is shared across subdomains when it is not.

Modern browsers add a third boundary for embedded content. Third-party storage, including cookies and often IndexedDB and Local Storage, may be partitioned by top-level site. A widget embedded on two sites sees separate storage on each. This limits cross-site tracking.

> [!important]+ The browser enforces boundaries, not the application
>
> An application cannot choose to make Local Storage cross-origin. It must design data flow around the boundaries the browser provides. Attempts to work around them usually create security or privacy problems.

## 2. Technical Internals

### 2.1 Comparison of Boundaries

| Mechanism | Boundary | Sent automatically with requests | Script access |
|---|---|---|---|
| Cookies | Domain and path, plus SameSite | Yes | No with HttpOnly, yes without |
| Local Storage | Origin | No | Any script on origin |
| Session Storage | Origin and tab | No | Any script in that tab |
| IndexedDB | Origin | No | Any script on origin |
| Cache Storage | Origin and cache name | No | Any script on origin |
| Partitioned cookies | Cookie site plus top-level site | Yes in matching context | No with HttpOnly |

The table shows why cookies are used for sessions and other stores for data. Automatic transmission makes cookies convenient for authentication and dangerous for cross-site requests. Script access makes the other stores unsuitable for secrets.

### 2.2 How Isolation Is Applied

```mermaid
flowchart TD
  PAGE["A page requests data"] --> TYPE{"Which storage API?"}
  TYPE -->|"Cookie"| DOMAIN["Check domain, path, SameSite"]
  TYPE -->|"Web Storage or IndexedDB"| ORIGIN["Check exact origin"]
  TYPE -->|"Partitioned storage"| PART["Check origin plus top-level site"]
  DOMAIN --> ALLOW["Allow or deny"]
  ORIGIN --> ALLOW
  PART --> ALLOW
```

The diagram shows that the browser selects a boundary based on the API. A failure at the boundary denies access.

### 2.3 Third-Party Partitioning

When a frame from `widget.example` is embedded on `news.example`, its storage may be keyed by both sites. On `sports.example` it gets a different key. This applies to cookies with `Partitioned` and, in many browsers, to other storage used in third-party contexts.

The consequence is that an embedded widget cannot share state across its host sites. Applications that need shared identity must use redirects through first-party contexts or explicit user flows. Storage Access API may allow temporary first-party access after interaction.

### 2.4 Cross-Origin Isolation Headers

Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy, described in `[[Cross-Origin-Opener-Policy]]` and `[[Cross-Origin-Embedder-Policy]]`, create a cross-origin isolated environment. That changes which powerful features are available but does not redraw the storage boundaries. Storage remains origin-scoped.

## 3. Security Analysis

Isolation protects against direct reading by other origins. A site cannot read another origin's Local Storage because the browser denies the API call. That protection is strong at the API level.

It does not protect against script running on the same origin. Cross-site scripting defeats all origin-scoped storage. A cookie with `HttpOnly` is the exception, because script cannot read it even on the correct origin.

The mismatch between cookie and storage scope creates risk. A cookie set for a parent domain reaches all subdomains, including a compromised one. Local Storage on a subdomain does not. An application that assumes "same site means same trust" can be wrong.

Partitioning reduces cross-site tracking but complicates multi-site services. A widget that expects one session across many sites must be redesigned. This is a functional consequence of a privacy control.

Cross-origin data leakage can occur through timing and error behavior even when direct reads are blocked. These are the XS-Leak class of issues, described in `[[Cross-Origin-Data-Leakage]]`. Isolation headers reduce some of these channels.

Detection of isolation mistakes includes checking cookie domains, testing cross-subdomain storage access, and verifying that embedded widgets see the expected storage. A review should map each stored value to its boundary and ask whether the boundary matches the data's sensitivity.

## 4. Practical Implementation

### 4.1 Demonstrating Origin Scoping

On a local host, set a value in Local Storage at `app.lab.test`. Navigate to `api.lab.test` and attempt to read the same key. The value is absent because the origins differ. Then set a cookie with `Domain=lab.test` at the first host and observe that the second host receives it. All hosts are local lab names. No external service is contacted.

### 4.2 Cookie Scope Versus Storage Scope

```http
Set-Cookie: shared=abc123; Path=/; Domain=lab.test; Secure
```

```javascript
localStorage.setItem('shared', 'abc123');
```

Purpose: compare a domain-scoped cookie with an origin-scoped store. The cookie reaches every subdomain of `lab.test`. The Local Storage value reaches only the exact origin that set it. Verification: use the local hosts from 4.1 and inspect both. Common error: expecting the Local Storage value to be visible on the sibling host.

### 4.3 Inspecting Third-Party Partitioning

Embed a page from `widget.lab.test` in top-level pages at `site-a.lab.test` and `site-b.lab.test`. Have the widget write a Local Storage value. Return to each top-level site and observe separate values. Verification: the widget sees two different states. This confirms per-site partitioning in a supporting browser.

### 4.4 Checking Isolation Headers

```bash
curl -sS -D - -o /dev/null https://127.0.0.1:8443/ | Select-String -Pattern 'Cross-Origin'
```

Purpose: inspect whether cross-origin isolation headers are present. Dependencies: PowerShell, curl, and a local HTTPS server. Expected output: any `Cross-Origin-*` headers. Verification: compare with the intended configuration. The `-k` flag may be needed for a self-signed lab certificate and must never be used against a real site.

## 5. Advanced Topics

### 5.1 Designing Trust Zones

Place highly trusted applications on separate registrable domains rather than subdomains. A subdomain shares cookie scope if a domain cookie is used. A separate domain gives a clean boundary. Use dedicated domains for authentication and for user-generated content.

Within one origin, assume all scripts are equal. If two teams share an origin, a compromise in one affects both. Separate origins where possible.

### 5.2 Deployment by Architecture

A monolithic application on one origin can use Local Storage for harmless preferences and cookies for sessions. A multi-tenant platform should give each tenant a separate origin, because a shared origin means shared storage. A service with embedded widgets should accept per-site partitioning and avoid relying on cross-site state.

### 5.3 Detection and Governance

Map every stored value to its boundary in a design document. Review when adding a subdomain or an embedded integration. Test in more than one browser because partitioning behavior differs.

### 5.4 Worked Example: Separating User Content

A platform serves the main application at `app.example.com` and user-uploaded HTML previews at `preview.example.com`. The session cookie is host-only for `app.example.com`. Storage on the preview host is separate because it is a different origin. Even if script runs on the preview host, it cannot read the application's Local Storage or cookie. This design uses origin boundaries as a security control. Had the application used a domain cookie for `example.com`, the preview host would receive the session cookie and the separation would fail.

### 5.5 Limitations

Origin boundaries do not stop network-level observation. They do not stop a compromised script on the same origin. They do not prevent cross-origin leakage through timing side channels. Combine them with CSP, Trusted Types, and isolation headers.

### 5.6 Mapping a Real Estate

Draw the domain estate as a diagram. Mark each host, its registrable domain, and the storage boundaries between them. A host-only cookie stays on one node. A domain cookie reaches sibling nodes. Local Storage and IndexedDB stop at the origin. A third-party frame sees a partitioned view keyed by the top-level node. A review of the diagram usually reveals at least one cookie that is broader than intended.

Add annotations for trust levels. Mark hosts that serve user-generated content, hosts that hold administrative interfaces, and hosts controlled by partners. A broad cookie that crosses from a low-trust host to a high-trust host is a finding.

### 5.7 Detailed Example of a Boundary Mismatch

A platform sets a session cookie with `Domain=example.test` so that `app.example.test` and `docs.example.test` share a login. It stores a theme preference in Local Storage on `app.example.test`. A new marketing host `promo.example.test` is launched and runs third-party scripts. Because the cookie is domain-scoped, the scripts on the marketing host can trigger requests that carry the session cookie. Because Local Storage is origin-scoped, they cannot read the theme preference.

The team fixes the cookie by making it host-only for `app.example.test` and introducing a dedicated identity host with redirect-based login for `docs`. The mismatch between cookie and storage scope was the root of the problem, not the storage mechanism itself.

### 5.8 Testing and Governance

Test boundaries in a local lab with several mapped hostnames. For each storage mechanism, record which hosts can read it. For cookies, record which hosts receive them. Compare the results with the design document. Review the estate whenever a new host is added, because a single new subdomain can invalidate an old scope decision.

### 5.9 Summary

Storage boundaries differ by mechanism: domain and path for cookies, origin for Web Storage and IndexedDB, and origin plus top-level site for partitioned third-party storage. The mismatch is where design errors occur. Use separate registrable domains for strong trust separation, host-only cookies for sessions, and never place secrets in script-readable stores.

### 5.10 Detailed Boundary Test Plan

Create local hosts `a.lab.test`, `b.lab.test`, and `c.other.test` mapped to the loopback address. From each, set a cookie with no Domain, a cookie with `Domain=lab.test`, a Local Storage value, and an IndexedDB record. From every host, attempt to read each value and record the result. The host-only cookie is visible only on its host. The domain cookie is visible across `lab.test` siblings. The storage values are visible only on the exact origin.

Then embed a frame from `b.lab.test` inside `a.lab.test` and repeat. Depending on browser policy, the frame may see a partitioned view of its storage. Record the results per browser family. This plan turns an abstract boundary into a concrete table.

### 5.11 Detailed Design Implications

A trust boundary should be drawn where storage stops. If two components must not share data, put them on different origins. If they must share a cookie, use a dedicated parent domain that hosts no untrusted content. If a value must not be readable by script, use an `HttpOnly` cookie, because every origin-scoped store is script-readable.

A single origin should be treated as a single trust zone regardless of how many teams deploy code to it. A compromise anywhere on that origin reaches all its storage. Separate origins where the risk warrants it.

### 5.12 Governance

Review the domain map when adding any host. Record the expected storage boundary for each new application. Add a test that verifies the boundary in a lab. Re-run the test after browser upgrades, because partitioning behavior can change.

### 5.13 Detailed Cross-Origin Leakage Context

Even with correct boundaries, a page can sometimes infer data about another origin through timing, cache state, or error behavior. These are XS-Leaks, described in `[[Cross-Origin-Data-Leakage]]`. Cross-origin isolation headers reduce some channels, but the fundamental protection remains: do not put sensitive data in a resource that another site can cause to be loaded. CORP and COEP help enforce this.

### 5.14 Summary of Boundaries

Cookies use domain, path, and SameSite. Web Storage, IndexedDB, and Cache Storage use origin. Third-party storage is increasingly partitioned by top-level site. A design that respects these boundaries uses separate origins for strong separation, host-only cookies for sessions, and no secrets in script-readable stores. Test the boundaries in a lab and revisit them when the domain map changes.

### 5.15 Detailed Checklist for an Estate Review

List every hostname the organization operates. For each, note the registrable domain and trust level. Identify cookies with a `Domain` attribute and confirm their scope does not cross a trust boundary. Identify pairs of hosts that share an origin and confirm that is intended. Identify embedded frames from other sites and confirm their storage is partitioned. Record the expected boundary for each application. Re-run the review when a host is added or retired.

### 5.16 Detailed Note on Trust Zones

A trust zone is a set of hosts where a compromise in one affects all. A shared cookie domain creates a trust zone for that cookie. A shared origin creates a trust zone for all script-readable storage. A separate registrable domain creates the strongest practical separation because cookies cannot cross it. Place user-generated content and administrative interfaces in different zones.

### 5.17 Final Design Note

Storage boundaries are a design tool. Put strong trust separation at a registrable domain boundary, use host-only cookies for sessions, and avoid script-readable stores for secrets. Map the estate, test the boundaries in a lab, and revisit the map when hosts change. A boundary that is not documented is a boundary that will eventually be violated by accident.

### 5.18 Detailed Scenario: A Shared Cookie Domain

An organization sets a session cookie with `Domain=example.test` so three applications share a login. A new subdomain is created for a customer demo and runs third-party scripts. Because the cookie is domain-scoped, those scripts can trigger requests that carry it. The team makes the session cookie host-only for each application and moves login to a dedicated identity domain with redirect-based flows. The demo host now receives no session cookie. The fix required a design change because the original scope assumption was wrong.

### 5.19 Detailed Scenario: A Third-Party Frame

A widget from `widget.example` is embedded on two news sites. Its Local Storage is partitioned by top-level site, so it sees a different value on each. The team accepts this and keys its state by top-level site. Had they assumed shared storage, the widget would appear logged out whenever the user visited a different publisher. The scenario shows why embedded components must treat each host as a separate installation.

### 5.20 Review cadence

Re-run the boundary test after adding a host, changing a cookie domain, or upgrading a browser. The result is a small table that any engineer can read. Keep it in the architecture documentation so a new team member can see which hosts share cookies and which share storage. A boundary that exists only in one person's memory will eventually be broken.

### 5.21 Closing note

Storage isolation is not a single rule but a set of overlapping boundaries. The skill is knowing which boundary applies to which mechanism and designing trust zones that respect them. A short diagram of the estate and a short table of boundaries prevent most of the mistakes in this note.

## 6. Common Mistakes and Misconceptions

Assuming same-site means same-origin is wrong. Subdomains share a site but not an origin.

Setting a domain cookie for a parent that hosts untrusted content exposes the cookie.

Expecting Local Storage to be shared across subdomains is wrong.

Assuming partitioning gives shared state across sites is wrong.

Treating isolation headers as a replacement for origin boundaries is wrong.

## 7. Summary

Storage boundaries differ: cookies use domain and path, Web Storage and IndexedDB use origin, and third-party storage is increasingly partitioned by top-level site. The mismatches matter for design. Use separate origins for strong trust separation, host-only cookies for sessions, and never place secrets in script-readable stores. The next note compares options for secure token storage.

## References

- [Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Site and origin](https://web.dev/articles/samesite-cookies-explained) — Google Web Fundamentals. Accessed 2026-11-26.
- [Cross-origin isolation](https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [HTML Living Standard: Web Storage](https://html.spec.whatwg.org/multipage/webstorage.html) — WHATWG. Accessed 2026-11-26.
- [OWASP HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
