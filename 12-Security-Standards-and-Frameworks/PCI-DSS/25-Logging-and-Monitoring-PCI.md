---
title: Logging and Monitoring PCI
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - logging
  - monitoring
  - audit-trails
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-92
---

# Logging and Monitoring PCI

> [!info]+ Key idea
>
> Logging and monitoring turn security controls into evidence and detection. PCI DSS requires audit trails for access to system components and cardholder data, synchronized time, protected logs, regular review, and defined retention.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording and applicability.

## Introduction

A control that is not logged cannot be investigated. A log that is not reviewed cannot detect an attack. PCI DSS treats logging as a requirement in its own right, not as an optional improvement. The intent is to make every access to cardholder data attributable and to give the organization a chance to notice misuse before an assessor, a customer, or a regulator does.

This note explains what to log, how to protect logs, how to keep time consistent, how to review events, and how to retain records. It connects to [[34-File-Integrity-Monitoring]] for change detection and [[36-Compliance-Evidence-Inventory]] for evidence handling. The focus is payment security. General log analysis techniques belong in the digital forensics domain.

## Historical background

Early security standards treated logging as a checklist item: enable audit logs and keep them. Experience showed that this was insufficient. Logs were often unreadable, unsynchronized, or stored on the same compromised host. Attackers routinely cleared or altered logs to hide their activity.

Modern guidance reframes logging as a detection capability. The emphasis moved from "logs exist" to "logs are trustworthy and reviewed." Payment security followed the same path. Current expectations include protects-logs-against-modification, synchronizes-clocks, and reviews-events-regularly themes. The exact wording and effective dates belong in the official standard.

## Core concepts

- Audit trail. A chronological record of events that can be used to reconstruct activity.
- Event. An observable action, such as a login, a file change, a configuration update, or a database query.
- Log source. The system that generates an event: an operating system, an application, a database, a network device, or a security tool.
- Time synchronization. The practice of setting all systems to a common time source so events can be correlated.
- Log integrity. Assurance that a log has not been altered after creation.
- Log aggregation. Collecting logs from many sources into a central platform.
- Alert. A notification that a defined condition occurred.
- Retention. Keeping logs for a defined period, with a subset readily available for investigation.

> [!important]+ Logs are evidence
>
> Treat logs as evidence, not as debugging output. An event that matters during an incident must be recorded with enough detail to identify who acted, what they did, when, and from where. Missing fields turn an investigation into guesswork.

## What to log

A useful logging policy starts with the events that matter most in a payment environment.

- Authentication events. Successful and failed logins, account lockouts, password changes, and multi-factor authentication challenges.
- Authorization changes. Role assignments, privilege escalation, and changes to access control lists.
- Access to cardholder data. Queries, exports, administrative views, and bulk reads against databases holding account data.
- Administrative actions. Configuration changes, user creation, firewall rule updates, and service restarts.
- Application events. Checkout requests, authorization calls, declines, retries, and error conditions that touch card data.
- Security tool events. Antivirus actions, intrusion detection alerts, file integrity changes, and vulnerability scan activity.
- System events. Startup, shutdown, time changes, and log service failures.

Each record should include a timestamp, the source system, the account or process, the source address, the action, the target object, and the outcome. Use consistent field names so automated analysis works.

> [!warning]+ Never log sensitive authentication data
>
> Logs must not contain full track data, card verification codes, PINs, or PIN blocks. Debug modes and error handlers often capture request bodies that include these values. Disable such capture in payment paths and add tests that scan logs for card-shaped data.

## Architecture of a logging system

A payment logging design separates generation, transport, storage, and analysis. The separation matters because an attacker who compromises an application server should not be able to erase its logs.

```mermaid
flowchart TD
    A["CDE application server"] -->|"syslog over TLS"| B["Log collector"]
    C["CDE database"] -->|"audit records"| B
    D["Firewall"] -->|"flow and deny events"| B
    E["File integrity agent"] -->|"change events"| B
    B --> F["Write-once log store"]
    F --> G["SIEM correlation engine"]
    G --> H["Alert queue"]
    G --> I["Daily review workspace"]
    I --> J["Exception and incident records"]
    K["NTP time source"] --> A
    K --> B
    K --> D
```

The diagram shows multiple sources forwarding to a central collector over an encrypted channel. The collector writes to a store that resists modification. A security information and event management (SIEM) engine correlates events, feeds an alert queue, and supports daily review. A Network Time Protocol (NTP) source synchronizes clocks. Notice that no source writes directly to a local file that an attacker could delete without a copy reaching the collector.

## Time synchronization

Correlation fails when clocks disagree. If a firewall records an event at 10:05 and the application records it at 10:01, an analyst may conclude the events are unrelated. Synchronize every CDE component, network device, and log collector to an approved time source. Record the time zone and use a consistent format such as Coordinated Universal Time.

Monitor time drift. An unexpected clock jump may indicate an attack or a misconfigured time daemon. Log time synchronization changes themselves. Some systems use authenticated time protocols to prevent an attacker from shifting clocks. Evaluate whether that level of assurance is appropriate for the environment.

## Protecting logs

Protection has three parts: access control, integrity, and separation.

- Access control. Only authorized personnel can read logs. Fewer people can write or delete them. Administrative log actions are themselves logged.
- Integrity. Use append-only storage, write-once media, or cryptographic hashing of log segments. Record hashes in a separate system so an attacker cannot recompute them.
- Separation. Store logs on a system outside the CDE where possible. The collector should not depend on accounts that exist only on monitored hosts.

Forward logs promptly. If a host is compromised, an attacker may stop the agent before deletion. A short forwarding interval reduces the window.

> [!note]+ Retention practice
>
> Payment guidance commonly cites twelve months of audit log retention with at least three months immediately available for review. Treat those numbers as widely used program targets and verify the exact current requirement and any applicability conditions in the official standard. Document the chosen retention period in policy and configure the platform to match.

## Review and alerting

Collection without review is storage. Establish two review paths.

- Routine review. A person or automated job examines priority events each business day. Record what was reviewed, by whom, and what was found. Even a clean review needs a record.
- Alert-driven review. Define rules that generate an alert on high-value conditions: repeated failed logins, a new administrative account, a bulk export from a card data table, a disabled logging service, or a file integrity change on a critical binary.

Tune alerts to reduce noise. A rule that fires constantly will be ignored. Start with a small set of high-confidence rules and refine them with feedback. Track mean time to acknowledge and mean time to resolve as operational metrics.

## Practical log checks

The following Python snippet parses a synthetic authentication log and flags repeated failures. It is illustrative and NOT_TESTED.

```python
from collections import Counter
from pathlib import Path

# Synthetic log triage helper.
LOG = Path("synthetic_auth.log")
THRESHOLD = 5

failures = Counter()
with LOG.open(encoding="utf-8") as handle:
    for line in handle:
        if "FAILED_LOGIN" in line and "user=" in line:
            user = line.split("user=", 1)[1].split()[0]
            failures[user] += 1

for user, count in failures.items():
    if count >= THRESHOLD:
        print(f"ALERT user={user} failed_logins={count}")
```

Purpose: surface accounts with repeated failed logins. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Input format: text lines containing `FAILED_LOGIN` and `user=<name>`. Execution: `python triage_logs.py` with the log file in the same directory. Expected output: an `ALERT` line for each account at or above the threshold. Error handling: a missing file raises `FileNotFoundError`; add explicit handling in a production tool. Security considerations: use synthetic logs only; do not copy customer data into test fixtures. Limitations: the parser assumes a fixed format and ignores time windows; a production detector should group by time and source address. Testing method: create a synthetic log with six failures for one user and confirm an alert appears.

## Log data model and normalization

Sources produce logs in different shapes. A firewall emits a flow record. A database emits a structured audit event. An application writes a text line. To correlate them, normalize them into a common data model with a small set of fields: event time, source system, actor, action, target, outcome, source address, and session or correlation identifier.

Normalization happens in the collector or in the SIEM. Keep the original record alongside the normalized version so nothing is lost in translation. Record the time zone for every source. Convert to a single reference time at ingestion rather than during analysis.

Do not drop fields you do not need today. An investigator may need a process identifier or a transaction identifier weeks later. Storage is cheaper than a missing field. Balance this against the rule that sensitive authentication data must never be logged, and add a filter at ingestion that rejects known card-data patterns.

> [!warning]+ Sanitize before storage
>
> Build a validation step that detects card-shaped strings in incoming logs and quarantines the record. A single debug line containing a full primary account number can turn a log platform into a card data store and pull the platform into scope.

## Retention architecture and legal holds

Retention policy must be enforced by the platform, not only written in a document. Define tiers: recent logs available for interactive search, older logs in lower-cost storage, and archives retained for the full period. Document the exact periods chosen by the organization and verify them against the current standard and any contractual obligations.

Legal holds override normal deletion. When a hold is applied, the platform must stop purging the affected records and record who requested the hold. A hold that expires must be released with a log entry. Test the hold procedure with synthetic records before it is needed in a real case.

Backup copies of logs also count. If backups are restored, the restored logs must carry the same protection and retention rules. An old backup with weaker access control can undermine the entire program.

## Building a review program

Daily review fails when it is vague. Define the review in concrete terms.

1. Name the reviewer and the backup reviewer.
2. List the event types that must be examined each day.
3. State the time window the review covers.
4. Provide a workspace that shows the relevant events in priority order.
5. Record the review with a date, reviewer, scope, findings, and actions.
6. Escalate any finding that suggests unauthorized access.

Track quality with metrics. Count reviews completed on time, alerts acknowledged within the target window, and findings that led to an incident ticket. A review record with no findings is still valid; a review record that is copied from the previous day is not.

Automate the repetitive part. A scheduled report that lists failed logins, privilege changes, and file integrity alerts gives the reviewer a starting point. Automation cannot replace judgment, but it prevents the reviewer from missing an event buried in noise.

## Worked example: detecting a bulk export

A fictional service provider records an alert when more than five hundred order records are read by one account within ten minutes. The rule fires on a Tuesday evening. The reviewer checks the account and finds a reporting service account that normally reads about fifty records per hour. The reviewer verifies the source address and sees a connection from an unexpected host.

The reviewer opens an incident ticket, preserves the relevant log segments, and notifies the on-call security lead. The investigation shows that a credential was reused after a developer copied it into a test script. The team rotates the credential, adds a rule to block the service account from that host range, and updates the detection threshold. The review record links to the incident ticket and the remediation evidence.

The example shows why logging matters. Without the audit record, the export would have looked like normal traffic. With a tuned rule and a reviewed alert, the organization detected the misuse and produced evidence of the response.

## Relationship to incident response

Logs are the raw material of investigation. When an incident is suspected, preserve the original records before analysis. Copy them to a controlled location, compute hashes, and record who accessed them. The digital forensics domain covers chain of custody in detail. Within PCI DSS work, the key point is that log handling must not destroy evidence.

If a card data breach is suspected, the organization may face additional reporting obligations defined by card brands and regional law. Those obligations depend on role and jurisdiction. Confirm them with the acquiring bank and legal counsel rather than assuming a single rule.

## Failure modes and limits

- Logging disabled during maintenance and never re-enabled.
- Local logs only, with no central copy.
- Unsynchronized clocks that prevent correlation.
- Logs containing sensitive authentication data because of debug settings.
- Alert rules too noisy to be useful.
- Reviews that happen but leave no record.
- Retention configured in policy but not enforced in the platform.
- An attacker with legitimate administrative access who can query card data without triggering a rule.

Logging cannot prevent an authorized user from misusing access. It detects and deters. It also has a blind spot: application-level reads that are not instrumented will not appear. Instrument the data access layer, not just the login layer.

## Common mistakes

- Logging every event and reviewing none of them.
- Storing logs on the monitored host with no off-host copy.
- Forgetting to log time changes.
- Including full PANs in application error messages.
- Assuming a SIEM alert is the same as a review record.
- Changing retention policy without changing platform configuration.
- Ignoring log service health alerts.

## Alert design details

A useful alert has four properties: it detects a specific behaviour, it includes enough context to triage, it reaches a person who can act, and it has a documented response.

- Specific behaviour. "Failed login" is too broad. "Five failed logins for one account from one address in five minutes" is actionable.
- Context. Include the actor, source address, target system, event time, and the rule that fired. An alert without context forces the reviewer to start from zero.
- Routing. Send the alert to a monitored queue with an owner. An alert sent only to an unread mailbox has no value.
- Response. Write a short playbook for each rule. State what to check first, what evidence to preserve, and when to escalate.

Tune rules with data. Run a new rule in observation mode for a week, measure how often it fires and how many are true positives, then set the threshold. Rules that produce many false positives should be rewritten or removed. Keep a rule register with a version, an owner, and a last review date.

Correlation raises detection quality. A single failed login is routine. A failed login followed by a successful login from a new country, followed by a privilege change, is suspicious. A SIEM can express that sequence as a correlation rule. Sequence rules reduce noise because each individual event may be benign.

## Evidence for the assessor

An assessor expects a small set of concrete artifacts. Provide the logging policy, a sample of configuration exports showing what is logged, a screenshot or export of the review workspace, review records with reviewer names, an alert rule register, evidence of time synchronization, and retention settings from the platform. Include a sample incident where a log led to detection, if one exists.

Explain how the evidence maps to the requirement without quoting the standard. For example: "All CDE servers send authentication events to the collector over an encrypted channel; clock synchronization uses the internal time service; daily reviews are recorded in the ticket system; retention is set to the policy period in the platform." Clear, specific statements are stronger than vague claims.

## Log sources in depth

Different sources need different settings. Operating systems provide authentication and audit facilities that must be enabled and directed to the collector. Databases provide native audit features that record structured query language statements and administrative actions. Enable them on the database that holds account data and filter out noise while retaining every access to sensitive tables.

Applications must be instrumented deliberately. Add logging at the points where card data is received, transformed, stored, and transmitted. Log the outcome without logging the value. Use a correlation identifier that follows a transaction across services, so an investigator can reconstruct a single checkout from many log lines.

Network devices provide flow records and deny events. Deny events are especially valuable because they show attempted access from systems that are not supposed to reach the CDE. Security tools provide their own alerts, which should enter the same review queue.

Forwarder health is a control. A silent agent may mean a compromised host or a broken configuration. Monitor for a missing heartbeat and alert on it. The absence of logs is itself an event worth recording.

## Common mistakes in log programs

- Enabling logs but never forwarding them off the host.
- Using local time without a time zone marker.
- Allowing application debugging to write card data to log files.
- Treating a SIEM dashboard as proof that a person reviewed events.
- Setting retention in policy but not in the platform.
- Alerting on every event so that nothing is actionable.
- Ignoring alerts about the logging pipeline itself.
- Deleting logs during incident response instead of preserving them.

Each mistake has a simple countermeasure: centralize, standardize, sanitize, assign, enforce, tune, monitor, and preserve. Write these eight verbs into the logging procedure so they are easy to recall during design reviews.

## Quarterly program review

Review the logging program each quarter with the security owner and the compliance owner. Examine whether every CDE source still forwards logs, whether alert rules remain relevant, whether reviews happened on schedule, and whether retention settings match policy. Test one preservation procedure using synthetic records. Record the findings and assign actions.

This review also helps detect silent failures. A source that stopped forwarding months ago may never have raised an alert if forwarder health was not monitored. The quarterly review is the last line of defence against that class of failure.

## Continuous improvement of logging

Use incidents and near misses to improve the logging program. After each incident, ask which events would have detected it earlier and whether those events were recorded. If the answer is no, add the source or rule. If the data existed but was not noticed, tune the alert or the review process. Record the improvement and the date it was implemented.

Review log volume and cost each quarter. A platform that collects everything may become too expensive to search, which defeats the purpose. Sample low-value sources and keep high-value sources in full. Document the sampling decision so an assessor understands what was excluded.

## Policy and ownership

Write a logging policy that states the objectives, the sources in scope, the retention periods, the review cadence, and the roles. Name an owner for the platform and an owner for the review process. Review the policy annually and after a major incident. The policy is the reference that connects technical settings to governance.

## Common terminology

A few terms help when reading program documents. An event is something that happened. A log is the recorded event. An alert is a notification about a pattern of events. A case is the set of events collected for one investigation. A retention tier is a class of storage with a defined period. An owner is the person accountable for a control. Keep these terms consistent across policy, procedure, and evidence so that an assessor does not have to guess what a word means.

## Summary

Define what to log, record it with consistent fields, synchronize time, protect records from alteration, review them on a schedule, and retain them according to policy. Keep sensitive authentication data out of logs. Treat logs as evidence and connect them to alerting and incident response.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [RFC 5424, The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — Internet Engineering Task Force. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
