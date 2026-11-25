---
title: Sysmon for Process Monitoring
aliases:
  - Sysmon Process
tags:
  - operating-system-security
  - process-security
  - windows-tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sysmon for Process Monitoring

> [!info]+ Key idea
>
> Sysmon is a Windows system service that logs detailed security events, including process creation, process access, remote threads, and network connections. It fills the gaps left by standard Windows event logs and is the most common source for process-level detection.

## Introduction

Windows Security logs record some process activity, but they lack detail by default. Command lines are often absent, and there is no record of memory access or thread creation. Sysmon, part of the Sysinternals suite, was created to provide that detail. It installs as a driver and a service, then writes events to its own event log.

For process security, Sysmon is central. Event identifier 1 records process creation with path, command line, hash, parent, and integrity level. Event 10 records one process opening another. Event 8 records remote thread creation. Events 7 and 26 record image loads. Together they cover the steps of injection and masquerading described in [[Process-Injection-Concepts]] and [[Process-Masquerading]].

This note explains Sysmon architecture, installation, configuration, the events most useful for process monitoring, and how to query them. It uses a lab virtual machine for all installation steps.

## Architecture

Sysmon has two components.

A kernel driver registers callbacks for the operations Sysmon monitors. Because it runs in kernel mode, it sees operations regardless of how user code invoked them. This is harder to evade than user-mode hooks.

A user-mode service receives data from the driver and writes events to the Microsoft-Windows-Sysmon/Operational event log. The service also reads the configuration from the registry and applies it at startup.

Configuration is stored as an XML file and imported with the `sysmon -accepteula -i config.xml` command. The configuration controls which events are generated and which processes or paths are excluded. Good configuration is the difference between useful telemetry and a flood of noise.

## Installation in a Lab

Download the official Sysmon package from Microsoft Learn, then install with an appropriate configuration:

```powershell
sysmon64.exe -accepteula -i C:\Lab\sysmon-config.xml
Get-Service Sysmon64
```

The first command installs the driver and service with a configuration file. `-accepteula` accepts the license; `-i` installs. The second checks that the service runs. The expected output shows a service in the Running state. Installation requires administrator privilege. Run this only in a disposable virtual machine.

To check the installed version and configuration:

```powershell
sysmon64.exe -v
sysmon64.exe -s
```

`-v` reports the version. `-s` prints the active configuration. The expected output is a version number and an XML block. Record the version when documenting events, because event fields change between releases.

To remove Sysmon during cleanup:

```powershell
sysmon64.exe -u
```

`-u` uninstalls the driver and service. Use it when finishing a lab exercise.

## Configuration Concepts

A Sysmon configuration is XML with a top-level `Sysmon` element and an `EventFiltering` section. Each event type has a rule with `onmatch` behaviour. Common settings are:

- `onmatch="include"` records only matching entries.
- `onmatch="exclude"` records everything except matching entries.
- Conditions such as `Image`, `CommandLine`, `ParentImage`, and `TargetImage` narrow a rule.

A minimal example for process creation might exclude known harmless system processes to reduce noise. A production configuration is much larger and is usually maintained as code.

> [!note]+
>
> Do not copy a large public configuration without testing it. Configurations written for one environment often break others by excluding important events or generating excessive volume.

## Key Process Events

| Event ID | Meaning | Process-security use |
|---|---|---|
| 1 | Process creation | Parent, command line, hash, integrity level |
| 2 | File creation time changed | Timestamp tampering |
| 5 | Process terminated | Confirms an exit |
| 7 | Image loaded | DLL and module provenance |
| 8 | CreateRemoteThread | Injection signal |
| 10 | Process accessed | Handle rights, injection preparation |
| 11 | File created | Persistence and payload drops |
| 12 | File creation streamed | Alternate data stream creation |
| 13 | Registry value modified | Persistence configuration |
| 17 | Pipe created | IPC setup |
| 18 | Pipe connected | IPC use |
| 22 | DNS query | Network destination |
| 26 | File executed remotely | Image execution from a handle |

Event 1 is the foundation. It contains `Image`, `CommandLine`, `ParentImage`, `User`, `Hashes`, and integrity information. Analysts use it to build process trees and to verify identity. See [[Process-Tree-Analysis]].

Event 10 includes `SourceImage`, `TargetImage`, and `GrantedAccess`. A request for memory write and thread creation rights is a strong injection signal.

Event 8 includes `SourceImage`, `TargetImage`, and `StartAddress`. A start address outside the target's modules suggests injected code.

## Querying Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-Sysmon/Operational'
    Id=1
} -MaxEvents 10 | Select-Object TimeCreated, Id, Message
```

`Get-WinEvent` reads event logs. The `FilterHashtable` selects the Sysmon operational log and event identifier 1. `MaxEvents` limits the result. `Select-Object` keeps the time, identifier, and message. The expected output is a list of recent process creation events with detailed messages. Sysmon must be installed, or the command returns an error.

To search for a specific process name:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-Sysmon/Operational'
    Id=1
} | Where-Object { $_.Message -like '*powershell*' } |
    Select-Object -First 5 TimeCreated, Message
```

`Where-Object` filters messages containing a keyword. The expected output is up to five events. Filtering after retrieval is slower than using structured fields, so use it for small logs or lab work.

To export events for analysis:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-Sysmon/Operational'
    Id=1,8,10
} | Export-Csv C:\Lab\sysmon-process.csv -NoTypeInformation
```

`Export-Csv` writes selected events to a file. `NoTypeInformation` removes a header line that older tools dislike. The expected result is a CSV file. Check the path exists before running. Treat exported data as sensitive because it contains command lines and user names.

## Detection Examples

Unusual parent for a shell. Look for event 1 where `ParentImage` is an office application and `Image` is a command shell. Combine with the command line for context.

Injection preparation. Look for event 10 where `SourceImage` is an untrusted process and `TargetImage` is a browser or security agent, with `GrantedAccess` including memory write. Follow with event 8 for the same pair.

Masquerading. Look for event 1 where the file name resembles a system utility but the hash does not match the known good value for that path.

Remote execution. Look for event 26, which indicates a file was executed in the context of another process. This is a strong signal of injection.

> [!warning]+
>
> Do not forward raw Sysmon events without a retention policy. Command lines and hashes can contain sensitive information. Follow your organisation's data-handling rules.

## Common Mistakes and Misconceptions

Sysmon is not an antivirus product. It records events; it does not block actions by itself. Detection rules must be built on top of the data.

A missing event does not prove an action did not occur. The configuration may exclude it, the log may have been cleared, or forwarding may have failed.

Event schemas change between versions. A rule written for one version may need adjustment after an upgrade. Record the version with your detection logic.

## Additional Lab Exercise

In an isolated Windows virtual machine, install Sysmon with a minimal configuration that includes process creation and process access. Start Notepad from PowerShell. Query event 1 and confirm that the event shows the parent, path, and hash. Then use Process Explorer to view a harmless process and check whether any process access events appear. Export the events to CSV and inspect the fields. Uninstall Sysmon afterwards.

## Advanced Perspective

Sysmon logs locally by default. In enterprise deployments, events are forwarded to a Windows Event Forwarder or an agent that sends them to a central platform. Central collection protects the record if the endpoint is compromised.

Sysmon can be configured to capture command lines containing sensitive data. Organisations often exclude specific processes from command-line capture to reduce exposure. This is a privacy decision that should be documented.

Kernel callbacks give Sysmon strong visibility, but a rootkit that modifies kernel behaviour can still interfere. Combining Sysmon with a security product that has its own telemetry source reduces this risk. See [[EDR-Telemetry]].

## Historical Background

Sysmon was created by Mark Russinovich and David Solomon at Sysinternals, a company later acquired by Microsoft. It was released in 2008 as a free tool. The motivation was a gap in Windows logging: administrators could see that a process started but not its command line, parent in rich detail, or hash.

Sysmon filled that gap by installing a kernel driver that registers callbacks for process, thread, file, registry, and network activity. Because it observes at the kernel level, it is harder to evade than user-mode hooks. Events are written to a dedicated channel, which keeps them separate from noisy system logs.

The security community adopted Sysmon widely because it works with any log collector and needs no licence beyond the free tool. Detection content such as SwiftOnSecurity's configuration and the MITRE ATT&CK mapping became common references. Organisations now treat Sysmon as a standard telemetry source alongside built-in Windows auditing.

## Understanding Event Fields

Event 1 deserves close study because it carries so much information.

`ProcessId` is the identifier of the new process. `ParentProcessId` names the creator. `Image` is the full path of the executable. `CommandLine` is the argument string. `Hashes` contains a SHA256 value and often other hashes. `User` names the account. `IntegrityLevel` reports the mandatory level. `ParentImage` gives the creator's path.

Each field supports a different question. The image path and hash verify identity. The command line reveals intent and obfuscation. The parent identifier builds trees. The user gives accountability. The integrity level shows whether the process is elevated.

Event 10 uses `SourceImage` and `TargetImage` instead of a single process. `GrantedAccess` is a hexadecimal mask. Interpreting it requires mapping bits to rights such as memory read, memory write, and thread creation. A source that requests memory write against a target it has no relationship with is a strong signal.

Event 8 uses `SourceImage`, `TargetImage`, and `StartAddress`. The start address tells you where the new thread begins. If it lies inside a known module, the event may be legitimate. If it points into an anonymous memory region, injection is likely.

## Building a Detection Rule

Start with a question, such as "is a document viewer launching a command shell?" Write the condition in terms of event fields: event 1 where ParentImage ends with the viewer name and Image ends with a shell name. Test it against clean lab activity before deployment.

Next, add context. Include the command line and hash in the alert so an analyst can judge immediately. A rule that produces an alert with only an event identifier forces manual work.

Then consider exceptions. An organisation may legitimately use a viewer that launches a helper. Tag the exception by hash rather than by name, because a name is trivial to copy.

Finally, define the response. Should the analyst investigate, isolate the host, or escalate? A rule without a defined response is often ignored.

## Common Mistakes and Misconceptions Revisited

A Sysmon event is evidence of an operation, not proof of intent. A remote thread may come from a debugger. A hash mismatch may come from a software update. Combine events and context.

Configuration changes must be tested. An exclusion intended to reduce noise can also remove a critical detection. Keep configurations in version control and review each change.

Sysmon does not block anything. A detection rule that fires after a malicious action may be too late. Pair monitoring with prevention such as application control and protected processes.

## Additional Lab Exercises

In an isolated Windows virtual machine, complete these exercises. First, install Sysmon with a minimal configuration and confirm the service runs. Second, start a harmless process and query event 1, identifying each field described above. Third, use a legitimate tool such as Process Explorer to inspect a process and check whether any process access events appear. Fourth, export events to CSV and write a small PowerShell script that counts events by identifier. Uninstall Sysmon when finished.

## Defensive Checklist

- Install a documented configuration and keep it in version control.
- Include process creation, process access, and remote thread events.
- Collect image loads where module provenance matters.
- Forward events to a central store quickly.
- Record the Sysmon version with detection rules.
- Test rules against clean activity before deployment.
- Handle exported command lines as sensitive data.

## Comparing Sysmon with Built-in Auditing

Built-in Windows auditing records process creation, logon, and privilege events. It needs no extra software and is managed through Group Policy. Sysmon records more detail: command lines are included regardless of the separate audit setting, hashes are computed, and events cover process access, remote threads, and image loads.

The two sources complement each other. Built-in logs carry authoritative logon and policy events that Sysmon does not produce. Sysmon carries the process and memory detail that built-in logs lack. An organisation that can run both gets the best coverage.

Configuration effort differs. Built-in auditing is enabled with a few policy settings. Sysmon needs an XML configuration that must be tested and maintained. The extra effort buys much richer data. See [[Windows-Event-Logs-Process]].

## Measuring Detection Coverage

A practical way to assess Sysmon coverage is to map your detection rules to the event identifiers they use. If most rules depend on event 1 only, the environment is blind to injection steps that produce events 8 and 10. If no rules use event 26, file-execution-based injection will be missed.

Run a coverage review after each configuration change. Confirm that the events you expect are still produced. A configuration edit that adds an exclusion can silently remove a critical signal.

Document the mapping between events and MITRE ATT&CK techniques. This reveals which techniques have no telemetry and guides the next configuration improvement.

## Final Note on Scope

Install and configure Sysmon only in an isolated lab until the configuration is tested. Keep configurations in version control and review changes. Exported events contain sensitive command lines and should be handled accordingly.

## Summary

Sysmon is a Windows service and driver that writes detailed security events. Event 1 records process creation with path, command line, hash, and parent; event 10 records process access; event 8 records remote threads; events 7 and 26 record image activity. Install it with a tested configuration in a lab, query with `Get-WinEvent`, and export with `Export-Csv`. Sysmon provides data, not decisions; detection rules and central forwarding turn that data into defence.

## References

- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Sysmon event reference — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/use-sysmon-to-monitor-and-collect-security-events) — Microsoft. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-winevent) — Microsoft. Accessed 2026-11-25.
- [Windows Event Log — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-25.
- [Process Explorer — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1036 Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AU-2 Event Logging](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
