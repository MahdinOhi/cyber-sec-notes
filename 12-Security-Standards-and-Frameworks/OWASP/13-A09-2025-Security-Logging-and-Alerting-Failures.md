---
title: A09 2025 Security Logging and Alerting Failures
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - top-10
  - logging
  - alerting
  - monitoring
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/
  - https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
  - https://owasp.org/www-project-web-security-testing-guide/
---

# A09:2025 Security Logging and Alerting Failures

> [!info]+ Key idea
>
> Security logging and alerting failures mean attacks are not recorded, not noticed, or not acted upon. The 2025 name stresses alerting because logs without a response have little value.

## Position and Data

A09 stays ninth. The 2025 name changes from Security Logging and Monitoring Failures to Security Logging and Alerting Failures. OWASP maps five Common Weakness Enumerations (CWEs) to it. The average incidence rate is 3.91% and the maximum is 11.33%. The data includes about 260,000 occurrences and only 723 related common vulnerabilities and exposures (CVEs). The average weighted exploit score is 7.19 and the average impact score is 2.65.

The low CVE count reflects how hard this category is to test automatically. For the third edition, the community survey placed it in the list. OWASP notes that it can be very impactful for visibility, incident alerting, and forensics.

Notable weaknesses are CWE-117 Improper Output Neutralization for Logs, CWE-221 Information Loss or Omission, CWE-223 Omission of Security-relevant Information, CWE-532 Insertion of Sensitive Information into Log File, and CWE-778 Insufficient Logging.

## Definition

A logging and alerting failure occurs when an application does not record a security-relevant event, records it poorly, records it in a way that can be tampered with, or fails to turn it into action.

The category covers a chain. An event happens in the application. The application writes a record. The record reaches a log store. A rule detects a pattern. An alert reaches a person or a system. A playbook guides the response. A failure at any link breaks the chain.

The 2025 rename emphasizes the last links. A team can collect perfect logs and still miss an intrusion if no one is notified. Great logging with no alerting is of minimal value.

## Root Cause

The root cause is treating logging as a debugging tool rather than a security control.

Developers often log successful logins but not failed ones. They record errors without user or source context. They write messages in free text that a log system cannot parse. They log sensitive data such as passwords, tokens, or personal information. They store logs only on the local machine, where an attacker can delete them.

Alerting fails for different reasons. No threshold is defined. Thresholds produce so many false positives that analysts ignore them. The alert arrives but no playbook says what to do. The on-call rotation does not receive it. The rule was written for an older version of the application and no longer matches.

Exceptional conditions also break logging. If an error is not detected by the application, there is no event to record. This links A09 to [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]].

## Attack Surface

- Authentication events, including failed logins and account lockouts.
- Authorization failures and access to protected resources.
- Input validation failures and rejected requests.
- High-value transactions such as payments and data exports.
- Administrative actions and configuration changes.
- Log files themselves, which may be readable or writable by an attacker.
- Log injectors, such as a user name containing newline characters.
- Alert rules and their thresholds.
- Log retention and backup settings.

## Technical Mechanism

The diagram below shows the alerting chain and common failure points.

```mermaid
flowchart TD
  E["Security event occurs"] --> APP["Application writes event"]
  APP --> F1["Event omitted or unclear"]
  APP --> L["Central log store"]
  L --> F2["Logs local only or mutable"]
  L --> R["Detection rule"]
  R --> F3["No threshold or too many false positives"]
  R --> AL["Alert delivered"]
  AL --> P["Playbook and response"]
  H["Honeytoken record accessed"] --> AL2["Near-zero false positive alert"]
```

Events can be omitted at the application. Logs can stay local or be mutable. Rules can be missing or noisy. Delivery can fail. The honeytoken path shows a stronger design: a record that no legitimate user should access, so any access is a high-confidence signal.

## Vulnerable Local Example

The following Python script writes unstructured logs, includes sensitive data, and uses raw user input. It uses synthetic values.

Purpose: show common logging mistakes. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
def login_attempt(username, password, success):
    with open("app.log", "a", encoding="utf-8") as handle:
        if success:
            handle.write("login ok for " + username + "\n")
        else:
            handle.write("login failed " + username + " " + password + "\n")

login_attempt("alice", "SyntheticPass1", False)
```

The failure branch writes the password into the log. It uses free text that is hard to parse. It omits source address and time. A username containing a newline could create a forged log entry. There is no alerting.

Expected output format: a line in app.log containing a synthetic password. Security considerations: use synthetic credentials only and delete the local file after the exercise. Limitations: a real system has a log shipper and a detection platform. Testing method: run the script and inspect the file to confirm the password appears; that is the flaw.

## Secure Local Example

The corrected version writes structured JSON, excludes secrets, and neutralizes control characters.

```python
import json
from datetime import datetime, timezone

def clean(value):
    return "".join(ch for ch in value if ch.isprintable())

def write_event(path, event_type, username, success, source):
    event = {
        "time": datetime.now(timezone.utc).isoformat(),
        "type": event_type,
        "subject": clean(username)[:64],
        "success": bool(success),
        "source": clean(source)[:64]
    }
    with open(path, "a", encoding="utf-8") as handle:
        handle.write(json.dumps(event, sort_keys=True) + "\n")

write_event("app.log", "login", "alice", False, "127.0.0.1")
```

`clean` removes non-printable characters so a user name cannot inject a newline. The event is a JSON object with a time, type, subject, success flag, and source. Passwords and tokens are absent. A log management system can parse the record.

Expected output format: one JSON object per line. Limitations: a text file is still local and mutable. Production should append to an append-only store and ship to a central system with restricted access. Testing method: pass a user name with a newline and confirm it does not create a second line.

## Alerting Rule Example

A simple local check counts failures in a window.

```python
from collections import deque

WINDOW_SECONDS = 60
THRESHOLD = 5
failures = deque()

def record_failure(now):
    failures.append(now)
    while failures and now - failures[0] > WINDOW_SECONDS:
        failures.popleft()
    return len(failures) >= THRESHOLD

print(record_failure(100))
```

The deque keeps timestamps within a sliding window. Once five failures occur in a minute, the function signals an alert. Expected output format is a boolean. Limitations: the function uses synthetic time values and needs a shared store across processes. Testing method: call it five times within the window and confirm the fifth returns true.

## Detection

Detection of logging failures is itself a review activity. Ask the following questions.

Are all login, access control, and server-side validation failures logged with user context? Are security controls logged whether they succeed or fail? Is the log format machine-consumable? Is log data encoded to prevent injection? Do transactions have an audit trail with integrity controls? Are log files protected from tampering and backed up? Are alert thresholds defined and tested? Do scans and penetration tests trigger alerts? Are too many false positives drowning out real events? Is there a playbook for each alert?

A useful test is to run a local dynamic scanner and then check whether the application produced detectable events. If nothing appears, the logging chain is broken.

## Testing in a Local Lab

1. Fail a login and confirm an event with subject and source is written.
2. Pass a user name with a newline and confirm no forged entry appears.
3. Confirm that passwords and tokens never appear in logs.
4. Delete or modify a local log file and confirm tampering would be detected in a real append-only store.
5. Trigger five failures quickly and confirm an alert condition.
6. Confirm a successful high-value transaction produces an audit record.
7. Confirm a local scan produces events.
8. Verify that the alert has a documented response step.

Use [[32-ZAP|ZAP]] locally to generate traffic. Keep all tests inside the local environment.

## Mitigation and Controls

OWASP recommends the following.

- Log all login, access control, and server-side validation failures with enough context to identify suspicious accounts. Retain records long enough for delayed analysis.
- Log every security control, success and failure.
- Generate logs in a format that log management solutions can consume.
- Encode log data correctly to prevent injection into logging systems.
- Give transactions an audit trail with integrity controls such as append-only tables.
- Roll back errors and fail closed.
- Issue alerts when the application or its users behave suspiciously.
- Establish monitoring and alerting use cases with playbooks for the security operations center.
- Add honeytokens as traps with almost no false positives.
- Consider behavior analysis to reduce false positives.
- Adopt an incident response plan such as NIST Special Publication 800-61 revision 2 or later.

OWASP ModSecurity Core Rule Set and the Elasticsearch, Logstash, and Kibana stack are mentioned as supporting tools.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-117 | Improper output neutralization for logs | Encode untrusted values before writing |
| CWE-221 | Information loss or omission | Complete event schema |
| CWE-223 | Omission of security-relevant information | Log security decisions |
| CWE-532 | Sensitive information in log file | Data classification and redaction |
| CWE-778 | Insufficient logging | Defined event catalog and retention |

These weaknesses map to ASVS V16 Security Logging and Error Handling; see [[27-ASVS|ASVS]].

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in logging and alerting failures. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a local application that writes free-text logs to a file and never reads them A tester submits a user name containing a newline and creates a forged log entry. A second test triggers ten failed logins and confirms that no alert is produced. A third test finds a password written into a log line. The events exist, but the chain from event to response is broken.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For logging and alerting failures, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. logging and alerting failures matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

## Common Misconceptions

A finding does not prove negligence. It usually proves that a decision was not visible to the team. A standard tool will not find every issue, because tools find patterns they have been taught. Documentation is not enforcement. Fixing one endpoint does not fix a category; the fix belongs in a shared policy. Severity is not fixed: the same weakness in a lab and in a payment system has different consequences.

## Practice Exercises

1. Write a one-page threat model for the local scenario. Name the asset, actor, boundary, and control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm a test catches it.
5. Write an exception record with an owner and an expiry date.
6. Explain the control to a colleague who has not read this note.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for logging and alerting failures. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]], [[05-A01-2025-Broken-Access-Control|A01]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. logging and alerting failures matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on logging and alerting failures.

The first is that a finding proves negligence. It usually proves that a decision was not visible to the team. A clearer process would have surfaced the decision earlier.

The second is that a standard tool will find the issue. Tools find patterns they have been taught. Root causes that depend on business context often need a human test. A scanner result is a lead, not a verdict.

The third is that documentation is the same as enforcement. A written rule that no code checks is a statement of intent. It is useful, but it is not a control.

The fourth is that fixing one endpoint fixes the category. A category is a class of root causes. A fix belongs in a shared component or policy so that other endpoints inherit it.

The fifth is that severity is fixed. The same weakness in a personal lab and a payment system has different consequences. Risk depends on the asset and the exposure.

## Practice Exercises

Use a local environment for all exercises. Do not scan a system you do not own.

1. Write a one-page threat model for the local scenario described earlier. Name the asset, the actor, the boundary, and the control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm that a test catches it.
5. Write an exception record for a case where the control must be bypassed. Include an expiry date.
6. Explain the control to a colleague who has not read this note. If they cannot describe the boundary, the explanation needs work.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for logging and alerting failures: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]], [[05-A01-2025-Broken-Access-Control|A01]].

## Common Mistakes

- Logging successes but not failures.
- Writing passwords, tokens, or personal data into logs.
- Using free text that a machine cannot parse.
- Storing logs only locally.
- Building alerts with no playbook.
- Allowing false positives to reach a level that analysts ignore.
- Assuming that installing a log platform completes the work.

## Relationship to Other Notes

A09 connects to [[05-A01-2025-Broken-Access-Control|A01]] through access control failures, to [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]] through error detection, and to A02 through log configuration. A related API risk appears in the 2019 API list; the 2023 API list no longer has a dedicated logging category, so teams should apply A09 to APIs as well.

## Summary

Logging and alerting failures hide attacks. The remedy is a defined event catalog, structured and encoded records, protection against tampering, tested alert thresholds, honeytokens, and playbooks that turn alerts into action.

## References

- [OWASP Top 10 2025: A09 Security Logging and Alerting Failures](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Application Logging Vocabulary Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Application_Logging_Vocabulary_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Proactive Controls: Logging and Monitoring](https://top10proactive.owasp.org/archive/2024/the-top-10/c9-security-logging-and-monitoring/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP ModSecurity Core Rule Set](https://coreruleset.org/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST Special Publication 800-61 Revision 2 Incident Response](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [CWE-778 Insufficient Logging](https://cwe.mitre.org/data/definitions/778.html) — MITRE. Accessed 2026-11-27.
