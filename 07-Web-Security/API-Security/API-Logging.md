---
title: API Logging
aliases:
  - REST API Logging
  - API Security Logging
tags:
  - web-security
  - api
  - logging
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Logging

> [!info]+ Key idea
>
> API logging records each request and the security decisions made for it. Good logs make abuse visible and support investigation. They must capture identity, endpoint, decision, and outcome without recording secrets. In the OWASP Top 10 2025, logging and alerting failures are A09 Security Logging and Alerting Failures.

## 1. Fundamentals: why APIs need logs

An API often has no visual interface. When something goes wrong, logs are the only record of what happened. Logs support incident investigation, detection of abuse, debugging, and compliance. Without them, an attacker can act for a long time without notice.

Security logging differs from application logging. An application log may record that a function ran. A security log records who called it, from where, with what identity, and what decision the server made. The decision is the important part. A denied authorization attempt is a signal. A successful request to a sensitive function is also a signal.

The OWASP Top 10 2025 places logging failures at A09 Security Logging and Alerting Failures. The note [[A09-2025-Security-Logging-and-Alerting-Failures]] explains the category. In the API Security Top 10 2023, related issues appear under API8 Security Misconfiguration and API9 Improper Inventory Management.

> [!note]+ Terminology
>
> A log entry is one structured record of an event. A correlation identifier ties entries from one request together. A trust boundary is a point where data crosses between security domains. Redaction removes sensitive values from logs. Alerting means generating a notification when a pattern indicates abuse. Structured logging writes fields in a machine-readable format such as JSON.

### 1.1 What to log

A useful API security log entry includes:

- A timestamp.
- A correlation or request identifier.
- The authenticated identity, if any.
- The endpoint path after normalising identifiers.
- The HTTP method.
- The source address from a trusted connection.
- The authentication result.
- The authorization decision.
- The status code and a short outcome code.
- The response time.
- A user agent or client identifier.

The note [[Logging-and-Error-Handling-Web]] in the web fundamentals chapter explains general logging architecture.

### 1.2 What not to log

Never log the following in plain text.

- Tokens, API keys, passwords, and secrets.
- Full request bodies containing personal data.
- Credit card numbers or national identifiers.
- Session identifiers.
- Internal stack traces returned to clients.

Redact these values before writing. If a field is needed for investigation, store a hash or the last few characters. The note [[API-Error-Handling]] explains how private detail is handled.

## 2. Architecture and technical internals

### 2.1 Logging at trust boundaries

```mermaid
flowchart TD
  A["Request arrives"] --> B["Generate correlation id"]
  B --> C["Log authentication result"]
  C --> D["Log authorization decision"]
  D --> E["Log validation outcome"]
  E --> F["Log handler outcome and duration"]
  F --> G["Send structured entry to log store"]
  G --> H["Alert rules evaluate patterns"]
```

The figure shows that logging happens at several decisions, not only at the end. A denied authorization attempt is logged at the moment of denial. A correlation identifier joins all entries for one request. A common error is to log only successful responses, which hides attacks.

### 2.2 Structured format

Structured logs are easier to query than plain text. JSON is a common choice.

```json
{
  "timestamp": "2026-11-26T10:15:30Z",
  "request_id": "a1b2c3",
  "identity": "user-42",
  "method": "GET",
  "path": "/orders/{id}",
  "source": "127.0.0.1",
  "auth": "verified",
  "authz": "denied",
  "status": 404,
  "duration_ms": 12
}
```

This entry records a denied request without exposing the object identifier in the path template. The values are illustrative. Never fabricate logs as evidence. A real deployment writes these fields to a central store. The note [[Distributed-Tracing]] explains how a trace identifier follows requests across services.

### 2.3 Normalising identifiers

Paths that contain object identifiers create high cardinality, which makes logs hard to aggregate. Replace the identifier with a template such as `/orders/{id}` before logging. Keep the actual identifier in a separate field only if it is needed for investigation and is not sensitive. This practice also helps detection rules that count requests per endpoint.

### 2.4 Alerting

Logging without alerting is of limited value. An alert rule looks for a pattern, such as many denied authorizations from one identity, a spike in 401 responses, or calls to administrative paths by ordinary users. The note [[API-Security-Automation]] explains how logging integrates with a broader programme.

## 3. Security analysis

### 3.1 Attack surface related to logging

Logging itself can create risk.

- Secrets written to logs become available to anyone with log access.
- Injection into log text can forge entries, covered in [[Log-Injection]].
- Unbounded logging can fill storage and deny service.
- Log files with weak permissions can be read by other users.
- Missing logs leave blind spots in the attack path.

An attacker may try to inject newline characters into a field to create a fake log entry. Structured logging with escaping prevents this. The note [[Log-Injection]] explains the attack.

### 3.2 Root causes

Logging failures come from four causes.

1. Security decisions are not logged.
2. Logs contain secrets or personal data.
3. Logs stay on individual servers and are not centralised.
4. Nobody defines alert rules, so abuse goes unnoticed.

The fixes are to log decisions, redact sensitive values, centralise storage, and define alerts.

> [!warning]+ Common mistake
>
> A frequent mistake is to log the entire `Authorization` header for debugging. This writes a valid token into a log file where many people can read it. Log only the scheme and a safe identifier such as a token hash prefix.

### 3.3 Impact

Without logs, a breach may be discovered late or never. With careless logs, a breach can be made worse because tokens in logs become a new source of credentials. Both failures are covered by A09 in the OWASP Top 10 2025.

### 3.4 Detection and prevention

Detection includes checking log coverage for every endpoint, scanning logs for secret patterns, and reviewing alert rules. Prevention follows these steps.

1. Log authentication and authorization decisions on every request.
2. Use structured fields and a correlation identifier.
3. Redact secrets and sensitive personal data.
4. Normalise paths to templates.
5. Centralise logs with restricted access.
6. Define alerts for abuse patterns.
7. Retain logs according to policy and protect integrity.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure logging in Express.js and the secure version

```javascript
// INSECURE: token logged and object id embedded in path
app.use((req, res, next) => {
  console.log(req.headers.authorization + ' ' + req.originalUrl);
  next();
});
```

This middleware writes a token and a full URL into the log. The secure version logs decisions and redacts secrets.

```javascript
// SECURE: structured decision logging with redaction
app.use((req, res, next) => {
  req.id = crypto.randomUUID();
  res.on('finish', () => {
    logger.info({
      request_id: req.id,
      identity: req.user ? req.user.id : null,
      method: req.method,
      path: normalisePath(req.route),
      status: res.status_code || res.statusCode,
      authz: res.locals.authz || 'not_applicable'
    });
  });
  next();
});
```

The handler sets `res.locals.authz` when it makes a decision. Logging happens on response finish with a correlation identifier. The path is normalised. No token appears. Install with `npm install express`. A common error is to log before authentication runs, so the identity field is always null.

### 4.2 FastAPI structured logging middleware

```python
import uuid
import time
import json
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware('http')
async def log_requests(request: Request, call_next):
    request_id = str(uuid.uuid4())
    start = time.monotonic()
    response = await call_next(request)
    duration = int((time.monotonic() - start) * 1000)
    entry = {
        'request_id': request_id,
        'method': request.method,
        'path': template_path(request),
        'status': response.status_code,
        'duration_ms': duration
    }
    logger.info(json.dumps(entry))
    response.headers['X-Request-ID'] = request_id
    return response
```

This middleware records a structured entry and returns the correlation identifier to the client. The `template_path` helper replaces object identifiers with placeholders. Bind the server to `127.0.0.1`. Illustrative log entry is a JSON object with the fields shown above. This output is not captured evidence.

### 4.3 Django REST Framework logging of denials

```python
class IsOwner(BasePermission):
    def has_object_permission(self, request, view, obj):
        allowed = obj.owner_id == request.user.id
        if not allowed:
            logger.warning('authz_denied user=%s object=%s view=%s',
                           request.user.id, obj.id, view.__class__.__name__)
        return allowed
```

This permission logs a denial with the user and object identifiers. Object identifiers here are internal and the log has restricted access. If identifiers are sensitive, log a hash instead. A common error is to log the full object, which may include private fields.

## 5. Advanced topics

### 5.1 Centralised logging and integrity

A central log store protects entries from deletion on a compromised server. Access controls limit who can read or change logs. Append-only storage helps preserve integrity. The note [[Distributed-Tracing]] explains how traces connect services.

### 5.2 Privacy and retention

Logs often contain personal data such as an Internet Protocol address. Privacy rules may require limited retention or pseudonymisation. Define a retention period and enforce it. Compliance frameworks are covered in another domain at `12-Security-Standards-and-Frameworks/`. Refer to that directory by path text rather than by an internal link.

### 5.3 Detection engineering

A detection rule should produce a clear action. A rule that fires constantly is ignored. Tune thresholds with baseline traffic. Useful signals include denied authorizations per identity, 401 rates, administrative paths from ordinary roles, and unusual response sizes. The note [[API-Traffic-Inspection]] explains lab inspection.

### 5.4 Research and current practice

OWASP Top 10 2025 renamed the category to Security Logging and Alerting Failures, which emphasises that logging alone is not enough. Research shows that many organisations record logs but lack alerts. A practical programme defines which events matter, writes them, and tests that alerts fire. The note [[A09-2025-Security-Logging-and-Alerting-Failures]] explains the category.

> [!important]+ Key takeaway
>
> Log every security decision with a correlation identifier and a structured format. Record identity, endpoint, decision, and outcome. Redact secrets and sensitive data. Centralise logs, restrict access, and define alerts for abuse patterns. Logging without alerting does not detect attacks.

## 6. Summary

API logging records requests and the decisions made for them. Security logs capture identity, endpoint, authentication result, authorization decision, and outcome. Structured fields and a correlation identifier make entries useful. Secrets must be redacted. A09 in the OWASP Top 10 2025 covers logging and alerting failures. Express.js, FastAPI, and Django REST Framework examples show decision logging with redaction.

## 7. Designing an alert set

A small set of well-tuned alerts is better than many noisy ones. Start with denied authorizations per identity over a short window. Add a rule for 401 spikes, which often indicate credential attacks. Add a rule for privileged function calls by accounts without the expected role. Add a rule for unusual response sizes, which may indicate bulk extraction.

For each alert, define the threshold, the response, and the owner. Test the rule by generating the pattern in a local lab. The note [[API-Authorization-Testing]] describes how to produce denied requests safely. Record the test result so that the alert can be trusted during a real incident.

## 7. Extended analysis: from log entries to detections

A log entry is useful only if someone or something reads it. The path from an entry to a detection has four stages: collection, normalisation, correlation, and alerting. Understanding each stage helps a defender design logs that actually support investigation.

Collection gathers entries from every service into one store. A service that writes only to a local file loses evidence when the host is compromised. A central store with restricted access preserves it. The note [[Distributed-Tracing]] explains how trace identifiers connect entries from different services. A trace identifier should be generated at the edge and passed to every downstream call.

Normalisation converts varied formats into a common shape. An API written in three languages may produce three different log styles. A common set of field names makes queries possible. At minimum, normalise timestamp, request identifier, identity, method, path template, status, and decision. A path template replaces object identifiers with placeholders so that aggregation works. The note [[API-Error-Handling]] explains how a correlation identifier links an error to its log entry.

Correlation joins entries that belong to one request and one identity over time. A single denied request may be harmless. A hundred denied requests with changing object identifiers in one minute is enumeration. A correlation rule counts events by identity and endpoint. A second rule counts events by source address before authentication. The two rules together handle both authenticated and anonymous attacks.

```mermaid
flowchart TD
  A["Services emit entries"] --> B["Central log store"]
  B --> C["Normalise field names"]
  C --> D["Correlate by identity and endpoint"]
  D --> E["Evaluate alert rules"]
  E --> F["Notify an operator"]
```

The figure shows the pipeline. A common failure is stopping at the log store. An organisation that collects logs but defines no alerts will not notice an attack until a user complains. The note [[A09-2025-Security-Logging-and-Alerting-Failures]] explains why the category includes alerting in its name.

Redaction belongs in the collection stage. A token written into a log remains there until retention expires. A pipeline that strips token patterns before storage reduces this risk. A similar rule removes request bodies for sensitive endpoints. A developer may need full bodies during debugging, so provide a separate local debug mode that never reaches the central store. The note [[Log-Injection]] explains why entries must also escape user-controlled text.

| Signal | Rule | Likely cause |
|---|---|---|
| Many 401 responses from one identity | Threshold per minute | Credential stuffing |
| Denials with changing object ids | Distinct identifier count | Object enumeration |
| Administrative path from ordinary role | Any occurrence | Function probing |
| Large response bodies | Above expected size | Bulk extraction |
| Unknown field rejections | Repeated pattern | Mass assignment probing |

The table gives five useful starting rules. Each needs a threshold tuned to real traffic. A rule that fires constantly will be ignored. A rule that never fires gives false comfort. Test each rule in a local lab by generating the pattern safely. The note [[API-Authorization-Testing]] shows how to produce denied requests without touching real data.

Retention and access complete the design. Logs contain personal data such as addresses and identifiers. Define a retention period that satisfies policy without keeping data longer than needed. Restrict who can read and delete entries. An attacker who gains access to the log store may try to erase evidence, so append-only storage is valuable. Compliance frameworks are covered in another domain at `12-Security-Standards-and-Frameworks/`; refer to that directory by path text.

> [!important]+ Key takeaway
>
> Logging is a pipeline, not a file. Collect centrally, normalise fields, correlate by identity and endpoint, and alert on tuned patterns. Redact secrets before storage and protect the log store. Without alerting, logs rarely lead to detection.

## Final deep dive: a log schema that supports investigation

A log schema is the list of fields that every entry contains. A consistent schema is more valuable than a large one. When every service writes the same fields, a defender can query across the whole system. When each service invents its own names, investigation becomes manual correlation. The schema should be small enough that developers remember it and complete enough to answer the questions that arise during an incident.

The core fields answer who, what, where, when, and with what result. Who is the verified identity or an anonymous marker. What is the method and the normalised path template. Where is the source address from a trusted connection. When is a timestamp with a consistent time zone. The result is the status code, the authentication result, the authorization decision, and the duration. A correlation identifier joins entries from one request across services.

A second group of fields supports security analysis. These include the error code from the taxonomy in [[API-Error-Handling]], the number of items in a batch, the response size, and the rate-limit bucket. A field that is absent should be explicitly null rather than omitted, so consumers do not have to handle two shapes. A field name should not change between versions without a migration.

A third group must never appear. Tokens, passwords, API keys, session identifiers, and full request bodies are excluded. A field that might contain personal data is either redacted or hashed. A log entry that reveals a secret becomes a new credential store with weaker protection than the original. The note [[Log-Injection]] explains why user-controlled text must also be escaped.

```json
{
  "ts": "2026-11-26T10:15:30Z",
  "rid": "a1b2c3",
  "id": "user-42",
  "m": "GET",
  "p": "/orders/{id}",
  "src": "127.0.0.1",
  "auth": "verified",
  "authz": "denied",
  "err": "not_found",
  "dur": 12
}
```

This illustrative entry uses short field names for compactness. A real schema should use names that the whole team understands. This output is not captured evidence.

A schema test verifies that every service emits the required fields. A local test client calls a representative route on each service and reads the resulting entries. A missing field is a finding. A field that contains a token is a critical finding. The note [[API-Security-Automation]] explains how to place this test in a pipeline.

Retention and access complete the design. A log store that keeps data forever creates privacy risk. A store that deletes data too quickly loses evidence. Choose a period that matches policy and business need. Restrict read access and protect against deletion. An attacker who compromises a service may try to erase the record of their actions. Append-only storage and a separate administrative path reduce this risk.

## References

- [OWASP Top 10 2025: A09 Security Logging and Alerting Failures](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/) - OWASP. 2025. Accessed 2026-11-26.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
- [FastAPI middleware documentation](https://fastapi.tiangolo.com/advanced/middleware/) - FastAPI project. Accessed 2026-11-26.
- [Express.js documentation](https://expressjs.com/) - Express.js project. Accessed 2026-11-26.
- [Django logging documentation](https://docs.djangoproject.com/en/5.2/topics/logging/) - Django Software Foundation. Accessed 2026-11-26.
- [NIST Special Publication 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) - National Institute of Standards and Technology. Accessed 2026-11-26.
- [OWASP Log Injection guidance](https://owasp.org/www-community/attacks/Log_Injection) - OWASP. Accessed 2026-11-26.
