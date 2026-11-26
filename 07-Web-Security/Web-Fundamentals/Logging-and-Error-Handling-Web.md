---
title: Logging and Error Handling on the Web
aliases:
  - Web Logging and Error Handling
  - Application Logging Architecture
tags:
  - web-security
  - web-fundamentals
  - architecture
  - logging
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Logging and Error Handling on the Web

> [!info]+ Key idea
>
> Logging records what an application did, and error handling decides what happens when something goes wrong. Security logging captures decisions and anomalies without exposing secrets. Safe error handling tells the user enough to act while keeping internal details out of the response.

## 1. Introduction and Fundamentals

When an application runs, it makes many decisions: a user logged in, a token was rejected, a file was uploaded, a query failed. A log is a durable record of such events. Logs support debugging, incident response, compliance, and detection of attacks.

Error handling is the behavior when an operation fails. A request may fail because of bad input, missing permission, or an internal fault. The application must choose a response and decide what to record. A good response is clear to the user and uninformative to an attacker. Good records give defenders enough context to investigate.

The two topics belong together because the same event produces both a log entry and a response. A mistake can leak details through the response or omit the event from logs entirely. Both outcomes are common in real applications.

Key terms include event (something that happened), log level (a severity label such as INFO or ERROR), correlation identifier (a value that ties related logs together), log injection (inserting forged lines into a log), and alerting (notifying defenders when a pattern appears).

## 2. Logging Architecture

The following diagram shows how logs move from an application to defenders.

```mermaid
flowchart TD
  A["Application code emits event"] --> B["Local log file or stdout"]
  B --> C["Collection agent"]
  C --> D["Central log store"]
  D --> E["Search and alerting"]
  E --> F["Defender investigation"]
  A --> G["Response returned to user"]
```

In the diagram, application code emits events to a local sink. A collection agent forwards them to a central store where defenders search and alert. The same code also produces a response to the user. The two outputs must follow different rules: logs may contain internal detail, while responses must not.

### 2.1 What to Log

Log security-relevant events: authentication successes and failures, authorization decisions, privilege changes, password resets, file uploads, configuration changes, and errors. Include a timestamp, a correlation identifier, the source address, the authenticated identity, the action, the resource, and the outcome.

Do not log passwords, session identifiers, tokens, full request bodies, or sensitive personal data. If such data must be referenced, log a hash or a masking prefix. A log that contains secrets becomes a second target for attackers.

### 2.2 Log Levels

Levels such as DEBUG, INFO, WARNING, ERROR, and CRITICAL let operators filter noise. Production systems usually record INFO and above. DEBUG output often contains sensitive details and should not be enabled in production.

### 2.3 Error Responses

An error response should have an appropriate status code and a generic message. A 400 means bad input. A 401 means unauthenticated. A 403 means forbidden. A 404 means not found. A 500 means an internal failure. The body should not include stack traces, database errors, file paths, or library versions.

### 2.4 Correlation Identifiers

A correlation identifier is generated at the start of a request and included in every log line produced by that request. It may also be returned in a response header so a user can quote it in a support request. This ties distributed logs together without exposing internal state.

## 3. Technical Internals

### 3.1 Structured Logging

Structured logs emit key-value fields rather than free text. JSON lines are common. Structured data is easier to search and harder to forge through log injection, because a newline in a value is escaped.

### 3.2 Log Injection

If an application writes untrusted text into a log without escaping, an attacker can embed a newline and a fake log line. This can hide activity or mislead investigators. Structured logging and escaping control characters prevent it.

### 3.3 Centralized Storage

A central log store keeps records even when an application host is compromised. Logs should be append-only where possible and access-controlled. Retention must balance investigation needs against privacy and storage cost.

### 3.4 Alerting

Alerts trigger on patterns such as many failed logins, a spike in 500 responses, or an authorization denial on a sensitive endpoint. Good alerts are specific enough to be actionable and tested regularly. Alert fatigue occurs when too many low-value alerts train defenders to ignore them.

## 4. Security Analysis

### 4.1 Threat Model

The attacker may try to hide activity by injecting fake log lines, may read logs if access is weak, or may cause verbose errors that reveal internals. They may also generate a flood of events to overwhelm storage and hide a real action.

### 4.2 Root Causes

Information disclosure through errors comes from frameworks that show stack traces in production, or from handlers that echo exception text. Missing logs come from code paths that swallow exceptions silently. Forged logs come from string concatenation with untrusted values.

### 4.3 Detection and Prevention

Detection includes reviewing logs for anomalies and testing that errors are generic. Prevention uses structured logging, explicit error handlers, secret filtering, centralized storage, and tested alerts.

## 5. Practical Implementation

### 5.1 Django Logging Configuration

```python
LOGGING = {
    "version": 1,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "loggers": {
        "security": {
            "handlers": ["console"],
            "level": "INFO",
            "propagate": False,
        }
    },
}
```

Purpose: define a dedicated security logger. A separate logger lets operators route security events differently from general output. `propagate: False` prevents duplicate records. Dependencies: Django and Python logging. Expected behavior: security events appear on the console. Security implication: logs must be shipped to a protected store in production, not left on the application host.

```python
import logging
logger = logging.getLogger("security")
logger.info("login_failed user=%s source=%s", user_id, request.META["REMOTE_ADDR"])
```

Purpose: emit a structured security event without including the password. The `%s` placeholders are filled by the logging library. Dependencies: the configured logger. Expected behavior: one line per failed login. Common error: logging the full request object, which may include secrets. Verification: trigger a failed login and inspect the line.

### 5.2 Express.js Error Handler

```javascript
app.use((err, req, res, next) => {
  console.error(JSON.stringify({
    event: "request_error",
    id: req.requestId,
    path: req.path,
    message: err.message
  }));
  res.status(500).json({ error: "internal server error", id: req.requestId });
});
```

Purpose: record detail internally and return a generic response. `JSON.stringify` produces structured output. The response includes only a generic message and the correlation identifier. Dependencies: Express.js. Expected behavior: clients never see a stack trace. Security implication: internal logs may contain sensitive context and need restricted access. Common error: returning `err.message` to the client. Verification: trigger an error and compare log and response.

### 5.3 Escaping Log Values

```python
import json

value = "user\nFAKE admin login"
print(json.dumps({"event": "input_rejected", "value": value}))
```

Purpose: show that JSON encoding turns embedded newlines into escape sequences. A forged log line cannot appear because the newline is represented as `\n` inside the string. Dependencies: Python 3. Expected output is one line. Security implication: structured logging defeats simple log injection. Verification: attempt to inject a newline and confirm the output stays single-line.

### 5.4 Vulnerable and Secure Error Settings

The vulnerable Django setting exposes details.

```python
DEBUG = True
```

The secure production setting hides them.

```python
DEBUG = False
```

Purpose: show the most important error-handling switch. With `DEBUG = True`, Django returns detailed traceback pages. With `DEBUG = False`, it returns generic error pages. Dependencies: Django. Security implication: never deploy with debug enabled. Verification: trigger an error in staging and confirm no traceback is returned.

## 6. Advanced Topics

### 6.1 Correlation Across Services

In a microservices architecture, one user action may pass through many services. A correlation identifier propagated in headers ties their logs together. Without it, reconstruction is slow and error-prone.

### 6.2 Audit Logs versus Application Logs

An audit log records security decisions in a form suitable for compliance, often append-only and with stronger integrity. Application logs are broader and noisier. Keeping the two separate makes investigations faster.

### 6.3 Privacy Considerations

Logs may contain personal data such as IP addresses. Privacy rules may require masking or short retention. A balance is possible by storing a truncated address that still supports coarse analysis.

## 7. Common Mistakes and Misconceptions

Logging everything including secrets creates a new breach target.

Showing stack traces in production reveals the technology stack and file paths.

Swallowing exceptions without logging hides attacks and bugs.

Writing raw untrusted strings into logs allows forgery.

Alerting on every failed login creates noise; thresholds and context matter.

## 8. Worked Example: Reviewing an Error Path

### 8.1 The Scenario

A form handler catches an exception and returns a message. The review checks what the user sees and what defenders record.

### 8.2 The Secure Handler

```python
try:
    process(form.cleaned_data)
except ValueError as exc:
    logger.warning("validation_failed id=%s reason=%s", request.request_id, str(exc))
    return JsonResponse({"error": "invalid input"}, status=400)
```

Purpose: log the reason internally and return a generic message. The exception text may be useful to defenders but should not be exposed. Dependencies: Django and logging configuration. Expected behavior: the user sees "invalid input" and the log records detail. Security implication: exception messages can reveal internal structure. Common error: sending `str(exc)` in the response. Verification: trigger the error and compare both outputs.

### 8.3 Review Checklist

- Does every security decision produce a log event?
- Are secrets excluded from logs?
- Are log values encoded to prevent forgery?
- Do error responses avoid internal details?
- Is a correlation identifier present?
- Are alerts tested and actionable?

> [!important+] A log that is never read has no value
>
> Build searches and alerts at the same time as logging, then test them with simulated events.

## 9. Worked Example: Building a Security Event Schema

### 9.1 A Standard Event Shape

A consistent schema makes logs searchable. Every security event should carry the same core fields plus event-specific data.

```json
{
  "timestamp": "2026-11-26T10:15:00Z",
  "event": "authentication_failure",
  "correlation_id": "7f3a9c",
  "source_ip": "192.0.2.10",
  "user_id": null,
  "resource": "/login",
  "outcome": "denied",
  "reason": "bad_password"
}
```

Purpose: show a compact security event. `timestamp` uses a standard format. `correlation_id` ties related events. `user_id` may be null when authentication failed. `reason` is useful internally but is not returned to the client. Dependencies: a JSON-capable log pipeline. Expected output is one JSON object per event. Security implication: a fixed schema prevents ad hoc fields that are hard to query. Verification: search the central store for all denial events in a time window.

### 9.2 Source IP Handling

The source address is often behind a proxy. Frameworks read it from a header such as `X-Forwarded-For`, which a client can forge unless the proxy overwrites it. Configure the application to trust only the known proxy and to use the rightmost untrusted value. Log both the observed address and the resolved address when they differ.

### 9.3 Alert Rules

Useful alerts are tied to specific behavior. The table gives examples.

| Pattern | Signal | Response |
|---|---|---|
| More than ten failed logins per account in five minutes | Credential attack | Rate limit and investigate |
| Many 403 responses from one source | Authorization probing | Block and review |
| Any 500 spike | Possible exploit or bug | Page on-call engineer |
| Role change by a non-admin | Privilege escalation | Immediate investigation |
| Upload rejected repeatedly | Scanning activity | Review source and files |

Each rule needs a threshold, a window, and an owner. Rules should be tested by generating the pattern in a lab and confirming the alert arrives. Untested alerts are unreliable.

### 9.4 Retention and Integrity

Retention depends on legal and operational needs. A common approach keeps hot logs for weeks and archived logs for months. Logs should be shipped off the application host promptly so an attacker who gains access cannot erase them. Append-only storage and restricted delete permissions protect integrity.

### 9.5 Error Taxonomy

Classify errors so responses stay consistent. Client errors in the 400 range describe a problem the caller can fix. Server errors in the 500 range describe internal failures. Never expose the exception message for a 500. For 400 errors, give a clear but minimal reason such as "invalid email format" rather than echoing the raw value.

### 9.6 Testing the Pipeline

Write a test that triggers each event type and asserts that a log line appears with the required fields. Another test asserts that a password never appears in any log line. These tests catch regressions when a developer adds a new handler or changes the logger.

> [!note+] Logs are part of the product
>
> Treat the logging schema as an interface. Changing a field name can break alerts and dashboards, so version changes deliberately.

### 9.7 Incident Reconstruction

When an incident is suspected, start with the correlation identifier from a user report or alert. Search the central store for every event with that identifier. Then widen to the same user and source address across a longer window. The sequence often shows enumeration, failed logins, a successful login, and unauthorized access attempts in order.

If the attacker used several accounts, search for shared source addresses and timing patterns. Logs from the edge, the application, and the database should be joined by the same identifier. This is why propagating correlation identifiers matters; without them, reconstruction depends on imperfect timestamp matching.

### 9.8 Common Operational Errors

A frequent error is logging to standard output without shipping it off the host. When a container is replaced, its logs disappear. Another is enabling debug logging during an incident and forgetting to turn it off, which can expose sensitive values and fill storage. A third is rotating log files without updating the collection agent, leaving gaps.

Regular audits should sample log lines and check them against the schema. A field that is missing or a value that contains a secret is a defect to fix, not a minor formatting issue.

Periodic drills that ask an analyst to reconstruct a simulated incident are the best proof that the logging design works in practice.

Every new handler should be checked against the event schema, because a forgotten log entry is only discovered during an investigation. That is too late to fix the missing data.

## 10. Summary

Logging records security decisions and errors; error handling controls what users see. Log security events without secrets, use structured encoding to prevent injection, and centralize storage. Return generic error messages with appropriate status codes and a correlation identifier. Django and Express.js examples show both sides. Tested alerts turn records into detection.

## References

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django logging documentation](https://docs.djangoproject.com/en/5.2/topics/logging/) — Django Software Foundation. Accessed 2026-11-26.
- [Express.js error handling documentation](https://expressjs.com/en/guide/error-handling.html) — Express.js. Accessed 2026-11-26.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. 2006. Accessed 2026-11-26.
