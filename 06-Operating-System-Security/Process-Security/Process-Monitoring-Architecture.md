---
title: Process Monitoring Architecture
aliases:
  - Process Monitoring Architecture
tags:
  - operating-system-security
  - process-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Monitoring Architecture

> [!info]+ Key idea
>
> A process monitoring system has four layers: collection at the kernel, local processing, transport to a central store, and analysis. Weakness in any layer creates a visibility gap that no detection rule can repair.

## Introduction

Individual tools such as `ps`, Sysmon, and PowerShell answer questions on one machine. An organisation needs a system that collects process data from many machines, preserves it, and supports analysis over time. That system is a monitoring architecture.

The design matters for security. An attacker who compromises an endpoint may try to stop collection, clear local logs, or block transport. A well-designed architecture assumes endpoint compromise and protects the path from the endpoint to the analyst.

This note explains the layers, the design choices at each one, and how to reason about failure. Related notes cover [[EDR-Telemetry]], [[Sysmon-Process]], [[Windows-Event-Logs-Process]], and [[Process-Security-Limitations]].

## The Four Layers

Layer one is collection. An agent or kernel component observes process creation, thread activity, memory changes, file and registry writes, and network connections. The collection source determines what is visible. Kernel callbacks are stronger than user-mode hooks because they operate below the application.

Layer two is local processing. The agent filters, normalises, and buffers events. Filtering reduces volume; normalisation gives fields consistent names; buffering keeps events during a network outage. Each step can lose data if misconfigured.

Layer three is transport. Events move from the endpoint to a collector over the network. Transport must be authenticated so a malicious endpoint cannot inject false events, and encrypted so command lines and user names are protected in transit.

Layer four is central analysis. Events are stored in a searchable system where detection rules run and analysts query. Retention, indexing, and access control live here.

```mermaid
flowchart TD
    A["Endpoint kernel"] --> B["Collection agent"]
    B --> C["Local filter and buffer"]
    C --> D["Authenticated transport"]
    D --> E["Central collector"]
    E --> F["Event store"]
    F --> G["Detection rules"]
    F --> H["Analyst queries"]
```

The diagram shows the flow. A break anywhere before the event store means the analyst never sees the record. Security design focuses on keeping each layer healthy and on detecting deliberate interference.

## Collection Design

Collection can use several sources.

Kernel callbacks notify an agent when a process or thread is created, an image is loaded, or a handle is opened. Windows exposes these through documented callback interfaces. Sysmon uses this approach. See [[Sysmon-Process]].

Audit subsystems record selected system calls. Linux auditd and the Windows Security log are examples. They are configurable and standard, but they may lack memory detail. See [[Windows-Event-Logs-Process]].

eBPF programs run in the kernel and can observe events with lower overhead than ptrace-based tracing. They are increasingly common on Linux. See [[strace]] for the older approach.

Supported frameworks such as Apple's Endpoint Security provide a stable interface for security products on macOS.

A robust agent uses more than one source where possible. If one interface is disabled, another may still produce data.

## Filtering and Normalisation

Filtering decisions are dangerous. Excluding a noisy process may also exclude a malicious action by that process. A better approach is to collect broadly and filter at analysis time, if storage permits.

Normalisation turns product-specific field names into a common schema. A process creation event should expose a timestamp, identifier, parent identifier, executable path, command line, user, and hash regardless of the source platform. Without this, a rule must be rewritten for each platform.

Buffering protects against outages. An agent that drops events when the collector is unreachable creates a gap exactly when an attacker may be active. Size the buffer for the expected outage and alert when it fills.

> [!note]+
>
> A monitoring system is only as good as its weakest collection layer. Detection engineering cannot compensate for an event that was never produced.

## Transport and Trust

Transport must authenticate the source so that an attacker cannot inject fabricated events. It must also encrypt data because command lines often contain sensitive information.

Central collection should use credentials distinct from local administrator accounts. If the same account can clear local logs and access the central store, a single compromise defeats both.

Agent health should be monitored. A heartbeat or a periodic test event reveals an agent that stopped reporting. Heartbeats are not proof of collection quality, but they detect complete failure.

## Central Storage and Analysis

The event store must support fast queries by time, machine, user, and process identifier. Indexing these fields is standard. Pair process identifiers with start times to handle reuse. See [[Process-Identifiers]].

Detection rules run on stored events. Simple rules match a field; complex rules correlate a sequence across event types. See [[Suspicious-Process-Behavior]].

Retention is a policy decision. Short retention saves cost but limits investigations into slow attacks. Long retention supports deep analysis but raises privacy and storage concerns.

Access control on the store matters because it contains command lines, paths, and user names. Audit access to the telemetry itself.

## Failure Modes

Agent disabled. An attacker with privilege may stop the service. Mitigations include tamper protection, protected processes, and health monitoring. See [[Protected-Processes]].

Log cleared. Local logs can be erased. Forwarding to a central store before an attacker acts preserves the record. Event 1102 records log clearing on Windows.

Network outage. Events may be lost if the buffer overflows. Alert on buffer pressure.

Clock skew. Incorrect endpoint clocks break correlation across machines. Use a time service and monitor for drift.

Schema change. A product upgrade may rename fields. Test rules after upgrades.

Namespace confusion. Container events may use different identifiers. Record namespace context with each event. See [[Linux-Namespaces-Process]].

## Design Questions

Before deploying, answer these questions. What process events are collected, and which are not? How long are events retained? What happens when the collector is unavailable? Who can disable the agent? How is telemetry access audited? What is the test procedure after an upgrade?

A design that cannot answer these questions has gaps. Write the answers down and review them after changes.

## Common Mistakes and Misconceptions

More events are not always better. Unstructured high-volume data is hard to query and expensive to store. Collect events that answer defined questions.

A heartbeat is not proof of detection. It proves the agent process is alive, not that every event type is being collected correctly.

Central storage is not a backup of the endpoint. It is a separate evidence source with its own trust properties.

## Additional Lab Exercise

In an isolated Windows virtual machine with Sysmon installed, configure local forwarding of Sysmon events to a second virtual machine using Windows Event Forwarding. Stop the Sysmon service on the source and confirm that the collector sees a gap. Restart it and confirm events resume. Record which layer failed and what signal revealed it. Uninstall or disable the test configuration when finished.

## Advanced Perspective

Large organisations use a tiered design. Endpoints forward to regional collectors, which forward to a central store. This reduces network load and allows local analysis even when the wide area network is unavailable.

Some architectures add a stream-processing layer that scores events in real time before storage. This reduces volume but risks losing raw evidence. Keeping a shorter raw store alongside processed results is a common compromise.

Research in this area focuses on tamper-evident logging, where the collector can detect whether events were removed or altered. Cryptographic chaining of records is one approach. It does not prevent deletion by a privileged attacker on the collector, but it makes it visible.

## Sizing and Capacity Planning

Collection volume depends on the environment. A busy web server produces far more process and network events than a quiet workstation. Estimate volume from a representative sample before choosing storage.

A useful method is to measure events per endpoint per day for one week, then multiply by the fleet size and the retention period. Add headroom for incidents, when activity increases. Underestimating volume leads to short retention and lost history.

Network bandwidth matters during a large incident when many agents forward events at once. Compress events in transit and use regional collectors to reduce wide area traffic. Test the design under a simulated burst.

## Observability of the Monitoring System Itself

A monitoring platform must monitor itself. Useful health signals include agent version distribution, last event time per endpoint, buffer usage, and collector queue depth. A sudden drop in event volume across many machines may indicate a collector problem rather than a security improvement.

Build a dashboard that shows coverage by machine. An analyst should be able to see which endpoints are reporting and which have gone silent. Silent endpoints are where an attacker may be working undetected.

Alert on monitoring failures. If the platform cannot tell you it is broken, it cannot be trusted.

## Privacy and Legal Considerations

Process telemetry contains user names, command lines, file paths, and network addresses. These may reveal personal information. Define who may access the data and for what purpose. Audit that access.

Some jurisdictions restrict how long such data may be retained. Work with legal and privacy teams before setting retention. Redaction of known secret patterns can reduce risk but may also remove useful evidence.

Least privilege applies to the monitoring platform as well. Analysts should see the data needed for their role, not the entire fleet.

## Common Mistakes and Misconceptions Revisited

A collector that receives events is not necessarily storing them. Verify the full path from endpoint to queryable record with a known test event.

A high event count is not a sign of good health. It may reflect a noisy source that crowds out important events.

A monitoring outage does not mean nothing happened. It means you cannot know. Record outages in the incident timeline.

## Additional Lab Exercises

In an isolated two-machine lab, configure Windows Event Forwarding from a source to a collector. Measure how long a test event takes to appear. Disconnect the network and generate events on the source, then reconnect and confirm delivery. Document what happened during the outage. Check the collector's health view and identify which signals revealed the problem.

## Practice Questions

1. Name the four layers of a monitoring architecture.
2. Why should filtering be done carefully at the endpoint?
3. What does an agent heartbeat prove, and what does it not prove?
4. Why should central storage use different credentials from local administration?

## Threat Model for the Platform

A monitoring platform should be designed against a clear threat model. Assume that an attacker can gain administrative rights on an endpoint. What can they then do? They may stop the agent, delete local logs, change the system clock, modify configuration, or generate noise to force log rotation.

For each action, identify the design response. Stopping the agent is met with tamper protection and health alerts. Deleting local logs is met with immediate forwarding. Clock changes are met with monitoring for time drift. Configuration changes are met with file integrity monitoring. Noise is met with rate-based alerting and adequate storage.

Next, assume the attacker gains access to a collector. The response is separate credentials, restricted access, and tamper-evident storage. Finally, assume the attacker gains analyst credentials. The response is least privilege and audit of queries.

A platform designed without a threat model tends to optimise for the happy path. A platform designed with one survives the failure path.

## Building a Test Plan

A test plan lists the signals the platform must produce and a harmless action that generates each one. Include process creation, process exit, network connection, file write, registry change, and privilege enablement. For each, record the expected event fields and the time to appear in the central store.

Run the plan after initial deployment and after every upgrade. Store the results. A test that fails after an upgrade is far cheaper to fix than a detection gap discovered during an incident.

Include negative tests. Confirm that a process filtered out by policy does not appear, and that the exclusion is documented. Confirm that an agent that stops produces a health alert.

## Quick Reference

- Collection source: kernel callbacks, audit, or eBPF.
- Local steps: filter, normalise, buffer.
- Transport: authenticated, encrypted, resilient to outages.
- Storage: indexed by time, machine, user, and process instance.
- Analysis: rules plus analyst queries over retained events.
- Failure signals: missing heartbeats, buffer pressure, log gaps, clock drift.

Use this list when reviewing a design or diagnosing a gap.

## Relation to Other Chapters

This note depends on ideas from several earlier notes. Kernel collection builds on the process model in [[Process-and-Thread-Fundamentals-OS]]. Event content comes from [[Sysmon-Process]] and [[Windows-Event-Logs-Process]]. Analysis depends on [[Process-Tree-Analysis]] and [[EDR-Telemetry]]. The limits of the platform are discussed in [[Process-Security-Limitations]]. Reading those notes first makes this architecture easier to follow.

## Closing Perspective

A monitoring architecture is infrastructure, and infrastructure succeeds when it is boring. Nothing is more reassuring than a platform that quietly collects the same fields every day for years. The excitement belongs in the analysis, not in the plumbing. Invest in the unglamorous work of sizing, health monitoring, retention policy, and regular testing, because those choices decide whether an investigation is possible at all.

## Practice Questions Revisited

1. What is the difference between a filter and a normalization step?
2. Why can a buffered agent survive a collector outage but not a long one?
3. Which health signal would reveal that an agent stopped reporting?
4. Why must transport be authenticated as well as encrypted?

Answer these without looking back, then check your answers against the note.

## Key Takeaways

Collection comes before analysis. Missing events cannot be recovered by rules.

Central forwarding and distinct credentials preserve evidence after endpoint compromise.

Monitor the monitor: health, coverage, and outages are security signals.

## Final Note on Scope

The lab exercise uses two virtual machines and built-in forwarding. Do not change forwarding configuration on production systems without change control. Document each layer's behaviour so that a future failure can be diagnosed quickly. Record the expected event flow as a diagram in your own notes; a picture of the intended path makes an actual outage easier to locate.

## Summary

A process monitoring architecture has four layers: kernel collection, local processing, authenticated transport, and central storage with analysis. Collection source decides visibility; filtering and buffering decide completeness; transport decides integrity and privacy; storage decides what can be investigated later. Design for endpoint compromise with tamper protection, central forwarding, health monitoring, and clear retention policy. Test each layer because a failure before storage cannot be repaired by rules.

## References

- [Windows Event Forwarding — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/use-windows-event-forwarding-to-assist-in-intrusion-detection) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Event Tracing for Windows — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing) — Microsoft. Accessed 2026-11-25.
- [eBPF documentation](https://ebpf.io/what-is-ebpf/) — eBPF Foundation. Accessed 2026-11-25.
- [auditd — Linux man-pages](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [Protected processes — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/protected-processes) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AU-6 Audit Review and SI-4 Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [MITRE ATT&CK: T1562 Impair Defenses](https://attack.mitre.org/techniques/T1562/) — MITRE. Accessed 2026-11-25.
