---
title: Log Injection
aliases:
  - Log Forging
  - Log File Injection
tags:
  - web-security
  - injection
  - logging
  - detection
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Log Injection

> [!info]+ Key idea
>
> Log injection happens when untrusted input is written into a log without sanitizing control characters. The attacker forges log lines or corrupts structured records. The fix is to use a structured logger that escapes values and never lets input create new lines.

## 1. Fundamentals

Logs are records of events. Applications write them to files, databases, or central systems. A log line usually contains a timestamp, a level, a message, and values from the request. Operators use logs to investigate incidents and to detect attacks.

Log injection is the insertion of forged or malformed content into those records. It happens when a value from a request is written directly into a log line. If the value contains a newline, the attacker starts a new line. The new line can look like a legitimate event. This is also called log forging.

### 1.1 Why forged logs matter

Logs are evidence. An attacker who can write fake entries can hide real ones. They can plant a false event that points investigators toward an innocent user. They can corrupt an alerting rule that depends on a specific pattern. They can also break a log parser so that events are dropped.

A related problem is sensitive data leakage. A value written to a log may be a password or a token. Even without forging, logging raw input can expose secrets. Sanitizing solves both problems when done correctly.

### 1.2 Comparison with other injection types

The pattern is familiar.

| Property | SQL injection | Log injection |
|---|---|---|
| Target | Database statement | Log record structure |
| Attacker adds | SQL syntax | New lines or fields |
| Interpreter | Database parser | Log parser or alerting rule |
| Primary fix | Bound parameters | Structured logging with escaping |

Both flaws occur when data is allowed to become structure.

### 1.3 A short history

Log forging was described in early web security guidance. It appeared in checklists long before modern structured logging became common. Text log formats made it easy. A newline in a username produced a new line in the file. Modern logging libraries reduce the risk, but hand-written log calls still appear.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test log handling on any system you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Text logs versus structured logs

A text log is a sequence of lines. Each line follows a loose format. A value containing a newline breaks that format. A structured log writes fields as key-value pairs or JSON. A good logging library escapes values so that a newline becomes a literal sequence. The record stays intact.

Structured logs are easier for machines to parse. They also make injection harder. A value cannot create a new field if the serializer escapes it. Prefer structured logging everywhere.

### 2.2 Control characters in logs

| Character | Effect in a text log |
|---|---|
| Line feed | Starts a new log line |
| Carriage return | Can overwrite a line on some terminals |
| Tab | Breaks column-based parsers |
| Escape sequence | Can manipulate a terminal that displays the log |
| Null byte | Can truncate a record in native code |

Sanitize all of these. A safe logger handles them for you. If you must write logs manually, encode control characters before writing.

Unicode adds more cases. Some characters are visually similar to a newline but are not ASCII. A display or a parser may treat them as line breaks. A strict allowlist of characters is the safest approach when values are written into a fixed log format. Structured formatters handle most cases by escaping the string as a whole.

### 2.3 Request and response flow

The attacker sends a value. The application writes it to a log. The log file or central system stores the line. An operator or alerting rule reads it later.

```mermaid
flowchart TD
    A["Browser sends crafted value"] --> B["Application reads value"]
    B --> C["Log call writes raw value"]
    C --> D["Log file gets extra lines"]
    D --> E["Operator or alert reads forged event"]
    B -. "Injection point" .-> F["Attacker text becomes log structure"]
    F --> D
```

The injection point is the log call. A structured logger removes it by escaping values.

### 2.4 Vulnerable and secure code in Python

The example uses the standard `logging` module with structured fields.

```python
# Label: deliberately vulnerable logging call, lab use only.
import logging
logger = logging.getLogger("lab")

def vulnerable_login_attempt(username):
    # Mistake: raw input is placed in a free-text message.
    logger.warning("Failed login for user " + username)

# Label: secure logging call with a structured field.
def secure_login_attempt(username):
    if not isinstance(username, str):
        username = repr(username)
    # The logger escapes the value; it cannot create a new record.
    logger.warning("Failed login attempt", extra={"username": username})
```

The vulnerable call joins the username into the message. A newline in the username becomes a newline in the log. The secure call passes the username as a field. Most structured formatters escape it. Check your formatter configuration.

### 2.5 A structured JSON formatter

```python
# Label: JSON formatter configuration for structured logs.
import json
import logging

class JsonFormatter(logging.Formatter):
    def format(self, record):
        payload = {
            "level": record.levelname,
            "message": record.getMessage(),
            "username": getattr(record, "username", None),
        }
        # json.dumps escapes control characters in every value.
        return json.dumps(payload)

handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
logger = logging.getLogger("lab")
logger.addHandler(handler)
logger.setLevel(logging.INFO)
```

The `json.dumps` call escapes newlines and quotes. Each record stays on one line. A log management system can parse it reliably. Do not log secrets in the username field. Redact before logging.

### 2.6 Express.js example

A Node.js application can use a structured logger.

```javascript
// Label: deliberately vulnerable Express logging, lab use only.
app.post("/login-vulnerable", (req, res) => {
  console.log("Failed login for " + req.body.username);
  res.json({ ok: false });
});

// Label: secure Express logging with structured fields.
app.post("/login-safe", (req, res) => {
  const username = String(req.body.username || "");
  logger.warn({ event: "login_failed", username: username });
  res.json({ ok: false });
});
```

A structured logger serializes the object. Newlines inside `username` are escaped. The record remains one line. Avoid string concatenation in log calls.

## 3. Security analysis

### 3.1 Root cause

The root cause is writing untrusted values into log structure. A newline creates a new record. A quote can break a JSON record if the writer does not escape it. Structured logging with escaping removes the ability to create structure.

### 3.2 Affected component

The affected component is the logging layer and every call site that passes request data. Authentication logs are the most common target because they record usernames. Request logs that record URLs and headers are also affected.

### 3.3 Prerequisites

The attacker needs input that reaches a log call. The log format must allow control characters through. Text logs are more exposed. The attacker does not need to see the log. The forgery is for a later reader or an automated rule.

### 3.4 Impact

The impact includes false evidence, missed detection, and alert manipulation. An attacker can hide a brute force attempt by adding lines that look normal. They can trigger a false alert to exhaust an analyst's time. They can corrupt a log pipeline so that events are dropped. In a compliance setting, corrupted logs are a serious problem.

### 3.5 Detection

Static analysis flags string concatenation in log calls. Code review finds raw request values in messages. Log monitoring looks for lines that do not match the expected format. A sudden increase in rejected or malformed records is suspicious.

> [!note]+ Illustrative log
>
> Any log line shown here is illustrative. It was not captured from a live service.

## 4. Prevention and mitigation

### 4.1 Primary control

Use a structured logger. Pass values as fields. Let the serializer escape them. Never build a log message by concatenating request data.

### 4.2 Redaction

Do not log secrets. Maintain a list of fields that must be redacted. Include passwords, tokens, cookies, and personal identifiers where policy requires. Redact before the value reaches the logger.

### 4.3 Secondary controls

- Write logs to a destination the application cannot overwrite.
- Ship logs to a central system in near real time.
- Restrict access to log files.
- Validate log format at ingest.
- Alert on malformed records.

### 4.4 Common mistakes

A common mistake is to escape only newlines but forget quotes in JSON. Another is to sanitize before a decoding step that reintroduces the character. Sanitize at the log call. A third mistake is to log the whole request body. This can expose secrets and create very large records.

A fourth mistake is to trust a log management system to fix malformed records. By the time the system sees the record, the structure is already broken. A fifth mistake is to use a custom message format that interpolates values. A format string with embedded values is the same as concatenation. Pass values as separate fields.

## 5. Practical implementation in the lab

### 5.1 Environment

Create a Python project with the standard logging module. Configure the JSON formatter shown above. Run any service on `127.0.0.1`. Use dummy usernames.

```python
# Label: local lab demonstration calls.
secure_login_attempt("alice")
secure_login_attempt("dummy\\n forged line")
```

Explain the code. The first call logs a normal dummy name. The second passes a value containing an escape sequence for a newline. The JSON formatter escapes it.

### 5.2 Observing the log record

Expected illustrative output:

```json
{"level": "WARNING", "message": "Failed login attempt", "username": "alice"}
```

```json
{"level": "WARNING", "message": "Failed login attempt", "username": "dummy\\n forged line"}
```

These lines are illustrative. They were not captured from a live run. The second record contains one line with an escaped value. No forged entry appears.

### 5.3 Testing the vulnerable call

In your own lab, call the vulnerable function with the same value. Observe the log file. If more than one line appears, the flaw is confirmed. Record both outputs and compare.

### 5.4 Verification checklist

1. Confirm every log call passes values as fields.
2. Confirm the formatter escapes control characters.
3. Confirm secrets are redacted.
4. Confirm each record stays on one line.
5. Confirm log files are not writable by the application user.

### 5.5 Recording evidence

Record the logging library version and the formatter configuration. List the input values you sent. Note whether each produced one record or more. State that lines are illustrative if you did not capture them. A precise record helps when you write a remediation report later.

### 5.6 Troubleshooting the lab

- If records span multiple lines, check the formatter.
- If fields are missing, check the `extra` dictionary.
- If output is noisy, adjust the log level.
- If the file is locked, check permissions.

## 6. Advanced topics

### 6.1 Log pipelines and ingest validation

Central log systems parse records again. A value that survived the first serializer can still break a second parser if it is not escaped. Use JSON end to end. Validate the schema at ingest. Reject records that do not match. This prevents a malformed record from reaching analysts.

### 6.2 Relationship to other attacks

Log injection often accompanies [[Header-and-CRLF-Injection]], because header values are commonly logged. It can support [[Brute-Force-Web]] by hiding attempts. It is related to the A09 Logging and Alerting Failures category in the OWASP Top 10 2025. Read [[OWASP-Top-10-2025-Overview]] for the category mapping.

### 6.3 Log injection versus log poisoning

Injection forges entries. Poisoning places content in a log that is later executed or included. An example is a log file that a management page reads and renders as HTML. Both are prevented by treating log data as untrusted when it is read. Encode it again for the output context.

### 6.4 Secure development practices

Add a lint rule for concatenation in log calls. Provide one logging helper for the whole application. Write a test that passes a newline to every log input and asserts a single record. Train reviewers to check redaction lists.

### 6.5 Defense in depth summary

Use structured logging as the primary control. Add redaction, central shipping, and ingest validation. Only escaping at the log call removes the root cause.

Log integrity also supports incident response. Preserve logs with write-once storage where possible. Record a hash chain so that a change to an earlier entry can be detected. See `09-Digital-Forensics/` for evidence handling depth.

### 6.6 Structured logging formats in detail

JSON is the most common structured format. Each record is a JSON object on one line. A serializer escapes quotes, backslashes, and control characters. A parser can read the record without guessing where fields begin and end. This is called newline-delimited JSON when each line is a complete object.

Other formats exist. Logfmt writes key-value pairs separated by spaces. Syslog adds a priority and a timestamp. Each format has rules for escaping. A logging library applies those rules for you. Never implement a serializer by hand in application code.

Field names should be stable. Use the same name for the same concept across services. This makes central search possible. Avoid putting a whole request body into one field. Pick the few values that are useful for investigation.

### 6.7 Redaction strategy

Build a redaction list before you need it. Include password fields, authentication tokens, session identifiers, cookies, and financial identifiers. Include any field that policy treats as personal data. Apply redaction at the logging helper, not at each call site. A central helper is harder to bypass.

Redaction must happen before serialization. If a secret is already in a record, redacting later in the pipeline may fail. Some systems hash a value instead of dropping it. A hash lets an investigator compare values without exposing them. Use a keyed hash so that a plain dictionary attack is not possible.

### 6.8 Threat scenarios

Consider an attacker who wants to hide a brute force attack. The application logs each failed login with the username. The attacker sends a username containing a newline and a forged line that looks like a successful login from a different account. If the detection rule counts failed logins per username, the forged line can reset the count. The attacker continues without triggering an alert.

Consider a second scenario. An attacker sends a value containing terminal escape sequences. An operator opens the log in a terminal. The escape sequence clears the screen or changes the title. This is a nuisance, but it can also hide other lines. Escape sequences should never reach a display.

Consider a third scenario. An attacker injects a JSON object into a text field. A downstream parser reads the field and treats the injected keys as real fields. The attacker has created a record with attributes the application never set. Structured serializers prevent this.

### 6.9 Detection engineering

Validate record shape at ingest. Reject a line that does not parse as the expected format. Alert on a spike in rejected records. Alert on records with an unexpected field. Alert on a username field that contains a newline or a control character. These signals catch both successful and attempted forging.

Keep raw rejected records in a quarantine store. An analyst can review them without letting them enter the main index. This preserves evidence while protecting the pipeline.

### 6.10 Testing matrix

Use a small matrix when testing your own logging.

| Input | Expected secure result |
|---|---|
| Plain username | One valid record |
| Newline in username | Escaped inside one record |
| Quote in username | Escaped inside one record |
| JSON-looking value | Escaped inside one string field |
| Secret value | Redacted before logging |
| Very long value | Truncated safely |

Run each case against both handlers. Confirm that the secure handler produces exactly one valid record per call. Any extra line is a defect.

## 7. Summary

Log injection forges records through control characters in request data. It undermines evidence and detection. Use a structured logger that escapes values. Redact secrets and validate records at ingest. Test only in a local lab.

> [!important]+ Key takeaway
>
> Never concatenate request data into a log message. Pass it as a field to a structured logger.

## 8. Operational Notes

### 8.1 Central logging helper

Provide one logging helper for the whole application. Apply redaction and escaping there. A developer who calls the helper cannot forget the control. A direct call to the logging library should be flagged in review.

### 8.2 Log integrity

Write logs to a destination the application cannot modify. Ship them to a central system in near real time. Restrict access. A hash chain can reveal a later change. These steps protect the evidence that logging produces.

### 8.3 Lab evidence

Record the logger version and formatter. Note whether each input produced one record. State that lines are illustrative if you did not capture them.

## 9. Deployment Checklist

1. Confirm all application code logs through one central helper.
2. Confirm no handler concatenates request data into a log message.
3. Confirm the formatter escapes control characters in every value.
4. Confirm each record stays on one line in the chosen format.
5. Confirm passwords, tokens, and cookies are redacted before logging.
6. Confirm the redaction list is reviewed when new fields are added.
7. Confirm request bodies are not logged in full by default.
8. Confirm log files are not writable by the application user.
9. Confirm logs are shipped to a central system in near real time.
10. Confirm access to stored logs is restricted to authorised staff.
11. Confirm ingest validation rejects records that do not match the schema.
12. Confirm malformed records are quarantined rather than indexed.
13. Confirm alert rules use structured fields rather than text matching.
14. Confirm a regression test passes a newline to every logged field.
15. Confirm the test asserts that exactly one record was produced.
16. Confirm the lab records the logger version and formatter configuration.
17. Confirm a hash chain or similar control detects changes to earlier entries.
18. Confirm retention matches the policy needed for investigation.

## References

- [OWASP Log Injection](https://owasp.org/www-community/attacks/Log_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation. Version: 3.x. Accessed 2026-11-26.
- [Pino documentation](https://getpino.io/#/docs/api) — Pino project. Version: current. Accessed 2026-11-26.
- [OWASP A09:2025 Security Logging and Alerting Failures](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [CWE-117: Improper Output Neutralization for Logs](https://cwe.mitre.org/data/definitions/117.html) — MITRE. Version: current. Accessed 2026-11-26.
