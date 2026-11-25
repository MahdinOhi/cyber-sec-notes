---
title: Windows Access Token Lab
aliases:
  - Windows Access Token Lab
  - Token Inspection Lab
tags:
  - operating-system-security
  - access-control
  - windows
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Access Token Lab

> [!info]+ Key idea
>
> Every Windows process runs with an access token that lists its identity, groups, privileges, and integrity level. This lab shows how to inspect that token, how User Account Control changes it, and why token contents decide what a process can do.

## Title and Objective

This lab is called Windows Access Token Lab. The objective is to understand the Windows access token and its role in the access check. You will inspect the token of a standard process and an elevated process, compare group membership and privileges, and observe how User Account Control, or UAC, produces two different token types for the same user. All work is in a disposable Windows virtual machine.

The theory behind this lab is in [[Windows-Access-Tokens]], [[Windows-Privileges]], [[UAC]], and [[Windows-Integrity-Levels]]. It complements [[Windows-NTFS-Permissions-Lab]].

## Difficulty

Intermediate. Basic Windows and PowerShell familiarity helps. Windows tokens are explained from first principles.

## Learning Outcomes

After you finish this lab you can:

1. List the parts of an access token and explain what each part contains.
2. Inspect a process token with PowerShell and `whoami`.
3. Explain the difference between a filtered standard token and a full elevated token.
4. Describe how integrity levels restrict writes through mandatory integrity control.
5. Explain why an attacker seeks a higher-integrity token.

## Prerequisites

- A Windows 11 or Server 2022 evaluation virtual machine named `token-vm` with a checkpoint named `token-clean`.
- PowerShell with administrative capability inside the VM.
- The concept notes [[Windows-SIDs]], [[Windows-Access-Tokens]], and [[UAC]].

## Required Tools

- One Windows 11 or Server 2022 evaluation virtual machine, `token-vm`.
- PowerShell 7 or Windows PowerShell 5.1.
- The `whoami` tool with the `/groups`, `/priv`, and `/all` options.
- The Sysinternals `Process Explorer` tool is optional and must be downloaded only inside the lab if used.
- A hypervisor with checkpoint support.

## Lab Environment

You work on the VM desktop and in PowerShell. No network target is needed. Keep both a standard PowerShell window and an elevated PowerShell window open so you can compare tokens. Take the `token-clean` checkpoint before you begin.

The diagram shows how one logon produces two tokens under UAC.

```mermaid
flowchart TD
    A["User signs in as administrator"] --> B["LSA creates two tokens"]
    B --> C["Filtered standard token with Administrators group denied"]
    B --> D["Full elevated token with Administrators group enabled"]
    C --> E["Standard applications start with limited rights"]
    D --> F["UAC consent elevates a process"]
    E --> G["Access check uses the standard token"]
    F --> H["Access check uses the full token"]
```

This split is the reason a process can be blocked until the user approves elevation.

## Initial Configuration

Open a standard PowerShell window and confirm the current identity.

```powershell
# Purpose: show the current account and its security identifier.
whoami
whoami /user

# Purpose: list groups, privileges, and integrity level in the standard token.
whoami /groups
whoami /priv
```

`whoami /user` prints the account name and its SID, a string such as `S-1-5-21-...` that uniquely identifies the account. `whoami /groups` lists every group and whether it is enabled or deny-only. `whoami /priv` lists privileges and their state. These commands need no elevation and are safe to run as a standard user.

If `whoami` shows an unexpected account, sign out and sign in with the lab administrator account. If any option is unrecognised, check the Windows version because the tool ships with the operating system.

## Safety Requirements

> [!warning]+ Observation only
>
> This lab inspects tokens and does not change them. Do not use token-manipulation tools to impersonate other accounts or bypass UAC. Do not download or run untrusted binaries. Work only in `token-vm` and restore the `token-clean` checkpoint if the environment changes unexpectedly.

- Do not enable or disable privileges with external tools in this lab.
- Do not attempt to duplicate a token from another process.
- Keep the standard and elevated windows clearly labelled so you know which token you are reading.
- Never perform these experiments on the host or on a production Windows system.

## Step-by-Step Procedure

1. Open a standard PowerShell window and record `whoami /user`, `/groups`, and `/priv`.
2. Identify the Administrators group in the output and note whether it is enabled or deny-only.
3. Identify the Mandatory Level entry and record its value.
4. Open a second PowerShell window with Run as Administrator and approve the UAC prompt.
5. Repeat the three `whoami` commands in the elevated window.
6. Compare the Administrators group and the privileges between the two windows.
7. Use PowerShell to list the token information of the current process from `System.Security.Principal`.
8. Compare the integrity level of a standard process and an elevated process.
9. Explain which token an access check uses when opening a protected file.
10. Close the elevated window and restore the checkpoint.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `whoami /user` | Show the current account and SID | None | User | Account name and a SID string |
| `whoami /groups` | List groups in the token | None | User | Group names, SIDs, attributes, and state |
| `whoami /priv` | List privileges in the token | None | User | Privilege names with Enabled or Disabled state |
| `whoami /all` | Show all token information at once | None | User | User, groups, privileges, and integrity level |
| `[Security.Principal.WindowsIdentity]::GetCurrent()` | Get the .NET identity of the process | None in PowerShell | User | Name, user value, and group list |
| `New-Object Security.Principal.WindowsPrincipal(...)` | Wrap an identity for role checks | Pass the identity object | User | An object with `IsInRole` method |
| `$p.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)` | Test whether the token has administrator rights | Pass a built-in role | User | True in an elevated window, False in a standard one |
| `Get-Process -Id $PID | Select-Object Id,ProcessName` | Show the current process identifier | `-Id` selects a process | User | A table with the process ID and name |

A short PowerShell script prints a compact token summary. Save it as `token-summary.ps1` in your documents folder.

```powershell
# Purpose: summarize the identity, admin role, and groups of the current process.
# Authorized lab use only, inside token-vm.
$identity = [Security.Principal.WindowsIdentity]::GetCurrent()
$principal = New-Object Security.Principal.WindowsPrincipal($identity)
$admin = $principal.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
Write-Output "Name:           $($identity.Name)"
Write-Output "SID:            $($identity.User.Value)"
Write-Output "Is administrator: $admin"
Write-Output "Groups:"
foreach ($group in $identity.Groups) {
    Write-Output "  $($group.Value)"
}
```

Run it with `.\token-summary.ps1` in each PowerShell window. The `WindowsIdentity` object is built from the token of the current process, so the script shows exactly what that process can use.

## Expected Output

Illustrative `whoami /groups` excerpt in a standard window:

```text
NT AUTHORITY\Authenticated Users  Group  Enabled by default  Enabled
BUILTIN\Administrators            Group  Deny only
NT AUTHORITY\Medium               Label  Enabled by default  Enabled
```

Illustrative excerpt in the elevated window:

```text
BUILTIN\Administrators            Group  Enabled by default  Enabled
BUILTIN\Users                     Group  Enabled by default  Enabled
NT AUTHORITY\High                 Label  Enabled by default  Enabled
```

The key difference is the Administrators group changing from deny-only to enabled and the mandatory label changing from Medium to High. Illustrative `whoami /priv` excerpt in an elevated window:

```text
SeDebugPrivilege    Debug programs    Enabled
SeLoadDriverPrivilege  Load and unload device drivers  Disabled
```

Illustrative role check output:

```text
Is administrator: False
```

in a standard window, and `True` in an elevated window. All names, SIDs, and states here are illustrative; your VM will show its own values.

## Technical Explanation

An access token is a kernel object attached to a process or thread. It contains the user SID, the SIDs of all groups, a list of privileges, a default DACL, an owner, and a mandatory integrity level. The token also records whether each group is enabled or deny-only. Deny-only groups cannot be used to grant access but still appear when the system evaluates deny entries.

When a thread opens an object, the security reference monitor compares the token against the object's DACL. It walks the ACEs and grants or denies based on the SIDs and privileges in the token. The token, not the user's account name, is what the kernel reads at that moment. This is why changing a token changes access immediately.

UAC creates two tokens at logon for an account in the Administrators group. The filtered standard token has the Administrators SID marked deny-only and runs at medium integrity. The full token has the group enabled and runs at high integrity. A normal application receives the filtered token. When the user approves an elevation prompt, the Application Information service starts the process with the full token.

Privileges are named rights such as `SeDebugPrivilege` for debugging other processes and `SeLoadDriverPrivilege` for loading drivers. A privilege can be enabled or disabled in the token. Even when present, a privilege is used only when a program explicitly enables it and the operation requires it.

Integrity levels implement mandatory integrity control, which is a separate mandatory policy layered above the DACL. A process at medium integrity cannot write to an object at high integrity even if the DACL allows it. The integrity label appears in `whoami /groups` as a label such as `NT AUTHORITY\Medium` or `NT AUTHORITY\High`.

## Security Analysis

Tokens are the immediate target of many attacks. An attacker who runs code at medium integrity looks for a way to obtain a high-integrity token, because that changes the outcome of every later access check. Techniques in this category include bypassing UAC, abusing an auto-elevating process, or stealing a token from a privileged process. The defensive goal is to reduce the number of processes running with high integrity and to prevent untrusted code from starting elevated.

The deny-only group in the filtered token is a clear example of least privilege. Ordinary work happens with most administrative rights removed, so a malicious email attachment or browser exploit cannot silently change system settings. The UAC prompt gives the user a chance to approve the change. This is why disabling UAC is a significant weakening of Windows security.

Detection uses process creation events and token-related events in the Security log. Event 4688 records a new process with its integrity level and command line; see [[Event-Log-Analysis-Lab]]. Monitoring for a medium-integrity process spawning a high-integrity one without a matching user approval is a useful signal.

Mitigation includes keeping UAC enabled, using a standard account for daily work, and applying User Rights Assignment so only necessary accounts hold powerful privileges. A limitation is that the token reflects identity and rights but not behaviour, so a benign elevated process can still be abused through a software bug. Application control and exploit protection address that layer.

## Verification

- `whoami /all` in the standard window shows Administrators as deny-only and integrity level Medium.
- `whoami /all` in the elevated window shows Administrators as enabled and integrity level High.
- The token summary script prints `Is administrator: False` in one window and `True` in the other.
- `whoami /priv` shows at least one privilege enabled only in the elevated window.
- The SID printed by `whoami /user` is identical in both windows, proving both tokens belong to the same account.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Both windows show the same token | The second window was not launched with Run as Administrator | Close it and reopen with elevation, then approve the prompt |
| `IsInRole` returns True in a standard window | UAC is disabled or the account is the built-in Administrator | Check the UAC setting in the VM and note the special built-in account behaviour |
| `whoami /priv` shows all privileges disabled | That is normal for a standard token | Compare with the elevated window instead of assuming an error |
| Integrity level is missing from output | The Windows version or tool option differs | Use `whoami /all` and search for the word Label |
| The script cannot be loaded | PowerShell execution policy blocks local scripts | Run with `powershell -ExecutionPolicy Bypass -File` inside the VM only |

## Cleanup

1. Close both PowerShell windows, starting with the elevated one.
2. Delete the `token-summary.ps1` script from the documents folder.
3. Sign out of the `token-vm` session.
4. Shut down `token-vm` and restore the `token-clean` checkpoint.

## Review Questions

1. What information does an access token contain?
2. Why does a standard token mark the Administrators group deny-only?
3. What is the difference between a privilege and an integrity level?
4. Why can a medium-integrity process fail to write to a high-integrity object even when the DACL allows it?
5. Why is stealing a high-integrity token valuable to an attacker?

## References

- [Access Tokens — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens), current. Accessed 2026-11-25.
- [How Access Tokens Work — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups), current. Accessed 2026-11-25.
- [User Account Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/), current. Accessed 2026-11-25.
- [Windows Integrity Mechanism Design — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/windows-integrity-mechanism), current. Accessed 2026-11-25.
- [whoami — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami), current. Accessed 2026-11-25.
- [Privileges — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges), current. Accessed 2026-11-25.
- [MITRE ATT&CK, Technique T1134: Access Token Manipulation — MITRE](https://attack.mitre.org/techniques/T1134/), current. Accessed 2026-11-25.
