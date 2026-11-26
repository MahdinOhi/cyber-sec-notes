---
title: Content Security Policy Report-Only Mode
aliases:
  - CSP Report Only
  - CSP-Report-Only
tags:
  - web-security
  - browser-security
  - content-security-policy
  - monitoring
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy Report-Only Mode

> [!info]+ Key idea
>
> Report-only mode tells the browser to evaluate a policy and send violation reports without blocking any resources. It lets a team observe the impact of a policy before enforcing it. Report-only is a rollout tool, not a permanent security control.

## 1. Introduction and Fundamentals

Enforcing a Content Security Policy on a live application is risky. A policy that is slightly too strict can block scripts, styles, fonts, or frames that the application needs. The page may look correct but lose functionality, such as form validation or analytics. A rushed fix often weakens the policy until everything works, which defeats the purpose.

Report-only mode solves this deployment problem. The server sends a `Content-Security-Policy-Report-Only` header containing a policy. The browser evaluates it exactly as it would an enforcing policy, but it does not block anything. Instead it generates violation reports and sends them to the configured endpoints. The team can see which resources would have been blocked and adjust the policy accordingly.

The header name is the only difference from enforcement.

```http
Content-Security-Policy-Report-Only: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'; report-uri /csp-report
```

Nothing in the value changes. The grammar, directives, source lists, and nonces are identical. Only the browser response to a violation differs: report instead of block and report.

Report-only mode is not a security boundary. If the only policy on a page is report-only, an injected script executes normally while a report is generated. The report may arrive too late to help the user whose browser just ran the script. Teams must eventually switch to an enforcing header.

A page can carry both a report-only policy and an enforcing policy at the same time. This is useful during rollout. The enforcing policy protects with known-good rules, while the report-only policy tests a stricter candidate. Because policies intersect, the enforcing policy and the monitoring policy are evaluated independently; each generates its own reports.

> [!important]+ Report-only is header only
>
> There is no meta element form for report-only mode. The policy must be delivered through the `Content-Security-Policy-Report-Only` HTTP response header. See `[[CSP-Delivery]]`.

## 2. Technical Internals

### 2.1 Evaluation Flow

```mermaid
flowchart TD
  SERVER["Server sends report-only header"] --> PARSE["Browser parses candidate policy"]
  PARSE --> LOAD["Page loads resources"]
  LOAD --> CHECK{"Resource violates policy?"}
  CHECK -->|"No"| NORMAL["Resource loads normally"]
  CHECK -->|"Yes"| REPORT["Browser creates violation report"]
  REPORT --> ENDPOINT["Report sent to configured endpoint"]
  NORMAL --> PAGE["Page renders"]
  ENDPOINT --> PAGE
```

The diagram shows the flow. The browser parses the candidate policy and checks every resource. A violation does not stop the resource. It produces a report that goes to the configured endpoint. The page renders as if no policy existed.

### 2.2 What a Violation Report Contains

A report is a JSON document delivered by a POST request. Typical fields include the document URI, the referrer, the violated directive, the effective directive, the blocked URI, the original policy, and in some cases the source file, line number, column number, and status code. These fields are described in `[[CSP-Reporting]]`.

The document URI is especially important because it identifies the page where the violation occurred. The blocked URI identifies the resource that would have been refused. The effective directive tells which rule was responsible. Together they let a team decide whether the violation is a legitimate resource that needs an exception or a genuine attack attempt.

### 2.3 Directives That Behave Differently

The `frame-ancestors` directive is not enforced in report-only mode, and no violation reports are generated for it in that mode. This is a documented specification behavior. A team cannot use report-only mode to discover framing violations; the enforcing header must be tested directly. The framing control is explained in `[[frame-ancestors]]`.

The `sandbox` directive also has special behavior. In report-only mode it does not impose restrictions. Its violations are not reported in the same way as fetch directives. Treat these exceptions explicitly in a rollout plan.

Reporting directives must be present in the report-only policy for reports to be produced. If the candidate policy has no `report-uri` or `report-to`, the browser evaluates it but has nowhere to send the result, making the exercise useless.

### 2.4 Dual Policy Evaluation

When both headers are present, the browser maintains two policies. Each is evaluated on its own terms. A resource that violates the report-only policy but satisfies the enforcing policy loads and generates a report. A resource that violates both is blocked and may generate two reports. Reports include the original policy string, so the team can tell which header triggered a report.

## 3. Security Analysis

Report-only mode reduces deployment risk, but it creates a specific danger: leaving a site in monitoring mode indefinitely. A monitored policy provides no protection. Security scanners may see a CSP header and report a pass even though the header is report-only. Verification must check the exact header name.

The second risk is report volume. A permissive candidate policy on a busy site can generate thousands of reports per minute. Without filtering, the reporting endpoint becomes a denial-of-service target against the team's own operations. Rate limiting, aggregation, and sampling are necessary. Sensitive values in URLs can also leak into reports, as discussed in `[[CSP-Reporting]]`.

A third consideration is detection value. Report-only violations are a useful source of security signal. An injected script that would have been blocked produces a report with an unexpected blocked URI. Teams can alert on these events even before enforcement. However, an attacker who knows the site is only monitoring can ignore the reports. The signal complements enforcement; it does not replace it.

Report-only mode does not protect against clickjacking because of the `frame-ancestors` exception. It does not test whether nonces are fresh, because it does not block stale ones. It does not validate that the reporting endpoint works under load. These gaps mean report-only is a simulation, not a full test.

The prerequisites for a useful rollout are a representative traffic sample, a functioning reporting endpoint, and a team ready to act on the findings. A low-traffic staging environment may miss rarely used features that only appear in production. Many teams therefore run report-only in production for a defined period.

There is also a human factor. A team that reviews only the enforcing header may miss that the candidate policy in the report-only header is much weaker than intended. Review both headers together and store them in the same configuration file. A report-only policy with `'unsafe-inline'` produces almost no reports, which can be mistaken for a clean bill of health.

## 4. Practical Implementation

### 4.1 Setting a Report-Only Header in Flask

```python
from flask import Flask

app = Flask(__name__)

@app.after_request
def add_policies(response):
    response.headers['Content-Security-Policy'] = (
        "default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'"
    )
    response.headers['Content-Security-Policy-Report-Only'] = (
        "default-src 'self'; script-src 'self' https://cdn.example.test; "
        "object-src 'none'; base-uri 'none'; report-uri /csp-report"
    )
    return response

@app.route('/')
def index():
    return '<h1>Lab</h1><script src="https://cdn.example.test/lib.js"></script>'
```

Purpose: run an enforcing baseline while testing a candidate that allows a new content delivery network. The enforcing header blocks any script not from the same origin. The report-only header permits the CDN in its model, so no report is generated for it. Dependencies: Flask. Expected result: the page's external script is blocked by the enforcing header. Verification: remove the enforcing header and reload; the script is now allowed but the candidate policy is still evaluated. Common error: assuming the two policies merge. They are evaluated separately.

### 4.2 A Minimal Report Collector

```javascript
const express = require('express');
const app = express();

app.use(express.json({ type: ['application/json', 'application/csp-report'] }));

app.post('/csp-report', (req, res) => {
  const report = req.body['csp-report'] || req.body;
  console.log(JSON.stringify({
    uri: report['document-uri'],
    directive: report['violated-directive'],
    blocked: report['blocked-uri']
  }));
  res.status(204).end();
});

app.listen(8001, '127.0.0.1');
```

Purpose: receive violation reports and log the most useful fields. `express.json` parses the request body, including the legacy `application/csp-report` content type. The route extracts the document URI, directive, and blocked URI. A 204 response tells the browser the report was accepted. Dependencies: Express. Expected output: one log line per violation. Verification: trigger a violation from a report-only page and watch the log. Common error: rejecting the report content type, which causes the browser to discard the report. No output is captured from a real deployment.

### 4.3 Inspecting Both Headers with curl

```bash
curl -sS -D - -o /dev/null http://127.0.0.1:8000/ | Select-String -Pattern 'Content-Security'
```

Purpose: confirm both the enforcing and report-only headers are present. Dependencies: PowerShell and curl. Expected output: two distinct header lines. Verification: if only one appears, a proxy may be stripping the other. Common error: using a single header with both policies separated by a comma, which creates two enforcing policies rather than one enforcing and one monitoring policy.

### 4.4 Observing a Report in Developer Tools

Load a page with a report-only policy and inject a resource that violates it. The Console tab shows a message describing the violation, often phrased as a warning rather than an error because nothing was blocked. The Network tab shows a POST to the reporting endpoint. This local observation confirms that evaluation and reporting occur without enforcement.

## 5. Advanced Topics

### 5.1 Operational Rollout Procedure

A mature rollout follows a fixed sequence. First, deploy a report-only policy that represents the final desired state. Second, collect reports for a period that covers the application's usage cycles, including batch jobs and less common pages. Third, classify each violation as legitimate or malicious. Fourth, update the policy or the application to remove legitimate violations. Fifth, keep the report-only header in place and add an enforcing header with the same content. Sixth, monitor for violations from the enforcing header. Seventh, remove the report-only header once the two agree.

Throughout, keep the policy in version control. A change to the candidate policy should go through review like any code change. This prevents a planner from quietly weakening the intended policy to silence reports.

### 5.2 Detecting Bypass Attempts During Monitoring

Reports from a report-only policy can reveal active attempts. Look for blocked URIs on hosts that the application never uses, document URIs on pages that do not normally generate violations, and source files that do not match the current build. Cluster by time and client address. A single unusual report may be noise; a burst suggests probing.

Correlate with other browser defense signals in `[[Browser-XSS-Defenses]]`. If an injection attempt is found, fix the underlying output encoding issue rather than only adjusting the policy. Report-only monitoring is a detection layer, not a patch.

### 5.3 Worked Example: A Safe Policy Change

A team wants to move `script-src` from `'self' 'unsafe-inline'` to a nonce-based policy. They deploy the stricter policy in report-only mode while keeping the permissive enforcing policy. Reports show that every inline script in the application is missing a nonce, plus one analytics snippet injected by a marketing tool.

The team adds nonce attributes to the application templates. The marketing snippet cannot be changed, so they move it into an externally hosted script loaded from a same-origin proxy and give that proxy a nonce-bearing script tag. After the changes, reports drop to near zero.

They then add an enforcing header with the nonce policy. Because the permissive header is removed at the same time, any remaining problem appears immediately. To reduce risk, they first apply the change to a single route and watch for an hour. The route is a settings page with moderate traffic and representative scripts. No functional regressions appear, so the change goes fleet-wide. The report-only header remains for a week and is removed after reports confirm agreement.

### 5.4 Report Triage in Practice

A reporting endpoint that works is only useful if someone reads the reports. A practical triage process starts with normalization. Different browsers produce slightly different field sets, so the collector should map them into a common record with document URI, blocked URI, effective directive, and timestamp. Normalization makes grouping possible.

The next step is deduplication. One page load can produce many violations for the same resource. Group by the tuple of document URI, blocked URI, and directive, and count occurrences. A single legitimate violation repeated across thousands of sessions is one issue, not thousands. A single malicious violation from one session is a potential incident.

Classification follows. A blocked URI matching a domain that appears in the application's asset inventory is likely a legitimate resource that the policy forgot. A blocked URI on an unknown domain, especially with `inline` or `eval` as the source, deserves investigation. Reports whose document URI points to a page that should not contain script at all are high priority.

Escalation rules should be written in advance. Define who receives alerts, what volume constitutes an incident, and how to reach the on-call engineer. Without these rules, reports accumulate in a log that nobody reads. Record each resolved finding with its root cause and the change that fixed it, so future reports can be compared against a known baseline.

### 5.5 Trade-offs

Report-only mode trades protection for information. It is indispensable during migration but dangerous as a permanent state. It also cannot test framing controls, so those need a separate enforcing test. Finally, a report-only policy can be bypassed by code that changes behavior when it detects a violation, so reports from a hostile context must be treated as advisory rather than authoritative.

### 5.6 Report-Only Patterns by Architecture

Different deployments use report-only mode in different ways.

A small application with a single server can set both headers in one middleware block and use a local collector. The entire rollout is a configuration change in one repository. This is the simplest case and a good place to learn the workflow.

A large application behind a content delivery network often sets the report-only header at the edge and the enforcing header in the application. This separation lets the platform team test candidate policies without changing application code. The risk is that the two layers drift apart. Keep both definitions in the same version-controlled configuration and deploy them together.

An application with many routes may use report-only on a subset of routes first. Select routes that cover the main rendering paths: a page with inline scripts, a page with frames, a page that calls an API, and a page that serves downloads. If these pass, the rest of the site is likely to pass. A route that fails early gives a contained place to debug.

A single-page application has only one HTML document, so report-only evaluation is concentrated in that shell. The interesting violations come from resources the application fetches at runtime and scripts it creates dynamically. Test with a populated account and with realistic network conditions, because a logged-out shell exercises only a fraction of the code.

In every architecture, keep the monitoring period long enough to cover scheduled tasks and rarely used features. A two-week window is a common minimum. Short windows miss monthly workflows and admin pages.

### 5.7 Integrity of the Monitoring Process

A report-only rollout is only as good as the attention it receives. Assign a triage owner before enabling the header. Define a schedule for reviewing reports, even when the count is zero. A zero count can mean the policy is correct or that reporting is broken, so verify delivery with a synthetic violation.

Keep the report-only candidate and the enforcing baseline in the same version-controlled file. When one changes, require review of the other. This prevents the two from drifting into contradiction.

Document the end state before starting. Write down the conditions that must be met before the report-only header is removed: zero legitimate violations for a defined period, a passed enforcing test, and a signed-off change. Without a defined end state, monitoring tends to become permanent.

## 6. Common Mistakes and Misconceptions

Leaving a site in report-only mode forever is the most serious mistake. The header looks reassuring but blocks nothing.

Forgetting a reporting directive makes the mode pointless because no reports are produced.

Expecting `frame-ancestors` violations to appear in report-only reports is wrong. Test framing with an enforcing header.

Assuming two policies merge into one is wrong. They are evaluated separately and intersect only when both enforce.

Ignoring report volume can overwhelm the endpoint and the team. Aggregate and filter.

## 7. Summary

The `Content-Security-Policy-Report-Only` header evaluates a candidate policy, generates violation reports, and blocks nothing. It is the safe way to measure the impact of a policy before enforcement, and it can run alongside an enforcing header. It cannot test `frame-ancestors`, it requires a reporting endpoint, and it provides no protection by itself. A defined rollout procedure moves from monitoring to enforcement and finally removes the report-only header. The next note describes the reporting pipeline in detail.

## References

- [Content Security Policy Level 3: report-only](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [Content-Security-Policy-Report-Only header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy-Report-Only) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Strict CSP](https://web.dev/articles/strict-csp) — Google Web Fundamentals. Accessed 2026-11-26.
