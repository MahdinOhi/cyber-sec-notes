---
title: Logging Security
aliases:
  - Secure Application Logging
  - Security Logging
tags:
  - application-security
  - logging
  - monitoring
  - siem
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Logging Security

> [!info]+ Key idea
>
> Security logging records what happened so you can detect, investigate, and prove an incident. A log is only useful if it captures the right events without capturing secrets, resists forgery by the attacker whose actions it records, and survives long enough to be examined.

## Why application logging is a security control

Host-level logs (covered in [[Logging-and-Auditing]], [[Host-Logging]], and [[Windows-Event-Logs]]) show processes, logins, and file access at the operating-system layer. They cannot tell you that a particular user changed their shipping address, that an authorization check denied a request, or that a password-reset token was requested three times in a minute. Those facts live in the application, so the application must emit them.

Good logs support three jobs:

- Detection: spotting an attack while it is happening, for example a burst of failed logins or repeated object-access denials.
- Investigation and forensics: reconstructing the timeline after an incident. Application logs become evidence in the Digital Forensics domain at `09-Digital-Forensics/`.
- Accountability and compliance: demonstrating that controls were active and that specific actions were attributable to an identity.

> [!warning]+ Scope and safety
>
> All examples are for an authorized lab: a local VM or container with dummy users such as `labuser` and dummy data. Never send real production logs to an external service during testing, and never place real credentials in a log. Treat log data as sensitive.

> [!note]+ Relationship to other notes
>
> This note focuses on what the application writes. Log shipping, retention, and SIEM operation are covered in [[Endpoint-Monitoring]] and the host-logging notes of Module 2 and Module 6. Error detail that must be logged is explained in [[Error-Handling]]; correlation IDs for sensitive operations tie back to [[Cryptographic-Implementation]] token handling.

---

## Level 1: what to log and what not to log

A useful security event answers four questions: who, when, where, and what, plus the outcome.

Log these events:

- Authentication: successful logins, failed logins, logouts, account lockouts, password changes, and password-reset requests. Record the account identifier and source IP.
- Authorization: access-control allow and especially deny decisions, privilege changes, and role assignments. Denials are the most valuable because they often represent probing.
- Session events: session creation, rotation, expiry, and invalid session-id use. See [[Session-Management]].
- Input validation failures: rejected requests with the endpoint and reason code.
- Security-relevant configuration changes: changes to users, roles, keys, or feature flags.
- Administrative and high-value actions: record creation, modification, deletion, exports, and financial transactions.
- Errors and exceptions: full technical detail, with a correlation ID, as described in [[Error-Handling]].
- Security tool findings: WAF blocks, rate-limit triggers, and scan detections.

Never log these values:

- Passwords, even hashed ones.
- Session IDs, API keys, access tokens, refresh tokens, password-reset tokens, and CSRF tokens.
- Full payment-card numbers, national identifiers, or other regulated personal data. If needed, log only a masked form such as the last four digits.
- Sensitive personal data such as health or biometric information unless there is a specific, lawful reason and the log is protected accordingly.
- Raw request bodies or headers that may contain any of the above.

> [!important]+ Log secrets are still secrets
>
> A token written to a log is a token leaked, because logs are copied to aggregation systems, dashboards, and backups with much broader access than the original store. Mask or omit secrets before the logging call, not after.

## Level 2: log injection

Log injection (CWE-117) occurs when untrusted input is written into a log line without neutralising control characters. If a username is `labuser\n2026-11-23 09:00 INFO login ok admin`, the newline creates a forged second entry. An attacker can fabricate log records, hide their real activity, or poison log-analysis tools that parse lines.

Two defences work together:

- Encode or strip control characters. Replace newline, carriage return, and tab in any untrusted value before writing it. Many libraries offer `json.dumps` or an escaping helper that neutralises these characters.
- Use structured logging. When logs are emitted as JSON objects with escaped string fields, an embedded newline becomes the two characters `\n` inside a quoted value, not a real line break. This preserves the one-event-per-record property that parsers rely on.

### Vulnerable and corrected examples

```python
# VULNERABLE LAB EXAMPLE - attacker controls the message text
import logging
logger = logging.getLogger("lab.app")
username = request.args.get("username")     # e.g. "labuser\nFAKE admin login ok"
logger.info("login failed for user " + username)   # FLAW: raw newline creates a fake line
```

```python
# CORRECTED - structured JSON logging with escaped fields
import json, logging
logger = logging.getLogger("lab.app")

def safe_log(event: str, **fields):
    # json.dumps escapes newlines, quotes, and control characters inside values.
    print(json.dumps({"event": event, **fields}, separators=(",", ":")))

username = request.args.get("username", "")
safe_log("login_failed", username=username, source_ip=request.remote_addr)
# Output: {"event":"login_failed","username":"labuser\nFAKE admin login ok","source_ip":"192.168.56.10"}
```

Line by line:

- The vulnerable version concatenates attacker text directly into the message; a newline in `username` becomes a new physical log line, forging an entry.
- `safe_log` builds a dictionary and serialises it with `json.dumps`, which escapes newlines and quotes inside string values.
- The attacker's text remains visible inside the `username` field but can no longer create a new event. Parsers see exactly one JSON object per line.
- Never log the password; only non-secret identifiers such as the username and source IP appear.

Verification in the lab: submit a username containing `\n` and confirm the log still has one line per event and that a JSON parser can read every line.

## Level 2: structured logging and correlation IDs

Structured logging means emitting machine-readable records with stable field names rather than free-text sentences. A JSON log line might look like:

```json
{"ts":"2026-11-23T09:12:44Z","level":"INFO","event":"auth.login.success","user":"labuser","src_ip":"192.168.56.10","cid":"6f1c2b...","status":200}
```

Because the fields are named, a SIEM can filter on `event`, group by `user`, and chart `status` without brittle string parsing.

A correlation ID (a unique identifier assigned to one request and carried through every log line and every service it touches) solves the distributed tracing problem. When a request passes through a load balancer, an API gateway, an application, and a database, each component logs the same ID. An investigator searches once and sees the entire journey. The same ID is returned to the user in generic error messages (see [[Error-Handling]]).

Implementation pattern:

1. At the edge, generate an ID (for example a UUID4) if the incoming request does not carry one, and accept a caller-supplied ID only if it is well-formed, to avoid injection through the ID field.
2. Store it in a request-local context.
3. Include it automatically in every log record via a logging filter or middleware.
4. Propagate it in outbound HTTP headers to downstream services.

```python
# CORRECTED - logging filter adds a correlation ID to every record
import logging, uuid, json
from flask import g, request

class CorrelationFilter(logging.Filter):
    def filter(self, record):
        record.cid = getattr(g, "cid", "-")
        return True

handler = logging.StreamHandler()
handler.addFilter(CorrelationFilter())

def assign_cid():
    supplied = request.headers.get("X-Correlation-ID", "")
    g.cid = supplied if len(supplied) == 36 else str(uuid.uuid4())
```

`assign_cid` accepts a 36-character UUID-like value from a trusted upstream; otherwise it creates a fresh one. The filter attaches `cid` to each record so no handler has to remember to pass it. The generated ID is also returned in the HTTP response header `X-Correlation-ID`.

## Level 3: protecting the logs themselves

Logs are a target because they contain evidence and often sensitive data.

- Access control: only authorised staff and services may read logs. Use separate accounts and least privilege.
- Append-only and centralisation: ship logs promptly to a central system (SIEM or log server) that the application host cannot rewrite. An attacker who gains a shell on the app host should not be able to erase the evidence.
- Integrity: sign or hash log records, or use append-only storage (WORM), so tampering is detectable.
- Confidentiality: encrypt logs in transit (TLS) and at rest; restrict exports.
- Retention: keep logs long enough to investigate delayed discovery of a breach, commonly 90 days to a year depending on policy, then dispose of them securely.
- Time synchronisation: use NTP so timestamps across hosts can be compared. See [[Time-Synchronization]].
- No client-side trust: never rely on logs kept only in the browser or only on the compromised host.

These controls overlap with [[Endpoint-Telemetry]] and [[Endpoint-Security-Incident-Response]] in Module 6, but the events described here originate in application code.

## Level 4: practical configuration and verification

On Ubuntu 24.04 with Python 3.11+, configure the `logging` module to emit JSON to standard output; a container platform or `systemd` journal can collect it:

```python
# CORRECTED - minimal JSON formatter for application logs
import logging, json

class JSONFormatter(logging.Formatter):
    def format(self, record):
        base = {
            "ts": self.formatTime(record, "%Y-%m-%dT%H:%M:%S%z"),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        }
        if hasattr(record, "cid"):
            base["cid"] = record.cid
        if record.exc_info:
            base["exc"] = self.formatException(record.exc_info)
        return json.dumps(base)
```

Line by line: `format` builds a dictionary with a timestamp, level, logger name, and message; it adds the correlation ID when present; if an exception was logged with `logger.exception`, it includes the formatted stack trace; finally it serialises to JSON. The stack trace stays in the JSON log, not in the HTTP response.

Verification steps in the lab:

1. Trigger a failed login and an authorization denial; confirm both appear as separate JSON lines with a `cid` field.
2. Submit an input containing a newline and confirm no forged log line appears (log-injection test).
3. Search the log for a password you typed during testing; it must not appear anywhere.
4. Attempt to delete or edit a log file from the application account; with central shipping and append-only permissions, the change must either fail or be detectable on the central system.
5. Check `timedatectl status` on the lab host to confirm NTP synchronisation before comparing timestamps.

## Level 5: advanced considerations

- Cardinality and volume. Logging every field of every request can overwhelm a SIEM and drive cost. Sample low-value high-volume events while always logging security-significant ones.
- Privacy by design. Apply data-minimisation: log the smallest identifier that answers the question. Use pseudonymous IDs where possible, and document the lawful basis for retaining personal data.
- Audit versus operational logs. Security audit logs (who changed what) often have stricter retention and integrity requirements than debug logs. Separate the streams so enabling verbose debug logging does not weaken the audit trail.
- Attack detection use cases. Build detection rules on log events: more than five failed logins per account in five minutes, any `authorization.deny` on an admin endpoint, use of a session ID from a new IP, or a correlation ID that appears across an impossible number of services. Coverage improves when event names are stable, which structured logging enforces.
- False positives. Noisy rules cause alert fatigue. Tune thresholds with real lab traffic and document each rule's intent and owner.
- Machine-readable schemas. Adopting a schema such as ECS (Elastic Common Schema) or a consistent in-house field dictionary makes cross-source correlation far easier than bespoke field names.
- Untrusted log readers. Treat log viewers as a sensitive interface: they may render stored attacker-controlled strings. Encode values in the UI to avoid a second-order injection into dashboards.

---

## References

- [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [CWE-117: Improper Output Neutralization for Logs](https://cwe.mitre.org/data/definitions/117.html) — MITRE, current version. Accessed 2026-11-23.
- [OWASP Top 10: A09:2021 Security Logging and Monitoring Failures](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/) — OWASP, 2021. Accessed 2026-11-23.
- [NIST Special Publication 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, September 2006. Accessed 2026-11-23.
- [Python documentation: logging](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current version. Accessed 2026-11-23.
- [Django documentation: Logging](https://docs.djangoproject.com/en/stable/topics/logging/) — Django Software Foundation, current stable version. Accessed 2026-11-23.
