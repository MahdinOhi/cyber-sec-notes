---
title: Endpoint Detection and Response Telemetry
aliases:
  - EDR Telemetry
tags:
  - operating-system-security
  - process-security
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Endpoint Detection and Response Telemetry

> [!info]+ Key idea
>
> Endpoint Detection and Response, abbreviated EDR, collects process, memory, file, and network events from endpoints and sends them to a central platform. For process security, the quality of EDR telemetry decides what a defender can detect after the fact.

## Introduction

An EDR agent is a small program on each endpoint that collects telemetry and sends it to a central service. Analysts query that service to investigate incidents, and detection rules run there across the whole fleet. EDR has largely replaced periodic manual inspection because it preserves history.

For process security, EDR is the practical answer to the limitations of live tools described in [[ps-top-htop-lsof]]. A process that appears and disappears in a second is invisible to `ps` but leaves a creation event in EDR. A memory injection leaves handle and thread events that no process listing would show.

This note explains what telemetry EDR collects, how collection works, what fields matter for process analysis, and where the gaps are. It does not endorse a particular vendor. All examples describe general categories.

## Telemetry Categories

Process events. Creation with path, command line, hash, parent, user, and integrity level. Exit events with status. These are the foundation of process tree analysis. See [[Process-Tree-Analysis]].

Thread events. Thread creation, start address, and remote thread operations. These reveal injection variants. See [[Process-Injection-Concepts]].

Memory events. Allocations with executable permissions, memory protection changes, and cross-process writes. These are harder to collect and vary most between products.

Module events. Libraries loaded by each process with paths and hashes. These reveal DLL injection and side-loading. See [[DLL-Injection-Concepts]].

File events. Creation, modification, and deletion with paths and process attribution. These reveal payload drops and persistence.

Registry events. Value creation and modification on Windows. These reveal persistence configuration.

Network events. Connections and DNS queries with process attribution. These reveal command and control and lateral movement.

Identity events. Logons, privilege changes, and token operations. These reveal escalation. See [[Privilege-Escalation-Process]].

## The Collection Diagram

```mermaid
flowchart TD
    A["Endpoint kernel"] --> B["EDR agent"]
    B --> C["Process events"]
    B --> D["Memory events"]
    B --> E["File and registry events"]
    B --> F["Network events"]
    C --> G["Local queue"]
    D --> G
    E --> G
    F --> G
    G --> H["Central platform"]
    H --> I["Detection rules"]
    H --> J["Analyst queries"]
```

The diagram shows that telemetry moves from the kernel through a local agent to a central platform. A break anywhere in that chain creates a visibility gap. Attackers target the agent, the queue, or the forwarding path.

## Collection Mechanisms

EDR agents use several mechanisms, depending on the operating system.

On Windows, agents register kernel callbacks for process creation, thread creation, and image loads. Some use the Event Tracing for Windows framework for high-volume events. Others use their own drivers. Sysmon is a simple example of a callback-based collector. See [[Sysmon-Process]].

On Linux, agents use eBPF programs, audit rules, or kernel modules. eBPF is increasingly common because it can observe events with lower overhead than ptrace-based tracing. See [[strace]] for contrast.

On macOS, agents use Endpoint Security framework events, which is Apple's supported interface for security products.

In all cases, kernel-level collection is stronger than user-mode hooking because a compromised application cannot easily bypass it. A compromised kernel, however, can interfere with any collector. This is why agents are protected and why central forwarding matters.

> [!note]+
>
> The term "telemetry" means measured data sent for analysis. It is not the same as a detection rule. Collection comes first; rules operate on what was collected.

## Fields That Matter

For process events, the essential fields are timestamp, process identifier, parent identifier, executable path, command line, hash, user, and integrity or privilege level. A record missing the command line is much less useful. A record missing the parent cannot build a tree.

For memory and thread events, the essential fields are the source and target process, the requested access, the memory address, and the thread start address. These identify injection. See [[Process-Permissions]].

For network events, the essential fields are the process identifier, local and remote addresses, ports, protocol, and timestamp. Without the process identifier, a connection cannot be attributed.

Timestamps must be consistent. Agents usually report UTC, but endpoints may have incorrect clocks. Time skew can break correlation across machines.

## Querying Telemetry

Most platforms provide a query language. The exact syntax is vendor-specific, so this note uses conceptual examples rather than a fake product syntax.

A typical investigation starts with a process name or hash and asks for all events involving it in a time window. The analyst then expands to the parent and children, then to network connections and file writes by the same process identifier.

A useful pattern is to pivot on the process identifier within a short time window. Because identifiers are reused, widening the window without also checking start time can attach unrelated activity. See [[Process-Identifiers]].

Another pattern is to search for rarity. A hash seen on one machine out of ten thousand is more interesting than one seen everywhere. Rarity is a powerful prioritisation tool when combined with behavioural context.

## Detection and Response

Detection rules run on central telemetry. They range from simple matches, such as a known-bad hash, to sequences, such as a document viewer launching a shell that then opens a network connection. See [[Suspicious-Process-Behavior]].

Response capabilities vary. An agent may isolate a host, kill a process, quarantine a file, or roll back changes. These actions should be governed by policy because an automated response to a false positive can disrupt business operations.

Analysts triage alerts by examining the chain of events around the trigger. The goal is to decide whether the chain represents an intrusion. A rule that fires without enough context forces manual data gathering and slows response.

## Limitations

Visibility gaps. If an agent does not collect memory events, injection may be invisible. If it does not collect command lines, living-off-the-land is hard to detect. Know what your product collects.

Tamper risk. An attacker with sufficient privilege may disable an agent. Tamper protection and heartbeats reduce this risk. See [[Protected-Processes]].

Volume and cost. High-fidelity telemetry generates large data volumes. Organisations balance retention against storage cost, which affects how far back an analyst can search.

Encryption and noise. Encrypted traffic hides content, and legitimate software generates behaviour that resembles attacks. Baselines and correlation reduce false positives.

## Common Mistakes and Misconceptions

EDR is not antivirus. Antivirus blocks known malicious files; EDR records behaviour and supports investigation. Modern products combine both, but the concepts are distinct.

More telemetry is not always better. Unstructured, noisy events are hard to query. Quality and consistency matter more than raw volume.

An alert is not a conclusion. It is a prompt to investigate. Analysts must corroborate with multiple signals.

## Additional Lab Exercise

In an isolated Windows virtual machine with an EDR trial or Sysmon as a stand-in, perform harmless actions: start a process, open another process with a read-only handle, and connect to a local service. Query the central interface or event log for each action. Record which actions produced events and which did not. Write a short note describing the visibility gaps you found. Clean up all test artifacts.

## Advanced Perspective

Modern EDR platforms incorporate threat intelligence, such as known malicious hashes and domains, and behavioural models that score sequences of events. Cloud correlation compares signals across many customers, which reveals campaigns that would be invisible on one host.

Research focuses on reducing blind spots. Kernel-level telemetry, hardware features such as Intel Processor Trace, and memory scanning each add coverage. Attackers respond by using only legitimate operating system features, which keeps the detection problem difficult.

Privacy is a real concern. Command lines and file paths can contain personal data. Organisations must define retention, access control, and redaction policies before deploying telemetry widely.

## Historical Background

Early endpoint products were antivirus programs that scanned files for known signatures. They blocked malicious files but recorded little about behaviour. Investigators had to reconstruct activity from local logs, which were limited and easy to clear.

The need for better visibility led to Endpoint Detection and Response products. These agents collected process creation, network connections, and file changes and sent them to a central platform. Analysts could search history and see the chain of events around an alert. The category grew rapidly in the 2010s.

Modern products add memory telemetry, behavioural analytics, and automated response. Some combine EDR with antivirus in one agent. The direction of travel is toward richer collection and faster central analysis.

## Data Quality and Normalisation

Telemetry from different sources often describes the same event with different field names. A central platform must normalise these fields so that a query works across Windows, Linux, and macOS. Normalisation is a significant engineering effort and a source of subtle gaps.

Time synchronisation matters. If an endpoint clock is wrong, its events appear out of order in the central timeline. Use a time service and monitor for clock skew.

Identifier reuse is another normalisation challenge. A platform should pair every identifier with a start time so that a query for a process does not accidentally include a later process with the same number. See [[Process-Identifiers]].

## Query Design

Good queries are specific about time, identity, and behaviour. Start with a narrow window and widen only when necessary. Include the machine and user when the question is about a person's activity.

Use hashes and paths rather than names where possible. A name is easy to copy; a hash is not. If a hash is unknown, pivot to the path and parent for more context.

Avoid queries that return thousands of rows. Rarity and time bounds keep results manageable. When a broad search is necessary, aggregate counts first and then drill into the interesting groups.

## Cost and Privacy

High-fidelity telemetry is expensive to store. Organisations choose retention periods based on investigative needs and compliance requirements. A short retention period limits how far back an analyst can search after a delayed discovery.

Command lines, file paths, and user names can contain personal information. Access to telemetry should be controlled and audited. Redaction policies may be needed for sensitive data such as passwords passed incorrectly as arguments.

## Additional Lab Exercises

In an isolated lab with a Sysmon installation or an EDR trial, perform harmless actions and record which events appear. Test whether command lines, hashes, and parent identifiers are present. Try to inject indirectly by using a legitimate tool that opens another process with a read-only handle and observe whether the event appears. Write a short list of visibility gaps. Clean up all test artifacts.

## Defensive Checklist

- Inventory which telemetry categories your product collects.
- Verify that command lines, hashes, and parent identifiers are present.
- Monitor agent health and tamper events.
- Synchronise endpoint clocks.
- Pair process identifiers with start times in queries.
- Define retention and privacy policies before deployment.
- Test detection rules against clean activity.

## Building Coverage Maps

A coverage map lists the behaviours you care about and the telemetry required to detect each one. For process injection, the required fields include handle access, memory protection changes, and thread creation. For masquerading, they include executable path, hash, and command line. For privilege escalation, they include identity changes and privilege enablement.

Compare the map against what your product actually collects. Any row without a matching data source is a blind spot. Blind spots cannot be fixed by better rules; they require collection changes.

Prioritise gaps by likelihood and impact. Memory telemetry is expensive but necessary for injection detection. Command lines are cheap and reveal a great deal. Fix the cheap gaps first, then plan for the expensive ones.

## Validating Telemetry

Telemetry should be tested periodically. Create a harmless process, open a handle to it with a read-only right, and confirm the event appears. Check that the timestamp, user, and process identifiers are correct. Repeat after product upgrades, because schemas and defaults change.

Forwarding should be tested as well. An event that exists locally but never reaches the central platform is useless to analysts. Confirm end-to-end delivery with a known test action.

## Common Mistakes and Misconceptions Revisited

A high alert count does not mean good detection. It may mean noisy rules. Measure quality by how many alerts represent real incidents and how quickly an analyst can reach a conclusion.

A product that claims full coverage may still miss events that its collector does not support. Ask which callbacks or interfaces are used, and test them.

Telemetry is evidence, not truth in itself. An attacker who controls a machine may influence what is collected. Corroborate across sources where possible.

## Practice Questions

1. Why is a process identifier alone insufficient for long-term correlation?
2. Which telemetry fields are needed to detect DLL injection, and why?
3. How does central forwarding improve an investigation after host compromise?
4. What privacy risks arise from collecting command lines?

Answer these from the note before moving to the next chapter.

## Closing Perspective

EDR has changed process security from a live-inspection discipline into a historical-analysis discipline. An analyst no longer has to be watching a machine at the moment an event occurs. That shift is the single most important practical change in endpoint defence. It also raises the bar for collection: the record must be complete enough to answer questions that were not known when it was created.

## Key Takeaways

Collection comes before detection. A rule cannot fire on an event that was never recorded.

Process identifier alone is not a stable key. Pair it with start time and path.

Telemetry quality varies by platform and product. Verify coverage with harmless tests.

## Final Note on Scope

This note describes product categories rather than specific vendor capabilities. Features and field names differ between products, so verify what your own deployment collects before writing rules or claiming coverage. Lab exercises should use trial editions or free stand-ins such as Sysmon. Record what you observed, including events you expected but did not see, because those gaps matter more than the events that appeared. A coverage map built from those observations is more useful than a vendor's feature list.

## Summary

EDR telemetry is the central record of endpoint activity. For process security, the important categories are process, thread, memory, module, file, registry, network, and identity events. Collection usually happens through kernel callbacks or supported interfaces, and events flow through a local agent to a central platform. Detection rules operate on that data, but their quality depends on collection quality. Know your telemetry, query by process identifier within short windows, and plan for tamper risk and privacy.

## References

- [Microsoft Defender for Endpoint — Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Event Tracing for Windows — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing) — Microsoft. Accessed 2026-11-25.
- [eBPF documentation](https://ebpf.io/what-is-ebpf/) — eBPF Foundation. Accessed 2026-11-25.
- [Endpoint Security framework — Apple Developer](https://developer.apple.com/documentation/endpointsystem) — Apple. Accessed 2026-11-25.
- [Protected processes — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/protected-processes) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1562 Impair Defenses](https://attack.mitre.org/techniques/T1562/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SI-4 Information System Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
