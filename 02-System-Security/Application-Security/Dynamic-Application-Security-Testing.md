---
title: Dynamic Application Security Testing
aliases:
  - DAST
  - Black-Box Web Testing
tags:
  - system-security
  - application-security
  - dast
  - testing
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Dynamic Application Security Testing

> [!info]+ Key idea
>
> Dynamic application security testing (DAST) attacks a running application from the outside, with no access to its source code, to find flaws that only appear at runtime. It is a black-box technique that sees the application as an attacker does, which makes its findings highly relevant, but it depends on crawling coverage and authenticated access and cannot point to the exact line responsible.

> [!warning]+ Authorized-lab scope
>
> DAST tools send hostile-looking requests. Only point them at applications you own or are explicitly authorised to test. Use an intentionally vulnerable application on a host-only virtual network, such as a local container, and take a snapshot first. Never scan public IP addresses or systems you do not control.

## What makes DAST different

Static analysis, described in [[Static-Application-Security-Testing]], reads code. DAST runs the application and interacts with it through its normal interface, usually HTTP. This black-box viewpoint has three consequences.

- Findings are grounded in real behaviour. If a tool gets a SQL error response from a crafted parameter, the flaw is reachable in the deployed configuration, not just theoretically possible in code.

- The tool sees the assembled system: web server, framework, runtime, reverse proxy, and configuration. A misconfiguration that exists only in deployment is visible to DAST and invisible to source scanning.

- The tool cannot see inside. It reports symptoms, not causes. A developer still has to locate the code responsible.

DAST fits the testing phase of [[Secure-Software-Development-Lifecycle]] and is one input to the broader practice in [[Application-Security-Testing]]. The OWASP Web Security Testing Guide describes the manual equivalent; DAST automates part of it.

## DAST architecture

A DAST tool has a similar shape regardless of product.

```mermaid
flowchart LR
    C["Crawler / Spider"] -->|"discovered URLs and forms"| Q["Attack Queue"]
    Q --> A["Attack Engine"]
    A -->|"crafted HTTP requests"| P["Proxy / Request Sender"]
    P --> T[("Target Application in Lab")]
    T -->|"responses"| R["Response Analyser"]
    R -->|"evidence of flaw"| F["Findings Report"]
    R -->|"new links found"| C
    AUTH["Authentication Module"] -->|"session cookies / tokens"| P
    CFG["Scan Policy and Scope"] --> A
```

The components:

- The crawler (or spider) starts from seed URLs and follows links, form submissions, scripts, and sitemaps to discover the attack surface. Its output feeds the attack queue.
- The attack engine applies a catalogue of tests, such as injecting SQL metacharacters, script tags, path traversal sequences, or long strings into each parameter.
- The proxy or request sender delivers requests with correct headers and, when configured, an authenticated session.
- The response analyser looks for evidence: database error text, reflected input without encoding, changed content, unusual status codes, timing differences.
- The findings report groups evidence by vulnerability class and location.
- The authentication module logs in and maintains session state so protected areas can be scanned.
- The scan policy defines scope, allowed hosts, request rate, and which tests to run.

The loop from response analyser back to crawler matters: a response may reveal new links, so discovery continues during the scan. A thorough scan is therefore an iterative process, not a single pass.

## Crawling and coverage

Crawling quality determines scan quality. If the crawler never reaches a page, that page is never tested.

Common coverage problems:

- Single-page applications that build navigation in JavaScript may not expose links in raw HTML. Modern tools execute JavaScript to address this, but coverage is still imperfect.
- Forms requiring specific inputs, such as a valid date or a value from a list, may be skipped or submitted with invalid data.
- Multi-step flows, such as add-to-cart then checkout, require recorded sequences to reach.
- Administrative interfaces and API endpoints may not be linked from public pages.
- Rate limits and anti-automation controls can cause the crawler to be blocked, producing incomplete results and noisy errors.

To improve coverage in a lab: provide the tool with a list of known routes, supply a recorded login sequence, include an API definition if available, and review the sitemap the tool built to spot missing areas. A scan report should always state what was and was not covered.

## Authenticated versus unauthenticated scans

An unauthenticated scan explores what an anonymous visitor sees. It is quick and safe to run early, but most interesting functionality sits behind login, so it finds relatively little.

An authenticated scan supplies credentials or a session token and can reach user and administrator features. This is where the high-value flaws usually live: access control, injection in forms, and unsafe administrative operations. Trade-offs:

- Credentials must be dummy lab values, stored only in the tool's configuration for the test and removed afterwards.
- The scan can change state: create records, send messages, or modify settings. Use a disposable test account and a reset-able application snapshot.
- Aggressive tests can lock accounts through repeated failed logins. Configure the tool to avoid lockout or use a dedicated account with lockout disabled in the lab only.
- A tool that authenticates as a low-privilege user cannot see administrator-only flaws; a separate scan with a privileged test account is needed for full coverage.

> [!important]+ Authorisation still matters
>
> An authenticated DAST scan checks what the application returns to a legitimate session. It does not automatically test whether user A can read user B's data. Cross-account access control usually needs a manual or scripted test from the OWASP WSTG, which is why DAST is only one layer.

## OWASP ZAP concepts

The OWASP Zed Attack Proxy (ZAP) is a free, open-source DAST tool maintained by OWASP. It can act as an intercepting proxy, a scanner, and a fuzzer. Learning it teaches the concepts without licence cost.

Core concepts:

- Proxy model: ZAP sits between a browser and the target, so all requests pass through it. Acting as a man-in-the-middle in your own lab lets you inspect and modify traffic.
- Passive scanning: ZAP observes traffic passing through the proxy and flags issues without sending extra requests, such as missing security headers or cookies without `HttpOnly`. Passive scanning is safe and quiet.
- Active scanning: ZAP sends crafted requests to discovered parameters. This can be disruptive and must be limited to authorised targets.
- Spider and AJAX spider: the traditional spider follows links; the AJAX spider drives a browser to discover JavaScript-generated content.
- Contexts and scope: a context defines which URLs are in scope, which login URLs exist, and which session identifiers to recognise. Scope prevents accidental scanning of unrelated sites.
- Alerts: findings with a risk level, confidence, URL, parameter, and evidence, mappable to OWASP Top 10 categories.

A typical lab workflow: configure the browser to use ZAP as a proxy, browse the vulnerable app to build the site tree, mark the context, run the spider, run an authenticated active scan, then review alerts and export a report. Each alert should be validated manually before being treated as a real finding.

## Burp Suite concepts

Burp Suite is a commercial platform with a free community edition widely used for manual web testing. Its conceptual model is similar, which makes it useful to understand even if you use ZAP.

- Proxy: intercept and modify requests and responses in transit.
- Target: define scope and browse the site map.
- Scanner (professional edition): automated active and passive scanning similar to ZAP's.
- Intruder: automated request repetition with payloads, useful for testing parameter values in a controlled way.
- Repeater: manually resend and edit a single request, the fastest way to investigate a suspicious response.
- Decoder and Comparer: transform encodings and diff responses.

The difference in educational value is that Burp encourages deep manual investigation, while ZAP is often used for automated scanning. Both follow the same principle: understand the request, change one thing, observe the response. The OWASP WSTG is the procedural companion to either tool.

## Interpreting findings and limits

DAST findings need validation because tools infer from responses.

- A SQL error in a response is strong evidence of injection, but the tool may be unable to confirm data extraction; a human verifies safely in the lab.
- Reflected input in HTML may be harmless if it is encoded, or may be exploitable XSS if not; inspect the raw response.
- A missing header is a configuration finding, not necessarily a flaw in application logic.
- Timing-based findings are noisy on shared networks.

Limitations worth stating plainly:

- No source visibility, so no line-level guidance and difficulty with logic flaws such as broken authorisation or business-rule abuse.
- Coverage depends on crawling and authentication; unseen pages are untested.
- Some flaws, such as server-side deserialisation issues or second-order injection that appears in a different request, are hard to trigger from outside.
- Scans can be disruptive: form submissions create data, aggressive payloads can crash a fragile lab app, and rate limits can block the scan.
- A clean report means "no issues this tool found in the pages it reached," not "the application is secure."

## Integrating DAST into the lifecycle

Run DAST at several points with different goals:

- On a staging deployment before release, after functional tests confirm the build is stable.
- Periodically in production only against a dedicated test account and only with explicit authorisation, preferably on a mirror of production rather than the live service.
- After significant changes to routing, authentication, or frameworks.
- Alongside manual testing from the WSTG for the logic that tools cannot judge.

Pipeline integration usually means starting the application in a clean environment, seeding test data, running the scan with a defined policy, and archiving the report. Threshold rules can fail a release on high-risk alerts, but only after a triage step removes false positives; otherwise teams learn to ignore the gate.

## Common mistakes

- Scanning an unauthorised target, even casually. This is the one mistake that must never happen.
- Treating the tool's risk rating as ground truth without manual validation.
- Running an aggressive scan against a production-like system without a snapshot or rollback.
- Forgetting authentication, then concluding the application is clean because the public pages look fine.
- Not defining scope, causing the tool to follow links to unrelated domains.
- Ignoring coverage reports, so missing areas are mistaken for safety.

## Verification in the lab

A concrete exercise: start an intentionally vulnerable application in a local container on a host-only network, take a snapshot, and confirm the IP is in a private range such as `192.168.56.0/24`. Configure ZAP with that address in scope, spider the site, run a passive scan, then an active scan with a conservative policy. Export the report. Pick one alert, such as reflected XSS or a SQL injection indicator, and validate it manually with a single crafted request in Repeater or a browser. Then fix the underlying code using [[Input-Validation]] and [[Output-Encoding]], rebuild, and re-scan to confirm the alert is gone. Record what the crawler covered so the conclusion is honest.

## Summary

DAST tests a running application from the outside, finding issues that are reachable in the deployed configuration. Its architecture combines a crawler, attack engine, request sender, response analyser, authentication module, and scope policy. Coverage depends on crawling and authenticated access, so multi-step flows and single-page apps need special handling. OWASP ZAP and Burp Suite teach the same core concepts of proxying, passive and active scanning, scope, and manual validation. Findings must be triaged because tools infer from responses and cannot see source or judge logic. Used in staging and combined with manual WSTG testing, DAST is a strong complement to SAST rather than a replacement.

## References

- [OWASP Web Security Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Zed Attack Proxy (ZAP) documentation](https://www.zaproxy.org/docs/) — OWASP, current. Accessed 2026-11-23.
- [PortSwigger: Burp Suite Documentation](https://portswigger.net/burp/documentation) — PortSwigger, current. Accessed 2026-11-23.
- [OWASP Top 10:2021](https://owasp.org/www-project-top-ten/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
