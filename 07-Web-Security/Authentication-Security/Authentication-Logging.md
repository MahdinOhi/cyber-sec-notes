---
title: Authentication Logging
aliases:
  - Authentication Event Logging
  - Auth Monitoring
tags:
  - web-security
  - authentication
  - logging
  - monitoring
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authentication Logging

> [!info]+ Key idea
>
> Authentication logging records security-relevant events without recording secrets. Good logs support detection of brute force, stuffing, bypass, and recovery abuse while respecting user privacy.

## 1. Fundamentals

### 1.1 What to log

Authentication logs should record attempts and decisions. Useful fields include a timestamp, a request identifier, an account identifier, a source address, an outcome, a method or factor type, and a session or token identifier that is safe to expose. See [[Authentication-Concepts]].

### 1.2 What not to log

Never log passwords, one-time codes, session identifiers in plain text, tokens, or private keys. A log that contains secrets becomes a high-value target. Use opaque identifiers and redaction.

### 1.3 Simple example

A local log record reads: `login account=user-123 source=127.0.0.1 outcome=failure request=req-456`. That is enough to investigate a burst of failures without exposing a credential.

### 1.4 Terminology

- Structured log: a record with named fields rather than free text.
- Correlation identifier: a value that links events across services.
- Redaction: removing sensitive values before writing a log.
- Retention: how long logs are kept.

### 1.5 Safety boundary

Use synthetic accounts and local addresses. Do not collect credentials or real personal data in logs.

## 2. Architecture and Technical Internals

### 2.1 The event lifecycle

```mermaid
flowchart LR
  A["Request Received"] --> B["Assign Request Id"]
  B --> C["Authentication Decision"]
  C --> D["Build Structured Event"]
  D --> E["Redact Sensitive Fields"]
  E --> F["Write and Ship Log"]
```

Redaction happens before writing. A log that is written first and cleaned later has already exposed the secret.

### 2.2 Event catalogue

Useful events include the following.

- Registration and credential enrollment.
- Login success and failure.
- Second-factor challenge, success, and failure.
- Session creation, rotation, and revocation.
- Token issuance and refresh.
- Consent grant and denial.
- Recovery request, completion, and cancellation.
- Credential deletion and administrative reset.

### 2.3 Structured format

```json
{
  "time": "2026-11-26T10:00:00Z",
  "event": "login_failure",
  "request_id": "req-456",
  "account_id": "user-123",
  "source": "127.0.0.1",
  "factor": "password",
  "outcome": "denied"
}
```

Explanation: the record uses named fields and omits secrets. Expected use is ingestion into a log store with alerting. A common error is to include the submitted password for debugging.

### 2.4 Correlation

A request identifier should travel from the edge to every service involved. This lets an investigator follow one login across the gateway, identity provider, and application.

### 2.5 Retention and privacy

Logs contain identifiers and network addresses. Set a retention period that supports investigation without creating a permanent database of personal data. Restrict access to the log store.

## 3. Security Analysis

### 3.1 Root causes of poor logging

Poor logging comes from free-text messages, missing context, excessive detail, and no correlation identifier. A log without a stable account identifier cannot support detection rules.

### 3.2 Impact of over-logging

Logging secrets creates a new credential store. Logging too much personal data creates privacy risk. Both are real harms.

### 3.3 Impact of under-logging

A log without failures or decisions cannot support detection. An investigator cannot reconstruct an account takeover.

### 3.4 Prevention

Define an event schema, enforce redaction in a shared logging function, and review logs periodically for accidental secrets.

### 3.5 Limitations

Logging records what the application observes. It may miss attacks that never reach authentication logic, such as network-level abuse.

## 4. Practical Implementation

### 4.1 A structured logging function

```python
import json
import time

FORBIDDEN = {"password", "code", "token", "secret"}

def log_auth(event, fields):
    safe = {k: v for k, v in fields.items() if k not in FORBIDDEN}
    record = {"time": int(time.time()), "event": event, **safe}
    print(json.dumps(record))
```

Explanation: the function builds a JSON record and drops forbidden fields. Dependency is the Python standard library. Expected output is one JSON line per event. A common error is to nest secrets inside an allowed field.

### 4.2 A detection query

```python
def find_burst(events, window=60, threshold=5):
    from collections import defaultdict
    counts = defaultdict(int)
    for event in events:
        if event["event"] == "login_failure":
            counts[event["account_id"]] += 1
    return {a: c for a, c in counts.items() if c >= threshold}
```

Explanation: the function counts failures per account and returns those above a threshold. Expected output is a dictionary of suspicious accounts. A common error is to ignore the time window in a real system.

### 4.3 Vulnerable and corrected logging

Here is a vulnerable log call.

```python
# Vulnerable: password written to the log.
log.info("login %s %s", username, password)
```

Here is the corrected call.

```python
# Corrected: only identifiers and outcome.
log_auth("login_failure", {
    "account_id": account_id,
    "source": source,
    "request_id": request_id,
    "outcome": "denied",
})
```

### 4.4 Lab verification checklist

1. Confirm a login produces a structured event.
2. Confirm no password or token appears in logs.
3. Confirm a request identifier links events.
4. Confirm a burst of failures can be counted.
5. Confirm log access is restricted.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Centralized logging

Ship authentication events to a central store where detection rules run. Protect the pipeline with transport security and integrity controls. An attacker who can alter logs can hide an attack.

### 5.2 Alert design

Alert on bursts of failures, many distinct accounts from one source, recovery events, and new MFA enrollment. Avoid alerts that fire on normal user behavior. See [[Credential-Stuffing-Detection]].

### 5.3 Compliance

Many frameworks require authentication logging. Map events to control catalogues such as NIST and OWASP ASVS. Keep evidence of retention and access controls.

### 5.4 Standards context

The 2025 OWASP Top 10 includes A09 Security Logging and Alerting Failures. OWASP ASVS includes logging requirements. These sources support the practices here.

## 6. Worked Examples and Deeper Analysis

### 6.1 Investigating a takeover

An investigator sees a burst of failures, a success, and a recovery completion for one account within minutes. The request identifier links them to one source. The timeline shows that the attacker guessed the password, logged in, and then added a recovery method. The log is sufficient without any password value.

### 6.2 Detecting log leakage

A reviewer searches the log store for common password patterns and finds plaintext values. The logging function allowed arbitrary fields. The fix is a strict allowlist of fields rather than a denylist of names.

### 6.3 Case study: no correlation

A gateway and an identity provider produce separate logs with no shared identifier. Investigators cannot link a request across them. The fix is to generate a request identifier at the edge and propagate it.

### 6.4 Testing locally

1. Generate login events with the logging function.
2. Confirm fields are present and secrets absent.
3. Run the counting function on synthetic events.
4. Confirm a burst triggers the threshold.
5. Review retention settings in the local configuration.

Record observed results only.

### 6.5 Common errors

- Logging secrets. Fix: allowlist fields.
- Free-text messages. Fix: structured events.
- No request identifier. Fix: propagate one.
- Infinite retention. Fix: set a policy.

## 7. Design Checklist

1. Event schema is documented.
2. Secrets are excluded by an allowlist.
3. Request identifiers are propagated.
4. Success and failure events are recorded for every factor.
5. Recovery and enrollment events are recorded.
6. Detection rules have owners and thresholds.
7. Retention and access limits are defined.
8. Logs are protected from tampering.

## 8. Final Notes

Authentication logging is an investment in future investigations and detection. Record decisions and context, never secrets. A well-designed log makes an incident understandable; a poorly designed log creates new risk.

## 9. Extended Discussion

### 9.1 Allowlist versus denylist

A denylist of forbidden field names is fragile because a new field can contain a secret. An allowlist of permitted fields is stronger. Build the log record from known values rather than filtering arbitrary input.

### 9.2 Privacy by design

Identifiers in logs are personal data. Minimize them, set retention, and restrict access. A log that keeps every event forever creates a detailed history of a person's activity.

### 9.3 Integrity

An attacker who gains access to the log store may delete evidence. Ship logs to a separate system with restricted write access. Monitor for gaps in the log stream.

### 9.4 Measuring detection quality

Track how many alerts are true positives and how quickly incidents are detected. Tune thresholds with data. A rule that never fires is not useful; a rule that always fires is ignored.

## 10. Deep Dive

### 10.1 Designing the event schema

A schema defines the allowed fields and their types. Start with the common fields: time, event name, request identifier, account identifier, source, and outcome. Add factor type for second-factor events and client identifier for OAuth events. An allowlist schema prevents accidental secrets because a field that is not defined is not written.

### 10.2 Request identifier propagation

Generate a request identifier at the edge and pass it through every service call. Log the same value in the gateway, identity provider, and application. A tester can make one login and confirm that the same identifier appears in all logs. This is what makes cross-service investigation possible.

### 10.3 Redaction enforcement

A central logging function should construct records from allowed fields. Developers should not pass raw request objects. A tester can attempt to log a dictionary containing a password and confirm the value is absent. A denylist of names is weaker because a new field can carry a secret.

### 10.4 Event coverage

Every decision should produce an event. That includes failures, which are often more valuable than successes. A system that logs only successful logins cannot detect a brute force attack. A tester should generate failures and confirm they appear.

### 10.5 Alert rules

Build rules from the events. A burst of failures for one account suggests brute force. Many accounts from one source suggests stuffing. A recovery completion after failures suggests takeover. See [[Brute-Force-Protection-Testing]] and [[Credential-Stuffing-Detection]].

### 10.6 Log integrity

Logs must not be editable by the application that writes them. Ship them to a separate store with restricted access. Monitor for gaps. An attacker who can delete logs can hide an incident.

### 10.7 Privacy controls

Set a retention period and restrict access. Document the purpose of each field. A log that keeps personal data indefinitely creates risk. Testers should confirm that retention settings match policy.

### 10.8 Testing locally

1. Generate a login and confirm a structured event.
2. Confirm no secret appears in the output.
3. Confirm a request identifier links events.
4. Generate a failure burst and confirm it can be counted.
5. Review retention and access settings.

Record observed results and mark untested steps.

### 10.9 Common errors

- Logging secrets. Fix: allowlist fields.
- Free-text messages. Fix: structured events.
- No correlation. Fix: propagate identifiers.
- No owner for alerts. Fix: assign responsibility.

### 10.10 Reporting

A finding should name the missing event or the leaked field and show a local example. Suggest a change to the shared logging function rather than individual call sites.

## 11. Extended Material

### 11.1 The purpose of an authentication log

An authentication log answers questions after an incident. Who tried to log in, from where, with which factor, and with what result. It also supports real-time detection. A log that lacks these fields cannot answer the questions. A tester should generate an event and confirm that each question can be answered from the record.

### 11.2 Structured fields versus free text

Free-text messages are hard to query. Structured fields support reliable rules. A schema should define field names and types. A tester should confirm that the same event always produces the same field set. Inconsistent schemas break detection rules.

### 11.3 Secret exclusion by construction

A logging function should build records from named arguments rather than accept arbitrary dictionaries. This makes it impossible to include a field that is not defined. A tester can pass a password as an extra argument and confirm it is not written. A denylist is weaker because new fields can appear.

### 11.4 Correlation across services

A request identifier generated at the edge should appear in the gateway, identity provider, and application logs. A tester should make one login and search for the identifier in all three. If it is missing in one place, investigation will be difficult.

### 11.5 Event completeness

Log failures as well as successes. Log challenge creation and expiry. Log enrollment and recovery. A system that logs only final success cannot detect an attack in progress. A tester should generate each event type and confirm it appears.

### 11.6 Detection rules

A rule for brute force counts failures per account. A rule for stuffing counts distinct accounts per source. A rule for recovery abuse watches for recovery after failures. Each rule needs an owner and a threshold. See [[Credential-Stuffing-Detection]].

### 11.7 Retention and access

Logs contain personal data. Set a retention period and restrict access. Document the purpose. A tester should confirm the local configuration matches policy. Never keep logs indefinitely without a reason.

### 11.8 Integrity and shipping

An application should not be able to edit logs after writing them. Ship records to a separate store. Monitor for gaps. A tester can confirm that the local log is append-only or that shipping copies records elsewhere.

### 11.9 Reporting

A finding should name the missing event or leaked field and show a local example. Suggest a change to the shared logging function. Avoid including real personal data in a report.

### 11.11 Final checklist and reflection

1. Define an event schema with named fields.
2. Build records from an allowlist, never from raw requests.
3. Propagate a request identifier across services.
4. Log failures, challenges, enrollment, and recovery.
5. Build alerts with owners and thresholds.
6. Limit retention and restrict access.
7. Ship logs to a store the application cannot edit.
8. Review detection quality with real data.

A final reflection: logging is an investment that pays off during an incident. The time spent designing a clean schema is recovered when an investigator can reconstruct an attack in minutes. A log that contains secrets is a liability, so redaction by construction is the essential habit.

### 11.12 Additional study questions

1. Why use structured fields instead of free text? Rules can query named fields reliably.
2. Why build records from an allowlist? It prevents new fields from carrying secrets.
3. Why propagate a request identifier? It links events across services.
4. Why log failures as well as successes? Failures reveal attacks in progress.
5. Why limit retention? Logs contain personal data.

A student should also consider integrity. An application that can edit its logs can hide evidence. Ship records to a separate store with restricted write access.

### 11.13 Final reflection

Good logging turns an incident from a mystery into a timeline. The essential habit is to record decisions and context while excluding secrets by construction.

### 11.14 Final comparison table

| Property | Poor log | Good log |
|---|---|---|
| Format | Free text | Structured fields |
| Secrets | Present | Excluded by allowlist |
| Correlation | None | Request identifier |
| Events | Success only | All decisions |
| Access | Anyone | Restricted |
| Retention | Forever | Bounded |

Each row is a review question. A team can use the table to audit its logging in an afternoon.

### 11.15 Last reminder

An authentication log is a security asset. Protect it like one.

### 11.16 Additional worked scenario

A tester makes one login on a local application and collects the resulting events. They confirm a single request identifier links the failure, the success, and the session creation. They then attempt to log a password through the logging function and confirm it is absent from the output. This demonstrates both correlation and redaction.

A second scenario generates twenty failed logins and confirms that a simple counting rule identifies the burst. The tester records the rule output as illustrative evidence from the local lab. They then confirm that no password value appears anywhere in the generated events.

A third scenario checks that an administrator cannot edit existing log lines. In the local lab this is simulated by writing to an append-only file and confirming that a rewrite attempt fails. This makes the integrity property concrete.

### 11.17 Closing thought

A good log is a quiet asset until an incident occurs. Design it before you need it.

### 11.18 Final note

Review a real log line with a teammate and ask whether it answers who, where, what, and when. If any answer is missing, the schema needs work.

### 11.19 Closing remark

When an incident happens, the quality of the log decides the speed of the answer. Build it for that day, not for the convenience of today's debugging.

### 11.20 Final thought

Review the log schema with the people who will investigate incidents. Their questions should shape the fields you keep.

### 11.21 Final reminder

Include at least one failure event in every test. A log that only shows successes is usually missing the data needed for detection.

### 11.22 Final note

Test the alert path, not just the log write. An event that never reaches a rule protects nobody.

### 11.23 Final thought

A clean log costs little to produce and is priceless during an incident. Build it once and keep it clean.

### 11.24 One more point

Write the schema down and version it. When a field is added, review whether it can ever carry a secret.

## Summary

Authentication logging records decisions and context in structured events without secrets. Use an allowlist of fields, propagate request identifiers, cover every factor and recovery path, and protect the log store.

## References

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A09 Security Logging and Alerting Failures](https://owasp.org/Top10/2025/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/publications/detail/sp/800-92/final) — NIST, September 2006. Accessed 2026-11-26.
