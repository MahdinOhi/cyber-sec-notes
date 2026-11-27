---
title: Introduction to Log Forensics
aliases:
  - Log Forensics Overview
  - Log Analysis Introduction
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

# Introduction to Log Forensics

> [!info]+ Key idea
>
> Log forensics is the examination of timestamped records produced by computer systems to reconstruct events. A log is a secondary record created by a source, so an investigator must verify how it was generated, stored, and protected before treating it as evidence.

## 1. Fundamentals

### Definition and purpose

A log is an append-only record of events produced by a system, application, or device. Log forensics is the discipline that collects, preserves, examines, and interprets those records for an investigation. The purpose is to answer questions about what happened, when it happened, and which component reported it.

Logs differ from primary evidence such as a disk image or a packet capture. A disk image contains data written by many processes over time. A packet capture contains bytes observed on a link. A log contains a statement made by a logging component about an event. That statement is useful, but it is one step removed from the event itself. A careful investigator asks who wrote the statement, what triggered it, and whether it could have been changed.

The field sits inside the wider investigation lifecycle described in [[Digital-Forensic-Investigation-Lifecycle]]. Logs are identified as a source, preserved, examined on copies, and correlated with other evidence. Findings must separate observation from interpretation, as required by [[Forensic-Examination-vs-Analysis]].

### Why logs matter

Modern systems produce logs for normal operation. An operating system records process starts and authentication attempts. A web server records requests. A firewall records allowed and denied traffic. A database records transactions. These records often survive when other evidence does not. A compromised host may lose volatile memory, but its forwarded logs may still exist on a collector.

Logs also extend time. A packet capture usually covers minutes or hours. A log archive may cover months. That long horizon lets an investigator look for early activity that preceded an incident. Conversely, a log may be missing exactly the event of interest, which is why [[Missing-Log-Analysis]] matters.

The practice grew out of system administration. Operators kept logs to diagnose failures and to prove that systems behaved as expected. Security teams later realised that the same records could reveal intrusions. That history explains why log formats vary so much: they were designed for different purposes by different vendors, often before security was a concern. An investigator should expect inconsistency and should not assume that two tools use the same field names or timezone conventions.

NIST published SP 800-92 in 2006 as a guide to computer security log management. It remains a useful historical reference, but it predates modern cloud and container environments. Treat it as background rather than as current practice. [[Log-Retention]] and [[Log-Rotation]] describe the operational side of management in more detail.

### Terminology defined at first use

- Event: something that happened in a system, such as a login or a file access.
- Event record: the written entry describing an event.
- Source: the component that created the record.
- Sink: the destination that stores the record, such as a local file or a remote collector.
- Timestamp: the time attached to a record by its source.
- Forwarding: the transfer of records from a source to a central collector.
- Correlation: the joining of records from different sources by common keys.

### A simple example

An investigator suspects that an account was used from an unusual location. They collect authentication logs from the identity server, web server logs from the application, and firewall logs from the network. They convert all timestamps to UTC (Coordinated Universal Time), join records by username and time, and find a sequence of successful logins followed by a large download. They then check whether the download appears in the web logs. The sequence is an observation. The conclusion that the account was misused requires more evidence.

## 2. Technical internals

### How a log record is created

A logging pipeline has four stages: generation, formatting, transport, and storage.

```mermaid
flowchart TD
  A["System event occurs"] --> B["Application or OS logging component"]
  B --> C["Formatter adds timestamp and fields"]
  C --> D["Transport writes locally or forwards"]
  D --> E["Storage in file, database or collector"]
  E --> F["Preservation and hashing"]
  F --> G["Examination on working copy"]
```

The diagram shows that an event becomes a record only after a component observes it and a formatter writes it. Each stage can fail. An application may not log the event. A formatter may omit a field. Transport may drop a message. Storage may rotate or overwrite the record. The investigator must consider all four stages before trusting a record.

Generation is controlled by configuration. An application logs some events and ignores others, often based on a severity threshold. A source configured to record only errors will not show successful actions. Formatting decides which fields appear and how they are encoded. Transport may be local, writing to a file on the same host, or remote, sending messages over a network. Remote transport introduces delay and the possibility of loss. Storage decides how long records survive and in what form.

An investigator should document the configuration of each stage. Without that documentation, an empty result is ambiguous. It may mean the event did not occur, or it may mean the source was not configured to record it. This ambiguity is one of the most common sources of error in log interpretation.

### Structure of an event record

Most records contain a timestamp, a source identifier, an event type or identifier, a severity, and one or more fields describing the event. A Linux (a Unix-like operating system) authentication record may include a username, a source address, and a result. A Windows (Microsoft operating system) event record includes an event identifier and a provider name. Web server records include a method, path, status code, and user agent.

The structure depends on the format. [[Event-Records]] describes the common parts in detail. [[Log-Formats]] compares plain text, structured, and binary formats. Regardless of format, the investigator should preserve the raw record before parsing it. Parsing discards information that a later question may need.

The table below summarises the common parts of an event record and the question each part answers.

| Part | Question it answers | Reliability caution |
|---|---|---|
| Timestamp | When did the source say this happened? | Clock may drift or use another timezone |
| Source identifier | Which component reported it? | Names may be reused or misconfigured |
| Event type or identifier | What kind of event was reported? | Identifiers differ between products |
| Severity | How important did the source consider it? | Severity is a source judgement |
| Subject | Which user or process was involved? | Identity may be spoofed or shared |
| Result | What outcome did the source observe? | Outcome is defined by the source logic |

A record may omit several of these parts. An investigator should state which parts were present rather than filling gaps with guesses. A missing source identifier, for example, makes attribution weaker but does not make the record useless.

### Sources and sinks

Sources include operating systems, applications, network devices, databases, and cloud services. Sinks include local files, the Windows Event Log, systemd journal, syslog collectors, and commercial security platforms. Forwarding moves records from source to sink. [[Syslog]] and [[Windows-Event-Forwarding]] describe common forwarding mechanisms.

A record may exist in more than one sink. When copies differ, the difference is itself evidence of transport behaviour or alteration. The investigator records both versions and does not silently choose one.

The table below gives common sources and the kind of question each can answer. It is a map for triage, not a complete list.

| Source | Typical question | Related note |
|---|---|---|
| Operating system | Which process or authentication event occurred? | [[Linux-System-Logs]], [[Windows-Event-Logs]] |
| Web server | Which request was received and how was it answered? | [[Web-Server-Logs]] |
| Firewall | Which connection was allowed or denied? | [[Firewall-Logs]] |
| DNS resolver | Which name was resolved and when? | [[DNS-Logs]] |
| Database | Which query or transaction ran? | [[Database-Logs]] |
| Cloud service | Which control-plane action was requested? | [[Cloud-Audit-Logs]] |

Each source has its own clock, format, and retention rule. A correlation across several sources is only as strong as the weakest of them.

### Time and clocks

Every record carries a timestamp produced by a clock. The clock may be set correctly, drift, or be wrong by minutes. The timezone may be explicit, implied by configuration, or absent. [[Timestamp-Formats]] explains how times are written. [[Timezones]] explains how offsets are applied. [[Clock-Synchronization]] explains how clocks are kept close to a common reference.

An investigator never assumes that two timestamps from different hosts are directly comparable. The clock source and offset must be recorded before events are sorted into a timeline. This rule applies to every correlation in log forensics.

## 3. Forensic analysis

### Observable evidence

Logs expose observations such as event times, event types, users, addresses, process identifiers, file paths, status codes, and results. Each observation is a claim made by a source. The analyst records the source next to the observation.

A login record saying that user `alice` authenticated from an address is an observation about what the authentication service wrote. It is not proof that a person named Alice typed a password. Credentials can be stolen, shared, or automated. Alternative explanations must stay visible. This discipline is reinforced by [[Evidence-Reliability]].

### Artifact creation and storage location

Logs are created by sources and stored in sinks. In an investigation the analyst acquires a copy of the sink content, hashes it, and works on a copy. The original store should not be modified. Where logs are still being written, the investigator records the acquisition time so that later records can be distinguished from those present at collection.

Derived artifacts include parsed tables, filtered extracts, and merged timelines. Each is a new evidence item. [[Evidence-Integrity]] and [[Hash-Verification]] apply to logs just as they apply to disk images.

### Recovery method

To recover evidence, the analyst first preserves the raw log, then parses a working copy into a structured table, then filters by user, time, event type, or address. Filtering is done on the copy. The raw log stays available for audit. If a parser drops a record, the analyst can return to the raw file and find it.

Recovery also includes deleted or rotated logs. [[Log-Rotation]] describes why older records move into archived files. [[Log-Retention]] explains how long records are kept. A missing rotation file may be as significant as a present one.

### Supported and unsupported conclusions

Logs can support statements about what a source reported at a stated time. They can show that an authentication service recorded a successful login, that a web server recorded a request, or that a firewall recorded a denied connection.

Logs alone cannot prove who acted, that an event had its intended effect, or that all events were recorded. A recorded "success" status means the source reported success according to its own logic. It does not prove that a user completed a task. Unsupported claims must be removed from findings.

Consider a web server record showing a POST (submit) request with status 200. Observations include the time, the path, the source address, and the status. Interpretations include "the application accepted the submission". An unsupported claim would be "the user changed their password". The status code shows that the server answered, not what the application did with the data. To support the stronger claim, an investigator would need an application log or a database record. This example shows why log forensics is a correlation discipline rather than a reading exercise.

### Alternative explanations and reliability

Every log pattern has alternatives. Failed logins may be a forgotten password, a misconfigured client, a password spray, or a credential test. A burst of errors may be an outage, a deployment, or an attack. The analyst lists alternatives and identifies what other source would separate them. [[Event-Correlation]] provides the general method.

Reliability depends on clock accuracy, source configuration, and integrity of storage. A source that logs only failures cannot show successes. A collector that dropped messages cannot show the missing events. A log that was edited cannot be trusted for sequence. [[Log-Tampering-Indicators]] covers signs of alteration.

### Correlation

Correlation joins records from several sources by common keys such as username, address, process identifier, session identifier, and time. Before joining, all timestamps must be normalised to UTC and their uncertainty recorded. [[Timeline-Reconstruction-Logs]] and [[Incident-Reconstruction]] build on this step. Correlation is an analytical product, not primary evidence, so the raw records must remain accessible.

A good correlation table includes a source column and a confidence column. The source column lets a reviewer return to the raw record. The confidence column records whether the join relied on a strong key such as a session identifier or a weak key such as a timestamp alone. Weak joins should be labelled as such, because two unrelated events can share a second.

## 4. Practical implementation

### Installation and tooling

Log analysis needs few specialised tools at the start. A text editor, a command-line shell, and a scripting language are enough for small datasets. Common tools include `grep` for searching, `awk` for field extraction, `jq` for JSON (JavaScript Object Notation) records, and Python for parsing. Specialised tools such as [[Plaso]] or [[Hayabusa]] help with large or Windows-specific sets. All commands below are illustrative and labelled `NOT_TESTED`.

### Command examples

Search a plain-text authentication log for failed attempts.

```bash
grep -i "failed" /var/log/auth.log | head -n 20
```

Purpose: show the first twenty lines containing the word failed. The `grep` command searches text; `-i` makes it case insensitive; `head` limits output. Privileges: reading system logs may require root. Expected output: matching log lines. Interpretation: each line is a source statement, not proof. Limitations: the word failed may appear in unrelated messages.

Extract fields from a structured JSON log.

```bash
jq -c 'select(.event=="login") | {timestamp, user, result}' case01/auth.jsonl
```

Purpose: select login events and print three fields. `jq` is a JSON processor. Expected output: one compact object per login. Interpretation: the result is derived evidence. Limitations: field names depend on the source schema.

Parse a log with Python and count events by type.

```python
import json
from collections import Counter

counts = Counter()
with open("case01/auth.jsonl") as handle:
    for line in handle:
        if not line.strip():
            continue
        record = json.loads(line)
        counts[record.get("event", "unknown")] += 1
print(counts)
```

Objective: count event types in a JSON Lines file. Dependencies: Python 3 standard library. Expected output: a dictionary of counts. Interpretation: counts describe the records present in the file. Error handling: blank lines are skipped. Evidence implications: save the output as a derived artifact and hash it. Limitations: malformed lines raise an exception and must be handled in production.

### Workflow summary

1. Identify every relevant log source and record its configuration.
2. Acquire raw logs and hash them before parsing.
3. Create working copies and analyse only those.
4. Record clock sources, timezones, and offsets for each source.
5. Parse into structured tables without discarding raw fields.
6. Filter and correlate by common keys.
7. Write findings with separate observation, interpretation, and assumption sections.
8. Hash derived artifacts and record every command with the tool version used.

A reviewer should be able to repeat each step from the notes alone, without asking the analyst for missing detail.

## 5. Advanced techniques

### Automation and repeatability

A log analysis script should be version-controlled and accompanied by a small sample log with known content. When a parser changes, the sample reveals the change before it affects a case. Record tool versions and configuration paths in every result. This is the same practice recommended for packet tools in Module 07.

### Large-scale processing

Large log sets are indexed rather than read linearly. A search platform allows queries across millions of records. The investigator must still preserve the raw logs and document the indexing step, because an index is derived and may omit records. Sampling is acceptable for triage but not for a final count.

### Encrypted and cloud evidence

Application logs may contain encrypted tokens or redacted fields. Cloud audit logs are produced by a provider and stored in the provider's system. The investigator must understand the provider's retention and export mechanisms. [[Cloud-Audit-Logs]] covers the source-specific details. Cloud records depend on the provider's clock, which may differ from on-premise hosts.

### Anti-forensic indicators

An attacker may clear logs, delete rotation files, write misleading entries, or change the system clock. Indicators include gaps in sequence numbers, unexpected file modification times, and entries with impossible ordering. [[Log-Tampering-Indicators]] and [[Log-Integrity]] describe these signs. A gap is not proof of tampering; it may be a logging failure.

### Emerging practice

Modern environments produce high-volume structured telemetry. Detection engineers write rules that turn records into alerts. Forensic analysts reuse those alerts as leads but verify them against raw records. The discipline described here remains the same: preserve, normalise, correlate, and qualify.

> [!important]+ Core principle
>
> A log is a statement made by a source, not a direct observation of an event. Record who made the statement, when, with what clock, and whether the record could have changed between creation and acquisition.

## References

- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
- [RFC 3339: Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [jq documentation](https://jqlang.github.io/jq/manual/) — jq project. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
