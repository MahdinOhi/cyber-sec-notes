---
title: PowerShell Logging
aliases:
  - Windows PowerShell Logging
tags:
  - operating-system-security
  - windows-security
  - monitoring
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PowerShell Logging

> [!info]+ Key idea
> PowerShell logging records script blocks, module activity and console transcripts so that script-based attacks can be detected and reconstructed.

## 1. Fundamentals

PowerShell is both an administration shell and a scripting language. Attackers use it because it is installed everywhere, can call the .NET framework directly and can run code without writing an executable to disk. This is why PowerShell visibility is a core Windows security requirement.

Windows provides several logging mechanisms. Module logging records command invocations from modules. Script block logging records the full text of script blocks as they are executed. Transcription records the input and output of a session to text files. Protected Event Logging encrypts sensitive script content before forwarding it.

These mechanisms write to the Microsoft-Windows-PowerShell/Operational channel and to Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager/Operational where relevant. Script block logging generates event identifiers 4103 and 4104. Module logging generates 4103 events with command details. Transcription writes files to a configured path.

The Antimalware Scan Interface, shortened to AMSI, gives antivirus products access to script content before execution. It is not a logging mechanism but complements logging by blocking known malicious scripts. See [[Windows-Defender-Architecture-OS]].

> [!note]+ No single log is complete
> Module logging captures command invocation, script block logging captures the code, and transcription captures the session. Use several sources together for reliable investigation.

## 2. Technical Internals

Script block logging records a script block the first time it is seen. It writes the full text of the block to event 4104. If a script is obfuscated, the logged text may be the decoded version after PowerShell has processed it. This makes it one of the most valuable sources for detecting encoded and staged payloads.

Module logging records pipeline execution details when enabled for specific modules. It can be configured through Group Policy to cover all modules or a selected list. Event 4103 includes command names and parameters.

Transcription starts a record of a session. Each transcript file includes a header with the start time and a record of commands and output. Transcription can be enabled globally through registry policy so that every PowerShell session creates a transcript.

Protected Event Logging uses document encryption to protect event fields that may contain secrets. Only designated certificate holders can decrypt them. This allows organisations to forward script content without exposing passwords in logs.

PowerShell 7 adds different logging behaviour from Windows PowerShell 5.1. Analysts must know which version produced an event. The channel names and identifiers also differ. Verify the installed version before designing queries.

```mermaid
flowchart TD
    A["Script executed in PowerShell"] --> B["AMSI inspects content"]
    B --> C{"Antivirus blocks"}
    C --> D["Execution stopped"]
    C --> E["Script block logging writes event 4104"]
    E --> F["Module logging writes event 4103"]
    F --> G["Transcription records session"]
    G --> H["Events forwarded to collector"]
```

The diagram shows inspection and logging as separate but parallel paths. AMSI can block, logging records what ran.

## 3. Security Analysis

PowerShell logging exposes living-off-the-land attacks that would otherwise leave little evidence. Encoded commands, download cradles, credential dumping scripts and in-memory execution all appear in script block events.

The main risk is volume. Script block logging can generate large events, especially for scripts with many lines. Storage and forwarding costs grow. Test volume before enabling broadly.

A second risk is secrets in logs. A script that contains a plaintext password will place it in the log. Protect log access and consider Protected Event Logging for forwarded events.

A third risk is evasion. Attackers can disable logging if they have sufficient privilege, use alternate hosts such as mshta or wscript, or call .NET methods directly from other processes. Collecting multiple telemetry sources reduces this gap.

> [!warning]+ Logs may contain secrets
> Script block events can include passwords and tokens. Restrict access to the PowerShell operational channel and to transcript directories.

## 4. Practical Implementation

These commands read PowerShell configuration and events. They are read-only.

```powershell
$PSVersionTable.PSVersion
```

The automatic variable PSVersionTable holds runtime details. Reading PSVersion prints the engine version. This determines which logging channels to query. No parameters are used.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-PowerShell/Operational' -MaxEvents 5 |
    Select-Object TimeCreated, Id, ProviderName
```

Get-WinEvent reads the PowerShell operational channel. MaxEvents limits output. Select-Object prints core fields. Read only.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Microsoft-Windows-PowerShell/Operational'; Id = 4104 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

FilterHashtable selects script block events by identifier 4104. MaxEvents limits output. Select-Object prints time, identifier and message. This is the primary detection query.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ErrorAction SilentlyContinue |
    Select-Object EnableScriptBlockLogging
```

Get-ItemProperty reads script block logging policy. ErrorAction handles a missing key. Select-Object prints the enable flag. Read only.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging' -ErrorAction SilentlyContinue | Format-List
```

This reads module logging policy. Format-List shows all values. A missing key means the setting is not configured through policy.

```powershell
Get-Command Get-WinEvent -Syntax
```

Get-Command prints syntax for Get-WinEvent so you can confirm filter parameters before scripting.

> [!important]+ No policy changes
> Do not change PowerShell logging policy in this exercise. Enable settings through Group Policy in a lab if you need to test them, and restore the snapshot afterwards.

## 5. Advanced Topics

Event 4104 has a level field. Level 5 warnings are generated for suspicious script patterns even when full script block logging is disabled. This is a useful partial visibility setting with lower volume.

Transcript files can be written to a central share. Configure the path through Group Policy and restrict write access so that a user cannot delete their own transcript. Combine this with forwarding for redundancy.

Protected Event Logging requires a certificate with document encryption capability. The public certificate is deployed to collecting hosts. Only the designated private key holder can read protected fields. This supports privacy and compliance requirements.

Researchers study PowerShell evasion. Attackers use `-nop -enc`, script block smuggling through CLIXML, and direct .NET calls that avoid cmdlets. Script block logging captures much of this because the decoded content reaches the engine.

For detection engineering, combine event 4104 with process creation events. A powershell.exe process with an encoded command line and a matching 4104 event is a strong signal. [[Windows-Event-Log-Analysis-PS]] demonstrates queries.

## Summary

PowerShell logging records script blocks, module commands and transcripts. Script block event 4104 is the most valuable source for script-based attacks. AMSI blocks malicious script content while logging records what ran. Protect logs because they may contain secrets.

## Cross-Links

- [[Windows-Defender-Architecture-OS]] hosts AMSI inspection.
- [[Windows-Event-Logs-OS]] explains channels.
- [[Windows-Security-Auditing]] covers policy configuration.
- PowerShell lab: `06-Operating-System-Security/Practical-Labs/Windows-Security/PowerShell-Security-Lab.md`.

## References

- [PowerShell logging](https://learn.microsoft.com/en-us/powershell/scripting/security/security-features) — Microsoft. 2026. Accessed 2026-11-25.
- [Script block logging](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/powershell-script-block-logging) — Microsoft. 2026. Accessed 2026-11-25.
- [Protected Event Logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows) — Microsoft. 2026. Accessed 2026-11-25.
- [Antimalware Scan Interface](https://learn.microsoft.com/en-us/windows/win32/amsi/antimalware-scan-interface-portal) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
