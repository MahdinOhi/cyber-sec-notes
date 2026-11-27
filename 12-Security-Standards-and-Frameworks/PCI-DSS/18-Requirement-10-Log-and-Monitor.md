---
title: Requirement 10 — Log and Monitor
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-10
  - logging
  - monitoring
  - siem
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 10 — Log and Monitor

Requirement 10 turns system activity into a record that can be reviewed and investigated. Logging without review produces storage. Review without logging produces guesswork. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Log every access decision and security-relevant event, protect the records from change, synchronize time, review them on a defined cycle, and alert on patterns that indicate an attack.

## Objective

The objective is to log and monitor all access to system components and cardholder data. The organization must decide which events matter, record them consistently, protect the records, retain them, review them, and respond to what they show.

The requirement also expects time synchronization. A log is useful only when timestamps from different systems can be compared. If a server thinks it is Tuesday and the firewall thinks it is Wednesday, an investigator cannot reconstruct the order of events.

## Risk addressed

A breach often goes unnoticed for weeks. Attackers use legitimate credentials, move slowly, and avoid noisy actions. Without logs, an organization cannot tell when the intrusion started, which systems were touched, or what data was taken. The investigation becomes slow and uncertain.

Logs also detect routine problems. A user with an unusual number of failed logins may be experiencing a password attack. A service account that connects from a new address may be compromised. A rule change at 3 a.m. may indicate an insider. A large export from a database may indicate data theft.

Log tampering is part of the threat. An attacker who gains administrative access may try to delete evidence. Logs must be protected from the systems that generate them, usually by sending them to a central platform where the application owner cannot alter them.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Define which events are logged. Include access decisions, authentication attempts, changes to objects and permissions, administrative actions, log clearing, and security alerts.

Record useful detail. Each entry should include a timestamp, the system, the identity, the source, the action, and the result. Never include account data or secrets in the log.

Synchronize time. Use a common time source across in-scope systems. Record the configuration.

Protect logs. Restrict access to the log platform. Send records to a central system that local administrators cannot change. Monitor for gaps or deletion.

Retain logs. Keep records for the period defined by the standard and program. Make recent logs readily available for review and investigation.

Review logs. Assign reviewers, define the frequency, and record what was reviewed and what happened as a result.

Alert on suspicious patterns. Configure detection for repeated failures, unusual privileged use, changes to critical files, and other meaningful signals. Respond to alerts and close them with a record.

Investigate exceptions. An unusual event should be examined and either explained or escalated. An unexplained event is not closed by ignoring it.

## Technical components and interactions

```mermaid
flowchart TD
  A["In-scope systems"] --> B["Local event generation"]
  B --> C["Forwarding agent"]
  C --> D["Central log platform"]
  D --> E["Time synchronization"]
  D --> F["Access restriction"]
  D --> G["Retention policy"]
  D --> H["Scheduled review"]
  D --> I["Alert rules"]
  I --> J["Investigation and closure"]
  H --> J
  J --> K["Dated evidence"]
```

The diagram shows a logging pipeline. Systems generate events, agents forward them, and a central platform stores them. Time synchronization, access restriction, and retention protect the record. Review and alerts produce investigations and evidence.

A central platform is important because it separates the record from the system under investigation. A compromised server can be rebuilt. The central log platform should remain intact. Access to it should be limited to the security team and should itself be logged.

## Implementation guidance

1. Build a log source inventory from the scope. Include servers, network devices, databases, applications, terminals where applicable, and cloud services.
2. Define the event list. Include the events that matter for the environment and the outcomes the standard expects.
3. Configure systems to emit those events. Verify with a test action in a lab.
4. Forward records to a central platform. Confirm that forwarding continues after updates.
5. Enable time synchronization across all sources. Monitor for drift.
6. Restrict access to the platform. Log every administrative action on the log system itself.
7. Set retention according to the standard and policy. Include the period for readily available recent logs.
8. Create review procedures with named reviewers and a defined frequency.
9. Configure alerts for high-value patterns and define response steps.
10. Record reviews, alerts, investigations, and closures with dates.

Log volume is a practical constraint. A platform that receives every debug message becomes slow and expensive. Filter at the source where possible, but keep security-relevant events. Test that a filtered event still reaches the platform. A common failure is a forwarding rule that silently drops an important event class.

Application logging needs care. Developers often add detailed logs for debugging and leave them in production. Those logs may contain account data. Review a sample of application logs for sensitive values. Use a masking function before writing. Requirement 3 covers the data protection side.

## Event taxonomy and data fields

A useful log record answers basic questions. When did it happen? Which system reported it? Which identity was involved? Where did the request come from? What action was attempted? What was the result? A record missing several of these answers is hard to use.

Events can be grouped by purpose. Authentication events show sign-ins, failures, resets, and multi-factor decisions. Access events show reads and writes to protected objects. Change events show modifications to configurations, accounts, and permissions. Administrative events show privileged commands. Integrity events show file changes and security alerts. Log management events show clearing, forwarding failures, and platform access. An event list that covers these groups is easier to defend than an arbitrary collection.

Detail must be balanced with privacy. A log should not contain a primary account number, a verification code, or a password. It can contain a masked value or a synthetic identifier. If a business process requires correlation to a customer, use a token. Application developers should treat logging statements as part of the code review process.

Timestamps should include a time zone or an offset. A record that says 10:00 without a zone is ambiguous during an investigation across regions. Use a consistent format and a common source. Where systems cannot synchronize perfectly, note the known offset.

## Log integrity and centralization

A log is trustworthy only if it cannot be changed quietly. Local logs on a server are vulnerable because an attacker with administrative rights can edit them. Forwarding to a central platform reduces that risk. The platform should accept records but not allow the source system to modify them after the fact.

Access to the platform should be limited. Security analysts need read access. Administrators need enough access to operate it. Every administrative action on the platform should be logged. A log platform that can be cleared by the same team it monitors is a weak design.

Integrity can be checked with hashes or with append-only storage. Some platforms support WORM storage, which prevents modification for a defined period. A periodic check that compares record counts per source finds gaps. An alert when a source stops sending is especially useful. Silence is often more suspicious than a flood of errors.

Backup of the log platform matters. If the platform fails during an incident, the record is lost. Backups should be protected with the same access controls and tested for restore. Retention applies to backups as well as to the live store.

## Alert design and response

Alerts should reflect risk. A good alert names a pattern that matters and includes enough context to act. Repeated failed logins from one source, a privileged login from a new location, a change to a firewall rule, a large database export, and a forwarding failure are useful signals. A generic warning for every error message is noise.

Each alert needs an owner and a response step. The owner decides whether the event is benign, needs investigation, or requires escalation. The response should be recorded in a ticket with a timestamp. A closed alert with no note is weak evidence.

Tuning is normal. An alert that fires constantly on a harmless process should be adjusted rather than ignored. Record the reason for a tuning change. An alert that never fires may be broken. Test alerts periodically with synthetic events in a lab. A test record with a date is good evidence that detection works.

Alert fatigue is a real risk. If analysts receive hundreds of low-value notifications, they will miss the important one. Prefer fewer, meaningful alerts. Use dashboards for context and alerts for action. Measure how many alerts lead to investigation and how many are dismissed. A high dismissal rate suggests poor tuning.

## Relevant systems

Systems include operating systems, applications, databases, web servers, firewalls, routers, switches, identity providers, multi-factor services, point-of-sale platforms, cloud audit services, and the central log platform. Backup of the log platform is also relevant.

Service providers matter. If a provider generates logs on the organization's behalf, the contract should state what is collected, how long it is kept, and how the organization can access it. An attestation may cover the provider's platform but not the customer's visibility into events.

## Evidence to collect

Useful evidence includes the log source inventory, event list, configuration exports, forwarding status reports, time synchronization settings, access controls on the log platform, retention settings, review records, alert definitions, alert response tickets, and a record of log integrity checks.

Evidence should show both collection and action. A platform dashboard that shows all sources reporting is useful. A review record that identifies an event and the follow-up is stronger. A policy that says logs are reviewed with no records is weak.

## How testing works conceptually

An assessor examines the inventory and configurations, samples log records from several sources, checks timestamps for consistency, asks who reviews logs, and reviews a sample of investigations. Exact testing procedure identifiers are not reproduced here.

Internal testing should generate a harmless synthetic event and confirm that it appears in the central platform with the correct timestamp and identity. Try a failed login in a lab and confirm that it is recorded. Review a week of alerts and confirm that each has a disposition. Record the results.

## Common findings

Common findings include an incomplete log source inventory, missing events from a class of systems, no time synchronization, logs stored only on the local host, a log platform that administrators of other systems can alter, retention that is too short, a review checklist with no dates, alerts that are never investigated, and application logs that contain a primary account number.

Another pattern is a forwarding agent that stopped after an update and nobody noticed. A third is a review that only records that logs were reviewed, with no events or outcomes. A fourth is a log platform with no alerting at all.

## Remediation

Remediate by adding missing sources, fixing forwarding, enabling time synchronization, restricting access, and setting retention. Remove sensitive values from application logs. Create review procedures with named owners. Configure alerts for meaningful patterns. Investigate open events and record the outcome.

Track the health of the pipeline. A daily check that confirms each expected source sent events is simple and valuable. An alert when a source stops reporting finds failures before an assessment does. Record the check as evidence.

## Practical example: detecting a synthetic brute-force pattern

Purpose: summarize failed logins from a synthetic log file. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. No real data is used.

```python
LINES = [
    "2026-11-27T10:01:00Z lab-user-1 failed login source=192.0.2.10",
    "2026-11-27T10:01:05Z lab-user-1 failed login source=192.0.2.10",
    "2026-11-27T10:01:09Z lab-user-1 success source=192.0.2.10",
    "2026-11-27T10:02:00Z lab-user-2 failed login source=192.0.2.20"
]

def count_failures(lines):
    counts = {}
    for line in lines:
        if "failed login" not in line:
            continue
        parts = line.split()
        user = parts[1]
        counts[user] = counts.get(user, 0) + 1
    return counts

if __name__ == "__main__":
    for user, count in count_failures(LINES).items():
        if count >= 2:
            print(f"{user}: {count} synthetic failures")
```

Explanation: the script counts failed login lines by user and reports users with two or more failures. The threshold is a lab value. In a real platform, detection would also consider time window, source address, and whether a success followed the failures. The script does not emit any sensitive data.

Execution: save as `log_review.py` and run `python log_review.py`. Expected output format: one line per user with a synthetic failure count. Error handling: malformed lines are skipped when they do not contain the marker. Security considerations: the data is invented and the script reads no live log. Limitations: the script is not a detection system and cannot establish intent. Testing method: add a synthetic line with a third failure and confirm that the count increases. Code validation status: NOT_TESTED.

## Operational considerations

Log review should be a human activity supported by automation. Automation handles volume and pattern matching. People handle judgement. A reviewer asks whether a pattern makes sense for the business. A large export at the end of the month may be normal. A large export at 3 a.m. from a new account is not. Document the reasoning in the ticket.

Time synchronization deserves monitoring. A virtual machine that is suspended and resumed can drift. A device with a dead battery on its clock can be wrong after a reboot. A central platform can flag events with timestamps far from the current time. Treat those as a health issue.

Retention and privacy can conflict. Long retention improves investigations but increases exposure. Compensate with strict access control and encryption of the log store. Do not keep account data in logs in the first place. Requirement 3 addresses that source problem.

## Review cadence and reporting

Review should be frequent enough to matter. A security event noticed a month later is of little use. Many organizations review high-priority alerts daily and produce a broader report on a defined cycle. The exact frequency belongs to the standard and program rules. Whatever cadence is chosen, it should be written down and followed.

A review record should be short but specific. Record the reviewer, the date, the period covered, the sources checked, the number of events examined, and the outcomes. Record any event that was escalated and its ticket number. A record that says reviewed with no detail cannot be verified.

Management reporting turns logs into governance. A monthly summary can show trends such as recurring failed logins, changes in alert volume, sources that stopped reporting, and unresolved tickets. These trends help management decide where to invest. They also show that monitoring is a managed process rather than a tool that runs in the background.

A quarterly health check should verify that every expected source is still reporting, that time synchronization is working, that retention settings are unchanged, and that alert tests still succeed. Systems are retired and replaced. Without this check, the source inventory slowly becomes wrong.

During an incident, the log platform becomes the primary evidence source. The team should know how to search it quickly, export records with a preserved format, and record who accessed the export. Rehearse this in a tabletop exercise. A tool that is familiar during normal work is much easier to use under pressure.

## Questions readers often ask

Does the requirement specify a retention period? The current standard and program rules define expectations. Many organizations keep logs for at least a year with recent logs readily available. Confirm the exact expectation in the standard.

Must every event be reviewed? No. The usual pattern is to review security-relevant events and alert on patterns. The review record should show what was examined and what resulted.

Are application logs in scope? Yes, when the application is in scope. Application logs are a common place for sensitive values, so they need both collection and review.

Does a managed security provider remove the obligation? No. The provider may operate the platform, but the organization must ensure that sources are covered and that alerts are handled. Request evidence and review it.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. Retention periods and review frequencies in the examples are illustrative. The current standard decides the expectations.

More logging is not always better. Excessive detail increases cost and can expose sensitive data. Define the event list deliberately. A smaller set of well-chosen events with reliable review is more valuable than a flood of noise.

A final point on privacy: logging should be designed with the data minimization rule in mind. A record that identifies a user and an action is enough for most investigations. A record that copies a form submission is not. Include a review of log content in the development checklist so that sensitive values are removed before release.

The example log lines are synthetic and use documentation addresses. The threshold in the script is a lab choice, not a detection rule from the standard. The script is a teaching aid for pattern counting. It does not validate timestamps, correlate sources, or establish that an attack occurred. A production detection program needs a tested platform and documented response procedures. Keep the event definition alongside the alert rule. A rule with no definition is hard to tune and hard to explain during a review. A short note that names the behaviour, the reason it matters, and the expected response is enough.

The review record should also say what was not reviewed. A note that one source was unavailable during the period is more honest than a record that implies complete coverage. An assessor will respect a documented gap with a plan to fix it. A record that claims completeness when a source was silent will be tested and found lacking. Keep the health check with the review record. A date, a list of expected sources, and the number that reported make the coverage of a review clear. That small addition turns a general statement into a verifiable record. A review that lacks it should be repeated with the missing information.

## A short case study

A fictional merchant notices that a payment server has started connections to an unfamiliar address. The alert comes from the log platform, which correlates a new process with an outbound connection. An analyst opens a ticket and checks the host. The process belongs to a newly installed tool. The change ticket shows no approval for that installation. The analyst isolates the host, preserves the logs, and escalates.

The investigation uses the central platform. Timestamps from the server, the firewall, and the identity provider line up because time synchronization is configured. The logs show that an administrator account was used to install the tool at 2 a.m. The administrator confirms that the account was not used by them. The credential is revoked and the host is rebuilt from a trusted image. The report records the sequence.

At the assessment, the evidence includes the alert rule, the ticket, the log export, the revocation record, and the rebuild record. The assessor sees that detection led to action. A second case shows a failure. A log source stopped reporting for three weeks because an agent was removed during a patch. The health check now catches that condition. Both cases are part of the program record.

## Designing the evidence set

A log evidence set should tell a story. Start with the inventory of sources. Show that each source forwards to the platform. Show that time is synchronized. Show who can access the platform. Show the retention configuration. Then show operation: a review record, an alert with a ticket, and a closed investigation. End with a health check that confirms all sources are still active.

An assessor who can follow that story in ten minutes will spend more time on difficult questions. An assessor who has to assemble the story from scattered files will ask more basic questions. The quality of the evidence changes the tone of the assessment.

## Related requirements and notes

Requirement 2 configures logging in baselines. Requirement 8 generates authentication events. Requirement 11 tests detection. See also [[19-Requirement-11-Test-Security]], [[25-Logging-and-Monitoring-PCI]], and [[11-Requirement-3-Protect-Stored-Account-Data]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [CISA Best Practices for Event Logging](https://www.cisa.gov/resources-tools/resources/best-practices-for-event-logging-and-threat-detection) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
