---
title: Incident Reconstruction from Logs
aliases:
  - Log-Based Incident Reconstruction
  - Attack Timeline Reconstruction
tags:
  - digital-forensics
  - log-analysis
  - incident-response
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Analysis and Correlation
---

# Incident Reconstruction from Logs

> [!info]+ Key idea
>
> Incident reconstruction builds a supported sequence of events from logs. It separates observation, interpretation, and assumption. It states what the evidence proves and what it cannot prove.

## 1. Fundamentals

### What incident reconstruction is

Incident reconstruction is the process of building an evidence based account of what happened. Logs are one source. File artifacts, memory, and network records are others. This note focuses on the log contribution to that account.

The output is a narrative with citations to records. Every statement links to a source. Every uncertainty is explicit. A reconstruction is not a story told with confidence. It is a set of conclusions with limits.

### Why reconstruction matters

An investigation must answer questions. How did access happen? What did the actor do? What was the scope? What evidence is missing? A reconstruction organizes the answers. It also shows where evidence is weak. That guides further collection.

### Terminology

An attack path is the sequence of steps an actor took. Initial access is the first successful foothold. Persistence is a mechanism that survives reboot. Lateral movement is access to other systems. An indicator is an observed artifact. A hypothesis is a proposed explanation. A finding is a conclusion supported by evidence.

### A simple example

A log sequence shows a remote logon, a process creation with a command line, a service installation, and an outbound flow. The observations are four events. The interpretation is that an actor gained access and installed persistence. The assumption is that the same actor caused all four. State the assumption.

> [!important]+ Separate the layers
>
> Write observations in one paragraph. Write interpretations in another. Write assumptions in a third. This habit prevents a report from presenting a guess as a fact.

### Historical guidance

NIST SP 800-86, published in August 2006, describes integrating forensic techniques into incident response. It is still final but old. Treat it as historical guidance. Use current tools and current provider documentation for practice.

## 2. Technical Internals

### The reconstruction workflow

1. Define the incident window and the systems in scope.
2. Collect all relevant logs with hashes and records.
3. Normalize timestamps and fields into a timeline.
4. Identify positive events with source citations.
5. Correlate events with shared keys.
6. Form hypotheses about the attack path.
7. Test each hypothesis against the timeline.
8. Document gaps and alternative explanations.
9. Write findings with confidence labels.

```mermaid
flowchart TD
  A["Define scope and window"] --> B["Collect and hash logs"]
  B --> C["Build normalized timeline"]
  C --> D["Identify positive events"]
  D --> E["Correlate with shared keys"]
  E --> F["Form and test hypotheses"]
  F --> G["Document gaps and alternatives"]
  G --> H["Write findings with confidence"]
```

The diagram shows the workflow. Each step produces an output. A hypothesis that fails testing is revised. Gaps remain in the report.

### Mapping events to attack stages

Initial access often appears as a logon or a web request. Execution appears as process creation. Persistence appears as a service or task creation. Command and control appears as network or DNS events. Lateral movement appears as logons on other hosts. Each stage maps to event types in earlier notes.

### Evidence layering

A single log event is one layer. Two independent sources agreeing is a stronger layer. A collector copy plus a local record plus a network flow gives high confidence. A single local text line gives lower confidence. State the number of independent sources for each finding.

### Time confidence

Apply confidence labels from `[[Timeline-Reconstruction-Logs]]`. A finding that depends on a low confidence time should be labeled weak. A clock step during the window makes order unreliable. Record the synchronization state.

## 3. Forensic Analysis

### Observation, interpretation, assumption

Observation: the Security log contains event 4624 with logon type 10 at 09:14 UTC. Interpretation: a remote interactive session was created. Assumption: the account used was controlled by the attacker. Each layer must appear separately.

### Supported and unsupported conclusions

A supported conclusion follows from records. An unsupported conclusion needs more evidence. A report should mark unsupported ideas as hypotheses. Do not present a hypothesis as a finding.

### Alternative explanations

Every finding has alternatives. A service may be legitimate software. A large transfer may be a backup. A remote logon may be an administrator. List alternatives and state how they were tested.

### Reliability and limitations

Reconstruction depends on coverage. Missing logs reduce confidence. A shared account reduces attribution. Clock drift reduces order. State these limits in the report.

### Correlation use

Use `[[Event-Correlation]]` joins to link sources. Use process GUIDs and logon identifiers where available. Use addresses with time windows carefully.

## 4. Practical Implementation

### Building a finding record

```python
def make_finding(statement, sources, interpretation, assumption, confidence):
    return {
        'statement': statement,
        'sources': sources,
        'interpretation': interpretation,
        'assumption': assumption,
        'confidence': confidence,
        'alternatives': [],
    }
```

The function returns a structured finding. Expected output is a dictionary. Interpretation: the statement should cite source records. The assumption field prevents hidden guesses. Validation status: NOT_TESTED.

### Linking records to findings

```python
def records_for_key(rows, key, value):
    return [r for r in rows if str(r.get(key, '')) == str(value)]
```

The function returns rows matching a key value. Use it to gather citations. Expected output is a list. Interpretation: each row should carry a source and a record identifier. Validation status: NOT_TESTED.

### Timeline export

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps the reconstruction data. Keep source logs separate. Record the analyst and the date.

### Report structure

A report should contain an executive summary, scope, evidence inventory, timeline, findings, gaps, alternatives, and references. Each finding cites records. Gaps are stated explicitly. References use primary sources where possible.

## 5. Advanced Topics

### Cloud and hybrid reconstruction

A case may span on premises and cloud. Use a common schema. Preserve the source identifiers. See `[[Cloud-Audit-Logs]]` and `[[Windows-Event-Forwarding]]`. A cloud action may follow an on premises logon. Join by identity and time.

### Tampering in reconstruction

A clear event changes the story. A gap may hide steps. See `[[Log-Tampering-Indicators]]`. A reconstruction should state that the log set may be incomplete.

### Hypothesis testing

Write competing hypotheses. Check which one the evidence supports. A hypothesis that needs an unsupported assumption is weaker. Record why one was rejected. This is the scientific method applied to logs.

### Research and validation

Verify event identifiers against official documentation. Check parser validation results. Record tool versions. An unvalidated parser weakens the reconstruction.

## Common mistakes to avoid

Do not tell a story without citations. Do not hide assumptions. Do not treat absence as proof. Do not present a single source as confirmation. Do not ignore clock drift.

## Summary

Incident reconstruction builds a supported sequence from logs. Separate observation, interpretation, and assumption. Cite records for every finding. State gaps, alternatives, and confidence. A reconstruction is limited by coverage and clock accuracy. Absence of a log event does not prove that an action did not occur.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Event 4624 — An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft. Accessed 2026-11-27.
- [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [python-evtx parser](https://github.com/williballenthin/python-evtx) — Willi Ballenthin. Apache License 2.0. Accessed 2026-11-27.
