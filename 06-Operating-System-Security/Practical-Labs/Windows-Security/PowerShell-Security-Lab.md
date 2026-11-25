---
title: PowerShell Security Lab
aliases:
  - PowerShell Logging Lab
  - Script Block Logging Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PowerShell Security Lab

> [!info]+ Key idea
>
> PowerShell is both an administrative tool and a common attacker tool, so its logging and language modes matter. In this lab you check execution policy, enable script block and module logging in a VM, generate events, and explain why execution policy is not a security boundary.

## Title and Objective

This lab is titled "Hardening and monitoring PowerShell". Its objective is to separate three often-confused controls: execution policy, logging, and constrained language mode. You will read each setting, enable logging inside the VM, run harmless script blocks, and read the resulting events.

By the end of this lab you will be able to:

1. Read execution policy for each scope with `Get-ExecutionPolicy -List`.
2. Enable script block logging, module logging, and transcription through policy registry values.
3. Generate and locate Event IDs 4103 and 4104.
4. Explain what constrained language mode restricts.
5. State why execution policy alone does not stop malicious code.

The theory behind this lab is in [[PowerShell-Logging]], [[Windows-Security-Auditing]], and [[Windows-Event-Logs-OS]].

## Difficulty

Intermediate. Registry changes are small and reversible, but event channels and policies vary by Windows build.

## Learning Outcomes

After this lab you can produce a PowerShell logging configuration report, explain why command history alone is weak evidence, interpret a 4104 record, and describe a layered approach combining logging, constrained language, and application control.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- PowerShell 7 or Windows PowerShell 5.1 running as Administrator.
- Completion of [[Event-Log-Analysis-Lab]] is helpful.
- Basic registry navigation with PowerShell.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-ExecutionPolicy` | Show policy per scope | `Get-ExecutionPolicy -List` |
| Registry provider | Read and write logging policy values | `Get-ItemProperty` |
| `Get-WinEvent` | Read PowerShell event channels | `Get-WinEvent -ListLog '*PowerShell*'` |
| `$ExecutionContext` | Show the current language mode | `$ExecutionContext.SessionState.LanguageMode` |
| `Get-PSSessionConfiguration` | Inspect session configuration | `Get-PSSessionConfiguration` |

All tools are built into Windows.

## Lab Environment

> [!warning+] Policy changes inside the VM
>
> Take a snapshot named `pssec-clean` before changing registry values. Do not change execution policy or logging on a host. Log files can contain sensitive commands, so create only harmless test data. All output shown is illustrative and was not generated in the writing environment; event counts and values will differ.

Create `C:\Lab\PowerShellSecurity` for scripts and transcripts.

## Initial Configuration

Record the baseline settings:

```powershell
# Purpose: prepare the directory and capture current PowerShell settings.
New-Item -ItemType Directory -Force -Path C:\Lab\PowerShellSecurity | Out-Null
Set-Location C:\Lab\PowerShellSecurity
Get-ExecutionPolicy -List | Out-File .\execution-policy-before.txt
Get-ExecutionPolicy -List
$ExecutionContext.SessionState.LanguageMode
```

## Safety Requirements

- Make registry changes only inside the VM and restore them at cleanup.
- Run harmless commands that do not contain real credentials or sensitive data.
- Do not disable logging on a system you rely on for investigation.
- Treat all sample event records and policy values as illustrative.
- Keep transcripts in the lab directory and delete them during cleanup.

## Step-by-Step Procedure

1. Record execution policy for all scopes and the current language mode.
2. Create the policy keys for script block logging, module logging, and transcription if they do not exist.
3. Enable script block logging and module logging with registry values.
4. Confirm the values by reading them back.
5. Run a harmless script block that writes a file and calls a cmdlet.
6. Query Event IDs 4104 and 4103 and locate the recorded command text.
7. Enable transcription to a lab directory and confirm a transcript file appears.
8. Explain why execution policy is a convenience control rather than a security boundary.
9. Describe what FullLanguage and ConstrainedLanguage modes allow.
10. Restore all registry values and delete the generated logs.

## Commands and Scripts

Read and set logging policy:

```powershell
# Purpose: create and enable script block logging policy inside the VM.
$sbPath = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
New-Item -Path $sbPath -Force | Out-Null
New-ItemProperty -Path $sbPath -Name EnableScriptBlockLogging -Value 1 -PropertyType DWord -Force | Out-Null
Get-ItemProperty -Path $sbPath | Select-Object EnableScriptBlockLogging

# Purpose: enable module logging for all modules.
$modPath = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging'
New-Item -Path $modPath -Force | Out-Null
New-ItemProperty -Path $modPath -Name EnableModuleLogging -Value 1 -PropertyType DWord -Force | Out-Null
New-Item -Path "$modPath\ModuleNames" -Force | Out-Null
New-ItemProperty -Path "$modPath\ModuleNames" -Name '*' -Value '*' -PropertyType String -Force | Out-Null
Get-ItemProperty -Path $modPath | Select-Object EnableModuleLogging
```

Enable transcription:

```powershell
# Purpose: enable transcription to a lab-only directory.
$transPath = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription'
New-Item -Path $transPath -Force | Out-Null
New-ItemProperty -Path $transPath -Name EnableTranscripting -Value 1 -PropertyType DWord -Force | Out-Null
New-ItemProperty -Path $transPath -Name OutputDirectory -Value 'C:\Lab\PowerShellSecurity\Transcripts' -PropertyType String -Force | Out-Null
New-Item -ItemType Directory -Force -Path 'C:\Lab\PowerShellSecurity\Transcripts' | Out-Null
Get-ItemProperty -Path $transPath | Select-Object EnableTranscripting, OutputDirectory
```

Generate and read events:

```powershell
# Purpose: run a harmless script block after logging is enabled.
Invoke-Expression "Write-Output 'lab script block'; Get-Date | Out-File .\block-output.txt"

# Purpose: read script block and module events.
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 3 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, Message | Format-List

Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4103
} -MaxEvents 3 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, ProviderName
```

## Expected Output

Illustrative execution policy listing:

```text
Scope      ExecutionPolicy
-----      ---------------
MachinePolicy       Undefined
UserPolicy          Undefined
Process                Bypass
CurrentUser       Unrestricted
LocalMachine        RemoteSigned
```

Illustrative policy verification:

```text
EnableScriptBlockLogging : 1
EnableModuleLogging      : 1
EnableTranscripting      : 1
OutputDirectory          : C:\Lab\PowerShellSecurity\Transcripts
```

Illustrative 4104 excerpt:

```text
TimeCreated : 11/25/2026 1:22:18 PM
Id          : 4104
Message     : Creating Scriptblock text (1 of 1):
              Write-Output 'lab script block'; Get-Date | Out-File .\block-output.txt
```

Illustrative 4103 summary:

```text
TimeCreated          Id ProviderName
-----------          -- -------------
11/25/2026 13:22:18 4103 Microsoft-Windows-PowerShell
```

Event text and counts are examples. Some builds require a new PowerShell process after policy changes before events appear.

## Technical Explanation

Execution policy controls whether PowerShell loads scripts and configuration files. It has scopes such as MachinePolicy, UserPolicy, Process, CurrentUser, and LocalMachine. It is designed to reduce accidental execution, not to stop a determined attacker. Commands typed at an interactive prompt, encoded commands, and `powershell.exe -ExecutionPolicy Bypass` can still run code. Treat it as a guardrail, not a boundary.

Script block logging records the content of script blocks as they are executed, producing Event ID 4104. Module logging records pipeline execution events as Event ID 4103. Transcription writes a text record of a session. Together these sources make PowerShell activity visible after the fact, which is essential because a process and its command line disappear when it exits.

Language modes restrict what PowerShell code can do. FullLanguage allows everything. ConstrainedLanguage limits direct .NET calls, COM objects, and some language features while still allowing many administrative commands. It is usually applied through system-wide configuration or application control policies rather than by a single registry value.

```mermaid
flowchart TD
    A["PowerShell code executed"] --> B{"Execution policy check"}
    B -->|"blocks file load"| C["Script not loaded"]
    B -->|"allows execution"| D["Script block logging, 4104"]
    D --> E["Module logging, 4103"]
    E --> F["Transcription file"]
    F --> G["Analyst reconstructs activity"]
```

## Security Analysis

PowerShell is powerful because it can call .NET, WMI, COM, and native commands from one language. That same power makes it attractive for attackers. Defense focuses on visibility and restriction. Logging provides visibility. Constrained language, application control, and removing unnecessary modules provide restriction. Execution policy is the weakest of these controls.

Log content is sensitive. Script blocks can contain passwords, tokens, and personal data. Access to the PowerShell operational channel and to transcripts should be controlled, and retention should follow organisational policy. Forwarding logs to a central system also protects them from local tampering.

There are blind spots. Not every action produces a useful 4104 record, and an attacker with administrative rights may clear local logs. Protected Event Logging can encrypt sensitive fields in forwarded events. The strongest posture combines logging with application control and least-privilege administration rather than relying on one feature.

## Verification

- `Get-ExecutionPolicy -List` shows all scopes and their values.
- The language mode is reported as FullLanguage in the standard session.
- Script block logging and module logging registry values read as `1`.
- Running the harmless script block produces at least one 4104 event.
- At least one 4103 event is present.
- A transcript file appears in the lab directory if transcription was enabled.
- All registry values are restored during cleanup.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No 4104 events after enabling logging | PowerShell process started before the policy change | Open a new PowerShell process and rerun the script block |
| Registry writes denied | Session not elevated | Open PowerShell as Administrator inside the VM |
| 4103 events missing | Module names value not set correctly | Confirm the `*` value under `ModuleNames` |
| Transcript directory empty | Transcription requires a new session | Start a new PowerShell process after enabling it |
| Execution policy value unexpected | Group policy overrides local settings | Read MachinePolicy and UserPolicy scopes first |
| Language mode cannot be changed by registry alone | Configuration requires session settings or restart | Describe the concept without forcing a change in the lab |

## Cleanup

1. Remove the policy keys you created or restore their original values from your notes.
2. Confirm with `Get-ItemProperty` for each path.
3. Delete `C:\Lab\PowerShellSecurity` including transcripts.
4. Shut down the VM and restore the `pssec-clean` snapshot.

## Review Questions

1. Which scopes does `Get-ExecutionPolicy -List` display?
2. Why is execution policy not a security boundary?
3. What is recorded in Event ID 4104?
4. How does module logging differ from script block logging?
5. What does ConstrainedLanguage mode restrict?
6. Why should access to PowerShell logs be controlled?

## References

- [About Execution Policies — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) — Microsoft, current. Accessed 2026-11-25.
- [About Logging Windows — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows) — Microsoft, current. Accessed 2026-11-25.
- [About Language Modes — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_language_modes) — Microsoft, current. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-windeven) — Microsoft, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Command and Scripting Interpreter, PowerShell](https://attack.mitre.org/techniques/T1059/001/) — MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, 2006. Accessed 2026-11-25.
