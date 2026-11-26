---
title: Information Disclosure
aliases:
  - Sensitive Data Exposure Web
  - Data Leakage
tags:
  - web-security
  - configuration
  - privacy
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Information Disclosure

> [!info]+ Key idea
>
> Information disclosure means an application reveals data it should keep private. That data may appear in error messages, headers, logs, metadata, or public files. The fix is to classify data, send minimal responses, and remove unnecessary exposure at every layer.

## 1. Definition and purpose

Information disclosure is a broad weakness where sensitive information reaches an unauthorised party. It is often low impact on its own but valuable as a step in a larger attack. A version number, a file path, or an internal hostname can help an attacker choose the next exploit.

Common examples include stack traces in production, verbose server headers, directory listings, exposed configuration files, secrets in client-side code, and personal data in application programming interface (API) responses.

> [!note+] Related categories
>
>In the OWASP Top 10 2025, sensitive data exposure concerns are split across A04 Cryptographic Failures and A02 Security Misconfiguration. [[Security-Misconfiguration-Web]] and [[Weak-Cryptography-Web]] cover those angles. This note focuses on what leaks and where.

### Why it matters

A leak reduces an attacker's work. Knowing the framework version lets them target known bugs. Seeing an internal address reveals network structure. An API response with extra fields may expose personal data about other users.

## 2. Fundamentals: data classification

Not all data is equal. A useful classification:

- Public: marketing content, documentation.
- Internal: hostnames, version numbers, architecture details.
- Confidential: user records, emails, financial data.
- Secret: passwords, tokens, private keys, API keys.

The rule is simple: send only what the caller needs, in the form they need it. Internal details should stay internal. Secrets should never leave the server.

```mermaid
flowchart TD
  A["Response being built"] --> B{"Contains sensitive field?"}
  B -->|Yes| C["Remove or redact"]
  B -->|No| D{"Verbose error or header?"}
  D -->|Yes| C
  D -->|No| E["Send minimal response"]
```

The diagram shows a review process that can be applied at every response boundary.

## 3. Technical internals: common leak channels

### Error messages and stack traces

A production error page that shows a stack trace reveals file paths, library versions, and query fragments. Show a generic message to users and log details privately.

### Server and framework headers

Headers such as `Server`, `X-Powered-By`, and `X-AspNet-Version` reveal software. Remove them where possible.

### Directory listings

A missing index file may cause the server to list files. Disable directory indexing.

### Public files in the web root

Backups, `.git` directories, environment files, and old source archives may be served. See [[Forced-Browsing]].

### API response fields

A serializer that returns all model fields may expose password hashes, internal identifiers, or other users' data. See [[Mass-Assignment]] for the input-side version.

### Client-side code

JavaScript bundles may contain API keys, internal endpoints, or debug flags. Anything shipped to the browser is public.

### Logs and monitoring

Logs may contain tokens, passwords, or personal data. Access to logs is often broader than access to the database, which makes this a serious leak.

### Caching and referrers

A private value in a URL can appear in browser history, referrer headers, and proxy logs. See [[Cache-Poisoning-and-Deception]].

### Timing and behaviour

Differences in response time or status can reveal whether an account exists. See [[Account-Enumeration]].

## 4. Root cause and affected components

The root cause is sending more than the caller needs, or failing to remove details that help an attacker. Convenience during development often becomes a production exposure.

Affected components:

- Error handling and logging configuration.
- Web server and framework headers.
- Serializers and response builders.
- Static file and deployment configuration.
- Client bundles and environment configuration.
- Observability and log access controls.

## 5. Prerequisites and impact

The attacker often needs only to request a page or read a response. No advanced skill is required. Automated scanners collect banners and error pages at scale.

Impact ranges from minor reconnaissance to severe privacy breaches. A leaked secret can give direct access to systems. A leaked personal dataset can trigger regulatory reporting and loss of trust.

## 6. Request and response flow

Illustrative verbose error response:

```http
HTTP/1.1 500 Internal Server Error
X-Powered-By: Express
Content-Type: text/html

Error at /app/src/db.js:42
Query: SELECT * FROM users WHERE email='...'
```

Illustrative corrected response:

```http
HTTP/1.1 500 Internal Server Error
Cache-Control: no-store

Something went wrong
```

Details go to the private log with a correlation identifier. These examples are illustrative lab data.

## 7. Detection

Testing in an authorized lab:

1. Trigger errors and inspect the response body and headers.
2. Request common sensitive files from a local word list.
3. Inspect every API response for extra fields.
4. Search client bundles for keys and internal addresses.
5. Check server headers with `curl -I`.
6. Review log samples for secrets and personal data.
7. Check directory listing behaviour.

Illustrative header check:

```bash
curl -s -I http://127.0.0.1:3000/ | grep -i -E 'server|powered|x-asp'
```

A hardened application omits these headers. This targets only the lab host.

## 8. Prevention and mitigation

### Prevention

- Show generic error messages in production and log details privately.
- Remove unnecessary server and framework headers.
- Disable directory listings and keep sensitive files outside the web root.
- Use explicit response schemas that list allowed fields.
- Never place secrets in client bundles; call a server-side service instead.
- Redact secrets and personal data in logs.
- Set `Cache-Control: no-store` on error and private responses.
- Add automated checks for headers and response fields.
- Review deployments for leftover debug tools and backups.

### Mitigation

If data is exposed, remove the source, rotate any leaked secrets, purge cached copies, review access logs, and notify affected parties as required.

## 9. Practical implementation

### Vulnerable Express.js error handler

```javascript
// VULNERABLE - lab demonstration only.
app.use((err, req, res, next) => {
  res.status(500).send(err.stack);           // leaks paths and queries
});
```

### Corrected Express.js error handler

```javascript
// CORRECTED - generic response, private detail, correlation ID.
const crypto = require("crypto");

app.use((err, req, res, next) => {
  const id = crypto.randomUUID();
  console.error({ id, message: err.message, stack: err.stack }); // private log
  res.set("Cache-Control", "no-store");
  res.status(500).json({ error: "Internal error", correlationId: id });
});

app.disable("x-powered-by");                  // remove revealing header
```

The client gets a correlation identifier. Details stay in the log. `app.disable('x-powered-by')` removes an informative header.

### Vulnerable Django serializer

```python
# VULNERABLE - lab demonstration only.
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = "__all__"                 # may include password hash
```

### Corrected Django serializer

```python
# CORRECTED - explicit safe fields.
from rest_framework import serializers

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["id", "username", "display_name"]
        read_only_fields = fields
```

Only public fields are returned. `read_only_fields` prevents writes through the same shape.

### Safe production settings outline

```python
# CORRECTED - Django production hardening outline.
DEBUG = False
ALLOWED_HOSTS = ["app.example.test"]
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
```

`DEBUG = False` prevents detailed error pages. Configure the rest according to the deployment.

## 10. Testing method

1. Run the local app in production-like mode.
2. Trigger a deliberate error and confirm no stack trace appears.
3. Inspect response headers for revealing values.
4. Call the user API and confirm no sensitive fields appear.
5. Search the built client bundle for dummy keys placed there for the test.
6. Review a sample log file for dummy secrets that should be redacted.
7. Confirm sensitive files are not reachable from the web root.

Illustrative field check:

```bash
curl -s http://127.0.0.1:3000/api/users | grep -i -E 'password|hash|secret'
```

No output is the expected result. This targets only the lab host.

## 11. Advanced considerations

Privacy regulations treat personal data exposure seriously. Minimise collection and retention as well as transmission. A field that is never stored cannot leak.

Observability systems are a common blind spot. Centralised logs are searchable by many staff and may be shipped to third parties. Apply redaction at the source, not only in the log viewer.

Security through response consistency helps account enumeration too. A uniform error response prevents an attacker from distinguishing missing from forbidden objects. See [[Account-Enumeration]].

> [!important]+ Key takeaway
>
>Send only what the caller needs. Hide internal details, remove revealing headers, expose explicit response fields, and keep secrets out of clients and logs. Test production-like error responses in every release.

## 12. Summary

Information disclosure sends private data to unauthorised parties through errors, headers, files, APIs, clients, and logs. Root causes are excessive output and leftover debug behaviour. Detect with error probes, header checks, and response review. Prevent with generic errors, explicit schemas, header removal, and redaction. Rotate leaked secrets and purge caches if exposure occurs.

## Background and classification history

Sensitive data exposure was a top category in earlier OWASP Top 10 releases. The 2025 version renamed the area to A04 Cryptographic Failures for cases where protection is missing or weak, and placed configuration-driven exposure under A02 Security Misconfiguration. Both changes shift the focus from the symptom to the cause.

A useful mental model classifies data into public, internal, confidential, and secret. Public data is meant for everyone. Internal data helps an attacker map the system. Confidential data belongs to users. Secret data grants access. Each class needs a different response policy.

Leaks are often small and cumulative. A version number alone is minor. Combined with an error page, a file path, and an internal hostname, it gives an attacker a detailed map. This is why minimal responses matter even when no single detail seems sensitive.

## Worked example in a local lab

A lab application enables debug mode and returns a stack trace on error. A student triggers a missing route and reads framework paths and a query fragment from the page. After disabling debug mode, the same request returns a generic message and a correlation identifier.

The student then inspects API responses and finds that a serializer returns a password hash. After narrowing the fields, the hash disappears. A final check confirms that the server headers no longer reveal the framework.

Illustrative generic error:

```http
HTTP/1.1 500 Internal Server Error
Cache-Control: no-store
Content-Type: application/json

{"error":"Internal error","correlationId":"random-id"}
```

Details go to a private log, not the response.

## Logging as a leak channel

Logs are often more accessible than production databases. Many staff can search them, and they may be shipped to third-party services. A token, password, or personal identifier written to a log becomes exposed to a wider audience.

Redact at the source. Configure logging libraries to drop sensitive fields before an entry is emitted. Do not rely on a log viewer to hide values later. Review sample logs periodically with dummy data to confirm redaction works.

Access to logs should follow least privilege. Reference `06-Operating-System-Security/` in this vault for general access-control practices.

## Error handling architecture

A central error handler is the safest place to enforce uniformity. It can generate a correlation identifier, log details privately, and return a minimal body. Individual handlers should not format errors themselves, because one of them will eventually include a stack trace.

Set `Cache-Control: no-store` on error responses. A cached error could otherwise be served to other users and confuse diagnosis. Keep the response shape identical for missing and forbidden objects to avoid enumeration. See [[Account-Enumeration]].

## Comparison of leak channels

| Channel | Typical content | Fix |
|---|---|---|
| Error page | Stack trace and paths | Generic message |
| Headers | Framework version | Remove header |
| API response | Extra model fields | Explicit schema |
| Static file | Backup or config | Outside web root |
| Client bundle | API key | Server-side service |
| Log | Token or personal data | Redaction |

Every row is a separate review task. Fixing errors does not fix logs.

## Common mistakes and misconceptions

- Assuming details in a response are harmless.
- Leaving debug mode enabled in a production build.
- Returning all model fields from an API.
- Shipping secrets in a JavaScript bundle.
- Logging full request bodies.
- Letting a cache store error responses.

## Defence in depth checklist

1. Use generic production errors with a correlation identifier.
2. Remove revealing headers.
3. Define explicit response fields.
4. Keep sensitive files outside the web root.
5. Keep secrets out of client code.
6. Redact logs at the source.
7. Set no-store on error and private responses.
8. Test error paths and response schemas in continuous integration.

## Deployment and operational notes

Use a central error handler. Individual handlers will eventually include a stack trace. The central handler can generate a correlation identifier, log details privately, and return a minimal body.

Review sample logs with dummy data. Confirm that tokens, passwords, and personal fields are redacted at the source. Access to logs should follow least privilege because many staff can search them.

Inspect the built client bundle. Anything shipped to the browser is public. API keys and internal endpoints do not belong there.

## Trade-offs and residual risk

A correlation identifier helps support without exposing details. Ensure it is random and cannot be used to guess another user's error record.

Uniform error responses reduce enumeration but complicate debugging. Log the real reason privately. Support can use the identifier to find it.

## Worked observation

Trigger an error on the lab deployment and read the response. Then inspect headers and an API response for extra fields. After hardening, the error should be generic, headers should be minimal, and the response schema should expose only public fields.

## Review checklist

1. Use generic production errors.
2. Remove revealing headers.
3. Define explicit response fields.
4. Keep sensitive files outside the web root.
5. Keep secrets out of client code.
6. Redact logs at the source.
7. Set no-store on error and private responses.
8. Test error paths in continuous integration.

## Detailed review notes

Information disclosure is rarely one dramatic leak. It is usually a collection of small details that together make an attacker's work easier. A version number identifies known bugs. A file path reveals the framework layout. An internal hostname maps part of the network. A response field exposes personal data. None of these seems serious alone, but the combination is valuable.

A useful classification divides data into public, internal, confidential, and secret. Public data is intended for everyone. Internal data helps an attacker understand the system. Confidential data belongs to users. Secret data grants access. Each class needs a different response policy, and the strictest class should never appear in a response or a log.

Errors are the most common source. A stack trace reveals paths, library versions, and sometimes query fragments. A central error handler should generate a random correlation identifier, log the details privately, and return a minimal body. Individual handlers should never format errors themselves, because one of them will eventually include a stack trace.

Headers are another source. Server and framework headers reveal software versions. Remove them where the product allows it. Security headers should be present, but informative banners are unnecessary. A header review is part of every release check.

API responses often expose too much. A serializer that lists all model fields may return a password hash, an internal identifier, or another user's data. Define explicit response fields and keep them separate from input schemas. Read-only fields help when a value must be shown but not changed.

Logs are a blind spot. They are searchable by many people and may be shipped to third parties. A token or personal identifier written at the source is exposed to that wider audience. Redact before emitting an entry rather than relying on the log viewer. Review sample logs with dummy data periodically.

Client bundles are public. Anything shipped to the browser can be read by anyone. API keys, internal endpoints, and debug flags do not belong there. Call a server-side service instead. Treat the built artifact, not the source, as the review target.

## Detailed final review

Information disclosure is best managed as a habit rather than a project. Every response is a candidate for review. Ask what the caller needs and remove everything else. This question applies to error bodies, headers, API fields, and logs equally.

A central error handler is the most valuable single control. It enforces uniformity across handlers that were written by different people at different times. Give it a random correlation identifier so support can find the private detail without exposing it. Keep the response shape identical for missing and forbidden objects to avoid enumeration.

Response schemas should be explicit. A serializer that lists every model field will eventually expose a field that was added for internal use. Define the public fields in one place and reuse that definition. Separate input from output so a field visible in one view is not writable in another.

Logs deserve the same scrutiny as responses. They are readable by more people and may leave the organization through a logging service. Redact at the source before an entry is emitted. Confirm with dummy data that tokens and personal fields never appear.

Static files and client bundles are public by definition. A backup in the web root or a key in a JavaScript bundle is exposed to anyone who asks. Review build output rather than source. Anything shipped to the browser must be treated as published.

Detection complements prevention. Alert on requests for common sensitive file names and on unusual error volumes. A spike in error responses may mean someone is probing the application for detail. Preserve logs for investigation.

When a leak is found, remove the source before addressing the symptom. Rotate any secret that appeared in a response or a log. Purge cached copies of a leaked page. Notify affected users when the exposed data warrants it.

## References

- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10 2025: A04 Cryptographic Failures](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Express.js security best practices](https://expressjs.com/en/advanced/best-practice-security.html) — Express.js project. Accessed 2026-11-26.
- [Django REST Framework serializers documentation](https://www.django-rest-framework.org/api-guide/serializers/) — Django REST Framework project. Accessed 2026-11-26.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
