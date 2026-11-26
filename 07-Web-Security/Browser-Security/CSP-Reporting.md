---
title: Content Security Policy Reporting
aliases:
  - CSP Reporting
  - CSP violation reports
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

# Content Security Policy Reporting

> [!info]+ Key idea
>
> CSP reporting sends structured violation notices from the browser to a server endpoint. Reports reveal blocked resources, the responsible directive, and the page where the violation happened. They are essential for rollout and for detecting attempted injections.

## 1. Introduction and Fundamentals

A policy without feedback is hard to maintain. When the browser blocks a resource, the user sees a broken page and the developer sees nothing. Reporting closes that loop. A reporting directive tells the browser where to send a JSON document describing each violation. The document identifies what was blocked, which rule blocked it, and where it happened.

Reporting serves two purposes. During deployment it shows which legitimate resources a candidate policy would break, which is the basis of report-only rollout described in `[[CSP-Report-Only]]`. In production it acts as a security signal: a script blocked from an unexpected host may be an injection attempt.

Two mechanisms have existed. The older `report-uri` directive names one or more URLs and sends a POST directly for each violation. The newer `report-to` directive references a group defined by a separate header that describes endpoints and a reporting budget. `report-uri` is deprecated but widely supported. `report-to` is more capable but support varies. Many policies include both for coverage.

```http
Reporting-Endpoints: csp-endpoint="https://app.example.test/reports"
Content-Security-Policy: default-src 'self'; script-src 'self'; report-uri /csp-legacy; report-to csp-endpoint
```

The `Reporting-Endpoints` header defines a named endpoint. The `report-to` directive uses that name. The `report-uri` directive gives a legacy endpoint as a fallback.

> [!important]+ Reports are untrusted input
>
> A reporting endpoint accepts data from browsers that may be compromised or spoofed. Treat every field as untrusted. Never use a reported URL to trigger an outbound request or to make an authorization decision.

## 2. Technical Internals

### 2.1 Report Structure

A legacy report is a JSON object wrapped in a `csp-report` key. A representative example follows. The values are illustrative and not captured from a real system.

```json
{
  "csp-report": {
    "document-uri": "https://app.example.test/settings",
    "referrer": "https://app.example.test/",
    "violated-directive": "script-src 'self'",
    "effective-directive": "script-src",
    "original-policy": "default-src 'self'; script-src 'self'; report-uri /csp-legacy",
    "blocked-uri": "https://unknown.example/x.js",
    "status-code": 200
  }
}
```

Each field has a purpose. `document-uri` identifies the page. `referrer` shows how the user arrived. `violated-directive` echoes the directive text that was violated. `effective-directive` names the directive actually enforced, which can differ when fallback occurs. `original-policy` preserves the full policy string. `blocked-uri` identifies the denied resource. `status-code` records the response status of the protected document.

For inline violations the blocked URI may be `inline`, and for `eval` it may be `eval`. Some browsers add `source-file`, `line-number`, and `column-number`, which pinpoint the offending code. These fields are valuable for debugging but are not guaranteed.

### 2.2 Delivery Mechanisms

```mermaid
flowchart TD
  VIOL["Browser detects a violation"] --> FORMAT["Browser builds a JSON report"]
  FORMAT --> MODE{"report-uri or report-to?"}
  MODE -->|"report-uri"| POST["Direct POST to the named URL"]
  MODE -->|"report-to"| QUEUE["Browser queues report in reporting group"]
  QUEUE --> BATCH["Browser sends batched reports"]
  POST --> SERVER["Reporting endpoint"]
  BATCH --> SERVER
  SERVER --> STORE["Store, normalize, and analyze"]
```

The diagram shows both paths. `report-uri` sends one POST per violation. `report-to` places reports in a queue associated with a group and sends batches. Batching reduces connection overhead and lets the browser apply a reporting budget.

The `Reporting-Endpoints` header must use HTTPS in most browsers. The endpoint must accept POST requests with a JSON content type. A 2xx response tells the browser the report was delivered. Non-2xx responses cause retries under the newer mechanism, which can amplify load if the endpoint is broken.

### 2.3 ReportingObserver

The ReportingObserver application programming interface (API, a set of programming interfaces provided by the browser) lets JavaScript inside the page observe reports without a server endpoint. It is useful for debugging and for client-side telemetry.

```javascript
const observer = new ReportingObserver((reports) => {
  for (const report of reports) {
    console.log(report.type, report.url, report.body);
  }
}, { types: ['csp-violation'], buffered: true });

observer.observe();
```

Purpose: capture buffered CSP violation reports in the browser console. `types` filters for CSP violations. `buffered: true` includes reports generated before the observer started. Dependencies: a browser that implements ReportingObserver. Expected output: console entries for each violation. Verification: trigger a local violation and watch the console. Common error: expecting the observer to send reports anywhere; it only observes them locally.

### 2.4 Privacy and Data Handling

Reports can contain full document URLs, including query strings. If an application places session tokens or personal data in URLs, those values are copied into reports and stored on the reporting server. That expands the set of systems holding sensitive data. Avoid tokens in URLs, or strip query parameters in the collector before storage.

## 3. Security Analysis

Reporting is informational, not preventive. An attacker who injects a script that violates the policy causes a report but the injected script is still blocked under an enforcing policy. Under report-only mode the script runs and a report is generated, which may arrive after the damage is done. Reporting never replaces enforcement.

The reliability of reporting is limited. Browsers may drop reports under load, delay them, or omit fields. A reporting system must tolerate missing data. The newer mechanism includes a budget to limit report volume, which means not every violation is delivered. Treat reports as a sample, not a complete audit log.

The endpoint itself becomes an attack surface. Because reports contain attacker-influenced strings, a collector that renders them in an administrative interface can create a stored cross-site scripting vulnerability. Escape all fields before display. A collector that follows reported URLs can become a server-side request forgery vector. Never fetch a `blocked-uri`.

Report flooding is a practical denial-of-service risk. An attacker who can cause many violations can fill the endpoint's storage and queue. Apply rate limits per client and per document, cap the size of stored fields, and set a retention period. These controls belong at the trust boundary described in `[[CSP-Delivery]]`.

Reports are useful for detection. Alert on blocked URIs from hosts outside the asset inventory, on `inline` or `eval` sources on pages that should not use them, and on bursts from a single client. Combine these signals with application logs and the browser defenses in `[[Browser-XSS-Defenses]]`.

## 4. Practical Implementation

### 4.1 Defining a Reporting Endpoint Header

```http
Reporting-Endpoints: default="https://app.example.test/report-default", csp="https://app.example.test/report-csp"
Content-Security-Policy: default-src 'self'; script-src 'self'; report-to csp
```

Purpose: define two named endpoints and select one for CSP reports. The `Reporting-Endpoints` header carries comma-separated name and URL pairs inside quotes. The `report-to` directive names the group. Dependencies: HTTPS and a browser that supports the header. Verification: trigger a violation and observe a POST to the selected URL. Common error: a mismatch between the group name in the header and the directive, which drops reports.

### 4.2 Collecting Reports with Flask

```python
from flask import Flask, request, jsonify
from datetime import datetime, timezone

app = Flask(__name__)

@app.post('/csp-legacy')
def collect():
    payload = request.get_json(silent=True) or {}
    report = payload.get('csp-report', {})
    record = {
        'time': datetime.now(timezone.utc).isoformat(),
        'document': str(report.get('document-uri', ''))[:500],
        'directive': str(report.get('effective-directive', ''))[:120],
        'blocked': str(report.get('blocked-uri', ''))[:500]
    }
    app.logger.warning('csp_violation %s', record)
    return '', 204
```

Purpose: accept legacy reports and log a bounded set of fields. `get_json(silent=True)` avoids an exception on malformed input. Slicing with `[:500]` limits field length to prevent storage exhaustion. The 204 response acknowledges delivery. Dependencies: Flask. Expected output: one log line per report. Verification: send a test POST with a small JSON body. Common error: trusting the `document-uri` value for any downstream action. No output is captured from a real deployment.

### 4.3 Sending a Test Report with curl

```bash
curl -X POST http://127.0.0.1:8000/csp-legacy -H 'Content-Type: application/csp-report' --data '{"csp-report":{"document-uri":"http://127.0.0.1:8000/","effective-directive":"script-src","blocked-uri":"inline"}}'
```

Purpose: exercise the collector with a synthetic report. The content type matches the legacy format. The body is a small illustrative payload. Expected result: a 204 response and one log line. Verification: inspect the application log. Common error: a strict content type check that rejects `application/csp-report`. All values are local lab values.

### 4.4 Viewing Reports in Developer Tools

Open the Network tab and trigger a local violation. The POST to the reporting endpoint appears with a JSON body. The Console tab also shows the violation. Use these views during development to confirm the endpoint and payload before deploying a collector.

## 5. Advanced Topics

### 5.1 Normalization Across Browsers

Browsers differ in the fields they send and in how they name them. A practical collector normalizes into a fixed schema with a small set of fields: timestamp, document, directive, blocked source, source file, and line number. Missing fields become empty strings. Normalization allows reliable grouping and alerting.

### 5.2 Aggregation and Sampling

High-volume sites should aggregate before storage. Count violations by document, directive, and blocked source over a fixed window, and store the count with the first and last timestamps. Keep a small sample of full reports for debugging. This reduces storage while preserving the signal. Sampling must be deterministic enough that a rare malicious violation is not silently discarded.

### 5.3 Alerting Rules

Define alerts for conditions that indicate a change in posture. A new blocked host that was never seen before is one. A spike in `inline` violations on a page that previously had none is another. A report from a page that should have no scripts is high priority. Avoid alerting on absolute volume alone, because marketing campaigns and deployments change legitimate traffic.

### 5.4 Operational Deployment by Architecture

A single-server application can write reports to a local file and rotate logs. This is enough for a lab or a small site. A larger deployment should send reports to a central logging service with retention and access control. A multi-team organization benefits from routing reports by document path to the team that owns that path.

When reports are processed at the edge, keep the processing logic small. A worker that only validates, rate limits, and forwards is easier to secure than one that parses and stores. Central systems can do the deeper analysis.

An application that uses both `report-uri` and `report-to` will receive duplicate reports. Deduplicate on a hash of the normalized fields within a short time window. Without this step, metrics double-count.

### 5.5 Incident Response Using Reports

When a report suggests an injection attempt, the response should follow a defined path. Preserve the original report with its timestamp. Identify the page and the blocked source. Check application logs for requests that supplied the injected content. Fix the output encoding or DOM handling bug that allowed the injection, as described in `[[Browser-XSS-Defenses]]`. Keep the CSP rule as a backstop rather than the fix.

### 5.6 Worked Example: Finding a Broken Resource

A team deploys a report-only policy and sees a steady stream of violations whose effective directive is `style-src` and whose blocked URI is a content delivery network host. The document URI points to the checkout page. Investigation shows that a third-party styling widget was added in a recent release and loads a stylesheet from a host the policy does not allow. The team either adds the host narrowly to `style-src` or self-hosts the stylesheet. Reports drop to zero. Because this was found in report-only mode, no checkout functionality was interrupted.

### 5.7 Detailed Scenario: From Report to Root Cause

Consider a site whose report-only policy uses `script-src 'self'`. Over two days the collector receives a small number of reports with a blocked URI of `inline` on a product page. The reports include line numbers that point to a template file. The team opens the rendered page and finds a product description field that is inserted into an inline script block as a JSON-like object. A product description containing a quotation mark breaks out of the string and creates executable script.

The report is a symptom. The root cause is server-side: a value from the database is placed into a script context without encoding appropriate for that context. The fix is to serialize the data safely, for example by emitting JSON with a function that escapes characters correctly, or by moving the data into a `data-` attribute and reading it from an external script. Adding the inline script's hash to the policy would hide the symptom while leaving the injection possible.

The team also reviews similar templates across the codebase, because the same pattern is likely repeated. They add a lint rule that flags inline script blocks containing server-side template expressions. They keep the CSP report alert in place for a month to confirm no further occurrences.

This scenario illustrates the right relationship between reporting and secure coding. The report identifies where to look. The engineer fixes the data flow. The policy remains a backstop for future mistakes.

### 5.8 Sizing and Protecting the Collector

Estimate report volume before choosing storage. A large site can produce millions of violations a day during a bad rollout. Compute a rough upper bound from page views times the average number of blocked resources per page, then multiply by a safety factor. Size the queue and retention accordingly.

Protect the collector with three controls. First, authenticate or at least rate limit incoming requests so a single client cannot flood it. Second, bound the length of every string field before storage. Third, isolate the reporting database from application databases so a problem in one does not affect the other.

Place the collector behind the same transport security as the application. Reports travel over HTTPS because browsers require it for the newer mechanism and because the payload contains URLs that should not be readable in transit.

### 5.9 A Reporting Playbook for Teams

A short playbook keeps reporting useful over time.

1. Define the policy source of truth in version control.
2. Deploy every change first in report-only mode with both reporting directives present.
3. Verify the endpoint by sending a synthetic report with curl before relying on real reports.
4. Collect for at least one full usage cycle, including weekends and batch windows.
5. Normalize and deduplicate before counting.
6. Classify each recurring violation as legitimate, misconfiguration, or suspected attack.
7. Fix legitimate violations in the application or adjust the policy narrowly.
8. Add an enforcing header with the same content once recurring violations reach zero.
9. Keep both headers for a defined observation window, then remove the report-only header.
10. Retain alert rules for new blocked hosts and inline sources indefinitely.

Each step has an owner. The application team owns application fixes. The platform team owns header delivery and the collector. A security engineer owns the alert rules and triage of suspected attacks. Without named owners, reports accumulate without action.

Review the playbook quarterly. Browser behavior changes, new reporting fields appear, and applications add new resource types. A review that compares the current reports with the baseline catches drift before it becomes a security gap.

### 5.10 Data Retention and Access Control

Decide how long reports are kept and who can read them. Thirty days is a common starting point for operational triage, with longer retention for incidents under investigation. Reports contain document URLs and sometimes source file paths, which can reveal internal structure. Restrict access to the security and platform teams and audit access to the store.

If the collector writes to a log aggregation system, apply the same access controls there. A report visible to a broad audience can expose an internal endpoint name or a query value. Strip query strings before storage when possible.

### 5.11 Validation Checklist

Verify that the reporting endpoint accepts the content type browsers use. Send a synthetic report with curl. Confirm that a real violation generates a POST. Check that both `report-uri` and `report-to` are present when both are intended. Confirm that field lengths are bounded and that the store is not growing without limit. Finally, confirm that someone reviews the reports. A collector with no reader provides no value.

## 6. Common Mistakes and Misconceptions

Treating reports as proof that an attack was stopped is wrong. Reports only describe a policy evaluation.

Forgetting to escape report fields in an administrative interface creates a stored cross-site scripting risk.

Following reported URLs from the collector creates a server-side request forgery risk. Never do it.

Ignoring deduplication inflates metrics when both reporting mechanisms are configured.

Storing full document URLs without a policy can expose sensitive query values. Strip them when possible.

## 7. Summary

CSP reporting delivers JSON violation notices to a configured endpoint through `report-uri` or `report-to`. Reports identify the document, directive, and blocked resource, and they support both rollout and detection. They are untrusted, incomplete, and can leak URL data, so collectors must validate, bound, and protect them. Normalization, aggregation, and alerting turn raw reports into a usable signal. The next note describes common bypass concepts that reporting and strict policies help address.

## References

- [Content Security Policy Level 3: reporting](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [report-uri directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/report-uri) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [ReportingObserver](https://developer.mozilla.org/en-US/docs/Web/API/ReportingObserver) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Reporting-Endpoints header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Reporting-Endpoints) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
