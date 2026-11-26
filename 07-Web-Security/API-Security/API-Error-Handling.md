---
title: API Error Handling
aliases:
  - REST API Error Handling
  - API Error Responses
tags:
  - web-security
  - api
  - errors
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Error Handling

> [!info]+ Key idea
>
> API error responses should tell the client enough to recover without revealing internal detail. Verbose errors expose stack traces, database structure, framework versions, and file paths. The secure pattern is a stable machine-readable error body for the client and a detailed private log for the server. In the OWASP Top 10 2025 this concern relates to A10 Mishandling of Exceptional Conditions.

## 1. Fundamentals: what an error response does

An error response communicates that a request could not be completed. It includes an HTTP status code and usually a body. The status code gives a broad category. The body may give a short description or an error code.

Error handling has two audiences. The client needs a clear signal to adjust its behaviour. The operator needs detail to diagnose the problem. These needs conflict. Detail that helps an operator can help an attacker. The solution is to separate them. Return a concise response and write the detail to a private log.

> [!note]+ Terminology
>
> An error response is the HTTP response sent when a request fails. A status code is a numeric outcome such as 400 or 500. An error code is a stable string such as `invalid_input`. A stack trace is a list of function calls that led to an error. Information disclosure means revealing data that should remain private. A generic error is one that does not reveal internal detail.

### 1.1 Verified standards note

In the OWASP Top 10 2025, A10 is Mishandling of Exceptional Conditions. Error handling sits close to this category. In the OWASP API Security Top 10 2023, security misconfiguration is API8, and verbose errors are a common symptom. Use the 2025 web list for web application categories and the 2023 API list for API categories. This status was verified on 2026-11-26. The notes [[A10-2025-Mishandling-of-Exceptional-Conditions]] and [[API8-2023-Security-Misconfiguration]] explain the categories.

### 1.2 Good error responses

A good error response has these properties.

- A correct status code.
- A stable error code that clients can handle.
- A short message without internal detail.
- No stack trace, file path, or query text.
- No echo of sensitive input such as tokens or passwords.
- Consistent structure across all endpoints.

A consistent structure matters because clients and monitoring tools can parse it. A common shape is an object with `error`, `message`, and an optional `request_id` for support.

## 2. Architecture and technical internals

### 2.1 Status code selection

| Code | Meaning | When to use |
|---|---|---|
| 400 Bad Request | Malformed or invalid input | Schema or type failure |
| 401 Unauthorized | Identity not established | Missing or invalid token |
| 403 Forbidden | Identity known but denied | Permission failure |
| 404 Not Found | Object absent or hidden | Missing object or forbidden object |
| 409 Conflict | State conflict | Duplicate resource or version conflict |
| 413 Payload Too Large | Body exceeds a limit | Size limit failure |
| 422 Unprocessable Entity | Valid syntax, invalid semantics | Business rule failure |
| 429 Too Many Requests | Rate limit exceeded | Throttling |
| 500 Internal Server Error | Unexpected fault | Unhandled exception |

Using the wrong code misleads clients and monitoring. Returning 500 for a validation error hides a client mistake and inflates error metrics. Returning 404 for a forbidden object avoids revealing existence. The note [[API-Error-Handling]] in related style should be consistent with the note [[API-Object-Level-Authorization]].

### 2.2 Central exception handling

A framework can convert exceptions into responses in one place. This avoids per-handler mistakes. Express.js uses error-handling middleware with four arguments. FastAPI uses exception handlers. Django REST Framework uses `exception_handler`.

```mermaid
flowchart TD
  A["Exception raised"] --> B["Global exception handler"]
  B --> C["Assign a safe status code"]
  C --> D["Write detail to private log"]
  D --> E["Build generic error body"]
  E --> F["Return to client"]
```

The figure shows that logging and response building are separate. The log receives the detail. The client receives the generic body. A common error is to include `str(exception)` in the response.

### 2.3 Logging with correlation identifiers

A `request_id` ties a client-visible error to a private log entry. The server generates a random identifier at the start of each request and includes it in the response and the log. Support can use the identifier without exposing internals. The note [[API-Logging]] explains the log schema.

### 2.4 What not to return

Never return the following to a client.

- Stack traces or file paths.
- Database error messages or SQL text.
- Framework version or host name.
- Token values or secrets.
- Full request bodies containing credentials.
- Internal identifiers of other users.

A common mistake is to enable debug mode in a deployed environment. Debug pages are designed for developers and reveal everything. The note [[Security-Misconfiguration-Web]] explains the broader risk.

## 3. Security analysis

### 3.1 Attack surface

The error surface includes every path that can fail.

- Validation failures that echo input.
- Authentication failures that reveal whether an account exists.
- Database errors that reveal table or column names.
- Unhandled exceptions that produce framework pages.
- Debug endpoints and stack trace pages.
- Error messages from external services.

An attacker deliberately triggers errors to learn about the system. This is error-based reconnaissance. The note [[Error-Based-SQL-Injection]] shows how database errors can be abused.

### 3.2 Root causes

Error failures come from four causes.

1. Debug mode is enabled in production.
2. A handler returns the exception text to the client.
3. Different errors reveal whether an account or object exists.
4. Error responses have inconsistent shapes that break monitoring.

The fixes are central exception handling, generic responses, uniform behaviour for sensitive cases, and a stable error schema.

> [!warning]+ Common mistake
>
> A frequent mistake is to return a detailed validation error that lists every required field and type. This helps an attacker map the schema. Return a short code such as `invalid_input` and log the specific field failures privately.

### 3.3 Impact

Verbose errors accelerate reconnaissance. They can reveal database structure, library versions with known flaws, and internal host names. In some cases the error text contains data from another user. The note [[Information-Disclosure]] explains the general impact.

### 3.4 Detection and prevention

Detection includes scanning responses for stack trace patterns, checking that debug mode is off, and monitoring error rates. Prevention follows these steps.

1. Use a global exception handler that returns generic errors.
2. Log detail privately with a correlation identifier.
3. Disable debug mode in deployed environments.
4. Use consistent status codes and error shapes.
5. Avoid account enumeration by using uniform messages.
6. Redact sensitive values in logs.
7. Test error responses in the pipeline.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure error handling in Express.js and the secure version

```javascript
// INSECURE: exception text returned to client
app.post('/login', (req, res) => {
  try {
    login(req.body);
  } catch (err) {
    res.status(500).json({ error: err.message, stack: err.stack });
  }
});
```

This code returns the exception message and stack. An attacker learns file paths and library details. The secure version uses central handling.

```javascript
// SECURE: private log, generic response
app.post('/login', (req, res, next) => {
  try {
    login(req.body);
    res.json({ status: 'ok' });
  } catch (err) {
    err.requestId = req.id;
    next(err);
  }
});

app.use((err, req, res, next) => {
  logger.error({ id: req.id, error: err.message, stack: err.stack });
  res.status(500).json({ error: 'internal_error', request_id: req.id });
});
```

The error handler has four arguments, which marks it as error middleware in Express.js. It writes the detail to a private log and returns a generic body. A common error is to forget the fourth argument, so Express treats the function as normal middleware. Install with `npm install express`.

### 4.2 FastAPI exception handler

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
import uuid

app = FastAPI()

@app.exception_handler(Exception)
async def unhandled(request: Request, exc: Exception):
    request_id = str(uuid.uuid4())
    logger.exception('unhandled error id=%s path=%s', request_id, request.url.path)
    return JSONResponse(
        status_code=500,
        content={'error': 'internal_error', 'request_id': request_id}
    )
```

This handler catches unexpected exceptions, logs the detail, and returns a generic body. FastAPI returns validation errors through its own handler, which should also be customised to avoid verbose field dumps. Bind the server to `127.0.0.1`. Illustrative response is `{"error":"internal_error","request_id":"..."}`. This output is not captured evidence.

### 4.3 Django REST Framework custom exception handler

```python
from rest_framework.views import exception_handler

def safe_exception_handler(exc, context):
    response = exception_handler(exc, context)
    if response is None:
        logger.exception('unhandled API error', exc_info=exc)
        return Response({'error': 'internal_error'}, status=500)
    return response
```

This function wraps the default handler. Known exceptions keep their framework status, while unexpected ones become a generic 500. Register it with `REST_FRAMEWORK = {'EXCEPTION_HANDLER': 'path.to.safe_exception_handler'}`. A common error is to leave detailed validation errors untouched. Customise those as well if they reveal too much.

## 5. Advanced topics

### 5.1 Error handling in distributed systems

A request that crosses several services can fail at any hop. Each service should return a structured error that the caller can interpret. A gateway should not turn every backend error into 500, because that hides useful status. The note [[Distributed-Tracing]] explains how a trace identifier follows a request across services.

### 5.2 Avoiding enumeration through timing and messages

A login endpoint that returns "user not found" for an unknown account and "wrong password" for a known account enables enumeration. Use a uniform message and similar response time. The note [[Account-Enumeration]] explains the attack. The note [[Password-Based-Authentication]] in the authentication chapter explains safe patterns.

### 5.3 Error rates as a security signal

A spike in validation errors may indicate fuzzing. A spike in 401 responses may indicate credential stuffing. A spike in 500 responses may indicate an attack or a deployment bug. Monitoring these rates is a detection control. The note [[API-Logging]] explains what to record.

### 5.4 Research and current practice

OWASP Top 10 2025 introduced A10 Mishandling of Exceptional Conditions, which covers errors and other edge-case failures. Research shows that error messages are a common source of information leakage. Automated scanners look for stack traces and framework signatures. The note [[A10-2025-Mishandling-of-Exceptional-Conditions]] explains the category in depth.

> [!important]+ Key takeaway
>
> Return enough information for the client to recover and nothing more. Use correct status codes, a stable error body, and a correlation identifier. Write detail to a private log. Disable debug mode, avoid account enumeration, and handle exceptions centrally. Verbose errors are a reconnaissance gift to an attacker.

## 6. Summary

API error handling balances client usefulness against information disclosure. A good response has a correct status code, a stable error code, and no internal detail. Detail belongs in a private log tied to a correlation identifier. Express.js error middleware, FastAPI exception handlers, and Django REST Framework custom handlers provide central control. Verbose errors relate to A10 Mishandling of Exceptional Conditions in the OWASP Top 10 2025.

## 7. Error response review

A practical review collects one example of every error type from a local service. Check that no response contains a stack trace, file path, SQL text, library version, or token. Confirm that validation errors use a short code. Confirm that login failures are uniform for unknown and known accounts. Confirm that a forced exception returns a generic body with a correlation identifier.

Then inspect the logs for the same events. The detail that is absent from the response should be present in the log. Verify that sensitive values are redacted in the log. Finally, check that debug mode is disabled in the deployed configuration. This review catches the most common error-handling flaws.

## 7. Extended analysis: error handling as a detection surface

Errors are not only a response to a client. They are a source of security signals. A sudden change in the distribution of status codes often precedes or accompanies an attack. A well-designed error pipeline therefore serves two purposes at once. It returns a safe response and it produces a structured event that monitoring can consume.

The four groups of status codes tell different stories. A rise in 400 responses may indicate fuzzing or a broken client deployment. A rise in 401 responses may indicate credential stuffing. A rise in 403 responses may indicate authorization probing. A rise in 500 responses may indicate a fault or an attack that reaches an unhandled path. Each group deserves its own alert threshold. The note [[API-Logging]] explains the fields that make these alerts possible.

A useful practice is to give each error category a stable machine-readable code in the response body. A client can branch on `invalid_input` or `rate_limited` without parsing text. A monitoring tool can aggregate by code. The text message should remain short and constant. A message built from exception text breaks both properties.

```json
{
  "error": "invalid_input",
  "message": "The request could not be processed.",
  "request_id": "a1b2c3"
}
```

This illustrative body is generic and carries a correlation identifier. It reveals nothing about the server. The detail lives in a log entry with the same identifier. A support engineer can find the detail without asking the client for internal information. This output is not captured evidence.

> [!warning]+ Enumeration through error differences
>
> A login endpoint that returns different messages or noticeably different response times for unknown accounts and wrong passwords enables account enumeration. Use a uniform response and a constant-time check where practical. The note [[Account-Enumeration]] explains the attack.

The exception handler must also control side effects. Some frameworks render a debug page when an exception escapes. A debug page contains a stack trace, local variables, and sometimes a database query. A deployed service must have debug mode disabled and a catch-all handler installed. A test that forces an exception and inspects the response should find only a generic body. The note [[Security-Misconfiguration-Web]] explains the broader configuration risk.

A third consideration is error propagation across services. A gateway that forwards a backend error verbatim may expose internal host names or library details. A gateway should map unknown backend errors to a generic response while preserving useful codes such as 401 and 429. The note [[API-Gateways]] explains gateway responsibilities. A trace identifier can follow the request across hops so that the backend detail remains available to operators.

| Error case | Client response | Log content |
|---|---|---|
| Malformed input | 400 with short code | Field names and rule identifiers |
| Missing token | 401 with WWW-Authenticate | Reason for rejection |
| Denied action | 403 with short code | Caller, action, and object |
| Rate limit | 429 with Retry-After | Identity and endpoint |
| Unexpected fault | 500 with generic body | Stack trace privately |

The table makes the separation explicit. The right column never appears in the response. A reviewer can use it as a checklist.

A final point is testing under failure. A local test should stop the database or an external service and confirm that the API returns a controlled error rather than a stack trace or a hung connection. Timeouts matter here. The note [[API-Request-Limits]] explains how timeouts bound a request. A service that fails cleanly is easier to operate and harder to exploit.

## Final deep dive: building a safe error taxonomy

An error taxonomy is a fixed list of error categories with a code, a status, a client message, and a log policy for each. A taxonomy prevents a developer from inventing a new error shape for each handler. It also makes monitoring possible, because an alert can aggregate by code rather than by free text. A good taxonomy is small. A large one becomes hard to use and invites inconsistency.

A minimal taxonomy for an API has eight categories. Invalid input maps to 400. Unauthenticated maps to 401. Forbidden maps to 403. Not found maps to 404. Conflict maps to 409. Rate limited maps to 429. Payload too large maps to 413. Internal error maps to 500. Each category has a stable code such as `invalid_input` or `internal_error`. The client message is a single short sentence that never changes.

```yaml
errors:
  invalid_input:
    status: 400
    message: "The request could not be processed."
    log_detail: field_names
  unauthenticated:
    status: 401
    message: "Authentication is required."
    log_detail: reason
  internal_error:
    status: 500
    message: "An unexpected error occurred."
    log_detail: stack_trace
```

This illustrative taxonomy shows the separation between the public message and the private log detail. The third column is never returned to the client. A developer can read the file and see exactly what is exposed. A test can assert that every response code belongs to the list. This output is not captured evidence.

The taxonomy must handle unexpected exceptions. A catch-all handler maps any uncaught exception to `internal_error`. It writes the stack trace privately and returns the generic body. A framework that renders its own error page for uncaught exceptions must be overridden. The note [[A10-2025-Mishandling-of-Exceptional-Conditions]] explains why exceptional conditions matter in the OWASP Top 10 2025.

A taxonomy also supports detection. A monitoring rule can count events by code. A rise in `unauthenticated` suggests credential attacks. A rise in `forbidden` suggests authorization probing. A rise in `invalid_input` suggests fuzzing. A rise in `internal_error` suggests a fault or an attack that reaches a broken path. The note [[API-Logging]] explains how to record the codes.

A final test exercises each category. Send malformed input, no token, a low-privilege token, a missing object, a duplicate create, too many requests, an oversized body, and a forced exception. Confirm that each response uses the expected code and message. Confirm that no response contains a stack trace or a rejected secret. Add the test to the build so that a new handler cannot introduce an undocumented error shape.

## References

- [OWASP Top 10 2025: A10 Mishandling of Exceptional Conditions](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/) - OWASP. 2025. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API8 Security Misconfiguration](https://owasp.org/API-Security/2023/en/8-security-misconfiguration/) - OWASP. 2023. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [Express.js error handling documentation](https://expressjs.com/en/guide/error-handling.html) - Express.js project. Accessed 2026-11-26.
- [FastAPI exception handlers](https://fastapi.tiangolo.com/advanced/handling-exceptions/) - FastAPI project. Accessed 2026-11-26.
- [Django REST Framework exception handling](https://www.django-rest-framework.org/api-guide/exceptions/) - Django Software Foundation. Accessed 2026-11-26.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [OWASP Information Disclosure guidance](https://owasp.org/www-community/attacks/Information_exposure) - OWASP. Accessed 2026-11-26.
