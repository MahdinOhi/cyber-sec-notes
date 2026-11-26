---
title: A09 2025 Security Logging and Alerting Failures
aliases:
  - A09 Security Logging and Alerting Failures
  - Security Logging and Alerting Failures
tags:
  - web-security
  - owasp
  - logging
  - monitoring
  - detection
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A09:2025 Security Logging and Alerting Failures

Security Logging and Alerting Failures stays at ninth place in the 2025 OWASP Top 10. The name changed from Security Logging and Monitoring Failures in 2021 to emphasize that logs must trigger action. OWASP states that great logging with no alerting is of minimal value during an incident. The category holds five Common Weakness Enumerations (CWEs) and is always underrepresented in testing data. It was voted into the list by the community survey. This note explains what to log, how to alert, and how failures undermine detection and response.

> [!info]+ Key idea
>
> Logging records what happened. Alerting makes someone act on it. This category fails when security events are not recorded, are recorded poorly, or never trigger a response. Without both parts, a breach can continue unnoticed.

## Fundamentals

### Why logging matters

A web application produces many events: logins, authorization decisions, transactions, errors, and administrative changes. Security teams need those records to detect attacks, to understand incidents, and to meet legal obligations. Logs are also evidence. Forensics work depends on accurate, tamper-resistant records.

> [!important]+ Verified fact
>
> The 2021 name was Security Logging and Monitoring Failures. The 2025 name is Security Logging and Alerting Failures. The rank and core scope are unchanged. The rename stresses that logging without alerting has little value. See [[OWASP-Top-10-2021-to-2025-Comparison]].

### What counts as a security event

- Successful and failed authentication.
- Password changes and recovery requests.
- Authorization denials and privilege changes.
- Access to sensitive records.
- Administrative actions and configuration changes.
- Input validation failures that suggest attacks.
- Outbound network requests in server-side features.
- Errors and exceptional conditions.
- Session creation, rotation, and termination.

### Logging versus monitoring versus alerting

Logging is the act of writing records. Monitoring is the continuous observation of systems and logs. Alerting is the generation of a notification that demands action. A system can have all three, or only the first. This category fails at any point in the chain.

### Terminology

- Log (a record of an event).
- Event (something that happens in a system).
- Alert (a notification that an event or pattern needs attention).
- Detection engineering (the practice of building reliable detection rules).
- False positive (an alert that does not indicate a real problem).
- False negative (a real problem that produces no alert).
- Tamper resistance (a property that makes logs hard to alter).
- Correlation (linking events across systems into one story).

## Technical internals

### A logging pipeline

The diagram below shows a typical pipeline from application to response.

```mermaid
flowchart TD
  App["Application events"] --> Emit["Structured log emitter"]
  Emit --> Collect["Log collector"]
  Collect --> Store["Central store"]
  Store --> Rule["Detection rules"]
  Rule --> Alert["Alert to on-call"]
  Alert --> Triage["Triage and response"]
  Store --> Retain["Retention and integrity"]
  App --> Fail1["Failure: event not logged"]
  Emit --> Fail2["Failure: sensitive data in log"]
  Rule --> Fail3["Failure: no rule or rule ignored"]
```

Each failure node is a common weakness. An event may never be emitted. It may be emitted with sensitive data such as a password or a full token. It may reach the store with no rule to interpret it. Or a rule may fire into a channel nobody watches.

### Structured logging

Structured logs use a consistent format such as JSON, with named fields. This makes automated analysis possible. A useful event includes a timestamp in a standard format, an event type, a source, a subject such as a user identifier, a result such as success or denial, and a correlation identifier that ties related events together.

Avoid logging secrets, passwords, full tokens, or sensitive personal data. If a value is needed for correlation, log a hash or a truncated identifier. Sanitize user-controlled strings to prevent log injection, where an attacker inserts newlines to forge entries.

### Log integrity and retention

Logs must be written to a store that the application cannot alter. A central log service with append-only access limits an attacker's ability to erase evidence. Retention policies define how long records are kept and balance investigation needs against storage cost and privacy rules. Time synchronization across systems matters because correlation depends on consistent timestamps.

### Alerting design

A good alert is specific, actionable, and tuned. Specific means it points to a real behavior, such as repeated failed logins followed by a success. Actionable means the recipient knows what to do. Tuned means false positives are low enough that alerts are not ignored. Route alerts by severity and ensure an owner exists for each route.

Include the context an analyst needs: which account, which source, which resource, and which time window. Avoid dumping secrets into alerts. Test rules regularly with synthetic events.

## Security analysis

### Threat model

The attacker may try to avoid logging, to flood logs with noise, or to erase evidence after compromise. A common tactic is to generate many low-severity events so that a real attack is hidden. Another is to insert crafted strings into logs to confuse analysts. Prerequisites are access to the application and knowledge of what it logs.

The attack surface includes every event path, the log transport, the central store, and the alert routing configuration.

### Impact

- Undetected credential attacks and account takeover.
- Undetected data exfiltration.
- Inability to reconstruct an incident after discovery.
- Failure to meet regulatory or contractual logging duties.
- Wasted analyst time from noisy or false alerts.

### Detection of logging failures

1. Trigger a known event in a local lab and confirm it appears in the store.
2. Check that events contain the fields an analyst needs.
3. Search logs for sensitive values that should not be present.
4. Attempt log injection with a newline in a dummy input.
5. Confirm that alert rules fire on synthetic events.
6. Verify that alerts reach an owned channel.
7. Check that the application cannot delete or modify stored logs.

> [!warning]+ Safety boundary
>
> Use synthetic events in a local lab. Do not generate real security alerts that page production teams.

### Prevention principles

1. Log all security-relevant events with structured fields.
2. Never log secrets or sensitive personal data.
3. Sanitize user input in log messages.
4. Centralize logs with restricted, append-only access.
5. Synchronize time across systems.
6. Build tuned alerts with clear owners.
7. Test detection rules regularly.
8. Define retention that supports investigation and privacy duties.

## Practical implementation

### Vulnerable and secure logging in Python

```python
# Vulnerable illustrative logging for a local lab only.
import logging

def login_vulnerable(username, password):
    logging.info("login attempt user=%s password=%s", username, password)
    # Password is recorded; user input is not sanitized.
```

```python
# Secure alternative with structured, sanitized fields.
import logging
import json

logger = logging.getLogger("auth")

def safe_field(value: str) -> str:
    return value.replace("\n", "\\n").replace("\r", "\\r")

def login_secure(username, password, result):
    event = {
        "event": "login_attempt",
        "user": safe_field(username),
        "result": result,
        "source": "lab",
    }
    logger.info(json.dumps(event))
```

Explain the code. The vulnerable version writes the password into the log and includes unsanitized input, which permits forged lines. The secure version emits a structured JSON event, sanitizes newlines, and records only the result, not the credential. Dependencies are Python 3.11 standard library. Expected output is a one-line JSON event for each attempt. Security implication: logs are useful only when they contain the right data in a safe form. A common error is logging an entire request object that contains headers with tokens. Verify by sending a username with a newline in the lab and confirming it stays on one line.

### A simple detection rule concept

```yaml
# Illustrative detection rule for a local lab SIEM.
rule_id: LAB-AUTH-001
title: Repeated failed logins then success
event_type: login_attempt
conditions:
  result: failure
  count_ge: 5
  window_seconds: 300
  group_by: user
followed_by:
  result: success
  window_seconds: 120
severity: high
```

Explain the configuration. The rule looks for at least five failures for one user within five minutes, followed by a success within two minutes. Grouping by user focuses the signal. The severity drives routing. Prerequisites are a local log pipeline that supports such rules. Expected output is one alert when the pattern occurs. Security implication: sequence rules reduce noise compared with counting failures alone. A common error is setting a threshold so low that normal user mistakes trigger alerts. Verify by replaying synthetic events in the lab.

### Verifying logs with curl and grep locally

```bash
curl -sS -X POST http://127.0.0.1:8000/login -d "user=lab&pass=wrong" >/dev/null
grep "login_attempt" ./lab-events.log | tail -n 3
```

Purpose: the first command sends a local dummy login. The second reads the last three matching events from a local log file. Prerequisites are a local server and log file. Expected output is illustrative JSON lines with the event fields. Security implication: confirming that an event is written closes the loop between code and detection. A common error is checking only application stdout instead of the central store. Verify that the `result` field shows failure and that no password appears.

## Advanced topics

### Detection engineering

Mature teams treat detection rules as code. They version rules, test them against synthetic data, and review false positive rates. A rule without a test is fragile. Map rules to techniques and to the categories they detect. Track coverage so that a new feature does not arrive without logging.

### Privacy and logging

Privacy rules limit what you may record. Keep identifiers minimal and justify each field. Apply access controls to the log store. Define retention that supports investigations but does not keep data indefinitely. Anonymize or hash values where possible.

### Incident response connection

Good logging shortens every phase of response. Detection time falls when alerts are reliable. Investigation succeeds when events contain context. Containment improves when you know which accounts and systems were touched. Logging failures therefore amplify every other category.

### Relationship to other categories

Logging failures overlap with A01 when an access denial is not recorded, with A07 when failed logins are not alerted, and with A10 when errors are swallowed silently. Map to A09 when the root cause is missing or ineffective recording and alerting.

## Summary

A09:2025 Security Logging and Alerting Failures covers missing events, poor log content, absent rules, and alerts nobody acts on. The 2025 name stresses alerting. The durable fix is structured security logging, sanitized fields, centralized tamper-resistant storage, tuned alerts with owners, and regular testing. Forensics depth belongs in `09-Digital-Forensics/`.


## Review questions with worked answers

Question one. What changed in the 2025 name? Monitoring became Alerting. OWASP emphasises that logs must trigger action.

Question two. How many CWEs are in the category? Five. It is always underrepresented in data and was promoted by the community survey.

Question three. What fields belong in a security log event? A standard timestamp, an event type, a source, a subject, a result, and a correlation identifier.

Question four. Why sanitize user input before logging it? To prevent log injection, where a newline in input creates a forged log entry.

Question five. Why must an application not be able to modify its logs? An attacker who gains access may try to erase evidence. Append-only central storage limits that ability.

Question six. What is a false negative in detection? A real attack that produces no alert. It is more dangerous than a false positive because nobody investigates.

## Extended scenario: an authentication log review

A login endpoint records a message that includes the submitted username and password. The password is now stored in plain text in the log store. The fix removes the credential and emits a structured event with the username, result, source, and correlation identifier. Sanitize the username so a newline cannot create a second line.

Next check alerting. Five failed logins followed by a success should generate a high-severity event. Route it to an owned channel. Test the rule with synthetic events so that no real user is paged. Record the rule version and its owner.

```python
# Illustrative structured security event for a local lab.
import json

def emit(event_type, subject, result, correlation):
    record = {
        "event": event_type,
        "subject": subject.replace("\n", "\\n"),
        "result": result,
        "correlation": correlation,
    }
    print(json.dumps(record))
```

Explain the code. The function builds a JSON event and sanitizes the subject. Dependencies are Python 3.11 standard library. Expected output is one JSON line. Security implication: structured fields make detection rules reliable. A common error is logging a formatted string with secrets. Verify with a subject containing a newline in the lab.

## Extended scenario: detecting log injection

A tester submits a username containing a newline and a forged log line. If the application writes raw text, the log now contains an entry that did not happen. The fix is structured logging with sanitized values. Use a JSON formatter so that a newline is escaped rather than interpreted.

Check downstream tools as well. A log viewer that renders raw text may still display escapes confusingly. Keep the store append-only and restrict write access. Alert on events with unexpected control characters.

## Extended scenario: retention and privacy

Logs are valuable for investigations but contain personal data. Define retention that supports the likely investigation window and meets privacy duties. Restrict access to the store. Hash or truncate identifiers where full values are unnecessary. Document the policy and review it with the privacy team.

## Extended scenario: measuring alert quality

Track how many alerts are true positives, false positives, and false negatives found later. A rule with many false positives will be ignored. A rule with false negatives gives false assurance. Tune thresholds with synthetic data. Review rules when a feature changes, because new event types can break a rule silently.

## Extended scenario: mapping the finding

Missing logs and missing alerts both map to A09:2025 Security Logging and Alerting Failures. A verbose error that leaks internals maps to A02 when it is a setting or A10 when it is an error path. An access denial that is not logged can map to A01 and A09. Choose the primary root cause and note the secondary category.

## Final notes

Logging records events. Alerting turns them into action. Emit structured security events without secrets, centralize them with restricted access, synchronize time, build tuned rules with owners, and test regularly. Good logging shortens every phase of incident response.


## Extended questions and scenarios

Question seven. What is the difference between a log and an alert? A log is a record. An alert is a notification that triggers action. A system can have one without the other.

Question eight. Why do logs need a correlation identifier? So events from several systems can be linked into one incident story. Without it, an analyst must guess which events belong together.

Question nine. What is log injection? Inserting newlines or control characters into a log message through user input to forge entries. Sanitize fields and use a structured format.

Question ten. Why must logs be append-only? An attacker who gains access may try to erase evidence. A central store with restricted write access limits that.

## Extended scenario: an incident timeline

An incident response team needs to reconstruct a breach. The application logs authentication events, authorization denials, and administrative changes. Each event has a standard timestamp, a subject, a result, and a correlation identifier. The team can trace the attacker's first failed logins, the successful login, the data reads, and the privilege change. Without those records, the team cannot know what was taken.

The same data would be useless if no alert fired. A rule detects repeated failures followed by success and pages the on-call analyst. The rule has an owner and is tested with synthetic events. Logging and alerting together shorten detection and response.

## Extended scenario: alert tuning

A rule fires on every failed login. Analysts ignore it because most failures are users mistyping passwords. The team changes the rule to look for a sequence of failures followed by a success. False positives fall. The rule now identifies a behavior that matters.

A different rule never fires because a log field name changed during a framework upgrade. Synthetic tests catch this. Run them after every deployment that touches logging. A rule without a test is fragile.

## Extended scenario: privacy constraints

Logs contain personal data in the subject field. The privacy team requires minimisation. The application hashes user identifiers in logs and keeps a mapping in a restricted store. Retention is limited to the investigation window. Access to logs is granted to a small group. These choices preserve investigative value while reducing exposure.

## Extended scenario: alert routing

An alert has no owner. It goes to a shared mailbox that nobody reads. The fix assigns an owner and a severity. High severity events page on call. Medium severity events create a ticket. Low severity events feed a dashboard. Each route has a documented response expectation.

## Extended scenario: mapping the finding (continued)

A missing authentication log maps to A09:2025. A log that contains a password also maps to A09 because it violates safe logging practice, and may also touch A04 Cryptographic Failures. An error that is swallowed without a record touches A10. Choose the primary category from the root cause and note the secondary. Use the verified 2025 names.

## Final notes (continued)

Logging records what happened. Alerting makes someone act. Emit structured events without secrets, sanitize user input, centralize with append-only access, synchronize time, build tuned rules with owners, and test after changes. Good logging supports every phase of response.

## References

- [OWASP Top 10:2025 A09 Security Logging and Alerting Failures](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Logging Vocabulary Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. 2006. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation. Accessed 2026-11-26.
- [CWE-778: Insufficient Logging](https://cwe.mitre.org/data/definitions/778.html) — MITRE. Accessed 2026-11-26.
