---
title: Sysmon Configuration Lab
aliases:
  - Sysmon Deployment Lab
  - Sysmon Config Validation Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sysmon Configuration Lab

> [!info]+ Key idea
>
> Sysmon only records what its configuration tells it to record. In this lab you deploy a small configuration that enables four event types, generate one event for each type, and verify coverage by querying the operational channel.

## Title and Objective

This lab is titled "Deploying and validating a Sysmon configuration". Its objective is to teach configuration discipline rather than event analysis. You will install Sysmon with an explicit XML file, confirm the service, produce events for process creation, network connection, file creation, and DNS query, and check that each event type appears.

By the end of this lab you will be able to:

1. Describe the role of event IDs 1, 3, 11, and 22 in Sysmon.
2. Install, update, and uninstall Sysmon with command-line switches.
3. Validate a configuration before and after deployment.
4. Generate benign activity that maps to each configured event type.
5. Explain why configuration must be tuned and version controlled.

The theory behind this lab is in [[Sysmon-OS]], [[PowerShell-Logging]], and [[Windows-Security-Monitoring]]. Event analysis itself is covered in [[Sysmon-Process-Lab]]; this lab focuses on deployment and coverage.

## Difficulty

Intermediate to advanced. The XML must be valid and the schema version must match the Sysmon release.

## Learning Outcomes

After this lab you can deploy a minimal Sysmon configuration in a VM, verify that each enabled event type produces records, explain the risk of over-broad include and exclude rules, and maintain a configuration as a versioned file. You can also describe how Sysmon complements native Windows auditing.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- Official Sysmon binaries from Microsoft Sysinternals.
- PowerShell running as Administrator inside the VM.
- Completion of [[Event-Log-Analysis-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Sysmon64.exe` | Sysmon service with configuration switches | `.\Sysmon64.exe -?` |
| `Get-Service` | Confirm the service is running | `Get-Service Sysmon64` |
| `Get-WinEvent` | Verify event coverage | `Get-WinEvent -FilterHashtable` |
| `wevtutil` | Inspect the operational channel | `wevtutil qe` |
| XML editor or PowerShell here-string | Create the configuration | `Set-Content` |

Download Sysmon only from the official Microsoft Sysinternals page and record the version you use.

## Lab Environment

> [!warning+] Deployment in a disposable VM
>
> Take a snapshot named `sysmoncfg-clean` before installation. Sysmon installs a service and a driver and changes the event log. Use a small configuration and avoid collecting every event type on a busy system. All output shown is illustrative and was not generated in the writing environment; event identifiers and counts will differ.

Create `C:\Lab\SysmonConfig` and store the XML with a version comment in your report.

## Initial Configuration

Create the directory and confirm no Sysmon service is present:

```powershell
# Purpose: prepare the directory and check the starting state.
New-Item -ItemType Directory -Force -Path C:\Lab\SysmonConfig | Out-Null
Set-Location C:\Lab\SysmonConfig
Get-Service -Name Sysmon64 -ErrorAction SilentlyContinue
Get-WinEvent -ListLog Microsoft-Windows-Sysmon/Operational -ErrorAction SilentlyContinue
```

Both commands should return nothing before installation.

## Safety Requirements

- Install and remove Sysmon only inside the VM.
- Check the schema version printed by your Sysmon release before writing the XML.
- Do not deploy a configuration copied from an untrusted source.
- Verify each event type after generation and record any that do not appear.
- Restore the snapshot at the end so the driver is removed.

## Step-by-Step Procedure

1. Confirm the Sysmon version and its accepted schema version.
2. Create the configuration file with four event groups and a small exclusion.
3. Install Sysmon with the configuration and accept the licence through the documented switch.
4. Confirm the service is running and the channel exists.
5. Generate a process creation event by launching Notepad.
6. Generate a DNS event with `Resolve-DnsName` for a name that resolves locally or is harmless.
7. Generate a file creation event with `Set-Content` in the lab directory.
8. Generate a network event with a loopback TCP connection using PowerShell.
9. Query each event identifier and record whether at least one record exists.
10. Update the configuration with `-c` after adding a harmless comment, then uninstall Sysmon.

## Commands and Scripts

Save this as `sysmon-config.xml`. Replace the schema version with the one reported by your Sysmon release if it differs.

```xml
<Sysmon schemaversion="4.90">
  <EventFiltering>
    <RuleGroup name="process" groupRelation="or">
      <ProcessCreate onmatch="exclude">
        <Image condition="is">C:\Windows\System32\svchost.exe</Image>
      </ProcessCreate>
    </RuleGroup>
    <RuleGroup name="network" groupRelation="or">
      <NetworkConnect onmatch="include">
        <DestinationPort condition="is">18082</DestinationPort>
      </NetworkConnect>
    </RuleGroup>
    <RuleGroup name="file" groupRelation="or">
      <FileCreate onmatch="include">
        <TargetFilename condition="contains">\Lab\SysmonConfig\</TargetFilename>
      </FileCreate>
    </RuleGroup>
    <RuleGroup name="dns" groupRelation="or">
      <DnsQuery onmatch="include">
        <QueryName condition="end with">.invalid</QueryName>
      </DnsQuery>
    </RuleGroup>
  </EventFiltering>
</Sysmon>
```

Install and verify:

```powershell
# Purpose: install Sysmon with the lab configuration.
Set-Location C:\Lab\SysmonConfig
.\Sysmon64.exe -i .\sysmon-config.xml -accepteula

# Purpose: confirm the service and channel.
Get-Service Sysmon64
Get-WinEvent -ListLog Microsoft-Windows-Sysmon/Operational |
    Select-Object LogName, RecordCount, IsEnabled
```

Generate and verify events:

```powershell
# Purpose: process creation, event ID 1.
Start-Process notepad.exe -ArgumentList 'C:\Lab\SysmonConfig\marker.txt'
Start-Sleep -Seconds 2
Get-Process -Name notepad | Stop-Process

# Purpose: DNS query, event ID 22.
Resolve-DnsName -Name 'labtest.invalid' -ErrorAction SilentlyContinue

# Purpose: file creation, event ID 11.
Set-Content -Path 'C:\Lab\SysmonConfig\labfile.txt' -Value 'sysmon lab'

# Purpose: loopback TCP connection, event ID 3.
$client = [System.Net.Sockets.TcpClient]::new('127.0.0.1', 18082) -ErrorAction SilentlyContinue

# Purpose: verify coverage for each configured identifier.
foreach ($id in 1,3,11,22) {
    $events = Get-WinEvent -FilterHashtable @{
        LogName = 'Microsoft-Windows-Sysmon/Operational'
        Id = $id
    } -MaxEvents 1 -ErrorAction SilentlyContinue
    "Event ID $id present: $([bool]$events)"
}
```

A loopback connection may not produce Event ID 3 if no listener exists or if the filter is not satisfied. Record a missing event as an observation rather than inventing a result.

## Expected Output

Illustrative service output:

```text
Status   Name               DisplayName
------   ----               -----------
Running  Sysmon64           System Monitor
```

Illustrative coverage check:

```text
Event ID 1 present: True
Event ID 3 present: False
Event ID 11 present: True
Event ID 22 present: True
```

Event ID 3 is false in this example because the connection failed without a listener on port 18082. A correct lab report states this limitation and does not claim a successful event.

Illustrative event summary for one identifier:

```text
TimeCreated          Id ProviderName
-----------          -- -------------
11/25/2026 13:05:11  11 Microsoft-Windows-Sysmon
```

## Technical Explanation

Sysmon reads an XML configuration at installation time and stores it in the registry. The configuration is a set of rules grouped by event type. Each rule uses `onmatch="include"` or `onmatch="exclude"`. With include, only matching events are recorded. With exclude, matching events are dropped and everything else is recorded. `groupRelation` decides whether conditions inside a group are joined by `and` or `or`.

The four event types used here cover common investigation needs. Event ID 1 records process creation with command line and parent information. Event ID 3 records network connections with addresses, ports, and process identifiers. Event ID 11 records file creation, which is useful for detecting dropped payloads. Event ID 22 records DNS queries, which helps identify command-and-control domains.

Updating the configuration with `-c` avoids a full reinstall for small changes. Uninstalling with `-u` removes the service and driver but leaves existing events in the log. Version control matters because a configuration that works on one Windows build may need adjustment on another, and because changes should be reviewable.

```mermaid
flowchart TD
    A["Sysmon XML configuration"] --> B["Install with -i"]
    B --> C["Service and driver active"]
    C --> D["Provider emits selected events"]
    D --> E["Operational channel stores records"]
    F["Update with -c"] --> C
    G["Uninstall with -u"] --> H["Service removed, events retained"]
```

## Security Analysis

A good Sysmon configuration balances visibility and volume. Collecting every event on a busy endpoint can overwhelm storage and slow analysis. Collecting too little leaves blind spots. The lab configuration is deliberately narrow so each event type can be verified; an enterprise baseline is usually larger and is tuned against known-good activity.

Include rules are safer than broad excludes because they define exactly what is wanted. A broad exclude can hide malicious activity, for example if an attacker places a payload in a path that was excluded to reduce noise. Rule conditions that rely on file names or paths can be bypassed by changing location, so hash and parent-based rules add strength where appropriate.

Sysmon is evidence collection, not prevention. The events must be forwarded to a central store and retained long enough for investigations. Access to those logs should be controlled because command lines and file paths can contain sensitive data. Community configurations are useful starting points but should be reviewed line by line before deployment.

## Verification

- The Sysmon schema version in the XML matches the installed release.
- The Sysmon64 service shows `Running`.
- The operational channel exists and is enabled.
- Event IDs 1, 11, and 22 produce at least one record from the generated activity.
- Event ID 3 is either present with a successful listener test or explicitly recorded as not observed.
- The excluded `svchost.exe` image does not produce process events during the test window.
- The updated configuration installs without error.
- Sysmon is uninstalled and the snapshot is restored.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Install reports a schema error | XML schema version does not match the Sysmon release | Check `Sysmon64.exe -?` and adjust the first line |
| Service not running | Invalid XML or failed driver load | Uninstall with `-u`, correct the XML, and reinstall |
| Event ID 22 missing | DNS query used a cached or invalid name differently | Use a name ending in `.invalid` and check the DNS client service |
| Event ID 11 missing | Target path condition does not match the created file | Confirm the folder string in the XML matches the lab path exactly |
| Event ID 3 missing | No successful TCP connection to the filtered port | Start a listener first, or record the event as not observed |
| Update with `-c` fails | Configuration file moved or permissions changed | Use the full path and an elevated shell |

## Cleanup

1. Uninstall Sysmon: `.\Sysmon64.exe -u` from the lab directory.
2. Confirm the service is gone with `Get-Service Sysmon64`.
3. Remove `C:\Lab\SysmonConfig`.
4. Shut down the VM and restore the `sysmoncfg-clean` snapshot.

## Review Questions

1. Which four Sysmon event IDs were configured in this lab?
2. What is the difference between `onmatch="include"` and `onmatch="exclude"`?
3. Why is a broad exclusion risky?
4. What does `groupRelation` control?
5. What is the effect of uninstalling Sysmon on existing events?
6. Why should an enterprise configuration be tuned against known-good activity?

## References

- [Sysmon — Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, current. Accessed 2026-11-25.
- [Sysmon configuration and event IDs — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/observe-and-exploit-detections-sysmon) — Microsoft, current. Accessed 2026-11-25.
- [Sysmon community configurations — GitHub](https://github.com/SwiftOnSecurity/sysmon-config) — SwiftOnSecurity, current. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-windeven) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, 2006. Accessed 2026-11-25.
- [MITRE ATT&CK: Data Source, Process Creation](https://attack.mitre.org/datasources/DS0009/) — MITRE, current. Accessed 2026-11-25.
