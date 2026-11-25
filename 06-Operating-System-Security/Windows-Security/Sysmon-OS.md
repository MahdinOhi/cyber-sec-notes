---
title: Sysmon
aliases:
  - Windows Sysmon
  - System Monitor
tags:
  - operating-system-security
  - windows-security
  - monitoring
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sysmon

> [!info]+ Key idea
> Sysmon is a Windows system service and device driver that logs detailed process, network, file and registry activity to a dedicated event channel for detection and investigation.

## 1. Fundamentals

Sysmon is part of the Sysinternals suite from Microsoft. It stays resident after installation and records events that normally require several separate Windows features. Its events are written to the Microsoft-Windows-Sysmon/Operational log.

The value of Sysmon is context. A Windows security event may say that a process started. Sysmon adds the full command line, the parent process, the user, the image hash and the session. This detail is what makes detection rules reliable.

Sysmon uses a configuration file that defines which events to collect and which processes or paths to exclude. A good configuration balances visibility with volume. Community configurations exist as starting points, but every environment should tune them.

Sysmon is not an antivirus product. It does not block activity by default. It records activity so that defenders can detect and investigate. Some rules can block or flag malicious behavior, but its primary role is telemetry.

> [!note]+ Driver dependency
> Sysmon installs a kernel driver to collect much of its telemetry. That driver runs with full privilege. Keep it updated and protect the configuration from tampering.

## 2. Technical Internals

Sysmon records many event identifiers. The most used ones are listed below.

- Event 1 records process creation with image path, command line, parent, user and hash.
- Event 3 records network connections with process, address, port and direction.
- Event 6 records driver loading with image path and signature information.
- Event 7 records image loading within a process.
- Event 8 records remote thread creation, a common injection technique.
- Event 10 records a process opening a handle to another process, including granted rights.
- Event 11 records file creation.
- Event 12 and 13 and 14 record registry key and value changes.
- Event 15 and 17 and 18 record named pipe and WMI activity.
- Event 22 records DNS queries.
- Event 26 records a file being copied or moved, with the source and target paths.

Configuration rules use filters on fields such as Image, CommandLine, ParentImage, TargetFilename and DestinationPort. Rules can include or exclude matches. An exclude rule reduces volume but creates a blind spot if it is too broad.

The device driver collects low-level activity and sends it to the user-mode service. The service applies configuration rules and writes events through Event Tracing for Windows. Because events pass through the service, a compromised service can stop logging. Protect it and forward events off-host.

Event 10 is especially valuable for credential theft detection. A process that requests PROCESS_VM_READ access to LSASS is suspicious. Event 1 with a parent-child pair such as an Office application spawning a shell is another strong signal. [[LSASS]] and [[Attack-Surface-Reduction]] describe the underlying behaviours.

```mermaid
flowchart TD
    A["Kernel activity occurs"] --> B["Sysmon driver observes"]
    B --> C["Sysmon service applies configuration"]
    C --> D{"Included by rules"}
    D --> E["Event discarded"]
    D --> F["Event written to Operational channel"]
    F --> G["Forwarding sends copy to collector"]
    G --> H["Detection rule evaluates event"]
```

The filtering step matters. A rule that excludes a common path can hide an attacker who operates there.

## 3. Security Analysis

Sysmon gives defenders visibility that Windows alone does not provide. Command-line capture, image hashes, parent-child relationships and handle access are the foundations of modern Windows detection.

The main risk is volume. A default or community configuration can produce thousands of events per hour on a busy host. Storage and analysis costs grow. Tune exclusions carefully and monitor event volume after changes.

A second risk is configuration tampering. An attacker with administrative privilege can unload the driver or replace the configuration. Tamper protection in endpoint products helps. Forwarding events immediately limits the value of local tampering.

A third risk is misinterpretation. A suspicious-looking event may be legitimate administrative activity. Detection rules should consider the user, the parent process and the destination, not a single field.

> [!warning]+ Exclusions hide evidence
> Every exclusion is a deliberate blind spot. Document who requested it and review it periodically.

## 4. Practical Implementation

These commands inspect Sysmon state and events. They are read-only.

```powershell
Get-Service -Name Sysmon -ErrorAction SilentlyContinue | Select-Object Name, Status, StartType
```

Get-Service reads services. The Name parameter selects Sysmon. ErrorAction handles an absent service. Select-Object prints state. This confirms whether Sysmon is running.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -MaxEvents 5 |
    Select-Object TimeCreated, Id, ProviderName
```

Get-WinEvent reads the Sysmon channel. MaxEvents limits output. Select-Object prints time, identifier and provider. This confirms that events are being written.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-Sysmon/Operational'; Id = 1 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent with FilterHashtable selects process creation events. MaxEvents limits output. Select-Object prints fields. Read only.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-Sysmon/Operational'; Id = 10 } -MaxEvents 5 |
    Where-Object { $_.Message -match 'lsass' } | Select-Object TimeCreated, Id, Message
```

This selects process-access events and filters for LSASS. It is a read-only detection query. Auditing of Sysmon itself is not required, but the driver must be running.

```powershell
Get-Command Get-WinEvent -Syntax
```

Get-Command prints syntax for Get-WinEvent to confirm filter parameters before scripting.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Sysmon' -ErrorAction SilentlyContinue | Format-List
```

Get-ItemProperty reads service configuration. ErrorAction handles an absent key. Format-List shows details. Read only.

> [!important]+ Installation is a change
> Installing or updating Sysmon changes the host and loads a driver. Practise only in a disposable virtual machine with a snapshot. Do not copy a community configuration blindly into production.

## 5. Advanced Topics

Sysmon configuration uses an XML schema. A rule can target a specific event identifier and include or exclude field values. Analysts build configurations that capture high-value activity while dropping noise from known-good processes.

Image hashes in Sysmon events support verification. A hash can be compared with a threat intelligence source or with an internal allowlist. Microsoft changed hash algorithms over time, so check which hash types the installed version reports.

Event 3 network connections combined with event 1 process creation reveals which process initiated a connection. This pairing is far more useful than firewall logs alone. It supports detection of command-and-control activity.

Researchers study Sysmon evasion. Attackers can avoid process creation by using existing processes, or can inject code that generates events under a benign parent. Event 8 remote thread and event 10 handle access help reveal these techniques.

For detection engineering, Sysmon events feed a SIEM where rules correlate multiple event types. A single event rarely proves malicious activity. [[Windows-Security-Monitoring]] covers correlation.

## Summary

Sysmon adds detailed Windows telemetry through a driver and service. Key events cover process creation, network connections, driver loads, image loads, handle access, file creation and registry changes. Configuration controls volume, and forwarding protects evidence.

## Cross-Links

- [[Windows-Event-Logs-OS]] explains the log infrastructure.
- [[LSASS]] is protected by handle-access monitoring.
- [[Windows-Event-Log-Analysis-PS]] queries events.
- Sysmon lab: `06-Operating-System-Security/Practical-Labs/Windows-Security/Sysmon-Configuration-Lab.md`.

## References

- [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. 2026. Accessed 2026-11-25.
- [Sysmon event reference](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#events) — Microsoft. 2026. Accessed 2026-11-25.
- [Sysmon configuration schema](https://github.com/Sysinternals/Sysmon/wiki/Configuration) — Microsoft Sysinternals. 2026. Accessed 2026-11-25.
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
