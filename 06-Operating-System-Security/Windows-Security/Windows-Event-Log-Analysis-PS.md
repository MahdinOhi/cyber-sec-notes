---
title: Windows Event Log Analysis with PowerShell
aliases:
  - PowerShell Event Log Analysis
tags:
  - operating-system-security
  - windows-security
  - scripting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Event Log Analysis with PowerShell

> [!info]+ Key idea
> PowerShell event log analysis uses Get-WinEvent with filter hash tables and XML data to find failed logons, process creation, privilege use and tampering without changing the log.

## 1. Fundamentals

Event log analysis turns raw records into answers. PowerShell provides Get-WinEvent, which can read both classic logs such as Security and modern channels such as Sysmon. It supports filtering by log name, identifier, time and provider.

The simplest filter is a hash table passed to the FilterHashtable parameter. Keys such as LogName, Id, StartTime and ProviderName narrow the query before records are returned. This is much faster than reading all records and filtering afterwards.

More precise queries use XPath with the FilterXPath parameter, or structured XML with the Xml property of each event. Message text is localized and can change between versions, so scripts should rely on identifiers and XML fields.

Common investigations include failed logons, logon type analysis, process creation, account changes and log clearing. Each maps to a set of event identifiers described in [[Windows-Event-Logs-OS]] and [[Windows-Security-Auditing]].

> [!note]+ Read-only work
> Every query in this note reads events. It does not clear, export or modify the log. Evidence preservation comes before analysis.

## 2. Technical Internals

Get-WinEvent reads EVTX files through the Event Log service. FilterHashtable is converted into a structured query, so filtering happens close to the store. The result is a collection of EventInfo objects.

Each object has properties such as TimeCreated, Id, ProviderName, LevelDisplayName and Message. The Message property is a formatted string. The XML property contains the raw event data with named fields. XPath expressions can select a field reliably.

Event identifiers group related activity. Failed logon is 4625 and successful logon is 4624. Process creation is 4688. Special logon is 4672. A user account creation is 4720. A group membership change is 4732. Log clearing is 1102 and audit policy change is 4719.

Logon type matters. Type 2 is interactive, type 3 is network, type 4 is batch, type 5 is service, type 8 is network cleartext and type 10 is remote interactive. A type 3 logon from an unexpected source may indicate lateral movement.

Event 4624 contains fields such as TargetUserName, LogonType and IpAddress. Reading those fields from XML avoids parsing localized messages.

```mermaid
flowchart TD
    A["Analyst defines question"] --> B["Choose event identifiers"]
    B --> C["Build FilterHashtable"]
    C --> D["Get-WinEvent queries store"]
    D --> E["Read fields from XML"]
    E --> F["Group and count results"]
    F --> G["Report findings"]
```

The diagram emphasises that the question comes first. A well-chosen filter is faster and produces less noise.

## 3. Security Analysis

Event analysis supports detection and investigation. A burst of failed logons from one source suggests password guessing. A successful logon immediately after failures suggests a correct guess. A type 3 logon from a workstation to a server may be normal file access or lateral movement.

The main limitation is that events depend on policy. If auditing is disabled, the expected identifiers will not appear. Check audit configuration before interpreting results. [[Windows-Security-Auditing]] covers that step.

A second limitation is that a single event rarely proves an attack. Correlate logons with process creation, network connections and account changes. [[Windows-Security-Monitoring]] describes correlation.

A third limitation is log tampering. A missing time range or event 1102 indicates clearing. Treat this as a high-priority finding.

> [!warning]+ Absence is ambiguous
> No failed logons may mean no attack, disabled auditing, or a cleared log. Verify configuration first.

## 4. Practical Implementation

The following queries are read-only. Run them on a lab machine with auditing enabled.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4625 } -MaxEvents 10 |
    Select-Object TimeCreated, Id, ProviderName
```

Get-WinEvent reads the Security log. FilterHashtable selects failed logons by identifier. MaxEvents limits the result. Select-Object prints core fields. This is a safe first query.

```powershell
$events = Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
    StartTime = (Get-Date).AddDays(-1)
}
$events.Count
```

The hash table now includes StartTime, which is computed from the current date minus one day. The Get-Date cmdlet returns the current time and AddDays subtracts one day. The variable stores the results and Count reports how many were found. No state changes.

```powershell
$events | ForEach-Object {
    [xml]$xml = $_.ToXmlString()
    $data = @{}
    foreach ($item in $xml.Event.EventData.Data) {
        $data[$item.Name] = $item.InnerText
    }
    [pscustomobject]@{
        Time = $_.TimeCreated
        User = $data['TargetUserName']
        Source = $data['IpAddress']
        LogonType = $data['LogonType']
    }
} | Group-Object Source | Sort-Object Count -Descending |
    Select-Object -First 10 Name, Count
```

ForEach-Object processes each event. ToXmlString returns the raw XML and the xml type cast parses it. The inner loop builds a hash table of named fields. A custom object is produced for each event. Group-Object groups by source address, Sort-Object orders by count and Select-Object shows the top ten. This is read-only and demonstrates robust XML parsing.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 1102 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 1102 records log clearing. Any result deserves investigation. Read only.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4688 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 4688 records process creation. Results depend on Detailed Tracking policy. Read only.

```powershell
Get-Command Get-WinEvent -Syntax
```

Get-Command prints syntax for Get-WinEvent so you can confirm FilterHashtable and FilterXPath parameters before scripting.

> [!important]+ Preserve evidence
> Do not clear or overwrite logs. If a host is part of an investigation, capture a copy through an approved forensic process before running heavy queries.

## 5. Advanced Topics

FilterXPath allows more complex selection. It is useful when filtering on a specific field value such as a logon type. XPath relies on the event schema, which is stable for security events.

Advanced Hunting and SIEM platforms extend the same ideas across many hosts. PowerShell is appropriate for a single machine and for learning the event structure. Central platforms handle correlation and retention.

Sysmon events add command-line and parent-process detail. Combining event 1 with security event 4624 links a process to a logon session. [[Sysmon-OS]] covers the event set.

Researchers study log evasion. Attackers can use logon types that generate fewer events, or run in memory without process creation events. Multiple telemetry sources reduce this gap.

## Summary

PowerShell event analysis uses Get-WinEvent with filter hash tables and XML field extraction. Focus on identifiers and structured data rather than localized messages. Check audit policy before interpreting results, and treat log clearing as a high-priority finding.

## Cross-Links

- [[Windows-Event-Logs-OS]] explains the log channels.
- [[Windows-Security-Auditing]] configures what is recorded.
- [[Sysmon-OS]] adds detailed events.
- [[Windows-Security-Monitoring]] correlates multiple sources.

## References

- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. 2026. Accessed 2026-11-25.
- [Event 4625 failed logon](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) — Microsoft. 2026. Accessed 2026-11-25.
- [Event 4688 process creation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft. 2026. Accessed 2026-11-25.
- [Event 1102 log cleared](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-1102) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
