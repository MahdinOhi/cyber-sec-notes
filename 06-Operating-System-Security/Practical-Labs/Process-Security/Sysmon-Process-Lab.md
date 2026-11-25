---
title: Sysmon Process Lab
aliases:
  - Sysmon Process Creation Lab
  - Windows Process Telemetry Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sysmon Process Lab

> [!info]+ Key idea
>
> Windows Event Logs record when a process starts, but System Monitor adds far richer process-creation detail. In this lab you install Sysmon in a Windows VM with a small configuration, launch a harmless process, and read the resulting Event ID 1 to see command line, parent image, user, and integrity level.

## Title and Objective

This lab is titled "Analysing process creation with Sysmon". Its objective is to turn a process launch into durable evidence. You will deploy Sysmon from Microsoft Sysinternals, generate a known process-creation event, query the Sysmon operational channel with PowerShell, and explain the most useful fields.

By the end of this lab you will be able to:

1. Describe what Sysmon adds beyond standard Windows Security process auditing.
2. Install and configure Sysmon with an explicit configuration file in a lab VM.
3. Locate Event ID 1 in the `Microsoft-Windows-Sysmon/Operational` channel.
4. Interpret `CommandLine`, `ParentImage`, `ParentProcessId`, `User`, and `IntegrityLevel`.
5. Explain why parent-process evidence can be manipulated.

The theory behind this lab is in [[Sysmon-Process]], [[Sysmon-OS]], and [[Windows-Event-Logs-Process]].

## Difficulty

Intermediate. The Windows commands are straightforward; the analysis requires careful field interpretation.

## Learning Outcomes

After this lab you can deploy Sysmon safely, confirm the service is running, query process-creation events, and explain which fields help identify suspicious activity. You can also state why configuration must be tested before enterprise deployment.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- Internet access in the VM only for downloading Sysmon from Microsoft, or a pre-staged copy provided by the instructor.
- PowerShell 7 or Windows PowerShell 5.1 running as Administrator for installation.
- Completion of [[PowerShell-Process-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Sysmon64.exe` | System Monitor service and event provider | `Get-Service Sysmon64` |
| Event Viewer or `Get-WinEvent` | Read the Sysmon operational channel | `Get-WinEvent -ListLog` |
| PowerShell | Query and filter events | `$PSVersionTable.PSVersion` |
| `wevtutil` | Command-line event log inspection | `wevtutil el` |

Download Sysmon only from the official Microsoft Sysinternals page. Do not use a third-party mirror.

## Lab Environment

> [!warning+] Lab VM installation only
>
> Take a snapshot named `sysmonproc-clean` before installing. Sysmon writes to the event log and runs as a service. Use a disposable VM and a small configuration file. All output shown is illustrative and was not generated in the writing environment; event identifiers, timestamps, and hashes will differ.

Create a working directory such as `C:\Lab\Sysmon`. Keep the Sysmon ZIP, the configuration XML, and a text report in that directory.

## Initial Configuration

Create the directory and confirm the PowerShell version:

```powershell
# Purpose: prepare the lab directory and record the PowerShell version.
New-Item -ItemType Directory -Force -Path C:\Lab\Sysmon | Out-Null
Set-Location C:\Lab\Sysmon
$PSVersionTable.PSVersion
Get-Service -Name Sysmon64 -ErrorAction SilentlyContinue
```

The last command should return nothing before installation.

## Safety Requirements

- Install Sysmon only inside the lab VM.
- Use a minimal configuration that collects process creation; do not enable every event type at once.
- Verify the configuration before installation because a bad XML file prevents the service from starting.
- Run installation in an elevated PowerShell session inside the VM.
- Treat all sample event values, process identifiers, and hashes as illustrative.

## Step-by-Step Procedure

1. Download Sysmon from the official Microsoft Sysinternals page into `C:\Lab\Sysmon` and extract the ZIP.
2. Create the configuration file shown in the Commands and Scripts section.
3. Install with `.\Sysmon64.exe -i .\sysmon-process-config.xml -accepteula` from an elevated prompt.
4. Confirm the service is running with `Get-Service Sysmon64`.
5. Confirm the channel exists with `Get-WinEvent -ListLog Microsoft-Windows-Sysmon/Operational`.
6. Launch a harmless process with a distinctive command line, such as `notepad.exe C:\Lab\Sysmon\marker.txt`.
7. Close the process after a few seconds.
8. Query Event ID 1 with `Get-WinEvent` and select the newest event.
9. Record the fields `Image`, `CommandLine`, `ParentImage`, `ParentProcessId`, `User`, and `IntegrityLevel`.
10. Compare the parent image with the process that actually launched the command and explain any difference.

## Commands and Scripts

Save this as `sysmon-process-config.xml`. It collects process creation while excluding one noisy system image. Check the schema version printed by your Sysmon release and adjust the first line if needed.

```xml
<Sysmon schemaversion="4.90">
  <EventFiltering>
    <RuleGroup name="" groupRelation="or">
      <ProcessCreate onmatch="exclude">
        <Image condition="is">C:\Windows\System32\svchost.exe</Image>
      </ProcessCreate>
    </RuleGroup>
  </EventFiltering>
</Sysmon>
```

Install and verify:

```powershell
# Purpose: install Sysmon with the lab configuration from an elevated prompt.
Set-Location C:\Lab\Sysmon
.\Sysmon64.exe -i .\sysmon-process-config.xml -accepteula

# Purpose: confirm the service and the event channel.
Get-Service Sysmon64
Get-WinEvent -ListLog Microsoft-Windows-Sysmon/Operational |
    Select-Object LogName, RecordCount, IsEnabled
```

Generate and read an event:

```powershell
# Purpose: launch a harmless process with a distinctive command line.
Start-Process -FilePath notepad.exe -ArgumentList 'C:\Lab\Sysmon\marker.txt'
Start-Sleep -Seconds 3
Get-Process -Name notepad | Stop-Process

# Purpose: query the newest process creation event.
$event = Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 1
$event.Message

# Purpose: view the same event with wevtutil.
wevtutil qe Microsoft-Windows-Sysmon/Operational /c:1 /f:text /rd:true
```

## Expected Output

Illustrative `Get-Service` output:

```text
Status   Name               DisplayName
------   ----               -----------
Running  Sysmon64           System Monitor
```

Illustrative `Get-WinEvent -ListLog` output:

```text
LogName                                    RecordCount IsEnabled
-------                                    ----------- ---------
Microsoft-Windows-Sysmon/Operational                42 True
```

Illustrative excerpt from `$event.Message`:

```text
Process created:
 Process GUID: {2a4f1c90-8f11-65de-1204-000000000500}
 Process ID: 7412
 Image: C:\Windows\System32\notepad.exe
 Command Line: notepad.exe C:\Lab\Sysmon\marker.txt
 Current Directory: C:\Lab\Sysmon\
 User: WIN11VM\LabUser
 Logon ID: 0x4c3a1
 Integrity Level: Medium
 Parent Process GUID: {2a4f1c90-8f00-65de-0f10-000000000500}
 Parent Process ID: 6180
 Parent Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
 Parent Command Line: powershell.exe -File C:\Lab\Sysmon\launch.ps1
```

Values are examples. The important observations are that the full command line is captured, the parent image is recorded, the user is named, and the integrity level is shown.

## Technical Explanation

Sysmon is a Windows system service and device driver that monitors system activity and writes detailed events to a dedicated log channel. It does not block anything by itself; it records evidence. The lab focuses on Event ID 1, which is generated when a process is created.

Standard Security log auditing can record process creation through Event ID 4688 when configured, but the fields are limited unless command-line auditing is enabled. Sysmon adds process GUIDs, file hashes, integrity levels, parent command lines, and session information. A process GUID is more stable than a process identifier for correlation because identifiers can be reused after a process exits.

The event flow is shown below:

```mermaid
flowchart TD
    A["Process creation in Windows kernel"] --> B["Sysmon driver observes the event"]
    B --> C["Sysmon service applies configuration rules"]
    C --> D["Event ID 1 written to Operational channel"]
    D --> E["Get-WinEvent or Event Viewer reads the record"]
    E --> F["Analyst correlates image parent and command line"]
```

Configuration uses `include` and `exclude` rules per event type. An `onmatch="exclude"` rule with a condition drops matching events, which reduces noise. Broad exclusions can hide important activity, so production configurations are tuned over time against known-good baselines.

## Security Analysis

Process-creation telemetry is one of the most valuable detection sources on Windows. A suspicious command line, an unusual parent-child pair, or a process running at a high integrity level can reveal malicious activity. For example, a document editor spawning a scripting interpreter is a common indicator, and a process launched from a temporary directory deserves scrutiny.

Parent-process evidence is useful but not definitive. Attackers can use process injection so that malicious code runs inside a legitimate parent. They can also start a trusted process with unusual arguments. Parent-child relationships should be combined with command line, image path, user context, network events, and file events before a conclusion is drawn.

Operational concerns include log volume and privacy. A busy endpoint can generate thousands of process events per hour, so forwarding must be sized correctly and configurations should exclude only well-understood noise. Command lines may contain credentials or personal data, which affects retention and access policy. Sysmon configuration deployment is covered more fully in [[Sysmon-Configuration-Lab]]; this lab deliberately stops at process creation.

## Verification

- `Get-Service Sysmon64` shows `Running`.
- The Sysmon operational channel exists and is enabled.
- Launching Notepad produces at least one Event ID 1 record.
- The newest event contains an `Image`, `CommandLine`, and `ParentImage` field.
- The command line matches the argument used to launch Notepad.
- `wevtutil qe` returns the same class of event.
- No events are generated for the excluded `svchost.exe` image during the test window.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Sysmon install reports an error | Configuration schema mismatch | Check the schema version for your Sysmon release and update the first line |
| Service not running | Installation failed or configuration invalid | Run `.\Sysmon64.exe -u` then reinstall with a corrected XML |
| `Get-WinEvent` finds no events | Wrong log name or events not yet flushed | Copy the exact channel name and wait a few seconds |
| Event lacks command line | Sysmon configuration filters it out | Use the minimal configuration in this lab and test again |
| `Access is denied` reading events | Session is not elevated | Open PowerShell as Administrator inside the VM |
| Too many events for analysis | Other lab activity generated records | Filter by `Image` or use `StartTime` in the hash table |

## Cleanup

1. Uninstall Sysmon inside the VM: `C:\Lab\Sysmon\Sysmon64.exe -u`.
2. Confirm the service is gone with `Get-Service Sysmon64`.
3. Remove the lab directory: `Remove-Item -Recurse -Force C:\Lab\Sysmon`.
4. Shut down the VM and restore the `sysmonproc-clean` snapshot.

## Review Questions

1. What does Sysmon add to standard Windows process auditing?
2. Why is a process GUID more useful than a process identifier for long-term correlation?
3. Which fields in Event ID 1 help identify a suspicious launch?
4. Why can a legitimate parent process still be misleading evidence?
5. What is the risk of overly broad exclusion rules?
6. Name one privacy consideration when collecting command lines.

## References

- [Sysmon — Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, current. Accessed 2026-11-25.
- [Sysmon event ID 1: Process creation](https://learn.microsoft.com/en-us/windows/security/threat-protection/observe-and-exploit-detections-sysmon) — Microsoft, current. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-windeven) — Microsoft, current. Accessed 2026-11-25.
- [wevtutil — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) — Microsoft, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Process Creation](https://attack.mitre.org/techniques/T1059/) — MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AU-6 Review, Analysis, and Reporting](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
