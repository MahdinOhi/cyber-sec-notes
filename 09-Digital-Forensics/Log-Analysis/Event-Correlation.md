---
title: Event Correlation
aliases:
  - Log Correlation
  - Correlating Security Events
tags:
  - digital-forensics
  - log-analysis
  - correlation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Analysis and Correlation
---

# Event Correlation

> [!info]+ Key idea
>
> Event correlation joins records from different sources using shared keys. It turns isolated observations into a sequence. A join is a hypothesis until each source is checked.

## 1. Fundamentals

### What event correlation is

Event correlation is the process of linking events that share a key. A key may be a timestamp, a user name, an address, a session identifier, or a process identifier. The goal is to build a more complete picture than one source provides.

A firewall record shows a connection. An authentication record shows a logon. A process event shows a command. Correlation asks whether they belong to one chain. The answer depends on the keys and the time window.

### Why correlation matters

Single sources are partial. A web server may log a request but not the user behind it. A firewall may log a flow but not the process that caused it. A Windows event may show a logon but not the network path. Joining sources fills gaps.

Correlation also tests hypotheses. If a hypothesis says that an attacker logged in after a connection, the timeline should show that order. A mismatch forces revision. See `[[Incident-Reconstruction]]`.

### Terminology

A join key is a field used to match records. A time window is a range within which events are considered related. A false positive is a join that links unrelated events. A false negative is a missed join. A session identifier links events in one logon. A process GUID links events for one process.

### A simple example

A DNS log at 09:14:22 shows a query for `example.net` from `192.0.2.55`. A firewall log at 09:14:23 shows a flow from the same address to the answer address. A web log at 09:14:24 shows a request from the same address. The join key is the address and a time window of a few seconds. The observation is three records. The interpretation is one browsing session.

> [!warning]+ Shared keys are weak
>
> An address may be shared by many devices. A user name may be shared by a service. A time window may contain unrelated events. Always check each join against other fields.

## 2. Technical Internals

### Common join keys

| Key | Strength | Limitation |
|---|---|---|
| Process GUID | High on Windows with Sysmon | Requires Sysmon |
| Logon identifier | High within one host | Reused after logoff |
| Session identifier | High in one application | Not shared across systems |
| Address | Medium | NAT and DHCP change it |
| User name | Medium | Shared accounts |
| Host name | Medium | Renamed or forged |
| Timestamp | Low alone | Clock drift and coarse precision |
| File path | Medium | Renamed or shared |

A strong join uses several keys at once. An address plus a time window plus a user name is stronger than an address alone.

### Time windows

A time window defines how close events must be. A short window reduces false positives but may miss delayed actions. A long window increases false positives. Choose the window from the behavior. A DNS query and a connection are usually seconds apart. A logon and a data export may be minutes apart. Record the window used.

### Correlation layers

Correlation works at several layers. Host layer joins events on one machine. Network layer joins flows and DNS records. Identity layer joins authentication events. Cloud layer joins control plane calls. Cross layer correlation joins host and network evidence. See `[[Endpoint-Network-Correlation-Lab]]`.

```mermaid
flowchart TD
  H["Host events: process and logon"] --> K["Shared key table"]
  N["Network events: DNS and firewall"] --> K
  I["Identity events: sign in and role change"] --> K
  C["Cloud events: API calls"] --> K
  K --> W["Apply time window"]
  W --> V["Validate each join"]
  V --> T["Correlated sequence"]
```

The diagram shows four sources feeding a key table. A time window narrows joins. Validation checks each match. The output is a sequence, not a conclusion.

### Building a key table

A key table has one row per event with columns for each key. Missing values are explicit. An empty field is not the same as a matching value. An analyst fills keys from parsed records. A normalization step maps field names across sources.

### Uncertainty labels

Label each join with a strength. High means a unique key such as a process GUID. Medium means an address plus time. Low means time alone. A report should not present a low strength join as fact.

## 3. Forensic Analysis

### Observable evidence

The investigator observes matched records. Each match is a proposed relationship. The investigator should list the keys and the window for each match. That makes the work repeatable.

### Artifact creation and storage

Correlation output is derived evidence. Store it in a working directory. Keep the parser and the rules. A change to the window should produce a new output file. Do not overwrite the old one.

### Recovery method

Collect sources. Normalize times and fields. Build a key table. Apply joins. Validate each match by reading the original records. Record rejected matches with reasons. A rejected match may become useful later.

### Supported and unsupported conclusions

A join supports the statement that records share keys within a window. It does not prove causation. It does not prove that the same person caused them. A join with a shared address is weaker than one with a process GUID.

### Alternative explanations

An address may be NAT. A process identifier may be reused. A user name may be shared. A clock may be wrong. State these before concluding.

### Reliability and limitations

Correlation is limited by source quality. Missing fields break joins. Clock drift breaks time windows. Normalization errors create false matches. Validate with samples.

### Correlation with missing data

Missing sources weaken correlation. Use indirect keys. A process may be named in a file path and a command line. A session may be inferred from a logon and subsequent events. Mark inferred joins as low confidence.

## 4. Practical Implementation

### Building a key table in Python

```python
import csv

KEY_FIELDS = ['time_utc', 'source', 'user', 'address',
              'host', 'process_guid', 'session_id', 'description']


def load_events(rows_by_source):
    combined = []
    for source, rows in rows_by_source.items():
        for record in rows:
            combined.append({
                'time_utc': record.get('time_utc', ''),
                'source': source,
                'user': record.get('user', ''),
                'address': record.get('address', ''),
                'host': record.get('host', ''),
                'process_guid': record.get('process_guid', ''),
                'session_id': record.get('session_id', ''),
                'description': record.get('description', ''),
            })
    return combined


def write_key_table(rows, output_path):
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=KEY_FIELDS)
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)
```

Objective: merge normalized events into one key table. Dependencies: Python 3 standard library. Installation: none. Structure: `load_events` tags each row with a source. `write_key_table` sorts and writes CSV. Execution: pass a dictionary of source name to row list. Expected output: a row count. Interpretation: empty key fields are explicit. Validation status: NOT_TESTED.

### Joining on a key and window

```python
from datetime import datetime, timedelta


def join_by_key(rows, key, seconds):
    indices = {}
    for index, row in enumerate(rows):
        value = row.get(key, '')
        if value:
            indices.setdefault(value, []).append(index)
    pairs = []
    for value, positions in indices.items():
        for i in positions:
            for j in positions:
                if i >= j:
                    continue
                first = datetime.fromisoformat(rows[i]['time_utc'])
                second = datetime.fromisoformat(rows[j]['time_utc'])
                if abs((second - first).total_seconds()) <= seconds:
                    pairs.append((rows[i], rows[j]))
    return pairs
```

The function builds an index of rows by key. It compares pairs within a time window. `timedelta` is imported for clarity. Expected output is a list of row pairs. Interpretation: a pair is a proposed join. Validate each pair. Limitations: the function is quadratic for a common key. Use an index for large data. Validation status: NOT_TESTED.

### Validity checks

```python
def validate_pair(pair, required_sources):
    sources = {row['source'] for row in pair}
    return required_sources.issubset(sources)
```

The function checks that a join includes events from required sources. A pair with two events from one source is weaker. Expected output is a boolean. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps join pairs for review. Keep source files separate.

## 5. Advanced Topics

### Windows correlation

Use a logon identifier from event 4624 to join process creation events. Use a process GUID from Sysmon to join network and file events. See `[[Windows-Event-Logs]]` and `[[Sysmon]]`.

### Linux correlation

Use a process identifier from auditd to join file access. Use a source address from SSH logs to join firewall flows. Use a session identifier where available. See `[[Auditd]]`.

### Cloud correlation

Use a request identifier to join provider records. Use an identity to join sign in and API calls. See `[[Cloud-Audit-Logs]]`.

### Anti-forensic indicators

A join that fails because a source is missing may indicate tampering. A clock change breaks time windows. See `[[Missing-Log-Analysis]]` and `[[Log-Tampering-Indicators]]`.

### Automation and validation

Store join rules with versions. Test them on synthetic data. Count proposed joins and validated joins. A high rejection rate needs review. Label output as preliminary until validated.

## Common mistakes to avoid

Do not join on time alone. Do not treat an address as a person. Do not ignore clock drift. Do not delete rejected joins. Do not present a proposed join as fact.

## Summary

Event correlation joins records with shared keys inside a time window. Strong keys include process GUIDs and logon identifiers. Weak keys include addresses and time. Validate each join against original records. Label the strength of every join. Absence of a matching record does not prove that no related event occurred.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [Event 4624 — An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft. Accessed 2026-11-27.
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
