---
title: Event Records
aliases:
  - Log Entries
  - Audit Records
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

# Event Records

> [!info]+ Key idea
>
> An event record is the single unit of log evidence: a structured statement by a source that something happened. Its value depends on the fields it contains, the clock that produced its timestamp, and the integrity of the path that carried it to storage before acquisition.

## 1. Fundamentals

### Definition and purpose

An event record is one entry in a log. It describes an occurrence reported by a source at a stated time. The occurrence may be a login, a process start, a configuration change, a network connection, or an application action. The record is not the occurrence itself. It is a statement made by a component that observed the occurrence.

The purpose of an event record is to preserve enough detail to answer questions later. A useful record answers who, what, when, where, and with what result. A weak record answers only some of those questions. An investigator cannot add missing fields after the fact. The design of the record therefore determines the ceiling of the investigation.

Event records appear in every domain of logging. [[Linux-System-Logs]] and [[Windows-Event-Logs]] describe operating system records. [[Web-Server-Logs]] and [[Authentication-Logs]] describe application records. This note explains the anatomy that those sources share.

### Why the unit matters

Forensic analysis works at the level of the record. Correlation joins records. Timelines sort records. Counts tally records. If an analyst misunderstands what one record means, every derived product inherits the error. For example, a web server record may be written when a response completes, not when a request arrives. Treating its timestamp as the start time shifts the sequence.

Records also have scope. A single record describes one reported event at one source. It does not describe the whole transaction. A web request may produce several records across a proxy, a server, and an application. Each is a partial view. [[Event-Correlation]] explains how to join them without assuming they are the same event.

The idea of a structured audit record is old. Early operating systems wrote simple text lines to a file. Later systems introduced fixed event identifiers and templates, which made records easier to query. Modern systems often emit structured records in JSON (JavaScript Object Notation) so that fields can be consumed by programs. Each generation improved machine handling but did not change the basic nature of the record: it remains a statement by a component, subject to that component's configuration and view of the world.

This history explains why an investigation may contain several generations of format at once. A legacy application may write unstructured text while a newer service writes JSON. Both must be handled in the same case. The analyst should not discard the older format simply because it is harder to parse. Its records may cover a time before the newer service existed.

### Terminology defined at first use

- Field: a named value inside a record, such as a username or status code.
- Event identifier: a number or code assigned by the source to a type of event.
- Provider: the Windows component that writes an event record.
- Subject: the user or account associated with an event.
- Object: the resource acted upon, such as a file or a service.
- Result: the outcome reported by the source, such as success or failure.
- Sequence number: a value that increases as records are written, useful for detecting gaps.

### A simple example

A security record states that user `alice` authenticated successfully from address `192.0.2.10` at a recorded time. The fields are timestamp, event type, user, address, and result. An investigator can observe that the authentication service wrote this record. They can interpret it as an account authentication from that address. They cannot conclude that a person named Alice acted, because credentials can be shared or stolen.

## 2. Technical internals

### Anatomy of a record

Most records contain a header and a body. The header holds metadata about the record itself: timestamp, source, event identifier, and severity. The body holds fields describing the event: subject, object, addresses, process identifiers, and result. Some formats make this distinction explicit; others place all fields in one flat list.

```mermaid
flowchart TD
  A["Observed event"] --> B["Source logging component"]
  B --> C["Header: time, source, event id, severity"]
  B --> D["Body: subject, object, addresses, result"]
  C --> E["Formatted record"]
  D --> E
  E --> F["Local sink or forwarded collector"]
  F --> G["Preserved raw log"]
```

The diagram shows that one event produces one record with two kinds of information. Header fields describe the record and its reporting context. Body fields describe the reported occurrence. Both are needed. A body without a timestamp cannot be placed in a timeline. A header without a subject cannot support attribution to an account.

### Event identifiers and providers

Windows event records use numeric event identifiers together with a provider name. The identifier selects a template that defines the fields and their meaning. Two providers may use the same number for different events, so the provider and identifier must be read together. [[Sysmon]] is a provider that produces detailed process and network records.

Linux and Unix-style logs usually use text messages rather than numeric identifiers. A line may contain a facility, a priority, a host name, a process name, and a message. The meaning is encoded in the text, which makes parsing dependent on the application's wording. A software update can change the wording and break a parser.

Windows event records are stored in dedicated files rather than plain text. The event identifier and provider together select a template that defines the fields. A record may also include an activity identifier that groups related events across processes. This grouping is useful for correlation but is only as reliable as the application that populates it. [[Windows-Event-Logs]] explains the file structure in more detail.

Syslog records add a facility and severity to the message. The facility indicates the type of source, such as authentication or kernel. The severity indicates importance. Because syslog was designed for simplicity, it does not define a strict field vocabulary. Two applications may use the same facility for different purposes. An investigator should confirm the source configuration before interpreting a facility value.

### Subjects, objects, and results

A subject is the account or process that the source associates with the event. An object is the resource acted upon. A result is what the source reports happened. These fields are source judgements. A subject field may contain a service account even when a human initiated the action through an application. A result of success may mean the request was accepted, not that the operation completed.

The table below shows how these parts appear in several sources.

| Source | Subject field | Object field | Result field |
|---|---|---|---|
| Authentication service | User name | Service or host | Accepted or failed |
| File audit | Process or user | File path | Read, write, or denied |
| Web server | Remote address | Requested path | Status code |
| Firewall | Source address | Destination and port | Allowed or denied |
| Database | Database user | Table or query | Success or error |

An investigator should read the field names literally. A `user` field is not proof of a human. A `source address` is not proof of a device owner.

### Timestamps and sequence

Every record carries a timestamp produced by the source clock. The timestamp may include a timezone offset or may be local time with no marker. [[Timestamp-Formats]] describes the encodings. [[Timezones]] explains how to interpret them. A sequence number, where present, helps detect missing records because a gap in numbering is visible.

Timestamp precision varies. A Windows event time may include fractional seconds. A syslog line may include only whole seconds. A web server log commonly records seconds. When merging sources, keep the original precision and note the uncertainty. Two events within one second cannot be confidently ordered across sources with second-level precision.

## 3. Forensic analysis

### Observable evidence

From a record, an analyst observes the fields as written. A field such as `status=200` is an observation about what the web server recorded. An interpretation is that the server answered successfully. An assumption would be that a user saw the page. This separation is a standing requirement in this domain.

Records also expose negative observations. A failed login record shows that the source reported a failure. It does not show that no other login succeeded. Absence of a record is weaker evidence than presence, because the logging pipeline may have failed. [[Missing-Log-Analysis]] explains how to reason about absence.

### Artifact creation and storage location

Records are created at sources and stored in sinks. An investigation acquires copies of the sink, hashes them, and analyses working copies. Parsed tables are derived artifacts. A table that maps several source formats into one schema must keep the original event identifier so that a reviewer can verify the mapping.

Records may be rewritten by log shippers or collectors. A collector may add fields such as an ingestion time or a collector identifier. These additions are useful but must be distinguished from fields produced by the original source. An ingestion time shows when the collector received the record, not when the event occurred.

The two times can differ substantially when a source buffers records or a network link is delayed. A large gap between event time and ingestion time is a useful diagnostic. It may indicate a queue that built up during an outage, an agent that stopped and later resumed, or a source with a wrong clock. The gap is a derived value that should be calculated and reported when it is large, because it affects how much confidence the investigator can place in sequence.

### Recovery method

Recovery begins with the raw record. The analyst parses a working copy into fields, then filters by event identifier, subject, object, time, or result. Filtering on the copy keeps the raw file intact. If a parser fails on an unusual line, the raw file allows manual examination.

Recovering a complete sequence requires sequence numbers and rotation files. [[Log-Rotation]] explains why records move between files. A sequence that restarts may indicate a service restart or deliberate manipulation. [[Log-Tampering-Indicators]] describes the distinction.

### Supported and unsupported conclusions

Records support statements about what a source reported. A process-creation record supports the statement that the operating system reported a process with a given image path at a stated time. It does not prove that the process completed or that a user launched it directly.

Records cannot prove intent. They cannot show events at other sources. They cannot prove that all relevant events were logged. A report based on records should name the sources and state the coverage of each.

Consider a record from a web server with status code 403 and a path. The observation is that the server reported a forbidden response for that path at that time. A reasonable interpretation is that access was refused by the server's logic. Possible causes include a permission rule, an authentication failure, or a reverse proxy decision. An unsupported claim would be that a specific attacker attempted to exploit a vulnerability. To move from the interpretation toward a stronger claim, the analyst would need the request payload, the application log, and the configuration. Each extra source narrows the alternatives but rarely eliminates all of them.

### Alternative explanations and reliability

Each record has alternatives. A failed login may be a typo, a stale credential, or an attack. A process record may reflect a legitimate update or injected code. A denied connection may be a policy decision or a scanning attempt. The analyst lists alternatives and seeks disambiguating evidence from other sources.

Reliability depends on source configuration, clock accuracy, and integrity. A source that logs after the fact may report a different time. A collector that rewrites records may change field values. A source with an incorrect clock produces records that do not align with others. These factors must be recorded, not assumed.

### Correlation

Correlation joins records by common keys. Strong keys include process identifiers, session identifiers, and transaction identifiers. Weak keys include user names and time windows. Before joining, convert timestamps to UTC and record the uncertainty. A join should be labelled by the strength of its key. [[Timeline-Reconstruction-Logs]] shows how records become a timeline.

A practical rule is to join on the narrowest key available. A session identifier identifies one interaction. A process identifier identifies one process on one host during one lifetime. A user name may identify many sessions and can be reused. A timestamp alone identifies only a moment. When only a weak key is available, the correlation should be described as possible rather than established.

## 4. Practical implementation

### Examination principles

Read the raw record before the parsed field. Keep the original line or binary structure in the derived table. Record the source and its configuration for the period covered by the evidence.
 Do not rename fields in a way that hides their original source meaning. A field called `user` in one source and `account` in another may not mean the same thing.

### Command examples

Show a few raw authentication records.

```bash
head -n 10 case01/auth.log
```

Purpose: inspect the original text before parsing. Expected output: ten raw lines. Interpretation: field order and wording are visible. Limitations: the first lines may not be representative of the whole file.

Search a Windows event export for a specific identifier with a JSON query.

```bash
jq -c 'select(.Event.System.EventID == 4688) | {Time: .Event.System.TimeCreated, Image: .Event.EventData.NewProcessName}' case01/events.json
```

Purpose: select process-creation events with identifier 4688. Expected output: compact objects with time and image path. Interpretation: the identifier is meaningful only together with its provider. Limitations: field paths depend on the export tool.

Parse records with Python and preserve the raw line.

```python
import csv

rows = []
with open("case01/auth.log", encoding="utf-8", errors="replace") as handle:
    for line in handle:
        raw = line.rstrip()
        parts = raw.split(maxsplit=4)
        if len(parts) == 5:
            rows.append(parts + [raw])
with open("case01/derived/records.csv", "w", newline="") as handle:
    csv.writer(handle).writerows(rows)
print("parsed:", len(rows))
```

Objective: split each line into rough fields while keeping the raw text. Dependencies: Python 3 standard library. Structure: five fields plus the original line. Expected output: a row count. Interpretation: lines that did not split into five parts are skipped, so compare the count with the source line count. Error handling: replacement characters avoid decode failure. Evidence implications: the CSV is derived and must be hashed. Limitations: the split assumes a space-separated format.

### Workflow summary

1. Acquire raw logs and hash them.
2. Inspect the raw structure and identify field meaning from source documentation.
3. Parse a working copy into fields, keeping the raw line.
4. Record clock sources and offsets for each source.
5. Filter by event identifier, subject, object, and time.
6. Correlate with other sources using common keys.
7. Write findings with observation, interpretation, and assumption separated.
8. Hash derived tables and record the parser version used for each source format.

A reviewer should be able to repeat each step from the notes alone, without asking the analyst for missing detail.

## 5. Advanced techniques

### Automation and schema mapping

Large environments map many source formats into one schema. A schema field such as `event_type` may receive values from several sources. Keep a mapping table that records which source event identifier produced each value. Without it, a reviewer cannot check the mapping.

### Large-scale processing

At scale, records are indexed. An index may store only selected fields, so a query result may omit data present in the raw record. Preserve the raw store and retrieve full records for any event cited in a report. Sampling is acceptable for exploration but not for a final count.

### Encrypted and cloud records

Some sources redact sensitive fields. A cloud audit record may show that an action occurred without showing the requested content. The redaction is a design choice by the provider. [[Cloud-Audit-Logs]] describes these limits. An analyst should not infer content from a redacted field.

### Anti-forensic indicators

Gaps in sequence numbers, repeated event identifiers in impossible order, and timestamps that contradict other sources are leads. A record may also be injected by a party with access to the logging channel. Authenticated transport reduces this risk. [[Log-Integrity]] covers controls. A suspicious record should be flagged and retained, not silently removed, because its anomaly may itself be evidence.

### Emerging practice

Structured event schemas are becoming common across operating systems and applications. They improve correlation but can create false equivalence: two fields with the same name may still have different meaning. The analyst should read the source documentation for each field used in a finding.

A further advanced topic is the event record as a chain. Some systems include a sequence number or a hash that links a record to the previous one. Verifying the chain can reveal deletion or reordering. Such a chain depends on keys and configuration that may not be available to an investigator. When it is available, it strengthens integrity claims; when it is not, its absence should not be read as weakness in the evidence.

> [!important]+ Record rule
>
> An event record is a statement by a source. Cite the source and the event identifier with every claim, and keep the raw record available for review.

## References

- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
- [Microsoft Event Log documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-27.
- [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [jq documentation](https://jqlang.github.io/jq/manual/) — jq project. Accessed 2026-11-27.
- [RFC 3339: Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
