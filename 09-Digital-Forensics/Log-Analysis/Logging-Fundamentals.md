---
title: Logging Fundamentals
aliases:
  - Security Logging Principles
  - Log Management Basics
tags:
  - digital-forensics
  - log-analysis
  - concept
type: concept
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Logging Fundamentals

> [!info]+ Key idea
>
> Logging is the deliberate production of durable records about system events. Good forensic logging starts before an incident: it decides what to record, how to protect it, and how long to keep it, so that a later investigation has something reliable to examine.

## 1. Fundamentals

### Definition and purpose

Logging is the process by which a system writes a durable record of an event. The record is called a log entry or event record. The purpose is twofold. Operationally, logs help operators find faults and understand behaviour. Forensically, logs provide a historical account that can be examined after an incident.

A logging design makes choices. It decides which events are recorded, which fields are included, where records are stored, who can read them, and how long they survive. Each choice affects forensic value. A system that logs only errors cannot show the successful actions that preceded them. A system that stores logs only locally loses them when the host is wiped. A system that keeps logs for one day cannot support an investigation that starts a week later.

This note explains the principles behind those choices. The record itself is examined in [[Event-Records]], the encoding in [[Log-Formats]], and the operational policies in [[Log-Rotation]] and [[Log-Retention]]. The investigative use is introduced in [[Introduction-to-Log-Forensics]].

### Why logging must be designed

Logs are not a byproduct that appears automatically. They are the result of configuration. A default installation may record little, record too much, or store records where they are easily changed. An organisation that cares about investigation must design logging as a control, with stated objectives.

NIST SP 800-92, published in 2006, is a historical guide to computer security log management. It remains useful as a statement of principles but predates cloud services and modern endpoint telemetry. Treat it as background and verify current practice against vendor documentation. Many regulatory frameworks now require specific log content and retention periods, which must be checked against the applicable rules for the organisation.

Logging design also has a legal dimension. Records may contain personal data, and access to them must respect privacy rules and organisational policy. An investigator should collect only records within the authorized scope and document the basis for collection. Broader collection may be unlawful even when it would be useful. [[Ethical-and-Legal-Considerations]] describes the general boundaries that apply to forensic work.

### Terminology defined at first use

- Log source: the component that generates records, such as an operating system or application.
- Log sink: the place records are stored, such as a file, a database, or a collector.
- Log level: a severity label attached to a record, such as error or informational.
- Log scheme: the set of fields and their meaning for a source.
- Collection: the act of gathering records from sources into a store.
- Aggregation: the combining of records from many sources into one store.
- Normalisation: the conversion of records into a common field vocabulary.
- Telemetry: measured data sent from a system to a collector.

### A simple example

A small organisation configures its servers to send authentication and process-creation events to a central collector. Each record includes a timestamp, host name, user, event type, and result. The collector stores the records for ninety days. When an incident is suspected, the investigator queries the collector for one user's events, converts timestamps to UTC (Coordinated Universal Time), and builds a timeline. The investigation works because the design decisions were made in advance.

## 2. Technical internals

### What to log

A useful logging policy records events that answer investigative questions. Common categories include authentication, authorisation changes, process creation, file access, configuration changes, network connections, and application actions. The exact list depends on the system and the risk.

The table below maps categories to typical questions.

| Category | Example event | Question answered |
|---|---|---|
| Authentication | Successful or failed login | Who attempted to access a system and with what result |
| Authorisation | Role or privilege change | Who gained a capability |
| Process execution | New process started | What code ran on a host |
| File access | File opened or modified | Which data was touched |
| Configuration | Setting changed | Who changed system behaviour |
| Network | Connection allowed or denied | What traffic crossed a control point |

Logging everything is not a useful goal. High-volume records crowd out important ones and increase storage cost. A policy should state which events matter and why. [[Auditd]] and [[Sysmon]] provide host-level examples of detailed event collection.

A useful test for any proposed field is whether an investigator could ask a question that the field answers. A timestamp supports ordering. A user identifier supports attribution to an account. A process identifier supports linking an action to a program. A source address supports linking an event to a host. A field that no plausible question needs adds cost and may add privacy risk. Conversely, a field that is missing may make an otherwise strong record useless. For example, a login record without a source address cannot show where the login came from.

The same test applies to retention of detail. Debug-level records are valuable during a fault investigation but may be noisy and short-lived. Security events are usually kept longer. A design can send different levels to different sinks: high-volume debug data to a short-lived store and security events to a durable collector. The investigator must know which sink holds which data before drawing conclusions about absence.

### Log levels and severity

Many sources attach a severity level to each record. Common levels, from most to least severe, are emergency, alert, critical, error, warning, notice, informational, and debug. A level is a source judgement, not a fact about the event. A source may label an attack as a warning and a harmless restart as an error.

For forensic purposes the level is a hint for triage, not a basis for a conclusion. An informational record can be decisive. A critical alert can be a false positive. Investigators should search by event type and content, not only by level. [[Event-Records]] explains how levels appear in different formats.

The table below shows the common severity levels and a caution for each.

| Level | Meaning intended by the source | Forensic caution |
|---|---|---|
| Emergency | System is unusable | Rare in application logs, may indicate a collector issue |
| Alert | Immediate action is needed | Reflects the source's assessment, not confirmed impact |
| Critical | Serious failure | May be a routine fault in an unstable service |
| Error | An operation failed | Often high volume and repetitive |
| Warning | An abnormal condition occurred | May precede a failure or be harmless |
| Notice | Normal but significant event | Often where security-relevant actions appear |
| Informational | Routine event | Frequently contains the most useful detail |
| Debug | Developer detail | Usually short-lived and verbose |

A common mistake is to filter out informational records to reduce volume. That decision can remove the very events needed to reconstruct a sequence. A better approach is to keep all levels in the durable store and filter only at query time.

### Architecture of a logging system

A logging system has sources, transports, collectors, and storage.

```mermaid
flowchart TD
  A["Hosts and applications"] --> B["Local logging agent"]
  B --> C["Transport over network"]
  C --> D["Central collector"]
  D --> E["Normalisation and indexing"]
  E --> F["Retention store"]
  F --> G["Search and alerting"]
  F --> H["Forensic export"]
```

The diagram shows records moving from hosts to a collector and then into storage. Normalisation converts different field names into a common vocabulary. Indexing allows fast search. Forensic export produces a copy for examination. Each arrow is a possible failure point: an agent may stop, transport may drop records, and an index may omit fields.

### Transport and trust

Transport may be reliable or best effort. Syslog over UDP (User Datagram Protocol) is simple but can drop messages. Syslog over TCP (Transmission Control Protocol) reduces loss. Modern pipelines use authenticated transport to prevent an attacker from injecting false records. [[Syslog]] describes the protocol variants.

A forensic analyst must know which transport was used. A gap in a UDP-based log may be transport loss rather than an absence of events. A collector that accepts unauthenticated messages may contain injected records. These possibilities belong in the limitations section of a report.

### Storage and integrity

Logs may be stored as plain files, in a database, or in an object store. Protection depends on access control and on making records append-only where possible. Forwarding logs off the host reduces the chance that an attacker who compromises the host can alter them. [[Log-Integrity]] explains integrity controls in detail.

Hashing a log file at acquisition establishes a baseline. A matching hash later shows the file did not change. It does not prove that the file was complete when it was acquired. Completeness depends on the source and transport, which must be assessed separately.

Append-only storage is valuable but not absolute. An attacker with sufficient privilege may still alter an append-only file by gaining access to the storage layer. A remote collector with restricted access is safer than a local file on a compromised host. Defense in depth uses several controls together: forwarding, least privilege, hashing, and monitoring of the logging pipeline itself. The investigator should record which controls were active during the period under examination.

## 3. Forensic analysis

### Observable evidence

From a forensic viewpoint a log set exposes observations about what sources reported. These include event times, event types, subjects, objects, results, and source identifiers. The analyst records which source produced each observation.

A record saying that a process was created is an observation about a statement made by the operating system. It is strong evidence that the system reported the event. It is not proof that the process completed successfully or that a person launched it. [[Evidence-Reliability]] explains how to grade such claims.

### Artifact creation and storage location

A logging system creates records at sources and copies at collectors. In an investigation the analyst acquires copies of both where possible. The original store is preserved, and analysis runs on working copies. Parsed tables, filtered extracts, and timelines are derived artifacts that must be hashed.

Collection itself changes evidence. Querying a live collector may update its internal state or write an audit record of the query. The analyst records the acquisition time and method so that later changes can be distinguished from events in the case.

### Recovery method

Recovery starts with a raw copy of each log, followed by parsing into a structured table. The analyst keeps raw fields alongside parsed values. If a parser maps several source formats into one event name, the original event identifier should remain in a separate column. This allows a reviewer to check the mapping.

Missing records require special care. The analyst checks rotation files, collector queues, and alternate sinks before concluding that an event did not occur. [[Missing-Log-Analysis]] describes this process. A gap may be a logging failure, a transport drop, or deliberate deletion.

Parsing should be reproducible. A script with a fixed regular expression is better than manual editing, because a reviewer can rerun it. Record the parser version and the source file hash with the output. If a field is ambiguous, keep the raw text in a column rather than forcing a single interpretation. For example, a user field may contain a domain-qualified name in some records and a bare name in others. Normalising them too early can hide the difference, which may itself be meaningful.

When several sources report the same event, their timestamps often disagree slightly. The analyst should not average them. Keep each source's value and record the clock relationship. A disagreement may reveal that one clock is wrong, which is more informative than a single blended number.

### Supported and unsupported conclusions

Logs support statements about reported events. They can show that a source recorded a login at a stated time with a stated result. They cannot prove who controlled an account, that an event had its intended effect, or that every event was recorded.

A log that says a firewall denied a connection supports the statement that the firewall reported a denial. It does not prove that no other path existed. The analyst must state the observation point and the scope of the source.

### Alternative explanations and reliability

Each pattern admits alternatives. Failed logins may be a forgotten password, a misconfigured client, or an attack. A configuration change may be an approved deployment or an attacker action. A gap may be rotation, loss, or deletion. The analyst lists alternatives and identifies what evidence would separate them.

Reliability depends on clock accuracy, source configuration, transport completeness, and integrity. [[Clock-Synchronization]] covers clocks. [[Log-Formats]] covers parsing. [[Log-Tampering-Indicators]] covers alteration. None of these factors can be assumed without checking.

### Correlation

Correlation joins records from several sources by common keys. Strong keys include session identifiers and process identifiers. Weak keys include timestamps and user names, which may repeat. Before joining, timestamps must be normalised to UTC and their uncertainty recorded. [[Event-Correlation]] and [[Timeline-Reconstruction-Logs]] develop the method.

## 4. Practical implementation

### Planning a logging policy

A policy states the purpose, the sources, the fields, the transport, the storage location, the retention period, and the access rules. It should also state who reviews the logs and how alerts are handled. A policy that nobody reviews produces storage without value.

### Command examples

List configured systemd journal retention settings.

```bash
journalctl --disk-usage
```

Purpose: show how much disk space the journal occupies. Expected output: a size value. Interpretation: a very small value may indicate short retention. Limitations: the command does not show the configured policy.

Check whether a collector is receiving records.

```bash
grep -c "Accepted" /var/log/auth.log
```

Purpose: count successful authentication entries in a local log. Expected output: a single number. Interpretation: the count describes the file at this moment. Limitations: rotation may have moved older entries elsewhere.

Parse a log into a structured table with Python.

```python
import csv
import re

pattern = re.compile(r"^(\S+ \d+ \d+:\d+:\d+) (\S+) .*?: (.*)$")
rows = []
with open("case01/auth.log", encoding="utf-8", errors="replace") as handle:
    for line in handle:
        match = pattern.match(line.rstrip())
        if match:
            rows.append([match.group(1), match.group(2), match.group(3)])
with open("case01/derived/auth-parsed.csv", "w", newline="") as handle:
    csv.writer(handle).writerows(rows)
print("rows:", len(rows))
```

Objective: convert a plain-text log into a three-column CSV. Dependencies: Python 3 standard library. Structure: a regular expression extracts time, host, and message. Expected output: a row count. Interpretation: unmatched lines are dropped, so the count must be compared with the source line count. Error handling: `errors="replace"` avoids failure on unusual bytes. Evidence implications: the CSV is derived and must be hashed. Limitations: the pattern assumes a specific format and will not work for other sources.

### Workflow summary

1. Define the investigative questions the logging design must support.
2. Select sources and fields that answer those questions.
3. Choose transport and storage with integrity in mind.
4. Set rotation and retention that balance cost and investigative need.
5. Document the policy and verify it periodically.
6. During an incident, acquire raw logs and hash them before parsing.
7. Normalise timestamps and correlate by common keys.
8. Report observations separately from interpretations and state what the logging design could not record.

## 5. Advanced techniques

### Automation and normalisation

Large environments normalise records into a common schema. A schema defines canonical field names such as user, source address, and event type. Normalisation makes cross-source queries possible but can lose source-specific detail. Keep the raw record reference in every normalised row.

### Large-scale processing

At scale, logs are indexed and queried rather than read. An index is derived and may be rebuilt. Preserve the raw store separately. Sampling supports triage, but final counts must come from the complete set. Indexing delays can cause a recent event to be absent from a query.

### Cloud and encrypted evidence

Cloud providers produce audit logs with their own clocks and schemas. Export them promptly, because retention and API access are controlled by the provider. Encrypted fields may be redacted in logs; the plaintext may exist only in the application. [[Cloud-Audit-Logs]] covers these limits.

### Anti-forensic indicators

An attacker may disable an agent, clear a queue, or change a clock. Indicators include agent heartbeats that stop, sequence numbers that restart, and timestamps that contradict other sources. [[Log-Tampering-Indicators]] and [[Log-Integrity]] describe detection. A gap alone is not proof; it is a lead to investigate.

### Measuring logging quality

A useful metric is coverage: the fraction of relevant systems that send records. Another is timeliness: the delay between an event and its appearance in the collector. A third is completeness: the fraction of expected fields present. These metrics help an organisation improve its design before an incident. For the investigator they are context that affects how much weight a log set deserves.

> [!note]+ Design implication
>
> Forensic value is decided before an incident. A system that does not log an event cannot be made to reveal it later by better analysis.

## References

- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
- [RFC 5426: Transmission of Syslog Messages over UDP](https://www.rfc-editor.org/rfc/rfc5426) — IETF. Accessed 2026-11-27.
- [RFC 6587: Transmission of Syslog Messages over TCP](https://www.rfc-editor.org/rfc/rfc6587) — IETF. Accessed 2026-11-27.
- [systemd journal documentation](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html) — systemd project. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
