---
title: Windows Security Monitoring
aliases:
  - Windows Security Telemetry
tags:
  - operating-system-security
  - windows-security
  - monitoring
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Security Monitoring

> [!info]+ Key idea
> Windows security monitoring combines events from the Security log, Sysmon, PowerShell, Defender and the host firewall into correlated evidence that can reveal an intrusion in progress.

## 1. Fundamentals

Monitoring is the continuous collection and analysis of security telemetry. It differs from a one-time audit. An audit answers what the state is now. Monitoring answers what changed and what actions occurred over time.

Windows produces several complementary telemetry sources. The Security log records authentication, policy changes and audited object access. Sysmon records detailed process, network, file and registry activity. PowerShell logging records script content. Defender records detections and health. The firewall records dropped connections.

No single source is complete. A process creation event without a parent command line is hard to interpret. A logon event without network context is ambiguous. Correlation across sources turns weak signals into reliable detections.

Monitoring also has an operational side. Collectors must be healthy, logs must be forwarded, and time must be synchronised. A collector that stops receiving events is a blind spot.

> [!note]+ Detection versus prevention
> Monitoring detects activity after or during an action. It does not replace hardening or prevention. The strongest posture combines both.

## 2. Technical Internals

A practical monitoring design has three layers.

- Collection. Agents or built-in forwarding gather events from each host. Windows Event Forwarding works without a third-party agent. Sysmon must be installed separately.
- Transport. Events move to a central store with authentication and encryption. Buffering handles network outages.
- Analysis. Rules and queries correlate events and produce alerts. Analysts investigate alerts and tune rules.

Important event families include logons, process creation, account changes, privilege use, policy changes, command execution, network connections and file writes. [[Windows-Event-Logs-OS]] and [[Sysmon-OS]] list the specific sources.

Correlation keys tie events together. A logon session identifier connects a logon to later process creation. A process identifier connects process creation to network connections and file writes. A user security identifier connects authentication to account actions.

Time synchronisation matters because correlation relies on ordering. Domain members synchronise through the Windows Time service. A clock skew can place events in the wrong order and break a detection.

```mermaid
flowchart TD
    A["Host generates events"] --> B["Local log channels"]
    B --> C["Forwarding subscription collects events"]
    C --> D["Central store receives records"]
    D --> E["Correlation by session and process identifiers"]
    E --> F["Detection rules evaluate patterns"]
    F --> G["Alert produced"]
    G --> H["Analyst investigates"]
```

The diagram shows that correlation happens after central collection. A collector that receives only one channel cannot perform full correlation.

## 3. Security Analysis

Monitoring detects behaviours that prevention misses. A valid administrator credential used from an unusual location is not a policy violation but is suspicious. A signed binary that loads a DLL from a temporary directory is suspicious even if neither file is known malware.

The main risk is noise. A rule that alerts on every PowerShell process will overwhelm analysts. Rules should combine several conditions and be tuned with baseline data.

A second risk is gap. An attacker who disables a local agent may still generate events that another source captures. Multiple independent sources reduce this. Monitor the health of the monitoring system itself.

A third risk is privacy. Command lines and script blocks may contain sensitive data. Restrict access to the telemetry store and define retention according to policy.

> [!warning+] Monitor the monitors
> An alert that stops firing may mean no attack or a broken collector. Track event volume and agent health as first-class signals.

## 4. Practical Implementation

These commands perform read-only health checks and simple correlations on one host.

```powershell
Get-WinEvent -ListLog 'Security','Microsoft-Windows-Sysmon/Operational','Microsoft-Windows-PowerShell/Operational' |
    Select-Object LogName, RecordCount, LastWriteTime, IsEnabled
```

Get-WinEvent with ListLog accepts several log names. Select-Object prints names, record counts, last write times and enabled state. This confirms that expected channels are active. Read only.

```powershell
Get-Service -Name WinDefend,Sysmon -ErrorAction SilentlyContinue |
    Select-Object Name, Status, StartType
```

Get-Service selects the Defender and Sysmon services. ErrorAction handles an absent Sysmon install. Select-Object prints state. This is a health check.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4624; StartTime = (Get-Date).AddHours(-1) } -MaxEvents 10 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent reads successful logons from the last hour. StartTime is computed from Get-Date. MaxEvents limits output. This is a simple recent-activity check.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-Sysmon/Operational'; Id = 1 } -MaxEvents 10 |
    Select-Object TimeCreated, Id, Message
```

This reads Sysmon process creation events. Results depend on Sysmon being installed and configured. Read only.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 1102 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 1102 records log clearing. Any result is a high-priority finding. Read only.

```powershell
Get-Command Get-WinEvent -Syntax
```

Get-Command prints syntax for Get-WinEvent so you can confirm parameters before scripting.

> [!important]+ No changes
> Do not clear logs or stop services during this exercise. Monitoring health checks are read-only.

## 5. Advanced Topics

Windows Event Forwarding subscriptions can target specific event identifiers, reducing volume. A source computer group policy points to the collector. The collector subscribes to the channels it needs. This is a built-in option for organisations that do not have a commercial SIEM.

Sigma rules provide a portable way to describe detections. A rule specifies the log source, the selection conditions and the expected result. Analysts translate rules into queries for their platform.

Behavioural detection looks for sequences rather than single events. A document reader spawning a shell, followed by a network connection from that shell, is a stronger signal than either event alone. [[Attack-Surface-Reduction]] blocks some of these sequences directly.

Researchers study detection evasion. Attackers use signed binaries, live-off-the-land commands and memory-only payloads to reduce event volume. Defenders respond with ETW telemetry and script logging.

## Summary

Windows security monitoring combines Security, Sysmon, PowerShell, Defender and firewall telemetry. Correlation by session and process identifiers turns weak signals into reliable detections. Monitor collector health, tune rules against a baseline and protect sensitive telemetry.

## Cross-Links

- [[Windows-Event-Logs-OS]] describes the channels.
- [[Sysmon-OS]] supplies detailed events.
- [[Windows-Event-Log-Analysis-PS]] builds queries.
- [[Windows-Security-Limitations]] explains what monitoring cannot see.

## References

- [Windows Event Forwarding](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wecutil) — Microsoft. 2026. Accessed 2026-11-25.
- [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. 2026. Accessed 2026-11-25.
- [Windows security monitoring](https://learn.microsoft.com/en-us/windows/security/threat-protection/monitoring) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
