---
title: Inspect Windows Security Settings
aliases:
  - Windows Security Baseline Inspection
  - Local Security Policy Review
  - Windows Hardening Settings Audit
tags:
  - system-security
  - windows-hardening
  - baseline
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspect Windows Security Settings

> [!info]+ Key idea
>
> Windows stores its security posture across local policy, the registry, and built-in tools, so a useful audit must gather evidence from several places. This lab teaches you to inspect password policy, User Account Control (UAC), audit policy, and defensive features without changing them.

## Lab Title

Inspect Windows Security Settings on an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to view the Local Security Policy, read password and account-lockout policy with command-line tools, check User Account Control settings in the registry, view audit policy, confirm Windows version and edition, and record the findings in a short report. This is a measurement lab: you will not change policy, only observe it.

## Difficulty Level

Beginner. All actions are read-only, and the tools are built into Windows.

## Required Knowledge

A security setting is a configurable option that controls how Windows enforces protection. Local Security Policy is a console that collects password rules, lockout rules, user-rights assignments, and audit settings for a single machine. The registry is a hierarchical database Windows uses to store configuration. UAC (User Account Control) is a feature that asks for confirmation before a program gains administrator privileges. Group Policy is the enterprise mechanism for applying settings to many machines, while Local Security Policy affects only the current host. Read [[Windows-Security-Configuration]] and [[Security-Policies-and-Procedures]] for context, and [[CIS-Benchmarks]] for where recommended values come from.

## Required Tools

- VirtualBox or VMware Workstation Player.
- A Windows 11 23H2 or Windows Server 2022 evaluation VM on a host-only network.
- A restore point or snapshot named `pre-windows-inspection` taken before the lab.
- PowerShell 7 or Windows PowerShell 5.1 in an elevated (administrator) terminal.
- The dummy local account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Windows VM on `192.168.56.0/24`. The host-only adapter has no route to your real LAN or the internet. Use only dummy accounts. Take the snapshot first. Nothing in this lab modifies the system, but the snapshot guarantees a clean starting point for later labs.

## Network and System Architecture

The diagram shows the sources of security settings on the VM. The report is stored locally and never leaves the lab.

```mermaid
flowchart TD
    ADMIN["Administrator session"]
    LSP["Local Security Policy (secpol.msc)"]
    REG["Registry (HKLM security keys)"]
    AUDIT["auditpol: audit categories"]
    CMD["net accounts and whoami"]
    REPORT["Findings report in Documents"]
    ADMIN --> LSP
    ADMIN --> REG
    ADMIN --> AUDIT
    ADMIN --> CMD
    LSP --> REPORT
    REG --> REPORT
    AUDIT --> REPORT
    CMD --> REPORT
```

Each source answers a different question: policy defines rules, the registry stores current values, audit policy defines what is recorded, and command-line tools give a quick cross-check.

## Safety Requirements

Work only inside the isolated VM. Run the terminal as administrator for full visibility, but do not change any setting during this lab. Reading the registry and policy is safe; exporting policy to a file is also safe. Do not copy real credentials or domain policy into your notes. Because later labs will modify this VM, take the snapshot now and confirm you can restore it before proceeding.

## Initial System State

Start from the snapshot-ready VM, sign in as an administrator, and open an elevated PowerShell terminal. Confirm the OS version and your privilege level:

```powershell
Get-ComputerInfo | Select-Object OsName, OsVersion, WindowsProductName
whoami /groups
```

`Get-ComputerInfo` returns operating-system details; `Select-Object` limits the output to useful fields. `whoami /groups` lists your token groups, including whether you hold the Administrators group. These are read-only commands. Verification: you should see Windows 11 or Windows Server 2022 and the Administrators group with an enabled token.

## Step-by-Step Procedure

1. Open Local Security Policy and record password and lockout policy values.
2. Export the local security policy to a text file for reliable evidence.
3. Use `net accounts` to cross-check password settings from the command line.
4. Read UAC-related registry values under the local machine security key.
5. View the current audit policy categories with `auditpol`.
6. Identify built-in accounts and their status with a read-only command.
7. Write the collected facts into a findings report.
8. Verify the report contains all four areas: password policy, UAC, audit policy, and identity.

## Commands and Scripts

```powershell
# Purpose: open the Local Security Policy console (GUI) for visual inspection.
secpol.msc
```

This launches the Local Security Policy management console. Navigate to Account Policies → Password Policy and Account Lockout Policy, then to Local Policies → Audit Policy. Record what you see. No `sudo` equivalent is needed because you are already in an administrator session; UAC may prompt for consent. Close the console when finished.

```powershell
# Purpose: export local policy to a text file for evidence.
secedit /export /cfg "$env:USERPROFILE\Documents\secpol-export.txt"
Get-Content "$env:USERPROFILE\Documents\secpol-export.txt" | Select-String -Pattern 'MinimumPasswordLength|PasswordComplexity|LockoutThreshold|MaximumPasswordAge'
```

`secedit /export /cfg` writes the local security policy in INF format to a file; `$env:USERPROFILE` is the current user's profile path. `Select-String` filters for key settings. Running `secedit` requires an elevated terminal. Verification: the filtered lines should show values such as minimum password length and lockout threshold. `# Example output on Windows 11 23H2 (illustrative)` — exact values depend on the image.

```powershell
# Purpose: cross-check password and lockout settings with net accounts.
net accounts
```

`net accounts` displays password requirements (minimum and maximum length, age) and account lockout settings (threshold, duration, observation window). It is a quick way to confirm the policy export. No special privilege beyond a normal command prompt is needed to read it.

```powershell
# Purpose: read UAC configuration from the registry.
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
  Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
```

`Get-ItemProperty` reads registry values from the given key. `EnableLUA` shows whether UAC is on (1) or off (0). `ConsentPromptBehaviorAdmin` controls how administrators are prompted, and `PromptOnSecureDesktop` shows whether the prompt runs on a secure desktop. Reading this key requires no elevation, but an elevated session avoids access issues. `# Example output on Windows 11 23H2 (illustrative): EnableLUA=1, ConsentPromptBehaviorAdmin=5, PromptOnSecureDesktop=1.`

```powershell
# Purpose: view current audit policy categories.
auditpol /get /category:*
```

`auditpol /get` reports how each audit subcategory is configured, for example success and failure for Logon/Logoff or Account Management. The `/category:*` wildcard requests all categories. An elevated terminal is required for full output. This tells you what evidence Windows would record, which is essential before an incident.

```powershell
# Purpose: list local accounts in a read-only way and save a report.
Get-LocalUser | Select-Object Name, Enabled, LastLogon | Format-Table -AutoSize
{
  "Windows security settings inspection"
  "Generated by: $(whoami)"
  "Date: $(Get-Date -Format o)"
} | Out-File "$env:USERPROFILE\Documents\windows-security-report.txt"
Get-Content "$env:USERPROFILE\Documents\windows-security-report.txt"
```

`Get-LocalUser` lists local accounts; `Select-Object` and `Format-Table` shape the output. The braces create a script block whose string literals are written to a file by `Out-File`, and `Get-Content` displays it. Verification: the report file should exist in Documents and show the generating identity and date.

## Expected Output

The policy export and `net accounts` should agree on password and lockout values. UAC should be enabled (`EnableLUA=1`) on a default image, with a consent prompt for administrators. `auditpol` should show several categories set to record success and failure audit events. The local user list should include the dummy `labuser` and built-in accounts. The report file should contain the header, identity, and date. Because images differ, treat any quoted values above as illustrative; your own VM output is the evidence.

## Technical Explanation

Windows security settings are distributed rather than centralised. Local Security Policy gives a unified view of rules stored partly in the registry and partly in the Security Accounts Manager (SAM) database, which holds local account and policy data. Exporting with `secedit` produces a stable text snapshot, which is more useful for comparison than screenshots because it can be diffed later. The `net accounts` command reads the same policy through a different interface, giving you a cross-check that the console and the command line agree.

UAC is a security boundary that limits the damage malware can do. When a standard user tries an administrative action, Windows prompts for an administrator password; when an administrator runs a program, the process normally receives a standard user token until consent is given. The registry values you read control how that prompt behaves. Turning UAC off removes a major protection, so even in a lab you should only observe these values, not change them.

Audit policy defines what Windows records in the Event Log. Categories such as Logon/Logoff and Account Management are especially useful for detecting account misuse. If a category is not enabled, the corresponding events will not exist, so an auditor must know the audit configuration before interpreting a quiet log. Inspecting settings in this way supports [[Logging-and-Auditing]] and [[Accountability]], and provides the "initial state" needed for later labs such as [[Inspect-Windows-Event-Logs]]. The overall method of measuring before changing is part of [[Hardening-Methodology]].

## Verification Procedure

Confirm that all four evidence areas were captured:

```powershell
Test-Path "$env:USERPROFILE\Documents\secpol-export.txt"
Test-Path "$env:USERPROFILE\Documents\windows-security-report.txt"
Get-Content "$env:USERPROFILE\Documents\windows-security-report.txt"
auditpol /get /category:"Logon/Logoff"
```

`Test-Path` should return `True` for both files. The report content should show the header and identity. The final `auditpol` command should show Logon/Logoff subcategories. If any area is missing, repeat that step before finishing.

## Common Errors

- Opening Local Security Policy in a standard-user session, where changes are blocked and some views are limited.
- Confusing Group Policy (domain-wide) with Local Security Policy (single machine); this lab uses the local one.
- Reading UAC values without understanding that `EnableLUA=0` means UAC is disabled, which is a finding, not a goal.
- Assuming an empty audit subcategory means no events occurred; it may mean auditing is not enabled.

## Troubleshooting

If `secedit` reports access denied, relaunch PowerShell as administrator. If `Get-LocalUser` is not recognised, you are using a very old PowerShell version; use `net user` instead. If `auditpol` output is truncated, pipe it to `Out-File` and open the file. If the VM has no Local Security Policy console (some Home editions lack it), rely on the command-line checks, which work on all editions. The snapshot restores the VM if anything is inadvertently changed.

## Security Observations

A host's security posture is the combined result of many settings, and inspecting them systematically is the first step toward hardening. Password and lockout policy resist credential attacks, UAC limits privilege abuse, and audit policy enables detection. The main limitation of a snapshot like this is that it shows configuration, not behavior: a setting can be correct while the underlying implementation is vulnerable, so it must be paired with patching and monitoring. Comparing this report with a later one reveals configuration drift, a topic in [[Configuration-Drift]], and the values should be checked against an approved baseline from [[Secure-System-Baselines]].

## Cleanup Procedure

No configuration was changed, but remove the generated files and restore the snapshot for a clean VM:

```powershell
Remove-Item "$env:USERPROFILE\Documents\secpol-export.txt" -ErrorAction SilentlyContinue
Remove-Item "$env:USERPROFILE\Documents\windows-security-report.txt" -ErrorAction SilentlyContinue
Test-Path "$env:USERPROFILE\Documents\windows-security-report.txt"
```

`Remove-Item` deletes the evidence files; `-ErrorAction SilentlyContinue` avoids errors if they do not exist. `Test-Path` should return `False`. Then shut down the VM and restore the `pre-windows-inspection` snapshot from the hypervisor menu so the next lab starts from a known state.

## Questions

1. Why is it useful to export security policy to a text file rather than rely on screenshots?
2. What does `EnableLUA=1` tell you about UAC?
3. What is the difference between Local Security Policy and Group Policy?
4. Why must you know audit policy before interpreting an empty event log?
5. Name one weakness of configuration-only inspection.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Microsoft Learn: Windows security documentation](https://learn.microsoft.com/en-us/windows/security/) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Local Security Policy](https://learn.microsoft.com/en-us/windows/security/identity-access-control/local-security-policy) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: User Account Control](https://learn.microsoft.com/en-us/windows/security/identity-access-control/user-account-control-overview) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: auditpol](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
