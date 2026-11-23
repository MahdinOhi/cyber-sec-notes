---
title: Audit PowerShell Security Settings
aliases:
  - PowerShell Security Audit
  - Script Block Logging Lab
  - Execution Policy Review
tags:
  - system-security
  - windows-hardening
  - powershell
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Audit PowerShell Security Settings

> [!info]+ Key idea
>
> PowerShell is both an administration tool and a powerful attack surface, so its execution policy and logging settings matter. This lab inspects those settings, enables script block logging in a controlled way, generates a harmless event, and restores everything afterwards.

## Lab Title

Audit PowerShell Security Settings and Script Block Logging on an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to report the PowerShell version and execution policy scopes, explain what execution policy does and does not protect, read script block logging, module logging, and transcription settings from the registry, enable script block logging, generate and find a script block event, check the language mode, and restore all original settings.

## Difficulty Level

Advanced. You will change registry-backed policy settings that affect logging volume and behavior, so you must record the original values and clean up carefully.

## Required Knowledge

PowerShell is a scripting language and shell built into Windows. Execution policy is a setting that controls whether scripts may run and whether they must be signed; it is a safety guard against accidental execution, not a security boundary, because a user can change it or bypass it. Script block logging records the content of PowerShell code that runs, which is valuable for detecting malicious scripts. Module logging records cmdlet activity, and transcription saves a session transcript to disk. AMSI (Antimalware Scan Interface) lets antivirus inspect script content before execution. Read [[Windows-Security-Configuration]] and [[Host-Logging]] for context, and [[Signature-Based-Detection]] for why script content is useful evidence. This lab shows commands only; detection theory stays in Module 6.

## Required Tools

- VirtualBox or VMware Workstation Player.
- A Windows 11 23H2 or Windows Server 2022 evaluation VM on a host-only network, snapshot named `pre-ps-audit`.
- An elevated PowerShell terminal (PowerShell 5.1 is preferred for the logging policy keys used here).
- Cmdlets `Get-ExecutionPolicy`, `Get-ItemProperty`, `Get-WinEvent`, and Event Viewer.
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Windows VM on `192.168.56.0/24`. All scripts and commands are harmless and written by you. Take the snapshot before changing any registry value. Enabling transcription can write every command to disk, including any secrets typed in the session, so use only dummy values and disable it during cleanup.

## Network and System Architecture

The diagram shows how PowerShell settings influence what is executed and what is recorded. Logging configuration is stored in policy registry keys and read by the PowerShell engine.

```mermaid
flowchart TD
    USER["User runs a PowerShell command or script"]
    EP["Execution policy check"]
    LANG["Language mode (Full or Constrained)"]
    AMSI["AMSI scan of script content"]
    LOG["Script block and module logging"]
    EVT["Microsoft-Windows-PowerShell/Operational log"]
    REG["Policy registry keys"]
    USER --> EP
    EP --> LANG
    LANG --> AMSI
    AMSI --> LOG
    LOG --> EVT
    REG --> LOG
```

The registry path in the diagram is the configuration source; changing it changes what PowerShell records, which is why you must restore it.

## Safety Requirements

Work only inside the isolated VM. Record every original value before changing it. Do not enable transcription in a session where real credentials are typed, and do not use this lab to run or retrieve real malware. Keep the snapshot as the rollback path. Because script block logging can increase log volume and store command content, enable it only for the duration of the lab and remove it during cleanup.

## Initial System State

Start from the snapshot-ready VM, open elevated PowerShell 5.1, and record the version and current settings:

```powershell
$PSVersionTable | Select-Object PSVersion, Edition, OS
Get-ExecutionPolicy -List
$ExecutionContext.SessionState.LanguageMode
```

`$PSVersionTable` reports the PowerShell version and edition; PowerShell 5.1 is built into Windows, while PowerShell 7 is a separate download. `Get-ExecutionPolicy -List` shows policy at each scope (MachinePolicy, UserPolicy, Process, CurrentUser, LocalMachine) and which one is effective. `$ExecutionContext.SessionState.LanguageMode` reports FullLanguage or ConstrainedLanguage. Verification: save these values in your notes for the cleanup step.

## Step-by-Step Procedure

1. Record the PowerShell version, execution policy at all scopes, and language mode.
2. Read the script block logging, module logging, and transcription policy keys from the registry.
3. Explain what each current value means and identify gaps for detection.
4. Enable script block logging by setting the policy value to 1.
5. Run a harmless tagged script block so it appears in the log.
6. Query the Microsoft-Windows-PowerShell/Operational log for event ID 4104, which is script block logging.
7. Verify the tagged content appears in the event.
8. Optionally examine module logging and transcription keys without enabling them.
9. Restore every changed value and verify the original state.

## Commands and Scripts

```powershell
# Purpose: read logging-related policy keys before any change.
$paths = @(
  'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging',
  'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging',
  'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription'
)
foreach ($p in $paths) {
  Write-Output "--- $p"
  Get-ItemProperty -Path $p -ErrorAction SilentlyContinue |
    Select-Object EnableScriptBlockLogging, EnableModuleLogging, EnableTranscripting, OutputDirectory
}
```

The array holds three well-known policy paths. `Get-ItemProperty` reads them, and `Select-Object` shows the relevant values. `-ErrorAction SilentlyContinue` keeps the loop going if a key does not exist. Reading these keys requires no elevation, but writing them does. Verification: note which keys exist and their values, including whether they are absent.

```powershell
# Purpose: enable script block logging for the lab.
$key = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
New-Item -Path $key -Force | Out-Null
New-ItemProperty -Path $key -Name 'EnableScriptBlockLogging' -Value 1 -PropertyType DWord -Force | Out-Null
Get-ItemProperty -Path $key | Select-Object EnableScriptBlockLogging
```

`New-Item` creates the policy key if needed, and `New-ItemProperty` sets `EnableScriptBlockLogging` to 1 (enabled). `DWord` is the correct registry value type. An elevated terminal is required. `Out-Null` suppresses cosmetic output. Warning: this increases log volume, so remove it during cleanup. Verification: the final command should show `EnableScriptBlockLogging : 1`. `# Example output on Windows 11 23H2 (illustrative).`

```powershell
# Purpose: run a harmless tagged script block to generate a logging event.
Invoke-Expression 'Write-Output "LAB-SCRIPTBLOCK-TAG-2026"'
```

`Invoke-Expression` executes a string as code, which is a realistic thing for an attacker to do and therefore a good thing to see in a log. The string contains a unique dummy tag so you can find it later. This is safe because the content is written by you and only prints text. Do not use this pattern with untrusted input.

```powershell
# Purpose: find the tagged event in the PowerShell operational log.
Get-WinEvent -FilterHashtable @{
  LogName='Microsoft-Windows-PowerShell/Operational'; Id=4104; StartTime=(Get-Date).AddMinutes(-10)
} | Where-Object { $_.Message -like '*LAB-SCRIPTBLOCK-TAG-2026*' } |
  Select-Object TimeCreated, Id, ProviderName, Message | Format-List
```

Event ID 4104 is generated by script block logging. `Get-WinEvent` filters by log, ID, and time; `Where-Object` then narrows to the unique tag. An elevated terminal helps with log access. Verification: at least one event should appear containing the tagged text. If the policy needs a new session to take effect, open a fresh PowerShell window and rerun the tagged command. `# Example output on Windows 11 23H2 (illustrative): one 4104 event with the tag.`

```powershell
# Purpose: inspect execution policy and language mode in detail.
Get-ExecutionPolicy -List | Format-Table -AutoSize
$ExecutionContext.SessionState.LanguageMode
$PSVersionTable.PSVersion.ToString()
```

`Get-ExecutionPolicy -List` shows each scope and the effective policy; `Restricted` blocks scripts, `RemoteSigned` requires a signature on downloaded scripts, and `Unrestricted` allows all scripts. Language mode `FullLanguage` is normal for an interactive administrator session; `ConstrainedLanguage` limits language features and is often applied through device guard or application control. These are read-only checks.

```powershell
# Purpose: save an audit report.
@"
PowerShell security settings audit
Generated by: $(whoami)
Date: $(Get-Date -Format o)
Execution policy (effective): $(Get-ExecutionPolicy)
Language mode: $($ExecutionContext.SessionState.LanguageMode)
Script block logging: $((Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ErrorAction SilentlyContinue).EnableScriptBlockLogging)
"@ | Out-File "$env:USERPROFILE\Documents\ps-security-audit.txt"
Get-Content "$env:USERPROFILE\Documents\ps-security-audit.txt"
```

The here-string (`@" ... "@`) builds a multi-line report, and `Out-File` writes it. `Get-Content` displays the result for verification. Use only dummy identity information in the report.

## Expected Output

`$PSVersionTable` shows PowerShell 5.1 on a standard Windows 11 image, execution policy is commonly `RemoteSigned` for CurrentUser with `Restricted` as the machine default, and language mode is `FullLanguage`. The logging keys may be absent or disabled initially. After enabling script block logging and running the tagged command, a 4104 event containing `LAB-SCRIPTBLOCK-TAG-2026` should be found. These are descriptions of common defaults; your own VM output is the evidence, and any sample value above is illustrative.

## Technical Explanation

PowerShell's flexibility is what makes it useful to administrators and attractive to attackers. Execution policy is often misunderstood: it controls script file execution but does not prevent interactive commands, does not stop code passed through `Invoke-Expression`, and can be changed by the user. It is best treated as a guard against accidents, not a security boundary. Real containment comes from language mode, application control, and least privilege.

Script block logging records the code that PowerShell executes, including decoded or dynamically generated commands, which is why it is far more useful than process names alone during an investigation. Module logging records cmdlet invocations, and transcription writes a full session transcript to a chosen directory. Each adds visibility but also cost: more disk use, more sensitive content in logs, and a need to protect those logs from tampering. Event 4104 in the Microsoft-Windows-PowerShell/Operational log is the canonical script block record, so filtering on it with a unique tag makes verification precise.

AMSI works differently from these logs: it hands script content to an antimalware product before execution so known malicious scripts can be blocked. Logging is detective and happens as code runs; AMSI is preventive. Both are part of a layered approach described in [[Windows-Security-Configuration]] and [[Endpoint-Telemetry]]. In an enterprise, these settings are deployed by Group Policy and logs are forwarded to a SIEM for correlation, which extends the work in [[Logging-and-Auditing]] and supports [[Accountability]]. This lab avoids repeating PowerShell language details that belong elsewhere in the series; it focuses on the security-relevant settings and their verification.

## Verification Procedure

Verify both the generated evidence and the original state you must restore:

```powershell
Get-Content "$env:USERPROFILE\Documents\ps-security-audit.txt"
Get-WinEvent -FilterHashtable @{
  LogName='Microsoft-Windows-PowerShell/Operational'; Id=4104; StartTime=(Get-Date).AddMinutes(-20)
} | Where-Object { $_.Message -like '*LAB-SCRIPTBLOCK-TAG-2026*' } | Measure-Object | Select-Object Count
Get-ExecutionPolicy -List
```

The report file must exist and show the recorded settings. The tagged event count should be at least one, proving logging worked. The execution policy list must match the values you recorded at the start, since the lab did not intentionally change it. If the event is missing, confirm the registry value is 1 and try a fresh PowerShell session.

## Common Errors

- Treating execution policy as a security boundary; it is not.
- Setting the registry value with the wrong type, such as a string instead of DWord.
- Forgetting that a new PowerShell session may be required before logging takes effect.
- Enabling transcription without controlling the output directory, which can expose sensitive command text.
- Assuming script block logs are in the Security log; they are in the PowerShell Operational log.

## Troubleshooting

If the 4104 event does not appear, check `Get-ItemProperty` for the registry value, open a new elevated session, and rerun the tagged command. If writing the registry key is denied, relaunch PowerShell as administrator. If `Get-WinEvent` finds no log, the PowerShell Operational log may be disabled; check with `wevtutil gl Microsoft-Windows-PowerShell/Operational`. If the audit report is incomplete, verify that all variables were populated before the here-string was built. The snapshot is the final recovery path if settings cannot be restored.

## Security Observations

PowerShell visibility is a double-edged sword: the same scripting power that automates administration also enables fileless attacks that leave few disk artifacts. Script block logging is one of the few controls that captures the actual code executed, which makes it high value for detection. Its limitations are equally clear: logs can be disabled by an administrator, they can grow large, and they contain potentially sensitive content that must be protected. Execution policy alone provides little resistance to a determined attacker. These realities are expanded in [[Host-Logging]], [[Behavioral-Detection]], and [[Endpoint-Monitoring]], and feed into the broader detection strategy in [[Malware-Detection-Fundamentals]].

## Cleanup Procedure

Restore the registry values you recorded, remove the report, and restore the snapshot:

```powershell
$key = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
Remove-ItemProperty -Path $key -Name 'EnableScriptBlockLogging' -ErrorAction SilentlyContinue
Remove-Item -Path $key -ErrorAction SilentlyContinue
Get-ItemProperty -Path $key -ErrorAction SilentlyContinue
Remove-Item "$env:USERPROFILE\Documents\ps-security-audit.txt" -ErrorAction SilentlyContinue
```

The `Get-ItemProperty` check should return nothing, confirming the value was removed. If the key existed before the lab with a different value, restore that original value instead of deleting it. Then shut down the VM and restore the `pre-ps-audit` snapshot, which removes all registry changes and generated events. Do not leave logging policy changes in the VM for future labs.

## Questions

1. Why is execution policy not considered a security boundary?
2. What extra visibility does script block logging provide compared with process names?
3. In which log and with which event ID does script block logging appear?
4. How does AMSI differ from script block logging?
5. What sensitive-data risk is introduced by transcription?

## References

- [Microsoft Learn: About Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: PowerShell security features](https://learn.microsoft.com/en-us/powershell/scripting/security/security-features) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: About Script Block Logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scriptblock_logging) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: AMSI and PowerShell](https://learn.microsoft.com/en-us/windows/win32/amsi/antimalware-scan-interface-portal) — Microsoft. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
